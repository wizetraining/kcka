# LAB 03 - Sauvegarde et restauration d'etcd

> **Cluster : `cluster-admin`** ⚠️ | **Durée : ~50 min**
> **Domaines CKA :** Cluster Architecture, Installation & Configuration (25 %) - *manage the
> lifecycle of Kubernetes clusters* · Troubleshooting (30 %) - *diagnose problems with cluster
> components*
> **Prérequis :** Lab 01 (et idéalement Lab 02). Toutes les commandes se lancent sur la machine `master`, dont le nœud s'appelle `controlplane`
> (`cd ~/lab-admin-k8s && vagrant ssh master`).

**etcd** est la base de données clé/valeur qui contient **la totalité** de l'état du cluster :
objets, configuration, Secrets. Tout le reste (les Pods, les nœuds, les conteneurs) peut être
reconstruit à partir d'etcd. Pas l'inverse : c'est le seul composant dont la perte est définitive.

> **Note sur le programme** - depuis la révision de février 2025, « back up and restore etcd »
> n'est plus une puce distincte du curriculum : elle est couverte par *manage the lifecycle of
> clusters*. C'est pourtant historiquement l'un des exercices les plus fréquents de l'examen, et
> surtout le geste d'exploitation qui sépare un administrateur d'un utilisateur.

## Objectifs

1. Installer les outils `etcdctl` et `etcdutl` dans la bonne version.
2. Retrouver **seul** les paramètres de connexion à etcd : c'est le vrai exercice.
3. Réaliser et **vérifier** un snapshot.
4. **Restaurer** le cluster à un état antérieur, et diagnostiquer une restauration ratée.
5. Automatiser la sauvegarde.

**Documentation utile :** [Opérer etcd pour Kubernetes](https://kubernetes.io/docs/tasks/administer-cluster/configure-upgrade-etcd/) · [etcd - reprise après sinistre](https://etcd.io/docs/v3.6/op-guide/recovery/) · [Static Pods](https://kubernetes.io/docs/tasks/configure-pod-container/static-pod/)

---

## Partie 1 : Les outils

**1.1 - Quelle version d'etcd ?**

Les outils clients doivent être de la même version que le serveur. Retrouvez la version d'etcd
qui tourne dans le cluster, à partir de l'image du Pod `etcd-controlplane` (namespace `kube-system`).
Stockez-la dans une variable `ETCD_VER` au format `v3.x.y`.

<details><summary>Correction</summary>

```bash
kubectl get pod etcd-controlplane -n kube-system -o jsonpath='{.spec.containers[0].image}'; echo
# registry.k8s.io/etcd:3.x.y-0

ETCD_VER=v$(kubectl get pod etcd-controlplane -n kube-system -o jsonpath='{.spec.containers[0].image}' \
  | sed 's/.*://; s/-0$//')
echo $ETCD_VER        # v3.x.y
```

</details>

**1.2 - Installer etcdctl et etcdutl**

Téléchargez l'archive officielle de cette version depuis les *releases* GitHub du projet etcd
(`https://github.com/etcd-io/etcd/releases/download/<version>/etcd-<version>-linux-amd64.tar.gz`),
installez **uniquement** les binaires `etcdctl` et `etcdutl` dans `/usr/local/bin`, puis vérifiez
leurs versions. Quelle est la différence entre les deux outils ?

<details><summary>Correction</summary>

```bash
curl -L https://github.com/etcd-io/etcd/releases/download/${ETCD_VER}/etcd-${ETCD_VER}-linux-amd64.tar.gz \
  -o /tmp/etcd.tar.gz
tar xzf /tmp/etcd.tar.gz -C /tmp
sudo mv /tmp/etcd-${ETCD_VER}-linux-amd64/etcdctl /tmp/etcd-${ETCD_VER}-linux-amd64/etcdutl /usr/local/bin/
rm -rf /tmp/etcd*

etcdctl version
etcdutl version
```

| Opération | Outil | Le serveur etcd doit-il tourner ? |
| --- | --- | --- |
| interroger, sauvegarder (`snapshot save`) | **`etcdctl`** (client réseau) | oui |
| restaurer (`snapshot restore`), inspecter un fichier (`snapshot status`) | **`etcdutl`** (travaille sur des fichiers) | non |

Depuis etcd 3.6, les opérations hors ligne ont quitté `etcdctl` : `etcdctl snapshot restore` n'existe
plus, il faut `etcdutl`.

⏱️ **Réflexe examen** - sur le cluster d'examen, les outils sont généralement **déjà installés** :
vérifiez avec `which etcdctl etcdutl` avant de perdre du temps.

</details>

---

## Partie 2 : Trouver les paramètres de connexion

**C'est l'exercice réel.** Le jour de l'examen, personne ne vous donnera les chemins des
certificats : vous devez les lire dans le manifeste du static pod.

**2.1 - Lire le manifeste d'etcd**

Dans `/etc/kubernetes/manifests/etcd.yaml`, trouvez :

* l'adresse à laquelle etcd écoute les **clients** (port 2379) ;
* le certificat de l'**autorité** qui signe les certificats d'etcd ;
* le **certificat** et la **clé** du serveur etcd ;
* le répertoire des **données**, et le volume qui le monte depuis le nœud.

Puis, dans le manifeste de l'API Server, trouvez quels certificats **elle** utilise pour se
connecter à etcd.

<details><summary>Correction</summary>

```bash
sudo grep -E 'listen-client-urls|advertise-client-urls|trusted-ca-file|cert-file|key-file|data-dir' \
  /etc/kubernetes/manifests/etcd.yaml
sudo grep -A3 "etcd-data" /etc/kubernetes/manifests/etcd.yaml
sudo grep etcd /etc/kubernetes/manifests/kube-apiserver.yaml
```

```yaml
# etcd.yaml (extraits)
    - --listen-client-urls=https://127.0.0.1:2379,https://10.10.10.10:2379   ← l'endpoint client
    - --trusted-ca-file=/etc/kubernetes/pki/etcd/ca.crt                      ← l'autorité
    - --cert-file=/etc/kubernetes/pki/etcd/server.crt                        ← certificat serveur
    - --key-file=/etc/kubernetes/pki/etcd/server.key                         ← clé serveur
    - --data-dir=/var/lib/etcd                                               ← les données
  volumes:
  - hostPath:
      path: /var/lib/etcd                                                    ← monté depuis le nœud
    name: etcd-data
```

Deux jeux de certificats peuvent servir à se connecter :

| Rôle | Certificat | Clé |
| --- | --- | --- |
| **serveur** etcd | `/etc/kubernetes/pki/etcd/server.crt` | `/etc/kubernetes/pki/etcd/server.key` |
| **client** de l'API Server | `/etc/kubernetes/pki/apiserver-etcd-client.crt` | `/etc/kubernetes/pki/apiserver-etcd-client.key` |

Les deux, validés par l'autorité `/etc/kubernetes/pki/etcd/ca.crt`, fonctionnent pour une
sauvegarde.

</details>

**2.2 - 🩺 Et sans les certificats ?**

Pour comprendre pourquoi tous ces paramètres sont indispensables, lancez successivement, et lisez
attentivement chaque erreur :

1. `sudo etcdctl endpoint health` (aucune option) ;
2. `sudo etcdctl --endpoints=https://127.0.0.1:2379 endpoint health` ;
3. la même commande, en ajoutant **seulement** `--cacert`.

<details><summary>Correction</summary>

```bash
sudo etcdctl endpoint health
# 127.0.0.1:2379 is unhealthy: failed to commit proposal: context deadline exceeded
# (par défaut, etcdctl essaie http://127.0.0.1:2379 en clair : etcd n'accepte que TLS)

sudo etcdctl --endpoints=https://127.0.0.1:2379 endpoint health
# ... x509: certificate signed by unknown authority
# (le client ne fait pas confiance au certificat du serveur : il lui manque l'autorité)

sudo etcdctl --endpoints=https://127.0.0.1:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt endpoint health
# ... remote error: tls: certificate required   (ou : bad certificate)
# (le serveur exige que le client prouve aussi son identité : TLS mutuel)
```

etcd fonctionne en **TLS mutuel** : chacun prouve son identité à l'autre. D'où les **quatre**
options obligatoires : `--endpoints`, `--cacert`, `--cert`, `--key`. Un message
`context deadline exceeded` ou `x509` signifie presque toujours qu'il en manque une.

</details>

**2.3 - Interroger etcd**

Pour ne pas retaper les options, exportez-les dans des variables d'environnement `ETCDCTL_*`.
Affichez ensuite, sous forme de tableau : la liste des membres du cluster etcd, l'état de
l'endpoint (version, taille de la base, leader), et sa santé.

<details><summary>Correction</summary>

```bash
export ETCDCTL_ENDPOINTS=https://127.0.0.1:2379
export ETCDCTL_CACERT=/etc/kubernetes/pki/etcd/ca.crt
export ETCDCTL_CERT=/etc/kubernetes/pki/etcd/server.crt
export ETCDCTL_KEY=/etc/kubernetes/pki/etcd/server.key

sudo -E etcdctl member list --write-out=table
sudo -E etcdctl endpoint status --write-out=table
sudo -E etcdctl endpoint health
```

```text
+------------------------+------------------+---------+---------+-----------+-----------+
|        ENDPOINT        |        ID        | VERSION | DB SIZE | IS LEADER | RAFT TERM |
+------------------------+------------------+---------+---------+-----------+-----------+
| https://127.0.0.1:2379 | 8e9e05c52164694d |  3.x.y  |  3.1 MB |      true |         4 |
+------------------------+------------------+---------+---------+-----------+-----------+
```

Avec un seul membre, il est forcément leader. Sur un cluster HA, la colonne `IS LEADER` identifie
le membre qui coordonne les écritures.

🔎 **Piège CKA** - sans le `-E` de `sudo -E`, `sudo` efface vos variables d'environnement et
`etcdctl` échoue avec une erreur de certificat déroutante. Sous pression, passer les options
explicitement est plus sûr.

</details>

---

## Partie 3 : Sauvegarder

**3.1 - Le snapshot**

Créez un snapshot de etcd dans `/opt/backup/etcd-snapshot.db`, en passant les **quatre options
explicitement** (sans vous appuyer sur les variables d'environnement).

<details><summary>Correction</summary>

```bash
sudo mkdir -p /opt/backup

sudo etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  snapshot save /opt/backup/etcd-snapshot.db
# Snapshot saved at /opt/backup/etcd-snapshot.db
```

**Écrivez cette commande en entier au moins trois fois.** C'est celle qui tombe le plus souvent à
l'examen, et la retaper sous pression sans erreur est précisément ce qui est évalué.

</details>

**3.2 - Vérifier le snapshot**

Une sauvegarde non vérifiée n'est pas une sauvegarde. Affichez l'empreinte, la révision, le nombre
de clés et la taille du snapshot. Notez le nombre de clés.

<details><summary>Correction</summary>

```bash
sudo etcdutl snapshot status /opt/backup/etcd-snapshot.db --write-out=table
```

```text
+----------+----------+------------+------------+
|   HASH   | REVISION | TOTAL KEYS | TOTAL SIZE |
+----------+----------+------------+------------+
| 7a1b2c3d |     8742 |       1283 |     3.1 MB |
+----------+----------+------------+------------+
```

Un nombre de clés nul ou une erreur d'empreinte signalent un fichier tronqué ou corrompu.

</details>

**3.3 - Ce qu'un snapshot ne contient pas**

Le snapshot contient les **données** du cluster. Que manquerait-il pour reconstruire le plan de
contrôle sur une machine **neuve** ? Sauvegardez-le aussi dans `/opt/backup/`.

<details><summary>Correction</summary>

Les **certificats** du cluster, et surtout son **autorité de certification** : sans elle, un etcd
restauré sur une machine neuve est inutilisable, car plus aucun composant ne peut s'authentifier
auprès des autres.

```bash
sudo tar czf /opt/backup/pki-$(date +%F).tar.gz -C /etc/kubernetes pki
ls -lh /opt/backup/
```

</details>

---

## Partie 4 : Restaurer

C'est une opération **destructive** : elle ramène le cluster à l'état du snapshot. Tout ce qui a été
fait depuis est perdu.

**4.1 - Un témoin**

Créez quelque chose qui n'existe **pas** dans la sauvegarde : un namespace `apres-backup` contenant
un Deployment `temoin` (image nginx ECR). À quoi servira-t-il ?

<details><summary>Correction</summary>

```bash
kubectl create namespace apres-backup
kubectl create deployment temoin --image=public.ecr.aws/wizetraining/nginx:latest -n apres-backup
kubectl get all -n apres-backup
```

Après la restauration, le namespace `apres-backup` doit avoir **disparu** : c'est la preuve que la
restauration a réellement eu lieu.

</details>

**4.2 - Restaurer dans un nouveau répertoire**

Avec `etcdutl`, restaurez le snapshot dans un **nouveau** répertoire, `/var/lib/etcd-restore`.
Pourquoi ne pas restaurer directement dans `/var/lib/etcd` ?

<details><summary>Correction</summary>

```bash
sudo etcdutl snapshot restore /opt/backup/etcd-snapshot.db --data-dir=/var/lib/etcd-restore
sudo ls -l /var/lib/etcd-restore/member/
```

C'est la méthode la plus sûre, et celle attendue à l'examen :

* elle **n'écrase rien** : en cas d'erreur, les données d'origine sont intactes ;
* `etcdutl snapshot restore` **refuse** d'écrire dans un répertoire qui n'est pas vide ;
* il suffit ensuite de faire pointer etcd vers le nouveau répertoire.

Sur un cluster etcd à plusieurs membres, on précise aussi l'identité du membre restauré :

```bash
sudo etcdutl snapshot restore /opt/backup/etcd-snapshot.db \
  --name=controlplane \
  --initial-cluster=controlplane=https://10.10.10.10:2380 \
  --initial-advertise-peer-urls=https://10.10.10.10:2380 \
  --data-dir=/var/lib/etcd-restore
```

</details>

**4.3 - Faire pointer etcd vers les données restaurées**

**Sauvegardez d'abord** le manifeste d'etcd **hors** du répertoire `manifests`, dans
`/root/etcd.yaml.avant-restauration`. Puis modifiez `/etc/kubernetes/manifests/etcd.yaml` pour
qu'etcd utilise `/var/lib/etcd-restore`. Combien de lignes faut-il modifier, et pourquoi ?

<details><summary>Correction</summary>

```bash
sudo cp /etc/kubernetes/manifests/etcd.yaml /root/etcd.yaml.avant-restauration
sudo vi /etc/kubernetes/manifests/etcd.yaml
```

Il faut modifier le **volume** monté depuis le nœud :

```yaml
  volumes:
  - hostPath:
      path: /var/lib/etcd-restore        # ← le répertoire du NŒUD monté dans le conteneur
      type: DirectoryOrCreate
    name: etcd-data
```

Et, pour la cohérence, l'argument et le point de montage, qui doivent désigner le même chemin
**dans le conteneur** :

```yaml
    - --data-dir=/var/lib/etcd-restore
    ...
    volumeMounts:
    - mountPath: /var/lib/etcd-restore
      name: etcd-data
```

🔎 **Piège CKA - l'erreur la plus coûteuse de cet exercice.** Le `hostPath` décide **quelles
données du nœud** etcd voit. Modifier uniquement `--data-dir` sans le `hostPath` : etcd démarre sur
un répertoire vide, et le cluster revient avec **zéro objet**. La règle : `--data-dir`, `mountPath`
et `hostPath.path` doivent raconter la même histoire.

La variante minimale, souvent utilisée à l'examen : ne changer **que** `hostPath.path`. Le conteneur
continue de lire `/var/lib/etcd`, mais ce chemin contient désormais les données restaurées.

</details>

**4.4 - Vérifier**

Attendez que le kubelet relance etcd puis l'API Server (une à deux minutes). Vérifiez que les nœuds
répondent et que le témoin a disparu.

<details><summary>Correction</summary>

```bash
sudo crictl ps | grep -E "etcd|kube-apiserver"       # les deux Running, récents
kubectl get nodes
kubectl get ns apres-backup
# Error from server (NotFound): namespaces "apres-backup" not found   ✅
```

Si le kubelet ne prend pas la modification en compte, forcez le redémarrage du static pod :

```bash
sudo mv /etc/kubernetes/manifests/etcd.yaml /root/etcd.yaml.tmp
sleep 15
sudo mv /root/etcd.yaml.tmp /etc/kubernetes/manifests/etcd.yaml
```

</details>

**4.5 - 🩺 Si l'API Server ne revient pas**

Imaginez qu'après votre modification `kubectl` réponde *connection refused* pendant plus de trois
minutes. Sans utiliser `kubectl`, quelles commandes lanceriez-vous, dans quel ordre, pour trouver la
cause ? Et comment revenir à l'état d'avant la restauration ?

<details><summary>Correction</summary>

```bash
# 1. etcd tourne-t-il, ou redémarre-t-il en boucle (colonne ATTEMPT) ?
sudo crictl ps -a --name etcd

# 2. Que dit son dernier conteneur ?
sudo crictl logs $(sudo crictl ps -a --name etcd -q | head -1) 2>&1 | tail -20

# 3. Si le conteneur n'existe même pas : les fichiers de logs, et le kubelet
sudo tail -20 /var/log/pods/kube-system_etcd-*/etcd/*.log
sudo journalctl -u kubelet -n 30 --no-pager | grep -i etcd

# 4. Relire le manifeste : erreur de YAML, chemin incohérent ?
sudo grep -nE "data-dir|mountPath|path:" /etc/kubernetes/manifests/etcd.yaml
```

Pour revenir en arrière, on remet le manifeste sauvegardé en 4.3 : etcd repart sur
`/var/lib/etcd`, intact.

```bash
sudo cp /root/etcd.yaml.avant-restauration /etc/kubernetes/manifests/etcd.yaml
```

C'est tout l'intérêt de restaurer dans un nouveau répertoire et de sauvegarder le manifeste : on
peut toujours revenir en arrière. Le Lab 16 systématise ce diagnostic.

</details>

**4.6 - Variante : restaurer à l'emplacement d'origine**

Décrivez, puis appliquez si le temps le permet, la procédure de restauration **sans modifier** le
manifeste d'etcd, en restaurant directement dans `/var/lib/etcd`. Pourquoi faut-il d'abord arrêter
**tout** le plan de contrôle ? Pourquoi `mv` plutôt que `rm` ?

*(Si vous l'appliquez, remettez d'abord le manifeste d'origine sauvegardé en 4.3,
`/root/etcd.yaml.avant-restauration`, et attendez que le cluster réponde.)*

<details><summary>Correction</summary>

```bash
# 1. Arrêter tout le plan de contrôle : plus personne n'écrit dans etcd
sudo mv /etc/kubernetes/manifests /etc/kubernetes/manifests.bak
sleep 20
sudo crictl ps | grep -E "etcd|kube-apiserver"      # plus rien

# 2. Mettre l'ancien répertoire de côté, SANS le supprimer
sudo mv /var/lib/etcd /var/lib/etcd.old

# 3. Restaurer à l'emplacement d'origine
sudo etcdutl snapshot restore /opt/backup/etcd-snapshot.db --data-dir=/var/lib/etcd

# 4. Remettre les manifestes : le kubelet relance tout
sudo mv /etc/kubernetes/manifests.bak /etc/kubernetes/manifests
sleep 60
kubectl get nodes
```

Le plan de contrôle doit être arrêté pour qu'aucun composant n'écrive dans etcd pendant le
remplacement des données.

⚠️ **Ne supprimez jamais `/var/lib/etcd` avant d'avoir validé la restauration.** Un `rm -rf`
prématuré sur un snapshot corrompu, et il ne reste plus rien. `mv` est réversible, `rm` ne l'est pas.

</details>

---

## Partie 5 : Automatiser

**5.1 - Une sauvegarde planifiée sur le nœud**

Écrivez un script `/usr/local/bin/backup-etcd.sh` qui :

* crée un snapshot horodaté dans `/opt/backup/` (`etcd-AAAAMMJJ-HHMMSS.db`) ;
* le **vérifie** immédiatement ;
* supprime les snapshots de plus de 7 jours.

Lancez-le une fois, puis planifiez-le tous les jours à 2 h avec `cron`. Qu'est-ce que cette
automatisation ne fait **pas**, et qui compte autant que le reste ?

<details><summary>Correction</summary>

```bash
sudo tee /usr/local/bin/backup-etcd.sh <<'SCRIPT'
#!/bin/bash
set -euo pipefail

BACKUP_DIR=/opt/backup
RETENTION=7
FICHIER="${BACKUP_DIR}/etcd-$(date +%Y%m%d-%H%M%S).db"
mkdir -p "$BACKUP_DIR"

etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  snapshot save "$FICHIER"

# Vérifier immédiatement : une sauvegarde non vérifiée ne compte pas
etcdutl snapshot status "$FICHIER" --write-out=table

# Purger au-delà de la rétention
find "$BACKUP_DIR" -name 'etcd-*.db' -mtime +${RETENTION} -delete
echo "Sauvegarde terminée : $FICHIER"
SCRIPT

sudo chmod +x /usr/local/bin/backup-etcd.sh
sudo /usr/local/bin/backup-etcd.sh

echo '0 2 * * * root /usr/local/bin/backup-etcd.sh >> /var/log/backup-etcd.log 2>&1' \
  | sudo tee /etc/cron.d/backup-etcd
```

Ce que cette automatisation **ne fait pas** :

* **copier le snapshot hors du nœud** : une sauvegarde qui reste sur la machine qu'elle protège ne
  protège de rien. Il faut l'envoyer vers un stockage objet ou un serveur distant ;
* **sauvegarder `/etc/kubernetes/pki/`** (question 3.3) ;
* **tester la restauration** : une sauvegarde jamais restaurée est une hypothèse, pas une garantie.

</details>

**5.2 - Bonus : la même chose avec un CronJob**

Écrivez un CronJob `backup-etcd` dans `kube-system` qui fait la même sauvegarde tous les jours à 2 h.
Il doit tourner **sur le master** (seul nœud qui héberge etcd), y être autorisé malgré la taint du
plan de contrôle, utiliser le réseau du nœud pour joindre `127.0.0.1:2379`, et monter depuis le nœud
les certificats (lecture seule) et `/opt/backup`. Image : `registry.k8s.io/etcd`, dans la version
relevée en 1.1. Quelle est la faiblesse de cette approche ?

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
          nodeSelector:
            node-role.kubernetes.io/control-plane: ""
          tolerations:
          - key: node-role.kubernetes.io/control-plane
            operator: Exists
            effect: NoSchedule
          hostNetwork: true                    # pour joindre 127.0.0.1:2379 du nœud
          restartPolicy: OnFailure
          containers:
          - name: backup
            image: registry.k8s.io/etcd:3.x.y-0       # la version relevée en 1.1
            command:
            - etcdctl
            - --endpoints=https://127.0.0.1:2379
            - --cacert=/pki/etcd/ca.crt
            - --cert=/pki/etcd/server.crt
            - --key=/pki/etcd/server.key
            - snapshot
            - save
            - /backup/etcd-cronjob.db
            volumeMounts:
            - { name: pki,    mountPath: /pki,    readOnly: true }
            - { name: backup, mountPath: /backup }
          volumes:
          - name: pki
            hostPath: { path: /etc/kubernetes/pki }
          - name: backup
            hostPath: { path: /opt/backup, type: DirectoryOrCreate }
```

```bash
kubectl apply -f backup-etcd-cronjob.yaml
kubectl create job --from=cronjob/backup-etcd -n kube-system backup-test
kubectl logs -n kube-system job/backup-test
sudo ls -lh /opt/backup/
```

La faiblesse : **ce CronJob dépend du cluster qu'il sauvegarde**. Si l'API Server ou etcd est à
terre, aucune sauvegarde n'est déclenchée, au moment précis où l'on en aurait besoin. En
production, la sauvegarde d'etcd est pilotée depuis **l'extérieur** du cluster.

</details>

---

## 🧹 Nettoyage

```bash
kubectl delete cronjob backup-etcd -n kube-system --ignore-not-found
kubectl delete job backup-test -n kube-system --ignore-not-found
sudo ls -lh /opt/backup/
```

Conservez les snapshots de `/opt/backup/` : ils pourront servir de filet de sécurité au Lab 16.

## ✅ État attendu en fin de lab

* le cluster répond, et le namespace `apres-backup` n'existe plus ;
* etcd tourne sur les données restaurées (`/var/lib/etcd-restore`, ou `/var/lib/etcd` si vous avez
  fait la variante 4.6) ;
* `/opt/backup/` contient au moins un snapshot vérifié et une archive de la PKI ;
* la sauvegarde quotidienne est planifiée dans `/etc/cron.d/backup-etcd`.

---

## Points clés CKA

* Les paramètres de connexion se lisent dans `/etc/kubernetes/manifests/etcd.yaml` : **savoir les
  retrouver seul est l'exercice**.
* TLS mutuel : quatre options obligatoires, `--endpoints`, `--cacert`, `--cert`, `--key`.
  `context deadline exceeded` ou `x509` = une option manque.
* `etcdctl snapshot save` (en ligne) ; `etcdutl snapshot status` et `snapshot restore` (hors ligne).
* Restaurer dans un **nouveau** répertoire, puis faire pointer le **`hostPath`** du manifeste vers
  lui. Oublier le `hostPath` = un cluster vide.
* Sauvegarder le manifeste **hors** de `/etc/kubernetes/manifests/` avant de le modifier.
* Déplacer les manifestes arrête le plan de contrôle ; les remettre le relance.
* `mv`, jamais `rm`, tant que la restauration n'est pas validée.
* Une sauvegarde doit être **vérifiée**, **externalisée**, accompagnée de la **PKI**, et sa
  restauration **testée**.
