# ☸️ Section 13: Cloud Computing, Azure & AKS (Kubernetes)

> **🔰 Beginner Tip:** Running 10 Docker containers on your laptop with `docker-compose` is great for development, but what if 1,000,000 users visit your store on Black Friday? **Kubernetes (AKS)** is an automated "Container Captain" 🚢 that deploys your containers across multiple cloud servers, auto-heals crashed containers, and scales them up/down with zero downtime!

---

## 📌 13.1 Cloud Computing & Azure Hosting Options

### 🎬 IaaS vs PaaS vs SaaS (The Pizza Analogy 🍕)

```
🏠 On-Premises : Make pizza from scratch at home (you manage hardware, OS, runtime, app)
🧱 IaaS (VMs)  : Buy frozen pizza & bake at home (Cloud gives VMs/Network; you manage OS & app)
⚡ PaaS (AppSvc): Order pizza delivery (Cloud manages OS & runtime; you just bring your code!)
🍽️ SaaS (Gmail): Dine at a restaurant (Everything is ready to use via browser!)
```

### 🔄 Comparing Azure Container Hosting Services

| Azure Service | Best For | Control vs Simplicity |
|--------------|----------|-----------------------|
| **🌐 Azure App Service** | Simple single-container Web APIs / Websites | Very Simple, Low Control |
| **📦 Azure Container Apps** | Serverless microservices without managing K8s directly | Balanced (Built on K8s under the hood) |
| **☸️ Azure Kubernetes Service (AKS)** | Full enterprise microservices orchestration, custom networking, scaling | Full Control, Industry Standard |

---

## 📌 13.2 Kubernetes Architecture (Theory)

### 🎬 Animated Diagram: Inside a Kubernetes Cluster

```mermaid
flowchart TB
    subgraph Master ["🧠 CONTROL PLANE (Master Node — Managed Free by Azure AKS!)"]
        API["📡 API Server<br>(Brain / Entrypoint for kubectl)"]
        ETCD["🗄️ etcd<br>(Key-Value Store of Cluster State)"]
        SCHED["📅 Scheduler<br>(Picks best Worker Node for new Pods)"]
        CM["🎛️ Controller Manager<br>(Ensures Desired State == Actual State)"]
        API --- ETCD
        API --- SCHED
        API --- CM
    end

    subgraph Worker1 ["💪 WORKER NODE (Azure VM running your apps)"]
        Kubelet["🤖 Kubelet<br>(Node Agent that starts/restarts Pods)"]
        KProxy["🌐 Kube-Proxy<br>(Network routing to Pods)"]
        subgraph Pod1 ["🫛 Pod (Smallest Deployable Unit)"]
            C1["🐳 Container<br>(Users Service)"]
        end
        subgraph Pod2 ["🫛 Pod"]
            C2["🐳 Container<br>(Orders Service)"]
        end
    end

    Ext["🌍 Internet / Client"] -->|HTTP Request| Svc["🚪 Kubernetes Service / Ingress<br>(Load Balancer / Stable IP)"]
    Svc --> KProxy
    KProxy --> Pod1
    API -->|Instructs| Kubelet
```

### 🔑 Core Kubernetes Building Blocks

| Component | What It Is | Beginner Analogy |
|-----------|-----------|------------------|
| **🫛 Pod** | Smallest deployable unit in K8s; wraps 1 (or more tightly coupled) Docker container(s) | A pea pod holding a container |
| **📋 Deployment** | Declares **how many replicas** of a Pod should run (`replicas: 2`) and manages rollouts | Blueprint + Supervisor |
| **🚪 Service** | Gives unstable Pods a **permanent IP address / DNS name** and load-balances traffic across them (`ClusterIP` for internal, `LoadBalancer` for public) | Receptionist phone number |
| **🔐 Secret** | Stores sensitive passwords & connection strings encoded in Base64 | Locked safe |

---

## 📌 13.3 Setting Up Azure Container Registry (ACR) & AKS via Azure CLI

```bash
# 1️⃣ Login to Azure CLI
az login --tenant <YOUR_TENANT_ID>

# 2️⃣ Create a Resource Group
az group create --name ecommerce-rg --location southindia

# 3️⃣ Create Azure Container Registry (Private Docker Hub on Azure!)
az acr create --resource-group ecommerce-rg --name ecommerceacr --sku Basic

# 4️⃣ Push Local Docker Images to ACR
az acr login --name ecommerceacr
docker tag users-microservice:latest ecommerceacr.azurecr.io/users-microservice:v1
docker push ecommerceacr.azurecr.io/users-microservice:v1

# 5️⃣ Create AKS Cluster & Attach ACR
az aks create \
  --resource-group ecommerce-rg \
  --name ecommerce-aks-cluster \
  --node-count 1 \
  --node-vm-size Standard_B2s \
  --attach-acr ecommerceacr \
  --generate-ssh-keys

# 6️⃣ Connect local 'kubectl' CLI to your AKS Cluster
az aks get-credentials --resource-group ecommerce-rg --name ecommerce-aks-cluster
```

---

## 📌 13.4 Kubernetes Deployment & Service YAML Manifests

### 📝 1. Deployment Manifest (`users-deployment.yaml`)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: users-microservice-deployment
spec:
  replicas: 1 # Number of identical Pod instances to run
  selector:
    matchLabels:
      app: users-microservice
  template:
    metadata:
      labels:
        app: users-microservice
    spec:
      containers:
        - name: users-microservice
          image: ecommerceacr.azurecr.io/users-microservice:latest
          ports:
            - containerPort: 8080
          env:
            - name: POSTGRES_HOST
              value: postgres-service
            - name: POSTGRES_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: postgres-secret
                  key: POSTGRES_PASSWORD
```

### 📝 2. Service Manifest (`users-service.yaml`)

```yaml
apiVersion: v1
kind: Service
metadata:
  name: users-microservice-service
spec:
  type: ClusterIP # Use 'ClusterIP' for internal services, 'LoadBalancer' for public API Gateway!
  selector:
    app: users-microservice # Routes traffic to Pods with this label
  ports:
    - protocol: TCP
      port: 8080       # Service port inside K8s cluster
      targetPort: 8080 # Container port inside the Pod
```

---

## 📌 13.5 Essential `kubectl` Commands & Zero-Downtime Rollouts

### 📝 `kubectl` Cheat Sheet

```bash
# 🚀 Apply (Create/Update) Deployment & Service YAML files
kubectl apply -f k8s/

# 📋 Check running Pods, Deployments, and Services
kubectl get pods
kubectl get deployments
kubectl get services

# 🔍 Troubleshoot a failing Pod (View Events & Container Logs!)
kubectl describe pod <pod-name>
kubectl logs <pod-name>

# 🔄 Zero-Downtime Rolling Restart (pulls latest image without dropping requests!)
kubectl rollout restart deployment users-microservice-deployment

# 🔐 Create a Kubernetes Secret
kubectl create secret generic postgres-secret --from-literal=POSTGRES_PASSWORD=admin
```

### 🎬 How Zero-Downtime Rolling Update Works

```
Old State: [Pod v1 (Running)]
1️⃣ K8s starts [Pod v2 (ContainerCreating...)] alongside Pod v1 (Pod v1 still serves traffic!)
2️⃣ [Pod v2] becomes Ready ✅
3️⃣ K8s switches Service traffic to [Pod v2] and gracefully terminates [Pod v1] 🗑️
👉 Result: 0% Downtime for users! 🎉
```

### 📝 Key Takeaways
- [ ] **ACR (Azure Container Registry)** stores your private microservice Docker images in Azure
- [ ] **AKS (Azure Kubernetes Service)** manages the Control Plane for free; you only pay for Worker Node VMs
- [ ] **Deployment Manifests** manage Pod replicas, container images, and environment variables
- [ ] **Service Manifests** expose Pods internally (`ClusterIP`) or externally (`LoadBalancer`)
- [ ] Use `kubectl describe pod` and `kubectl logs` whenever a Pod is stuck in `CrashLoopBackOff` or `ImagePullBackOff`
- [ ] Store sensitive credentials in **Kubernetes Secrets** instead of plain text in YAML

> 🚀 **Next:** How do we automate building Docker images, running unit tests, and deploying to AKS every time we push code? **Azure DevOps & CI/CD Pipelines**!
