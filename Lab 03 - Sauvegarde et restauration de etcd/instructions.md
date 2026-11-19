# LAB 03 — Sauvegarde et restauration de etcd

> **Cluster : `cluster-admin`** ⚠️ | **Durée : ~45 min**
> **Domaines CKA :** Cluster Architecture (25 %) — *manage the lifecycle of clusters* ·
> Troubleshooting (30 %) — *diagnose problems with cluster components*
> **Prérequis :** Lab 01.

**etcd** est la base de données clé/valeur qui contient **la totalité** de l'état du cluster :
objets, configuration, Secrets. Tout le reste — les Pods, les nœuds — peut être reconstruit. Pas
etcd. C'est le seul composant dont la perte est définitive.

> **Note sur le programme** — depuis la révision de février 2025, « back up and restore etcd »
> n'est plus une puce distincte du curriculum : elle est couverte par *manage the lifecycle of
> clusters*. Ce n'est pas une raison pour l'ignorer. C'est historiquement l'un des exercices les
> plus fréquents de l'examen, et c'est surtout le geste d'exploitation qui sépare un administrateur
> d'un utilisateur.

## Objectifs

1. Retrouver **seul** les paramètres de connexion à etcd (c'est le vrai exercice).
2. Réaliser et vérifier un **snapshot**.
3. **Restaurer** le cluster à un état antérieur.
4. Automatiser la sauvegarde.

---

## Partie 1 : Installer `etcdctl`

<details><summary>Correction</summary>

```bash
# Sur master1
ETCD_VER=v3.5.16

curl -L https://github.com/etcd-io/etcd/releases/download/${ETCD_VER}/etcd-${ETCD_VER}-linux-amd64.tar.gz \
  -o /tmp/etcd.tar.gz
tar xzf /tmp/etcd.tar.gz -C /tmp

sudo mv /tmp/etcd-${ETCD_VER}-linux-amd64/etcdctl /usr/local/bin/
sudo mv /tmp/etcd-${ETCD_VER}-linux-amd64/etcdutl /usr/local/bin/   # pour la restauration
rm -rf /tmp/etcd*

etcdctl version
etcdutl version
```

> ⏱️ **Réflexe examen** — sur le cluster d'examen, `etcdctl` est **déjà installé**. Ne perdez pas
> de temps à l'installer. Vérifiez simplement : `which etcdctl`.
>
> Alternative si le binaire manque : le conteneur etcd l'embarque.
> `kubectl -n kube-system exec etcd-master1 -- etcdctl ...`

**`etcdctl` ou `etcdutl` ?** Depuis etcd 3.5, les opérations qui travaillent **hors ligne**, sur
des fichiers, ont migré vers `etcdutl`. `etcdctl snapshot restore` fonctionne encore mais affiche
un avertissement de dépréciation ; dans etcd 3.6, seul `etcdutl snapshot restore` subsiste.

| Opération | Commande |
| --- | --- |
| Sauvegarder (cluster en ligne) | `etcdctl snapshot save` |
| Restaurer (hors ligne) | **`etcdutl snapshot restore`** |
| Inspecter un fichier de snapshot | **`etcdutl snapshot status`** |

</details>

---

## Partie 2 : Trouver les paramètres de connexion

**C'est l'exercice réel.** Le jour de l'examen, personne ne vous donnera les chemins des
certificats : vous devez les lire dans le manifeste du static pod.

**2.1** — Trouvez l'endpoint et les trois certificats nécessaires.

<details><summary>Correction</summary>

```bash
sudo cat /etc/kubernetes/manifests/etcd.yaml
```

Les champs à repérer, dans la section `command:` :

```yaml
    - --advertise-client-urls=https://10.10.10.10:2379      ← l'endpoint
    - --cert-file=/etc/kubernetes/pki/etcd/server.crt
    - --key-file=/etc/kubernetes/pki/etcd/server.key
    - --trusted-ca-file=/etc/kubernetes/pki/etcd/ca.crt     ← la CA
    - --data-dir=/var/lib/etcd                              ← où vivent les données
    - --listen-client-urls=https://127.0.0.1:2379,https://10.10.10.10:2379
    - --listen-peer-urls=https://10.10.10.10:2380
```

Une extraction rapide :

```bash
sudo grep -E 'cert-file|key-file|trusted-ca-file|advertise-client-urls|data-dir' \
  /etc/kubernetes/manifests/etcd.yaml
```

**Deux jeux de certificats cohabitent — ne les confondez pas :**

| Rôle | Certificat | Clé |
| --- | --- | --- |
| **Serveur** etcd (`etcd.yaml`) | `/etc/kubernetes/pki/etcd/server.crt` | `server.key` |
| **Client** (celui qu'utilise l'API Server) | `/etc/kubernetes/pki/apiserver-etcd-client.crt` | `apiserver-etcd-client.key` |

Les deux fonctionnent pour un snapshot. Le second est celui que la documentation officielle
utilise, puisqu'il s'agit de se présenter comme un client :

```bash
sudo grep etcd /etc/kubernetes/manifests/kube-apiserver.yaml
```

</details>

**2.2** — Interrogez le cluster etcd : membres, état, leader.

<details><summary>Correction</summary>

Pour éviter de retaper les options, exportez-les :

```bash
export ETCDCTL_API=3
export ETCDCTL_ENDPOINTS=https://127.0.0.1:2379
export ETCDCTL_CACERT=/etc/kubernetes/pki/etcd/ca.crt
export ETCDCTL_CERT=/etc/kubernetes/pki/etcd/server.crt
export ETCDCTL_KEY=/etc/kubernetes/pki/etcd/server.key
```

```bash
sudo -E etcdctl member list --write-out=table
sudo -E etcdctl endpoint status --write-out=table
sudo -E etcdctl endpoint health
```

```text
+------------------+---------+---------+------------------+-----------+---------+
|        ID        | VERSION | DB SIZE |     IS LEADER    | RAFT TERM | ERRORS  |
+------------------+---------+---------+------------------+-----------+---------+
| 8e9e05c52164694d |  3.5.16 |  2.9 MB |       true       |         3 |         |
+------------------+---------+---------+------------------+-----------+---------+
```

Sur un cluster HA, la colonne `IS LEADER` identifie le membre à interroger en priorité. Avec un
seul membre, la question ne se pose pas.

🔎 **Piège CKA** — le `-E` de `sudo -E` conserve vos variables d'environnement. Sans lui,
`sudo` les efface et `etcdctl` échoue avec une erreur de certificat déroutante. Si vous n'exportez
rien, passez toutes les options explicitement — c'est plus sûr sous pression.

</details>

---

## Partie 3 : Sauvegarder

**3.1** — Créez un snapshot dans `/opt/backup/etcd-snapshot.db`.

<details><summary>Correction</summary>

```bash
sudo mkdir -p /opt/backup

sudo ETCDCTL_API=3 etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  snapshot save /opt/backup/etcd-snapshot.db
```

```text
Snapshot saved at /opt/backup/etcd-snapshot.db
```

**Écrivez cette commande en entier au moins trois fois.** C'est celle qui tombe le plus souvent, et
la retaper sous pression sans se tromper dans les quatre options est précisément ce qui est évalué.

</details>

**3.2** — Vérifiez le snapshot. Une sauvegarde non vérifiée n'est pas une sauvegarde.

<details><summary>Correction</summary>

```bash
sudo etcdutl snapshot status /opt/backup/etcd-snapshot.db --write-out=table
```

```text
+----------+----------+------------+------------+
|   HASH   | REVISION | TOTAL KEYS | TOTAL SIZE |
+----------+----------+------------+------------+
| 7a1b2c3d |     8742 |       1283 |     2.9 MB |
+----------+----------+------------+------------+
```

`TOTAL KEYS` à zéro ou une erreur de hachage signalent un fichier corrompu ou tronqué.

```bash
ls -lh /opt/backup/
```

</details>

---

## Partie 4 : Restaurer

C'est une opération **destructive** : elle ramène le cluster à l'état du snapshot. Tout ce qui a
été fait depuis est perdu.

**4.1 — Créer un témoin.** Déployez quelque chose qui n'existe **pas** dans la sauvegarde.

<details><summary>Correction</summary>

```bash
kubectl create ns apres-backup
kubectl create deployment temoin --image=nginx -n apres-backup
kubectl get ns
```

Après restauration, le namespace `apres-backup` doit avoir **disparu**. C'est votre preuve que la
restauration a bien eu lieu.

</details>

**4.2 — Restaurer le snapshot dans un nouveau répertoire.**

<details><summary>Correction</summary>

```bash
sudo etcdutl snapshot restore /opt/backup/etcd-snapshot.db \
  --data-dir=/var/lib/etcd-restore
```

```bash
sudo ls -l /var/lib/etcd-restore/member/
```

**Pourquoi un nouveau répertoire ?** C'est la méthode la plus sûre, et celle attendue à l'examen :

* elle **n'écrase rien** — en cas d'erreur, l'original est intact et on peut recommencer ;
* `etcdutl snapshot restore` **refuse** d'écrire dans un répertoire non vide ;
* il suffit ensuite de faire pointer etcd vers le nouveau répertoire.

Sur un cluster HA, il faut préciser l'identité du membre :

```bash
sudo etcdutl snapshot restore /opt/backup/etcd-snapshot.db \
  --name=master1 \
  --initial-cluster=master1=https://10.10.10.10:2380 \
  --initial-advertise-peer-urls=https://10.10.10.10:2380 \
  --data-dir=/var/lib/etcd-restore
```

</details>

**4.3 — Faire pointer etcd vers les données restaurées.**

<details><summary>Correction</summary>

```bash
sudo vi /etc/kubernetes/manifests/etcd.yaml
```

Deux modifications, **toutes les deux indispensables** :

```yaml
spec:
  containers:
  - command:
    - etcd
    - --data-dir=/var/lib/etcd-restore          # ← 1. l'argument passé à etcd
  ...
  volumes:
  - hostPath:
      path: /var/lib/etcd-restore               # ← 2. le volume monté depuis le nœud
      type: DirectoryOrCreate
    name: etcd-data
```

🔎 **Piège CKA — l'erreur la plus coûteuse de tout cet exercice.** On modifie `--data-dir` et on
oublie le `hostPath`. Le conteneur monte alors l'**ancien** répertoire du nœud sur le chemin
`/var/lib/etcd-restore`, et etcd démarre sur un répertoire vide : le cluster revient avec **zéro
objet**. Les deux champs doivent être cohérents.

```bash
# Le kubelet détecte la modification et redémarre etcd automatiquement
sudo crictl ps | grep etcd
```

Si le redémarrage ne se déclenche pas, forcez-le :

```bash
sudo mv /etc/kubernetes/manifests/etcd.yaml /tmp/
sleep 15
sudo mv /tmp/etcd.yaml /etc/kubernetes/manifests/
```

</details>

**4.4 — Vérifier.**

<details><summary>Correction</summary>

```bash
# L'API Server redémarre aussi : patientez
sudo crictl ps
kubectl get nodes
kubectl get ns

# Le témoin a-t-il disparu ?
kubectl get ns apres-backup
# Error from server (NotFound): namespaces "apres-backup" not found   ✅
```

Si l'API Server ne revient pas :

```bash
sudo crictl ps -a | grep -E 'etcd|apiserver'
sudo crictl logs <id-du-conteneur-etcd>
sudo journalctl -u kubelet -f
```

Le Lab 16 systématise ce diagnostic.

</details>

**4.5 — Variante : restaurer dans le répertoire d'origine.**

<details><summary>Correction</summary>

Procédure alternative, plus proche d'une vraie reprise sur sinistre, qui n'exige pas de modifier
le manifeste :

```bash
# 1. Arrêter le plan de contrôle en retirant TOUS les manifestes
sudo mv /etc/kubernetes/manifests /etc/kubernetes/manifests.bak
sleep 20
sudo crictl ps          # plus aucun conteneur du plan de contrôle

# 2. Mettre l'ancien répertoire de côté (NE PAS le supprimer avant d'avoir réussi)
sudo mv /var/lib/etcd /var/lib/etcd.old

# 3. Restaurer
sudo etcdutl snapshot restore /opt/backup/etcd-snapshot.db --data-dir=/var/lib/etcd

# 4. Remettre les manifestes : le kubelet relance tout
sudo mv /etc/kubernetes/manifests.bak /etc/kubernetes/manifests
sleep 60

kubectl get nodes
```

⚠️ **Ne supprimez jamais `/var/lib/etcd` avant d'avoir validé la restauration.** Un `rm -rf`
prématuré sur une sauvegarde corrompue, et il ne reste plus rien. `mv` est réversible, `rm` ne
l'est pas.

</details>

---

## Partie 5 : Automatiser

**5.1 — Sauvegarde planifiée par `cron` sur le nœud.**

<details><summary>Correction</summary>

```bash
sudo tee /usr/local/bin/backup-etcd.sh <<'SCRIPT'
#!/bin/bash
set -euo pipefail

BACKUP_DIR=/opt/backup
RETENTION=7
HORODATAGE=$(date +%Y%m%d-%H%M%S)
FICHIER="${BACKUP_DIR}/etcd-${HORODATAGE}.db"

mkdir -p "$BACKUP_DIR"

ETCDCTL_API=3 etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  snapshot save "$FICHIER"

# Vérifier immédiatement : une sauvegarde non vérifiée ne compte pas
etcdutl snapshot status "$FICHIER" --write-out=table

# Purger les sauvegardes au-delà de la rétention
find "$BACKUP_DIR" -name 'etcd-*.db' -mtime +${RETENTION} -delete

echo "Sauvegarde terminée : $FICHIER"
SCRIPT

sudo chmod +x /usr/local/bin/backup-etcd.sh
sudo /usr/local/bin/backup-etcd.sh

# Planifier : tous les jours à 2 h
echo '0 2 * * * root /usr/local/bin/backup-etcd.sh >> /var/log/backup-etcd.log 2>&1' \
  | sudo tee /etc/cron.d/backup-etcd
```

**Ce que cette automatisation ne fait pas** — et qui compte autant que le reste :

* **Copier le snapshot hors du nœud.** Une sauvegarde qui reste sur la machine qu'elle protège ne
  protège de rien. Il faut l'envoyer vers un stockage objet ou un serveur distant.
* **Sauvegarder `/etc/kubernetes/pki/`.** Sans l'autorité de certification, un etcd restauré sur
  une machine neuve est inutilisable : plus aucun composant ne peut s'authentifier.
* **Tester la restauration.** Une sauvegarde jamais restaurée est une hypothèse, pas une garantie.

```bash
sudo tar czf /opt/backup/pki-$(date +%F).tar.gz -C /etc/kubernetes pki
```

</details>

**5.2 — Bonus : sauvegarde par CronJob Kubernetes.**

<details><summary>Correction</summary>

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: backup-etcd
  namespace: kube-system
spec:
  schedule: "0 2 * * *"
  successfulJobsHistoryLimit: 3
  jobTemplate:
    spec:
      template:
        spec:
          # Se placer sur le nœud qui héberge etcd et tolérer sa taint
          nodeSelector:
            node-role.kubernetes.io/control-plane: ""
          tolerations:
          - key: node-role.kubernetes.io/control-plane
            operator: Exists
            effect: NoSchedule
          hostNetwork: true
          containers:
          - name: backup
            image: registry.k8s.io/etcd:3.5.16-0
            command:
            - /bin/sh
            - -c
            - |
              ETCDCTL_API=3 etcdctl \
                --endpoints=https://127.0.0.1:2379 \
                --cacert=/pki/etcd/ca.crt \
                --cert=/pki/etcd/server.crt \
                --key=/pki/etcd/server.key \
                snapshot save /backup/etcd-$(date +%Y%m%d-%H%M%S).db
            volumeMounts:
            - { name: pki,    mountPath: /pki,    readOnly: true }
            - { name: backup, mountPath: /backup }
          restartPolicy: OnFailure
          volumes:
          - name: pki
            hostPath: { path: /etc/kubernetes/pki }
          - name: backup
            hostPath: { path: /opt/backup, type: DirectoryOrCreate }
```

Élégant — mais avec une faiblesse majeure : **ce CronJob dépend du cluster qu'il sauvegarde**. Si
l'API Server est à terre, aucune sauvegarde n'est déclenchée. En production sérieuse, la
sauvegarde de etcd est pilotée depuis **l'extérieur** du cluster.

</details>

---

## 🧹 Nettoyage

```bash
kubectl get ns
sudo ls -lh /opt/backup/
```

Conservez le snapshot : il servira au Lab 16 et à l'examen blanc.

---

## Points clés CKA

* Les paramètres de connexion se lisent dans `/etc/kubernetes/manifests/etcd.yaml`. **Savoir les
  retrouver seul est l'exercice.**
* Les quatre options obligatoires : `--endpoints`, `--cacert`, `--cert`, `--key`.
* `etcdctl snapshot save` (en ligne) · `etcdutl snapshot restore` et `snapshot status` (hors ligne).
* Restaurer dans un **nouveau** répertoire, puis modifier **`--data-dir` ET le `hostPath`** du
  manifeste. Oublier le second est l'erreur classique.
* Déplacer les manifestes hors de `/etc/kubernetes/manifests/` arrête le plan de contrôle ; les
  remettre le relance. C'est le levier d'intervention sur un cluster kubeadm.
* `mv`, jamais `rm`, tant que la restauration n'est pas validée.
* Une sauvegarde doit être **vérifiée**, **externalisée**, et accompagnée de `/etc/kubernetes/pki/`.
