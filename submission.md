# Description de la remise

### Nom complet: Sébastien Dubé
### NIP: 537 153 241
### Nom complet: Lamine Gueye
### NIP: 537 161 235
### Liste des codes et descriptions des fonctionnalités sélectionnées:
- (FA1) Sécuriser et encrypter les communications au travers de certificats SSL ==> 10%

FA1 : cert-manager + Issuer auto-signé (pas de vrai domaine en local), cert pour localhost dans submission/tls.yaml. Les 3 Ingress utilisent le cert, http redirige tout seul vers https (308).

- (FA32) Intégration de monitoring des ressources physiques (CPU, Mémoire, ...) ==> 5%
- (FA34) Visualisation ==> 10%

FA32 + FA34 : kube-prometheus-stack (Prometheus + Grafana + node-exporter + kube-state-metrics) installé avec Helm, config dans submission/monitoring/values.yaml. J'ai fait un dashboard Grafana "Sentence Analyzer" (submission/monitoring-dashboard.yaml) : pods prêts, CPU, mémoire, mémoire vs limite, redémarrages, réseau par pod. Les dashboards de base du chart sont là aussi (Kubernetes / Compute Resources / ...).

- (FA41) Intégration d'un système de Continuous Delivery (ArgoCD) ==> 15%

FA41 : Argo CD surveille submission/ sur mon repo GitHub public (https://github.com/DubeSebastien90/glo-4008-tp2, branche main) et applique tout seul ce qui est poussé. Sync auto avec prune (enlevé du repo -> enlevé du cluster) et selfHeal (changement à la main dans le cluster -> remis comme dans Git). Application dans submission/argocd/application.yaml. Testé : kubectl scale logic-api à 1, Argo le remet à 2 en quelques secondes.

### Directives nécessaires à la correction

> **IMPORTANT : tester avec `https://localhost/...` et non `127.0.0.1`.** Les Ingress ont `host: localhost` (requis pour le certificat TLS), donc toute autre adresse donne un 404.
>
> **Images en linux/amd64 seulement** (comme le projet de base : .NET Core 2.1 n'existe pas en arm64). Sur un Mac Apple Silicon, les pods tombent en `ImagePullBackOff` et l'app répond 503 : corriger sur une machine amd64.

Testé sur Kind avec le cluster.yaml fourni :

```
kind create cluster --config cluster.yaml
```

Mon Docker Desktop est encore en cgroup v1, et Kubernetes 1.35+ refuse de démarrer avec ça. J'ai dû forcer une image 1.34 :

```
kind create cluster --config cluster.yaml --image kindest/node:v1.34.3
```

Pas d'Ingress Controller par défaut dans Kind, donc installer NGINX avant. Même commande Helm que le lab 5 + une tolérance pour que ça roule aussi sur le control-plane (c'est lui qui a le port 80 dans cluster.yaml) :

```
helm upgrade --install ingress-nginx ingress-nginx --repo https://kubernetes.github.io/ingress-nginx --namespace ingress-nginx --create-namespace --set controller.hostNetwork=true --set controller.hostPort.enabled=true --set controller.service.type=NodePort --set controller.dnsPolicy=ClusterFirstWithHostNet --set controller.kind=DaemonSet --set "controller.tolerations[0].key=node-role.kubernetes.io/control-plane" --set "controller.tolerations[0].operator=Exists" --set "controller.tolerations[0].effect=NoSchedule" --wait
```

(si NGINX est déjà installé, skip)

Pour FA1 faut aussi installer cert-manager avant, sinon le Issuer/Certificate de tls.yaml passe pas :

```
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.21.3/cert-manager.yaml
kubectl -n cert-manager rollout status deploy/cert-manager-webhook --timeout=300s
```

Pour FA32/FA34, installer le monitoring (values dans un sous-dossier pour que kubectl apply le prenne pas) :

```
helm upgrade --install monitoring kube-prometheus-stack --repo https://prometheus-community.github.io/helm-charts --version 96.3.0 --namespace monitoring --create-namespace -f submission/monitoring/values.yaml --wait --timeout 10m
```

Ensuite :

```
kubectl apply -f ./submission
```

Pour FA41, installer Argo CD puis créer l'Application (sous-dossier aussi, le type Application existe pas tant qu'Argo est pas installé) :

```
kubectl create namespace argocd
kubectl apply -n argocd --server-side -f https://raw.githubusercontent.com/argoproj/argo-cd/v3.6.7/manifests/install.yaml
kubectl -n argocd rollout status deploy/argocd-repo-server --timeout=300s
kubectl apply -f submission/argocd/application.yaml
```

Argo prend le relais sur ce que kubectl apply a créé (même ressources). En théorie on pourrait sauter le kubectl apply -f ./submission et laisser Argo tout déployer, mais je l'ai laissé pour respecter la consigne.

Interface web sur https://localhost/. Cert auto-signé donc le navigateur va chialer, c'est normal. Attention, utiliser localhost et pas 127.0.0.1 : les Ingress ont host: localhost, sans ça NGINX servait son faux cert par défaut.

Tests curl (-k à cause du cert auto-signé) :

```
curl -k -X POST https://localhost/api/polarity -H 'Content-Type: application/json' -d '{"sentence":"I hate it"}'
curl -k -X POST https://localhost/api/feedback -H 'Content-Type: application/json' -d '{"sentence":"I hate it","polarity":-0.8,"correct":true}'
curl -k https://localhost/admin/feedback
```

Ou pour vérifier le cert pour vrai au lieu de -k :

```
kubectl get secret sentence-analyzer-tls -o jsonpath='{.data.tls\.crt}' | base64 -d > tls.crt
curl --cacert tls.crt https://localhost/
```

Images publiques sur Docker Hub : sebthebeast90/frontend, api-gateway, logic-api, feedback-api (tag submission).

Grafana (login admin / glo4008), puis Dashboards -> Sentence Analyzer :

```
kubectl -n monitoring port-forward svc/monitoring-grafana 3000:80
```

http://localhost:3000

Prometheus si besoin :

```
kubectl -n monitoring port-forward svc/monitoring-kube-prometheus-prometheus 9090:9090
```

Argo CD (user admin) :

```
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d
kubectl -n argocd port-forward svc/argocd-server 8080:443
```

https://localhost:8080 -> app sentence-analyzer, devrait être Synced / Healthy.

Pas d'Ingress pour Grafana/Prometheus/Argo exprès, c'est des outils d'admin donc pas exposés (même idée que pas surexposer les services).

### Commentaires généraux:

Petite note sur les commits : ils sont au nom de medmouine parce que le .git/config du zip avait le user.name/user.email du prof en local, ça passait par-dessus ma config globale. Pas vu avant d'avoir commit, c'est bien moi qui ai fait les commits après "add kind cluster config and remove init script".

Aucun code des services modifié, mais 2 fichiers touchés parce que les builds ne marchaient plus :

- api-gateway/Dockerfile : openjdk:8-jre-alpine -> eclipse-temurin:8-jre-alpine. L'image openjdk n'existe plus sur Docker Hub, temurin c'est le remplaçant officiel (même Java 8).
- logic-api/api/requirements.txt : ajouté Werkzeug==2.0.3 et nltk==3.8.1. Versions pas fixées, pip prenait les plus récentes. Werkzeug 3 -> Flask plante au démarrage, nltk 3.9 -> erreur 500 sur chaque analyse.

Les changements dans feedback-api/Dockerfile, initialize_submission.sh et docker-compose.yaml.tmpl étaient déjà là quand j'ai téléchargé le projet.

Autres notes :

- Tout en ClusterIP, juste /, /api et /admin exposés par l'Ingress. logic-api pas accessible de l'extérieur.
- /api : l'Ingress réécrit /api/polarity en /polarity avant l'api-gateway.
- /admin générique : enlève le préfixe /admin et envoie au bon service. Pour ajouter /admin/polarity par ex., juste un path de plus (exemple en commentaire dans ingress.yaml).
- SQLite + 2 replicas : un seul PVC partagé par les 2 pods de feedback-api au lieu d'un StatefulSet. Avec un STS chaque replica aurait sa propre base et /admin/feedback retournerait juste une partie des feedbacks. Le PVC est ReadWriteOnce donc les 2 pods finissent sur le même noeud, même fichier.
- feedback-api écoute sur 80 par défaut, mis ASPNETCORE_URLS=http://+:9000 pour avoir le port 9000 de l'énoncé.
- Monitoring sur Kind : désactivé controller-manager, scheduler, etcd et kube-proxy dans le chart, ils écoutent sur 127.0.0.1 dans le control-plane donc Prometheus les voit "down" pour rien. Alertmanager désactivé aussi, pas demandé.
- feedback-api se faisait OOMKill après quelques heures. .NET 2.1 = Server GC par défaut, un tas par coeur (32 coeurs chez nous...). Mis COMPlus_gcServer=0 + limite à 512Mi, réglé.
- startupProbe sur l'api-gateway parce que Spring Boot est lent à démarrer, sinon la liveness le tue avant qu'il soit prêt.
