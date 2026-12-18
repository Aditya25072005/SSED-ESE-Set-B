# SET B — ESE Question Paper SSED (AI316B)

## Task: Deployment of Fullstack Applications in Kubernetes

| Particular | Details |
|---|---|
| Task | Deployment and Monitoring of an Online Food Ordering System |
| Duration | 3 Hours |
| Maximum Marks | 100 |
| Questions | 2 (50 marks each) |

## General Instructions

1. Attempt both questions. Both questions are based on the **same Online Food Ordering application** supplied in the Set B starter project.
2. Use Minikube, Kind, or any available Kubernetes cluster.
3. Build and push application images to Docker Hub or another accessible container registry.
4. Use standard Kubernetes resources and YAML manifests. Do not use cloud-provider-specific services.
5. Use Ingress where available; otherwise use NodePort or `kubectl port-forward`.
6. Use the supplied Angular frontend, Java Spring Boot backend, and MySQL database as the application baseline.
7. You may modify the supplied source code and configuration to complete the tasks.
8. Submit source code, Dockerfiles, Kubernetes manifests, Prometheus configuration, Grafana dashboard export, screenshots, and a README containing commands and URLs.
9. **Fork the Repository:** Before cloning the starter project, students must fork the official Set A repository into their own GitHub account.

10. **Clone Your Fork:** Clone the forked repository to your local system. Do not directly clone the instructor's original repository.

11. **Work on Your Fork:** Complete all tasks, including Dockerfiles, Kubernetes manifests, Prometheus configuration, Grafana dashboard exports, and documentation, within your forked repository.

12. **Commit and Push:** Commit your changes regularly with meaningful commit messages and push them to your forked GitHub repository.

13. **Create a Pull Request:** Once all tasks are completed, create a Pull Request (PR) from your forked repository to the original instructor repository.

14. **PR Documentation:** Include your name, university roll number, deployment details, application URL, and a summary of completed tasks in the Pull Request description.

15. **Final Submission:** Submit the following on Moodle:
    - GitHub repository URL (forked repository).
    - Pull Request URL.
    - Completed project source code and configuration files.
    - Screenshots and evidence of successful deployment and monitoring.
    - README.md containing setup instructions, application URLs, and verification steps.

**Important:** Submission through a GitHub Pull Request is mandatory. Submissions without a valid Pull Request will be considered incomplete.

---

# Q1. Containerization and Kubernetes Deployment of the Online Food Ordering System (50 Marks)

## Scenario

A food delivery company wants to deploy an Online Food Ordering System. Customers can browse a sample menu, select food items, and place demo orders.

The supplied starter application contains:

- **Frontend:** Angular application.
- **Backend:** Java Spring Boot REST API.
- **Database:** MySQL configuration and service.
- **API endpoints:** `/api/menu`, `/api/orders`, `/health`, and `/actuator/prometheus`.

Your task is to containerize the application and deploy it on Kubernetes.

### Part A — Docker Containerization (10 Marks)

1. Review the supplied Angular and Spring Boot source code.
2. Create or optimize Dockerfiles for the Angular frontend and Spring Boot backend.
3. Use multi-stage builds to separate build-time and runtime environments.
4. Build and tag both images.
5. Push both images to Docker Hub or another accessible registry.
6. Configure the backend's MySQL connection using environment variables.

### Part B — Kubernetes Deployment (30 Marks)

Create and apply Kubernetes manifests to deploy the application.

1. Create a Namespace named `food-ordering`.
2. Create Deployments for frontend, backend, and MySQL.
3. Create ClusterIP Services for backend and MySQL.
4. Expose the frontend using Ingress or NodePort.
5. Create a ConfigMap for non-sensitive configuration such as database host, database name, and application port.
6. Create a Secret for MySQL credentials.
7. Create a PVC for MySQL data persistence.
8. Configure CPU and memory requests and limits for frontend and backend.
9. Configure liveness and readiness probes for the Spring Boot backend using `/health`.
10. Configure the backend to use Kubernetes Service DNS to connect to MySQL.
11. Verify that the frontend can retrieve the menu and submit a demo order through the backend.

### Verification

- `kubectl get pods -n food-ordering` shows the application Pods Running/Ready.
- `kubectl get svc -n food-ordering` shows the expected Services.
- `kubectl get pvc -n food-ordering` shows the database PVC Bound, where dynamic provisioning is available.
- The frontend is accessible through the configured URL or port-forward.
- The menu loads and a demo order request returns a successful response.

### Q1 Deliverables

- Angular and Spring Boot Dockerfiles.
- Docker image names and registry links.
- Namespace, Deployment, Service, ConfigMap, Secret, PVC, and Ingress/NodePort manifests.
- Screenshots or command output showing successful deployment.
- Application URL and test evidence for menu retrieval and demo order submission.

**Expected Outcome:** The Online Food Ordering frontend, backend, and MySQL database are containerized and deployed on Kubernetes, with working service connectivity, configuration, health probes, and persistent database storage.

### Q1 Marking Scheme

| Component | Marks |
|---|---:|
| Frontend and backend Dockerfiles/builds | 6 |
| Image tagging and registry push | 4 |
| Namespace, Deployments and Services | 10 |
| ConfigMap and Secret | 4 |
| MySQL PVC and persistence configuration | 4 |
| Ingress/NodePort and application connectivity | 4 |
| Resource requests/limits and health probes | 4 |
| Demonstration and deployment evidence | 4 |
| Documentation and submission quality | 4 |
| **Total** | **50** |

---

# Q2. Performance Monitoring, Dashboarding and Alerting for the Online Food Ordering System (50 Marks)

## Scenario

The Online Food Ordering System has been deployed successfully. The company wants to monitor API traffic, response latency, and server errors to ensure a responsive customer experience.

Continue working with the **same Online Food Ordering deployment from Q1**. Do not create a different application.

### Part A — Application Metrics and Prometheus (20 Marks)

1. Verify that the Spring Boot application exposes Prometheus-compatible metrics at `/actuator/prometheus`.
2. Ensure Spring Boot Actuator and the Micrometer Prometheus registry are enabled.
3. Configure Prometheus to scrape the backend Service in the `food-ordering` Namespace.
4. Verify that the backend scrape target is `UP`.
5. Execute and explain these PromQL queries. The metric names below are standard Micrometer HTTP server metric names; adapt them only if the deployed instrumentation differs.

**Query 1 — HTTP request rate**
```promql
sum(rate(http_server_requests_seconds_count[5m]))
```

**Query 2 — 95th percentile HTTP response latency**
```promql
histogram_quantile(
  0.95,
  sum by (le) (
    rate(http_server_requests_seconds_bucket[5m])
  )
)
```

**Query 3 — HTTP 5xx response rate**
```promql
sum(rate(http_server_requests_seconds_count{status=~"5.."}[5m]))
```

### Part B — Grafana Dashboard (15 Marks)

Connect Grafana to Prometheus and create a dashboard named **Food Ordering Application Performance**.

Include the following panels:

1. HTTP request rate over time.
2. 95th percentile HTTP response latency.
3. HTTP 5xx response rate.
4. Backend Pod availability or readiness, if kube-state-metrics is available.

For each panel, provide a meaningful title, correct query, and suitable visualization.

### Part C — Alerting (10 Marks)

Create one Grafana alert rule:

- Alert condition: 95th percentile HTTP response latency exceeds 1 second for 2 consecutive minutes.
- Use a minimum-traffic condition or explain how you avoid false alerts when there are no requests.
- Configure an alert evaluation interval and a meaningful rule name.
- Demonstrate the alert rule using a controlled test condition or simulated metric if necessary. External email delivery is not required.

### Part D — Verification and Documentation (5 Marks)

1. Demonstrate the Prometheus target status.
2. Demonstrate all dashboard panels with collected data.
3. Show the configured alert rule and its evaluation status.
4. Submit the Prometheus configuration, Grafana dashboard JSON export, screenshots, and PromQL queries.

### Q2 Deliverables

- Spring Boot metrics endpoint evidence.
- Prometheus scrape configuration.
- Three PromQL queries and their output screenshots.
- Grafana dashboard JSON export.
- Dashboard screenshots showing the required panels.
- Alert rule configuration and screenshot.
- Short README explaining how to reproduce the monitoring setup.

**Expected Outcome:** The deployed Online Food Ordering application is monitored through Prometheus, visualized in Grafana, and protected by a latency alert rule.

### Q2 Marking Scheme

| Component | Marks |
|---|---:|
| Spring Boot Actuator and Prometheus metrics | 6 |
| Prometheus scrape configuration and target verification | 6 |
| Three PromQL queries and interpretation | 8 |
| Grafana data source and dashboard panels | 15 |
| Alert rule configuration and demonstration | 10 |
| Documentation and evidence | 5 |
| **Total** | **50** |

---

## Examiner Notes

1. Students may use `kube-prometheus-stack` or manually deployed Prometheus and Grafana.
2. Prometheus must be able to reach the Spring Boot metrics endpoint through a Kubernetes Service or another documented in-cluster target.
3. Micrometer metric names and labels may vary with application versions and configuration. Accept equivalent working PromQL queries when students document the metrics exposed by their application.
4. Pod readiness metrics may require kube-state-metrics. If it is not available in the examination cluster, assess the application metrics panels and allow students to document the missing cluster-level exporter.
5. HPA is not required in this Set B paper.
6. Use the cluster's default StorageClass for PVC provisioning where available. If dynamic provisioning is unavailable, assess the PVC manifest and documented storage limitation fairly.
7. Award marks for working, verifiable configurations rather than the mere presence of YAML files.

---

## Implementation, Setup & Verification Guide

### 1. Student & Submission Details

- **Student Name:** Aditya Kumar
- **University Roll Number:** `202401100400016`
- **Forked Repository:** https://github.com/Aditya25072005/SSED-ESE-Set-B
- **Original Repository:** https://github.com/atindeRR/SSED-ESE-Set-B

### 2. Application Architecture & Endpoints

- **Frontend**: Angular 18 (`frontend/`) built as a multi-stage container with Nginx (`frontend/nginx.conf`), listening on port `80` and proxying `/api/` and `/actuator/` to `http://backend:8080`.
- **Backend**: Java 17 Spring Boot 3.3.5 (`backend/`) listening on port `8080`, exposing:
  - `GET /api/menu` (supports optional `?delayMs=<ms>` for controlled latency testing)
  - `POST /api/orders`
  - `GET /health` and `GET /api/health`
  - `GET /actuator/prometheus` (Micrometer Prometheus registry with HTTP histogram buckets enabled via `management.metrics.distribution.percentiles-histogram.http.server.requests=true`)
- **Database**: MySQL `8.4` configured via environment variables (`SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME`, `SPRING_DATASOURCE_PASSWORD`).

---

### 2. Q1 Part A — Docker Containerization & Docker Hub

Dockerfiles:
- Backend multi-stage build: [backend/Dockerfile](backend/Dockerfile) (`maven:3.9-eclipse-temurin-17` -> `eclipse-temurin:17-jre-alpine`, non-root `appuser`)
- Frontend multi-stage build: [frontend/Dockerfile](frontend/Dockerfile) (`node:20-alpine` -> `nginx:1.27-alpine`)
- Local Compose stack: [docker-compose.yml](docker-compose.yml) (uses `.env.example` variables)

Published Docker Hub images:
- Backend: `aditya252005/food-ordering-backend:1.0.0` (`aditya252005/food-ordering-backend:latest`) — https://hub.docker.com/r/aditya252005/food-ordering-backend
- Frontend: `aditya252005/food-ordering-frontend:1.0.0` (`aditya252005/food-ordering-frontend:latest`) — https://hub.docker.com/r/aditya252005/food-ordering-frontend

Build, tag, push, and local Compose verification commands:

```bash
# Build & tag
docker build -t aditya252005/food-ordering-backend:1.0.0 -t aditya252005/food-ordering-backend:latest ./backend
docker build -t aditya252005/food-ordering-frontend:1.0.0 -t aditya252005/food-ordering-frontend:latest ./frontend

# Push to Docker Hub (requires docker login)
docker push aditya252005/food-ordering-backend:1.0.0
docker push aditya252005/food-ordering-backend:latest
docker push aditya252005/food-ordering-frontend:1.0.0
docker push aditya252005/food-ordering-frontend:latest

# Verify locally with Docker Compose
docker compose up -d
curl http://localhost:8080/health
curl http://localhost:8081/api/menu
docker compose down -v
```

---

### 3. Q1 Part B — Kubernetes Deployment (`food-ordering` Namespace)

Manifests in `k8s/`:
- [k8s/00-namespace.yaml](k8s/00-namespace.yaml) — `food-ordering` namespace
- [k8s/01-configmap.yaml](k8s/01-configmap.yaml) — `food-config` (`SERVER_PORT`, `MYSQL_HOST`, `MYSQL_PORT`, `MYSQL_DATABASE`, `SPRING_DATASOURCE_URL` pointing to `mysql.food-ordering.svc.cluster.local:3306`)
- [k8s/02-secret.yaml](k8s/02-secret.yaml) — `food-secret` (`MYSQL_USER`, `MYSQL_PASSWORD`, `MYSQL_ROOT_PASSWORD`)
- [k8s/03-database-pvc.yaml](k8s/03-database-pvc.yaml) — `mysql-pvc` (`2Gi`, `ReadWriteOnce`, uses cluster default StorageClass `standard`)
- [k8s/04-database.yaml](k8s/04-database.yaml) — MySQL Deployment + `ClusterIP` Service (`mysql:3306`)
- [k8s/05-backend.yaml](k8s/05-backend.yaml) — Backend Deployment (requests/limits + `/health` liveness/readiness probes) + `ClusterIP` Service (`backend:8080`)
- [k8s/06-frontend.yaml](k8s/06-frontend.yaml) — Frontend Deployment (requests/limits) + `NodePort` Service (`frontend:80`, `nodePort: 30080`)
- [k8s/07-ingress.yaml](k8s/07-ingress.yaml) — `food-ordering-ingress` (`food-ordering.local` routing `/` -> `frontend:80` and `/api` -> `backend:8080`)

Deploy and verify:

```bash
kubectl apply -f k8s/00-namespace.yaml -f k8s/01-configmap.yaml -f k8s/02-secret.yaml \
  -f k8s/03-database-pvc.yaml -f k8s/04-database.yaml -f k8s/05-backend.yaml \
  -f k8s/06-frontend.yaml -f k8s/07-ingress.yaml

kubectl get pods,svc,pvc,ingress -n food-ordering

# Access Frontend via NodePort or port-forward
kubectl port-forward -n food-ordering svc/frontend 8081:80
# Open http://localhost:8081

# Verify APIs
curl http://localhost:8081/api/menu
curl -X POST http://localhost:8081/api/orders -H "Content-Type: application/json" \
  -d '{"items":[{"id":1,"name":"Margherita Pizza","price":249}]}'
```

---

### 4. Q2 — Prometheus, Grafana & Latency Alerting (`monitoring` Namespace)

Configuration files:
- [prometheus/prometheus.yml](prometheus/prometheus.yml) — Scrapes `backend.food-ordering.svc.cluster.local:8080/actuator/prometheus` (`job_name: food-ordering-spring`), `kube-state-metrics.monitoring.svc.cluster.local:8080`, and `localhost:9090`.
- [k8s/08-monitoring.yaml](k8s/08-monitoring.yaml) — Deploys `kube-state-metrics`, `prometheus` (`NodePort: 30090`), and `grafana` (`NodePort: 30030`) with provisioned Prometheus datasource, dashboard, and alert rule.
- [grafana/food-ordering-dashboard.json](grafana/food-ordering-dashboard.json) — Exported JSON for dashboard **Food Ordering Application Performance**.

Deploy and access URLs:

```bash
kubectl apply -f k8s/08-monitoring.yaml
kubectl get pods,svc -n monitoring

# Port-forward Prometheus & Grafana
kubectl port-forward -n monitoring svc/prometheus 9090:9090
kubectl port-forward -n monitoring svc/grafana 3000:3000
```

- **Frontend UI**: `http://localhost:8081` (port-forward) or `http://<minikube-ip>:30080`
- **Prometheus UI**: `http://localhost:9090` (Targets: `/targets`, Graph: `/graph`) or `http://<minikube-ip>:30090`
- **Grafana UI**: `http://localhost:3000` (Dashboard: **Food Ordering Application Performance**, Alerting -> Alert rules) or `http://<minikube-ip>:30030`

#### PromQL Queries & Metric Notes

Spring Boot 3.3.5 / Micrometer emits `http_server_requests_seconds` as a summary by default; enabling `management.metrics.distribution.percentiles-histogram.http.server.requests=true` in [backend/src/main/resources/application.properties](backend/src/main/resources/application.properties) exposes `http_server_requests_seconds_bucket` histograms so all three standard queries work unmodified:

1. **HTTP Request Rate**:
   ```promql
   sum(rate(http_server_requests_seconds_count[5m]))
   ```
2. **95th Percentile HTTP Response Latency**:
   ```promql
   histogram_quantile(0.95, sum by (le) (rate(http_server_requests_seconds_bucket[5m])))
   ```
3. **HTTP 5xx Error Rate** (returns empty vector / `0` when no 5xx responses have occurred):
   ```promql
   sum(rate(http_server_requests_seconds_count{status=~"5.."}[5m]))
   ```
4. **Backend Pod Availability / Readiness** (via `kube-state-metrics`):
   ```promql
   sum(kube_pod_status_ready{namespace="food-ordering", pod=~"backend-.*", condition="true"})
   ```

#### Grafana Alert Rule (`High Backend P95 Latency`)

- **Evaluation interval**: `30s`, **Pending duration (`for`)**: `2m`
- **Condition**: P95 latency (`$C`) `> 1` second **AND** minimum request rate (`$D`) `> 0.1` req/s (`$C > 1 && $D > 0.1`), with `noDataState: OK` and `execErrState: OK` to prevent false alerts during idle periods.
- **Controlled test command** (triggers `inactive -> pending -> firing` after 2 consecutive minutes):
  ```bash
  # Generate controlled >1s backend latency while port-forwarding svc/frontend on 8081
  for i in $(seq 1 120); do curl -s "http://localhost:8081/api/menu?delayMs=1600" >/dev/null & sleep 1; done
  ```

---

### 5. Verification Evidence & Screenshots

Captured screenshots in `screenshots/`:
1. [screenshots/01-frontend-ui.png](screenshots/01-frontend-ui.png) — Frontend UI (`Campus Eats`) loading menu from `/api/menu`
2. [screenshots/02-prometheus-targets.png](screenshots/02-prometheus-targets.png) — Prometheus Targets (`food-ordering-spring`, `kube-state-metrics`, `prometheus` all `UP`)
3. [screenshots/03-prometheus-promql.png](screenshots/03-prometheus-promql.png) — Prometheus Graph showing all 3 required PromQL queries
4. [screenshots/04-grafana-dashboard.png](screenshots/04-grafana-dashboard.png) — Grafana dashboard **Food Ordering Application Performance** (all 4 panels)
5. Grafana Alerting (`http://localhost:3000/alerting/list`) — **High Backend P95 Latency** (`> 1s` for `2m` with minimum-traffic guard, verified transitioning `inactive -> pending -> firing`)

