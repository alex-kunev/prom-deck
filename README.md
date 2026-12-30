# PromWatch

A small observability project that runs a Docker Compose stack (Prometheus, node-exporter, cAdvisor, Grafana and Blackbox exporter) and sends the metrics to Grafana Cloud's free tier with `remote_write`.

**[View the live dashboard on Grafana Cloud](https://akkunev.grafana.net/public-dashboards/128908cdc8b04d7caa964c8dc4f33479)** (no sign-in needed). It shows new data only while the stack is running.

[![PromWatch overview dashboard in Grafana Cloud](docs/dashboard.png)](https://akkunev.grafana.net/public-dashboards/128908cdc8b04d7caa964c8dc4f33479)

## Overview

| Service | Port | What it does |
| --- | --- | --- |
| Prometheus | 9090 | Scrapes the exporters every 15 seconds, stores the metrics and forwards them to Grafana Cloud |
| node-exporter | 9100 | Host metrics such as CPU, memory and disk |
| cAdvisor | 8080 | Metrics for each running container |
| Blackbox exporter | 9115 | HTTP probes that check whether websites respond |
| Grafana | 3000 | Local dashboards |

On Docker Desktop (macOS or Windows), the host metrics describe Docker's Linux VM, not the computer itself.

## Installation

You need Docker with Docker Compose, and a Grafana Cloud account if you want to send metrics there.

1. Clone the repository:

   ```bash
   git clone https://github.com/alex-kunev/prom-watch.git prom-watch
   cd prom-watch
   ```

2. In `prometheus/prometheus.yml`, set the `remote_write` URL and username to the values from your own Grafana Cloud stack. To run only locally, remove the `remote_write` block and skip the next step.

3. Save your Grafana Cloud access token, with permission to write metrics, in `prometheus/grafana-cloud-token`. Git ignores this file, so the token stays out of the repository.

## Quick Start

```bash
docker compose up -d
```

Then open:

- Prometheus targets: <http://localhost:9090/targets>
- Grafana: <http://localhost:3000>

## Usage

- **Local Grafana:** add a Prometheus data source with the URL `http://prometheus:9090`. The data is kept in a Docker volume, so dashboards survive a restart.
- **Grafana Cloud:** metrics sent from this stack carry the label `source="mac-local"`, for example `up{source="mac-local"}`. Change it under `external_labels` in `prometheus/prometheus.yml`.
- **Dashboards:** import a file from `grafana/dashboards/` in Grafana under **Dashboards > New > Import**. Use `promwatch-overview.json` for normal use. Use `promwatch-overview-public.json` for a public link, because public dashboards don't support variables. It expects the data source ID `grafanacloud-prom`. Both files share a dashboard ID, so importing one replaces the other.
- **Websites to probe:** edit the targets of the `blackbox` job in `prometheus/prometheus.yml`. `probe_success` is 1 when a site responds correctly.
- **Apply configuration changes:** `docker compose restart prometheus`
- **Stop the stack:** `docker compose down`

## License

Released under the [MIT License](LICENSE).
