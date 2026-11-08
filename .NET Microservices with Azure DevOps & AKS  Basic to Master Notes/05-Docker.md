# 🐳 Section 5: Docker

> **🔰 Beginner Tip:** Think of Docker like a shipping container 📦 — it packages your app + everything it needs to run, so it works the SAME way everywhere!

---

## 📌 5.1 The Deployment Problem

### 🎬 Why Do We Need Docker?

```
THE CLASSIC PROBLEM: "It works on my machine!" 🤷

DEVELOPER MACHINE                 TESTER MACHINE
┌────────────────────┐           ┌────────────────────┐
│ ✅ .NET 8.0         │           │ ❌ .NET 8.0 missing │
│ ✅ SQL Server 2022  │    →→→    │ ❌ SQL Server 2019  │
│ ✅ NuGet v6.0       │  Ship it! │ ❌ NuGet v6.1       │
│ ✅ Env Variables    │           │ ❌ Missing env vars  │
│                    │           │                    │
│  APP WORKS! ✅      │           │  APP CRASHES! ❌    │
└────────────────────┘           └────────────────────┘
                    😤 "It works on MY machine!"
```

---

## 📌 5.2 Virtual Machines vs Docker Containers

### 🎬 Animated Comparison

```
VIRTUAL MACHINE                      DOCKER CONTAINER
┌──────────────────────┐             ┌──────────────────────┐
│ 📱 App + Dependencies │             │ 📱 App + Dependencies │
├──────────────────────┤             └──────────┬───────────┘
│ 🖥️ Guest OS (Windows) │                       │
│    (2-4 GB!!) 😰     │                       │ (No OS! 😊)
├──────────────────────┤             ┌──────────┴───────────┐
│ ⚙️ Hypervisor         │             │ 🐳 Docker Engine      │
├──────────────────────┤             ├──────────────────────┤
│ 🖥️ Host OS            │             │ 🖥️ Host OS            │
├──────────────────────┤             ├──────────────────────┤
│ 💻 Hardware            │             │ 💻 Hardware            │
└──────────────────────┘             └──────────────────────┘

Size:   ~GB (heavy!)                 Size:   ~MB (light!)
Boot:   Minutes ⏰                   Boot:   Seconds ⚡
Scale:  Difficult 😓                 Scale:  Easy! 🚀
```

| Feature | Virtual Machine | Docker Container |
|---------|----------------|-----------------|
| **Contains OS?** | ✅ Yes (full OS) | ❌ No (shares host OS) |
| **Size** | GBs | MBs |
| **Startup Time** | Minutes | Seconds |
| **Resource Usage** | Heavy (dedicated CPU/RAM) | Light (shared resources) |
| **Isolation** | Full (own OS kernel) | Process-level |
| **Scalability** | Hard (need more hardware) | Easy (just more containers) |

---

## 📌 5.3 Docker Architecture

### 🎬 How Docker Works

```mermaid
graph TD
    A["📝 Dockerfile"] -->|docker build| B["📦 Docker Image"]
    B -->|docker run| C["🏃 Container 1"]
    B -->|docker run| D["🏃 Container 2"]
    B -->|docker run| E["🏃 Container 3"]
    B -->|docker push| F["☁️ Docker Hub"]
    F -->|docker pull| G["💻 Any Machine"]
    G -->|docker run| H["🏃 Container"]
```

```
KEY CONCEPTS:

📝 Dockerfile    = Recipe (instructions to build image)
📦 Docker Image  = Blueprint/Template (read-only)
🏃 Container     = Running instance of an image
☁️ Docker Hub    = Cloud storage for images (like GitHub for code)
🐳 Docker Engine = Software that runs containers (Docker Daemon)
```

### 🎬 Docker Image Layers

```
Every instruction in Dockerfile creates a LAYER:

┌─────────────────────────────────────┐
│  Layer 5: COPY app files            │ ← Your code
├─────────────────────────────────────┤
│  Layer 4: RUN dotnet publish        │ ← Build step
├─────────────────────────────────────┤
│  Layer 3: COPY .csproj & restore    │ ← Dependencies
├─────────────────────────────────────┤
│  Layer 2: WORKDIR /app              │ ← Working directory
├─────────────────────────────────────┤
│  Layer 1: FROM mcr.microsoft.com/   │ ← Base image (.NET)
│           dotnet/aspnet:8.0         │
└─────────────────────────────────────┘

💡 Layers are CACHED! If a layer hasn't changed,
   Docker reuses it → faster builds! ⚡
```

---

## 📌 5.4 Dockerfile

### 🎬 What is a Dockerfile?

```
Dockerfile = Recipe to create a Docker Image 🍳

Think of it like a cooking recipe:
1. Start with base ingredients (FROM)
2. Set up your kitchen workspace (WORKDIR)
3. Bring in the ingredients (COPY)
4. Cook the dish (RUN)
5. Serve the meal (ENTRYPOINT)
```

### 📝 Dockerfile for ASP.NET Core Microservice

```dockerfile
# Stage 1: BUILD (uses full SDK image)
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src

# Copy project files and restore dependencies
COPY ["eCommerce.API/eCommerce.API.csproj", "eCommerce.API/"]
COPY ["eCommerce.Core/eCommerce.Core.csproj", "eCommerce.Core/"]
COPY ["eCommerce.Infrastructure/eCommerce.Infrastructure.csproj", "eCommerce.Infrastructure/"]
RUN dotnet restore "eCommerce.API/eCommerce.API.csproj"

# Copy everything and build
COPY . .
RUN dotnet build "eCommerce.API/eCommerce.API.csproj" -c Release -o /app/build

# Stage 2: PUBLISH
FROM build AS publish
RUN dotnet publish "eCommerce.API/eCommerce.API.csproj" -c Release -o /app/publish

# Stage 3: RUNTIME (uses smaller runtime image)
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS final
WORKDIR /app
COPY --from=publish /app/publish .
ENTRYPOINT ["dotnet", "eCommerce.API.dll"]
```

### 🎬 Multi-Stage Build Explained

```
Stage 1 (BUILD):     Stage 2 (PUBLISH):     Stage 3 (RUNTIME):
┌──────────────┐     ┌──────────────┐       ┌──────────────┐
│ Full .NET SDK│     │ Published    │       │ .NET Runtime │
│ (~700 MB) 😰│ ──→ │ Output       │ ──→   │ + Your App   │
│ Source code  │     │ (optimized)  │       │ (~200 MB) ✅ │
│ All packages │     │              │       │ LEAN & FAST! │
└──────────────┘     └──────────────┘       └──────────────┘

💡 Final image only has what's needed to RUN (not build!)
```

---

## 📌 5.5 Docker Commands Cheat Sheet

### 📝 Essential Commands

```bash
# 🏗️ BUILD an image from Dockerfile
docker build -t myapp:1.0 .

# 🏃 RUN a container from image
docker run -d -p 8080:80 --name mycontainer myapp:1.0

# 📋 LIST running containers
docker ps

# 📋 LIST all containers (including stopped)
docker ps -a

# 📋 LIST all images
docker images

# 🛑 STOP a container
docker stop mycontainer

# ▶️ START a stopped container
docker start mycontainer

# 🗑️ REMOVE a container
docker rm mycontainer

# 🗑️ REMOVE an image
docker rmi myapp:1.0

# 📜 VIEW logs of a container
docker logs mycontainer

# 🔍 INSPECT container details
docker inspect mycontainer

# 🖥️ EXEC into a running container (interactive shell)
docker exec -it mycontainer /bin/bash
```

### 🎬 Port Mapping Explained

```
docker run -p 8080:80 myapp

HOST MACHINE              DOCKER CONTAINER
┌────────────┐           ┌────────────┐
│            │           │            │
│  Browser   │──8080────→│──80──→ App │
│            │           │            │
│ localhost  │           │ Container  │
│  :8080     │           │  port :80  │
└────────────┘           └────────────┘

-p HOST_PORT:CONTAINER_PORT
    ↑              ↑
    You access     App listens
    this port      on this port
```

---

## 📌 5.6 Docker Hub

### 🎬 Push & Pull Images

```
YOUR MACHINE                    DOCKER HUB (cloud)
┌────────────┐   docker push    ┌────────────────┐
│ 📦 Image   │────────────────→│ ☁️ Your Image  │
│ myapp:1.0  │                 │    myuser/     │
└────────────┘                 │    myapp:1.0   │
                               └────────────────┘
                                       │
                                docker pull
                                       │
                                       ▼
                               ┌────────────────┐
ANY MACHINE                    │ 📦 Same Image  │
(team member,                  │    Downloaded!  │
 server, etc.)                 └────────────────┘
```

```bash
# Login to Docker Hub
docker login

# Tag your image for Docker Hub
docker tag myapp:1.0 username/myapp:1.0

# Push to Docker Hub
docker push username/myapp:1.0

# Pull from Docker Hub (anyone can do this!)
docker pull username/myapp:1.0
```

---

## 📌 5.7 Docker Networks

### 🎬 Container-to-Container Communication

```
WITHOUT Docker Network:
Container A ──❌──→ Container B   (Can't talk!)

WITH Docker Network:
┌──────────── Docker Network ────────────┐
│                                         │
│  Container A ──✅──→ Container B        │
│  (Users Service)     (PostgreSQL)       │
│                                         │
│  They find each other by container name!│
│  Connection: "Host=postgres-container"  │
└─────────────────────────────────────────┘
```

```bash
# Create a network
docker network create my-microservices-network

# Run containers on the same network
docker run -d --name postgres-db \
    --network my-microservices-network \
    postgres:16

docker run -d --name users-service \
    --network my-microservices-network \
    -p 8080:80 \
    myusers-image:1.0
```

> 💡 **Key Insight:** Within a Docker network, containers can reach each other using their **container name** as the hostname!

### 📝 Key Takeaways
- [ ] Docker = packages app + dependencies into lightweight containers
- [ ] Containers share host OS → much lighter than VMs
- [ ] Dockerfile = recipe to build Docker images
- [ ] Multi-stage builds keep final images small
- [ ] Docker Hub = cloud registry for sharing images
- [ ] Docker networks let containers communicate
- [ ] `docker build` → `docker run` → `docker push` core workflow

> 🚀 **Next:** Docker Compose — managing multiple containers!
