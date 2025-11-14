# Bookstore Microservices Project

## Overview

This project is a **Bookstore Microservices Application** designed with modern backend architecture principles using **FastAPI, PostgreSQL, Docker, and Kubernetes**. It simulates a fully functional e-commerce backend for a bookstore, including user management, book inventory management, and order processing.  

The project demonstrates:

- **Microservices architecture** for modular and independent service development.
- **Containerization with Docker** for consistent deployment environments.
- **Orchestration with Kubernetes** for scaling, self-healing, and networking between services.
- **Database initialization and management** using SQL scripts.
- **Environment variable management** using Kubernetes ConfigMaps and Secrets.
- **Inter-service communication** through Kubernetes ClusterIP services.
- **Ingress routing** for external access to microservices via a single host.
- **Logging and monitoring** using service-specific log files and prometheus.

---

## Microservices

The application is composed of **three independent microservices**, each implemented with **FastAPI**:

### 1. Book Service
- Handles all operations related to book inventory management.
- Provides REST endpoints for retrieving, adding, updating, and deleting books.
- Routes are prefixed under `/books` for modular API structure.
- Uses its own database (`book_db`) in PostgreSQL.
- Logs activities to a dedicated log file for auditing and debugging.
- Configured via `.env` file injected into Kubernetes through ConfigMap.
- Exposes internal API endpoints consumed by other services.

### 2. Order Service
- Manages all customer orders.
- Interacts with **Book Service** to check stock availability and update inventory.
- Interacts with **User Service** to validate user existence and authenticate orders.
- Routes are prefixed under `/orders`.
- Uses its own database (`order_db`) for storing order information.
- Configured using `.env` file injected via Kubernetes ConfigMap.
- Exposes internal APIs for integration with other microservices.

### 3. User Service
- Handles user registration, authentication, and profile management.
- Routes are prefixed under `/users`.
- Uses its own database (`user_db`) to store user credentials and profile information.
- Configured using `.env` file injected via Kubernetes ConfigMap.
- Provides internal APIs consumed by **Order Service** for validating and processing user-related operations.

---

## Database Layer

The project leverages **PostgreSQL** as the relational database backend:

1. **Database Initialization**
   - Three databases (`book_db`, `user_db`, `order_db`) are created automatically during PostgreSQL pod startup using the `init.sql` file.
   - The `init.sql` is mounted in the container via a Kubernetes ConfigMap, ensuring repeatable and automated initialization.

2. **Persistent Storage**
   - Development uses `emptyDir` volumes for PostgreSQL data persistence within pod lifecycle.
   - Production-ready setup would use **Persistent Volume Claims (PVCs)** to maintain data across pod restarts or cluster recreation.

3. **Environment Configuration**
   - Database credentials and database names are injected using environment variables for flexibility and security.
   - Environment variables for all microservices are managed via **Secrets** for secure storage and injection.

---

## Containerization

- Each service is packaged as a **Docker container**.
- Dockerfiles specify:
  - Python base image
  - Required dependencies from `requirements.txt`
  - Working directory setup
  - Application code copy
  - Startup command using `uvicorn` to run FastAPI
- Local images are built for Kubernetes deployments using Docker Desktop.
- Each service runs in isolation within its container for consistency and reliability.

---

## Kubernetes Orchestration

The project uses **Kubernetes (via Docker Desktop kind cluster)** for orchestration with a single-node cluster:

### Deployments
- Each microservice and PostgreSQL database has its own Deployment.
- Deployments define:
  - Number of replicas for scaling
  - Container images
  - Ports exposed internally
  - Environment variables loaded from Secrets
- Kubernetes provides **self-healing**, automatically restarting failing pods.

### Services
- **ClusterIP services** enable internal communication between microservices.
- Each service exposes the container port internally to other services.

---

## Inter-service Communication

- Services communicate using Kubernetes **ClusterIP** service DNS names.
- Example:
  - `Order Service` calls `User Service` using the internal service name and port.
- Ensures all internal traffic is encapsulated within the cluster network for security and reliability.

---

## Environment Management

- **Secrets** store all service-specific `.env` files.
- Kubernetes injects these configurations into the container environment at runtime.
- Provides separation of code and configuration, making the services portable and environment-agnostic.

---

## Database Initialization Workflow

1. PostgreSQL pod starts and mounts `init.sql` from ConfigMap.
2. SQL script creates all required databases (`book_db`, `user_db`, `order_db`) automatically.
3. Services connect to their respective databases using injected credentials and hostnames.

---

## Advantages of This Architecture

- **Modularity**: Each service is independent and can be developed, deployed, and scaled separately.
- **Scalability**: Kubernetes allows horizontal scaling by increasing Deployment replicas.
- **Resilience**: Kubernetes automatically restarts failed pods and handles service health checks.
- **Security**: Environment variables and secrets are separated from code.
- **Portability**: Docker containers ensure consistent behavior across development, staging, and production.
- **Database Automation**: SQL scripts automate initial setup, reducing manual intervention.
- **Observability**: Logs and monitoring metrics provide insight into system performance and errors.


# Kubernetes Full Set Up

---

## 1️⃣ Delete everything from the cluster

```powershell
# Delete all deployments, services, ingress, secrets, configmaps, PVCs
kubectl delete all --all
kubectl delete ingress --all
kubectl delete secret --all
kubectl delete configmap --all
kubectl delete pvc --all
kubectl delete pv --all
```
### Check that everything is gone

```powershell
kubectl get pods
kubectl get svc
kubectl get ingress
kubectl get secret
kubectl get configmap
```
## 2️⃣ Create Secrets for .env files

```powershell
kubectl create secret generic book-env --from-env-file=book_service/.env
kubectl create secret generic order-env --from-env-file=order_service/.env
kubectl create secret generic user-env --from-env-file=user_service/.env
```
### Check 
```powershell
kubectl get secret
```

## 3️⃣ Create ConfigMap for `init.sql`

```powershell
kubectl create configmap postgres-initdb --from-file=db/init.sql
```

### Check 

```powershell
kubectl get configmap
```

## 4️⃣ Build Docker images locally

```powershell
docker build -t book_service:latest ./book_service
docker build -t order_service:latest ./order_service
docker build -t user_service:latest ./user_service
```

## 5️⃣ Apply PostgreSQL Deployment & Service

```powershell
kubectl apply -f k8s/db-deployment.yaml
kubectl apply -f k8s/db-service.yaml
```

### Check the pod

```powershell
kubectl get pods -w
kubectl logs <postgres-pod-name>
```

- Wait until the Postgres pod is Running. You should see the CREATE DATABASE statements from init.sql.

## 6️⃣ Apply Microservices Deployments & Services

### Services (ClusterIP)

```powershell
kubectl apply -f k8s/book-service.yaml
kubectl apply -f k8s/order-service.yaml
kubectl apply -f k8s/user-service.yaml
```

### Deployments

```powershell
kubectl apply -f k8s/book-deployment.yaml
kubectl apply -f k8s/order-deployment.yaml
kubectl apply -f k8s/user-deployment.yaml
```

### Check pods

```powershell
kubectl get pods -w
```

## 7️⃣ Forward Method for Local Access

### 1️⃣ Forward user-service

```powershell
kubectl port-forward svc/user-service 8001:8001
```
- Access in browser: http://localhost:8001/docs

### 2️⃣ Forward book-service
```powershell
kubectl port-forward svc/book-service 8002:8002
```
- Access in browser: http://localhost:8002/docs

### 3️⃣ Forward order-service
```powershell
kubectl port-forward svc/order-service 8003:8003
```
- Access in browser: http://localhost:8003/docs

## Conclusion

This setup demonstrates a complete Kubernetes deployment of a microservices-based bookstore application. Using **Secrets** for environment variables, **ConfigMaps** for database initialization, **ClusterIP services** for internal communication, and **port-forwarding** for local access ensures a clean, secure, and manageable environment. PostgreSQL uses **emptyDir** volumes for temporary storage, and Docker images are built locally to streamline deployments. This architecture highlights Kubernetes advantages such as scalability, self-healing, centralized configuration, and observability, while maintaining simplicity for local development and testing.

