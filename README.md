# docker-compose-stack
Docker Compose configurations for common infrastructure services.

## Stacks
| Directory | Services |
|-----------|---------|
| `elk/` | Elasticsearch + Logstash + Kibana |
| `monitoring/` | Prometheus + Grafana + Alertmanager |
| `tools/` | Portainer + Netdata + Uptime-Kuma |

## Usage
```bash
cd elk/ && docker-compose up -d
cd monitoring/ && docker-compose up -d
```
