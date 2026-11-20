# LAB 14 - NetworkPolicies : segmenter le réseau de Countvisit

> **Cluster : `cluster-app`** | **Durée : ~55 min** (+ 15 min de bonus)
> **Domaines CKA :** Services & Networking (20 %) - *define and enforce Network Policies*,
> *understand connectivity between Pods* · Troubleshooting (30 %) - *troubleshoot services and networking*
> **Prérequis :** Labs 06 à 10 (namespace `countvisit` : `webapp`, StatefulSet `postgres`, Ingress
> `webapp`, CronJob `pg-backup`), dossier `~/labs/countvisit`.

Au Lab 04, vous avez constaté que **tout Pod peut joindre tout Pod**, quel que soit son namespace.
Pour une base de données, c'est inacceptable : n'importe quelle application compromise du cluster
peut tenter de s'y connecter. Les **NetworkPolicies** sont le pare-feu natif de Kubernetes. Elles
filtrent le trafic **entrant** (`Ingress`) et **sortant** (`Egress`) des Pods, à partir de selectors
de labels, de namespaces et de plages d'IP.

> ⚠️ Une NetworkPolicy n'a d'effet que si le **CNI** la met en œuvre. Votre cluster utilise
> **Cilium**, qui les applique. Avec un CNI qui ne les gère pas (Flannel seul, par exemple), les
> objets sont acceptés par l'API... et ignorés, sans aucun message.

## Objectifs

1. Ouvrir la base Countvisit à un second client, dans un autre namespace.
2. Fermer l'accès par défaut, puis rouvrir **au plus juste**, et mesurer ce que l'on casse au passage.
3. Maîtriser la différence entre **ET** et **OU** dans les règles, piège n°1 de l'examen.
4. Filtrer le trafic **sortant**, sans oublier le **DNS**.
5. Interdire l'accès au **service de métadonnées du cloud** (`169.254.169.254`).
6. *Bonus* : agent d'observabilité, egress vers Elastic Cloud par nom de domaine, observation des rejets.

**Documentation utile :** [Network Policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/) · [Déclarer une NetworkPolicy](https://kubernetes.io/docs/tasks/administer-cluster/declare-network-policy/) · [Cilium - Policy](https://docs.cilium.io/en/stable/security/policy/)

---

## Les trois règles du modèle

À relire avant chaque question :

1. Un Pod qu'**aucune** NetworkPolicy ne sélectionne accepte tout et peut tout joindre.
2. Dès qu'**une** politique sélectionne un Pod pour une direction (`Ingress` ou `Egress`), **tout**
   est refusé dans cette direction, **sauf** ce qu'une politique autorise explicitement.
3. Les politiques sont **additives** : elles s'unissent. Il n'existe **ni règle de refus, ni priorité**.
   On ne peut qu'autoriser.

---

## Partie 1 : Un second client pour la base

L'équipe marketing lance un site **vitrine** qui affiche le compteur de visites de Countvisit. Elle
déploie la même application dans son propre namespace, branchée sur **la même base**.

**1.1 - Préparer le namespace `vitrine`**

Créez le namespace `vitrine`. L'application y a besoin de sa configuration et de son mot de passe :

* un ConfigMap `webapp-config` avec `PG_HOST` pointant vers le Service `postgres` du namespace
  `countvisit` (**nom DNS complet**), `PG_PORT=5432` et `PG_DB=app_db` ;
* un Secret `pg-secret` de type `kubernetes.io/basic-auth`, identique à celui du Lab 07.

Pourquoi faut-il recréer le ConfigMap et le Secret, alors qu'ils existent déjà dans `countvisit` ?

<details><summary>Correction</summary>

```bash
cd ~/labs/countvisit
kubectl create namespace vitrine

kubectl create configmap webapp-config -n vitrine \
  --from-literal=PG_HOST=postgres.countvisit.svc.cluster.local \
  --from-literal=PG_PORT=5432 --from-literal=PG_DB=app_db

kubectl create secret generic pg-secret -n vitrine \
  --type=kubernetes.io/basic-auth \
  --from-literal=username=app_user \
  --from-file=password=./secrets/pg_password.txt
```

Un ConfigMap et un Secret sont **namespacés** : un Pod ne peut référencer que ceux de son propre
namespace. Et un nom court (`postgres`) serait résolu en `postgres.vitrine`, qui n'existe pas
(Lab 06).

</details>

**1.2 - Déployer le site vitrine**

Déployez dans `vitrine` le **même** Deployment et le **même** Service que dans `countvisit`, en
réutilisant vos fichiers `webapp-deployment.yaml` et `webapp-service.yaml` sans les modifier.
Pourquoi est-ce possible ?

<details><summary>Correction</summary>

```bash
kubectl apply -n vitrine -f webapp-deployment.yaml -f webapp-service.yaml
kubectl rollout status deployment/webapp -n vitrine
```

Les fichiers ne contiennent **pas** de champ `metadata.namespace` : c'est l'option `-n` qui décide
du namespace. Le même manifeste se déploie ainsi dans plusieurs environnements (le Lab 15
généralisera cette idée avec Kustomize).

</details>

**1.3 - Les outils de test**

Pour ne pas dépendre du navigateur, définissez ces trois fonctions dans votre terminal. Lisez-les :
chacune teste un chemin réseau précis.

```bash
INGRESS_IP=$(kubectl get svc -n ingress-nginx ingress-nginx-controller \
  -o jsonpath='{.status.loadBalancer.ingress[0].ip}')

# A. Le site principal, de l'extérieur : poste → Ingress Controller → webapp → postgres
test_site() {
  curl -sk -N --max-time 30 --resolve countvisit.lab.test:443:$INGRESS_IP \
    -w '\nHTTP %{http_code}\n' https://countvisit.lab.test/stream | grep -E '^data:|^HTTP' | tail -2
}

# B. Le site vitrine : un Pod de "default" → webapp (vitrine) → postgres (countvisit)
test_vitrine() {
  kubectl run t-$RANDOM -n default --rm -i --restart=Never --image=public.ecr.aws/wizetraining/busybox:latest \
    -- sh -c 'wget -qO- -T 30 http://webapp.vitrine/stream | grep data: | tail -1' 2>/dev/null
}

# C. Un client PostgreSQL quelconque : test_pg <namespace> [labels]
test_pg() {
  kubectl run t-$RANDOM -n "$1" --rm -i --restart=Never --labels="${2:-role=test}" \
    --image=public.ecr.aws/wizetraining/postgres:16-alpine \
    -- pg_isready -h postgres.countvisit.svc.cluster.local -t 3 2>/dev/null
}
```

La route `/stream` de l'application tente de joindre la base et renvoie son résultat
(« Connecté... » ou « Echec... ») : c'est un test de bout en bout. `pg_isready` répond
`accepting connections` si le port 5432 est joignable, `no response` sinon.

Lancez les trois tests : `test_site`, `test_vitrine`, puis `test_pg default`. Que constatez-vous ?
Rechargez aussi le site principal et le site vitrine : le compteur est-il partagé ?

<details><summary>Correction</summary>

```bash
test_site          # data: {"status": "success", ... "Connecté à PostgreSQL (Sécurisé)"}   HTTP 200
test_vitrine       # data: {"status": "success", ...}
test_pg default    # postgres.countvisit.svc.cluster.local:5432 - accepting connections
```

Tout fonctionne, et le compteur est **partagé** : les deux sites écrivent dans la même base.

Mais le troisième test révèle le problème : un Pod **quelconque**, dans un namespace **quelconque**,
joint la base. Seuls deux clients devraient en avoir le droit.

</details>

---

## Partie 2 : Fermer la base, puis rouvrir au plus juste

**2.1 - Tout fermer**

Dans `countvisit`, créez une politique `default-deny-ingress` qui refuse **tout** trafic entrant vers
**tous** les Pods du namespace. Relancez les trois tests. Les Pods `webapp` de `countvisit` sont-ils
toujours `Ready` ?

<details><summary>Correction</summary>

```yaml
# netpol-default-deny.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
  namespace: countvisit
spec:
  podSelector: {}          # {} = TOUS les Pods du namespace
  policyTypes:
  - Ingress
  # aucune section "ingress:" → aucune source autorisée
```

```bash
kubectl apply -f netpol-default-deny.yaml
test_pg default    # no response              ✅ l'intrus est bloqué
test_vitrine       # data: ... "Echec de connexion à PostgreSQL"
test_site          # HTTP 504
kubectl get pods -n countvisit -l app=webapp   # toujours 1/1 Ready
```

Fermer « tout » a tout cassé, **y compris le site principal** : l'Ingress Controller ne peut plus
joindre `webapp` (504 : délai dépassé), et `webapp` ne peut plus joindre `postgres`.

Les Pods restent pourtant `Ready` : les sondes du kubelet partent **du nœud qui héberge le Pod**, et
ce trafic est toujours autorisé, quelles que soient les politiques.

🔎 **Piège CKA** - `podSelector: {}` sélectionne **tous** les Pods du namespace. L'absence de section
`ingress:` signifie **aucune source autorisée**. Les deux ensemble donnent le « deny all ».

</details>

**2.2 - L'application principale vers sa base**

Créez `postgres-allow-webapp` : les Pods `app=postgres` acceptent les connexions des Pods
`app=webapp` **du même namespace**, sur le port 5432 uniquement. Relancez `test_site` : le site
principal fonctionne-t-il ?

<details><summary>Correction</summary>

```yaml
# netpol-postgres-allow-webapp.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: postgres-allow-webapp
  namespace: countvisit
spec:
  podSelector:
    matchLabels:
      app: postgres            # la CIBLE : à qui s'applique la politique
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: webapp          # la SOURCE autorisée (même namespace, faute de namespaceSelector)
    ports:
    - protocol: TCP
      port: 5432
```

```bash
kubectl apply -f netpol-postgres-allow-webapp.yaml
test_site          # toujours HTTP 504
```

Non : le chemin `webapp → postgres` est rouvert, mais pas le chemin `Ingress Controller → webapp`.
Une application est une **chaîne** de flux ; il faut les ouvrir un par un.

</details>

**2.3 - Le point d'entrée**

Créez `allow-from-ingress-controller` : les Pods `app=webapp` **et** `app=static-site` (le site
statique du Lab 10) acceptent le trafic des Pods du namespace `ingress-nginx`. Quels ports
faut-il indiquer : ceux des Services ou ceux des conteneurs ? Vérifiez le site principal et le site
statique.

<details><summary>Correction</summary>

```yaml
# netpol-allow-ingress-controller.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-from-ingress-controller
  namespace: countvisit
spec:
  podSelector:
    matchExpressions:
    - key: app
      operator: In
      values: ["webapp", "static-site"]
  policyTypes:
  - Ingress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: ingress-nginx
    ports:
    - protocol: TCP
      port: 5000         # port du CONTENEUR webapp (pas le port 80 du Service)
    - protocol: TCP
      port: 80           # port du conteneur static-site
```

```bash
kubectl apply -f netpol-allow-ingress-controller.yaml
test_site          # data: ... "Connecté"   HTTP 200
curl --resolve apps.lab.test:80:$INGRESS_IP http://apps.lab.test/static | head -3
```

🔎 **Piège CKA** - une NetworkPolicy s'applique **après** la traduction du Service : elle voit les
**IP et ports des Pods**. Écrire `port: 80` (le port du Service `webapp`) au lieu de `5000` laisse le
site bloqué.

⏱️ **Réflexe examen** - tout namespace porte automatiquement le label
`kubernetes.io/metadata.name=<nom>` : inutile de le labelliser vous-même pour le désigner.

</details>

**2.4 - 🩺 La sauvegarde ne passe plus**

Déclenchez une sauvegarde à la demande à partir du CronJob du Lab 07
(`kubectl create job --from=cronjob/pg-backup backup-test`). Après 30 secondes, le Job est-il
terminé ? Diagnostiquez, puis corrigez **sans** ouvrir la base à tout le namespace.

*(Indice : quels labels portent les Pods créés par un Job ? Lesquels sont autorisés par
`postgres-allow-webapp` ?)*

<details><summary>Correction</summary>

```bash
kubectl create job --from=cronjob/pg-backup backup-test
kubectl get pods -l job-name=backup-test        # Running... et rien ne se passe
kubectl get pods -l job-name=backup-test --show-labels
# batch.kubernetes.io/job-name=backup-test, controller-uid=..., ... mais PAS app=webapp
```

`pg_dump` attend une connexion TCP qui n'aboutit jamais : ses paquets sont silencieusement
rejetés. Une politique ne produit **aucun message d'erreur explicite** ; le symptôme est un délai
d'attente.

Correction en deux temps : donner une identité (un label) aux Pods de sauvegarde, puis l'autoriser.

```bash
kubectl delete job backup-test
kubectl patch cronjob pg-backup --type=merge \
  -p '{"spec":{"jobTemplate":{"spec":{"template":{"metadata":{"labels":{"app":"pg-backup"}}}}}}}'
```

```yaml
# netpol-postgres-allow-webapp.yaml : élargir la source
  ingress:
  - from:
    - podSelector:
        matchExpressions:
        - key: app
          operator: In
          values: ["webapp", "pg-backup"]
    ports:
    - protocol: TCP
      port: 5432
```

```bash
kubectl apply -f netpol-postgres-allow-webapp.yaml
kubectl create job --from=cronjob/pg-backup backup-test
kubectl logs job/backup-test --follow | tail -1     # SAUVEGARDE-OK
kubectl delete job backup-test
```

C'est le scénario réel le plus fréquent : une politique posée pour l'application oublie les
**traitements annexes** (sauvegardes, migrations, supervision), qui tombent en panne des jours plus
tard, à leur prochaine exécution.

</details>

---

## Partie 3 : Ouvrir à un autre namespace - ET ou OU ?

**3.1 - Autoriser le site vitrine, et lui seul**

Créez `postgres-allow-vitrine` dans `countvisit` : les Pods `app=postgres` acceptent, sur le port
5432, les Pods portant `app=webapp` **et** situés dans le namespace `vitrine`. Testez :

* `test_vitrine` ;
* `test_pg vitrine` (un Pod quelconque de `vitrine`) ;
* `test_pg vitrine app=webapp` (un Pod de `vitrine` qui **se donne** le label `app=webapp`).

Que vous apprend le troisième test ?

<details><summary>Correction</summary>

```yaml
# netpol-postgres-allow-vitrine.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: postgres-allow-vitrine
  namespace: countvisit
spec:
  podSelector:
    matchLabels:
      app: postgres
  policyTypes:
  - Ingress
  ingress:
  - from:
    - namespaceSelector:              # UN SEUL élément de liste (un seul tiret)...
        matchLabels:
          kubernetes.io/metadata.name: vitrine
      podSelector:                    # ...donc les deux conditions sont combinées en ET
        matchLabels:
          app: webapp
    ports:
    - protocol: TCP
      port: 5432
```

```bash
kubectl apply -f netpol-postgres-allow-vitrine.yaml
test_vitrine                    # "Connecté"           ✅
test_pg vitrine                 # no response          ✅
test_pg vitrine app=webapp      # accepting connections ⚠️
```

Les deux politiques sur `postgres` s'**additionnent** : `webapp` de `countvisit` et `webapp` de
`vitrine` sont autorisés.

Le troisième test montre la limite fondamentale du modèle : **un label n'est pas une identité**.
N'importe qui pouvant créer un Pod dans `vitrine` peut se faire passer pour l'application. La
segmentation réseau doit donc être complétée par le **RBAC** (Lab 13 : qui a le droit de créer des
Pods dans ce namespace ?) et, pour une identité forte, par une authentification mutuelle (mTLS d'un
service mesh, ou authentification de la base elle-même).

</details>

**3.2 - 🩺 Un tiret de trop**

Un collègue a écrit la même politique ainsi. Appliquez-la **à la place** de la vôtre (même nom
`postgres-allow-vitrine`), puis relancez `test_pg vitrine` et `test_pg default app=webapp`.
Expliquez chaque résultat, puis remettez votre version.

```yaml
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: vitrine
    - podSelector:
        matchLabels:
          app: webapp
    ports:
    - protocol: TCP
      port: 5432
```

<details><summary>Correction</summary>

```bash
test_pg vitrine                 # accepting connections  ← n'importe quel Pod de vitrine !
test_pg default app=webapp      # no response
```

Deux tirets = **deux sources indépendantes**, combinées en **OU** :

* « **tout** Pod du namespace `vitrine` », quels que soient ses labels → le premier test passe ;
* **ou** « tout Pod `app=webapp` **du namespace de la politique** » : un `podSelector` seul ne
  regarde que `countvisit`. Le Pod de `default`, même étiqueté `app=webapp`, reste bloqué.

La version à deux tirets ouvre donc la base à **tout** le namespace `vitrine` : la règle
`app=webapp` n'y filtre plus rien.

```bash
kubectl apply -f netpol-postgres-allow-vitrine.yaml      # remettre la version correcte (un seul tiret)
test_pg vitrine                                          # no response
```

🔎 **Piège CKA** - un tiret de différence inverse le sens de la règle. **Même élément** = ET.
**Éléments distincts** = OU. Relisez systématiquement l'indentation de vos `from` et `to`.

</details>

---

## Partie 4 : Le trafic sortant, et le piège du DNS

L'équipe sécurité exige maintenant que les Pods de `vitrine` ne puissent joindre **que** ce dont ils
ont besoin.

**4.1 - Tout fermer en sortie**

Dans `vitrine`, créez `default-deny-egress`, qui interdit **tout** trafic sortant de tous les Pods
du namespace. Relancez `test_vitrine`. Puis, depuis le Pod `webapp` de `vitrine`, tentez de résoudre
le nom de la base :

```bash
kubectl exec -n vitrine deploy/webapp -- python -c \
  "import socket; print(socket.gethostbyname('postgres.countvisit.svc.cluster.local'))"
```

Qu'est-ce qui est bloqué en premier ?

<details><summary>Correction</summary>

```yaml
# netpol-vitrine-default-deny-egress.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-egress
  namespace: vitrine
spec:
  podSelector: {}
  policyTypes:
  - Egress
```

```bash
kubectl apply -f netpol-vitrine-default-deny-egress.yaml
test_vitrine       # "Echec de connexion"
kubectl exec -n vitrine deploy/webapp -- python -c \
  "import socket; print(socket.gethostbyname('postgres.countvisit.svc.cluster.local'))"
# socket.gaierror: [Errno -3] Temporary failure in name resolution
```

Avant même de tenter la connexion à PostgreSQL, l'application ne parvient pas à **résoudre le nom** :
la requête DNS vers CoreDNS (namespace `kube-system`, port 53) est elle aussi un flux sortant.

</details>

**4.2 - Rouvrir le DNS et la base**

Créez dans `vitrine` :

* `allow-dns` : tous les Pods peuvent joindre les Pods CoreDNS (`k8s-app=kube-dns` dans
  `kube-system`) sur le port 53, en **UDP et TCP** ;
* `webapp-egress-postgres` : les Pods `app=webapp` peuvent joindre les Pods `app=postgres` du
  namespace `countvisit`, sur le port 5432.

Faut-il viser le **Service** `postgres` ou les **Pods** PostgreSQL ? Vérifiez avec `test_vitrine`.

<details><summary>Correction</summary>

```yaml
# netpol-vitrine-egress.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-dns
  namespace: vitrine
spec:
  podSelector: {}
  policyTypes:
  - Egress
  egress:
  - to:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: kube-system
      podSelector:                       # même élément : les Pods kube-dns DE kube-system
        matchLabels:
          k8s-app: kube-dns
    ports:
    - protocol: UDP
      port: 53
    - protocol: TCP
      port: 53
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: webapp-egress-postgres
  namespace: vitrine
spec:
  podSelector:
    matchLabels:
      app: webapp
  policyTypes:
  - Egress
  egress:
  - to:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: countvisit
      podSelector:
        matchLabels:
          app: postgres
    ports:
    - protocol: TCP
      port: 5432
```

```bash
kubectl apply -f netpol-vitrine-egress.yaml
test_vitrine       # "Connecté"
```

On vise les **Pods** : une NetworkPolicy ne connaît pas les Services, elle filtre le trafic **après**
la traduction de la ClusterIP en IP de Pod.

Notez que le flux `webapp (vitrine) → postgres (countvisit)` doit être autorisé **des deux côtés** :
en sortie dans `vitrine` (cette question) **et** en entrée dans `countvisit` (Partie 3).

🔎 **Piège CKA** - toute politique d'egress doit autoriser le **DNS**, en UDP **et** en TCP (les
réponses volumineuses passent en TCP). C'est la cause n°1 des politiques qui « cassent tout ».

</details>

---

## Partie 5 : Protéger le service de métadonnées du cloud

Sur AWS, GCP et Azure, chaque machine virtuelle expose un **service de métadonnées** à l'adresse
`169.254.169.254`. Il fournit, entre autres, les **identifiants temporaires du rôle IAM du nœud**.
Un Pod compromis (par exemple via une faille SSRF dans une application web) qui peut joindre cette
adresse peut voler ces identifiants et agir sur le compte cloud **avec les droits du nœud**. C'est
le scénario de plusieurs fuites de données célèbres.

Pour un cluster qui héberge des applications comme Elasticsearch ou Kibana sur EKS, GKE ou AKS,
bloquer cette adresse depuis les Pods applicatifs est une mesure de base.

**5.1 - Autoriser Internet, sauf les métadonnées**

Le site vitrine doit désormais pouvoir joindre Internet (un service de paiement, par exemple),
**sauf** `169.254.169.254`. Dans `vitrine`, créez `allow-internet-except-metadata` qui autorise les
Pods `app=webapp` à joindre toutes les adresses IPv4, à l'exception de `169.254.169.254/32`.

Testez depuis le Pod `webapp` de `vitrine` l'ouverture d'une connexion vers `1.1.1.1:443` puis vers
`169.254.169.254:80` :

```bash
test_ip() { kubectl exec -n vitrine deploy/webapp -- python -c \
  "import socket; socket.create_connection(('$1', $2), 3); print('OUVERT')" 2>&1 | tail -1; }
test_ip 1.1.1.1 443
test_ip 169.254.169.254 80
```

<details><summary>Correction</summary>

```yaml
# netpol-vitrine-internet.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-internet-except-metadata
  namespace: vitrine
spec:
  podSelector:
    matchLabels:
      app: webapp
  policyTypes:
  - Egress
  egress:
  - to:
    - ipBlock:
        cidr: 0.0.0.0/0
        except:
        - 169.254.169.254/32      # service de métadonnées du cloud
```

```bash
kubectl apply -f netpol-vitrine-internet.yaml
test_ip 1.1.1.1 443           # OUVERT
test_ip 169.254.169.254 80    # timed out
```

⚠️ Vos VM VirtualBox n'ont **pas** de service de métadonnées : la seconde connexion échouerait de
toute façon. Pour **prouver** que la règle fonctionne, testez-la sur une adresse qui répond.

</details>

**5.2 - Prouver le mécanisme**

Ajoutez temporairement `1.1.1.1/32` à la liste `except`, appliquez, relancez `test_ip 1.1.1.1 443`.
Puis retirez-la. Pourquoi écrit-on « tout sauf » au lieu d'une règle « interdire 169.254.169.254 » ?

<details><summary>Correction</summary>

```yaml
        except:
        - 169.254.169.254/32
        - 1.1.1.1/32              # test temporaire
```

```bash
kubectl apply -f netpol-vitrine-internet.yaml
test_ip 1.1.1.1 443           # timed out   → la règle except fonctionne
# retirer la ligne 1.1.1.1/32, puis :
kubectl apply -f netpol-vitrine-internet.yaml
test_ip 1.1.1.1 443           # OUVERT
```

Parce que l'API NetworkPolicy ne sait **qu'autoriser** (règle 3 du modèle). La seule façon
d'exclure une adresse est de l'exclure d'une autorisation, avec `except`.

Trois limites à connaître en production :

* une NetworkPolicy est **namespacée** : il faut la répéter dans **chaque** namespace. Pour une
  règle globale, on utilise une politique à l'échelle du cluster : `CiliumClusterwideNetworkPolicy`
  avec Cilium, ou la nouvelle API Kubernetes `AdminNetworkPolicy` ;
* **IPv6** : sur AWS, le service de métadonnées répond aussi sur `fd00:ec2::254` ;
* la protection réseau se combine avec les protections du fournisseur : IMDSv2 avec une limite de
  saut de 1 sur AWS, Workload Identity sur GKE.

🔎 **Piège CKA** - `ipBlock` sert aux destinations **hors du cluster**. Pour désigner des Pods, on
utilise des selectors : avec Cilium, un `ipBlock` ne s'applique d'ailleurs pas au trafic entre Pods.

</details>

**5.3 - Bonus Cilium : une règle pour tout le cluster**

Avec Cilium, une seule politique peut interdire les métadonnées à **tous** les Pods de **tous** les
namespaces, avec une vraie règle de refus. Appliquez-la, puis vérifiez avec `1.1.1.1` (en remplaçant
temporairement l'adresse) depuis un Pod du namespace `default`.

<details><summary>Correction</summary>

```yaml
# ccnp-deny-metadata.yaml
apiVersion: cilium.io/v2
kind: CiliumClusterwideNetworkPolicy
metadata:
  name: deny-metadata
spec:
  endpointSelector: {}           # tous les Pods du cluster
  enableDefaultDeny:             # ne PAS basculer les Pods en "deny all" :
    egress: false                # cette politique ne fait que retirer un flux
    ingress: false
  egressDeny:
  - toCIDR:
    - 169.254.169.254/32
```

```bash
kubectl apply -f ccnp-deny-metadata.yaml
kubectl get ciliumclusterwidenetworkpolicies
```

Les règles `egressDeny` de Cilium sont prioritaires sur les autorisations. Elles n'existent pas dans
l'API NetworkPolicy standard. `enableDefaultDeny` nécessite une version récente de Cilium : faites
valider la politique par le formateur avant de l'appliquer sur un cluster partagé.

</details>

---

## Partie 6 : Bonus - cas avancés

**6.1 - Un agent d'observabilité**

Un agent de supervision (comme Elastic Agent) tourne dans le namespace `observability`. Il doit
interroger `/healthz` sur les Pods `webapp` (port 5000) et les métriques de PostgreSQL (port 5432)
dans `countvisit`. Créez l'agent, puis **une seule** politique `allow-observability` dans `countvisit`.

```bash
kubectl create namespace observability
kubectl run elastic-agent -n observability --labels=app=elastic-agent \
  --image=public.ecr.aws/wizetraining/busybox:latest -- sleep 3600
```

Vérifiez depuis l'agent. Quel effet de bord votre politique a-t-elle sur les ports ?

<details><summary>Correction</summary>

```yaml
# netpol-allow-observability.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-observability
  namespace: countvisit
spec:
  podSelector:
    matchExpressions:
    - key: app
      operator: In
      values: ["webapp", "postgres"]
  policyTypes:
  - Ingress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: observability
      podSelector:
        matchLabels:
          app: elastic-agent
    ports:
    - protocol: TCP
      port: 5000
    - protocol: TCP
      port: 5432
```

```bash
kubectl apply -f netpol-allow-observability.yaml
WEBAPP_IP=$(kubectl get pod -n countvisit -l app=webapp -o jsonpath='{.items[0].status.podIP}')
kubectl exec -n observability elastic-agent -- wget -qO- -T 3 http://$WEBAPP_IP:5000/healthz
kubectl exec -n observability elastic-agent -- sh -c 'nc -w 3 postgres.countvisit 5432 </dev/null && echo OUVERT'
```

Effet de bord : dans une règle, la liste `ports` s'applique à **toutes** les sources et à **toutes**
les cibles sélectionnées. L'agent est donc aussi autorisé vers `webapp:5432` et `postgres:5000`.
Sans conséquence ici (rien n'écoute sur ces ports), mais pour une règle exacte, il faut **deux**
politiques, une par cible.

</details>

**6.2 - Autoriser Elastic Cloud par nom de domaine**

Le site vitrine doit envoyer ses logs vers un déploiement **Elastic Cloud**, et vers rien d'autre
sur Internet. Problème : les adresses IP d'Elastic Cloud changent. Une NetworkPolicy standard ne
connaît que des IP. Cilium sait filtrer par **nom de domaine** (`toFQDNs`), en inspectant les
réponses DNS.

Supprimez la politique `allow-internet-except-metadata` de la Partie 5, puis créez une
`CiliumNetworkPolicy` qui autorise les Pods de `vitrine` à joindre `*.elastic.co` et
`*.elastic-cloud.com` sur le port 443. Testez avec `www.elastic.co` puis `www.google.com`.

<details><summary>Correction</summary>

```yaml
# cnp-vitrine-elastic-cloud.yaml
apiVersion: cilium.io/v2
kind: CiliumNetworkPolicy
metadata:
  name: egress-elastic-cloud
  namespace: vitrine
spec:
  endpointSelector: {}
  egress:
  # 1. Le DNS, en le faisant passer par le proxy DNS de Cilium (obligatoire pour toFQDNs)
  - toEndpoints:
    - matchLabels:
        k8s:io.kubernetes.pod.namespace: kube-system
        k8s:k8s-app: kube-dns
    toPorts:
    - ports:
      - port: "53"
        protocol: ANY
      rules:
        dns:
        - matchPattern: "*"
  # 2. Les destinations autorisées, par nom
  - toFQDNs:
    - matchPattern: "*.elastic.co"
    - matchPattern: "*.elastic-cloud.com"
    toPorts:
    - ports:
      - port: "443"
        protocol: TCP
```

```bash
kubectl delete networkpolicy allow-internet-except-metadata -n vitrine
kubectl apply -f cnp-vitrine-elastic-cloud.yaml

kubectl exec -n vitrine deploy/webapp -- python -c \
  "import socket; socket.create_connection(('www.elastic.co', 443), 5); print('OUVERT')"
kubectl exec -n vitrine deploy/webapp -- python -c \
  "import socket; socket.create_connection(('www.google.com', 443), 5); print('OUVERT')" 2>&1 | tail -1
# timed out
```

Cilium observe les réponses DNS, apprend les IP associées aux noms autorisés, et ouvre uniquement
ces IP. Cette fonctionnalité n'existe pas dans l'API NetworkPolicy standard : elle n'est pas au
programme du CKA, mais c'est la réponse habituelle à la question « comment n'autoriser que notre
SaaS ? ».

</details>

**6.3 - Observer les rejets**

Une politique qui bloque ne laisse **aucune** trace côté application : seulement des délais
d'attente. Observez les paquets rejetés par Cilium pendant que vous relancez `test_pg default`.

<details><summary>Correction</summary>

Les rejets sont visibles sur l'agent Cilium **du nœud qui héberge le Pod source** (ou de destination
pour une règle d'ingress) :

```bash
# Repérer le nœud du Pod PostgreSQL, puis l'agent Cilium de ce nœud
NODE=$(kubectl get pod postgres-0 -n countvisit -o jsonpath='{.spec.nodeName}')
CILIUM=$(kubectl get pod -n kube-system -l k8s-app=cilium --field-selector spec.nodeName=$NODE -o name)

kubectl -n kube-system exec $CILIUM -- cilium-dbg monitor --type drop     # terminal 1
test_pg default                                                           # terminal 2
# xx drop (Policy denied) flow ... -> ... 5432 tcp SYN
```

Si Hubble est activé sur le cluster, `hubble observe --namespace countvisit --verdict DROPPED`
donne la même information, sur tous les nœuds à la fois.

</details>

---

## 🧹 Nettoyage

Les politiques de ce lab bloqueraient les flux de l'**Opérateur PostgreSQL** du Lab 15 (réplication
entre instances, dialogue avec le contrôleur). Supprimez-les.

```bash
kubectl delete networkpolicy --all -n countvisit
kubectl delete namespace vitrine observability
kubectl delete ciliumclusterwidenetworkpolicy deny-metadata --ignore-not-found
test_site          # le site principal fonctionne toujours
```

Gardez vos fichiers `netpol-*.yaml` : ils serviront de modèles.

## ✅ État attendu en fin de lab

Plus aucune NetworkPolicy dans `countvisit` ; namespaces `vitrine` et `observability` supprimés ;
le site principal fonctionne ; le CronJob `pg-backup` porte désormais le label `app=pg-backup` et
reste suspendu.

---

## Points clés CKA

* Sans politique : tout passe. Dès qu'une politique sélectionne un Pod pour une direction, tout est
  refusé dans cette direction sauf ce qui est autorisé. Les politiques sont **additives**.
* `podSelector: {}` = tous les Pods du namespace. Pas de section `ingress:` = aucune source.
* **Même élément** de liste = ET ; **éléments distincts** = OU. Un tiret change tout.
* Une politique voit les **Pods** (IP et ports des conteneurs), pas les Services.
* Un flux entre deux namespaces filtrés s'ouvre **des deux côtés** : egress chez la source, ingress
  chez la destination.
* Toute politique d'egress doit autoriser le **DNS** (UDP et TCP 53 vers `kube-dns`).
* Pensez aux flux annexes : Ingress Controller, sauvegardes, supervision. Les sondes du kubelet,
  elles, passent toujours.
* `ipBlock` + `except` pour l'extérieur du cluster, par exemple `169.254.169.254/32` (métadonnées).
* `kubernetes.io/metadata.name` : le label automatique de chaque namespace.
* Un label n'est pas une identité : NetworkPolicy + RBAC.
