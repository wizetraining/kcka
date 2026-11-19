# LAB 02 - Cycle de vie : upgrade et gestion des nœuds

> **Cluster : `cluster-admin`** ⚠️ | **Durée : ~55 min**
> **Domaines CKA :** Cluster Architecture (25 %) - ***manage the lifecycle of clusters***,
> *implement and configure a highly available control plane*
> **Prérequis :** Lab 01 (cluster ADMIN fonctionnel).

Mettre à jour un cluster en production, sans coupure, est l'exercice d'administration le plus
classique - et l'un des plus représentés à l'examen. L'ordre des opérations n'est pas négociable.

## Objectifs

1. Connaître la **politique d'écart de versions** et vérifier la compatibilité.
2. Mettre à jour le **plan de contrôle**, puis les **workers**, un par un.
3. Maîtriser `cordon`, `drain`, `uncordon`.
4. Ajouter et retirer proprement un nœud.
5. Renouveler les **certificats** du cluster.

---

## Partie 1 : Avant de commencer

**1.1 - La politique d'écart de versions.** Que peut-on mettre à jour, et dans quel ordre ?

<details><summary>Réponse</summary>

| Composant | Contrainte par rapport à `kube-apiserver` |
| --- | --- |
| `kube-apiserver` | la référence |
| `kube-controller-manager`, `kube-scheduler` | au plus **1 mineure** en dessous |
| `kubelet` | au plus **3 mineures** en dessous, **jamais au-dessus** |
| `kube-proxy` | aligné sur le kubelet de son nœud |
| `kubectl` | **1 mineure** d'écart, dans un sens ou dans l'autre |

**Trois règles qui découlent de ce tableau :**

1. On met **toujours** le plan de contrôle à jour **en premier**. Un kubelet plus récent que son
   API Server n'est pas supporté.
2. On ne saute **jamais** une version mineure : 1.33 → 1.35 est interdit, il faut passer par 1.34.
   En revanche, les versions correctives (1.35.1 → 1.35.4) se sautent librement.
3. Sur un plan de contrôle à plusieurs nœuds, on met à jour un nœud à la fois.

</details>

**1.2 - État des lieux.**

<details><summary>Correction</summary>

```bash
kubectl get nodes
kubeadm version
kubectl version
kubectl get pods -A

# Y a-t-il des applications en cours ? (créons-en une pour mesurer l'impact)
kubectl create deployment web --image=nginx --replicas=4
kubectl expose deployment web --port=80
kubectl get pods -o wide
```

</details>

---

## Partie 2 : Mettre à jour le plan de contrôle

**Sur `master1`.**

**2.1 - Changer de dépôt.** C'est l'étape la plus souvent oubliée.

<details><summary>Correction</summary>

Le dépôt `pkgs.k8s.io` est organisé **par version mineure**. Tant que vous pointez sur `v1.36`,
aucune version 1.37 n'apparaîtra, quelle que soit la fréquence de vos `apt update`.

```bash
cat /etc/apt/sources.list.d/kubernetes.list

# Passer de v1.36 à v1.37
sudo sed -i 's|/v1.36/|/v1.37/|' /etc/apt/sources.list.d/kubernetes.list

curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.37/deb/Release.key \
  | sudo gpg --dearmor --yes -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

sudo apt-get update
sudo apt-cache madison kubeadm | head
```

> Adaptez les numéros de version à ce qui est réellement disponible dans votre environnement.
> La procédure est identique quelle que soit la version cible.

</details>

**2.2 - Mettre à jour le binaire `kubeadm`.**

<details><summary>Correction</summary>

```bash
VERSION=1.37.1-1.1          # format du paquet, cf. apt-cache madison

sudo apt-mark unhold kubeadm
sudo apt-get update && sudo apt-get install -y kubeadm=$VERSION
sudo apt-mark hold kubeadm

kubeadm version
```

🔎 **Piège CKA** - ne mettez **pas** `kubelet` à jour à cette étape. L'ordre est :
`kubeadm` → `kubeadm upgrade apply` → `kubelet` et `kubectl`. Inverser les deux derniers temps
laisse un kubelet plus récent que le plan de contrôle.

</details>

**2.3 - Planifier puis appliquer.**

<details><summary>Correction</summary>

```bash
# Que va-t-il se passer ? Aucune modification n'est faite.
sudo kubeadm upgrade plan
```

La sortie indique la version actuelle, la version cible et les composants concernés. Elle signale
aussi les éventuels avertissements de compatibilité.

```bash
# Appliquer (format vX.Y.Z, sans le suffixe de paquet)
sudo kubeadm upgrade apply v1.37.1
```

Cette commande, exécutée sur le **premier** nœud du plan de contrôle :

* vérifie l'état du cluster et sauvegarde les manifestes dans `/etc/kubernetes/tmp/` ;
* renouvelle les certificats du plan de contrôle ;
* remplace les manifestes de static pods dans `/etc/kubernetes/manifests/`, ce qui fait redémarrer
  `etcd`, `kube-apiserver`, `kube-controller-manager` et `kube-scheduler` un par un ;
* met à jour les addons : CoreDNS et kube-proxy.

⚠️ L'API Server est **brièvement indisponible** pendant la bascule. Les applications continuent de
tourner : les Pods ne dépendent pas de l'API Server pour s'exécuter, seulement pour être modifiés.

> Sur les **autres** nœuds du plan de contrôle d'un cluster HA, la commande est
> `sudo kubeadm upgrade node` - et non `upgrade apply`.

</details>

**2.4 - Mettre à jour `kubelet` et `kubectl`.**

<details><summary>Correction</summary>

Les bonnes pratiques veulent qu'on vidange le nœud, même s'il s'agit du master :

```bash
kubectl drain master1 --ignore-daemonsets
```

```bash
sudo apt-mark unhold kubelet kubectl
sudo apt-get update && sudo apt-get install -y kubelet=$VERSION kubectl=$VERSION
sudo apt-mark hold kubelet kubectl

sudo systemctl daemon-reload
sudo systemctl restart kubelet
sudo systemctl status kubelet --no-pager
```

```bash
kubectl uncordon master1
kubectl get nodes
```

```text
NAME      STATUS   ROLES           VERSION
master1   Ready    control-plane   v1.37.1      ← à jour
worker1   Ready    worker          v1.36.5      ← pas encore
worker2   Ready    worker          v1.36.5
```

</details>

---

## Partie 3 : Mettre à jour les workers

**Un nœud à la fois.** `worker1` d'abord, puis `worker2`.

**3.1 - Sur `worker1` : dépôt et `kubeadm`.**

<details><summary>Correction</summary>

```bash
sudo sed -i 's|/v1.35/|/v1.36/|' /etc/apt/sources.list.d/kubernetes.list
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.36/deb/Release.key \
  | sudo gpg --dearmor --yes -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
sudo apt-get update

sudo apt-mark unhold kubeadm
sudo apt-get install -y kubeadm=$VERSION
sudo apt-mark hold kubeadm
```

</details>

**3.2 - Depuis `master1` : vidanger `worker1`.**

<details><summary>Correction</summary>

```bash
kubectl drain worker1 --ignore-daemonsets --delete-emptydir-data

kubectl get nodes          # worker1 : Ready,SchedulingDisabled
kubectl get pods -o wide   # les Pods ont migré sur worker2
```

`drain` enchaîne deux actions : `cordon` (marquer le nœud comme non planifiable) puis **expulsion**
de tous les Pods, en respectant les PodDisruptionBudget (Lab 08).

| Option | Pourquoi elle est souvent nécessaire |
| --- | --- |
| `--ignore-daemonsets` | **presque toujours requise** : un Pod de DaemonSet ne peut pas être déplacé, le drain échouerait sans cette option |
| `--delete-emptydir-data` | requise si un Pod utilise un `emptyDir` - les données seront perdues, d'où la confirmation explicite |
| `--force` | supprime les Pods **non gérés par un contrôleur** (Pods nus) ; ils ne seront **pas** recréés |
| `--grace-period=<s>` | raccourcit le délai d'arrêt propre |
| `--timeout=5m` | abandonne au bout du délai au lieu d'attendre indéfiniment |

🔎 **Piège CKA** - un `drain` qui reste bloqué sans message est presque toujours dû à l'une de ces
trois causes : un DaemonSet (sans `--ignore-daemonsets`), un `emptyDir` (sans
`--delete-emptydir-data`), ou un **PodDisruptionBudget** qui ne peut pas être respecté. Lisez
attentivement le message, il nomme le Pod fautif.

```bash
# Si un PDB bloque :
kubectl get pdb -A
```

</details>

**3.3 - Sur `worker1` : appliquer la mise à jour.**

<details><summary>Correction</summary>

```bash
# Met à jour la configuration locale du kubelet (PAS "upgrade apply")
sudo kubeadm upgrade node

sudo apt-mark unhold kubelet kubectl
sudo apt-get update && sudo apt-get install -y kubelet=$VERSION kubectl=$VERSION
sudo apt-mark hold kubelet kubectl

sudo systemctl daemon-reload
sudo systemctl restart kubelet
```

</details>

**3.4 - Depuis `master1` : réintégrer le nœud.**

<details><summary>Correction</summary>

```bash
kubectl uncordon worker1
kubectl get nodes
```

⚠️ `uncordon` rend le nœud planifiable, mais **ne ramène pas** les Pods qui en étaient partis.
Kubernetes ne rééquilibre pas automatiquement la charge : `worker1` restera vide jusqu'au prochain
déploiement. Pour forcer un rééquilibrage : `kubectl rollout restart deployment/<nom>`.

</details>

**3.5** - Recommencez pour `worker2`, puis validez.

<details><summary>Correction</summary>

```bash
kubectl get nodes
kubectl get pods -A
kubectl version
```

**La procédure complète, à savoir réciter :**

```text
┌─ PLAN DE CONTRÔLE ────────────────────────────────┐
│ 1. changer le dépôt apt (version mineure)         │
│ 2. apt install kubeadm=<version>                  │
│ 3. kubeadm upgrade plan                           │
│ 4. kubeadm upgrade apply vX.Y.Z                   │
│ 5. drain master                                   │
│ 6. apt install kubelet kubectl ; restart kubelet  │
│ 7. uncordon master                                │
└───────────────────────────────────────────────────┘
┌─ CHAQUE WORKER, UN PAR UN ────────────────────────┐
│ 1. changer le dépôt apt                           │
│ 2. apt install kubeadm=<version>                  │
│ 3. kubectl drain <worker> --ignore-daemonsets     │
│ 4. kubeadm upgrade node        ← pas "apply"      │
│ 5. apt install kubelet kubectl ; restart kubelet  │
│ 6. kubectl uncordon <worker>                      │
└───────────────────────────────────────────────────┘
```

</details>

---

## Partie 4 : Gérer les nœuds

**4.1 - `cordon` seul.** Quelle différence avec `drain` ?

<details><summary>Correction</summary>

```bash
kubectl cordon worker2
kubectl get nodes          # Ready,SchedulingDisabled

kubectl run test --image=nginx        # ne sera pas planifié sur worker2
kubectl get pods -o wide

kubectl uncordon worker2
```

* `cordon` - **interdit les nouveaux** Pods. Les Pods existants continuent de tourner.
* `drain` - `cordon` **plus** expulsion des Pods existants.

`cordon` est l'outil du diagnostic : isoler un nœud suspect sans perturber ce qui y tourne déjà.

Techniquement, `cordon` pose `spec.unschedulable: true` sur le nœud, ainsi que la taint
`node.kubernetes.io/unschedulable:NoSchedule` :

```bash
kubectl get node worker2 -o jsonpath='{.spec.unschedulable}'
```

</details>

**4.2 - Retirer un nœud du cluster proprement.**

<details><summary>Correction</summary>

```bash
# Depuis master1
kubectl drain worker2 --ignore-daemonsets --delete-emptydir-data
kubectl delete node worker2

# Sur worker2 : remettre la machine à zéro
sudo kubeadm reset -f
sudo rm -rf /etc/cni/net.d /etc/kubernetes /var/lib/kubelet
sudo iptables -F && sudo iptables -t nat -F && sudo iptables -t mangle -F && sudo iptables -X
sudo ipvsadm -C 2>/dev/null
```

`kubeadm reset` ne nettoie ni les règles iptables, ni la configuration CNI : il le dit d'ailleurs
dans sa sortie. Sans ce nettoyage manuel, une nouvelle jonction hérite de règles réseau périmées
et produit des symptômes incompréhensibles.

</details>

**4.3 - Réintégrer le nœud.**

<details><summary>Correction</summary>

```bash
# Sur master1
kubeadm token create --print-join-command

# Sur worker2
sudo kubeadm join 10.10.10.10:6443 --token <TOKEN> --discovery-token-ca-cert-hash sha256:<HASH>

# Sur master1
kubectl get nodes
kubectl label node worker2 node-role.kubernetes.io/worker=
```

</details>

---

## Partie 5 : Certificats

Les certificats générés par kubeadm sont valables **un an**. Un cluster jamais mis à jour cesse
brutalement de fonctionner à leur expiration - incident réel et fréquent.

**5.1 - Vérifier les dates d'expiration.**

<details><summary>Correction</summary>

```bash
sudo kubeadm certs check-expiration
```

```text
CERTIFICATE                EXPIRES                  RESIDUAL TIME   EXTERNALLY MANAGED
admin.conf                 Nov 19, 2026 09:12 UTC   364d            no
apiserver                  Nov 19, 2026 09:12 UTC   364d            no
apiserver-etcd-client      Nov 19, 2026 09:12 UTC   364d            no
etcd-server                Nov 19, 2026 09:12 UTC   364d            no
...
CERTIFICATE AUTHORITY      EXPIRES                  RESIDUAL TIME
ca                         Nov 17, 2035 09:12 UTC   9y              ← la CA dure 10 ans
```

**Bonne nouvelle :** `kubeadm upgrade apply` renouvelle automatiquement les certificats. Un cluster
mis à jour au moins une fois par an n'expire jamais. C'est le meilleur argument en faveur d'un
cycle de mise à jour régulier.

</details>

**5.2 - Renouveler manuellement tous les certificats automatiquement.**

<details><summary>Correction</summary>

```bash
sudo kubeadm certs renew all

# Ou un seul certificat
sudo kubeadm certs renew apiserver

# Les static pods doivent redémarrer pour recharger les certificats.
# L'astuce : déplacer les manifestes puis les remettre.
sudo mv /etc/kubernetes/manifests /tmp/manifests
sleep 20
sudo mv /tmp/manifests /etc/kubernetes/manifests

# admin.conf contient un certificat embarqué : le recopier
sudo cp /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config

sudo kubeadm certs check-expiration
```

Le certificat du **kubelet** se renouvelle quant à lui tout seul, par l'API CSR
(`rotateCertificates: true` dans `/var/lib/kubelet/config.yaml`).

</details>

---

## Partie 6 : Plan de contrôle en haute disponibilité (Explication)

> Compétence CKA : *implement and configure a highly available control plane*.
> Les trois VM du lab ne permettent pas de monter un vrai cluster HA ; cette partie est à
> comprendre et à savoir expliquer.

<details><summary>Les deux topologies</summary>

**Topologie empilée (*stacked*)** - la plus répandue, et celle que produit kubeadm par défaut :

```text
      ┌────────── VIP / équilibreur : 10.10.10.100:6443 ──────────┐
      │                       │                       │
 ┌────┴─────┐           ┌─────┴────┐            ┌─────┴────┐
 │ master1  │           │ master2  │            │ master3  │
 │ apiserver│           │ apiserver│            │ apiserver│
 │ etcd     │◄─────────►│ etcd     │◄──────────►│ etcd     │
 └──────────┘           └──────────┘            └──────────┘
```

Chaque nœud héberge son API Server **et** un membre etcd. Simple, économique, mais la perte d'un
nœud fait perdre à la fois un API Server et un membre etcd.

**Topologie externe** - etcd tourne sur des machines dédiées. Plus résilient, plus coûteux
(6 machines au minimum).

**Les points clés :**

1. **Un nombre impair de membres etcd** (3, 5, 7). etcd utilise le consensus Raft : il lui faut
   une majorité stricte (*quorum*). Avec 3 membres, on tolère 1 panne. Avec 4 membres, on en
   tolère toujours 1 - le quatrième n'apporte rien et augmente la latence d'écriture.
2. **Un équilibreur en amont des API Servers**, avec une IP virtuelle. C'est le
   `controlPlaneEndpoint` de la configuration kubeadm, et il doit être défini **dès le premier
   `kubeadm init`** : l'ajouter après coup impose de régénérer les certificats.
3. **`kube-controller-manager` et `kube-scheduler` ne sont pas actifs partout** : ils élisent un
   *leader* via un objet `Lease`. Un seul travaille, les autres attendent.

```bash
kubectl get leases -n kube-system
```

4. Pour ajouter un nœud de plan de contrôle :

```bash
# Sur le premier master : téléverser les certificats
sudo kubeadm init phase upload-certs --upload-certs

# Sur le nouveau master
sudo kubeadm join 10.10.10.100:6443 \
  --token <TOKEN> \
  --discovery-token-ca-cert-hash sha256:<HASH> \
  --control-plane \
  --certificate-key <CLÉ>
```

C'est l'option `--control-plane` qui distingue cette jonction de celle d'un worker.

</details>

---

## Points clés CKA

* Le kubelet ne doit **jamais** être plus récent que l'API Server. Plan de contrôle d'abord.
* On ne saute **jamais** une version mineure.
* `kubeadm upgrade apply` sur le **premier** nœud du plan de contrôle ; `kubeadm upgrade node`
  partout ailleurs, workers compris.
* Changer le dépôt apt **avant** tout : il est organisé par version mineure.
* `cordon` interdit les nouveaux Pods ; `drain` vide en plus le nœud ; `uncordon` ne ramène rien.
* `--ignore-daemonsets` est presque toujours nécessaire. Un drain bloqué = DaemonSet, `emptyDir`
  ou PDB.
* Retirer un nœud : `drain` → `delete node` → `kubeadm reset` **et nettoyage des iptables**.
* Les certificats durent 1 an, la CA 10 ans. `kubeadm certs check-expiration` et
  `kubeadm certs renew all`. Un `upgrade apply` les renouvelle.
* etcd en nombre **impair** ; `controlPlaneEndpoint` à définir dès le premier `init`.
