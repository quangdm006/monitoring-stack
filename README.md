# Monitoring Stack

Monitor Linux server resources using Prometheus, Grafana, and Node Exporter via Docker Compose.

## Stack
- **Prometheus** — metrics collection
- **Node Exporter** — Linux system metrics
- **Grafana** — visualization dashboard

## Usage

```bash
docker compose up -d
```

Access:
- Prometheus: http://localhost:9090
- Grafana: http://localhost:3000 (admin/admin)

## Dashboard
Import Grafana dashboard ID `1860` (Node Exporter Full).
