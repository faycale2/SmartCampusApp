# SmartCampus App

SmartCampus is a school management application with a Spring Boot backend, an Angular frontend, and a MySQL database.

## Default Admin Credentials

An administrator account is created automatically on first startup:

| Field | Value |
|-------|-------|
| Email | `admin@school.com` |
| Password | `admin123` |
| Role | `ADMINISTRATOR` |

---

## Option 1: Run with Docker Compose

This is the easiest way to run the full stack locally. It starts MySQL, the backend, and the frontend together.

### Prerequisites

- [Docker](https://docs.docker.com/get-docker/) installed
- [Docker Compose](https://docs.docker.com/compose/install/) installed

### Steps

From the project root (`/home/lahcen/IdeaProjects/SmartCampusApp`):

```bash
# Build and start all services
docker compose up --build

# Or run in detached mode (background)
docker compose up --build -d
```

### Access the application

| Service | URL |
|---------|-----|
| Frontend (Angular) | http://localhost |
| Backend API (Spring Boot) | http://localhost:8090 |
| MySQL | localhost:3306 |

### Useful commands

```bash
# View logs
docker compose logs -f

# Stop all services
docker compose down

# Stop and remove volumes (deletes MySQL data)
docker compose down -v

# Restart a single service
docker compose restart backend
```

---

## Option 2: Run on Kubernetes

The Kubernetes manifests are in the `K8S/` directory. They deploy MySQL, the backend, and the frontend as separate Deployments with Services.

### Prerequisites

- A running Kubernetes cluster (e.g., Minikube, Kind, Docker Desktop, or a cloud K8s)
- `kubectl` configured and pointing to your cluster
- A StorageClass available for the MySQL PersistentVolumeClaim

### Steps

From the project root:

```bash
# 1. Apply the ConfigMap and Secret first
kubectl apply -f K8S/config/configmap.yaml
kubectl apply -f K8S/config/secret.yaml

# 2. Deploy MySQL (PVC, Deployment, Service)
kubectl apply -f K8S/MYSQL/mysql-pvc.yaml
kubectl apply -f K8S/MYSQL/mysql-deployment.yaml
kubectl apply -f K8S/MYSQL/mysql-service.yaml

# 3. Deploy the Backend
kubectl apply -f K8S/BACK/backend-deployment.yaml
kubectl apply -f K8S/BACK/backend-service.yaml

# 4. Deploy the Frontend
kubectl apply -f K8S/FRONT/frontend-deployment.yaml
kubectl apply -f K8S/FRONT/frontend-service.yaml
```

### Check that everything is running

```bash
kubectl get pods
kubectl get services
```

### Access the application

The services use `NodePort`, so you can access them via your cluster node IP:

| Service | NodePort | Access URL |
|---------|----------|------------|
| Backend API | `30090` | `http://<NODE_IP>:30090` |
| Frontend | `30091` | `http://<NODE_IP>:30091` |

Get the node IP with:

```bash
kubectl get nodes -o wide
# or for Minikube:
minikube ip
```

Example: if your node IP is `192.168.49.2`, the backend is at `http://192.168.49.2:30090` and the frontend at `http://192.168.49.2:30091`.

### Useful kubectl commands

```bash
# View all resources
kubectl get all

# View logs of a pod
kubectl logs -l app=smartcampus
kubectl logs -l app=smartcampus-frontend
kubectl logs -l app=mysql

# Delete everything
kubectl delete -f K8S/
```

---

## Project Structure

```
SmartCampusApp/
├── docker-compose.yml              # Docker Compose definition
├── Jenkinsfile                     # CI pipeline
├── SmartCampus-backend/            # Spring Boot backend (Java 17, Maven)
├── SmartCampus-frontend/           # Angular 19 frontend
├── K8S/
│   ├── config/                     # ConfigMap and Secret
│   ├── BACK/                       # Backend K8s manifests
│   ├── FRONT/                      # Frontend K8s manifests
│   └── MYSQL/                      # MySQL K8s manifests
└── uploads/                        # File uploads directory
```

---

## Notes

- The backend connects to MySQL using the `root` user with no password (Docker Compose) or via Kubernetes Secrets.
- CORS is enabled on the backend to allow the frontend to call the API.
- On Kubernetes, the backend service is exposed as `NodePort` on port `30090`.