# Microservices Application Deployment using Minikube & Skaffold

## Overview

This project demonstrates how to deploy a microservices-based application locally using **Kubernetes (Minikube)** and **Skaffold** for automated build and deployment.

The application consists of multiple microservices such as:

* frontend
* cartservice
* productcatalogservice
* checkoutservice
* paymentservice
* shippingservice
* emailservice
* currencyservice
* recommendationservice
* adservice
* redis-cart

---

# Prerequisites

Install the following tools:

* Docker
* Minikube
* kubectl
* Skaffold
* Git

Verify installation:

```
docker --version
kubectl version --client
minikube version
skaffold version
git --version
```

---

# Step 1: Clone the Repository

```
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
```

---

# Step 2: Start Minikube

```
minikube start
```

Verify cluster:

```
kubectl get nodes
```

---

# Step 3: Use Minikube Docker Daemon

This ensures Docker images are built inside the Minikube environment.

```
eval $(minikube docker-env)
```

---

# Step 4: Deploy the Application using Skaffold

```
skaffold dev
```

Skaffold will automatically:

* Build Docker images
* Deploy Kubernetes manifests
* Stream logs
* Watch for code changes

---

# Step 5: Verify Pods

```
kubectl get pods
```

Expected output:

```
frontend
cartservice
checkoutservice
paymentservice
shippingservice
emailservice
currencyservice
recommendationservice
productcatalogservice
adservice
redis-cart
```

---

# Step 6: Access the Application

Expose the frontend service:

```
minikube service frontend-external
```

This will open the application in your browser.

---

# Step 7: View Services

```
kubectl get svc
```

---

# Step 8: Check Logs

```
kubectl logs deployment/frontend
```

or

```
kubectl logs <pod-name>
```

---

# Step 9: Debugging

Check pod status:

```
kubectl get pods
```

Describe pod:

```
kubectl describe pod <pod-name>
```

Check logs:

```
kubectl logs <pod-name>
```

---

# Step 10: Stop the Application

Stop Skaffold:

```
CTRL + C
```

Delete resources:

```
skaffold delete
```

Stop Minikube:

```
minikube stop
```

---

# Architecture

Frontend communicates with backend microservices using **gRPC**.

Example flow:

```
User → Frontend → Cart Service → Redis
                → Product Catalog
                → Checkout Service
                → Payment Service
                → Shipping Service
                → Email Service
```

---

# Technologies Used

* Kubernetes
* Minikube
* Skaffold
* Docker
* Redis
* gRPC
* Microservices Architecture

---

# Author

Vaibhav Matkar
Cloud DevOps Engineer
