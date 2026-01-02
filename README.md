# HAProxy Kubernetes Project

This project demonstrates a HAProxy Ingress Controller setup on Kubernetes with a default backend.

## Resources

- Namespace: `haproxy-controller-devops`
- ServiceAccount: `haproxy-service-account-devops`
- ClusterRole: `haproxy-cluster-role-devops`
- ClusterRoleBinding: `haproxy-cluster-role-binding-devops`
- Backend Deployment & Service: `backend-deployment-devops` / `service-backend-devops`
- Frontend Deployment & NodePort Service: `haproxy-ingress-devops` / `ingress-service-devops`

## Deployment

Apply resources in the following order:

```bash
kubectl apply -f namespace.yaml
kubectl apply -f serviceaccount.yaml
kubectl apply -f clusterrole.yaml
kubectl apply -f clusterrolebinding.yaml
kubectl apply -f backend-deployment.yaml
kubectl apply -f backend-service.yaml
kubectl apply -f frontend-deployment.yaml
kubectl apply -f frontend-service.yaml

