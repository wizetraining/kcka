# LAB 00 - Prise en main des deux clusters

> **Clusters :** `cluster-app` **et** `cluster-admin` | **Durée : ~30 min**
> **Domaines CKA :** transverse - *understand extension interfaces (CNI, CSI, CRI)* ·
> Troubleshooting (30 %) - *diagnose problems with cluster components*
> **Prérequis :** aucun.

Cette formation s'appuie sur **deux clusters Kubernetes distincts**, qui ne servent pas à la même
chose. Ne les confondez jamais : chaque lab indique en en-tête celui sur lequel travailler.

| | **Cluster APP** | **Cluster ADMIN** |
| --- | --- | --- |
| **Rôle** | déployer et exploiter des applications | installer, mettre à jour, sauvegarder, casser, réparer |
| **État initial** | cluster v1.37.1 installé et outillé | trois VM avec containerd et les paquets Kubernetes v1.36.5, **aucun cluster initialisé** |
| **Dossier Vagrant** | `~/k8s-install` | `~/lab-admin-k8s` |
| **Machines Vagrant** (`vagrant ssh <machine>`) | `master`, `node01`, `node02`, `node03` | `master`, `worker1`, `worker2` |
| **Noms des nœuds** (nom d'hôte, `kubectl get nodes`) | `master-node`, `worker-node01` à `03` | `controlplane`, `worker1`, `worker2` |
| **Réseau privé** | `192.168.56.10` à `.13` | `10.10.10.10` à `.12` |
| **Ressources par VM** | 4 vCPU, 4 Go | 2 vCPU, 2 Go |
| **Contexte kubectl** | `cluster-app` | `cluster-admin` (créé au Lab 01) |
| **CNI** | Cilium | Calico (installé par vous au Lab 01) |
| **Peut-on le casser ?** | non : il porte vos applications | **oui, c'est fait pour** |

> ⚠️ **Repère de sécurité** : avant toute commande destructrice sur une VM, tapez `hostname -I`.
> Une adresse en `10.10.10.x` = cluster ADMIN. Une adresse en `192.168.56.x` = cluster APP.

> ⚠️ **Nom de machine ≠ nom de nœud.** Les deux clusters ont une machine Vagrant nommée `master` :
> c'est le **dossier** depuis lequel vous lancez `vagrant ssh master` qui décide du cluster. Dans
> `kubectl`, en revanche, on utilise le **nom du nœud** : `master-node` sur le cluster APP,
> `controlplane` sur le cluster ADMIN.

## Objectifs

1. Configurer `kubectl` pour le **cluster APP** et inventorier ce qui a été pré-installé.
2. Comprendre d'où viennent les composants du plan de contrôle (**static pods**).
3. Vérifier l'accès au **cluster ADMIN**, que vous installerez au Lab 01.
4. Monter la **boîte à outils `kubectl`** qui vous fera gagner des minutes le jour de l'examen.
5. Accéder au Dashboard **Headlamp** et s'entraîner à chercher dans la documentation officielle.

**Documentation utile :** [Composants de Kubernetes](https://kubernetes.io/docs/concepts/overview/components/) · [Organiser l'accès avec kubeconfig](https://kubernetes.io/docs/concepts/configuration/organize-cluster-access-kubeconfig/) · [Static Pods](https://kubernetes.io/docs/tasks/configure-pod-container/static-pod/) · [Aide-mémoire kubectl](https://kubernetes.io/docs/reference/kubectl/quick-reference/)

---

## Partie 1 : Le cluster APP

Le cluster applicatif a été déployé pour vous avec **Vagrant + VirtualBox** et **kubeadm**, afin de
ne pas consacrer la première heure de formation à une installation. Vous referez vous-même cette
installation au Lab 01, sur le cluster ADMIN.

**1.1 - Le contexte kubectl**

Votre `kubectl` est déjà configuré pour le cluster APP (fichier `~/.kube/config`). Listez les
contextes disponibles et identifiez le contexte courant. Renommez ensuite le contexte
`kubernetes-admin@kubernetes` en **`cluster-app`**. Pourquoi ce renommage sera-t-il indispensable
au Lab 01 ?

<details><summary>Correction</summary>

```bash
kubectl config get-contexts
kubectl config current-context                       # kubernetes-admin@kubernetes
kubectl config rename-context kubernetes-admin@kubernetes cluster-app
kubectl config get-contexts                          # l'astérisque marque le contexte courant
```

Un contexte associe trois éléments : un **cluster** (adresse de l'API Server et autorité de
certification), un **utilisateur** (certificat client) et, optionnellement, un **namespace**.

kubeadm donne le **même** nom par défaut (`kubernetes-admin@kubernetes`) à tous les clusters qu'il
installe. Au Lab 01, vous fusionnerez le kubeconfig du cluster ADMIN avec celui-ci : sans renommage,
les deux contextes porteraient le même nom et l'un écraserait l'autre.

⏱️ **Réflexe examen** - chaque tâche de l'examen commence par une commande
`kubectl config use-context <contexte>` à copier. **Exécutez-la systématiquement**, même si vous
pensez être déjà sur le bon cluster : une réponse juste sur le mauvais cluster vaut zéro point.

</details>

**1.2 - Les nœuds**

Listez les nœuds avec leurs adresses IP, leur version de Kubernetes, leur système d'exploitation et
leur runtime de conteneurs. Répondez ensuite :

* combien de nœuds de plan de contrôle et combien de workers ?
* quelle version de Kubernetes, et quel runtime ?
* d'où vient la colonne `ROLES` ?

<details><summary>Correction</summary>

```bash
kubectl get nodes -o wide
```

```text
NAME            STATUS   ROLES           AGE   VERSION   INTERNAL-IP     OS-IMAGE             CONTAINER-RUNTIME
master-node     Ready    control-plane   19m   v1.37.1   192.168.56.10   Ubuntu 24.04.3 LTS   containerd://2.4.0
worker-node01   Ready    worker          13m   v1.37.1   192.168.56.11   Ubuntu 24.04.3 LTS   containerd://2.4.0
worker-node02   Ready    worker          9m    v1.37.1   192.168.56.12   Ubuntu 24.04.3 LTS   containerd://2.4.0
worker-node03   Ready    worker          4m    v1.37.1   192.168.56.13   Ubuntu 24.04.3 LTS   containerd://2.4.0
```

1 nœud de plan de contrôle, 3 workers, Kubernetes v1.37.1, runtime **containerd**.

La colonne `ROLES` est déduite des labels `node-role.kubernetes.io/<rôle>` du nœud. Elle est
purement informative :

```bash
kubectl get nodes --show-labels | grep -o "node-role[^,]*"
```

</details>

**1.3 - Qu'est-ce qui tourne ?**

Listez tous les namespaces, puis tous les Pods de tous les namespaces. Pour chaque brique que vous
reconnaissez, indiquez son rôle et, le cas échéant, l'**interface d'extension** de Kubernetes
qu'elle implémente (CRI, CNI ou CSI).

<details><summary>Correction</summary>

```bash
kubectl get ns
kubectl get pods -A -o wide
```

| Namespace | Composant | Rôle | Interface |
| --- | --- | --- | --- |
| `kube-system` | `kube-apiserver`, `etcd`, `kube-scheduler`, `kube-controller-manager` | le plan de contrôle, en **static pods** | - |
| `kube-system` | `kube-proxy` | programme les règles de routage des Services sur chaque nœud | - |
| `kube-system` | `coredns` | le DNS interne du cluster | - |
| `kube-system` | `cilium`, `cilium-operator` | le réseau des Pods | **CNI** |
| `kube-system` | `metrics-server` | alimente `kubectl top` et l'autoscaling | - |
| `metallb-system` | `controller`, `speaker` | attribue de vraies IP aux Services `LoadBalancer` | - |
| `longhorn-system` | `longhorn-manager`, `csi-*` | le stockage bloc répliqué | **CSI** |
| `kube-system` | `my-headlamp` (release Helm) | l'interface web d'administration | - |
| *(hors cluster)* | `containerd`, sur chaque nœud | le runtime qui lance réellement les conteneurs | **CRI** |

Le contrôleur d'Ingress NGINX n'est **pas** pré-installé : vous l'installerez au Lab 10.

🔎 **Piège CKA** - les trois interfaces d'extension sont une compétence explicite du programme :
**CRI** = lancer un conteneur (containerd, CRI-O) ; **CNI** = donner une IP au Pod et router son
trafic (Cilium, Calico, Flannel) ; **CSI** = attacher et monter un volume (Longhorn, EBS, Ceph).
Kubernetes ne fait aucune de ces trois choses lui-même : il délègue.

</details>

**1.4 - D'où vient le plan de contrôle ?**

Les composants du plan de contrôle (`kube-apiserver`, `etcd`...) ne sont gérés par aucun Deployment.
Vérifiez-le, puis connectez-vous au master du cluster APP et trouvez le répertoire d'où le kubelet
les démarre. Retrouvez enfin l'option du kubelet qui désigne ce répertoire.

<details><summary>Correction</summary>

```bash
kubectl get pods -n kube-system -o wide | grep master-node
kubectl get pod -n kube-system kube-apiserver-master-node -o jsonpath='{.metadata.ownerReferences[0].kind}'; echo
# Node : ce Pod n'appartient à aucun contrôleur, mais au nœud lui-même

cd ~/k8s-install
vagrant ssh master            # le master du cluster APP
hostname -I                   # 192.168.56.10 : vous êtes bien sur le cluster APP
sudo ls -l /etc/kubernetes/manifests/
sudo grep staticPodPath /var/lib/kubelet/config.yaml
exit
```

Le **kubelet** du master surveille `/etc/kubernetes/manifests/`. Tout fichier YAML déposé là est
démarré directement par le kubelet, **sans passer par l'API Server** : c'est un **static pod**. C'est
ce qui permet de démarrer l'API Server elle-même. Les Pods visibles dans `kubectl get pods` n'en sont
que des **reflets** (*mirror pods*).

Retenez ce mécanisme : il est au cœur des Labs 01, 03 et 16.

</details>

**1.5 - 🩺 L'API Server va-t-elle bien ?**

Sans vous connecter au master, vérifiez l'état de santé de l'API Server et de ses dépendances, puis
affichez les 15 événements les plus récents du cluster, tous namespaces confondus.

<details><summary>Correction</summary>

```bash
kubectl cluster-info
kubectl get --raw='/readyz?verbose' | tail -5        # readyz check passed
kubectl get --raw='/livez?verbose'  | tail -3
kubectl get events -A --sort-by=.lastTimestamp | tail -15
```

`/readyz` liste chaque vérification interne de l'API Server, dont **etcd** : c'est le moyen le plus
rapide de savoir si le plan de contrôle est sain. Les événements, eux, ne sont conservés qu'**une
heure** par défaut.

</details>

---

## Partie 2 : Le cluster ADMIN

Le second environnement est constitué de trois machines Ubuntu : `master` (nom d'hôte
`controlplane`, 10.10.10.10), `worker1` (10.10.10.11) et `worker2` (10.10.10.12). Le système, le
runtime containerd et les paquets `kubeadm`, `kubelet` et `kubectl` en v1.36.5 ont été installés
par Vagrant, mais **aucun cluster n'a été initialisé** : ce sera l'objet du Lab 01.

**2.1 - Vérifier l'accès**

Placez-vous dans le dossier Vagrant du cluster ADMIN, vérifiez que les trois VM sont démarrées,
puis connectez-vous à la machine `master`. Contrôlez :

* que vous êtes sur la bonne machine (nom d'hôte et adresse IP) ;
* quelle version des outils Kubernetes est installée ;
* qu'**aucun** cluster ne tourne encore. Dans quel état est le service `kubelet`, et est-ce normal ?

<details><summary>Correction</summary>

```bash
cd ~/lab-admin-k8s
vagrant status                # master, worker1, worker2 : running
vagrant ssh master

# Sur la VM :
hostname                      # controlplane  (machine Vagrant "master", nœud "controlplane")
hostname -I                   # 10.0.2.15 10.10.10.10 : la seconde adresse désigne le cluster ADMIN
kubeadm version -o short      # v1.36.5
kubectl version --client      # v1.36.5
kubectl get nodes             # ... connection to the server localhost:8080 was refused
systemctl is-active containerd    # active : le runtime est prêt
systemctl status kubelet --no-pager   # activating (auto-restart)
exit
```

`kubectl` est installé mais ne connaît aucun cluster (pas de kubeconfig) : il tente
`localhost:8080` par défaut. Le kubelet redémarre en boucle faute de configuration : c'est
**normal** tant que `kubeadm init` n'a pas été lancé (Lab 01).

Notez aussi les **deux** adresses de chaque VM : `10.0.2.15`, l'interface NAT de Vagrant, identique
sur toutes les machines, et `10.10.10.x`, le réseau privé du cluster. Cette dualité aura son
importance au Lab 01.

</details>

> ⚠️ **Règle de la formation** : le cluster ADMIN est fait pour être cassé, restauré et cassé de
> nouveau. Le cluster APP ne l'est **pas** : il porte les applications que vous construirez à
> partir du Lab 04.

---

## Partie 3 : La boîte à outils kubectl

L'examen CKA dure 2 heures pour 15 à 20 tâches. **Vous n'avez pas le temps d'écrire du YAML à la
main.** Cette partie vaut autant que n'importe quel concept Kubernetes.

**3.1 - Alias et complétion**

Vérifiez que l'alias `k`, la complétion et la variable `$do` sont disponibles dans votre shell
(`k get nodes`, puis `echo $do`). S'ils manquent, ajoutez-les à votre `~/.bashrc`.

<details><summary>Correction - le contenu attendu dans ~/.bashrc (déjà fait)</summary>

```bash
# Complétion et alias
source <(kubectl completion bash)
alias k=kubectl
complete -o default -F __start_kubectl k

# Le raccourci qui sert à chaque tâche de l'examen
export do="--dry-run=client -o yaml"
export now="--force --grace-period=0"      # suppression immédiate

# Changer de namespace par défaut
alias kn='kubectl config set-context --current --namespace'
```

Rechargez : `source ~/.bashrc`

</details>

**3.2 - Générer du YAML au lieu de l'écrire**

**Sans rien créer dans le cluster**, produisez dans des fichiers :

* `pod.yaml` : un Pod `nginx`, image `public.ecr.aws/wizetraining/nginx:latest` ;
* `deploy.yaml` : un Deployment `web` de 3 réplicas avec la même image ;
* `svc.yaml` : un Service qui expose ce Deployment sur le port 80 vers le port 8080 des conteneurs.

Le troisième pose un problème : lequel, et comment le contourner ?

<details><summary>Correction</summary>

```bash
k run nginx --image=public.ecr.aws/wizetraining/nginx:latest $do > pod.yaml
k create deployment web --image=public.ecr.aws/wizetraining/nginx:latest --replicas=3 $do > deploy.yaml
k create service clusterip web --tcp=80:8080 $do > svc.yaml
```

`kubectl expose deployment web` aurait besoin que le Deployment **existe** dans le cluster pour lire
ses labels. Avec `kubectl create service`, on génère le Service sans dépendance : il suffit ensuite
de vérifier que son selector (`app: web`) correspond bien aux labels du Deployment.

Presque tout se génère de la même façon :

```bash
k create ns dev $do
k create configmap app-config --from-literal=KEY=value $do
k create secret generic db-secret --from-literal=password=s3cr3t $do
k create job hello --image=public.ecr.aws/wizetraining/busybox:latest $do -- echo hello
k create cronjob hello --image=public.ecr.aws/wizetraining/busybox:latest --schedule="*/5 * * * *" $do -- echo hello
k create role dev --verb=get,list --resource=pods $do
k create rolebinding dev --role=dev --user=alice $do
k create ingress web --rule="app.example.com/*=web:80" $do
```

⏱️ **Réflexe examen** - `kubectl run` ne crée **qu'un Pod**. Pour un Deployment, c'est
`kubectl create deployment`. Confondre les deux est l'erreur la plus fréquente en début d'examen.

</details>

**3.3 - `kubectl explain`, votre documentation hors ligne**

Sans ouvrir de navigateur, retrouvez :

* les champs d'une *toleration* dans la spécification d'un Pod ;
* le type attendu par le champ `periodSeconds` d'une sonde de vie (`livenessProbe`) ;
* tous les champs d'un Deployment, sous forme d'arborescence.

<details><summary>Correction</summary>

```bash
k explain pod.spec.tolerations
k explain pod.spec.containers.livenessProbe.periodSeconds     # <integer>
k explain deployment --recursive | less
```

`kubectl explain` interroge le schéma de **votre** cluster : la réponse correspond exactement à sa
version, y compris pour les ressources ajoutées par des extensions (Labs 10 et 15).

</details>

**3.4 - Extraire une valeur précise**

Affichez :

* uniquement les noms des Pods du namespace `kube-system`, sur une ligne ;
* uniquement l'image du conteneur du Pod `etcd-master-node` ;
* un tableau `NOM` / `IMAGE` / `NŒUD` de tous les Pods de `kube-system` ;
* les Pods de `kube-system` triés par date de création.

<details><summary>Correction</summary>

```bash
k get pods -n kube-system -o jsonpath='{.items[*].metadata.name}'; echo
k get pod etcd-master-node -n kube-system -o jsonpath='{.spec.containers[0].image}'; echo
k get pods -n kube-system \
  -o custom-columns=NOM:.metadata.name,IMAGE:.spec.containers[0].image,NOEUD:.spec.nodeName
k get pods -n kube-system --sort-by=.metadata.creationTimestamp
```

Beaucoup de tâches d'examen demandent d'**écrire un résultat dans un fichier** :
`k get ... -o jsonpath='...' > /opt/reponse.txt`. Ces quatre formes couvrent la quasi-totalité des
cas.

</details>

**3.5 - Configurer `vim` pour le YAML**

Le YAML ne pardonne pas l'indentation, et les tabulations y sont interdites. Configurez `vim` pour
qu'une tabulation produise 2 espaces et que les numéros de ligne s'affichent.

<details><summary>Correction - ~/.vimrc</summary>

```vim
set expandtab
set tabstop=2
set shiftwidth=2
set number
```

</details>

---

## Partie 4 : Le Dashboard Headlamp

Le projet historique [Kubernetes Dashboard](https://github.com/kubernetes-retired/dashboard) a été
archivé au profit de [Headlamp](https://github.com/kubernetes-sigs/headlamp), désormais projet du
SIG UI de Kubernetes. C'est Headlamp qui est installé sur le cluster APP.

**4.1 - Se connecter**

Lancez le script `access-dashboard.sh` du dossier du cluster APP : il génère un token temporaire et
ouvre un tunnel. **Ne fermez pas ce terminal.** Copiez le token affiché, ouvrez
[http://localhost:8080](http://localhost:8080), collez-le et validez. Explorez les nœuds, les Pods,
leurs logs et leurs événements.

```bash
cd ~/k8s-install/
./access-dashboard.sh
```

![Dashboard Headlamp](../images/headlamp-dashboard.png)

<details><summary>Comment le token est-il généré ?</summary>

```bash
kubectl -n kube-system create token my-headlamp --duration=8h
```

C'est un **token de ServiceAccount** à durée de vie limitée, émis par l'API `TokenRequest`. Vous
reverrez ce mécanisme au Lab 13. Les droits visibles dans Headlamp sont exactement ceux de ce
ServiceAccount.

</details>

---

## Partie 5 : La documentation pendant l'examen

Le jour du CKA, vous disposez d'**un seul** onglet de navigateur, limité à `kubernetes.io/docs`,
`kubernetes.io/blog` et, pour certaines tâches, à la documentation du projet concerné.

**5.1 - Chercher vite**

Chronométrez-vous : en **moins de 5 minutes** au total, trouvez dans `kubernetes.io/docs`, avec la
barre de recherche du site, une page contenant un exemple YAML pour chacun de ces besoins. Notez
leur chemin dans le menu.

1. une NetworkPolicy ;
2. une sonde de vie (*liveness probe*) ;
3. la procédure de mise à jour d'un cluster kubeadm ;
4. la sauvegarde de etcd ;
5. un Gateway et un HTTPRoute.

<details><summary>Correction</summary>

| Besoin | Chemin dans la documentation |
| --- | --- |
| NetworkPolicy | Concepts → Services, Load Balancing, and Networking → Network Policies |
| Sonde de vie | Tasks → Configure Pods and Containers → Configure Liveness, Readiness and Startup Probes |
| Mise à jour kubeadm | Tasks → Administer a Cluster → Administration with kubeadm → Upgrading kubeadm clusters |
| Sauvegarde etcd | Tasks → Administer a Cluster → Operating etcd clusters for Kubernetes |
| Gateway / HTTPRoute | Concepts → Services, Load Balancing, and Networking → Gateway API |

⏱️ **Réflexe examen** - copiez l'exemple YAML de la documentation, puis adaptez-le : c'est plus
rapide et plus fiable que d'écrire de mémoire.

</details>

---

## ✅ État attendu en fin de lab

* le contexte du cluster APP s'appelle `cluster-app` ;
* l'alias `k` et la variable `$do` fonctionnent ;
* vous accédez en SSH aux trois VM du cluster ADMIN depuis `~/lab-admin-k8s` ;
* vous accédez à Headlamp.

---

## Points clés CKA

* Deux clusters, deux postures : **consommateur** de plateforme (APP) et **constructeur** de
  plateforme (ADMIN). `hostname -I` avant toute commande destructrice.
* Un contexte = cluster + utilisateur + namespace. `kubectl config use-context` au début de chaque
  tâche.
* Le plan de contrôle d'un cluster kubeadm vit dans `/etc/kubernetes/manifests/`, démarré par le
  kubelet sous forme de **static pods**.
* **CRI / CNI / CSI** : trois points d'extension, trois responsabilités distinctes.
* `kubectl get --raw='/readyz?verbose'` : l'état de santé de l'API Server en une commande.
* `--dry-run=client -o yaml`, `kubectl explain`, `jsonpath` et `custom-columns` décident si vous
  finissez l'examen dans le temps imparti.
