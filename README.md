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
- **Logging and monitoring** using service-specific log files and a structured codebase.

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
   - Database credentials and database names are injected using environment variables (`POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`) for flexibility and security.
   - Environment variables for all microservices are managed via **ConfigMaps** and **Secrets** for secure storage and injection.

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
  - Environment variables loaded from ConfigMaps and Secrets
- Kubernetes provides **self-healing**, automatically restarting failing pods.

### Services
- **ClusterIP services** enable internal communication between microservices.
- Each service exposes the container port internally to other services.
- No external ports are directly exposed; all external access is routed through **Ingress**.

### Ingress
- Ingress routes external HTTP traffic to the appropriate microservice based on URL paths.
- URL prefixes are mapped:
  - `/users` → User Service
  - `/books` → Book Service
  - `/orders` → Order Service
- Enables accessing all services through a single host (`localhost`) without exposing individual NodePorts.
- Provides path-based routing for clean and intuitive API access.

---

## Inter-service Communication

- Services communicate using Kubernetes **ClusterIP** service DNS names.
- Example:
  - `Order Service` calls `User Service` using the internal service name and port.
- Ensures all internal traffic is encapsulated within the cluster network for security and reliability.

---

## Environment Management

- **ConfigMaps** store all service-specific `.env` files.
- **Secrets** store sensitive information like database credentials.
- Kubernetes injects these configurations into the container environment at runtime.
- Provides separation of code and configuration, making the services portable and environment-agnostic.

---

## Database Initialization Workflow

1. PostgreSQL pod starts and mounts `init.sql` from ConfigMap.
2. SQL script creates all required databases (`book_db`, `user_db`, `order_db`) automatically.
3. Services connect to their respective databases using injected credentials and hostnames.

---

## Logging and Monitoring

- Each service maintains its own log file for debugging and auditing.
- Logs include:
  - API access information
  - Error messages
  - Operational messages like successful database operations
- Prometheus integration (project includes a `prometheus.yml`) can be used to monitor service metrics and health.

---

## Advantages of This Architecture

- **Modularity**: Each service is independent and can be developed, deployed, and scaled separately.
- **Scalability**: Kubernetes allows horizontal scaling by increasing Deployment replicas.
- **Resilience**: Kubernetes automatically restarts failed pods and handles service health checks.
- **Security**: Environment variables and secrets are separated from code.
- **Portability**: Docker containers ensure consistent behavior across development, staging, and production.
- **Centralized Routing**: Ingress allows all services to be accessed through a single host with path-based routing.
- **Database Automation**: SQL scripts automate initial setup, reducing manual intervention.
- **Observability**: Logs and monitoring metrics provide insight into system performance and errors.

---

## Key Highlights

- Full **microservices architecture** using FastAPI.
- Database automation using PostgreSQL and `init.sql`.
- Complete **Docker containerization** for each service.
- Orchestration and networking handled by Kubernetes.
- Internal communication via **ClusterIP services**.
- External access managed through **Ingress**.
- Environment variables and sensitive data managed with **ConfigMaps** and **Secrets**.
- Modular, scalable, resilient, and production-ready architecture.
