# LAB 06 - Services, découverte de services et CoreDNS

> **Cluster : `cluster-app`** | **Durée : ~55 min**
> **Domaines CKA :** Services & Networking (20 %) - *use ClusterIP, NodePort and LoadBalancer service types and endpoints*,
> *understand and use CoreDNS* · Troubleshooting (30 %) - *troubleshoot services and networking*
> **Prérequis :** Lab 05 terminé (Deployment `webapp`, v1, 3 réplicas, namespace `countvisit` par défaut).
> Vous travaillez dans `~/labs/countvisit`.

Les Pods sont éphémères : leur IP change à chaque recréation, et un rolling update les remplace
tous. Un **Service** fournit une IP et un **nom DNS stables** devant un ensemble de Pods choisis par
**selector de labels**, et répartit le trafic entre eux. Le nom DNS, lui, est servi par **CoreDNS**.

## Objectifs

1. Comprendre pourquoi les Pods ont besoin d'un Service (IP stable, répartition, DNS).
2. Utiliser les types `ClusterIP`, `NodePort` et `LoadBalancer`.
3. Relier Countvisit à **PostgreSQL** grâce au DNS interne.
4. Comprendre et configurer **CoreDNS**.
5. Diagnostiquer un Service sans endpoints, un mauvais port, et une panne DNS.

**Documentation utile :** [Services](https://kubernetes.io/docs/concepts/services-networking/service/) · [DNS pour Services et Pods](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/) · [Personnaliser le DNS](https://kubernetes.io/docs/tasks/administer-cluster/dns-custom-nameservers/) · [Débugger la résolution DNS](https://kubernetes.io/docs/tasks/administer-cluster/dns-debugging-resolution/) · [Débugger un Service](https://kubernetes.io/docs/tasks/debug/debug-application/debug-service/)

---

## Partie 1 : Service ClusterIP

**1.1 - Le problème**

Relevez les IP de vos Pods `webapp`. Supprimez-en un : le Pod recréé a-t-il la même IP ?

<details><summary>Correction</summary>

```bash
kubectl get pods -o wide
kubectl delete pod <un-pod>
kubectl get pods -o wide          # le nouveau Pod a une nouvelle IP
```

Aucun client ne peut donc se fier à l'IP d'un Pod.

</details>

**1.2 - Créer le Service**

Écrivez `webapp-service.yaml` : un Service `webapp` de type `ClusterIP`, qui expose le port **80**
et redirige vers le port **5000** des Pods portant le label `app=webapp`. Appliquez-le.

<details><summary>Correction</summary>

```yaml
# webapp-service.yaml
apiVersion: v1
kind: Service
metadata:
  name: webapp
spec:
  type: ClusterIP           # valeur par défaut
  selector:
    app: webapp             # les Pods ciblés
  ports:
  - port: 80                # port du SERVICE
    targetPort: 5000        # port du CONTENEUR
```

```bash
kubectl apply -f webapp-service.yaml
kubectl get service webapp
```

Équivalent impératif : `kubectl expose deployment webapp --port=80 --target-port=5000`.

</details>

**1.3 - Les endpoints**

Quels sont les *endpoints* du Service ? Supprimez un Pod puis réaffichez-les : que constatez-vous ?

<details><summary>Correction</summary>

```bash
kubectl describe service webapp | grep Endpoints        # 3 adresses IP:5000
kubectl get endpointslices -l kubernetes.io/service-name=webapp

kubectl delete pod <un-pod>
kubectl get endpointslices -l kubernetes.io/service-name=webapp   # liste mise à jour
```

La chaîne complète est :

```text
Service --selector--> Pods Ready --> EndpointSlice (liste IP:port) --> règles réseau sur chaque nœud
```

Le Service suit automatiquement les Pods qui correspondent à son selector **et qui sont `Ready`**.
L'**EndpointSlice** est l'objet moderne ; l'ancien objet `Endpoints` reste lisible
(`kubectl get endpoints webapp`).

</details>

**1.4 - Joindre le Service depuis le cluster**

Depuis un Pod temporaire (image busybox ECR, commande `wget -qO-`), interrogez le Service sous les
noms `webapp`, `webapp.countvisit` et `webapp.countvisit.svc.cluster.local`. Recommencez depuis le
namespace `default` : lesquels fonctionnent encore ?

<details><summary>Correction</summary>

```bash
# Depuis countvisit
kubectl run tmp --rm -it --restart=Never --image=public.ecr.aws/wizetraining/busybox:latest \
  -- wget -qO- http://webapp | head -5

# Depuis default
kubectl run tmp --rm -it --restart=Never -n default --image=public.ecr.aws/wizetraining/busybox:latest \
  -- wget -qO- http://webapp.countvisit | head -5
```

Dans le même namespace, `webapp` suffit. Depuis un autre namespace, il faut au minimum
`webapp.countvisit`. Vous comprendrez pourquoi en Partie 4.

⏱️ **Réflexe examen** - `kubectl run tmp --rm -it --restart=Never --image=... -- <commande>` crée
un Pod jetable, exécute la commande et le supprime. C'est l'outil de test réseau le plus rapide.

</details>

---

## Partie 2 : NodePort et LoadBalancer

`ClusterIP` n'est joignable que depuis l'intérieur du cluster. Pour y accéder depuis votre poste :

* **NodePort** : ouvre un même port (plage 30000-32767) sur **tous** les nœuds ;
* **LoadBalancer** : demande une IP externe à l'infrastructure. Sur un cloud, c'est un
  équilibreur managé ; sur votre cluster, c'est **MetalLB** qui l'attribue.

**2.1 - NodePort**

Passez le Service `webapp` en `NodePort` (modifiez le YAML et ré-appliquez). Quel port a été
alloué ? Ouvrez l'application sur `http://<IP-d'un-worker>:<nodePort>`, puis avec l'IP d'un autre
worker.

<details><summary>Correction</summary>

```bash
# type: NodePort dans webapp-service.yaml
kubectl apply -f webapp-service.yaml
kubectl get service webapp            # PORT(S) : 80:3xxxx/TCP
kubectl get nodes -o wide             # IP des workers : 192.168.56.11 à .13
```

`http://192.168.56.11:3xxxx` et `http://192.168.56.12:3xxxx` affichent la même application : le
port est ouvert sur **chaque** nœud, même sur ceux qui n'hébergent aucun Pod `webapp`.

🔎 **Piège CKA** - trois ports à ne pas confondre :
`nodePort` (sur le nœud, 30000-32767) → `port` (sur le Service) → `targetPort` (dans le conteneur).
Pour fixer le `nodePort` vous-même, il faut l'écrire dans le YAML : `kubectl expose` ne le permet pas.

</details>

**2.2 - LoadBalancer**

Passez le Service en `LoadBalancer`. Que contient la colonne `EXTERNAL-IP` ? Ouvrez
l'application sur cette IP, port 80. Rafraîchissez plusieurs fois la page : que change le nom du
conteneur affiché ?

<details><summary>Correction</summary>

```bash
# type: LoadBalancer dans webapp-service.yaml
kubectl apply -f webapp-service.yaml
kubectl get service webapp -w         # EXTERNAL-IP passe de <pending> à une IP MetalLB
```

Un Service `LoadBalancer` **inclut** un NodePort, qui inclut lui-même une ClusterIP : chaque type
ajoute une couche au précédent. Le nom du conteneur varie d'un rafraîchissement à l'autre : les
requêtes sont réparties entre les 3 Pods.

La page affiche toujours « Echec de connexion à la base de données » : il manque PostgreSQL.

</details>

> Laissez le Service en `LoadBalancer` (ou `NodePort` si l'IP externe reste `<pending>`) : vous en
> aurez besoin pour voir l'application jusqu'au Lab 10.

---

## Partie 3 : PostgreSQL et découverte de services

L'application cherche par défaut un serveur nommé **`postgres`** sur le port 5432, avec
l'utilisateur `postgres` et le mot de passe `postgres` (variables `PG_*`, voir la fiche du Lab 05).

**3.1 - La base de données**

Créez `postgres-deployment.yaml` : un Deployment `postgres`, 1 réplica, image
`public.ecr.aws/wizetraining/postgres:16-alpine`, label `app: postgres`, port 5432.
L'image PostgreSQL **refuse de démarrer** sans la variable d'environnement `POSTGRES_PASSWORD` :
donnez-lui la valeur attendue par l'application. Appliquez, puis vérifiez dans les logs que la
base est prête.

<details><summary>Correction</summary>

```yaml
# postgres-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: postgres
  labels:
    app: postgres
spec:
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
        - name: POSTGRES_PASSWORD
          value: postgres
```

```bash
kubectl apply -f postgres-deployment.yaml
kubectl logs deploy/postgres | tail -3      # "database system is ready to accept connections"
```

</details>

**3.2 - Le Service de la base**

Créez `postgres-service.yaml`. Quel **nom** et quel **type** de Service faut-il pour que
l'application trouve sa base sans aucune configuration ? Pourquoi ce type ?

<details><summary>Correction</summary>

```yaml
# postgres-service.yaml
apiVersion: v1
kind: Service
metadata:
  name: postgres          # c'est ce nom que l'application résout (PG_HOST par défaut)
spec:
  type: ClusterIP         # seule l'application doit joindre la base : aucune exposition externe
  selector:
    app: postgres
  ports:
  - port: 5432
    targetPort: 5432
```

```bash
kubectl apply -f postgres-service.yaml
```

🔎 **Piège CKA** - le **nom** d'un Service est une donnée fonctionnelle : c'est le nom DNS que les
clients résolvent. Un Service mal nommé donne une application qui ne se connecte pas, sans
**aucune** erreur côté Kubernetes.

</details>

**3.3 - Constater la découverte**

Rechargez la page de l'application plusieurs fois. Consultez les logs d'un Pod `webapp`. Depuis un
Pod `webapp`, quelle IP est résolue pour `postgres` ? Comparez-la à la ClusterIP du Service.

<details><summary>Correction</summary>

La page affiche « Connecté à la base de données » et le compteur s'incrémente.

```bash
kubectl logs deploy/webapp | tail -3                      # "Connexion réussie ! Visiteur n°..."
kubectl exec deploy/webapp -- python -c "import socket; print(socket.gethostbyname('postgres'))"
kubectl get service postgres                              # même IP : la ClusterIP
```

Le nom `postgres` est résolu en **ClusterIP du Service**, et non en IP du Pod : si le Pod
PostgreSQL est recréé, l'application n'a rien à changer.

</details>

**3.4 - Les limites**

Supprimez le Pod PostgreSQL, attendez qu'il soit recréé, rechargez la page. **Que devient le
compteur ? Pourquoi ?**

<details><summary>Correction</summary>

```bash
kubectl delete pod -l app=postgres
kubectl get pods -w
```

Le compteur **repart à 1** : le système de fichiers d'un conteneur est éphémère et les données
disparaissent avec lui. C'est le point de départ du Lab 08 (stockage persistant). Inutile de
redémarrer l'application : elle se reconnecte à chaque chargement de page.

</details>

---

## Partie 4 : CoreDNS

Compétence CKA explicite : *understand and use CoreDNS*. C'est CoreDNS, déployé dans
`kube-system`, qui a résolu `postgres` à la Partie 3.

**4.1 - Le format des noms**

Depuis un Pod jetable busybox du namespace `countvisit`, résolvez le Service `postgres` avec la
commande `nslookup`, sous ses quatre formes : `postgres`, `postgres.countvisit`,
`postgres.countvisit.svc` et `postgres.countvisit.svc.cluster.local`. Recommencez avec le nom
court `postgres` depuis le namespace `default`.

<details><summary>Correction</summary>

```bash
kubectl run dnstest --rm -it --restart=Never --image=public.ecr.aws/wizetraining/busybox:latest -- sh

# Dans le Pod :
nslookup postgres
nslookup postgres.countvisit
nslookup postgres.countvisit.svc
nslookup postgres.countvisit.svc.cluster.local
exit

kubectl run dnstest --rm -it --restart=Never -n default --image=public.ecr.aws/wizetraining/busybox:latest \
  -- nslookup postgres          # NXDOMAIN : il n'y a pas de Service postgres dans default
```

Le format complet :

```text
<service>.<namespace>.svc.cluster.local
   │          │         │       └ domaine du cluster
   │          │         └ type d'objet
   │          └ namespace
   └ nom du Service
```

🔎 **Piège CKA** - depuis `default`, le nom court `postgres` cherche `postgres.default`, **pas**
`postgres.countvisit`. Un nom court ne traverse pas les namespaces.

</details>

**4.2 - Comment un Pod sait-il tout cela ?**

Affichez le contenu du fichier `/etc/resolv.conf` d'un Pod jetable. Retrouvez à quoi correspond
l'adresse `nameserver` (indice : un Service du namespace `kube-system`).

<details><summary>Correction</summary>

```bash
kubectl run dnstest --rm -it --restart=Never --image=public.ecr.aws/wizetraining/busybox:latest \
  -- cat /etc/resolv.conf
```

```text
search countvisit.svc.cluster.local svc.cluster.local cluster.local
nameserver 172.17.0.10
options ndots:5
```

```bash
kubectl get service -n kube-system kube-dns       # CLUSTER-IP : 172.17.0.10
# Le cluster APP a été installé avec la plage de Services 172.17.0.0/18 (option --service-cidr) :
# kubeadm réserve la 10e adresse de cette plage au DNS. Sur un cluster par défaut, ce serait 10.96.0.10.
kubectl get pods -n kube-system -l k8s-app=kube-dns
```

* `nameserver` : la ClusterIP du Service `kube-dns` (nom historique, qui pointe vers CoreDNS) ;
* `search` : les suffixes essayés automatiquement. C'est ce qui fait marcher `postgres` tout court,
  et ce qui explique que le premier suffixe soit **le namespace du Pod** ;
* `ndots:5` : tout nom de moins de 5 points est d'abord essayé avec chaque suffixe de `search`.
  Pratique en interne, mais un nom externe comme `www.google.com` génère jusqu'à 4 requêtes
  inutiles avant d'être résolu.

C'est le **kubelet** qui écrit ce fichier dans chaque Pod, à partir de sa propre configuration
(`clusterDNS` et `clusterDomain` dans `/var/lib/kubelet/config.yaml`).

</details>

**4.3 - La configuration de CoreDNS**

Trouvez où est stockée la configuration de CoreDNS et affichez-la. Quel bloc résout les noms du
cluster ? Vers où partent les requêtes pour les noms externes ?

<details><summary>Correction</summary>

```bash
kubectl get deployment coredns -n kube-system
kubectl get configmap coredns -n kube-system -o yaml
```

```text
.:53 {
    errors
    health { lameduck 5s }
    ready
    kubernetes cluster.local in-addr.arpa ip6.arpa {
       pods insecure
       fallthrough in-addr.arpa ip6.arpa
       ttl 30
    }
    prometheus :9153
    forward . /etc/resolv.conf { max_concurrent 1000 }
    cache 30
    loop
    reload
    loadbalance
}
```

| Plugin | Rôle |
| --- | --- |
| `kubernetes` | résout les Services et Pods du domaine `cluster.local` |
| `forward . /etc/resolv.conf` | tout le reste part vers les résolveurs DNS **du nœud** |
| `cache 30` | met les réponses en cache 30 secondes |
| `reload` | recharge la ConfigMap modifiée, sans redémarrage (en une à deux minutes) |
| `errors`, `health`, `ready` | journalisation des erreurs et sondes |

</details>

**4.4 - Modifier CoreDNS**

1. Sauvegardez la configuration actuelle dans `~/labs/coredns-backup.yaml`.
2. Modifiez-la pour que les requêtes **externes** des Pods soient transmises à `8.8.8.8` et
   `1.1.1.1` au lieu des résolveurs du nœud.
3. Faites prendre en compte la modification immédiatement.
4. Vérifiez qu'un nom externe (`google.com`) **et** un nom interne (`postgres`) se résolvent
   toujours.

<details><summary>Correction</summary>

```bash
kubectl get configmap coredns -n kube-system -o yaml > ~/labs/coredns-backup.yaml
kubectl edit configmap coredns -n kube-system
```

Remplacez la ligne :

```text
    forward . /etc/resolv.conf { max_concurrent 1000 }
```

par :

```text
    forward . 8.8.8.8 1.1.1.1 { max_concurrent 1000 }
```

```bash
kubectl rollout restart deployment coredns -n kube-system
kubectl rollout status deployment coredns -n kube-system

kubectl run dnstest --rm -it --restart=Never --image=public.ecr.aws/wizetraining/busybox:latest \
  -- sh -c "nslookup google.com; nslookup postgres"
```

C'est la solution au problème classique « un `apt update` ne fonctionne pas dans mon conteneur » :
ce n'est pas l'image qui est en cause, mais la résolution des noms externes.

Remettez la configuration d'origine :

```bash
kubectl apply -f ~/labs/coredns-backup.yaml
kubectl rollout restart deployment coredns -n kube-system
```

⏱️ **Réflexe examen** - avant de modifier un objet de `kube-system`, sauvegardez-le avec
`-o yaml > fichier`. En cas d'erreur, vous pouvez revenir en arrière en une commande.

</details>

---

## Partie 5 : 🩺 Diagnostic - Services et DNS

**5.1 - Un Service sans endpoints**

C'est l'une des pannes les plus courantes. Créez le Service suivant, puis tentez de le joindre
depuis un Pod jetable comme en Partie 1.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: webapp-broken
spec:
  selector:
    app: web-app
  ports:
  - port: 80
    targetPort: 5000
```

Pourquoi la requête échoue-t-elle ? Quelle commande le montre immédiatement ? Corrigez.

<details><summary>Correction</summary>

```bash
kubectl apply -f webapp-broken.yaml
kubectl describe service webapp-broken | grep Endpoints    # Endpoints: <none>
kubectl get pods --show-labels                             # les Pods portent app=webapp
```

Le selector `app=web-app` ne correspond à aucun Pod : le Service n'a aucune cible.

```bash
kubectl patch service webapp-broken -p '{"spec":{"selector":{"app":"webapp"}}}'
kubectl get endpoints webapp-broken                        # 3 adresses
```

</details>

**5.2 - Des endpoints, mais pas de réponse**

Modifiez le `targetPort` de `webapp-broken` en `8080` et testez de nouveau. Les endpoints sont-ils
toujours présents ? Isolez la couche fautive en testant successivement : l'IP d'un Pod sur le port
5000, la ClusterIP du Service, puis le nom du Service.

<details><summary>Correction</summary>

```bash
kubectl patch service webapp-broken -p '{"spec":{"ports":[{"port":80,"targetPort":8080}]}}'
kubectl get endpoints webapp-broken          # présents, mais sur le port 8080

POD_IP=$(kubectl get pod -l app=webapp -o jsonpath='{.items[0].status.podIP}')
SVC_IP=$(kubectl get service webapp-broken -o jsonpath='{.spec.clusterIP}')

kubectl run tmp --rm -it --restart=Never --image=public.ecr.aws/wizetraining/busybox:latest \
  -- sh -c "wget -qO- -T 3 $POD_IP:5000 | head -3; echo ---; wget -qO- -T 3 $SVC_IP:80; echo ---; wget -qO- -T 3 webapp-broken"
```

L'IP du Pod répond, la ClusterIP non : le problème est entre le Service et le conteneur, c'est-à-dire
le `targetPort`.

| Ce qui marche | Ce qui échoue | Conclusion |
| --- | --- | --- |
| rien, même l'IP du Pod | tout | l'application n'écoute pas, ou pas sur ce port |
| l'IP du Pod | la ClusterIP | selector, `targetPort`, Pods non `Ready`, ou NetworkPolicy |
| la ClusterIP | le nom DNS | CoreDNS, ou un nom incomplet (mauvais namespace) |
| tout en interne | depuis l'extérieur | NodePort, LoadBalancer, Ingress ou pare-feu |

```bash
kubectl delete service webapp-broken
```

⏱️ **Réflexe examen** - « le Service ne répond pas » : la **première** commande est
`kubectl get endpoints <service>`. Vide → selector ou Pods non `Ready`. Rempli → port ou application.

</details>

**5.3 - Une panne DNS**

Notez le nombre de réplicas actuel de CoreDNS, puis simulez sa panne en le passant à **0 réplica** :

```bash
kubectl get deployment coredns -n kube-system        # notez la valeur de READY (souvent 2)
kubectl scale deployment coredns -n kube-system --replicas=0
```

Rechargez la page Countvisit. Puis, **comme si vous ne connaissiez pas la cause**, menez le
diagnostic : que répond `nslookup postgres` depuis un Pod jetable ? Que montrent les Pods et les
endpoints du DNS ? Réparez.

<details><summary>Correction</summary>

La page affiche « Echec de connexion » : l'application ne résout plus `postgres`.

```bash
# 1. Symptôme
kubectl run dnstest --rm -it --restart=Never --image=public.ecr.aws/wizetraining/busybox:latest \
  -- nslookup postgres
# ;; connection timed out; no servers could be reached

# 2. CoreDNS tourne-t-il ?
kubectl get pods -n kube-system -l k8s-app=kube-dns         # aucun Pod

# 3. Le Service DNS a-t-il des endpoints ?
kubectl get endpoints kube-dns -n kube-system               # <none>

# 4. Réparation
kubectl scale deployment coredns -n kube-system --replicas=2
kubectl rollout status deployment coredns -n kube-system
```

**L'arbre de diagnostic DNS, dans l'ordre :**

```bash
kubectl get pods -n kube-system -l k8s-app=kube-dns          # 1. CoreDNS tourne-t-il ?
kubectl logs -n kube-system -l k8s-app=kube-dns --tail=20    # 2. Que disent ses logs ?
kubectl get endpoints kube-dns -n kube-system                # 3. Le Service DNS a-t-il des cibles ?
kubectl exec <pod> -- cat /etc/resolv.conf                   # 4. Le client pointe-t-il au bon endroit ?
kubectl run t --rm -it --restart=Never --image=public.ecr.aws/wizetraining/busybox:latest \
  -- nslookup kubernetes.default.svc.cluster.local            # 5. Résolution d'un nom de référence
kubectl get configmap coredns -n kube-system -o yaml         # 6. La configuration est-elle correcte ?
```

| Symptôme | Cause probable |
| --- | --- |
| rien ne résout, nulle part | CoreDNS à terre ou Service `kube-dns` sans endpoints |
| les noms internes résolvent, pas les externes | le `forward` de CoreDNS ou le DNS des nœuds |
| ça résout depuis certains Pods seulement | une NetworkPolicy bloque le port 53 |
| le nom court échoue, le nom complet marche | mauvais namespace |

</details>

---

## ✅ État attendu en fin de lab

* Service `webapp` en `LoadBalancer` (ou `NodePort`) ;
* Deployment `postgres` et Service `postgres` (ClusterIP) ;
* la page Countvisit affiche « Connecté à la base de données » et un compteur ;
* CoreDNS est revenu à son nombre de réplicas et à sa configuration d'origine ;
* vous avez constaté que le compteur ne survit pas à un redémarrage de PostgreSQL.

Fichiers dans `~/labs/countvisit` : `webapp-deployment.yaml`, `webapp-service.yaml`,
`postgres-deployment.yaml`, `postgres-service.yaml`.

---

## Points clés CKA

| Type | Portée | Usage |
| --- | --- | --- |
| `ClusterIP` | interne au cluster | communication entre composants (défaut) |
| `NodePort` | `<IP-nœud>:30000-32767` | accès de test, socle d'un équilibreur externe |
| `LoadBalancer` | IP externe | une IP par application - à réserver au point d'entrée (Ingress, Lab 10) |

* Un Service choisit ses Pods par **selector** et ne garde que les Pods **`Ready`**.
* `kubectl get endpoints <svc>` : la première commande de diagnostic d'un Service.
* `port` (Service) ≠ `targetPort` (conteneur) ≠ `nodePort` (nœud).
* `<service>.<namespace>.svc.cluster.local` : à savoir écrire de mémoire. Un nom court ne traverse
  pas les namespaces.
* CoreDNS se configure par la ConfigMap `coredns` de `kube-system`. Sauvegardez-la avant toute
  modification.
