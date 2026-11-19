# LAB 04 — Pods, namespaces, labels et selectors

> **Cluster : `cluster-app`** | **Durée : ~55 min**
> **Domaines CKA :** Workloads & Scheduling (15 %) · Services & Networking (20 %, connectivité entre Pods)
> **Prérequis :** Lab 00 terminé, alias `k` et variable `$do` en place.

Le **Pod** est l'unité atomique de Kubernetes. Vous ne déployez jamais un conteneur : vous déployez
un Pod, qui contient un ou plusieurs conteneurs partageant le même réseau (même IP, même
`localhost`) et les mêmes volumes.

## Objectifs

1. Explorer le cluster et comprendre le rôle des **namespaces**.
2. Créer des Pods en mode **impératif** puis **déclaratif**.
3. Inspecter, lire les logs, entrer dans un conteneur, rediriger un port.
4. Organiser les objets avec les **labels**, les retrouver avec les **selectors**.
5. Vérifier la **connectivité entre Pods**, y compris entre namespaces.

---

## Partie 1 : Namespaces

Un namespace est un **cloisonnement administratif** : il partitionne les noms, et sert de point
d'accroche aux quotas (Lab 09) et au RBAC (Lab 14). Ce n'est **pas** un cloisonnement réseau.

**1.1** — Listez les namespaces existants et expliquez le rôle de chacun.

<details><summary>Correction</summary>

```bash
k get namespaces
# ou : k get ns
```

| Namespace | Rôle |
| --- | --- |
| `default` | là où atterrissent vos objets si vous ne précisez rien |
| `kube-system` | les composants du cluster (CoreDNS, kube-proxy, CNI…) — on n'y déploie pas d'appli |
| `kube-public` | lisible sans authentification ; contient surtout la ConfigMap `cluster-info` |
| `kube-node-lease` | les *leases* de heartbeat des nœuds (détection de panne de nœud) |

```bash
# Le contenu de kube-public, lisible même anonymement
k get configmap cluster-info -n kube-public -o yaml
```

</details>

**1.2** — Créez un namespace `k8s-lab` et faites-en votre namespace courant.

<details><summary>Correction</summary>

```bash
k create ns k8s-lab

# Devenir "résident" du namespace, pour éviter de taper -n à chaque commande
k config set-context --current --namespace=k8s-lab

# Vérification
k config view --minify | grep namespace
```

⏱️ **Réflexe examen** — beaucoup de tâches CKA précisent un namespace. Positionner le namespace
courant une fois vaut mieux que d'oublier `-n` une fois sur dix.

🔎 **Piège CKA** — pensez à **revenir** au namespace attendu entre deux tâches. Une réponse
parfaite dans le mauvais namespace vaut zéro point.

</details>

**1.3** — Certaines ressources ne sont pas *namespacées*. Lesquelles ?

<details><summary>Correction</summary>

```bash
# Les ressources namespacées
k api-resources --namespaced=true | head -20

# Les ressources globales au cluster
k api-resources --namespaced=false
```

On y trouve : `nodes`, `persistentvolumes`, `storageclasses`, `clusterroles`,
`clusterrolebindings`, `namespaces` eux-mêmes, `customresourcedefinitions`…

Conséquence pratique : supprimer un namespace supprime tous les Pods qu'il contient, mais **pas**
les PersistentVolumes qu'ils utilisaient.

</details>

---

## Partie 2 : Pods en mode impératif

**2.1** — Lancez un Pod `webserver` à partir de l'image `nginx`, dans le namespace `k8s-lab`.
Sur quel nœud a-t-il atterri ? Quelle est son IP ?

<details><summary>Correction</summary>

```bash
k run webserver --image=nginx
k get pods -o wide
```

La colonne `NODE` donne le nœud choisi par le **scheduler**, la colonne `IP` l'adresse attribuée
par le CNI (Cilium). Ces deux décisions ne sont pas les vôtres : le scheduler place, le CNI adresse.

</details>

**2.2** — Lancez un Pod `tools` à partir de `busybox` qui exécute `sleep 3600`.

<details><summary>Correction</summary>

```bash
k run tools --image=busybox -- sleep 3600
```

🔎 **Piège CKA** — le `--` sépare les options de `kubectl` de la commande passée au conteneur.
Sans `sleep`, `busybox` termine immédiatement et le Pod boucle en `CrashLoopBackOff` : ce n'est pas
une panne, c'est un conteneur qui a fini son travail.

</details>

**2.3** — Tentez de créer un **second** Pod nommé `tools` dans le même namespace. Que se passe-t-il ?

<details><summary>Réponse</summary>

```text
Error from server (AlreadyExists): pods "tools" already exists
```

Le nom d'un objet est unique **par type et par namespace**. Vous pouvez avoir un Pod `tools` dans
`default` et un autre dans `k8s-lab` : ce sont deux objets distincts, dont les noms DNS diffèrent
(`tools.default` vs `tools.k8s-lab`).

</details>

**2.4** — Les quatre commandes d'inspection. Pour le Pod `webserver` :
affichez ses détails et ses événements, lisez ses logs, ouvrez un shell dedans, et rendez-le
accessible depuis votre poste sur `http://localhost:8080`.

<details><summary>Correction</summary>

```bash
# 1. Tout savoir : configuration, état, ÉVÉNEMENTS (la section la plus utile)
k describe pod webserver

# 2. La sortie standard du conteneur
k logs webserver
k logs webserver -f                 # suivre en direct
k logs webserver --tail=20          # les 20 dernières lignes

# 3. Entrer dans le conteneur
k exec -it webserver -- /bin/bash
# ou une seule commande :
k exec webserver -- nginx -v

# 4. Tunnel depuis votre poste vers le Pod
k port-forward pod/webserver 8080:80
```

⏱️ **Réflexe examen** — devant un Pod qui ne démarre pas, `describe` d'abord (la cause est presque
toujours dans les `Events` en bas), `logs` ensuite. Vous systématiserez ce réflexe au Lab 15.

</details>

---

## Partie 3 : Pods en mode déclaratif

C'est l'approche de production : l'état désiré est décrit dans un fichier, versionné dans Git.

**3.1** — Générez (sans créer) le manifeste d'un Pod `tools2`, image `busybox`,
commande `sleep 1500`, dans `k8s-lab`. Puis appliquez-le.

<details><summary>Correction</summary>

```bash
k run tools2 --image=busybox -n k8s-lab $do -- sleep 1500 > pod-tools2.yaml
cat pod-tools2.yaml
k apply -f pod-tools2.yaml
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  labels:
    run: tools2
  name: tools2
  namespace: k8s-lab
spec:
  containers:
  - args: ["sleep", "1500"]
    image: busybox
    name: tools2
```

</details>

**3.2** — Modifiez l'image du Pod `tools2` en `busybox:1.36`. Que constatez-vous ?

<details><summary>Correction et explication</summary>

```bash
k edit pod tools2
# ou : k set image pod/tools2 tools2=busybox:1.36
```

L'image **est** modifiable à chaud sur un Pod (le conteneur est recréé). En revanche, la plupart
des autres champs ne le sont pas :

```text
The Pod "tools2" is invalid: spec: Forbidden: pod updates may not change fields other than
`spec.containers[*].image`, `spec.initContainers[*].image`, `spec.activeDeadlineSeconds`,
`spec.tolerations` (only additions) ...
```

Un Pod est **quasi-immuable**. Pour changer autre chose, il faut le recréer :

```bash
k replace --force -f pod-tools2.yaml     # delete + create en une commande
```

C'est précisément pour cette raison qu'on n'exploite jamais des Pods nus en production, mais des
Deployments (Lab 02), qui savent remplacer les Pods pour vous.

</details>

---

## Partie 4 : Labels et selectors

Avec quelques centaines de Pods, le nom ne suffit plus. Les **labels** classent, les **selectors**
retrouvent. Tout le reste de Kubernetes en dépend : un Service choisit ses Pods par selector, un
ReplicaSet reconnaît ses Pods par selector, un NetworkPolicy désigne ses cibles par selector.

**4.1** — Créez un namespace `dev` portant le label `formation=k8s`.

<details><summary>Correction</summary>

```bash
k create ns dev
k label namespace dev formation=k8s

k get ns --show-labels
```

Notez que tous les namespaces portent déjà automatiquement le label
`kubernetes.io/metadata.name=<nom>`. Il est très pratique dans les NetworkPolicies (Lab 06).

</details>

**4.2** — Dans `dev`, créez par YAML un Pod `nginx1` (image `nginx`) portant le label
`app=frontend`.

<details><summary>Correction — nginx-labels.yaml</summary>

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx1
  namespace: dev
  labels:
    app: frontend
spec:
  containers:
  - name: nginx
    image: nginx
    ports:
    - containerPort: 80
```

```bash
k apply -f nginx-labels.yaml
```

</details>

**4.3** — Vous avez oublié la version. Ajoutez `rel=beta` à `nginx1` **sans le recréer**.
Puis créez `nginx2` avec `app=frontend` et `rel=stable`.

<details><summary>Correction</summary>

```bash
k label -n dev pod nginx1 rel=beta
k run nginx2 --image=nginx -n dev --labels="app=frontend,rel=stable"

# Écraser un label existant exige --overwrite
k label -n dev pod nginx1 rel=alpha --overwrite
k label -n dev pod nginx1 rel=beta  --overwrite

# Supprimer un label : suffixer la clé par un tiret
k label -n dev pod nginx1 rel-
k label -n dev pod nginx1 rel=beta
```

</details>

**4.4** — Affichez les labels, puis filtrez :

* les Pods en version `stable` ;
* les Pods qui **possèdent** le label `rel`, quelle qu'en soit la valeur ;
* les Pods qui ne le possèdent **pas** ;
* les Pods dont `rel` vaut `beta` **ou** `stable`.

<details><summary>Correction</summary>

```bash
k get po -n dev --show-labels          # tous les labels
k get po -n dev -L app,rel             # en colonnes

k get po -n dev -l rel=stable          # égalité
k get po -n dev -l rel                 # présence de la clé
k get po -n dev -l '!rel'              # absence (quoter pour le shell !)
k get po -n dev -l 'rel in (beta,stable)'
k get po -n dev -l 'rel notin (beta)'
k get po -n dev -l app=frontend,rel=beta    # la virgule = ET logique
```

🔎 **Piège CKA** — il n'y a **pas de OU** entre deux clés différentes. `a=1,b=2` signifie
« a=1 **et** b=2 ». Le seul OU disponible est `in (…)` sur une même clé.

</details>

**4.5 — Annotations.** Ajoutez à `nginx1` l'annotation
`wizetraining.com/equipe=les K8S dev`, puis vérifiez.

<details><summary>Correction et différence avec un label</summary>

```bash
k annotate -n dev pod nginx1 wizetraining.com/equipe="les K8S dev"
k describe pod -n dev nginx1 | grep -A2 Annotations
```

| | Label | Annotation |
| --- | --- | --- |
| Sert à | **sélectionner** des objets | porter des **métadonnées** |
| Interrogeable par selector | oui | **non** |
| Taille | 63 caractères max par valeur | jusqu'à 256 Ko |
| Exemples réels | `app`, `tier`, `env` | `kubectl.kubernetes.io/last-applied-configuration`, les annotations d'un Ingress Controller |

</details>

**4.6 — Suppression par selector.** Supprimez d'une seule commande tous les Pods de `dev`
portant `app=frontend`.

<details><summary>Correction</summary>

```bash
k delete po -n dev -l app=frontend

# Accélérer une suppression qui traîne (le grace period par défaut est de 30 s)
k delete po -n dev -l app=frontend --force --grace-period=0
```

</details>

---

## Partie 5 : Connectivité entre Pods

Compétence CKA explicite : *understand connectivity between Pods*.

**5.1** — Récupérez l'IP du Pod `webserver` (namespace `k8s-lab`), puis depuis un Pod du namespace
`dev`, joignez-le. Le changement de namespace bloque-t-il le réseau ?

<details><summary>Correction</summary>

```bash
IP=$(k get pod webserver -n k8s-lab -o jsonpath='{.status.podIP}')
echo $IP

k run testeur --image=busybox -n dev --rm -it --restart=Never -- wget -qO- $IP
```

**Résultat : ça passe.** Le modèle réseau de Kubernetes impose trois règles :

1. Tout Pod peut joindre tout autre Pod **sans NAT**, quel que soit le nœud.
2. Tout nœud peut joindre tout Pod sans NAT.
3. L'IP qu'un Pod voit de lui-même est celle que les autres voient.

Le namespace est une frontière **administrative**, pas réseau. Pour construire une frontière
réseau, il faut des **NetworkPolicies** — c'est l'objet du Lab 06.

⏱️ **Réflexe examen** — `--rm -it --restart=Never` crée un Pod jetable, exécute la commande et le
supprime. C'est l'outil de diagnostic réseau le plus rapide de l'examen.

</details>

**5.2** — Sur quel nœud tourne `tools` ? Trouvez-le de deux manières.

<details><summary>Correction</summary>

```bash
k get pods -n k8s-lab -o wide
k get pod tools -n k8s-lab -o jsonpath='{.spec.nodeName}'
```

</details>

**5.3 — Bonus.** Deux conteneurs dans un même Pod partagent `localhost`. Vérifiez-le.

<details><summary>Correction</summary>

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: deux-conteneurs
  namespace: k8s-lab
spec:
  containers:
  - name: web
    image: nginx
  - name: client
    image: busybox
    command: ["sh", "-c", "sleep 3600"]
```

```bash
k apply -f deux-conteneurs.yaml
k exec -it deux-conteneurs -c client -- wget -qO- localhost:80
```

Le conteneur `client` joint `nginx` sur `localhost` : les deux conteneurs partagent le même
*network namespace*, donc la même IP et la même pile de ports. Conséquence immédiate : **deux
conteneurs d'un même Pod ne peuvent pas écouter sur le même port.**

🔎 **Piège CKA** — avec plusieurs conteneurs, `kubectl logs` et `kubectl exec` exigent `-c <nom>`.

</details>

---

## 🧹 Nettoyage

```bash
k delete ns dev
k delete pod webserver tools tools2 deux-conteneurs -n k8s-lab --ignore-not-found
```

Gardez le namespace `k8s-lab`, il resservira.

---

## Points clés CKA

* Le namespace cloisonne les **noms**, les **quotas** et les **droits** — jamais le **réseau**.
* Un Pod est quasi-immuable : seule l'image (et quelques champs) se modifie à chaud.
* `describe` → section `Events` : le premier réflexe de diagnostic.
* Les selectors ne connaissent que le **ET** ; le OU n'existe que via `in (…)`.
* Label = pour sélectionner. Annotation = pour documenter ou configurer un contrôleur.
* Tout Pod joint tout Pod, sans NAT, quel que soit le nœud ou le namespace.
