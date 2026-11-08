# 🎼 Section 6: Docker Compose

> **🔰 Beginner Tip:** Docker runs ONE container. Docker Compose runs MANY containers together with a single command! Think of it as an orchestra conductor 🎵

---

## 📌 6.1 Why Docker Compose?

### 🎬 The Problem Without Docker Compose

```
Running microservices WITHOUT Docker Compose:

Terminal 1: docker run -d --name postgres-db -p 5432:5432 ...
Terminal 2: docker run -d --name mysql-db -p 3306:3306 ...
Terminal 3: docker run -d --name mongodb -p 27017:27017 ...
Terminal 4: docker run -d --name users-service -p 8081:80 ...
Terminal 5: docker run -d --name products-service -p 8082:80 ...
Terminal 6: docker run -d --name orders-service -p 8083:80 ...

😰 6 commands! What if you have 20 services?!

WITH Docker Compose:
$ docker-compose up     ← ONE COMMAND! 🎉
```

---

## 📌 6.2 YAML File Basics

### 🎬 YAML Syntax Quick Guide

```yaml
# YAML = "Yet Another Markup Language"
# Indentation matters! (use spaces, NOT tabs)

# Key-value pairs:
name: "Users Service"
port: 8080

# Nested objects (indent with 2 spaces):
database:
  host: localhost
  port: 5432
  name: ecommerce_users

# Lists (use dash -):
services:
  - users-service
  - products-service
  - orders-service

# Environment variables:
environment:
  - DB_HOST=localhost
  - DB_PORT=5432
```

---

## 📌 6.3 docker-compose.yml

### 🎬 Animated Explanation

```
docker-compose.yml = Blueprint for your entire system!

┌──────────────────────────────────────────────────┐
│  docker-compose.yml                              │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐      │
│  │ postgres │  │  mysql   │  │ mongodb  │      │
│  │ database │  │ database │  │ database │      │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘      │
│       │              │              │            │
│  ┌────┴─────┐  ┌────┴─────┐  ┌────┴─────┐      │
│  │  Users   │  │ Products │  │  Orders  │      │
│  │ Service  │  │ Service  │  │ Service  │      │
│  └──────────┘  └──────────┘  └──────────┘      │
│                                                  │
│  All connected via Docker Network! 🌐            │
│  All started with ONE command! 🚀                │
└──────────────────────────────────────────────────┘
```

### 📝 Complete docker-compose.yml Example

```yaml
version: '3.8'

services:
  # 🗄️ PostgreSQL Database (for Users Service)
  postgres-db:
    image: postgres:16
    container_name: postgres-db
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: admin
      POSTGRES_DB: ecommerce_users
    ports:
      - "5432:5432"
    volumes:
      - postgres-data:/var/lib/postgresql/data
      - ./init-scripts/postgres-init.sql:/docker-entrypoint-initdb.d/init.sql
    networks:
      - microservices-network

  # 🗄️ MySQL Database (for Products Service)
  mysql-db:
    image: mysql:8.0
    container_name: mysql-db
    environment:
      MYSQL_ROOT_PASSWORD: rootpassword
      MYSQL_DATABASE: ecommerce_products
    ports:
      - "3306:3306"
    volumes:
      - mysql-data:/var/lib/mysql
    networks:
      - microservices-network

  # 👤 Users Microservice
  users-service:
    build:
      context: ./eCommerceSolution.UsersService
      dockerfile: Dockerfile
    container_name: users-service
    ports:
      - "8081:8080"
    environment:
      ConnectionStrings__PostgresConnection: "Host=postgres-db;Port=5432;Database=ecommerce_users;Username=postgres;Password=admin"
    depends_on:
      - postgres-db
    networks:
      - microservices-network

  # 📦 Products Microservice
  products-service:
    build:
      context: ./eCommerceSolution.ProductsService
      dockerfile: Dockerfile
    container_name: products-service
    ports:
      - "8082:8080"
    environment:
      ConnectionStrings__MySQLConnection: "Server=mysql-db;Port=3306;Database=ecommerce_products;User=root;Password=rootpassword"
    depends_on:
      - mysql-db
    networks:
      - microservices-network

# 💾 Persistent storage
volumes:
  postgres-data:
  mysql-data:

# 🌐 Network for all services
networks:
  microservices-network:
    driver: bridge
```

### 🎬 Key Concepts Explained

```
services:        → Define each container
  image:         → Pre-built image from Docker Hub
  build:         → Build from local Dockerfile
  ports:         → "HOST:CONTAINER" port mapping
  environment:   → Environment variables (like connection strings!)
  depends_on:    → Start order (DB before service)
  volumes:       → Persistent data storage
  networks:      → Container communication channel

🔑 CONNECTION STRING TRICK:
  In Docker, use container NAME as host!
  Host=postgres-db  (NOT localhost!)
       ↑
  This is the container name defined above!
```

---

## 📌 6.4 Docker Compose Commands

### 📝 Essential Commands

```bash
# 🚀 Start all services (build + run)
docker-compose up --build

# 🚀 Start in background (detached mode)
docker-compose up -d --build

# 🛑 Stop all services
docker-compose down

# 🛑 Stop and remove volumes too
docker-compose down -v

# 📋 View running services
docker-compose ps

# 📜 View logs
docker-compose logs

# 📜 View logs for specific service
docker-compose logs users-service

# 🔄 Restart specific service
docker-compose restart users-service

# 🏗️ Build without starting
docker-compose build
```

### 🎬 Workflow

```
Development Workflow with Docker Compose:

1️⃣ Write code in your microservices
2️⃣ Update docker-compose.yml if needed
3️⃣ Run: docker-compose up --build
4️⃣ All services start automatically! ✅
5️⃣ Test with Postman
6️⃣ Make changes → repeat from step 3
7️⃣ Done? docker-compose down
```

### 📝 Key Takeaways
- [ ] Docker Compose = run multiple containers with ONE command
- [ ] YAML file defines all services, networks, and volumes
- [ ] Use container names as hostnames in connection strings
- [ ] `depends_on` controls startup order
- [ ] Volumes persist data even when containers are destroyed
- [ ] `docker-compose up --build` = build + start everything

> 🚀 **Next:** Orders Microservice with MongoDB!
