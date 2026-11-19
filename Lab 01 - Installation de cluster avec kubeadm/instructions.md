# LAB 01 — Installation d'un cluster avec kubeadm

> **Cluster : `cluster-admin`** ⚠️ | **Durée : ~60 min**
> **Domaines CKA :** Cluster Architecture (25 %) — ***prepare infrastructure***,
> ***create and manage clusters with kubeadm***, ***understand extension interfaces (CNI, CRI)***
> **Prérequis :** trois VM Ubuntu 24.04 nues.

| Machine | IP | Rôle | CPU / RAM minimum |
| --- | --- | --- | --- |
| `master1` | 10.20.30.10 | control plane | 2 vCPU / 2 Go |
| `worker1` | 10.20.30.11 | worker | 1 vCPU / 2 Go |
| `worker2` | 10.20.30.12 | worker | 1 vCPU / 2 Go |

> ⚠️ **Tout ce lab se déroule en SSH sur les VM du cluster ADMIN.** Ne touchez pas au cluster APP.

## Objectifs

1. Préparer l'infrastructure : noyau, réseau, swap, pare-feu.
2. Installer le runtime de conteneurs (**CRI**) et les paquets Kubernetes.
3. Initialiser le plan de contrôle avec `kubeadm init`.
4. Installer un plugin réseau (**CNI**).
5. Joindre les workers et valider le cluster.

---

## Partie 1 : Préparer l'infrastructure

> Compétence CKA : *prepare infrastructure for installing a Kubernetes cluster*.
> **À exécuter sur les trois machines.**

**1.1 — Résolution de noms.** Chaque nœud doit pouvoir joindre les autres par leur nom.

<details><summary>Correction</summary>

```bash
sudo tee -a /etc/hosts <<'HOSTS'
10.20.30.10 master1
10.20.30.11 worker1
10.20.30.12 worker2
HOSTS

# Vérifier que le hostname est le bon (il sert de nom de nœud)
hostnamectl set-hostname master1     # adapter sur chaque machine
ping -c1 worker1
```

🔎 **Piège CKA** — les noms d'hôtes doivent être **uniques**. Deux VM clonées avec le même
hostname (ou la même adresse MAC, ou le même `product_uuid`) donnent un cluster incohérent où le
second nœud écrase le premier.

```bash
sudo cat /sys/class/dmi/id/product_uuid
ip link show
```

</details>

**1.2 — Désactiver le swap.** Obligatoire.

<details><summary>Correction et explication</summary>

```bash
sudo swapoff -a
sudo sed -i '/ swap / s/^/#/' /etc/fstab      # rendre permanent
free -h                                        # Swap : 0B
```

**Pourquoi ?** Le scheduler raisonne sur la mémoire disponible. Si le noyau peut déplacer des pages
vers le disque, les garanties de QoS (Lab 09) et le mécanisme d'expulsion n'ont plus de sens, et
les performances s'effondrent de façon imprévisible. Le kubelet **refuse de démarrer** si le swap
est actif, sauf à passer `failSwapOn: false` (il existe depuis peu un support du swap en bêta, mais
il n'est pas le défaut et n'est pas au programme).

⏱️ **Réflexe examen** — « le kubelet ne démarre pas » : vérifiez le swap. C'est une des trois
causes les plus fréquentes.

</details>

**1.3 — Modules noyau et paramètres réseau.**

<details><summary>Correction</summary>

```bash
# Modules à charger au démarrage
cat <<'MOD' | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
MOD

sudo modprobe overlay
sudo modprobe br_netfilter

# Paramètres sysctl
cat <<'SYSCTL' | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
SYSCTL

sudo sysctl --system

# Vérification
lsmod | grep -E 'overlay|br_netfilter'
sysctl net.ipv4.ip_forward net.bridge.bridge-nf-call-iptables
```

* `overlay` — le système de fichiers en couches utilisé par containerd pour les images.
* `br_netfilter` — fait passer le trafic des ponts réseau par iptables, sans quoi kube-proxy ne
  peut pas appliquer ses règles de Services.
* `ip_forward` — autorise le routage entre interfaces, indispensable au trafic inter-Pods.

</details>

**1.4 — Ports à ouvrir.**

<details><summary>Correction</summary>

| Nœud | Port | Protocole | Composant |
| --- | --- | --- | --- |
| master | **6443** | TCP | **kube-apiserver** (le seul port vraiment indispensable à connaître) |
| master | 2379-2380 | TCP | etcd (client et pairs) |
| master | 10250 | TCP | kubelet API |
| master | 10257 | TCP | kube-controller-manager |
| master | 10259 | TCP | kube-scheduler |
| workers | 10250 | TCP | kubelet API |
| workers | 30000-32767 | TCP | plage des **NodePort** |

```bash
sudo ufw status      # sur un lab, le plus simple est : sudo ufw disable
```

Le CNI ajoute ses propres besoins : VXLAN sur 8472/UDP pour Cilium ou Flannel, BGP sur 179/TCP
pour Calico.

</details>

---

## Partie 2 : Le runtime de conteneurs (CRI)

> Compétence CKA : *understand extension interfaces such as CNI, CSI, and CRI*.

Kubernetes ne lance pas les conteneurs lui-même : le kubelet dialogue avec un runtime via
l'interface **CRI**. Nous installons **containerd**.

**2.1** — Installez et configurez containerd sur les trois machines.

<details><summary>Correction</summary>

```bash
sudo apt-get update
sudo apt-get install -y containerd

# Générer la configuration par défaut
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml >/dev/null

# ÉTAPE CRITIQUE : aligner le pilote de cgroups sur systemd
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml

sudo systemctl restart containerd
sudo systemctl enable containerd
sudo systemctl status containerd --no-pager
```

🔎 **Piège CKA — la panne la plus fréquente d'une installation manuelle.**
Ubuntu utilise `systemd` comme gestionnaire de cgroups. Si containerd utilise `cgroupfs` et que le
kubelet utilise `systemd`, deux gestionnaires se disputent la même arborescence : les Pods
démarrent, puis meurent de façon erratique, et le nœud oscille entre `Ready` et `NotReady` sous
charge. **Les deux doivent utiliser `systemd`.**

```bash
# Vérifier
sudo grep SystemdCgroup /etc/containerd/config.toml
```

</details>

**2.2 — Configurez `crictl`**, le `docker ps` du monde CRI. Il vous servira à chaque diagnostic.

<details><summary>Correction</summary>

```bash
cat <<'CRI' | sudo tee /etc/crictl.yaml
runtime-endpoint: unix:///run/containerd/containerd.sock
image-endpoint: unix:///run/containerd/containerd.sock
timeout: 10
debug: false
CRI

sudo crictl version
sudo crictl info | head
```

Sans ce fichier, `crictl` cherche l'endpoint à tâtons et affiche un avertissement à chaque appel.

| Commande | Équivalent Docker |
| --- | --- |
| `crictl ps` / `crictl ps -a` | `docker ps` |
| `crictl pods` | — (les *sandboxes* de Pods) |
| `crictl images` | `docker images` |
| `crictl logs <id>` | `docker logs` |
| `crictl exec -it <id> sh` | `docker exec` |
| `crictl rm -f <id>` | `docker rm -f` |

**Pourquoi c'est au programme :** quand l'API Server est à terre, `kubectl` ne répond plus.
`crictl` parle directement au runtime du nœud et reste votre seul moyen de voir ce qui tourne.
Vous l'utiliserez au Lab 16.

</details>

---

## Partie 3 : Installer les paquets Kubernetes

**3.1** — Installez `kubeadm`, `kubelet` et `kubectl` en v1.35 sur les trois machines.

<details><summary>Correction</summary>

```bash
sudo apt-get update
sudo apt-get install -y apt-transport-https ca-certificates curl gpg

# Clé du dépôt (une clé par version MINEURE)
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.35/deb/Release.key \
  | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.35/deb/ /' \
  | sudo tee /etc/apt/sources.list.d/kubernetes.list

sudo apt-get update
sudo apt-cache policy kubeadm          # voir les versions disponibles

sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl      # ESSENTIEL
```

🔎 **Piège CKA** — `apt-mark hold` empêche qu'un `apt upgrade` routinier ne mette à jour
Kubernetes **sans suivre la procédure d'upgrade** (Lab 12). Une montée de version sauvage du
kubelet est l'une des meilleures façons de casser un cluster en production.

Le dépôt est **par version mineure** : pour passer de 1.35 à 1.36, il faudra changer l'URL dans
`/etc/apt/sources.list.d/kubernetes.list`. C'est la première étape de l'upgrade, et elle est
souvent oubliée.

```bash
kubeadm version
kubelet --version
```

À ce stade, le kubelet redémarre en boucle : c'est **normal**, il n'a pas encore de configuration.

```bash
sudo systemctl status kubelet --no-pager      # activating (auto-restart)
```

</details>

---

## Partie 4 : Initialiser le plan de contrôle

**Sur `master1` uniquement.**

**4.1** — Initialisez le cluster avec le CIDR de Pods `10.244.0.0/16`.

<details><summary>Correction</summary>

```bash
# Pré-vérification sans rien installer
sudo kubeadm init phase preflight

# Pré-télécharger les images (utile si le réseau est lent)
sudo kubeadm config images pull

sudo kubeadm init \
  --pod-network-cidr=10.244.0.0/16 \
  --apiserver-advertise-address=10.20.30.10 \
  --node-name=master1
```

Variante déclarative, plus proche de la pratique réelle :

```yaml
# kubeadm-config.yaml
apiVersion: kubeadm.k8s.io/v1beta4
kind: InitConfiguration
localAPIEndpoint:
  advertiseAddress: 10.20.30.10
  bindPort: 6443
nodeRegistration:
  criSocket: unix:///run/containerd/containerd.sock
  name: master1
---
apiVersion: kubeadm.k8s.io/v1beta4
kind: ClusterConfiguration
kubernetesVersion: v1.35.4
networking:
  podSubnet: 10.244.0.0/16
  serviceSubnet: 10.96.0.0/12
  dnsDomain: cluster.local
controlPlaneEndpoint: "10.20.30.10:6443"
```

```bash
sudo kubeadm init --config kubeadm-config.yaml
```

⚠️ **Conservez précieusement la sortie** : elle contient la commande `kubeadm join` avec le token
et le hachage du certificat de l'autorité.

</details>

**4.2 — Que vient-il de se passer ?** `kubeadm init` enchaîne des phases. Listez-les.

<details><summary>Correction</summary>

```bash
sudo kubeadm init phase --help
```

| Phase | Action |
| --- | --- |
| `preflight` | vérifie swap, ports, CRI, mémoire, modules noyau |
| `certs` | génère l'autorité de certification et tous les certificats dans `/etc/kubernetes/pki/` |
| `kubeconfig` | crée `admin.conf`, `controller-manager.conf`, `scheduler.conf`, `kubelet.conf` |
| `control-plane` | écrit les manifestes de static pods dans `/etc/kubernetes/manifests/` |
| `etcd` | écrit le manifeste de etcd |
| `kubelet-start` | configure et démarre le kubelet |
| `upload-config` | stocke la configuration du cluster dans une ConfigMap `kubeadm-config` |
| `mark-control-plane` | pose le label et la **taint** `node-role.kubernetes.io/control-plane` |
| `bootstrap-token` | crée le token permettant aux workers de rejoindre |
| `addon` | installe CoreDNS et kube-proxy |

Explorez le résultat :

```bash
sudo ls -l /etc/kubernetes/
sudo ls -l /etc/kubernetes/manifests/     # etcd, apiserver, controller-manager, scheduler
sudo ls -l /etc/kubernetes/pki/           # ca.crt, ca.key, apiserver.crt...
```

</details>

**4.3 — Configurez `kubectl`.**

<details><summary>Correction</summary>

```bash
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config

kubectl get nodes
# master1   NotReady   control-plane   1m   v1.35.4
```

**`NotReady` est attendu** : il n'y a pas encore de réseau de Pods.

```bash
kubectl get pods -A
# coredns-xxx   Pending   ← CoreDNS attend un CNI
```

</details>

**4.4 — Analyse des static pods.** Répondez à ces questions en lisant les manifestes.

1. Quels plugins d'admission sont activés sur l'API Server ?
2. Quels certificats l'API Server utilise-t-il pour parler à etcd ?
3. Sur quels ports etcd écoute-t-il, et pourquoi deux ?
4. Comment le kubelet sait-il où chercher ces manifestes ?

<details><summary>Réponses</summary>

```bash
sudo grep -E 'enable-admission|etcd-' /etc/kubernetes/manifests/kube-apiserver.yaml
sudo grep -E 'listen-|advertise-' /etc/kubernetes/manifests/etcd.yaml
sudo grep staticPodPath /var/lib/kubelet/config.yaml
```

1. `--enable-admission-plugins=NodeRestriction`. Le contrôleur d'admission est le point où l'on
   branche les ResourceQuota, les LimitRange et les webhooks (Lab 14). `NodeRestriction` empêche un
   kubelet compromis de modifier les objets d'un autre nœud.
2. `--etcd-certfile=/etc/kubernetes/pki/apiserver-etcd-client.crt` et
   `--etcd-keyfile=.../apiserver-etcd-client.key`, validés par
   `--etcd-cafile=/etc/kubernetes/pki/etcd/ca.crt`. **Retenez ces chemins** : ils resserviront
   tels quels au Lab 13.
3. **2379** pour les clients (l'API Server), **2380** pour la communication entre membres etcd.
   Séparer les deux permet d'appliquer des politiques réseau distinctes et d'utiliser des
   autorités de certification différentes.
4. `staticPodPath: /etc/kubernetes/manifests` dans `/var/lib/kubelet/config.yaml`. Le kubelet
   surveille ce répertoire : y déposer un fichier démarre un Pod, l'en retirer l'arrête.
   **Ce comportement est le levier de diagnostic du Lab 16.**

</details>

---

## Partie 5 : Le plugin réseau (CNI)

Sans CNI, les Pods n'ont pas d'IP et CoreDNS reste `Pending`. C'est le second point d'extension au
programme.

**5.1** — Installez **Cilium** (le même CNI que sur le cluster APP).

<details><summary>Correction — Cilium</summary>

```bash
# Installer la CLI Cilium
CILIUM_CLI_VERSION=$(curl -s https://raw.githubusercontent.com/cilium/cilium-cli/main/stable.txt)
curl -L --fail --remote-name-all \
  https://github.com/cilium/cilium-cli/releases/download/${CILIUM_CLI_VERSION}/cilium-linux-amd64.tar.gz
sudo tar xzvfC cilium-linux-amd64.tar.gz /usr/local/bin
rm cilium-linux-amd64.tar.gz

# Installer Cilium dans le cluster
cilium install --set ipam.operator.clusterPoolIPv4PodCIDRList=10.244.0.0/16

cilium status --wait
kubectl get pods -A
kubectl get nodes          # master1 passe à Ready
```

</details>

<details><summary>Variante — Calico</summary>

```bash
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.28.0/manifests/tigera-operator.yaml

curl -O https://raw.githubusercontent.com/projectcalico/calico/v3.28.0/manifests/custom-resources.yaml
# Éditer le champ cidr pour qu'il corresponde à --pod-network-cidr
vi custom-resources.yaml
```

```yaml
apiVersion: operator.tigera.io/v1
kind: Installation
metadata:
  name: default
spec:
  calicoNetwork:
    ipPools:
    - blockSize: 26
      cidr: 10.244.0.0/16          # DOIT correspondre à --pod-network-cidr
      encapsulation: VXLANCrossSubnet
      natOutgoing: Enabled
      nodeSelector: all()
```

```bash
kubectl create -f custom-resources.yaml
watch kubectl get pods -n calico-system
```

</details>

🔎 **Piège CKA** — la cause n°1 d'un cluster fraîchement installé qui ne fonctionne pas est une
**incohérence entre le `--pod-network-cidr` de `kubeadm init` et le CIDR configuré dans le CNI**.
Les Pods obtiennent alors des IP qui ne sont pas routées. Vérifiez :

```bash
kubectl cluster-info dump | grep -m1 cluster-cidr
kubectl get nodes -o jsonpath='{.items[*].spec.podCIDR}'
```

---

## Partie 6 : Joindre les workers

**6.1** — Récupérez la commande de jonction depuis `master1`.

<details><summary>Correction</summary>

```bash
# Si vous avez perdu la sortie de kubeadm init :
kubeadm token create --print-join-command
```

Les tokens de bootstrap expirent au bout de **24 heures** :

```bash
kubeadm token list
kubeadm token create --ttl 2h --print-join-command

# Recalculer le hachage de la CA à la main
openssl x509 -pubkey -in /etc/kubernetes/pki/ca.crt \
  | openssl rsa -pubin -outform der 2>/dev/null \
  | openssl dgst -sha256 -hex | sed 's/^.* //'
```

</details>

**6.2** — Exécutez la jonction sur `worker1` et `worker2`.

<details><summary>Correction</summary>

```bash
sudo kubeadm join 10.20.30.10:6443 \
  --token <TOKEN> \
  --discovery-token-ca-cert-hash sha256:<HASH>
```

Que fait `kubeadm join` ?

1. Il contacte l'API Server et vérifie son certificat grâce au hachage de la CA (pour éviter de
   faire confiance à un faux serveur).
2. Il s'authentifie avec le token de bootstrap.
3. Il obtient un certificat client pour le kubelet via l'API **CSR** (le même mécanisme qu'au
   Lab 14 pour les utilisateurs).
4. Il écrit `/etc/kubernetes/kubelet.conf` et démarre le kubelet.

</details>

**6.3** — Validez depuis `master1` et étiquetez les workers.

<details><summary>Correction</summary>

```bash
kubectl get nodes -o wide

kubectl label node worker1 node-role.kubernetes.io/worker=
kubectl label node worker2 node-role.kubernetes.io/worker=

kubectl get nodes
```

```text
NAME      STATUS   ROLES           AGE   VERSION
master1   Ready    control-plane   25m   v1.35.4
worker1   Ready    worker          3m    v1.35.4
worker2   Ready    worker          2m    v1.35.4
```

Le rôle `worker` est purement cosmétique : c'est un label, sans aucun effet fonctionnel.

</details>

**6.4 — Validation fonctionnelle.** Un cluster qui affiche `Ready` n'est pas forcément un cluster
qui marche.

<details><summary>Correction</summary>

```bash
kubectl get pods -A                          # tout doit être Running
kubectl cluster-info

# Test 1 : un Pod démarre-t-il et obtient-il une IP ?
kubectl run test --image=nginx
kubectl get pod test -o wide

# Test 2 : le DNS fonctionne-t-il ?
kubectl run dnstest --image=busybox --rm -it --restart=Never -- \
  nslookup kubernetes.default.svc.cluster.local

# Test 3 : le réseau inter-nœuds fonctionne-t-il ?
kubectl create deployment web --image=nginx --replicas=3
kubectl expose deployment web --port=80
kubectl get pods -o wide                     # répartis sur les deux workers
kubectl run curl --image=busybox --rm -it --restart=Never -- wget -qO- web

kubectl delete pod test; kubectl delete deployment web; kubectl delete svc web
```

Les trois tests couvrent exactement les trois causes de panne d'une installation neuve : CRI,
CNI, DNS.

</details>

**6.5 — Bonus : récupérez le kubeconfig sur votre poste.**

<details><summary>Correction</summary>

```bash
# Depuis le poste de travail
scp user@10.20.30.10:~/.kube/config ~/.kube/config-admin

# Fusionner avec la configuration existante
KUBECONFIG=~/.kube/config:~/.kube/config-admin kubectl config view --flatten > /tmp/merged
mv /tmp/merged ~/.kube/config

kubectl config get-contexts
kubectl config rename-context kubernetes-admin@kubernetes cluster-admin
kubectl config use-context cluster-admin
kubectl get nodes
```

</details>

---

## Points clés CKA

* **Préparation** : swap désactivé, `br_netfilter` + `overlay` chargés, `ip_forward=1`,
  hostnames uniques, port 6443 ouvert.
* **containerd avec `SystemdCgroup = true`** — l'oubli donne un cluster instable, pas une erreur
  franche.
* `apt-mark hold kubelet kubeadm kubectl` après installation ; le dépôt est **par version
  mineure**.
* `kubeadm init --pod-network-cidr=X` **doit** correspondre au CIDR configuré dans le CNI.
* Après `init` : `NotReady` tant qu'il n'y a pas de CNI ; CoreDNS reste `Pending`.
* `kubeadm token create --print-join-command` : à connaître, les tokens expirent en 24 h.
* Les trois interfaces : **CRI** (containerd), **CNI** (Cilium/Calico), **CSI** (Lab 07).
* `crictl` est votre outil quand `kubectl` ne répond plus (Lab 16).
