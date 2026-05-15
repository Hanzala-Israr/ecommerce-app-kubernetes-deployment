
# 🛒 Ecommerce App Kubernetes Deployment

## 📌 Project Overview

This project demonstrates the deployment of a JavaScript-based Ecommerce Application on a Kubernetes cluster using Kind (Kubernetes in Docker) on an AWS EC2 Ubuntu instance.

The application is containerized using Docker and deployed using Kubernetes manifests including:

- Deployments
- Services
- Namespace
- ConfigMap
- HPA (Horizontal Pod Autoscaler)
- NGINX Ingress Controller

Docker images are pulled from Docker Hub and exposed through an NGINX Ingress Controller.

---

# 🚀 Technologies Used

- Kubernetes
- Kind
- Docker
- kubectl
- NGINX Ingress Controller
- AWS EC2 Ubuntu
- JavaScript / JSX
- Docker Hub

---

# 📂 Kubernetes Manifest Files

```text
configmap.yml
deployment.yml
hpa.yml
ingress.yml
ingress-nginx-values.yml
kind-cluster.yaml
namespace.yml
service.yml
```

---

# ☁️ AWS EC2 Setup

Launch an Ubuntu EC2 instance and connect using SSH.

```bash
ssh -i your-key.pem ubuntu@your-ec2-public-ip
```

---

# 🐳 Install Docker

```bash
sudo apt update

sudo apt install docker.io -y

sudo systemctl enable docker

sudo systemctl start docker

sudo usermod -aG docker $USER

newgrp docker
```

Verify Docker installation:

```bash
docker --version
```

---

# ☸️ Install kubectl

```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"

chmod +x kubectl

sudo mv kubectl /usr/local/bin/
```

Verify:

```bash
kubectl version --client
```

---

# ⚙️ Install Kind

```bash
curl -Lo ./kind https://kind.sigs.k8s.io/dl/latest/kind-linux-amd64

chmod +x ./kind

sudo mv ./kind /usr/local/bin/kind
```

Verify:

```bash
kind --version
```

---

# 🏗️ Create Kubernetes Cluster

Create the cluster using:

```bash
kind create cluster --config kind-cluster.yaml
```

Verify cluster:

```bash
kubectl cluster-info
```

```bash
kubectl get nodes
```

---

# 📥 Clone Repository

```bash
git clone https://github.com/Hanzala-Israr/ecommerce-app-kubernetes-deployment.git

cd ecommerce-app-kubernetes-deployment
```

---

# 🌐 Install NGINX Ingress Controller

```bash
kubectl apply -f ingress-nginx-values.yml
```

Verify ingress controller:

```bash
kubectl get pods -n ingress-nginx
```

---

# 📦 Deploy Application

Apply Kubernetes manifests in order:

```bash
kubectl apply -f namespace.yml

kubectl apply -f configmap.yml

kubectl apply -f deployment.yml

kubectl apply -f service.yml

kubectl apply -f ingress.yml

kubectl apply -f hpa.yml
```

---

# 🔍 Verify Deployment

Check namespace:

```bash
kubectl get ns
```

Check pods:

```bash
kubectl get pods -n online-shop-prod
```

Check deployments:

```bash
kubectl get deployments -n online-shop-prod
```

Check services:

```bash
kubectl get svc -n online-shop-prod
```

Check ingress:

```bash
kubectl get ingress -n online-shop-prod
```

---

# 🌍 Access Application

Open browser and visit:

```text
http://<EC2-PUBLIC-IP>
```

---

# 📈 Horizontal Pod Autoscaler (HPA)

Verify HPA:

```bash
kubectl get hpa -n online-shop-prod
```

---

# 🐳 Docker Image

Docker Hub image used:

```text
mhanzala/ecommerce-app-kubernetes-deployment:tagname
```

---

# 🧹 Cleanup Commands

Delete resources:

```bash
kubectl delete -f .
```

Delete Kind cluster:

```bash
kind delete cluster
```

---

# 📌 Features

- Kubernetes-based deployment
- NGINX Ingress routing
- Scalable architecture using HPA
- Namespace isolation
- Dockerized application
- Production-style deployment workflow


---

# 👨‍💻 Author

**Hanzala Israr**  

  ---
  <img width="1856" height="1102" alt="image" src="https://github.com/user-attachments/assets/6fe1f271-06eb-492c-9569-1bcc08a62120" />

