# Monitoring stack

Prometheus + Grafana + node_exporter, running as rootless Podman containers
(systemd quadlets) on **monitor01** (192.168.118.135, RHEL 10.3).

| Service | URL |
|---|---|
| Grafana | http://localhost:3000 (home: Fleet Overview) |
| Prometheus | http://localhost:9091 (9090 is Cockpit) |
| node_exporter | http://localhost:9100/metrics |

Monitored: monitor01 (192.168.118.135), monitor02 (192.168.118.128, Ubuntu 24.04), kali (192.168.118.133, Kali Rolling).

## Layout

```
prometheus/prometheus.yml           scrape targets (each with host/ip labels)
grafana/provisioning/               data source + dashboard provider
grafana/dashboards/                 fleet-overview, node-exporter-full, wiki
quadlets/*.container                Podman service definitions
```

`~/.config/containers/systemd/*.container` are symlinks to `quadlets/`, so the
running services use the files in this repo. The quadlets contain absolute paths
to `/home/isuamfonw/monitoring`; adjust them if you deploy elsewhere.

## Deploy on a new machine

```bash
git clone <repo> ~/monitoring
mkdir -p ~/.config/containers/systemd
ln -s ~/monitoring/quadlets/*.container ~/.config/containers/systemd/
systemctl --user daemon-reload
systemctl --user start node-exporter prometheus grafana
loginctl enable-linger $USER
```

## After changing something

- `prometheus.yml` → `systemctl --user restart prometheus`
- dashboards → Grafana reloads them within ~10 s
- `quadlets/*.container` → `systemctl --user daemon-reload && systemctl --user restart <name>`

Not in git: Grafana's database (users, passwords, UI settings) and Prometheus's
stored metrics; they live in Podman volumes `systemd-grafana-data` and
`systemd-prometheus-data`. Full docs are in the Grafana **Monitoring Wiki** dashboard.
