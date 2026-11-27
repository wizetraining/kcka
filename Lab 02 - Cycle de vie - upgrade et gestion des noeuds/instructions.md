# LAB 02 - Cycle de vie : mise à jour et gestion des nœuds

> **Cluster : `cluster-admin`** ⚠️ | **Durée : ~65 min**
> **Domaines CKA :** Cluster Architecture, Installation & Configuration (25 %) - *manage the
> lifecycle of Kubernetes clusters*, *implement and configure a highly-available control plane* ·
> Troubleshooting (30 %)
> **Prérequis :** Lab 01 (cluster ADMIN en v1.36, trois nœuds `Ready`).

Mettre à jour un cluster en production, **sans coupure de service**, est l'exercice
d'administration le plus classique, et l'un des plus représentés à l'examen. L'ordre des opérations
n'est pas négociable. Dans ce lab, vous faites passer le cluster ADMIN de la **v1.36** à la
**v1.37**, en vérifiant en continu qu'une application ne subit aucune interruption.

> Toutes les commandes `kubectl` se lancent depuis la machine `master`, dont le nœud s'appelle
> **`controlplane`** (`cd ~/lab-admin-k8s && vagrant ssh master`)
> ou depuis votre poste avec le contexte `cluster-admin`. Les commandes `apt` et `kubeadm` se lancent
> **sur le nœud concerné**.

## Objectifs

1. Connaître la **politique d'écart de versions** et en déduire l'ordre de mise à jour.
2. Mettre à jour le **plan de contrôle**, puis les **workers** un par un, sans coupure.
3. Maîtriser `cordon`, `drain`, `uncordon`, et diagnostiquer un `drain` qui bloque.
4. Retirer et réintégrer proprement un nœud.
5. Surveiller et renouveler les **certificats** du cluster.
6. Comprendre l'architecture d'un plan de contrôle **hautement disponible**.

**Documentation utile :** [Mettre à jour un cluster kubeadm](https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-upgrade/) · [Politique d'écart de versions](https://kubernetes.io/releases/version-skew-policy/) · [Vidanger un nœud](https://kubernetes.io/docs/tasks/administer-cluster/safely-drain-node/) · [PodDisruptionBudget](https://kubernetes.io/docs/tasks/run-application/configure-pdb/) · [Certificats avec kubeadm](https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-certs/) · [Topologies HA](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/ha-topology/)

---

## Partie 1 : Avant de commencer

**1.1 - La politique d'écart de versions**

À l'aide de la page *Version Skew Policy* de la documentation, répondez :

1. Le cluster est en 1.36 et doit passer en 1.37. Dans quel ordre mettre à jour l'API Server, le
   controller-manager, le scheduler, les kubelets et `kubectl` ?
2. Peut-on passer directement de la 1.36 à la 1.38 ?
3. Un kubelet en 1.37 peut-il fonctionner avec un API Server en 1.36 ? Et l'inverse ?
4. Un `kubectl` en 1.38 peut-il piloter un API Server en 1.37 ?

<details><summary>Correction</summary>

| Composant | Contrainte par rapport à `kube-apiserver` |
| --- | --- |
| `kube-apiserver` | la référence |
| `kube-controller-manager`, `kube-scheduler` | au plus **1 mineure** en dessous, jamais au-dessus |
| `kubelet`, `kube-proxy` | au plus **3 mineures** en dessous, **jamais au-dessus** |
| `kubectl` | **1 mineure** d'écart, dans un sens ou dans l'autre |

1. **Plan de contrôle d'abord** (API Server, puis controller-manager et scheduler), puis les
   kubelets, nœud par nœud. `kubectl` à tout moment.
2. **Non** : on ne saute jamais une version mineure. 1.36 → 1.37 → 1.38. Les versions correctives
   (1.37.0 → 1.37.4), elles, se sautent librement.
3. Un kubelet **plus récent** que l'API Server n'est pas supporté. L'inverse (kubelet 1.36, API
   Server 1.37) est la situation normale pendant une mise à jour.
4. Oui : une mineure d'écart est tolérée dans les deux sens.

</details>

**1.2 - État des lieux et application témoin**

1. Relevez les versions de `kubeadm`, du client et du serveur `kubectl`, et des kubelets.
2. Déployez une application témoin : un Deployment `web` de **4 réplicas** (image
   `public.ecr.aws/wizetraining/nginx:latest`) et un Service `web` sur le port 80. Notez la
   répartition des Pods sur les workers.
3. Un collègue a laissé un Pod de débogage sur `worker1`. Simulez-le : créez un Pod **nu** (sans
   contrôleur) nommé `debug-outil` (image busybox ECR, commande `sleep 36000`), placé **directement**
   sur `worker1` grâce au champ `spec.nodeName`.

<details><summary>Correction</summary>

```bash
kubeadm version -o short
kubectl version
kubectl get nodes          # v1.36.5 partout

kubectl create deployment web --image=public.ecr.aws/wizetraining/nginx:latest --replicas=4
kubectl expose deployment web --port=80
kubectl get pods -o wide -l app=web

kubectl run debug-outil --image=public.ecr.aws/wizetraining/busybox:latest \
  --overrides='{"spec":{"nodeName":"worker1"}}' -- sleep 36000
kubectl get pod debug-outil -o wide          # NODE : worker1
```

`spec.nodeName` court-circuite le scheduler : le kubelet de `worker1` prend le Pod directement.

</details>

**1.3 - Une sonde de disponibilité**

Pour **mesurer** l'impact de la mise à jour, ouvrez un **second terminal** en SSH sur `master` et
lancez-y une boucle qui interroge le Service `web` (par sa ClusterIP) toutes les 2 secondes, en
affichant l'heure et le code HTTP obtenu. Laissez-la tourner pendant tout le lab.

<details><summary>Correction</summary>

```bash
# Terminal 2, sur master
WEB=$(kubectl get svc web -o jsonpath='{.spec.clusterIP}')
while true; do
  echo "$(date +%T) $(curl -s -o /dev/null -m 2 -w '%{http_code}' http://$WEB)"
  sleep 2
done
```

Une ligne `200` toutes les 2 secondes : c'est l'état nominal. Toute autre valeur (`000`) signale
une coupure. Cette boucle tourne **sur le nœud**, hors de Kubernetes : elle n'est pas affectée par
les vidanges et redémarrages qui vont suivre.

</details>

---

## Partie 2 : Mettre à jour le plan de contrôle

**Sur la machine `master` (nœud `controlplane`).**

**2.1 - Changer de dépôt**

Le dépôt `pkgs.k8s.io` est organisé **par version mineure**. Affichez le dépôt déclaré dans
`/etc/apt/sources.list.d/kubernetes.list`, faites-le pointer vers la **v1.37**, mettez à jour la clé
de signature correspondante, puis listez les versions de `kubeadm` disponibles.

<details><summary>Correction</summary>

```bash
cat /etc/apt/sources.list.d/kubernetes.list
# deb [signed-by=/etc/apt/keyrings/kubernetes-1-36-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.36/deb/ /

# Une clé par version mineure, comme lors du provisionnement (kubernetes-1-36-apt-keyring.gpg)
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.37/deb/Release.key \
  | sudo gpg --dearmor --yes -o /etc/apt/keyrings/kubernetes-1-37-apt-keyring.gpg
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-1-37-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.37/deb/ /' \
  | sudo tee /etc/apt/sources.list.d/kubernetes.list

sudo apt-get update
apt-cache madison kubeadm | head -3                  # 1.37.1-1.1, ...
```

🔎 **Piège CKA** - c'est l'étape la plus souvent oubliée. Tant que le dépôt pointe sur `v1.36`,
aucune version 1.37 n'apparaît, quelle que soit la fréquence de vos `apt update`.

> Adaptez le numéro de version exact à ce que liste `apt-cache madison` : la procédure est la même.

</details>

**2.2 - Mettre à jour kubeadm, et lui seul**

Installez la version `1.37.1` de `kubeadm` (format de paquet relevé avec `apt-cache madison`), en
levant puis en rétablissant le blocage `apt-mark`. Pourquoi ne faut-il **pas** mettre à jour le
kubelet à cette étape ?

<details><summary>Correction</summary>

```bash
VERSION=1.37.1-1.1

sudo apt-mark unhold kubeadm
sudo apt-get install -y kubeadm=$VERSION
sudo apt-mark hold kubeadm

kubeadm version -o short       # v1.37.1
```

L'ordre est : `kubeadm` → `kubeadm upgrade apply` (le plan de contrôle) → `kubelet` et `kubectl`.
Mettre à jour le kubelet maintenant le rendrait **plus récent** que l'API Server, ce que la
politique d'écart interdit.

</details>

**2.3 - Planifier, puis appliquer**

Affichez le **plan** de mise à jour proposé par kubeadm : quelles versions, quels composants ? Puis
appliquez la mise à jour vers `v1.37.1`. Pendant l'opération, surveillez la sonde du terminal 2 :
le service a-t-il été interrompu ?

<details><summary>Correction</summary>

```bash
sudo kubeadm upgrade plan              # versions actuelle et cible, composants concernés
sudo kubeadm upgrade apply v1.37.1     # format vX.Y.Z, sans le suffixe du paquet
```

Sur le **premier** nœud du plan de contrôle, `kubeadm upgrade apply` :

* vérifie l'état du cluster et sauvegarde les manifestes dans `/etc/kubernetes/tmp/` ;
* **renouvelle les certificats** du plan de contrôle ;
* remplace les manifestes de `/etc/kubernetes/manifests/` : etcd, API Server, controller-manager et
  scheduler redémarrent un par un ;
* met à jour CoreDNS et kube-proxy.

La sonde affiche toujours `200`. L'API Server est brièvement indisponible (`kubectl` peut échouer
quelques secondes), mais **les Pods ne dépendent pas de l'API Server pour s'exécuter**, seulement
pour être modifiés.

> Sur les **autres** nœuds de plan de contrôle d'un cluster HA, on lance `sudo kubeadm upgrade node`,
> et non `upgrade apply`.

</details>

**2.4 - Le kubelet et kubectl du master**

Vidangez le master, mettez à jour `kubelet` et `kubectl` en `1.37.1`, redémarrez le kubelet, puis
remettez le master en service. Que montre `kubectl get nodes` ?

<details><summary>Correction</summary>

```bash
kubectl drain controlplane --ignore-daemonsets

sudo apt-mark unhold kubelet kubectl
sudo apt-get install -y kubelet=$VERSION kubectl=$VERSION
sudo apt-mark hold kubelet kubectl
sudo systemctl daemon-reload
sudo systemctl restart kubelet

kubectl uncordon controlplane
kubectl get nodes
```

```text
NAME           STATUS   ROLES           VERSION
controlplane   Ready    control-plane   v1.37.1      ← à jour
worker1        Ready    worker          v1.36.5      ← pas encore
worker2        Ready    worker          v1.36.5
```

La colonne `VERSION` est celle du **kubelet** de chaque nœud. Le cluster fonctionne avec un écart
d'une mineure entre le plan de contrôle et les workers : c'est autorisé.

</details>

---

## Partie 3 : Mettre à jour les workers, un par un

**3.1 - Sur `worker1` : dépôt et kubeadm**

Sur `worker1`, faites pointer le dépôt vers la v1.37 et installez `kubeadm` en `1.37.1`, comme sur
le master.

<details><summary>Correction</summary>

```bash
cd ~/lab-admin-k8s && vagrant ssh worker1

# Une clé par version mineure, comme lors du provisionnement (kubernetes-1-36-apt-keyring.gpg)
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.37/deb/Release.key \
  | sudo gpg --dearmor --yes -o /etc/apt/keyrings/kubernetes-1-37-apt-keyring.gpg
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-1-37-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.37/deb/ /' \
  | sudo tee /etc/apt/sources.list.d/kubernetes.list
sudo apt-get update

VERSION=1.37.1-1.1
sudo apt-mark unhold kubeadm
sudo apt-get install -y kubeadm=$VERSION
sudo apt-mark hold kubeadm
```

</details>

**3.2 - 🩺 Vidanger worker1 : un drain qui refuse**

Depuis la machine `master`, vidangez `worker1` en ignorant les DaemonSets. La commande échoue. Lisez le message :
quel Pod est en cause, et pourquoi ? Quelles sont les deux façons de débloquer la situation, et
leurs conséquences ? Choisissez la plus adaptée (le Pod était un outil de débogage jetable).

<details><summary>Correction</summary>

```bash
kubectl drain worker1 --ignore-daemonsets
# error: unable to drain node "worker1" due to error: cannot delete Pods that declare no
# controller (use --force to override): default/debug-outil
```

`debug-outil` est un Pod **nu** : aucun contrôleur ne le recréera ailleurs. `drain` refuse de le
supprimer pour ne pas faire disparaître silencieusement une charge de travail.

| Option | Conséquence |
| --- | --- |
| `--force` | le Pod nu est **supprimé définitivement** |
| supprimer le Pod soi-même, après accord de son propriétaire | identique, mais décision explicite |

```bash
kubectl drain worker1 --ignore-daemonsets --force --delete-emptydir-data
kubectl get nodes                  # worker1 : Ready,SchedulingDisabled
kubectl get pods -o wide -l app=web     # les Pods web ont migré sur worker2
```

| Option de `drain` | Pourquoi |
| --- | --- |
| `--ignore-daemonsets` | **presque toujours requise** : un Pod de DaemonSet (Calico, kube-proxy) ne se déplace pas |
| `--delete-emptydir-data` | requise si un Pod utilise un `emptyDir` : ses données seront perdues |
| `--force` | supprime les Pods sans contrôleur ; ils ne seront **pas** recréés |
| `--timeout=2m` | abandonne au bout du délai au lieu d'attendre indéfiniment |

La sonde du terminal 2 affiche toujours `200` : les Pods sont recréés ailleurs **avant** que le
Service ne perde toutes ses cibles.

</details>

**3.3 - Sur `worker1` : appliquer la mise à jour**

Sur `worker1`, mettez à jour la configuration locale du nœud avec `kubeadm`, puis le kubelet et
`kubectl`, et redémarrez le kubelet. Pourquoi la commande kubeadm n'est-elle pas la même que sur
le master ?

<details><summary>Correction</summary>

```bash
sudo kubeadm upgrade node            # PAS "upgrade apply"

sudo apt-mark unhold kubelet kubectl
sudo apt-get install -y kubelet=$VERSION kubectl=$VERSION
sudo apt-mark hold kubelet kubectl
sudo systemctl daemon-reload
sudo systemctl restart kubelet
```

`kubeadm upgrade apply` met à jour **le cluster** (plan de contrôle, addons) : il ne se lance
qu'une fois, sur le premier master. `kubeadm upgrade node` met à jour **la configuration locale**
d'un nœud : il se lance sur tous les autres nœuds, workers compris.

</details>

**3.4 - Remettre worker1 en service**

Depuis la machine `master`, remettez `worker1` en service. Les Pods `web` qui en étaient partis
reviennent-ils ? Comment rééquilibrer la charge si besoin ?

<details><summary>Correction</summary>

```bash
kubectl uncordon worker1
kubectl get nodes                          # worker1 : Ready, v1.37.1
kubectl get pods -o wide -l app=web        # toujours tous sur worker2
```

`uncordon` rend le nœud **planifiable**, mais Kubernetes ne déplace jamais des Pods qui tournent :
`worker1` restera vide jusqu'aux prochaines créations de Pods. Pour rééquilibrer :

```bash
kubectl rollout restart deployment web
kubectl get pods -o wide -l app=web        # répartis de nouveau
```

</details>

**3.5 - 🩺 Vidanger worker2 : un drain qui attend**

Avant la mise à jour de `worker2`, l'équipe applicative a protégé son service avec un
**PodDisruptionBudget** : au moins **4** Pods `web` doivent rester disponibles. Créez ce PDB
(`web-pdb`, selector `app=web`, `minAvailable: 4`), puis vidangez `worker2` avec un délai maximal
de 60 secondes.

* que se passe-t-il, et quel message lisez-vous ?
* combien de perturbations le PDB autorise-t-il (`kubectl get pdb`) ?
* proposez deux solutions, appliquez-en une, puis mettez `worker2` à jour et remettez-le en service.

<details><summary>Correction</summary>

```bash
kubectl create poddisruptionbudget web-pdb --selector=app=web --min-available=4
kubectl get pdb web-pdb                    # ALLOWED DISRUPTIONS : 0

kubectl drain worker2 --ignore-daemonsets --delete-emptydir-data --timeout=60s
# evicting pod default/web-xxxx
# error when evicting pods/"web-xxxx" -n "default" (will retry after 5s): Cannot evict pod as it
# would violate the pod's disruption budget.
# ... error: unable to drain node "worker2" ... global timeout reached: 1m0s
```

Avec 4 réplicas et `minAvailable: 4`, **aucune** expulsion n'est permise : le drain réessaie en
boucle sans jamais aboutir. C'est le comportement voulu du PDB, qui protège la disponibilité
pendant les interruptions **volontaires** (vidange, mise à jour).

| Solution | Effet |
| --- | --- |
| augmenter les réplicas (`kubectl scale deployment web --replicas=5`) | 1 perturbation devient permise, sans réduire la protection |
| assouplir le PDB (`minAvailable: 3` ou `maxUnavailable: 1`), en accord avec l'équipe | idem, avec une marge plus faible |

```bash
kubectl scale deployment web --replicas=5
kubectl get pdb web-pdb                    # ALLOWED DISRUPTIONS : 1
kubectl drain worker2 --ignore-daemonsets --delete-emptydir-data
```

Sur `worker2` : même procédure qu'en 3.1 et 3.3 (dépôt, `kubeadm`, `kubeadm upgrade node`,
`kubelet`, `kubectl`, redémarrage). Puis, depuis la machine `master` :

```bash
kubectl uncordon worker2
kubectl get nodes                          # trois nœuds Ready en v1.37.1
```

⚠️ Le PDB ne protège **que** des interruptions volontaires. Une panne matérielle ou un dépassement
mémoire ne le respectent pas.

🔎 **Piège CKA** - un `drain` qui ne termine pas a presque toujours l'une de ces causes : un Pod
sans contrôleur (sans `--force`), un `emptyDir` (sans `--delete-emptydir-data`), un DaemonSet (sans
`--ignore-daemonsets`), ou un **PDB** impossible à respecter. Le message nomme le Pod fautif.

</details>

**3.6 - Bilan**

Arrêtez la sonde du terminal 2 (Ctrl+C) et faites le bilan : le service a-t-il été interrompu
pendant toute l'opération ? Vérifiez les versions finales, puis récitez la procédure complète.

<details><summary>Correction</summary>

```bash
kubectl get nodes
kubectl version
kubectl get pods -A | grep -v Running         # aucun Pod en erreur
```

**La procédure complète, à savoir réciter :**

```text
┌─ PLAN DE CONTRÔLE (premier master) ───────────────┐
│ 1. changer le dépôt apt (version mineure)         │
│ 2. apt install kubeadm=<version>                  │
│ 3. kubeadm upgrade plan                           │
│ 4. kubeadm upgrade apply vX.Y.Z                   │
│ 5. kubectl drain <master> --ignore-daemonsets     │
│ 6. apt install kubelet kubectl ; restart kubelet  │
│ 7. kubectl uncordon <master>                      │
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

**4.1 - cordon ou drain ?**

Vous suspectez un problème matériel sur `worker2` et voulez l'**isoler** sans perturber ce qui y
tourne. Rendez-le non planifiable, vérifiez qu'un nouveau Pod (`test`, image nginx ECR) n'y va pas,
puis retrouvez dans l'objet `Node` ce qui a changé. Quelle différence avec `drain` ? Remettez-le en
service.

<details><summary>Correction</summary>

```bash
kubectl cordon worker2
kubectl get nodes                                   # worker2 : Ready,SchedulingDisabled
kubectl get node worker2 -o jsonpath='{.spec.unschedulable}'; echo     # true
kubectl describe node worker2 | grep -i taints      # node.kubernetes.io/unschedulable:NoSchedule

kubectl run test --image=public.ecr.aws/wizetraining/nginx:latest
kubectl get pod test -o wide                        # sur worker1
kubectl delete pod test
kubectl uncordon worker2
```

* `cordon` : **interdit les nouveaux** Pods ; ceux qui tournent continuent.
* `drain` : `cordon` **plus** expulsion des Pods existants.

`cordon` est l'outil du diagnostic : isoler un nœud suspect sans rien interrompre.

</details>

**4.2 - Retirer un nœud du cluster**

L'infrastructure veut récupérer `worker2`. Retirez-le **proprement** du cluster : videz-le,
supprimez l'objet `Node`, puis remettez la machine à zéro. Que **ne** fait **pas** `kubeadm reset`,
et qu'en déduire ?

<details><summary>Correction</summary>

```bash
# Depuis master
kubectl drain worker2 --ignore-daemonsets --delete-emptydir-data
kubectl delete node worker2

# Sur worker2
sudo kubeadm reset -f
sudo rm -rf /etc/cni/net.d
sudo iptables -F && sudo iptables -t nat -F && sudo iptables -t mangle -F && sudo iptables -X
```

`kubeadm reset` le dit lui-même dans sa sortie : il **ne nettoie ni** la configuration CNI
(`/etc/cni/net.d`), **ni** les règles iptables, **ni** le kubeconfig de l'utilisateur. Sans ce
nettoyage, une nouvelle jonction hérite de règles réseau périmées et produit des symptômes
incompréhensibles.

</details>

**4.3 - Réintégrer le nœud**

Faites rejoindre `worker2` au cluster, rendez-lui son rôle `worker`, et vérifiez qu'il est `Ready`
en v1.37.1.

<details><summary>Correction</summary>

```bash
# Sur master
kubeadm token create --print-join-command

# Sur worker2
sudo kubeadm join 10.10.10.10:6443 --token <TOKEN> --discovery-token-ca-cert-hash sha256:<HASH>

# Sur master
kubectl label node worker2 node-role.kubernetes.io/worker=
kubectl get nodes
```

</details>

---

## Partie 5 : Les certificats

Les certificats générés par kubeadm sont valables **un an**. Un cluster jamais mis à jour cesse
brutalement de fonctionner à leur expiration : c'est un incident réel et fréquent.

**5.1 - Les dates d'expiration**

Sur la machine `master`, affichez les dates d'expiration de tous les certificats gérés par kubeadm. Combien de
temps reste-t-il ? Quelle est la durée de vie de l'autorité de certification ? Que remarquez-vous
sur les dates, compte tenu de ce que vous venez de faire ?

<details><summary>Correction</summary>

```bash
sudo kubeadm certs check-expiration
```

```text
CERTIFICATE                EXPIRES                  RESIDUAL TIME   EXTERNALLY MANAGED
admin.conf                 Nov 20, 2027 09:12 UTC   364d            no
apiserver                  Nov 20, 2027 09:12 UTC   364d            no
apiserver-etcd-client      Nov 20, 2027 09:12 UTC   364d            no
...
CERTIFICATE AUTHORITY      EXPIRES                  RESIDUAL TIME
ca                         Nov 18, 2036 09:12 UTC   9y
```

Les certificats expirent dans **un an à compter d'aujourd'hui** : `kubeadm upgrade apply` les a
renouvelés (Partie 2). Un cluster mis à jour au moins une fois par an n'expire donc jamais : c'est
le meilleur argument en faveur d'un cycle de mise à jour régulier. L'autorité de certification,
elle, dure **10 ans**.

</details>

**5.2 - Renouveler manuellement**

Renouvelez **tous** les certificats avec kubeadm. Les composants du plan de contrôle utilisent-ils
immédiatement les nouveaux certificats ? Faites-les redémarrer, puis mettez à jour votre propre
kubeconfig, qui contient lui aussi un certificat.

<details><summary>Correction</summary>

```bash
sudo kubeadm certs renew all
# ... You must restart the kube-apiserver, kube-controller-manager, kube-scheduler and etcd,
#     so that they can use the new certificates.
```

Non : les static pods ont chargé leurs certificats au démarrage. L'astuce pour les redémarrer
consiste à retirer leurs manifestes du répertoire surveillé, puis à les remettre :

```bash
sudo mv /etc/kubernetes/manifests /etc/kubernetes/manifests.tmp
sleep 20
sudo crictl ps | grep -cE "kube-apiserver|etcd"      # 0 : plan de contrôle arrêté
sudo mv /etc/kubernetes/manifests.tmp /etc/kubernetes/manifests
sleep 40

sudo cp /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
kubectl get nodes
sudo kubeadm certs check-expiration
```

Le certificat du **kubelet** se renouvelle seul, par l'API de demande de certificats
(`rotateCertificates: true` dans `/var/lib/kubelet/config.yaml`).

⏱️ **Réflexe examen** - déplacer le répertoire `manifests` arrête **tout** le plan de contrôle ; le
remettre le relance. C'est le levier d'intervention de base sur un cluster kubeadm (Labs 03 et 16).

</details>

---

## Partie 6 : Plan de contrôle hautement disponible

> Compétence CKA : *implement and configure a highly-available control plane*. Les trois VM du lab
> ne permettent pas de monter un vrai cluster HA : cette partie se fait sur papier, avec une
> vérification sur votre cluster.

**6.1 - Questions**

À l'aide de la page *Options for Highly Available Topology* de la documentation, répondez :

1. Quelles sont les deux topologies possibles, et laquelle kubeadm produit-il par défaut ?
2. Combien de membres etcd faut-il pour tolérer **une** panne ? **Deux** pannes ? Pourquoi un
   quatrième membre n'apporte-t-il rien par rapport à trois ?
3. Avec trois API Servers, à quelle adresse les kubelets et `kubectl` doivent-ils s'adresser ? Quel
   paramètre kubeadm la porte, et quand doit-il être défini ?
4. Le controller-manager et le scheduler tournent-ils activement sur les trois masters ? Vérifiez
   sur votre cluster comment ils se coordonnent.
5. Quelle option de `kubeadm join` distingue l'ajout d'un master de celui d'un worker ?

<details><summary>Correction</summary>

**1. Les deux topologies**

*Empilée* (*stacked*), celle de kubeadm par défaut : chaque master héberge son API Server **et** un
membre etcd. Simple et économique, mais la perte d'un nœud fait perdre les deux à la fois.

```text
      ┌────────── VIP / équilibreur : 10.10.10.100:6443 ──────────┐
      │                       │                       │
 ┌────┴─────┐           ┌─────┴────┐            ┌─────┴────┐
 │ master1  │           │ master2  │            │ master3  │
 │ apiserver│           │ apiserver│            │ apiserver│
 │ etcd     │◄─────────►│ etcd     │◄──────────►│ etcd     │
 └──────────┘           └──────────┘            └──────────┘
```

*Externe* : etcd tourne sur des machines dédiées. Plus résilient, plus coûteux (6 machines au
minimum).

**2. Le quorum etcd**

etcd utilise le consensus Raft : il lui faut une **majorité stricte** de membres en vie.

| Membres | Majorité | Pannes tolérées |
| --- | --- | --- |
| 3 | 2 | **1** |
| 4 | 3 | 1 |
| 5 | 3 | **2** |

Un quatrième membre ne tolère pas une panne de plus, mais ralentit chaque écriture : on choisit
toujours un nombre **impair**.

**3. Le point d'entrée unique**

Un équilibreur de charge (ou une IP virtuelle) devant les API Servers. C'est le
`controlPlaneEndpoint` de la configuration kubeadm. Il doit être défini **dès le premier
`kubeadm init`** : il est inscrit dans les certificats et les kubeconfigs, et l'ajouter après coup
impose de tout régénérer.

**4. L'élection d'un leader**

Non : un seul controller-manager et un seul scheduler travaillent à un instant donné ; les autres
attendent. Ils se coordonnent par un objet `Lease`, que vous pouvez observer sur votre cluster :

```bash
kubectl get leases -n kube-system
# kube-controller-manager   controlplane_xxxx   ...
# kube-scheduler            controlplane_xxxx   ...
```

**5. Joindre un master**

```bash
# Sur le premier master : publier les certificats partagés, chiffrés, dans le cluster
sudo kubeadm init phase upload-certs --upload-certs        # affiche une clé de certificat

# Sur le nouveau master
sudo kubeadm join 10.10.10.100:6443 \
  --token <TOKEN> \
  --discovery-token-ca-cert-hash sha256:<HASH> \
  --control-plane \
  --certificate-key <CLÉ>
```

C'est l'option `--control-plane` qui en fait un master.

</details>

---

## 🧹 Nettoyage

```bash
kubectl delete pdb web-pdb
kubectl delete deployment web
kubectl delete service web
```

## ✅ État attendu en fin de lab

* `kubectl get nodes` : `controlplane`, `worker1`, `worker2` en `Ready`, version **v1.37.1** ;
* `kubeadm`, `kubelet` et `kubectl` en 1.37.1 et bloqués (`apt-mark showhold`) ;
* certificats valables un an ;
* plus d'application témoin dans `default`.

---

## Points clés CKA

* Le kubelet ne doit **jamais** être plus récent que l'API Server : plan de contrôle d'abord. On ne
  saute **jamais** une version mineure.
* Changer le dépôt apt **avant** tout : il est organisé par version mineure.
* `kubeadm upgrade apply` sur le **premier** master ; `kubeadm upgrade node` partout ailleurs.
* Une mise à jour bien menée ne coupe pas le service : les Pods ne dépendent pas de l'API Server
  pour s'exécuter.
* `cordon` interdit les nouveaux Pods ; `drain` vide en plus le nœud ; `uncordon` ne ramène rien.
* Un `drain` bloqué : Pod sans contrôleur (`--force`), `emptyDir`, DaemonSet, ou **PDB** (lisez
  `ALLOWED DISRUPTIONS`).
* Retirer un nœud : `drain` → `delete node` → `kubeadm reset` **et** nettoyage CNI et iptables.
* Certificats : 1 an, CA 10 ans. `kubeadm certs check-expiration` / `renew all`, puis redémarrer le
  plan de contrôle. `upgrade apply` les renouvelle.
* HA : etcd en nombre **impair**, `controlPlaneEndpoint` dès le premier `init`, un leader par `Lease`.
