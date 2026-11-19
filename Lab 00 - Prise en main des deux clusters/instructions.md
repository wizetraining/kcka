# LAB 00 - Prise en main des deux clusters

> **Clusters :** `cluster-app` **et** `cluster-admin` | **Durée : ~25 min** | **Domaines CKA :** transverse

## Objectifs

1. Inventorier le **cluster APP** et comprendre ce qui a été pré-installé pour vous.
2. Vérifier l'état du **cluster ADMIN** (des VMs nues, que vous installerez au Lab 11).
3. Monter la **boîte à outils `kubectl`** qui vous fera gagner des minutes le jour de l'examen.
4. Accéder au Dashboard **Headlamp**.

---

## Partie 1 : Inventaire du cluster APP

Le cluster applicatif a été déployé pour vous avec **Vagrant + VirtualBox** et **kubeadm**, afin de
ne pas consacrer la première heure de formation à une installation. Vous referez cette installation
vous-même au Lab 01, sur l'autre cluster.

```bash
kubectl config get-contexts
kubectl config rename-context kubernetes-admin@kubernetes cluster-app
```

**1.1 - Les nœuds**

Listez les nœuds avec leurs IP, leur version et leur runtime de conteneurs.

<details><summary>Correction</summary>

```bash
kubectl get nodes -o wide
```

Résultat attendu :

```text
NAME            STATUS   ROLES           AGE     VERSION   INTERNAL-IP     EXTERNAL-IP   OS-IMAGE             KERNEL-VERSION             CONTAINER-RUNTIME
master-node     Ready    control-plane   19m     v1.37.1   192.168.56.10   <none>        Ubuntu 24.04.3 LTS   6.8.0-86-generic (amd64)   containerd://2.4.0
worker-node01   Ready    worker          13m     v1.37.1   192.168.56.11   <none>        Ubuntu 24.04.3 LTS   6.8.0-86-generic (amd64)   containerd://2.4.0
worker-node02   Ready    worker          9m19s   v1.37.1   192.168.56.12   <none>        Ubuntu 24.04.3 LTS   6.8.0-86-generic (amd64)   containerd://2.4.0
worker-node03   Ready    worker          4m18s   v1.37.1   192.168.56.13   <none>        Ubuntu 24.04.3 LTS   6.8.0-86-generic (amd64)   containerd://2.4.0
```

</details>

**1.2 - Qu'est-ce qui tourne ?**

Listez tous les Pods de tous les namespaces, puis identifiez à quoi sert chaque brique.

<details><summary>Correction</summary>

```bash
kubectl get pods -A
kubectl get ns
```

| Namespace | Composant | Rôle | Interface d'extension |
| --- | --- | --- | --- |
| `kube-system` | `kube-apiserver`, `etcd`, `kube-scheduler`, `kube-controller-manager` | le plan de contrôle, en **static pods** | - |
| `kube-system` | `kube-proxy` | programme les règles de routage des Services sur chaque nœud | - |
| `kube-system` | `coredns` | le DNS interne du cluster | - |
| `kube-system` | `cilium`, `cilium-operator` | le réseau des Pods | **CNI** |
| `kube-system` | `metrics-server` | alimente `kubectl top` et le HPA | - |
| `metallb-system` | `controller`, `speaker` | attribue de vraies IP aux Services `LoadBalancer` on-premise | - |
| `longhorn-system` | `longhorn-manager`, `csi-*` | le stockage bloc répliqué | **CSI** |
| `ingress-nginx` | `ingress-nginx-controller` | le reverse-proxy L7 d'entrée | - |
| `headlamp` | `headlamp` | l'interface web d'administration | - |
| - | `containerd` (sur les nœuds, hors cluster) | le runtime qui lance réellement les conteneurs | **CRI** |

🔎 **Piège CKA** - les trois interfaces d'extension **CNI / CSI / CRI** sont une compétence explicite
du curriculum. Retenez le découpage : **CRI** = lancer un conteneur (containerd, CRI-O),
**CNI** = donner une IP au Pod et router le trafic (Cilium, Calico, Flannel),
**CSI** = attacher et monter un volume (Longhorn, EBS, Ceph).

</details>

**1.3 - Les static pods du plan de contrôle**

Les composants du control plane ne sont pas gérés par un Deployment. Trouvez d'où ils viennent.

<details><summary>Correction</summary>

```bash
kubectl get pods -n kube-system -o wide | grep master-node

# Sur le master :
vagrant ssh master        # ou : ssh user@192.168.56.10
sudo ls -l /etc/kubernetes/manifests/
```

Le **kubelet** du master surveille le répertoire `/etc/kubernetes/manifests/`. Tout fichier YAML
déposé là est démarré directement par le kubelet, **sans passer par l'API Server**. C'est ce qui
permet de démarrer l'API Server elle-même : un problème d'amorçage classique, résolu simplement.

On le vérifie par le chemin inverse :

```bash
# Le chemin surveillé est une option du kubelet
sudo grep staticPodPath /var/lib/kubelet/config.yaml
```

</details>

---

## Partie 2 : État du cluster ADMIN

Le second environnement est constitué de **trois machines Ubuntu nues** : `master1` (10.10.10.10),
`worker1` (10.10.10.11), `worker2` (10.10.10.12). Il n'y a **rien** dessus pour l'instant.

Vérifiez simplement qu'elles démarrent et que vous y avez un accès SSH.

<details><summary>Correction</summary>

```bash
cd ~/lab-admin-k8s
vagrant status
vagrant ssh master

# Sur master :
hostname -i
kubectl version     # commande introuvable : c'est normal, rien n'est installé
exit
```

</details>

> ⚠️ **Règle de la formation** : le cluster ADMIN est fait pour être cassé. Le cluster APP ne l'est
> pas - il porte les applications que vous construirez toute la journée 1.

---

## Partie 3 : La boîte à outils kubectl

L'examen CKA dure 2 h pour 15 à 20 tâches. **Vous n'avez pas le temps d'écrire du YAML à la main.**
Cette partie vaut autant que n'importe quel concept Kubernetes.

**3.1 - Alias et complétion**

<details><summary>Correction - à mettre dans votre ~/.bashrc (déjà fait)</summary>

```bash
# Complétion et alias
source <(kubectl completion bash)
alias k=kubectl
complete -o default -F __start_kubectl k

# Le raccourci qui sert à chaque tâche de l'examen
export do="--dry-run=client -o yaml"
export now="--force --grace-period=0"      # suppression immédiate

# Namespace par défaut, pour arrêter de taper -n
alias kn='kubectl config set-context --current --namespace'
```

Rechargez : `source ~/.bashrc`

</details>

**3.2 - Générer du YAML au lieu de l'écrire**

Produisez, **sans rien créer dans le cluster**, le manifeste d'un Pod `nginx` puis celui d'un
Deployment `web` à 3 réplicas.

<details><summary>Correction</summary>

```bash
k run nginx --image=nginx $do > pod.yaml
k create deployment web --image=nginx --replicas=3 $do > deploy.yaml
```

Presque tout se génère ainsi :

```bash
k create ns dev $do
k create configmap app-config --from-literal=KEY=value $do
k create secret generic db-secret --from-literal=password=s3cr3t $do
k create job hello --image=busybox $do -- echo hello
k create cronjob hello --image=busybox --schedule="*/1 * * * *" $do -- echo hello
k expose deployment web --port=80 --target-port=8080 $do
k create role dev --verb=get,list --resource=pods $do
k create rolebinding dev --role=dev --user=alice $do
k create ingress web --rule="app.example.com/*=web:80" $do
```

⏱️ **Réflexe examen** - `kubectl run` ne crée **qu'un Pod**. Pour un Deployment, c'est
`kubectl create deployment`. Confondre les deux est l'erreur la plus fréquente en début d'examen.

</details>

**3.3 - `kubectl explain`, votre documentation hors-ligne**

Vous avez oublié le champ exact pour une tolérance dans un Pod. Trouvez-le sans ouvrir de navigateur.

<details><summary>Correction</summary>

```bash
k explain pod.spec.tolerations
k explain pod.spec.containers.livenessProbe --recursive | head -40

# Lister tous les champs d'un coup
k explain deployment --recursive | less
```

</details>

**3.4 - Extraire une valeur précise**

Affichez uniquement les noms des Pods du namespace `kube-system`, puis uniquement l'image du premier.

<details><summary>Correction</summary>

```bash
k get pods -n kube-system -o jsonpath='{.items[*].metadata.name}'
k get pods -n kube-system -o jsonpath='{.items[0].spec.containers[0].image}'

# Colonnes personnalisées, souvent plus lisible qu'un jsonpath
k get pods -n kube-system -o custom-columns=NOM:.metadata.name,IMAGE:.spec.containers[0].image

# Trier
k get pods -A --sort-by=.metadata.creationTimestamp
k get events -A --sort-by=.lastTimestamp
```

</details>

**3.5 - Configurer `vim` pour le YAML**

Le YAML ne pardonne pas l'indentation, et les tabulations y sont interdites.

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
archivé au profit de [Headlamp](https://github.com/kubernetes-sigs/headlamp), désormais projet
Kubernetes SIG. C'est Headlamp qui est installé sur le cluster APP.

1. Lancez le script `access-dashboard.sh` : il génère un token temporaire et ouvre un tunnel.
   **Ne fermez pas ce terminal.**
   ```bash
   cd  ~/k8s-install/
   ./access-dashboard.sh
   ```
2. Copiez le token affiché.
3. Ouvrez [http://localhost:8080](http://localhost:8080), collez le token, validez.
4. Explorez : nœuds, Pods, logs, événements.

![Dashboard Headlamp](../images/headlamp-dashboard.png)

<details><summary>Comment le token est-il généré ?</summary>

```bash
kubectl -n headlamp create token headlamp-admin --duration=8h
```

C'est un **token de ServiceAccount** à durée de vie limitée, émis par l'API `TokenRequest`.
Vous reverrez ce mécanisme dans un lab ultérieur.

</details>

---

## Partie 5 : La documentation pendant l'examen

Le jour du CKA, vous avez droit à **un seul onglet** de navigateur, limité à :

* `https://kubernetes.io/docs/` (et ses sous-domaines)
* `https://kubernetes.io/blog/`
* la documentation du projet CNCF concerné pour certaines tâches

Entraînez-vous dès maintenant à y trouver vite :

| Besoin | Page à connaître |
| --- | --- |
| Un exemple de NetworkPolicy | Concepts → Services, Load Balancing, and Networking → Network Policies |
| Un exemple de probe | Tasks → Configure Liveness, Readiness and Startup Probes |
| La procédure d'upgrade kubeadm | Tasks → Administer a Cluster → Upgrading kubeadm clusters |
| La sauvegarde etcd | Tasks → Administer a Cluster → Operating etcd clusters |
| Un exemple de Gateway/HTTPRoute | Concepts → Services, Load Balancing → Gateway API |

⏱️ **Réflexe examen** - cherchez dans la doc avec la barre de recherche du site, pas avec Google.
Et copiez l'exemple YAML de la doc, puis adaptez-le : c'est plus rapide et plus fiable que d'écrire.

---

## Points clés

* Le plan de contrôle d'un cluster kubeadm vit dans `/etc/kubernetes/manifests/`, géré par le kubelet.
* **CRI / CNI / CSI** : trois points d'extension, trois responsabilités distinctes.
* `--dry-run=client -o yaml`, `kubectl explain` et les alias ne sont pas du confort : ce sont les
  outils qui décident si vous finissez l'examen dans le temps imparti.
