# docker-k8s-microservices

Two tiny services (api + web) containerized with Docker and deployed to Kubernetes using manifests and Helm.

## Stack
- Docker
- Kubernetes (manifests + Helm)

## Run locally
```bash
docker build -t demo-api ./services/api
docker build -t demo-web ./services/web
docker run -p 8080:8080 demo-api
docker run -p 3000:3000 demo-web
```

## K8s apply
```bash
kubectl apply -f k8s/base/namespace.yaml
kubectl apply -f k8s/base/api-deployment.yaml
kubectl apply -f k8s/base/api-service.yaml
kubectl apply -f k8s/base/web-deployment.yaml
kubectl apply -f k8s/base/web-service.yaml
```
