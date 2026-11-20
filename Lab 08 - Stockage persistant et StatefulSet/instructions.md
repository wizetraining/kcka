# LAB 08 - Stockage persistant et StatefulSet

> **Cluster : `cluster-app`** | **Durée : ~45 min**
> **Domaines CKA :** Storage (10 %) - *storage classes and dynamic volume provisioning*,
> *volume types, access modes and reclaim policies*, *manage PV and PVC* · Troubleshooting (30 %)
> **Prérequis :** Lab 07 terminé. Au Lab 06, vous avez vu le compteur retomber à 1 quand PostgreSQL
> redémarre : le système de fichiers d'un conteneur est éphémère.

Kubernetes sépare la **demande** de stockage, exprimée par l'application, de la **ressource** de
stockage, fournie par l'infrastructure :

* **PersistentVolume (PV)** : un morceau de stockage du cluster, le « disque ». Objet **global**,
  non namespacé.
* **PersistentVolumeClaim (PVC)** : la demande de stockage d'une application, la « réservation ».
  Objet **namespacé**.
* **StorageClass** : un « catalogue » qui crée les PV automatiquement à la demande d'un PVC, via un
  pilote **CSI** (ici Longhorn).

## Objectifs

1. Provisionner un volume **statiquement** (PV + PVC), puis **dynamiquement** (StorageClass).
2. Comprendre les **modes d'accès**, la **reclaim policy** et le **binding mode**.
3. Déployer PostgreSQL avec un **StatefulSet** pour que le compteur survive à la perte d'un Pod.
4. Comprendre ce que le StatefulSet fait... et ce qu'il ne fait pas.
5. Diagnostiquer un PVC qui reste `Pending`.

**Documentation utile :** [Volumes persistants](https://kubernetes.io/docs/concepts/storage/persistent-volumes/) · [StorageClasses](https://kubernetes.io/docs/concepts/storage/storage-classes/) · [StatefulSets](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/) · [Tutoriel StatefulSet](https://kubernetes.io/docs/tutorials/stateful-application/basic-stateful-set/)

---

## Partie 1 : PV et PVC statiques

Vous jouez ici le rôle de l'administrateur qui provisionne un disque à la main.

**1.1 - Le PersistentVolume**

Créez `pv-demo.yaml` : un PV `pv-demo` de **1Gi**, mode d'accès `ReadWriteOnce`, de type `hostPath`
sur `/mnt/pv-demo`, avec `storageClassName: ""` (chaîne vide : pas de classe, pour empêcher tout
provisionnement dynamique). Appliquez-le : quel est son statut ?

<details><summary>Correction</summary>

```yaml
# pv-demo.yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-demo
spec:
  capacity:
    storage: 1Gi
  accessModes: [ReadWriteOnce]
  persistentVolumeReclaimPolicy: Retain
  storageClassName: ""
  hostPath:
    path: /mnt/pv-demo
```

```bash
kubectl apply -f pv-demo.yaml
kubectl get pv                   # STATUS : Available
```

</details>

**1.2 - Le PersistentVolumeClaim**

Créez `pvc-demo.yaml` : un PVC `pvc-demo` qui réclame **1Gi**, en `ReadWriteOnce`, avec la même
`storageClassName` vide. Que devient le statut du PV ? Et celui du PVC ?

<details><summary>Correction</summary>

```yaml
# pvc-demo.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pvc-demo
spec:
  accessModes: [ReadWriteOnce]
  storageClassName: ""
  resources:
    requests:
      storage: 1Gi
```

```bash
kubectl apply -f pvc-demo.yaml
kubectl get pv,pvc                # les deux passent à Bound
```

Les critères de liaison entre un PVC et un PV :

1. même `storageClassName` ;
2. `accessModes` compatibles ;
3. capacité du PV **supérieure ou égale** à la demande ;
4. `selector` du PVC, s'il en a un.

La liaison est **exclusive** : un PV lié ne sert plus aucun autre PVC, même s'il reste de la place.

</details>

**1.3 - Les modes d'accès**

À l'aide de la documentation, expliquez les quatre modes d'accès. Un Deployment à 3 réplicas
répartis sur 3 nœuds peut-il partager un PVC `ReadWriteOnce` ?

<details><summary>Correction</summary>

| Mode | Abrév. | Signification |
| --- | --- | --- |
| `ReadWriteOnce` | RWO | lecture-écriture par **un seul nœud** (plusieurs Pods de ce nœud peuvent le partager) |
| `ReadOnlyMany` | ROX | lecture seule par plusieurs nœuds |
| `ReadWriteMany` | RWX | lecture-écriture par plusieurs nœuds (NFS, CephFS...) |
| `ReadWriteOncePod` | RWOP | un **seul Pod**, quel que soit le nœud |

Non : les Pods placés sur un autre nœud que le premier resteront bloqués en `ContainerCreating`
(`Multi-Attach error`).

🔎 **Piège CKA** - `ReadWriteOnce` se raisonne **par nœud**, pas par Pod. C'est la confusion la plus
répandue sur ce sujet.

</details>

**1.4 - Utiliser le volume**

Créez `pod-pv.yaml` : un Pod `pod-pv` (busybox ECR) qui monte le PVC `pvc-demo` dans `/data` et
exécute `sh -c "echo bonjour >> /data/out.txt && sleep 3600"`. Sur quel nœud tourne-t-il ?

Supprimez-le, recréez-le, et affichez `/data/out.txt` : combien de lignes ? Si le Pod atterrit sur
un **autre** nœud, que se passe-t-il ? Qu'en déduire sur `hostPath` ?

<details><summary>Correction</summary>

```yaml
# pod-pv.yaml
apiVersion: v1
kind: Pod
metadata:
  name: pod-pv
spec:
  containers:
  - name: app
    image: public.ecr.aws/wizetraining/busybox:latest
    command: ["sh", "-c", "echo bonjour >> /data/out.txt && sleep 3600"]
    volumeMounts:
    - name: vol
      mountPath: /data
  volumes:
  - name: vol
    persistentVolumeClaim:
      claimName: pvc-demo
```

```bash
kubectl apply -f pod-pv.yaml
kubectl get pod pod-pv -o wide
kubectl delete pod pod-pv && kubectl apply -f pod-pv.yaml
kubectl get pod pod-pv -o wide
kubectl exec pod-pv -- cat /data/out.txt
```

Deux lignes si le Pod est revenu sur le **même** nœud, une seule sinon. Avec `hostPath`, les
données vivent **sur le disque d'un nœud précis** : un Pod replanifié ailleurs voit un répertoire
vide. Acceptable pour un lab, **jamais** en production, où l'on utilise un stockage réseau via un
pilote CSI.

🧹 `kubectl delete pod pod-pv && kubectl delete pvc pvc-demo && kubectl delete pv pv-demo`

</details>

---

## Partie 2 : StorageClass et provisionnement dynamique

En pratique, personne ne crée les PV à la main : une **StorageClass** les fabrique à la demande.

**2.1 - Explorer les StorageClasses**

Listez les StorageClasses (vues au Lab 00). Pour la classe par défaut, relevez le `PROVISIONER`,
la `RECLAIMPOLICY` et le `VOLUMEBINDINGMODE`. Que signifient ces deux dernières valeurs ?

<details><summary>Correction</summary>

```bash
kubectl get storageclass
kubectl describe storageclass longhorn
kubectl get csidrivers               # les pilotes CSI enregistrés
```

* `(default)` vient de l'annotation `storageclass.kubernetes.io/is-default-class: "true"` : un PVC
  **sans** `storageClassName` utilise cette classe.
* `reclaimPolicy` - ce qu'il advient du PV quand le PVC est supprimé :
  * `Delete` : le PV **et les données** sont supprimés ;
  * `Retain` : le PV est conservé (statut `Released`) pour une récupération manuelle.
* `volumeBindingMode` - quand le volume est créé :
  * `Immediate` : dès la création du PVC, sur un nœud quelconque ;
  * `WaitForFirstConsumer` : seulement quand un Pod l'utilise, là où ce Pod est planifié.

</details>

**2.2 - Créer une StorageClass**

Créez `sc-demo.yaml` : une StorageClass `sc-demo-<votre-prénom>`, avec :

* le provisionneur de **Longhorn** (relevé à la question précédente) ;
* `reclaimPolicy: Delete` ;
* `volumeBindingMode: WaitForFirstConsumer` ;
* l'agrandissement de volume autorisé.

<details><summary>Correction</summary>

```yaml
# sc-demo.yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: sc-demo-toto
provisioner: driver.longhorn.io
reclaimPolicy: Delete
volumeBindingMode: WaitForFirstConsumer
allowVolumeExpansion: true
```

```bash
kubectl apply -f sc-demo.yaml
```

</details>

**2.3 - Un PVC dynamique**

Créez `pvc-dynamic.yaml` : un PVC `pvc-dynamic` de **1Gi** utilisant votre StorageClass. Que montre
`kubectl get pvc,pv` ? Si le PVC reste `Pending`, est-ce une panne ?

<details><summary>Correction</summary>

```yaml
# pvc-dynamic.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pvc-dynamic
spec:
  accessModes: [ReadWriteOnce]
  storageClassName: sc-demo-toto
  resources:
    requests:
      storage: 1Gi
```

```bash
kubectl apply -f pvc-dynamic.yaml
kubectl get pvc,pv
kubectl describe pvc pvc-dynamic | tail -3
# waiting for first consumer to be created before binding
```

`Pending` est **normal** ici : avec `WaitForFirstConsumer`, aucun volume n'est créé tant qu'aucun
Pod ne consomme le PVC. Aucun PV n'existe encore.

</details>

**2.4 - Le premier consommateur**

Créez un Pod busybox identique à `pod-pv` mais qui monte `pvc-dynamic`. Observez le PVC, puis le PV
créé automatiquement. Supprimez ensuite le Pod, puis le PVC : que devient le PV ?

<details><summary>Correction</summary>

```bash
sed 's/pvc-demo/pvc-dynamic/; s/name: pod-pv/name: pod-dyn/' pod-pv.yaml | kubectl apply -f -
kubectl get pvc,pv           # PVC Bound, un PV pvc-xxxx créé par Longhorn

kubectl delete pod pod-dyn
kubectl delete pvc pvc-dynamic
kubectl get pv               # le PV a disparu : reclaimPolicy Delete
```

`reclaimPolicy: Delete` est le défaut de la plupart des StorageClasses : supprimer un PVC
**détruit les données**. C'est une cause classique de perte de données en production.

Pour changer la politique d'un PV existant :

```bash
kubectl patch pv <nom-du-pv> -p '{"spec":{"persistentVolumeReclaimPolicy":"Retain"}}'
```

</details>

---

## Partie 3 : 🩺 Diagnostic - un PVC qui reste Pending

Créez le PVC suivant, puis un Pod qui le monte (sur le modèle de `pod-pv`, nommé `pod-broken`).

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pvc-broken
spec:
  accessModes: [ReadWriteOnce]
  storageClassName: longhorm
  resources:
    requests:
      storage: 1Gi
```

**3.1** - Dans quel état sont le PVC et le Pod ? Trouvez le message exact de chacun.

**3.2** - Un PVC ne peut pas être modifié pour changer sa classe. Réparez.

<details><summary>Correction</summary>

```bash
kubectl get pvc pvc-broken                 # Pending
kubectl describe pvc pvc-broken | tail -3
# storageclass.storage.k8s.io "longhorm" not found

kubectl get pod pod-broken                 # Pending
kubectl describe pod pod-broken | tail -3
# 0/4 nodes are available: pod has unbound immediate PersistentVolumeClaims
```

Le Pod est `Pending` **à cause** du PVC : on remonte toujours la chaîne Pod → PVC → StorageClass → PV.

```bash
kubectl delete pod pod-broken
kubectl delete pvc pvc-broken
# corriger storageClassName: longhorn, puis réappliquer le PVC et le Pod
```

| Message dans `describe pvc` | Cause |
| --- | --- |
| `storageclass ... not found` | nom de classe erroné |
| `waiting for first consumer` | **normal** avec `WaitForFirstConsumer` |
| `no persistent volumes available` | classe vide, aucun PV statique compatible (taille, mode d'accès) |
| `failed to provision volume` | le pilote CSI est en erreur : voir ses Pods (`longhorn-system`) |

🧹 `kubectl delete pod pod-broken; kubectl delete pvc pvc-broken`

</details>

---

## Partie 4 : PostgreSQL avec un StatefulSet

Un **StatefulSet** est un contrôleur pour applications à état : chaque Pod reçoit une **identité
stable** (`postgres-0`, `postgres-1`...) et **son propre volume**, créé via `volumeClaimTemplates`,
qui le suit même après un redémarrage ou un déplacement.

**4.1 - Remplacer le Deployment**

Supprimez le Deployment `postgres` du Lab 07. **Gardez** le Service `postgres` : il sélectionne
`app=postgres` et pointera vers le nouveau Pod.

<details><summary>Correction</summary>

```bash
kubectl delete deployment postgres
kubectl get service postgres          # toujours là
```

</details>

**4.2 - Écrire le StatefulSet**

Créez `postgres-statefulset.yaml` contenant :

* un Service **headless** `postgres-headless` (`clusterIP: None`, port 5432, selector `app: postgres`) ;
* un StatefulSet `postgres` : 1 réplica, `serviceName: postgres-headless`, mêmes image, variables
  d'environnement (Secret et ConfigMap du Lab 07) et label `app: postgres` que le Deployment ;
* un `volumeClaimTemplates` nommé `data` de **1Gi** (`ReadWriteOnce`, classe par défaut), monté
  dans `/var/lib/postgresql/data` avec `subPath: pgdata` (PostgreSQL refuse un répertoire de
  données qui contient déjà `lost+found`).

<details><summary>Correction</summary>

```yaml
# postgres-statefulset.yaml
apiVersion: v1
kind: Service
metadata:
  name: postgres-headless
spec:
  clusterIP: None                 # pas d'IP virtuelle : le DNS renvoie directement les Pods
  selector:
    app: postgres
  ports:
  - port: 5432
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
spec:
  serviceName: postgres-headless  # DOIT désigner le Service headless
  replicas: 1
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
      - name: postgres
        image: public.ecr.aws/wizetraining/postgres:16-alpine
        ports:
        - containerPort: 5432
        env:
        - name: POSTGRES_USER
          valueFrom:
            secretKeyRef:
              name: pg-secret
              key: username
        - name: POSTGRES_PASSWORD
          valueFrom:
            secretKeyRef:
              name: pg-secret
              key: password
        - name: POSTGRES_DB
          valueFrom:
            configMapKeyRef:
              name: webapp-config
              key: PG_DB
        volumeMounts:
        - name: data
          mountPath: /var/lib/postgresql/data
          subPath: pgdata
  volumeClaimTemplates:           # un PVC créé PAR réplica
  - metadata:
      name: data
    spec:
      accessModes: ["ReadWriteOnce"]
      resources:
        requests:
          storage: 1Gi
```

</details>

**4.3 - Observer**

Appliquez. Quels Pods et quels PVC ont été créés ? Comment s'appelle le PVC ?

<details><summary>Correction</summary>

```bash
kubectl apply -f postgres-statefulset.yaml
kubectl get pods,pvc -l app=postgres
kubectl get pvc
```

```text
pod/postgres-0                          Running     ← nom ordinal stable, pas de hash aléatoire
persistentvolumeclaim/data-postgres-0   Bound       ← <template>-<statefulset>-<ordinal>
```

</details>

**4.4 - Test de persistance**

Rechargez la page de l'application jusqu'à un compteur d'environ 5. Supprimez le Pod `postgres-0`,
attendez sa recréation, rechargez. Le compteur continue-t-il ?

<details><summary>Correction</summary>

```bash
kubectl delete pod postgres-0
kubectl get pods -w
```

Le compteur **reprend où il en était** : Kubernetes a rattaché le même PVC (`data-postgres-0`) au
Pod recréé sous le même nom.

</details>

**4.5 - Supprimer le StatefulSet entier**

Supprimez le StatefulSet (`kubectl delete statefulset postgres`), puis ré-appliquez-le. Le compteur
est-il toujours là ? Pourquoi ?

<details><summary>Correction</summary>

```bash
kubectl delete statefulset postgres
kubectl get pvc                       # data-postgres-0 est toujours là
kubectl apply -f postgres-statefulset.yaml
```

Les données sont intactes : **supprimer un StatefulSet ne supprime pas ses PVC**. C'est une
protection volontaire. Contrepartie : les PVC orphelins doivent être supprimés à la main.

</details>

**4.6 - Le Service headless**

Depuis un Pod `webapp`, résolvez `postgres-0.postgres-headless`. Quelle IP obtenez-vous ? À quoi
sert un Service headless ?

<details><summary>Correction</summary>

```bash
kubectl exec deploy/webapp -- python -c "import socket; print(socket.gethostbyname('postgres-0.postgres-headless'))"
kubectl get pod postgres-0 -o wide      # même IP : celle du Pod, pas une ClusterIP
```

Un Service headless (`clusterIP: None`) n'a pas d'IP virtuelle : le DNS renvoie directement les IP
des Pods, et donne à **chaque** Pod un nom individuel et stable
(`<pod>.<service>.<namespace>.svc.cluster.local`). Indispensable quand les membres d'un cluster de
base de données doivent se joindre un par un (primaire, réplicas).

</details>

---

## Partie 5 : La limite du StatefulSet

**5.1** - Passez le StatefulSet à **3 réplicas** et attendez `postgres-1` et `postgres-2`.
Rechargez la page une dizaine de fois en notant le compteur. Que constatez-vous ?

**5.2** - Expliquez pourquoi, à l'aide de `kubectl get pvc` et de ce que fait le Service `postgres`.

**5.3** - Revenez à 1 réplica et supprimez les PVC devenus inutiles.

<details><summary>Correction</summary>

```bash
kubectl scale statefulset postgres --replicas=3
kubectl get pods -l app=postgres -w
kubectl get pvc                         # 3 PVC distincts
```

**Constat :** le compteur est incohérent (15, puis 1, puis 16, puis 2...).

**Explication :** le Service `postgres` répartit les connexions entre les 3 Pods. Chaque Pod a **son
propre volume, vierge**, et sa propre base : ce sont 3 PostgreSQL indépendants qui s'ignorent. Le
StatefulSet gère l'**infrastructure** (identités stables, volumes dédiés, ordre de démarrage), mais
il ne connaît pas le métier de PostgreSQL : il ne configure ni la réplication, ni le choix du
primaire, ni la bascule en cas de panne. Ce travail est celui d'un **Opérateur** (CloudNativePG par
exemple, que vous déploierez au Lab 15), qui encode cette connaissance métier.

```bash
kubectl scale statefulset postgres --replicas=1
kubectl delete pvc data-postgres-1 data-postgres-2      # le scale down ne supprime pas les PVC
```

</details>

---

## 🧹 Nettoyage

```bash
kubectl delete sc sc-demo-toto
kubectl get pv            # vérifier qu'il ne reste pas de volume orphelin
```

## ✅ État attendu en fin de lab

StatefulSet `postgres` à **1 réplica** avec le PVC `data-postgres-0` ; Services `postgres` et
`postgres-headless` ; l'application fonctionne et le compteur survit à la suppression de
`postgres-0`. Le fichier `postgres-deployment.yaml` n'est plus utilisé : conservez
`postgres-statefulset.yaml`.

---

## Points clés CKA

* PV = global ; PVC = namespacé. Liaison : même classe, modes d'accès compatibles, capacité ≥ demande.
* `storageClassName: ""` = pas de provisionnement dynamique ; champ absent = classe **par défaut**.
* `ReadWriteOnce` se compte **par nœud**.
* `hostPath` attache la donnée à un nœud : à proscrire en production.
* `reclaimPolicy: Delete` détruit la donnée avec le PVC ; `Retain` la conserve.
* `WaitForFirstConsumer` : un PVC `Pending` sans Pod est **normal**.
* Diagnostic : Pod `Pending` → `describe pvc` → StorageClass → pilote CSI.
* StatefulSet : `serviceName` vers un Service headless, `volumeClaimTemplates` = un PVC par réplica.
  Supprimer le StatefulSet ou réduire ses réplicas **ne supprime pas** les PVC.
