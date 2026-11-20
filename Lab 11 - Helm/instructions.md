# LAB 11 - Helm : installer et exploiter une application packagée

> **Cluster : `cluster-app`** | **Durée : ~30 min**
> **Domaines CKA :** Cluster Architecture, Installation & Configuration (25 %) - *use Helm and Kustomize
> to install cluster components* · Troubleshooting (30 %)
> **Prérequis :** Lab 10 terminé, binaire `helm` installé sur votre poste (`helm version`).

Helm est le « gestionnaire de paquets » de Kubernetes, à la manière d'`apt` sous Ubuntu :

* un **chart** est un paquet : des templates YAML + un fichier `values.yaml` de paramètres ;
* un **dépôt** (*repository*) est un catalogue de charts ;
* une **release** est une installation d'un chart dans le cluster, avec son **historique de révisions**.

C'est ainsi que sont installés la plupart des composants d'infrastructure : le contrôleur Ingress
du Lab 10, Longhorn, MetalLB, Cilium...

## Objectifs

1. Gérer les **dépôts** : ajouter, mettre à jour, rechercher.
2. **Inspecter** un chart avant de l'installer : valeurs par défaut, rendu final (`template`).
3. **Installer** une release avec ses propres valeurs.
4. Exploiter une release : `list`, `get`, `upgrade`, `history`, **`rollback`**, `uninstall`.
5. Diagnostiquer une mise à jour ratée et réparer la production.

**Documentation utile :** [Helm - Démarrage rapide](https://helm.sh/docs/intro/quickstart/) · [Commandes Helm](https://helm.sh/docs/helm/) · [Artifact Hub](https://artifacthub.io/)

> ⚠️ Le chart de ce lab (`bitnami/nginx`) tire son image depuis le registre de Bitnami, et non depuis
> ECR. En cas d'erreur de téléchargement (limitation de débit), prévenez le formateur.

---

## Partie 1 : Les dépôts

**1.1 - État initial**

Listez les dépôts que votre client Helm connaît actuellement.

<details><summary>Correction</summary>

```bash
helm repo list
# Si le contrôleur Ingress a été installé depuis ce poste, ingress-nginx apparaît.
# Sinon : Error: no repositories to show
```

</details>

**1.2 - Ajouter et mettre à jour un dépôt**

Ajoutez le dépôt de Bitnami sous le nom `bitnami` (URL : `https://charts.bitnami.com/bitnami`),
puis forcez Helm à récupérer la dernière liste des charts disponibles.

<details><summary>Correction</summary>

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update            # étape la plus souvent oubliée : sans elle, le cache local est périmé
helm repo list
```

</details>

**1.3 - Rechercher**

Cherchez le chart `nginx` dans le dépôt `bitnami`, puis affichez **toutes** ses versions disponibles.
Quelle différence entre la colonne `CHART VERSION` et la colonne `APP VERSION` ?

<details><summary>Correction</summary>

```bash
helm search repo bitnami/nginx
helm search repo bitnami/nginx -l | head
helm search hub nginx | head          # recherche sur Artifact Hub, sans dépôt local
```

* `CHART VERSION` : la version du **paquet** (templates et valeurs) ;
* `APP VERSION` : la version du **logiciel** empaqueté (nginx lui-même).

Pour installer une version précise du chart : `--version <CHART VERSION>`.

</details>

---

## Partie 2 : Inspecter avant d'installer

On n'installe pas un paquet communautaire sur un cluster sans savoir ce qu'il contient.

**2.1 - Les valeurs par défaut**

Sans télécharger le chart, affichez son fichier `values.yaml` depuis le dépôt et sauvegardez-le
dans un fichier local `my-values.yaml`. Modifiez ensuite la ligne `replicaCount: 1` en
`replicaCount: 2`.

<details><summary>Correction</summary>

```bash
mkdir -p ~/labs/helm && cd ~/labs/helm
helm show values bitnami/nginx > my-values.yaml
grep -n "^replicaCount" my-values.yaml
vi my-values.yaml                     # replicaCount: 2
```

Autres commandes d'inspection : `helm show chart` (métadonnées) et `helm show readme`.

</details>

**2.2 - Bonus : le code source du chart**

Téléchargez le chart (`helm pull`), décompressez-le et observez sa structure.

<details><summary>Correction</summary>

```bash
helm pull bitnami/nginx
tar xzf nginx-*.tgz
ls nginx/
```

```text
nginx/
├── Chart.yaml        métadonnées : nom, versions, dépendances
├── values.yaml       les paramètres par défaut
├── templates/        les manifestes, avec leurs marqueurs {{ .Values.xxx }}
└── charts/           les sous-charts (dépendances)
```

</details>

**2.3 - Le rendu à blanc**

Avant d'envoyer quoi que ce soit au cluster, demandez à Helm de générer le YAML final en
fusionnant le chart avec votre `my-values.yaml`. Retrouvez la ligne `replicas` du Deployment.

<details><summary>Correction</summary>

```bash
helm template mon-test bitnami/nginx -f my-values.yaml | less
helm template mon-test bitnami/nginx -f my-values.yaml | grep -B2 -A2 "replicas:"
# replicas: 2
```

`helm template` est l'outil de mise au point par excellence : il montre exactement ce qui sera
appliqué, sans rien créer.

</details>

---

## Partie 3 : Installer

**3.1 - L'installation**

Installez l'application avec les caractéristiques suivantes :

* nom de la release : `my-web-server` ;
* chart : `bitnami/nginx` ;
* namespace : `web-ns`, que Helm doit créer s'il n'existe pas ;
* valeurs : votre fichier `my-values.yaml` ;
* type de Service : `ClusterIP`, en surchargeant la valeur `service.type` **en ligne de commande**
  (pour ne pas consommer une IP de MetalLB).

<details><summary>Correction</summary>

```bash
helm install my-web-server bitnami/nginx \
  -n web-ns --create-namespace \
  -f my-values.yaml \
  --set service.type=ClusterIP
```

Ordre de priorité des valeurs : `--set` > `-f fichier` > `values.yaml` du chart.

</details>

**3.2 - Retrouver la release**

Vérifiez que la release est connue de Helm dans `web-ns`. Puis, avec `kubectl`, listez
**uniquement** les ressources (Pods, Services, Deployments) appartenant à cette release.

<details><summary>Correction</summary>

```bash
helm list -n web-ns             # REVISION 1, STATUS deployed
helm list -A                    # toutes les releases du cluster

kubectl get all -n web-ns -l app.kubernetes.io/instance=my-web-server
```

Helm ajoute des labels standards à tout ce qu'il déploie ; `app.kubernetes.io/instance` porte le
nom de la release.

</details>

**3.3 - L'audit**

Vous arrivez sur un cluster que vous ne connaissez pas. Retrouvez, pour cette release : les valeurs
surchargées par votre collègue, toutes les valeurs effectives, et les manifestes finaux. Où Helm
stocke-t-il ces informations ?

<details><summary>Correction</summary>

```bash
helm get values my-web-server -n web-ns          # seulement ce qui a été surchargé
helm get values my-web-server -n web-ns --all    # toutes les valeurs effectives
helm get manifest my-web-server -n web-ns        # le YAML appliqué
helm get all my-web-server -n web-ns             # tout, notes comprises

kubectl get secrets -n web-ns -l owner=helm      # sh.helm.release.v1.my-web-server.v1
```

Helm stocke l'historique de chaque release dans des **Secrets** de son namespace : une révision,
un Secret. Supprimer ces Secrets, c'est faire « oublier » la release à Helm.

</details>

---

## Partie 4 : 🩺 Diagnostic - une mise à jour ratée

**4.1 - Casser la production**

Simulez une erreur humaine : mettez à jour la release en forçant le tag d'image
`cette-version-n-existe-pas` (valeur `image.tag`). Quel est l'état des Pods ? Que dit Helm de la
release ?

<details><summary>Correction</summary>

```bash
helm upgrade my-web-server bitnami/nginx -n web-ns \
  -f my-values.yaml --set service.type=ClusterIP \
  --set image.tag="cette-version-n-existe-pas"

kubectl get pods -n web-ns                    # nouveaux Pods en ImagePullBackOff
helm status my-web-server -n web-ns           # STATUS: deployed, REVISION: 2
helm history my-web-server -n web-ns
```

Helm affiche `deployed` : **il a appliqué les manifestes, il n'a pas vérifié que les Pods
démarraient**. Comme au Lab 05, le rolling update a gardé les anciens Pods en service.

🔎 **Piège CKA** - un `helm upgrade` réussi ne garantit pas une application fonctionnelle. Les
options `--wait` (attendre que les ressources soient prêtes) et `--atomic` (annuler
automatiquement en cas d'échec) changent ce comportement.

⚠️ Sans `-f my-values.yaml`, l'upgrade serait reparti des valeurs par défaut du chart : relisez
toujours `helm get values` avant un `upgrade`. L'option `--reuse-values` reprend les valeurs de la
révision précédente.

</details>

**4.2 - Le rollback**

Revenez à la révision 1. Que montre ensuite l'historique ?

<details><summary>Correction</summary>

```bash
helm rollback my-web-server 1 -n web-ns
helm history my-web-server -n web-ns
```

```text
REVISION  STATUS      DESCRIPTION
1         superseded  Install complete
2         superseded  Upgrade complete
3         deployed    Rollback to 1
```

Le rollback crée une **révision 3** qui reprend l'état de la révision 1 : l'historique n'est jamais
réécrit.

```bash
kubectl get pods -n web-ns            # Pods sains, bonne image
```

</details>

**4.3 - Bonus : une mise à jour qui s'annule toute seule**

Recommencez l'upgrade cassé avec `--atomic --timeout 60s`. Que se passe-t-il ?

<details><summary>Correction</summary>

```bash
helm upgrade my-web-server bitnami/nginx -n web-ns \
  -f my-values.yaml --set service.type=ClusterIP \
  --set image.tag="cette-version-n-existe-pas" \
  --atomic --timeout 60s
# Error: UPGRADE FAILED: release my-web-server failed, and has been rolled back due to atomic being set

helm history my-web-server -n web-ns     # une révision failed, puis un rollback automatique
```

`--atomic` attend que les ressources soient prêtes ; en cas d'échec ou de délai dépassé, Helm
revient automatiquement à la dernière révision saine. C'est le réglage recommandé en CI/CD.

</details>

---

## 🧹 Nettoyage

```bash
helm uninstall my-web-server -n web-ns
kubectl delete namespace web-ns
rm -rf ~/labs/helm/nginx ~/labs/helm/nginx-*.tgz
```

---

## Points clés CKA

* `helm repo add` puis **`helm repo update`** : sans mise à jour, le cache est périmé.
* `helm show values` pour lire les paramètres, **`helm template`** pour voir le rendu sans rien créer.
* `helm install <release> <chart> -n <ns> --create-namespace -f valeurs.yaml --set cle=valeur`.
  Priorité : `--set` > `-f` > valeurs du chart.
* `helm list -A`, `helm get values|manifest|all`, `helm history`, **`helm rollback <release> <rév>`**.
* L'historique d'une release est stocké dans des **Secrets** de son namespace.
* `deployed` ne veut pas dire « fonctionne » : `--wait` / `--atomic` pour le garantir.
