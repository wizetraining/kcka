# LAB 05 — Workloads : ReplicaSet, Deployment, DaemonSet, Job et CronJob

> **Cluster : `cluster-app`** | **Durée : ~65 min**
> **Domaines CKA :** Workloads & Scheduling (15 %)
> **Prérequis :** Lab 01.

Un Pod seul ne se relève pas d'une panne de nœud. Kubernetes fournit des **contrôleurs** qui
surveillent en permanence l'écart entre l'état désiré et l'état réel, et le corrigent. Ce lab passe
en revue les cinq contrôleurs à connaître pour le CKA.

## Objectifs

1. Comprendre ce qu'un **ReplicaSet** garantit, et pourquoi on ne l'utilise jamais directement.
2. Maîtriser le **Deployment** : scale, *rolling update*, `rollout status`, **rollback**.
3. Déployer un agent sur tous les nœuds avec un **DaemonSet**.
4. Exécuter un traitement ponctuel (**Job**) et récurrent (**CronJob**).

### L'application du fil rouge

`wizetraining/webapp-count` est une petite application Flask qui affiche un compteur de visites
stocké dans PostgreSQL, ainsi que le nom d'hôte du conteneur qui a répondu. Elle sert de fil rouge
des labs 02 à 07.

<details><summary>Code source de webapp-count (pour les curieux)</summary>

L'application tente de joindre PostgreSQL sur l'hôte défini par la variable d'environnement
`PG_HOST` (valeur par défaut : `postgres`), crée une table `hits` si besoin, incrémente le
compteur et renvoie le résultat. Tant que la base est injoignable, elle réessaie 5 fois puis
affiche « Échec de connexion à la base de données ».

Variables d'environnement reconnues : `PG_HOST`, `PG_PORT`, `PG_USER`, `PG_PASSWORD`, `PG_DB`.
Elle écoute sur le port **5000**.

</details>

Préparez votre terrain :

```bash
kubectl config use-context cluster-app
k create ns workloads
k config set-context --current --namespace=workloads
```

---

## Partie 1 : ReplicaSet

Le ReplicaSet répond à une seule question : *« y a-t-il bien N Pods correspondant à mon selector ? »*

**1.1** — Créez un ReplicaSet `webapp-rs` à 3 réplicas, image `wizetraining/webapp-count:v1`,
label `app=webapp-rs`, port 5000.

<details><summary>Correction — replicaset-webapp.yaml</summary>

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: webapp-rs
spec:
  replicas: 3
  selector:
    matchLabels:
      app: webapp-rs
  template:
    metadata:
      labels:
        app: webapp-rs      # DOIT correspondre au selector ci-dessus
    spec:
      containers:
      - name: webapp
        image: wizetraining/webapp-count:v1
        ports:
        - containerPort: 5000
```

```bash
k apply -f replicaset-webapp.yaml
k get rs,pods -l app=webapp-rs
```

🔎 **Piège CKA** — si `spec.selector.matchLabels` ne correspond pas aux labels de
`spec.template.metadata.labels`, l'API rejette l'objet :
`selector does not match template labels`. Il n'y a pas de génération automatique.

</details>

**1.2** — Testez la résilience : supprimez un Pod et observez.

<details><summary>Correction</summary>

```bash
k delete pod <un-des-pods>
k get pods -l app=webapp-rs -w
```

Un nouveau Pod apparaît en quelques secondes. Le contrôleur de ReplicaSet a comparé 2 (réel) à 3
(désiré) et a corrigé l'écart. C'est la **boucle de réconciliation**, le principe fondamental de
Kubernetes.

</details>

**1.3** — Le ReplicaSet adopte-t-il un Pod existant ? Créez un Pod isolé avec le label
`app=webapp-rs` et observez.

<details><summary>Correction et explication</summary>

```bash
k run intrus --image=nginx --labels="app=webapp-rs"
k get pods -l app=webapp-rs
```

**Le Pod `intrus` est immédiatement supprimé** (ou bien l'un des Pods existants l'est). Le
ReplicaSet « adopte » tout Pod correspondant à son selector et sans propriétaire, puis ramène le
compte à 3.

```bash
# Qui possède ce Pod ?
k get pod <nom> -o jsonpath='{.metadata.ownerReferences}' | jq
```

La **ownerReference** est le lien de parenté. C'est aussi ce qui déclenche le *garbage collector* :
supprimer un ReplicaSet supprime ses Pods.

</details>

**1.4** — Changez l'image du ReplicaSet en `:v2`. Que deviennent les Pods existants ?

<details><summary>Réponse</summary>

```bash
k set image rs/webapp-rs webapp=wizetraining/webapp-count:v2
k get pods -l app=webapp-rs -o jsonpath='{.items[*].spec.containers[0].image}'
```

**Rien ne change.** Les Pods existants gardent la `v1` ; seuls les Pods créés *ensuite* auront la
`v2`. Le ReplicaSet ne sait pas faire de mise à jour progressive.

C'est exactement la raison d'être du **Deployment** : il gère plusieurs ReplicaSets et orchestre le
basculement de l'un à l'autre.

</details>

🧹 `k delete rs webapp-rs`

---

## Partie 2 : Deployment

**2.1** — Créez un Deployment `webapp` à 2 réplicas, image `wizetraining/webapp-count:v1`.

<details><summary>Correction</summary>

Version rapide :

```bash
k create deployment webapp --image=wizetraining/webapp-count:v1 --replicas=2 $do > deploy.yaml
k apply -f deploy.yaml
```

Version complète :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webapp
  labels:
    app: webapp
spec:
  replicas: 2
  selector:
    matchLabels:
      app: webapp
  template:
    metadata:
      labels:
        app: webapp
    spec:
      containers:
      - name: webapp
        image: wizetraining/webapp-count:v1
        ports:
        - containerPort: 5000
```

```bash
k get deploy,rs,pods -l app=webapp
```

Observez la chaîne : **Deployment → ReplicaSet → Pods**. Le nom du ReplicaSet contient un hash du
`template` (`webapp-7d9f8c5b4`) : changer le template crée un **nouveau** ReplicaSet.

</details>

**2.2** — Passez à 4 réplicas, de deux manières différentes.

<details><summary>Correction</summary>

```bash
# Impératif
k scale deployment webapp --replicas=4

# Déclaratif (la bonne pratique : le fichier reste la vérité)
k edit deployment webapp          # modifier spec.replicas
# ou modifier deploy.yaml puis : k apply -f deploy.yaml
```

🔎 **Piège CKA** — après un `k scale`, le fichier YAML local est désynchronisé. Un `k apply -f`
ultérieur ramènera le nombre de réplicas à la valeur du fichier.

</details>

**2.3 — Rolling update.** Passez en `v2` et suivez le déroulement.

<details><summary>Correction</summary>

```bash
# Dans un second terminal :
k get pods -l app=webapp -w

# Dans le premier :
k set image deployment/webapp webapp=wizetraining/webapp-count:v2
k rollout status deployment/webapp
```

Observez : les Pods `v2` apparaissent **avant** que les `v1` ne disparaissent. Les deux
ReplicaSets coexistent le temps de la bascule :

```bash
k get rs -l app=webapp
# L'ancien descend à 0, le nouveau monte à 4
```

</details>

**2.4** — Réglez la stratégie pour qu'il n'y ait **jamais** moins de 4 Pods disponibles pendant une
mise à jour, et au plus 6 Pods au total.

<details><summary>Correction</summary>

```yaml
spec:
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 0      # aucun Pod retiré avant qu'un nouveau ne soit prêt
      maxSurge: 2            # jusqu'à 2 Pods en plus pendant la bascule
```

| Réglage | Effet |
| --- | --- |
| `maxUnavailable: 0`, `maxSurge: 1` | le plus sûr, le plus lent — jamais de perte de capacité |
| `maxUnavailable: 25%`, `maxSurge: 25%` | les valeurs **par défaut** |
| `maxUnavailable: 1`, `maxSurge: 0` | pas de ressource supplémentaire consommée, capacité dégradée |
| `type: Recreate` | tue tout, puis recrée — **coupure de service**, mais obligatoire si un volume `ReadWriteOnce` est partagé |

🔎 **Piège CKA** — `maxUnavailable: 0` **et** `maxSurge: 0` en même temps est interdit : la mise à
jour ne pourrait jamais progresser.

</details>

**2.5 — Historique et rollback.** Provoquez une panne avec une image inexistante, constatez, puis
revenez en arrière.

<details><summary>Correction</summary>

```bash
# Casser
k set image deployment/webapp webapp=wizetraining/webapp-count:v99
k rollout status deployment/webapp        # reste bloqué
k get pods -l app=webapp                  # ImagePullBackOff / ErrImagePull
```

Notez que **l'application reste en ligne** : grâce au rolling update, les anciens Pods ne sont pas
supprimés tant que les nouveaux ne sont pas prêts.

```bash
# Consulter l'historique
k rollout history deployment/webapp
k rollout history deployment/webapp --revision=2

# Revenir à la révision précédente
k rollout undo deployment/webapp

# Ou à une révision précise
k rollout undo deployment/webapp --to-revision=1

k rollout status deployment/webapp
```

⚠️ Par défaut, la colonne `CHANGE-CAUSE` affiche `<none>`. Pour l'alimenter, annotez :

```bash
k annotate deployment/webapp kubernetes.io/change-cause="passage en v2" --overwrite
```

</details>

**2.6 — Bonus : pause et reprise.** Comment appliquer trois modifications sans déclencher trois
rollouts successifs ?

<details><summary>Correction</summary>

```bash
k rollout pause deployment/webapp

k set image deployment/webapp webapp=wizetraining/webapp-count:v2
k set resources deployment/webapp -c=webapp --limits=cpu=200m,memory=256Mi
k scale deployment webapp --replicas=5

k rollout resume deployment/webapp     # un seul rollout, avec les trois changements
```

Utile aussi pour geler un déploiement pendant une investigation.

</details>

**2.7** — Redémarrez tous les Pods du Deployment sans changer l'image.

<details><summary>Correction</summary>

```bash
k rollout restart deployment/webapp
```

Kubernetes ajoute une annotation `kubectl.kubernetes.io/restartedAt` au template, ce qui change son
hash et déclenche un rolling update propre. Indispensable après la modification d'une ConfigMap ou
d'un Secret montés en variables d'environnement (voir Lab 03).

</details>

---

## Partie 3 : DaemonSet

Un **DaemonSet** garantit **un Pod par nœud**. C'est le modèle des agents d'infrastructure :
collecteur de logs, agent de supervision, plugin réseau. Sur votre cluster, `kube-proxy` et
`cilium` sont des DaemonSets.

**3.1** — Observez les DaemonSets du système.

<details><summary>Correction</summary>

```bash
k get daemonset -A
k describe ds cilium -n kube-system | head -30
```

Notez `DESIRED = 4` : un par nœud, master compris. Pour tourner aussi sur le master, un DaemonSet
système porte des **tolerations** larges (Lab 08).

</details>

**3.2** — Déployez un DaemonSet `node-logger` (image `busybox`, commande
`sh -c 'while true; do echo $(date) - $(hostname); sleep 30; done'`) sur **tous les workers**,
mais pas sur le master.

<details><summary>Correction — daemonset-logger.yaml</summary>

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: node-logger
  namespace: workloads
spec:
  selector:
    matchLabels:
      app: node-logger
  template:
    metadata:
      labels:
        app: node-logger
    spec:
      containers:
      - name: logger
        image: busybox
        command: ["sh", "-c", "while true; do echo $(date) - $(hostname); sleep 30; done"]
```

```bash
k apply -f daemonset-logger.yaml
k get ds,pods -l app=node-logger -o wide
k logs -l app=node-logger --tail=2
```

Il y a 3 Pods, un par worker. Le master est exclu **automatiquement** : il porte le taint
`node-role.kubernetes.io/control-plane:NoSchedule`, et le DaemonSet ne le tolère pas.

⏱️ **Réflexe examen** — il n'existe pas de `kubectl create daemonset`. Générez un Deployment avec
`$do`, puis remplacez `kind: Deployment` par `kind: DaemonSet` et supprimez `replicas`.

</details>

🧹 `k delete ds node-logger`

---

## Partie 4 : Job

Un **Job** exécute un traitement **jusqu'à complétion** et s'arrête. Pas de redémarrage perpétuel.

**4.1** — Créez un Job `calcul-pi` qui calcule 500 décimales de π. Voir le même exemple dans la doc https://kubernetes.io/docs/concepts/workloads/controllers/job/

<details><summary>Correction</summary>

```bash
k create job calcul-pi --image=perl:5.34 $do -- perl -Mbignum=bpi -wle 'print bpi(500)' > job.yaml
k apply -f job.yaml

k get jobs
k logs job/calcul-pi
```

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: calcul-pi
spec:
  template:
    spec:
      containers:
      - name: pi
        image: perl:5.34
        command: ["perl", "-Mbignum=bpi", "-wle", "print bpi(500)"]
      restartPolicy: Never      # obligatoire : Never ou OnFailure, jamais Always
```

🔎 **Piège CKA** — `restartPolicy: Always` est **interdit** dans un Job. Si vous générez le YAML
depuis un Deployment, pensez à corriger ce champ.

</details>

**4.2** — Faites tourner un Job qui doit réussir **6 fois**, avec **2 exécutions en parallèle**, et
qui abandonne après 4 échecs.

<details><summary>Correction</summary>

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: batch-parallele
spec:
  completions: 6          # nombre total de succès attendus
  parallelism: 2          # nombre de Pods simultanés
  backoffLimit: 4         # nombre d'échecs tolérés avant abandon (défaut : 6)
  activeDeadlineSeconds: 120   # tue le Job au-delà de 2 minutes, quoi qu'il arrive
  template:
    spec:
      containers:
      - name: worker
        image: busybox
        command: ["sh", "-c", "echo traitement $(hostname); sleep 5"]
      restartPolicy: OnFailure
```

```bash
k apply -f job-parallele.yaml
k get pods -l job-name=batch-parallele -w
k get job batch-parallele
```

| Champ | Rôle |
| --- | --- |
| `completions` | combien de fois le traitement doit réussir |
| `parallelism` | combien de Pods tournent en même temps |
| `backoffLimit` | combien d'échecs avant de marquer le Job `Failed` |
| `activeDeadlineSeconds` | durée maximale absolue |
| `ttlSecondsAfterFinished` | supprime automatiquement le Job N secondes après la fin |

</details>

---

## Partie 5 : CronJob

Un **CronJob** crée un Job selon une expression cron.

**5.1** — Créez un CronJob `sauvegarde` qui s'exécute toutes les minutes.

<details><summary>Correction</summary>

```bash
k create cronjob sauvegarde --image=busybox --schedule="*/1 * * * *" $do -- sh -c 'echo sauvegarde $(date)' > cronjob.yaml
k apply -f cronjob.yaml

k get cronjob
k get jobs -w        # un nouveau Job chaque minute
k logs job/<nom-du-job>
```

Rappel de la syntaxe cron :

```text
┌─ minute (0-59)
│ ┌─ heure (0-23)
│ │ ┌─ jour du mois (1-31)
│ │ │ ┌─ mois (1-12)
│ │ │ │ ┌─ jour de la semaine (0-6, dimanche = 0)
│ │ │ │ │
*/1 * * * *      →  toutes les minutes
0 2 * * *        →  tous les jours à 02h00
0 3 * * 0        →  tous les dimanches à 03h00
*/15 9-18 * * 1-5 → toutes les 15 min, de 9h à 18h, du lundi au vendredi
```

</details>

**5.2** — Réglez le CronJob pour qu'une exécution ne démarre **jamais** si la précédente tourne
encore, et ne gardez que 2 Jobs réussis dans l'historique.

<details><summary>Correction</summary>

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: sauvegarde
spec:
  schedule: "*/1 * * * *"
  concurrencyPolicy: Forbid      # Allow (défaut) | Forbid | Replace
  startingDeadlineSeconds: 30    # si K8s a du retard de plus de 30 s, on saute l'occurrence
  successfulJobsHistoryLimit: 2
  failedJobsHistoryLimit: 1
  suspend: false                 # true = mettre en pause sans supprimer
  jobTemplate:
    spec:
      template:
        spec:
          containers:
          - name: sauvegarde
            image: busybox
            command: ["sh", "-c", "echo sauvegarde $(date); sleep 70"]
          restartPolicy: OnFailure
```

| `concurrencyPolicy` | Comportement si la précédente tourne encore |
| --- | --- |
| `Allow` | on lance quand même (défaut) |
| `Forbid` | on saute cette occurrence |
| `Replace` | on tue l'ancienne et on lance la nouvelle |

```bash
# Mettre en pause un CronJob (question classique à l'examen)
k patch cronjob sauvegarde -p '{"spec":{"suspend":true}}'

# Déclencher manuellement un Job à partir d'un CronJob
k create job --from=cronjob/sauvegarde sauvegarde-manuelle
```

</details>

---

## 🧹 Nettoyage

```bash
k delete ns workloads
k config set-context --current --namespace=default
```

---

## Points clés CKA

| Contrôleur | Garantit | Cas d'usage |
| --- | --- | --- |
| **ReplicaSet** | N Pods identiques | jamais utilisé directement |
| **Deployment** | N Pods + mises à jour progressives + rollback | applications sans état |
| **StatefulSet** | identité et volume stables par Pod | bases de données (Lab 07) |
| **DaemonSet** | un Pod par nœud | agents d'infrastructure |
| **Job** | N exécutions réussies | traitement ponctuel |
| **CronJob** | un Job selon un planning | tâches récurrentes |

* Le `selector` d'un contrôleur **doit** correspondre aux labels du `template`, et il est
  **immuable** après création.
* `rollout status` / `history` / `undo` : le trio à connaître par cœur.
* `restartPolicy` doit valoir `Never` ou `OnFailure` dans un Job.
* `kubectl rollout restart` : le moyen propre de recharger une configuration.
