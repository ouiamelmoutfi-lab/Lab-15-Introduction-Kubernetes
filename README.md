# Lab 15 — Introduction à Kubernetes : Pods, Deployments et Services

Manifestes Kubernetes conformes aux consignes originales : `pod-nginx.yaml` (`mon-premier-pod`), `deployment-nginx.yaml` (`replicas: 3`), et `service-nginx.yaml` (`NodePort`).

## Exécution

```bash
kubectl apply -f pod-nginx.yaml
kubectl get pods
kubectl describe pod mon-premier-pod
kubectl logs mon-premier-pod
kubectl delete pod mon-premier-pod

kubectl apply -f deployment-nginx.yaml -f service-nginx.yaml
kubectl scale deployment deployment-nginx --replicas=5
kubectl scale deployment deployment-nginx --replicas=1
kubectl delete pod -l app=nginx   # test self-healing
kubectl get pods
```

## Captures

**Figure 01 — Manifestes YAML créés et validés.**

![Manifestes K8s](captures/01-manifestes-k8s.png)

> **Remarque :** Aucun cluster Kubernetes actif (`minikube` / Docker Desktop Kubernetes) n'était configuré sur ce poste lors de la génération. Les commandes `kubectl apply` / `get` / `scale` doivent être exécutées sur un cluster local actif.

**Figure 02 — Audit structurel complet des manifestes Kubernetes (PyYAML).**

![Audit manifestes K8s](captures/02-audit-manifestes.png)

## Captures GitHub réelles

**Page principale du dépôt GitHub.**

![Dépôt GitHub](captures/03-github-repo.png)
