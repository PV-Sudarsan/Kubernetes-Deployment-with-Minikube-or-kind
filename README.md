# Kubernetes Deployment with Minikube or kind

Local Kubernetes deployment for the same sample app using manifests.

## Prerequisites
- Docker
- kubectl
- One local Kubernetes option:
  - Minikube **or**
  - kind

## Option A - Minikube steps

### 1) Start Minikube
```bash
minikube start
```

### 2) Build image directly into Minikube
```bash
cd assessment2_kubernetes_minikube_kind
minikube image build -t local/sample-app:v1 ./app
```

### 3) Deploy manifests
```bash
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
```

### 4) Verify pods and service
```bash
kubectl get pods -n devops-assessment
kubectl get svc -n devops-assessment
kubectl describe deploy sample-app -n devops-assessment
```

### 5) Access the app
```bash
minikube service sample-app -n devops-assessment --url
```
Then:
```bash
curl <URL_FROM_COMMAND>/health
```

## Option B - kind steps

### 1) Create kind cluster
```bash
kind create cluster --name devops-lab
```

### 2) Build and load image
```bash
cd assessment2_kubernetes_minikube_kind
docker build -t local/sample-app:v1 ./app
kind load docker-image local/sample-app:v1 --name devops-lab
```

### 3) Deploy and verify
```bash
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml

kubectl get pods -n devops-assessment
kubectl port-forward svc/sample-app -n devops-assessment 8081:80
```

In another terminal:
```bash
curl http://localhost:8081/health
```

## Bonus - Ingress (Minikube)
```bash
minikube addons enable ingress
kubectl apply -f k8s/ingress.yaml
```

Add this line to `/etc/hosts`:
```text
127.0.0.1 sample-app.local
```

Then access:
```bash
curl http://sample-app.local/health
```
