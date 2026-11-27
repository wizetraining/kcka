# LAB 01 - Installation d'un cluster avec kubeadm

> **Cluster : `cluster-admin`** ⚠️ | **Durée : ~60 min**
> **Domaines CKA :** Cluster Architecture, Installation & Configuration (25 %) - *prepare underlying
> infrastructure for installing a Kubernetes cluster*, *create and manage Kubernetes clusters using
> kubeadm*, *understand extension interfaces (CNI, CSI, CRI)*
> **Prérequis :** Lab 00 (accès SSH aux trois VM du cluster ADMIN).

| Machine Vagrant | Nom d'hôte = nom du nœud | IP privée | Rôle | Ressources | Accès |
| --- | --- | --- | --- | --- | --- |
| `master` | **`controlplane`** | 10.10.10.10 | plan de contrôle | 2 vCPU / 2 Go | `vagrant ssh master` |
| `worker1` | `worker1` | 10.10.10.11 | worker | 2 vCPU / 2 Go | `vagrant ssh worker1` |
| `worker2` | `worker2` | 10.10.10.12 | worker | 2 vCPU / 2 Go | `vagrant ssh worker2` |

> La machine Vagrant `master` s'appelle **`controlplane`** une fois connecté : c'est ce nom que
> porteront le nœud et ses static pods (`etcd-controlplane`, `kube-apiserver-controlplane`...).

> ⚠️ **Tout ce lab se déroule en SSH sur les VM du cluster ADMIN, depuis le dossier
> `~/lab-admin-k8s`.** Le dossier `~/k8s-install` est celui du cluster APP : une commande
> `kubeadm init` lancée par erreur sur son master détruirait votre cluster applicatif.
> Vérifiez avec `hostname -I` (adresse en `10.10.10.x`) avant chaque étape.

Le cluster APP a été installé pour vous. Ici, vous construisez le cluster ADMIN **vous-même**, avec
l'outil officiel `kubeadm` : c'est une tâche classique de l'examen, et la meilleure façon de
comprendre ce qui se cache derrière un cluster qui « marche ».

## Objectifs

1. Vérifier que l'infrastructure est prête : noms, swap, noyau, réseau, ports.
2. Vérifier le runtime de conteneurs (**CRI**) et l'outil `crictl`.
3. Vérifier et bloquer les paquets `kubeadm`, `kubelet` et `kubectl` (**v1.36**), et fixer l'adresse
   annoncée par chaque nœud.
4. Initialiser le plan de contrôle avec `kubeadm init` et comprendre ce qu'il a produit.
5. Installer un plugin réseau (**CNI**) : Calico.
6. Joindre les workers et **valider** le cluster.

**Documentation utile :** [Installer kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/) · [Créer un cluster avec kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/) · [Runtimes de conteneurs](https://kubernetes.io/docs/setup/production-environment/container-runtimes/) · [Ports et protocoles](https://kubernetes.io/docs/reference/networking/ports-and-protocols/) · [Calico - quickstart](https://docs.tigera.io/calico/latest/getting-started/kubernetes/quickstart)

---

## Partie 1 : Vérifier l'infrastructure (préparée pour vous)

> Compétence CKA : *prepare underlying infrastructure for installing a Kubernetes cluster*.

Les étapes de cette partie ont été réalisées lors de la création des VM. Le jour de l'examen, vous
devrez savoir **les vérifier**, et **les refaire** si une machine n'est pas prête. Pour chaque
question, la correction donne la vérification **et** la procédure qui a été appliquée.

**1.1 - Noms et identité des machines**

Sur **chacune** des trois machines, vérifiez :

* son nom d'hôte : il deviendra le **nom du nœud** dans Kubernetes. Attention, il ne correspond pas
  forcément au nom de la machine Vagrant ;
* qu'elle résout le nom des deux autres (fichier `/etc/hosts`) et peut les joindre par `ping` ;
* qu'elle résout **son propre** nom vers son adresse du réseau privé `10.10.10.x` ;
* que son identifiant matériel `product_uuid` est différent de celui des deux autres.

Pourquoi la résolution de son **propre** nom compte-t-elle pour Kubernetes ?

<details><summary>Correction</summary>

```bash
cd ~/lab-admin-k8s
vagrant ssh master

hostname                                   # controlplane   (sur worker1 : worker1, sur worker2 : worker2)
grep cluster-admin /etc/hosts
# 10.10.10.10 controlplane.wizetraining.local controlplane # cluster-admin
# 10.10.10.11 worker1.wizetraining.local worker1 # cluster-admin
# 10.10.10.12 worker2.wizetraining.local worker2 # cluster-admin
ping -c1 worker1 && ping -c1 worker2
getent ahostsv4 "$(hostname)" | head -3    # doit contenir l'adresse 10.10.10.x du nœud
sudo cat /sys/class/dmi/id/product_uuid    # à comparer entre les trois machines
```

Pour savoir quelle adresse annoncer, le kubelet **résout le nom du nœud**. S'il n'obtient qu'une
adresse de boucle locale (Vagrant ajoute une ligne `127.0.2.1 <nom>`), il se rabat sur l'IP de
l'interface qui porte la route par défaut. Sur une VM Vagrant, c'est l'interface NAT `10.0.2.15`,
**identique sur toutes les machines** : le cluster démarrerait, mais `kubectl logs` et
`kubectl exec` vers les workers échoueraient, et le réseau entre nœuds serait mal configuré. Vous
fixerez en plus l'adresse du kubelet explicitement en 3.3 : deux précautions valent mieux qu'une.

Pour mémoire, les entrées ajoutées par Vagrant sur chaque machine :

```bash
cat <<'HOSTS' | sudo tee -a /etc/hosts
10.10.10.10 controlplane.wizetraining.local controlplane
10.10.10.11 worker1.wizetraining.local worker1
10.10.10.12 worker2.wizetraining.local worker2
HOSTS
```

🔎 **Piège CKA** - des VM **clonées** peuvent partager le même nom d'hôte, la même adresse MAC ou le
même `product_uuid`. Kubernetes les identifie alors comme un même nœud : le second écrase le
premier, et le cluster devient incohérent sans message clair.

</details>

**1.2 - Le swap**

Vérifiez que le swap est **désactivé** sur les trois machines, et qu'il ne sera **pas** réactivé au
prochain redémarrage. Pourquoi Kubernetes l'exige-t-il ?

<details><summary>Correction</summary>

```bash
free -h | grep -i swap          # Swap: 0B
swapon --show                   # aucune sortie
grep -i swap /etc/fstab         # ligne absente ou commentée (#)
```

Pour mémoire, la préparation appliquée :

```bash
sudo swapoff -a
sudo sed -i '/ swap / s/^/#/' /etc/fstab
```

**Pourquoi ?** Le scheduler place les Pods en fonction de la mémoire disponible. Si le noyau peut
déplacer des pages vers le disque, les garanties de ressources (Lab 12) et le mécanisme d'expulsion
n'ont plus de sens, et les performances deviennent imprévisibles. Par défaut, le kubelet **refuse de
démarrer** si le swap est actif.

⏱️ **Réflexe examen** - « le kubelet ne démarre pas » : vérifiez le swap. C'est l'une des causes les
plus fréquentes (Lab 16, Panne 2).

</details>

**1.3 - Les modules du noyau et le réseau**

Vérifiez sur les trois machines :

* que les modules `overlay` et `br_netfilter` sont chargés, et le seront au démarrage ;
* que les paramètres `net.ipv4.ip_forward`, `net.bridge.bridge-nf-call-iptables` et
  `net.bridge.bridge-nf-call-ip6tables` valent `1`.

À quoi sert chacun d'eux ?

<details><summary>Correction</summary>

```bash
lsmod | grep -E 'overlay|br_netfilter'
cat /etc/modules-load.d/containerd.conf
sysctl net.ipv4.ip_forward net.bridge.bridge-nf-call-iptables net.bridge.bridge-nf-call-ip6tables
```

Pour mémoire, la préparation appliquée :

```bash
cat <<'MOD' | sudo tee /etc/modules-load.d/containerd.conf
overlay
br_netfilter
MOD
sudo modprobe overlay
sudo modprobe br_netfilter

cat <<'SYSCTL' | sudo tee /etc/sysctl.d/99-kubernetes-cri.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
SYSCTL
sudo sysctl --system
```

| Élément | Rôle |
| --- | --- |
| `overlay` | le système de fichiers en couches utilisé par containerd pour les images |
| `br_netfilter` | fait passer le trafic des ponts réseau par iptables : sans lui, les règles des Services ne s'appliquent pas |
| `ip_forward` | autorise le routage entre interfaces, indispensable au trafic entre Pods |

</details>

**1.4 - Les ports**

À l'aide de la page *Ports and Protocols* de la documentation, listez les ports que doivent laisser
passer le master et les workers. Vérifiez ensuite sur `master` que le pare-feu ne bloquera rien et
qu'aucun service n'occupe déjà le port de l'API Server.

<details><summary>Correction</summary>

| Nœud | Port | Protocole | Composant |
| --- | --- | --- | --- |
| master | **6443** | TCP | **kube-apiserver** : le port à connaître par cœur |
| master | 2379-2380 | TCP | etcd (clients et pairs) |
| master | 10250 | TCP | API du kubelet |
| master | 10257 | TCP | kube-controller-manager |
| master | 10259 | TCP | kube-scheduler |
| workers | 10250 | TCP | API du kubelet |
| workers | 30000-32767 | TCP | plage des Services **NodePort** |

```bash
sudo ufw status               # inactive sur ces VM de lab
sudo ss -tlnp | grep 6443     # aucune sortie : le port est libre
```

Le CNI ajoute ses propres besoins : BGP en 179/TCP et VXLAN en 4789/UDP pour Calico, VXLAN en
8472/UDP pour Cilium ou Flannel.

</details>

---

## Partie 2 : Vérifier le runtime de conteneurs (préparé pour vous)

> Compétence CKA : *understand extension interfaces such as CNI, CSI, and CRI*.

Kubernetes ne lance pas les conteneurs lui-même : le kubelet délègue à un runtime, via l'interface
**CRI**. Le runtime **containerd** a été installé sur les trois machines.

**2.1 - containerd**

Vérifiez sur les trois machines que containerd est **actif** et **activé au démarrage**, relevez sa
version, puis vérifiez dans sa configuration qu'il utilise le pilote de cgroups `systemd`.
Pourquoi ce dernier point est-il critique ?

<details><summary>Correction</summary>

```bash
systemctl is-active containerd && systemctl is-enabled containerd
containerd --version
sudo grep SystemdCgroup /etc/containerd/config.toml      # SystemdCgroup = true
```

Pour mémoire, l'installation appliquée :

```bash
sudo apt-get update && sudo apt-get install -y containerd
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml >/dev/null
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
sudo systemctl restart containerd && sudo systemctl enable containerd
```

🔎 **Piège CKA - la panne la plus sournoise d'une installation manuelle.** Ubuntu utilise `systemd`
pour gérer les cgroups. Si containerd utilise `cgroupfs` alors que le kubelet utilise `systemd`,
deux gestionnaires se disputent la même arborescence : les Pods démarrent, puis meurent de façon
erratique, et le nœud oscille entre `Ready` et `NotReady` sous charge. **Les deux doivent utiliser
`systemd`.**

</details>

**2.2 - crictl**

`crictl` est l'outil en ligne de commande de l'interface CRI. Sur la machine `master`, vérifiez qu'il est
configuré pour dialoguer avec containerd (fichier `/etc/crictl.yaml`), puis affichez la version du
runtime et la liste des conteneurs. Si le fichier est absent, créez-le.

<details><summary>Correction</summary>

```bash
cat /etc/crictl.yaml
sudo crictl version
sudo crictl ps -a          # vide : aucun conteneur Kubernetes pour l'instant
```

Le fichier créé par Vagrant ne contient que la ligne `runtime-endpoint`, ce qui suffit. Une version
complète, qui évite aussi les avertissements sur l'endpoint des images :

```bash
cat <<'CRI' | sudo tee /etc/crictl.yaml
runtime-endpoint: unix:///run/containerd/containerd.sock
image-endpoint: unix:///run/containerd/containerd.sock
timeout: 10
debug: false
CRI
```

Sans ce fichier, `crictl` cherche le runtime à tâtons et affiche un avertissement à chaque appel.

| Commande | Équivalent Docker |
| --- | --- |
| `crictl ps` / `crictl ps -a` | `docker ps` / `docker ps -a` |
| `crictl pods` | (les *sandboxes* de Pods, sans équivalent) |
| `crictl images` | `docker images` |
| `crictl logs <id>` | `docker logs` |
| `crictl exec -it <id> sh` | `docker exec` |

**Pourquoi c'est au programme :** quand l'API Server est à terre, `kubectl` ne répond plus.
`crictl` dialogue directement avec le runtime du nœud : c'est votre seul moyen de voir ce qui tourne
(Lab 16).

</details>

---

## Partie 3 : Les paquets Kubernetes (installés pour vous)

**3.1 - Les paquets et le dépôt**

Le provisionnement Vagrant a déjà installé `kubeadm`, `kubelet` et `kubectl`. Sur **les trois
machines**, vérifiez :

* la version de chacun des trois outils ;
* le dépôt `apt` déclaré dans `/etc/apt/sources.list.d/kubernetes.list`, et le fichier de clé de
  signature qu'il utilise ;
* les versions de `kubeadm` disponibles dans ce dépôt ;
* si les trois paquets sont **bloqués** contre les mises à jour automatiques.

Corrigez ce qui doit l'être. *(La page « Installing kubeadm » de la documentation donne la
procédure complète.)*

<details><summary>Correction</summary>

```bash
kubeadm version -o short                    # v1.36.5
kubelet --version                           # Kubernetes v1.36.5
kubectl version --client                    # v1.36.5

cat /etc/apt/sources.list.d/kubernetes.list
# deb [signed-by=/etc/apt/keyrings/kubernetes-1-36-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.36/deb/ /
apt-cache madison kubeadm | head -3         # 1.36.x-1.1

apt-mark showhold                           # vide : les paquets ne sont PAS bloqués
sudo apt-mark hold kubelet kubeadm kubectl
apt-mark showhold                           # kubeadm kubectl kubelet
```

Pour mémoire, l'installation appliquée par Vagrant :

```bash
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.36/deb/Release.key \
  | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-1-36-apt-keyring.gpg
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-1-36-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.36/deb/ /' \
  | sudo tee /etc/apt/sources.list.d/kubernetes.list
sudo apt-get update
sudo apt-get install -y kubelet=1.36.5-1.1 kubeadm=1.36.5-1.1 kubectl=1.36.5-1.1 kubernetes-cni
```

🔎 **Piège CKA** - sans `apt-mark hold`, un `apt upgrade` de routine peut mettre Kubernetes à jour
**sans** suivre la procédure (Lab 02). Un kubelet monté en version de façon sauvage est l'une des
meilleures façons de casser un cluster en production.

Le dépôt est organisé **par version mineure** (`/v1.36/`) : pour passer en 1.37, il faudra changer
de dépôt. C'est la première étape du Lab 02, et la plus souvent oubliée.

</details>

**3.2 - L'état du kubelet**

Affichez l'état du service kubelet et ses dernières lignes de journal. Que constatez-vous ? Est-ce
une panne ?

<details><summary>Correction</summary>

```bash
systemctl status kubelet --no-pager      # activating (auto-restart)
sudo journalctl -u kubelet -n 5 --no-pager
# ... failed to load Kubelet config file /var/lib/kubelet/config.yaml ...
```

**C'est normal.** Le kubelet démarre, ne trouve pas sa configuration, s'arrête, et systemd le
relance en boucle. C'est `kubeadm init` (sur le master) ou `kubeadm join` (sur les workers) qui
écrira cette configuration.

</details>

**3.3 - L'adresse annoncée par le kubelet**

Chaque VM possède deux interfaces : `eth0`, l'interface NAT de Vagrant (`10.0.2.15`, la même sur
toutes les machines), et `eth1`, le réseau privé du cluster (`10.10.10.x`). Sur **chacune** des trois
machines, imposez au kubelet d'annoncer son adresse `10.10.10.x`, avec l'option `--node-ip`.

Les paquets Kubernetes prévoient pour cela le fichier `/etc/default/kubelet` et sa variable
`KUBELET_EXTRA_ARGS`. Vérifiez dans l'unité systemd du kubelet que ce fichier est bien lu.

<details><summary>Correction</summary>

```bash
ip -4 -brief addr                      # eth0 10.0.2.15/24   eth1 10.10.10.10/24

# Sur controlplane (adapter : 10.10.10.11 sur worker1, 10.10.10.12 sur worker2)
echo 'KUBELET_EXTRA_ARGS="--node-ip=10.10.10.10"' | sudo tee /etc/default/kubelet

systemctl cat kubelet | grep -i EnvironmentFile
# EnvironmentFile=-/etc/default/kubelet
```

Inutile de redémarrer le kubelet maintenant : `kubeadm init` et `kubeadm join` le redémarreront
avec cette option. Vous vérifierez le résultat en 6.3, dans la colonne `INTERNAL-IP` de
`kubectl get nodes -o wide`.

🔎 **Piège CKA** - sur toute machine à plusieurs interfaces (VM Vagrant, serveur avec un réseau
d'administration et un réseau de production), l'adresse du nœud doit être **choisie**, pas
devinée : `--node-ip` pour le kubelet, `--apiserver-advertise-address` pour l'API Server (4.1),
et la détection d'adresse du CNI (5.1).

</details>

---

## Partie 4 : Initialiser le plan de contrôle

**Sur la machine `master` (nœud `controlplane`) uniquement.**

```bash
cd ~/lab-admin-k8s
vagrant ssh master
hostname -I          # 10.10.10.10
```

**4.1 - kubeadm init**

Initialisez le cluster avec les paramètres suivants :

* réseau des Pods : `10.244.0.0/16` (il devra correspondre à la configuration du CNI, Partie 5) ;
* adresse annoncée par l'API Server : `10.10.10.10` (l'interface du réseau privé, et non celle de
  NAT de Vagrant) ;
* nom du nœud : `controlplane`, le nom d'hôte de la machine.

Lancez d'abord **uniquement** les vérifications préalables, puis le pré-téléchargement des images,
puis l'initialisation. **Copiez la sortie** dans un fichier : elle contient une commande dont vous
aurez besoin en Partie 6.

<details><summary>Correction</summary>

```bash
sudo kubeadm init phase preflight          # vérifications seules : swap, ports, CRI, mémoire...
sudo kubeadm config images pull            # télécharger les images du plan de contrôle

sudo kubeadm init \
  --pod-network-cidr=10.244.0.0/16 \
  --apiserver-advertise-address=10.10.10.10 \
  --node-name=controlplane | tee ~/kubeadm-init.log
```

La fin de la sortie contient la commande `kubeadm join ... --token ... --discovery-token-ca-cert-hash ...`.

Variante déclarative, plus proche de la pratique en entreprise (le fichier se versionne) :

```yaml
# kubeadm-config.yaml
apiVersion: kubeadm.k8s.io/v1beta4
kind: InitConfiguration
localAPIEndpoint:
  advertiseAddress: 10.10.10.10
  bindPort: 6443
nodeRegistration:
  criSocket: unix:///run/containerd/containerd.sock
  name: controlplane
---
apiVersion: kubeadm.k8s.io/v1beta4
kind: ClusterConfiguration
kubernetesVersion: v1.36.5
controlPlaneEndpoint: "10.10.10.10:6443"
networking:
  podSubnet: 10.244.0.0/16
  serviceSubnet: 10.96.0.0/12
  dnsDomain: cluster.local
```

```bash
sudo kubeadm init --config kubeadm-config.yaml
```

🔎 **Piège CKA** - sur une VM Vagrant, l'interface par défaut est celle du NAT (`10.0.2.15`),
identique sur toutes les machines. Sans `--apiserver-advertise-address`, l'API Server s'annonce sur
cette adresse, injoignable depuis les workers.

</details>

**4.2 - Que vient-il de se passer ?**

`kubeadm init` enchaîne une série de **phases**. Listez-les (`kubeadm init phase --help`), puis
retrouvez sur le disque ce que chacune a produit dans `/etc/kubernetes/`.

<details><summary>Correction</summary>

```bash
sudo kubeadm init phase --help
sudo ls -l /etc/kubernetes/
sudo ls -l /etc/kubernetes/manifests/
sudo ls -l /etc/kubernetes/pki/
```

| Phase | Ce qu'elle produit |
| --- | --- |
| `preflight` | aucune modification : vérifie swap, ports, CRI, mémoire, modules |
| `certs` | l'autorité de certification et tous les certificats, dans `/etc/kubernetes/pki/` |
| `kubeconfig` | `admin.conf`, `super-admin.conf`, `controller-manager.conf`, `scheduler.conf`, `kubelet.conf` |
| `etcd` | le manifeste `etcd.yaml` |
| `control-plane` | les manifestes de l'API Server, du controller-manager et du scheduler |
| `kubelet-start` | `/var/lib/kubelet/config.yaml`, puis démarrage du kubelet |
| `upload-config` | la ConfigMap `kubeadm-config` dans `kube-system` |
| `mark-control-plane` | le label et la **taint** `node-role.kubernetes.io/control-plane` |
| `bootstrap-token` | le token qui permettra aux workers de rejoindre le cluster |
| `addon` | CoreDNS et kube-proxy |

Chaque phase peut être rejouée seule (`sudo kubeadm init phase <phase>`) : c'est ainsi que l'on
régénère un manifeste perdu (Lab 16, Panne 6).

</details>

**4.3 - Configurer kubectl**

Configurez `kubectl` pour votre utilisateur sur le master, à partir du kubeconfig administrateur
généré par kubeadm. Listez ensuite les nœuds et les Pods de tous les namespaces.

<details><summary>Correction</summary>

```bash
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config

# Vagrant a ajouté l'alias k et la complétion au compte root : ajoutez-les au compte vagrant
echo 'source <(kubectl completion bash); alias k=kubectl; complete -o default -F __start_kubectl k' >> ~/.bashrc
source ~/.bashrc

kubectl get nodes
# controlplane   NotReady   control-plane   1m   v1.36.5
kubectl get pods -A
# coredns-xxxx   Pending
```

</details>

**4.4 - 🩺 Pourquoi NotReady ?**

Le nœud `controlplane` est `NotReady` et les Pods CoreDNS sont `Pending`. Sans regarder la
correction, trouvez dans `kubectl describe node controlplane` la condition et le **message exact** qui expliquent ces
deux symptômes.

<details><summary>Correction</summary>

```bash
kubectl describe node controlplane | grep -A8 Conditions
# Ready   False   KubeletNotReady   container runtime network not ready: NetworkReady=false
#   reason:NetworkPluginNotReady message:Network plugin returns error: cni plugin not initialized

kubectl describe pod -n kube-system -l k8s-app=kube-dns | tail -3
# 0/1 nodes are available: 1 node(s) had untolerated taint {node.kubernetes.io/not-ready: }
```

Sans plugin **CNI**, le kubelet ne peut pas donner d'IP aux Pods : il se déclare `NotReady`.
Kubernetes pose alors sur le nœud la taint `node.kubernetes.io/not-ready`, qui empêche CoreDNS
d'être planifié. Les deux symptômes ont une seule cause : il manque le réseau des Pods.

C'est **attendu** à ce stade : la Partie 5 installe le CNI.

</details>

**4.5 - Lire les static pods**

Répondez aux questions suivantes **en lisant les manifestes** de `/etc/kubernetes/manifests/` et la
configuration du kubelet :

1. Quels plugins d'admission sont activés sur l'API Server ?
2. Quels certificats l'API Server utilise-t-il pour s'authentifier auprès d'etcd ?
3. Sur quels ports etcd écoute-t-il, et pourquoi deux ?
4. Où etcd stocke-t-il ses données ?
5. Comment le kubelet sait-il qu'il doit surveiller ce répertoire ?

<details><summary>Réponses</summary>

```bash
sudo grep -E 'enable-admission|etcd-' /etc/kubernetes/manifests/kube-apiserver.yaml
sudo grep -E 'listen-|advertise-|data-dir' /etc/kubernetes/manifests/etcd.yaml
sudo grep staticPodPath /var/lib/kubelet/config.yaml
```

1. `--enable-admission-plugins=NodeRestriction`. L'admission est l'étape où s'appliquent quotas,
   LimitRanges et contrôles de sécurité (Lab 12). `NodeRestriction` empêche un kubelet compromis
   de modifier les objets d'un autre nœud.
2. `--etcd-certfile=/etc/kubernetes/pki/apiserver-etcd-client.crt`,
   `--etcd-keyfile=/etc/kubernetes/pki/apiserver-etcd-client.key`, validés par
   `--etcd-cafile=/etc/kubernetes/pki/etcd/ca.crt`. **Retenez ces chemins** : ils resserviront au
   Lab 03.
3. **2379** pour les clients (l'API Server), **2380** pour la communication entre membres d'un
   cluster etcd. Les séparer permet des règles réseau et des certificats distincts.
4. `--data-dir=/var/lib/etcd`, monté depuis le nœud par un volume `hostPath` (Lab 03).
5. `staticPodPath: /etc/kubernetes/manifests` dans `/var/lib/kubelet/config.yaml`. Y déposer un
   fichier démarre un Pod ; l'en retirer l'arrête. **C'est le levier de réparation du Lab 16.**

</details>

---

## Partie 5 : Le plugin réseau (CNI) - Calico

Sans CNI, les Pods n'ont pas d'IP et CoreDNS reste `Pending`. Sur ce cluster, vous installez
**Calico**, un CNI différent de celui du cluster APP (Cilium), pour constater que l'interface est la
même quel que soit le produit.

**5.1 - Installer Calico**

Calico s'installe en deux temps : un **opérateur** (Tigera), puis une ressource `Installation` qui
décrit le réseau voulu. Depuis la machine `master` :

1. installez l'opérateur Tigera, version **v3.28.0** (manifeste `tigera-operator.yaml` du dépôt
   GitHub de Calico) ;
2. téléchargez le manifeste `custom-resources.yaml` de la même version ;
3. **modifiez-y** le champ `cidr` pour qu'il corresponde au réseau des Pods déclaré au `kubeadm init` ;
4. dans la même section `calicoNetwork`, indiquez à Calico de choisir l'adresse de chaque nœud dans
   le réseau `10.10.10.0/24` (champ `nodeAddressAutodetectionV4`). Pourquoi est-ce indispensable ici ?
5. appliquez-le, puis suivez le démarrage des Pods du namespace `calico-system`.

<details><summary>Correction</summary>

```bash
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.28.0/manifests/tigera-operator.yaml

curl -O https://raw.githubusercontent.com/projectcalico/calico/v3.28.0/manifests/custom-resources.yaml
vi custom-resources.yaml
```

```yaml
# custom-resources.yaml (extrait à modifier)
apiVersion: operator.tigera.io/v1
kind: Installation
metadata:
  name: default
spec:
  calicoNetwork:
    ipPools:
    - blockSize: 26
      cidr: 10.244.0.0/16          # DOIT correspondre au --pod-network-cidr du kubeadm init
      encapsulation: VXLANCrossSubnet
      natOutgoing: Enabled
      nodeSelector: all()
    nodeAddressAutodetectionV4:    # quelle adresse de nœud utiliser pour le trafic entre nœuds
      cidrs:
      - 10.10.10.0/24              # le réseau privé, et non l'interface NAT 10.0.2.15
```

Par défaut, Calico retient la **première** interface trouvée, ici l'interface NAT `10.0.2.15`,
identique sur toutes les VM : le trafic entre Pods de nœuds différents serait envoyé... à soi-même.
C'est le pendant CNI du `--node-ip` de la question 3.3.

```bash
kubectl create -f custom-resources.yaml
kubectl get pods -n calico-system -w      # calico-node, calico-kube-controllers... Running
kubectl get nodes                         # controlplane : Ready
kubectl get pods -n kube-system -l k8s-app=kube-dns    # CoreDNS : Running
```

Notez le principe : l'opérateur Tigera ajoute des **CRD** (`Installation`...) et un contrôleur qui
les réalise. C'est le modèle **Opérateur**, approfondi au Lab 15.

</details>

**5.2 - 🩺 Vérifier la cohérence des réseaux**

La cause n°1 d'un cluster fraîchement installé qui « ne marche pas » est une incohérence entre le
réseau des Pods déclaré à `kubeadm init` et celui configuré dans le CNI. Vérifiez la cohérence des
trois valeurs : la plage déclarée à kubeadm, celle attribuée au nœud, et celle du pool d'adresses
de Calico.

<details><summary>Correction</summary>

```bash
kubectl get configmap kubeadm-config -n kube-system -o yaml | grep podSubnet     # 10.244.0.0/16
kubectl get nodes -o jsonpath='{.items[*].spec.podCIDR}'; echo                    # 10.244.0.0/24
kubectl get installation default -o jsonpath='{.spec.calicoNetwork.ipPools[0].cidr}'; echo   # 10.244.0.0/16
```

Si ces valeurs divergent, les Pods reçoivent des IP qui ne sont pas routées : ils démarrent mais
ne se joignent pas d'un nœud à l'autre. Aucun message d'erreur ne le signale.

</details>

---

## Partie 6 : Joindre les workers

**6.1 - La commande de jonction**

Retrouvez la commande `kubeadm join` dans la sortie sauvegardée en 4.1. Imaginez maintenant que vous
l'ayez perdue, ou que le token ait expiré : générez-en une nouvelle depuis le master. Quelle est la
durée de vie d'un token par défaut ?

<details><summary>Correction</summary>

```bash
tail -3 ~/kubeadm-init.log
kubeadm token list                              # TTL : 23h
kubeadm token create --print-join-command
```

Les tokens de bootstrap expirent au bout de **24 heures**. Pour en générer un plus court :
`kubeadm token create --ttl 2h --print-join-command`.

La valeur `--discovery-token-ca-cert-hash` est l'empreinte de la clé publique de l'autorité de
certification. On peut la recalculer à la main :

```bash
openssl x509 -pubkey -in /etc/kubernetes/pki/ca.crt \
  | openssl rsa -pubin -outform der 2>/dev/null \
  | openssl dgst -sha256 -hex | sed 's/^.* //'
```

</details>

**6.2 - La jonction**

Exécutez la commande de jonction sur `worker1`, puis sur `worker2`. Que fait exactement
`kubeadm join` ? Quel fichier écrit-il sur le worker ?

```bash
cd ~/lab-admin-k8s
vagrant ssh worker1
```

<details><summary>Correction</summary>

```bash
sudo kubeadm join 10.10.10.10:6443 \
  --token <TOKEN> \
  --discovery-token-ca-cert-hash sha256:<HASH>

sudo ls -l /etc/kubernetes/            # kubelet.conf, pki/ca.crt
systemctl status kubelet --no-pager    # active (running)
```

Les étapes de `kubeadm join` :

1. il contacte l'API Server et vérifie son identité grâce à l'empreinte de la CA (pour ne pas faire
   confiance à un faux serveur) ;
2. il s'authentifie avec le token de bootstrap ;
3. il obtient un certificat client pour le kubelet, par l'API de demande de certificats (le même
   mécanisme qu'au Lab 13 pour les utilisateurs) ;
4. il écrit `/etc/kubernetes/kubelet.conf`, la configuration du kubelet, et démarre le kubelet.

</details>

**6.3 - Le rôle des workers**

Depuis la machine `master`, vérifiez que les trois nœuds sont `Ready`, et que la colonne
`INTERNAL-IP` affiche bien l'adresse **privée** de chaque nœud. La colonne `ROLES` des workers est
vide : ajoutez-leur le rôle `worker`. Ce rôle a-t-il un effet fonctionnel ?

<details><summary>Correction</summary>

```bash
kubectl get nodes -o wide
kubectl label node worker1 node-role.kubernetes.io/worker=
kubectl label node worker2 node-role.kubernetes.io/worker=
kubectl get nodes
```

```text
NAME           STATUS   ROLES           AGE   VERSION   INTERNAL-IP
controlplane   Ready    control-plane   25m   v1.36.5   10.10.10.10
worker1        Ready    worker          3m    v1.36.5   10.10.10.11
worker2        Ready    worker          2m    v1.36.5   10.10.10.12
```

🩺 Si un nœud affiche `10.0.2.15` en `INTERNAL-IP`, son kubelet a pris l'interface NAT : vérifiez
`/etc/default/kubelet` (question 3.3) et `/etc/hosts` (question 1.1) sur ce nœud, puis
`sudo systemctl restart kubelet`. Sans cette correction, `kubectl logs` et `kubectl exec` vers ce
nœud échouent.

Aucun effet fonctionnel : c'est un simple label, affiché par `kubectl`. Ce qui empêche les Pods
applicatifs d'aller sur le master, c'est la **taint** `node-role.kubernetes.io/control-plane`.

</details>

**6.4 - Valider le cluster**

Un cluster dont les nœuds sont `Ready` n'est pas forcément un cluster qui marche. Testez les trois
fonctions qui échouent le plus souvent sur une installation neuve, avec les images ECR :

1. **le runtime et le CNI** : un Pod nginx démarre-t-il et obtient-il une IP ?
2. **le DNS** : un Pod busybox résout-il `kubernetes.default.svc.cluster.local` ?
3. **le réseau entre nœuds** : un Deployment nginx de 3 réplicas, réparti sur les deux workers et
   exposé par un Service, répond-il à plusieurs requêtes successives envoyées depuis un Pod de test ?
   (Le Service répartit les requêtes entre les Pods : certaines traversent forcément le réseau entre
   nœuds.)

<details><summary>Correction</summary>

```bash
kubectl get pods -A                           # tout doit être Running

# 1. Runtime + CNI
kubectl run test --image=public.ecr.aws/wizetraining/nginx:latest
kubectl get pod test -o wide                  # Running, avec une IP en 10.244.x.x

# 2. DNS
kubectl run dnstest --image=public.ecr.aws/wizetraining/busybox:latest --rm -it --restart=Never \
  -- nslookup kubernetes.default.svc.cluster.local

# 3. Réseau entre nœuds
kubectl create deployment web --image=public.ecr.aws/wizetraining/nginx:latest --replicas=3
kubectl expose deployment web --port=80
kubectl get pods -o wide -l app=web           # répartis sur worker1 et worker2
kubectl run curl --image=public.ecr.aws/wizetraining/busybox:latest --rm -it --restart=Never \
  -- sh -c 'for i in 1 2 3 4 5 6; do wget -qO- -T 3 web >/dev/null && echo OK; done'

kubectl delete pod test; kubectl delete deployment web; kubectl delete service web
```

Ces trois tests couvrent les trois causes de panne d'une installation neuve : **CRI**, **CNI**,
**DNS**.

</details>

**6.5 - Administrer le cluster depuis votre poste**

Récupérez le kubeconfig administrateur du cluster ADMIN sur votre poste, dans `~/.kube/config-admin`,
fusionnez-le avec votre configuration existante, puis renommez le contexte obtenu en
`cluster-admin`. Vérifiez que vous pouvez basculer d'un cluster à l'autre.

<details><summary>Correction</summary>

```bash
# Sur votre poste
cd ~/lab-admin-k8s
vagrant ssh master -c "sudo cat /etc/kubernetes/admin.conf" > ~/.kube/config-admin

cp ~/.kube/config ~/.kube/config.sauvegarde
KUBECONFIG=~/.kube/config:~/.kube/config-admin kubectl config view --flatten > /tmp/merged
mv /tmp/merged ~/.kube/config

kubectl config get-contexts
kubectl config rename-context kubernetes-admin@kubernetes cluster-admin
kubectl config use-context cluster-admin && kubectl get nodes      # master, worker1, worker2
kubectl config use-context cluster-app   && kubectl get nodes      # master-node, worker-node01...
```

C'est pour cette fusion que le contexte du cluster APP a été renommé au Lab 00 : les deux
kubeconfig générés par kubeadm portent le même nom de contexte par défaut.

</details>

---

## ✅ État attendu en fin de lab

* `kubectl get nodes -o wide` (contexte `cluster-admin`) : `controlplane`, `worker1`, `worker2` en
  `Ready`, avec leurs adresses `10.10.10.x`,
  version v1.36.x ;
* tous les Pods de `kube-system` et `calico-system` sont `Running` ;
* les paquets `kubeadm`, `kubelet` et `kubectl` sont bloqués (`apt-mark showhold`) ;
* votre poste bascule entre `cluster-app` et `cluster-admin`.

---

## Points clés CKA

* **Préparation** : noms uniques, swap désactivé (et dans `/etc/fstab`), `overlay` et
  `br_netfilter` chargés, `ip_forward=1`, port 6443 libre.
* **containerd avec `SystemdCgroup = true`** : l'oubli donne un cluster instable, pas une erreur
  franche.
* `apt-mark hold kubelet kubeadm kubectl` ; le dépôt `pkgs.k8s.io` est **par version mineure**.
* Avant `kubeadm init`, le kubelet redémarre en boucle : c'est normal.
* `kubeadm init --pod-network-cidr=X --apiserver-advertise-address=<IP privée>` ; X **doit**
  correspondre au CIDR du CNI.
* Sans CNI : nœud `NotReady` (`cni plugin not initialized`) et CoreDNS `Pending`.
* `kubeadm token create --print-join-command` : les tokens expirent en 24 h.
* Machine à plusieurs interfaces : choisir l'adresse du nœud (`--node-ip`), de l'API Server
  (`--apiserver-advertise-address`) et du CNI. Vérifier `INTERNAL-IP` dans `kubectl get nodes -o wide`.
* Les trois interfaces : **CRI** (containerd), **CNI** (Calico, Cilium), **CSI** (Lab 08).
* `crictl` est votre outil quand `kubectl` ne répond plus (Lab 16).
