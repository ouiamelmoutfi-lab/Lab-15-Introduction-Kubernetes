# Lab 15 — Introduction à Kubernetes : Pods, Deployments et Services

Réalisation complète et réelle du Lab 15 sur le cluster **Kubernetes `docker-desktop` (`kind`, `v1.36.1`)** : Pod `mon-premier-pod`, Deployment `deployment-nginx` (`replicas: 3`), Service `service-nginx` (`NodePort`), scaling à `5` puis `2`, test de **self-healing**, vérification HTTP via `port-forward`, et nettoyage.

## Captures réelles Kubernetes

**Figure 01 — Contexte et nœud actif (`kubectl config current-context`, `kubectl get nodes -o wide`).**

![Cluster Kubernetes](captures/01-cluster-info.png)

**Figure 02 — Validation syntaxique des manifestes YAML (`PyYAML`).**

![Manifestes YAML](captures/02-manifestes-yaml.png)

**Figure 03 — Déploiement du Pod `mon-premier-pod` (`kubectl apply -f pod-nginx.yaml`).**

![Pod apply](captures/03-pod-apply.png)

**Figure 04 — Inspection et logs du Pod (`kubectl describe` & `kubectl logs`).**

![Pod describe et logs](captures/04-pod-describe-logs.png)

**Figure 05 — Suppression du Pod autonome (`kubectl delete -f pod-nginx.yaml`).**

![Pod delete](captures/05-pod-delete.png)

**Figure 06 — Deployment (`replicas: 3`) et Service `NodePort`.**

![Deployment et Service](captures/06-deployment-service.png)

**Figure 07 — Mise à l'échelle à 5 réplicas (`kubectl scale --replicas=5`).**

![Scale 5](captures/07-scale-5.png)

**Figure 08 — Scale à 2 puis test de self-healing (suppression d'un Pod et recréation automatique).**

![Self-healing](captures/08-self-healing.png)

**Figure 09 — Vérification HTTP Nginx via `kubectl port-forward svc/service-nginx 8095:80`.**

![Test HTTP Nginx](captures/09-nginx-test-http.png)

**Figure 10 — Nettoyage des ressources du Lab (`kubectl delete` & `kubectl get all`).**

![Nettoyage](captures/10-cleanup.png)

## Capture GitHub réelle

**Figure 11 — Page principale du dépôt GitHub.**

![Dépôt GitHub Lab 15](captures/11-github-repo.png)

**Figure 12 — Page d'accueil Nginx servie depuis Kubernetes dans le navigateur (`http://localhost:8095/`).**

![Navigateur Nginx K8s](captures/12-browser-nginx.png)
