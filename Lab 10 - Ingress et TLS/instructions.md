# LAB 10 - Ingress, TLS et Gateway API

> **Cluster : `cluster-app`** | **Durée : ~55 min**
> **Domaines CKA :** Services & Networking (20 %) - *use ingress controllers and ingress resources*,
> *use the Gateway API to manage ingress traffic* ·
> Troubleshooting (30 %) - *troubleshoot services and networking*
> **Prérequis :** Lab 09 terminé (Service `webapp` dans `countvisit`, dossier `~/labs/countvisit`).

Au Lab 06, l'application était exposée par son propre Service `LoadBalancer` : une IP par
application. Avec dix applications, dix IP. Un **Ingress** décrit des règles de routage HTTP
(nom d'hôte, chemin → Service) ; il ne fait **rien** tout seul. C'est l'**Ingress Controller**
(ici NGINX) qui lit ces règles et configure un reverse-proxy, lui-même exposé par **un seul**
Service `LoadBalancer`. On passe de *un LoadBalancer par application* à *un point d'entrée pour
toutes*.

> **Pour information :** le projet Ingress NGINX est en fin de vie (maintenance arrêtée en mars 2026).
> Son successeur désigné par la communauté est la **Gateway API**, également au programme du CKA.
> Les notions vues ici (hôte, chemin, TLS, backend) s'y retrouvent à l'identique.

## Objectifs

1. Identifier le contrôleur et son point d'entrée.
2. Publier l'application par **nom de domaine** (routage de niveau 7).
3. Router par **chemin**, avec réécriture d'URL.
4. Activer **HTTPS** avec un certificat stocké dans un Secret TLS.
5. Refaire la même publication avec la **Gateway API** (Gateway + HTTPRoute) et comparer.
6. Diagnostiquer les pannes typiques : Ingress sans adresse, 404, 503, route non rattachée.

**Documentation utile :** [Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/) · [Ingress Controllers](https://kubernetes.io/docs/concepts/services-networking/ingress-controllers/) · [Ingress NGINX - rewrite](https://kubernetes.github.io/ingress-nginx/examples/rewrite/) · [Ingress NGINX - TLS](https://kubernetes.github.io/ingress-nginx/user-guide/tls/) · [Gateway API](https://kubernetes.io/docs/concepts/services-networking/gateway/) · [Gateway API - HTTPRoute](https://gateway-api.sigs.k8s.io/api-types/httproute/)

---

## Partie 1 : Le point d'entrée

Le contrôleur d'Ingress NGINX n'est pas **pré-installé** sur le cluster APP. Installez le avec Helm :

```bash
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update
helm install ingress-nginx ingress-nginx/ingress-nginx \
  --namespace ingress-nginx --create-namespace \
  --set controller.service.type=LoadBalancer
```

**1.1 - Le contrôleur et sa classe**

Vérifiez que les Pods du contrôleur sont `Running` dans le namespace `ingress-nginx`. Retrouvez le
nom de l'`IngressClass`, puis l'adresse du contrôleur (le Service de type `LoadBalancer` de ce
namespace). Notez l'IP : appelons-la `<INGRESS_IP>`.
*(Si `EXTERNAL-IP` reste `<pending>`, utilisez l'IP d'un worker et le NodePort du port `http`.)*

<details><summary>Correction</summary>

```bash
kubectl get pods -n ingress-nginx
kubectl get ingressclass                 # NAME : nginx
kubectl get svc -n ingress-nginx         # ingress-nginx-controller   LoadBalancer   ...   EXTERNAL-IP

INGRESS_IP=$(kubectl get svc -n ingress-nginx ingress-nginx-controller \
  -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
echo $INGRESS_IP
```

Un cluster peut héberger plusieurs contrôleurs : l'`IngressClass` permet à chaque règle de
désigner le sien.

</details>

**1.2 - Un contrôleur sans règle**

Interrogez `http://<INGRESS_IP>/` avec `curl -i`. Que répond-il, et pourquoi ?

<details><summary>Correction</summary>

```bash
curl -i http://$INGRESS_IP/
# HTTP/1.1 404 Not Found ... nginx
```

Le 404 vient du contrôleur lui-même (son *default backend*) : il fonctionne, mais aucune règle ne
correspond encore à la requête.

</details>

**1.3 - Retirer l'exposition directe**

Votre Service `webapp` n'a plus besoin d'être exposé directement : repassez-le en `ClusterIP`
(modifiez `webapp-service.yaml` et appliquez). Pourquoi est-ce préférable ?

<details><summary>Correction</summary>

```bash
# webapp-service.yaml : type: ClusterIP
kubectl apply -f webapp-service.yaml
kubectl get svc webapp            # plus d'EXTERNAL-IP
```

Moins de surface exposée, et une IP du Loadbalancer MetalLB libérée : seul l'Ingress Controller reste joignable de l'extérieur.

</details>

---

## Partie 2 : Routage par nom de domaine

**2.1 - Écrire l'Ingress**

Écrivez `webapp-ingress.yaml` : un Ingress `webapp` qui envoie l'hôte `countvisit.lab.test`,
chemin `/` (type `Prefix`), vers le Service `webapp`, port 80. N'oubliez pas `ingressClassName`.

*(Astuce : `kubectl create ingress webapp --class=nginx --rule="countvisit.lab.test/*=webapp:80" $do`)*

<details><summary>Correction</summary>

```yaml
# webapp-ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: webapp
spec:
  ingressClassName: ngimx            # nom de l'ingressclass
  rules:
  - host: countvisit.lab.test
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: webapp
            port:
              number: 80             # le port du SERVICE, pas celui du conteneur
```

`pathType` est obligatoire :

| `pathType` | Comportement |
| --- | --- |
| `Exact` | correspondance stricte (`/foo` ≠ `/foo/`) |
| `Prefix` | correspondance par **segments** : `/foo` couvre `/foo/bar`, pas `/foobar` |
| `ImplementationSpecific` | laissé au contrôleur (expressions régulières NGINX par exemple) |

</details>

**2.2 - Appliquer et vérifier**

Appliquez l'Ingress et vérifiez qu'il a reçu une adresse (colonne `ADDRESS`). Sinon, troubleshootez l'erreur.

<details><summary>Correction</summary>

```bash
kubectl apply -f webapp-ingress.yaml
kubectl get ingress webapp            # ADDRESS = <INGRESS_IP> (peut prendre quelques secondes)
kubectl describe ingress webapp       # règles et backends résolus
```

</details>

<details><summary>Correction - Troubleshoot</summary>

Si vous avez trouvé Bravo! sinon posez la question ;) ou regardez la partie 5 pour le diagnostic des pannes d'un Ingress

</details>

**2.3 - Tester**

Le domaine n'existe pas dans un DNS public. Au choix :

* utilisez `curl --resolve countvisit.lab.test:80:<INGRESS_IP> http://countvisit.lab.test/` ;
* ou ajoutez la ligne `<INGRESS_IP> countvisit.lab.test apps.lab.test` à votre fichier `hosts`
  (`/etc/hosts` sous Linux/Mac, `C:\Windows\System32\drivers\etc\hosts` sous Windows) et ouvrez la
  page dans le navigateur.

Que répond `curl http://<INGRESS_IP>/`, sans nom d'hôte ?

<details><summary>Correction</summary>

```bash
curl --resolve countvisit.lab.test:80:$INGRESS_IP http://countvisit.lab.test/ | head
curl -i http://$INGRESS_IP/            # toujours 404
```

Sans en-tête `Host` correspondant, le contrôleur ne trouve aucune règle : le **nom d'hôte** fait
partie de la règle. En production, on crée un enregistrement DNS de type A vers l'IP du contrôleur.

</details>

---

## Partie 3 : Routage par chemin et réécriture

Plusieurs applications peuvent partager un même nom d'hôte, distinguées par le chemin.

**3.1 - Un second site**

Déployez un Deployment `static-site` (image `public.ecr.aws/wizetraining/nginx:latest`, 1 réplica,
port 80) et son Service `ClusterIP` sur le port 80, avec les commandes impératives
`create deployment` et `expose`.

<details><summary>Correction</summary>

```bash
kubectl create deployment static-site --image=public.ecr.aws/wizetraining/nginx:latest --port=80
kubectl expose deployment static-site --port=80
```

</details>

**3.2 - L'Ingress par chemin**

Créez `static-site-ingress.yaml` : un Ingress `static-site` pour l'hôte `apps.lab.test`, dont le
chemin `/static` (type `Prefix`) mène au Service `static-site`, port 80. Testez
`http://apps.lab.test/static`.

<details><summary>Correction</summary>

```yaml
# static-site-ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: static-site
spec:
  ingressClassName: nginx
  rules:
  - host: apps.lab.test
    http:
      paths:
      - path: /static
        pathType: Prefix
        backend:
          service:
            name: static-site
            port:
              number: 80
```

```bash
kubectl apply -f static-site-ingress.yaml
curl -i --resolve apps.lab.test:80:$INGRESS_IP http://apps.lab.test/static
# HTTP/1.1 404 Not Found
```

</details>

**3.3 - 🩺 Un 404 qui ne vient pas du contrôleur**

La requête renvoie un 404. Est-ce le contrôleur ou l'application qui répond ? Regardez les logs du
Pod `static-site` : quel chemin reçoit-il ? Corrigez avec l'annotation
`nginx.ingress.kubernetes.io/rewrite-target: /`.

<details><summary>Correction</summary>

```bash
kubectl logs deploy/static-site | tail -3
# "GET /static HTTP/1.1" 404 ...
```

Cette fois, le 404 vient de **l'application** : le contrôleur a bien trouvé la règle et transmis la
requête, mais nginx reçoit `/static`, un chemin qu'il ne connaît pas. L'annotation remplace le
chemin par `/` avant de transmettre :

```yaml
metadata:
  name: static-site
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
```

```bash
kubectl apply -f static-site-ingress.yaml
curl --resolve apps.lab.test:80:$INGRESS_IP http://apps.lab.test/static | head -4
```

Pour conserver la suite du chemin (`/static/css/a.css` → `/css/a.css`), on utilise des groupes de
capture (`path: /static(/|$)(.*)` et `rewrite-target: /$2`), cf. documentation.

⚠️ Les annotations `nginx.ingress.kubernetes.io/*` sont **propres au contrôleur NGINX** : elles
seraient ignorées par un autre contrôleur. C'est l'une des limites que la Gateway API corrige.

⏱️ **Réflexe examen** - deux 404 n'ont pas la même cause : un 404 **sans** trace dans les logs de
l'application vient du contrôleur (aucune règle ne correspond : hôte ou chemin) ; un 404 **présent**
dans ses logs vient de l'application (chemin mal réécrit).

</details>

---

## Partie 4 : HTTPS avec un certificat auto-signé

**4.1 - Le certificat**

Générez avec `openssl req -x509` un certificat auto-signé pour `countvisit.lab.test` : clé `tls.key`,
certificat `tls.crt`, valable 365 jours, avec `countvisit.lab.test` en *Subject Alternative Name*.

<details><summary>Correction</summary>

```bash
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout tls.key -out tls.crt -subj "/CN=countvisit.lab.test" \
  -addext "subjectAltName=DNS:countvisit.lab.test"
```

</details>

**4.2 - Le Secret TLS**

Créez un Secret de type `tls` nommé `countvisit-tls` à partir de ces deux fichiers. Quelles clés
contient-il ?

<details><summary>Correction</summary>

```bash
kubectl create secret tls countvisit-tls --cert=tls.crt --key=tls.key
kubectl describe secret countvisit-tls      # Type: kubernetes.io/tls ; clés tls.crt et tls.key
```

🔎 **Piège CKA** - un Secret TLS a **obligatoirement** les clés `tls.crt` et `tls.key`, et il doit
être dans le **même namespace** que l'Ingress.

</details>

**4.3 - Activer TLS**

Modifiez l'Ingress `webapp` pour activer TLS sur cet hôte avec ce Secret. Testez en HTTPS
(`curl -k`, ou le navigateur en acceptant l'alerte). Que répond maintenant l'accès en HTTP ?
Observez le certificat présenté (`curl -vk`).

<details><summary>Correction</summary>

```yaml
# webapp-ingress.yaml : ajouter sous spec
  tls:
  - hosts:
    - countvisit.lab.test
    secretName: countvisit-tls
```

```bash
kubectl apply -f webapp-ingress.yaml
curl -k --resolve countvisit.lab.test:443:$INGRESS_IP https://countvisit.lab.test/ | head -5
curl -i --resolve countvisit.lab.test:80:$INGRESS_IP http://countvisit.lab.test/ | head -3
# HTTP/1.1 308 Permanent Redirect → redirection vers https
curl -vk --resolve countvisit.lab.test:443:$INGRESS_IP https://countvisit.lab.test/ 2>&1 | grep -E "subject|issuer"
```

Le navigateur affiche une alerte : le certificat est auto-signé (émetteur = sujet). Le TLS est
**terminé** au contrôleur : le trafic repart en clair vers les Pods, à l'intérieur du cluster. En
production, on automatise l'émission de certificats de confiance avec **cert-manager**
(Let's Encrypt par exemple).

```bash
rm -f tls.key tls.crt         # ne jamais laisser une clé privée dans un dossier de travail
```

</details>

---

## Partie 5 : Le successeur - Gateway API

> Compétence CKA explicite : *use the Gateway API to manage ingress traffic*.

Vous venez de constater deux limites de l'Ingress : la réécriture d'URL passe par une **annotation
propre à NGINX**, et un seul objet mélange la configuration du point d'entrée et les règles de
chaque application. La **Gateway API** répartit ces responsabilités sur trois ressources :

| Ressource | Qui la gère | Rôle | Équivalent Ingress |
| --- | --- | --- | --- |
| **GatewayClass** | le fournisseur d'infrastructure | le type de point d'entrée disponible | `IngressClass` |
| **Gateway** | l'équipe plateforme | un point d'entrée concret : ports, protocoles, certificats, namespaces autorisés | le Service du contrôleur |
| **HTTPRoute** | l'équipe applicative | les règles de routage d'une application | l'`Ingress` |

Vous allez refaire avec la Gateway API ce que vous venez de faire avec l'Ingress, et comparer.

**5.1 - L'implémentation**

Comme l'Ingress, la Gateway API n'est qu'une API : il faut un contrôleur pour la mettre en œuvre.
Vérifiez que les CRD de la Gateway API sont installées et qu'une `GatewayClass` est disponible.
Notez son nom.

<details><summary>Correction</summary>

```bash
kubectl get crd | grep gateway.networking.k8s.io
kubectl get gatewayclass            # NAME : nginx   ACCEPTED : True
```

La Gateway API n'est **pas** livrée avec Kubernetes : ce sont des CRD plus une implémentation
(NGINX Gateway Fabric, Cilium, Istio, Envoy Gateway, Traefik...).

</details>

<details><summary>Si la liste est vide : installer NGINX Gateway Fabric (avec le formateur)</summary>

```bash
# 1. Les CRD de la Gateway API (canal standard). Adaptez le tag à la version courante de NGF.
kubectl kustomize "https://github.com/nginx/nginx-gateway-fabric/config/crd/gateway-api/standard?ref=v2.6.7" \
  | kubectl apply -f -

# 2. Le contrôleur
helm install ngf oci://ghcr.io/nginx/charts/nginx-gateway-fabric \
  --create-namespace -n nginx-gateway --wait

kubectl get pods -n nginx-gateway
kubectl get gatewayclass
```

</details>

**5.2 - Le Gateway**

Écrivez `countvisit-gateway.yaml` : un Gateway `countvisit-gw` dans le namespace `countvisit`, qui
utilise la GatewayClass relevée en 5.1, avec un écouteur (`listener`) nommé `http`, protocole
`HTTP`, port `80`, n'acceptant que les routes de **son propre namespace**. Appliquez-le : quelle
adresse a-t-il reçue ? Est-ce la même que celle de l'Ingress Controller ?

<details><summary>Correction</summary>

```yaml
# countvisit-gateway.yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: countvisit-gw
  namespace: countvisit
spec:
  gatewayClassName: nginx
  listeners:
  - name: http
    protocol: HTTP
    port: 80
    allowedRoutes:
      namespaces:
        from: Same           # Same | All | Selector
```

```bash
kubectl apply -f countvisit-gateway.yaml
kubectl get gateway countvisit-gw          # ADDRESS, PROGRAMMED : True
GW_IP=$(kubectl get gateway countvisit-gw -o jsonpath='{.status.addresses[0].value}')
echo $GW_IP
kubectl get svc -n countvisit              # un Service LoadBalancer créé pour ce Gateway
```

C'est une adresse **différente** : NGINX Gateway Fabric crée un point d'entrée (et un Service
`LoadBalancer`) **par Gateway**. Avec l'Ingress, toutes les règles partageaient un contrôleur unique.

</details>

**5.3 - La route de l'application**

Écrivez `webapp-route.yaml` : un HTTPRoute `webapp-route` rattaché au Gateway `countvisit-gw`, pour
le nom d'hôte `countvisit-gw.lab.test`, qui envoie le chemin `/` (type `PathPrefix`) vers le
Service `webapp`, port 80. Testez avec `curl --resolve`.

<details><summary>Correction</summary>

```yaml
# webapp-route.yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: webapp-route
  namespace: countvisit
spec:
  parentRefs:                  # VERS LE HAUT : à quel Gateway je m'attache
  - name: countvisit-gw
  hostnames:
  - countvisit-gw.lab.test
  rules:
  - matches:
    - path:
        type: PathPrefix
        value: /
    backendRefs:               # VERS LE BAS : vers quel Service j'envoie
    - name: webapp
      port: 80
```

```bash
kubectl apply -f webapp-route.yaml
kubectl get httproute
curl --resolve countvisit-gw.lab.test:80:$GW_IP http://countvisit-gw.lab.test/ | head -5
```

🔎 **Piège CKA** - `parentRefs` pointe vers le **Gateway**, `backendRefs` vers le **Service**. La
direction de ces deux références est la confusion la plus fréquente.

</details>

**5.4 - La réécriture, sans annotation**

Écrivez `static-route.yaml` : un HTTPRoute `static-route` rattaché au même Gateway, pour l'hôte
`apps-gw.lab.test`, qui envoie `/static` vers le Service `static-site`, port 80, en **remplaçant le
préfixe `/static` par `/`** (filtre `URLRewrite`, type `ReplacePrefixMatch`). Comparez avec
l'Ingress `static-site` de la Partie 3.

<details><summary>Correction</summary>

```yaml
# static-route.yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: static-route
  namespace: countvisit
spec:
  parentRefs:
  - name: countvisit-gw
  hostnames:
  - apps-gw.lab.test
  rules:
  - matches:
    - path:
        type: PathPrefix
        value: /static
    filters:
    - type: URLRewrite
      urlRewrite:
        path:
          type: ReplacePrefixMatch
          replacePrefixMatch: /
    backendRefs:
    - name: static-site
      port: 80
```

```bash
kubectl apply -f static-route.yaml
curl --resolve apps-gw.lab.test:80:$GW_IP http://apps-gw.lab.test/static | head -4
```

La réécriture est un **filtre standard** de l'API, et non une annotation propre au contrôleur : le
même YAML fonctionnerait avec Cilium, Istio ou Envoy Gateway. Autres filtres standard :
`RequestHeaderModifier`, `RequestRedirect` (HTTP vers HTTPS par exemple), `RequestMirror`, et la
répartition pondérée entre plusieurs `backendRefs` (`weight: 90` / `weight: 10`) pour un
déploiement canari.

</details>

**5.5 - 🩺 Une route qui n'est rattachée à rien**

Créez une copie de `webapp-route.yaml` nommée `route-orpheline`, pour l'hôte `orphelin-gw.lab.test`,
mais avec `parentRefs` pointant vers `countvisit-gateway` (un Gateway qui n'existe pas). Puis créez
une seconde copie `route-voisine`, correcte, mais dans le namespace `default`. Que montrent
`kubectl get httproute -A` et le **statut** de chaque route ?

<details><summary>Correction</summary>

```bash
kubectl describe httproute route-orpheline -n countvisit | sed -n '/Status/,$p'
# Status : aucun parent → la route n'est rattachée à aucun Gateway

kubectl describe httproute route-voisine -n default | sed -n '/Status/,$p'
# Accepted : False   Reason : NotAllowedByListeners
```

Comme l'Ingress sans `ingressClassName`, une route mal rattachée est **acceptée par l'API** et ne
fait rien. La différence : la Gateway API l'écrit dans le **statut** de l'objet. Le second cas
montre que l'équipe plateforme contrôle, avec `allowedRoutes`, quels namespaces peuvent publier
sur son Gateway.

⏱️ **Réflexe examen** - une HTTPRoute qui ne répond pas : `kubectl describe httproute`, section
`Status.Parents`, conditions `Accepted` et `ResolvedRefs`.

🧹 Le Gateway consomme une IP de MetalLB : supprimez les objets de cette partie.

```bash
kubectl delete httproute route-orpheline webapp-route static-route -n countvisit
kubectl delete httproute route-voisine -n default
kubectl delete gateway countvisit-gw -n countvisit
```

</details>

---

## Partie 6 : 🩺 Diagnostic - les pannes d'un Ingress

**6.1 - Un Ingress sans adresse**

Créez un Ingress `orphelin` identique à `webapp` mais pour l'hôte `orphelin.lab.test`, **sans**
le champ `ingressClassName`. Que montre la colonne `ADDRESS` après une minute ? Pourquoi ?

<details><summary>Correction</summary>

```bash
kubectl create ingress orphelin --rule="orphelin.lab.test/*=webapp:80"
kubectl get ingress orphelin          # ADDRESS reste vide
kubectl get ingressclass -o yaml | grep is-default-class
```

Aucun contrôleur ne prend en charge cette règle : sans `ingressClassName`, elle n'est traitée que
s'il existe une IngressClass marquée par défaut (annotation
`ingressclass.kubernetes.io/is-default-class: "true"`). L'objet est accepté par l'API, mais il ne
fait rien, et rien ne le signale.

```bash
kubectl delete ingress orphelin
```

🔎 **Piège CKA** - un Ingress sans `ADDRESS` = vérifier `ingressClassName`. L'ancienne annotation
`kubernetes.io/ingress.class` est dépréciée.

</details>

**6.2 - Un 503**

Passez le Deployment `webapp` à **0 réplica**, puis interrogez `https://countvisit.lab.test/`. Quel
code HTTP obtenez-vous ? Pourquoi est-ce différent d'un 404 ? Restaurez 3 réplicas.

<details><summary>Correction</summary>

```bash
kubectl scale deployment webapp --replicas=0
curl -k -i --resolve countvisit.lab.test:443:$INGRESS_IP https://countvisit.lab.test/ | head -1
# HTTP/2 503
kubectl get endpoints webapp          # <none>
kubectl scale deployment webapp --replicas=3
```

| Code | Signification côté Ingress | Où chercher |
| --- | --- | --- |
| **404** (pas de log applicatif) | aucune règle ne correspond (hôte, chemin) | `kubectl get ingress`, en-tête `Host` |
| **404** (log applicatif) | la règle marche, l'application ne connaît pas le chemin | réécriture d'URL |
| **503** | la règle marche, mais le Service n'a **aucun endpoint** | `kubectl get endpoints`, Pods `Ready` (Lab 09) |
| **502** | le backend répond mal ou pas sur le port annoncé | `targetPort`, logs de l'application |

```bash
# Les logs du contrôleur montrent chaque requête et sa destination
kubectl logs -n ingress-nginx deploy/ingress-nginx-controller --tail=10
```

</details>

---

## ✅ État attendu en fin de lab

`https://countvisit.lab.test` affiche Countvisit via l'Ingress ; `http://apps.lab.test/static`
affiche la page nginx ; le Service `webapp` est en `ClusterIP` et le Deployment à 3 réplicas.
Conservez `webapp-ingress.yaml`.

---

## Points clés CKA

* Un Ingress est une **règle** : sans contrôleur, il ne fait rien. Sans `ingressClassName`, la
  colonne `ADDRESS` reste vide.
* `backend.service.port` désigne le port du **Service**, pas du conteneur.
* `pathType` est obligatoire ; `Prefix` raisonne par segments d'URL.
* Secret TLS : clés `tls.crt` / `tls.key`, dans le namespace de l'Ingress.
* 404 = pas de règle (ou chemin mal réécrit), 503 = pas d'endpoint derrière le Service.
* Les annotations sont propres au contrôleur ; la **Gateway API** les remplace par des filtres
  standard (`URLRewrite`, `RequestRedirect`, poids...).
* Gateway API : `GatewayClass` → `Gateway` (écouteurs, `allowedRoutes`) → `HTTPRoute`
  (`parentRefs` vers le Gateway, `backendRefs` vers le Service). Diagnostic : le **statut** de la route.
