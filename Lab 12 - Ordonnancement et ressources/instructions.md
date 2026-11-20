# LAB 12 - Ordonnancement, ressources et autoscaling

> **Cluster : `cluster-app`** | **Durée : ~70 min**
> **Domaines CKA :** Workloads & Scheduling (15 %) - *configure Pod admission and scheduling (limits, node affinity, etc.)*,
> *configure workload autoscaling* ·
> Troubleshooting (30 %) - *monitor resource usage of clusters and applications*
> **Prérequis :** cluster de 3 workers (`worker-node01`, `worker-node02`, `worker-node03`).

Le **scheduler** choisit le nœud de chaque Pod en fonction des ressources disponibles et des
contraintes que vous exprimez. Ce lab couvre les deux questions qui décident du placement :
**où** un Pod a le droit d'aller, et **combien** il réserve.

Les parties 1 à 4 sont **indépendantes** de l'application Countvisit : travaillez dans un namespace
dédié `sched`. La partie 5 revient sur Countvisit pour la rendre élastique.
Image utilisée : `public.ecr.aws/wizetraining/nginx:latest`.

```bash
kubectl create namespace sched
kubectl config set-context --current --namespace=sched
```

## Objectifs

1. Contrôler **où** tournent les Pods : `nodeSelector`, **taints/tolerations**, **anti-affinité**.
2. Dimensionner les Pods : **requests**, **limits**, classes de **QoS**, `OOMKilled`.
3. Encadrer un namespace avec un **LimitRange** et un **ResourceQuota**.
4. Mesurer la consommation réelle avec `kubectl top`.
5. Lire les messages d'un Pod `Pending` et d'un Pod `OOMKilled`.
6. Rendre Countvisit élastique avec un **HorizontalPodAutoscaler**.

**Documentation utile :** [Affecter des Pods aux nœuds](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/) · [Taints et tolerations](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/) · [Gérer les ressources des conteneurs](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/) · [QoS des Pods](https://kubernetes.io/docs/concepts/workloads/pods/pod-qos/) · [LimitRange](https://kubernetes.io/docs/concepts/policy/limit-range/) · [ResourceQuota](https://kubernetes.io/docs/concepts/policy/resource-quotas/) · [HorizontalPodAutoscaler](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale-walkthrough/)

---

## Partie 1 : Placer les Pods

### 1.1 - nodeSelector (révision du Lab 04)

**1.** Simulez une infrastructure hétérogène en labellisant les nœuds : `worker-node01` → `disk=hdd`,
`worker-node02` et `worker-node03` → `disk=ssd`.

**2.** Créez un Pod `pod-ssd` (nginx ECR) qui doit tourner **uniquement** sur un nœud `disk=ssd`
(`nodeSelector`). Sur quel nœud arrive-t-il ? Que se passe-t-il si vous demandez `disk=nvme` ?

<details><summary>Correction</summary>

```bash
kubectl label node worker-node01 disk=hdd
kubectl label node worker-node02 worker-node03 disk=ssd
kubectl get nodes -L disk
```

```yaml
# pod-ssd.yaml
apiVersion: v1
kind: Pod
metadata:
  name: pod-ssd
spec:
  nodeSelector:
    disk: ssd
  containers:
  - name: nginx
    image: public.ecr.aws/wizetraining/nginx:latest
```

```bash
kubectl apply -f pod-ssd.yaml
kubectl get pod pod-ssd -o wide        # worker-node02 ou worker-node03
```

Avec `disk: nvme`, aucun nœud ne correspond : le Pod reste `Pending`, et `kubectl describe pod`
affiche `0/4 nodes are available: ... didn't match Pod's node affinity/selector`.

</details>

### 1.2 - Taints et tolerations

Un **taint** *repousse* les Pods d'un nœud, sauf ceux qui portent la **toleration** correspondante.
C'est le mécanisme qui sert à réserver un nœud (matériel dédié, équipe, maintenance).

**3.** Posez sur `worker-node01` le taint `team=blue:NoSchedule`. Créez un Pod `pod-hdd` avec un
`nodeSelector` `disk=hdd` (il ne peut donc aller que sur `worker-node01`). Que se passe-t-il ?
Lisez le message dans `describe`.

<details><summary>Correction</summary>

```bash
kubectl taint nodes worker-node01 team=blue:NoSchedule
kubectl describe node worker-node01 | grep -i taint

kubectl run pod-hdd --image=public.ecr.aws/wizetraining/nginx:latest \
  --overrides='{"spec":{"nodeSelector":{"disk":"hdd"}}}'
kubectl get pod pod-hdd                       # Pending
kubectl describe pod pod-hdd | tail -3
# 0/4 nodes are available: 1 node(s) had untolerated taint {team: blue}, ...
```

| Effet | Nouveaux Pods | Pods déjà en place |
| --- | --- | --- |
| `NoSchedule` | refusés | conservés |
| `PreferNoSchedule` | évités si possible | conservés |
| `NoExecute` | refusés | **expulsés** |

</details>

**4.** Ajoutez la toleration adéquate pour que `pod-hdd` soit planifié sur `worker-node01`.

<details><summary>Correction</summary>

```yaml
# pod-hdd.yaml
apiVersion: v1
kind: Pod
metadata:
  name: pod-hdd
spec:
  nodeSelector:
    disk: hdd
  tolerations:
  - key: team
    operator: Equal
    value: blue
    effect: NoSchedule
  containers:
  - name: nginx
    image: public.ecr.aws/wizetraining/nginx:latest
```

```bash
kubectl delete pod pod-hdd && kubectl apply -f pod-hdd.yaml
kubectl get pod pod-hdd -o wide        # worker-node01
```

🔎 **Piège CKA** - une toleration **autorise** un nœud tainté, elle **n'attire pas** le Pod vers lui.
C'est le rôle du `nodeSelector` ou de l'affinité. Pour réserver un nœud à une équipe, il faut donc
le taint **et** un label.

C'est aussi pourquoi le master ne reçoit aucun Pod applicatif : kubeadm y pose le taint
`node-role.kubernetes.io/control-plane:NoSchedule`.

</details>

### 1.3 - Anti-affinité de Pods

Pour la haute disponibilité, on ne veut pas que tous les réplicas d'une application tombent avec un
seul nœud.

**5.** Créez un Deployment `web-ha` (nginx ECR, 3 réplicas, label `app: web-ha`) avec une
**podAntiAffinity** de type *required* : deux Pods `app=web-ha` ne peuvent pas partager le même nœud
(`topologyKey: kubernetes.io/hostname`). Où atterrissent les Pods ? Combien sont `Running` alors que
le taint est toujours posé sur `worker-node01` ? Et à 4 réplicas ?

<details><summary>Correction</summary>

```yaml
# web-ha.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-ha
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web-ha
  template:
    metadata:
      labels:
        app: web-ha
    spec:
      affinity:
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
          - labelSelector:
              matchLabels:
                app: web-ha
            topologyKey: kubernetes.io/hostname
      containers:
      - name: nginx
        image: public.ecr.aws/wizetraining/nginx:latest
```

```bash
kubectl apply -f web-ha.yaml
kubectl get pods -l app=web-ha -o wide
```

Avec le taint sur `worker-node01` : 2 Pods `Running` (node02 et node03), 1 `Pending` : il ne reste
aucun nœud libre, le Deployment n'ayant pas la toleration. À 4 réplicas : 2 `Pending`.

`topologyKey` fixe l'échelle de la dispersion : `kubernetes.io/hostname` = un Pod par **nœud** ;
`topology.kubernetes.io/zone` = un Pod par **zone**.

</details>

**6.** Retirez le taint. Les Pods `Pending` se planifient-ils ? Combien au maximum ? Que changerait
`preferredDuringSchedulingIgnoredDuringExecution` ?

<details><summary>Correction</summary>

```bash
kubectl taint nodes worker-node01 team=blue:NoSchedule-      # le "-" final retire le taint
kubectl get pods -l app=web-ha -o wide
```

Les Pods `Pending` sont planifiés dès qu'un nœud devient éligible. Mais avec 3 workers et une règle
*required*, 3 Pods au maximum peuvent tourner : le 4e reste `Pending`.

Avec `preferred...`, la dispersion devient un **souhait** : le scheduler essaie de l'honorer, mais
place quand même le Pod si c'est impossible. Aucun Pod ne reste `Pending`. En production, c'est
souvent le meilleur compromis.

🧹 `kubectl delete deployment web-ha; kubectl delete pod pod-ssd pod-hdd; kubectl label nodes worker-node01 worker-node02 worker-node03 disk-`

</details>

---

## Partie 2 : Requests, limits et QoS

* **Requests** : ce que le conteneur **réserve**. **C'est la seule valeur que le scheduler regarde.**
* **Limits** : le **plafond**. CPU dépassé → le conteneur est **ralenti** (*throttling*).
  Mémoire dépassée → il est **tué** (`OOMKilled`).

**2.1 - Une première déclaration**

Créez un Pod `res-pod` (nginx ECR) avec des requests `cpu: 100m`, `memory: 64Mi` et des limits
`cpu: 200m`, `memory: 128Mi`. Quelle est sa classe de **QoS** (champ `.status.qosClass`) ?

<details><summary>Correction</summary>

```yaml
# res-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: res-pod
spec:
  containers:
  - name: nginx
    image: public.ecr.aws/wizetraining/nginx:latest
    resources:
      requests: { cpu: 100m, memory: 64Mi }
      limits:   { cpu: 200m, memory: 128Mi }
```

```bash
kubectl apply -f res-pod.yaml
kubectl get pod res-pod -o jsonpath='{.status.qosClass}'; echo      # Burstable
```

`100m` = 100 millicores = 0,1 CPU. `64Mi` = 64 mébioctets.

</details>

**2.2 - Les trois classes de QoS**

Quelle QoS aurait un Pod avec **requests = limits** pour le CPU et la mémoire ? Et un Pod sans
aucune section `resources` ? Et un Pod qui ne déclare **que** des limits ? Vérifiez en créant les
Pods `qos-guaranteed`, `qos-besteffort` et `qos-limits-only`.

<details><summary>Correction</summary>

```bash
kubectl run qos-guaranteed --image=public.ecr.aws/wizetraining/nginx:latest \
  --overrides='{"spec":{"containers":[{"name":"c","image":"public.ecr.aws/wizetraining/nginx:latest","resources":{"requests":{"cpu":"100m","memory":"64Mi"},"limits":{"cpu":"100m","memory":"64Mi"}}}]}}'
kubectl run qos-besteffort --image=public.ecr.aws/wizetraining/nginx:latest
kubectl run qos-limits-only --image=public.ecr.aws/wizetraining/nginx:latest \
  --overrides='{"spec":{"containers":[{"name":"c","image":"public.ecr.aws/wizetraining/nginx:latest","resources":{"limits":{"cpu":"100m","memory":"64Mi"}}}]}}'

kubectl get pods -o custom-columns=NOM:.metadata.name,QOS:.status.qosClass
```

| QoS | Condition | Sous pression mémoire sur le nœud |
| --- | --- | --- |
| `Guaranteed` | requests = limits, CPU **et** mémoire, pour **tous** les conteneurs | évincé en dernier |
| `Burstable` | au moins une request ou limit, sans égalité stricte | évincé ensuite |
| `BestEffort` | aucune request ni limit | évincé **en premier** |

🔎 **Piège CKA** - un Pod qui ne déclare **que** des limits est `Guaranteed` : Kubernetes recopie
automatiquement les limits dans les requests.

</details>

**2.3 - 🩺 Un Pod trop gourmand**

Créez un Pod `trop-gros` (nginx ECR) qui **demande** (`requests`) `100` CPU. Que se passe-t-il ?
Quel est le message exact ? Que prouve-t-il sur le rôle des requests ?

<details><summary>Correction</summary>

```bash
kubectl run trop-gros --image=public.ecr.aws/wizetraining/nginx:latest \
  --overrides='{"spec":{"containers":[{"name":"c","image":"public.ecr.aws/wizetraining/nginx:latest","resources":{"requests":{"cpu":"100"}}}]}}'
kubectl get pod trop-gros                    # Pending
kubectl describe pod trop-gros | tail -3
# 0/4 nodes are available: ... 3 Insufficient cpu ...
```

Le scheduler place les Pods selon les **requests** (réservations), **pas** selon la consommation
réelle. Un nœud à 5 % de CPU consommé peut refuser un Pod si ses requests cumulées sont saturées :

```bash
kubectl describe node worker-node02 | grep -A8 "Allocated resources"
```

**Récapitulatif des causes d'un Pod `Pending`** (message dans `describe pod`) :

| Message | Cause |
| --- | --- |
| `didn't match Pod's node affinity/selector` | aucun nœud ne porte le label demandé |
| `had untolerated taint` | taint sans toleration |
| `Insufficient cpu` / `Insufficient memory` | requests supérieures à la capacité libre |
| `didn't match pod anti-affinity rules` | règle d'anti-affinité impossible à satisfaire |
| `unbound immediate PersistentVolumeClaims` | volume non disponible (Lab 08) |

</details>

**2.4 - 🩺 OOMKilled**

Déployez le Pod ci-dessous (limite de 50Mi, tente d'allouer 100M) et observez-le. Quel état, quel
code de sortie ? Pourquoi la mémoire et le CPU ne se comportent-ils pas de la même façon ?

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: oom-test
spec:
  containers:
  - name: stress
    image: polinux/stress
    resources:
      limits:
        memory: 50Mi
    command: ["stress"]
    args: ["--vm", "1", "--vm-bytes", "100M", "--vm-hang", "1"]
```

*(Cette image n'est pas sur ECR : si elle n'est pas accessible depuis votre cluster, prévenez le
formateur.)*

<details><summary>Correction</summary>

```bash
kubectl apply -f oom-test.yaml
kubectl get pod oom-test -w                   # OOMKilled, puis CrashLoopBackOff
kubectl describe pod oom-test | grep -A4 "Last State"
# Reason: OOMKilled   Exit Code: 137
```

| Ressource | Nature | Dépassement de la limite |
| --- | --- | --- |
| CPU | **compressible** | le conteneur est ralenti, il continue de tourner |
| Mémoire | **incompressible** | le conteneur est tué (SIGKILL, code **137**) |

⏱️ **Réflexe examen** - `Exit Code: 137` = tué par SIGKILL, presque toujours un dépassement mémoire.
Corrigez la limite, ou l'application.

🧹 `kubectl delete pod res-pod qos-guaranteed qos-besteffort qos-limits-only trop-gros oom-test`

</details>

---

## Partie 3 : LimitRange et ResourceQuota

* **LimitRange** : agit sur **chaque conteneur** à sa création (valeurs par défaut, bornes).
* **ResourceQuota** : agit sur **l'ensemble du namespace** (le « budget » de l'équipe).

Créez le namespace `quota-lab` et faites-en votre namespace courant.

```bash
kubectl create namespace quota-lab
kubectl config set-context --current --namespace=quota-lab
```

**3.1 - LimitRange**

Créez un LimitRange `defaults` qui :

* injecte par défaut `cpu: 100m` / `memory: 256Mi` en **request** et `cpu: 500m` / `memory: 512Mi`
  en **limit** ;
* interdit tout conteneur dépassant `1Gi` de mémoire.

Créez un Pod nginx `no-limits` **sans** section `resources` : quelles valeurs reçoit-il ? Essayez
ensuite un Pod `too-big` avec une limite mémoire de `2Gi`.

<details><summary>Correction</summary>

```yaml
# limitrange.yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: defaults
spec:
  limits:
  - type: Container
    defaultRequest: { cpu: 100m, memory: 256Mi }
    default:        { cpu: 500m, memory: 512Mi }
    max:            { memory: 1Gi }
```

```bash
kubectl apply -f limitrange.yaml
kubectl run no-limits --image=public.ecr.aws/wizetraining/nginx:latest
kubectl get pod no-limits -o jsonpath='{.spec.containers[0].resources}'; echo   # valeurs injectées

kubectl run too-big --image=public.ecr.aws/wizetraining/nginx:latest \
  --overrides='{"spec":{"containers":[{"name":"c","image":"public.ecr.aws/wizetraining/nginx:latest","resources":{"limits":{"memory":"2Gi"}}}]}}'
# Error from server (Forbidden): ... maximum memory usage per Container is 1Gi, but limit is 2Gi
```

Le refus vient de l'**API Server**, à l'admission : le Pod n'est **jamais créé**. Ce n'est pas un
`Pending`. Un LimitRange ne s'applique qu'aux Pods créés **après** lui.

</details>

**3.2 - ResourceQuota**

Limitez le namespace à `requests.cpu: 1`, `requests.memory: 1Gi`, `limits.cpu: 2`,
`limits.memory: 2Gi`. Déployez `nginx` en **2 réplicas** avec requests = limits = `500m` CPU /
`128Mi`, puis passez à **5 réplicas**. Combien de Pods tournent ? Où voyez-vous la cause ?

<details><summary>Correction</summary>

```yaml
# quota.yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: compute
spec:
  hard:
    requests.cpu: "1"
    requests.memory: 1Gi
    limits.cpu: "2"
    limits.memory: 2Gi
```

```bash
kubectl apply -f quota.yaml
kubectl delete pod no-limits      # il consomme déjà une partie du quota

kubectl create deployment nginx --image=public.ecr.aws/wizetraining/nginx:latest --replicas=2 $do > nginx.yaml
# ajouter dans le conteneur :
#   resources:
#     requests: { cpu: 500m, memory: 128Mi }
#     limits:   { cpu: 500m, memory: 128Mi }
kubectl apply -f nginx.yaml
kubectl scale deployment nginx --replicas=5

kubectl get deployment nginx               # 2/5
kubectl get pods                           # seulement 2 Pods : les 3 autres n'existent pas
kubectl describe replicaset -l app=nginx | tail -3
# Error creating: pods "nginx-..." is forbidden: exceeded quota: compute,
#   requested: requests.cpu=500m, used: requests.cpu=1, limited: requests.cpu=1
```

🔎 **Piège CKA** - un quota dépassé n'est **pas** un `Pending` : les Pods ne sont **jamais créés**.
L'erreur n'apparaît ni sur le Deployment ni dans `kubectl get pods`, mais dans les **événements du
ReplicaSet**.

</details>

**3.3 - Suivre le quota**

Quelle commande montre la consommation du quota ? Pourquoi un quota sur `requests.cpu` rend-il un
LimitRange quasi indispensable ?

<details><summary>Correction</summary>

```bash
kubectl describe resourcequota compute     # colonnes Used / Hard
```

Dès qu'un ResourceQuota porte sur `requests.cpu` ou `limits.memory`, **tout** Pod du namespace doit
déclarer ces valeurs, sinon il est refusé (`must specify limits.cpu...`). Le LimitRange les injecte
automatiquement pour les Pods qui les oublient : les deux objets vont presque toujours par paire.

</details>

---

## Partie 4 : Mesurer la consommation réelle

> Compétence CKA : *monitor resource usage of clusters and applications*.

Affichez la consommation CPU et mémoire des nœuds, puis les 5 Pods les plus gourmands en mémoire de
tout le cluster. Quel composant fournit ces chiffres ? Comparez la consommation réelle d'un nœud à
ses **réservations** (`describe node`).

<details><summary>Correction</summary>

```bash
kubectl top nodes
kubectl top pods -A --sort-by=memory | head -6
kubectl top pod -n countvisit --containers
kubectl describe node worker-node02 | grep -A8 "Allocated resources"
```

C'est **metrics-server** (pré-installé, Lab 00) qui fournit ces chiffres. Il ne garde aucun
historique : c'est un outil d'autoscaling et de diagnostic instantané, pas de supervision. Si
`kubectl top` répond `Metrics API not available`, vérifiez ses Pods dans `kube-system`.

La comparaison montre souvent un écart important : un nœud peut être réservé à 90 % (requests) et
consommé à 10 %. C'est la réservation qui décide du placement.

</details>

---

## Partie 5 : Retour au fil rouge - l'autoscaling de Countvisit

> Compétence CKA explicite : *configure workload autoscaling*.

Vous savez maintenant déclarer des ressources et mesurer la consommation. L'étape suivante :
laisser Kubernetes **adapter le nombre de réplicas** à la charge. C'est le rôle du
**HorizontalPodAutoscaler** (HPA), qui interroge metrics-server toutes les 15 secondes et
ajuste le champ `replicas` du Deployment.

Cette partie se déroule dans le namespace `countvisit`, depuis le dossier `~/labs/countvisit`.

```bash
kubectl config set-context --current --namespace=countvisit
cd ~/labs/countvisit
```

**5.1 - Le prérequis : des requests**

Le HPA exprime sa cible en **pourcentage de la request CPU**. Ajoutez au conteneur `webapp` de
`webapp-deployment.yaml` des requests `cpu: 50m`, `memory: 64Mi` et des limits `cpu: 250m`,
`memory: 256Mi`. Appliquez et vérifiez la consommation actuelle des Pods.

<details><summary>Correction</summary>

```yaml
# webapp-deployment.yaml (conteneur webapp)
        resources:
          requests:
            cpu: 50m
            memory: 64Mi
          limits:
            cpu: 250m
            memory: 256Mi
```

```bash
kubectl apply -f webapp-deployment.yaml
kubectl rollout status deployment/webapp
kubectl top pods -l app=webapp
```

</details>

**5.2 - Créer l'autoscaler**

Créez un HPA pour le Deployment `webapp` : **entre 3 et 6 réplicas**, avec une cible de **50 %**
d'utilisation CPU moyenne. Que signifient ces 50 % en millicores ? Que montre la colonne `TARGETS` ?

<details><summary>Correction</summary>

```yaml
# webapp-hpa.yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: webapp
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: webapp
  minReplicas: 3
  maxReplicas: 6
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 50
```

```bash
kubectl apply -f webapp-hpa.yaml
kubectl get hpa webapp           # TARGETS : cpu: 2%/50%   MINPODS 3   MAXPODS 6   REPLICAS 3
```

Équivalent impératif : `kubectl autoscale deployment webapp --min=3 --max=6 --cpu-percent=50`
(selon la version de kubectl, l'option peut aussi s'écrire `--cpu=50%`).

50 % de la request de 50m = **25 millicores** par Pod en moyenne. Au-delà, le HPA ajoute des
Pods selon la formule :

```text
réplicas souhaités = arrondi supérieur( réplicas actuels × utilisation actuelle / utilisation cible )
```

Exemple : 3 Pods à 120 % → `ceil(3 × 120 / 50)` = 8, plafonné à `maxReplicas` = **6**.

🔎 **Piège CKA** - sans `requests.cpu` sur le conteneur, la colonne `TARGETS` affiche
`<unknown>/50%` et le HPA ne fait **rien** : il ne peut pas calculer de pourcentage.

</details>

**5.3 - Générer de la charge**

Dans un second terminal, surveillez le HPA (`kubectl get hpa webapp -w`). Dans le premier, lancez
**deux** Pods `charge-1` et `charge-2` (busybox ECR) qui interrogent le Service `webapp` en boucle,
sans pause. Observez pendant 2 à 3 minutes : comment évoluent `TARGETS` et `REPLICAS` ? Retrouvez
la décision du HPA dans ses événements.

<details><summary>Correction</summary>

```bash
for i in 1 2; do
  kubectl run charge-$i --image=public.ecr.aws/wizetraining/busybox:latest \
    -- sh -c "while true; do wget -qO- http://webapp > /dev/null; done"
done

kubectl get hpa webapp -w            # TARGETS monte au-dessus de 50 %, REPLICAS passe à 4, 5, 6
kubectl describe hpa webapp | tail -5
# SuccessfulRescale  New size: 6; reason: cpu resource utilization (percentage of request) above target
kubectl get pods -l app=webapp       # jusqu'à 6 Pods
```

La montée en charge est rapide : le HPA réagit dès la mesure suivante.

</details>

**5.4 - Arrêter la charge**

Supprimez les deux Pods de charge. Le nombre de réplicas redescend-il immédiatement ? Pourquoi ?

<details><summary>Correction</summary>

```bash
kubectl delete pod charge-1 charge-2
kubectl get hpa webapp -w            # TARGETS retombe vite, REPLICAS reste à 6... pendant ~5 min
```

Non : par défaut, le HPA applique une **fenêtre de stabilisation de 5 minutes** avant de réduire,
pour éviter le *flapping* (création et suppression incessantes de Pods si la charge oscille).
Ce comportement se règle dans `spec.behavior` :

```yaml
spec:
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 60     # défaut : 300
```

Vous n'êtes pas obligé d'attendre la fin de la descente pour passer à la question suivante.

</details>

**5.5 - 🩺 Le HPA et le fichier YAML se disputent**

Pendant que le HPA maintient plus de 3 réplicas (relancez un Pod de charge si nécessaire),
ré-appliquez `webapp-deployment.yaml`, qui contient `replicas: 3`. Observez les Pods et le HPA
pendant une minute. Que se passe-t-il ? Comment éviter ce conflit ?

<details><summary>Correction</summary>

```bash
kubectl apply -f webapp-deployment.yaml
kubectl get pods -l app=webapp -w     # des Pods sont supprimés... puis recréés par le HPA
```

Le fichier impose `replicas: 3`, le HPA impose sa propre valeur : chaque `apply` ramène le
Deployment à 3, puis le HPA le corrige au cycle suivant. Les Pods sont supprimés et recréés
pour rien.

**Règle :** quand un HPA gère un Deployment, on **retire le champ `replicas`** du manifeste. C'est
le HPA qui devient la source de vérité du nombre de Pods.

</details>

🧹 Pour garder le fil rouge simple dans les labs suivants, supprimez le HPA et les éventuels Pods
de charge. **Conservez** les requests et limits (c'est une bonne pratique) et le champ
`replicas: 3` dans le fichier.

```bash
kubectl delete hpa webapp
kubectl delete pod charge-1 charge-2 --ignore-not-found
kubectl apply -f webapp-deployment.yaml           # retour à 3 réplicas
```

---

## 🧹 Nettoyage

```bash
kubectl config set-context --current --namespace=default
kubectl delete namespace quota-lab sched
kubectl get nodes -L disk                       # plus aucun label disk
kubectl describe nodes | grep -i "taints:"      # plus de taint team=blue
```

---

## Points clés CKA

* `nodeSelector` = placement strict par label. Taint = **repousse** ; toleration = **autorise**
  (n'attire pas).
* `NoSchedule` n'expulse pas les Pods en place ; `NoExecute` si.
* Anti-affinité `required` = un refus de planifier ; `preferred` = un souhait.
* Le scheduler ne regarde que les **requests**. Les **limits** sont appliquées sur le nœud.
* CPU dépassé = ralenti ; mémoire dépassée = **OOMKilled**, code **137**.
* QoS : `Guaranteed` (requests = limits) > `Burstable` > `BestEffort`, évincés dans l'ordre inverse.
* `Pending` : lisez le message `FailedScheduling`, il nomme la cause.
* LimitRange = par conteneur ; ResourceQuota = par namespace. Un quota dépassé empêche la
  **création** du Pod : erreur dans les événements du **ReplicaSet**.
* `kubectl top` nécessite metrics-server.
* **HPA** : cible en pourcentage de la **request** CPU (sans request : `<unknown>`). Montée rapide,
  descente après 5 min de stabilisation. Avec un HPA, retirez `replicas` du manifeste.
