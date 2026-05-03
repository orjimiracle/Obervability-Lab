# Observability Lab with Nginx, Prometheus, and Grafana
![alt text](/images/web-view.png)
## Overview

This project documents the process of building a small observability lab using Docker Compose.

The goal was to understand how observability works by integrating:

* Nginx (web server)
* Prometheus (metrics collection)
* Grafana (dashboard visualization)
* Nginx Prometheus Exporter (metrics exporter)

This setup provides a practical introduction to how DevOps engineers monitor services.

---

# Architecture

```text
Browser
   ↓
Nginx
   ↓
Nginx Exporter
   ↓
Prometheus
   ↓
Grafana
```

---

# Project Structure

```text
observability-lab/
│
├── docker-compose.yml
├── prometheus.yml
├── nginx.conf
└── README.md
```

---

# Step 1 — Create Project Folder

```bash
mkdir observability-lab
cd observability-lab
```

---

# Step 2 — Create Docker Compose File

Create `docker-compose.yml`

```yaml
services:

  app:
    image: nginx
    ports:
      - "8051:80"
    volumes:
      - ./nginx.conf:/etc/nginx/conf.d/default.conf

  nginx-exporter:
    image: nginx/nginx-prometheus-exporter:latest
    command:
      - -nginx.scrape-uri=http://app:80/stub_status
    ports:
      - "9113:9113"
    depends_on:
      - app

  prometheus:
    image: prom/prometheus
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
    ports:
      - "9590:9090"

  grafana:
    image: grafana/grafana
    ports:
      - "3500:3000"
```

---

# Step 3 — Configure Nginx Metrics

Create `nginx.conf`

```nginx
server {
    listen 80;

    location / {
        root /usr/share/nginx/html;
    }

    location /stub_status {
        stub_status;
        allow all;
    }
}
```

---

# Step 4 — Configure Prometheus

Create `prometheus.yml`

```yaml
global:
  scrape_interval: 5s

scrape_configs:
  - job_name: "nginx"
    static_configs:
      - targets: ["nginx-exporter:9113"]
```

---

# Step 5 — Start the Stack

```bash
docker compose up -d
```

Verify containers:

```bash
docker ps
```

---

# Step 6 — Verify Services

Open the following:

* Nginx App: `http://localhost:8051`
* Prometheus: `http://localhost:9590`
* Grafana: `http://localhost:3500`
* Metrics Endpoint: `http://localhost:9113/metrics`

---
![alt text](/images/exposed-metrics.png)

# Step 7 — Verify Prometheus Scraping

Open Prometheus:

```text
http://localhost:9590
```

Navigate to:

```text
Status → Targets
```

Expected:

```text
nginx = UP

```
![alt text](/images/scrap-data.png)

---

# Step 8 — Connect Grafana to Prometheus

Inside Grafana:

1. Open Data Sources
2. Add Prometheus
3. Use URL:

```text
http://prometheus:9090
```

4. Save & Test

---

# Step 9 — Build Dashboard

Create dashboard panels using these metrics.

## Total Requests

```text
nginx_http_requests_total
```

## Active Connections

```text
nginx_connections_active
```

## Request Rate

```text
rate(nginx_http_requests_total[1m])
```

---

# Step 10 — Customize Nginx Homepage

Enter the container:

```bash
docker exec -it observability-lab-app-1 sh
```

Navigate:

```bash
cd /usr/share/nginx/html
```

Replace `index.html` with a custom page.

---

# Metrics You Learned

## Important Metrics

| Metric                    | Meaning                   |
| ------------------------- | ------------------------- |
| nginx_http_requests_total | Total requests handled    |
| nginx_connections_active  | Active client connections |
| nginx_connections_waiting | Idle connections          |
| nginx_connections_writing | Response writing state    |
| nginx_up                  | Exporter scrape success   |

---

# Key DevOps Lessons

* Docker volume mounting requires correct file vs folder mapping.
* Port conflicts occur when a host port is already in use.
* Exporters translate service metrics into Prometheus format.
* Prometheus scrapes metrics over time.
* Grafana visualizes metrics from Prometheus.
* Observability includes metrics, logs, and traces.

---

# Future Improvements

Possible additions:

* Add Loki for log aggregation
* Add Promtail for log shipping
* Add Node Exporter for server metrics
* Add Alertmanager for notifications
* Add Kubernetes deployment

---

# Technologies Used

* Docker Compose
* Nginx
* Prometheus
* Grafana
* Nginx Prometheus Exporter

---

# Outcome
![alt text](/images/Dashboard.png)

This project demonstrates how to:

* Deploy containers
* Expose metrics
* Configure monitoring
* Build dashboards
* Understand observability architecture


This setup can serve as a beginner DevOps monitoring portfolio project.
