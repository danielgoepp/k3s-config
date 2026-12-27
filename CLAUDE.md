# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This repository contains Kubernetes manifests and Helm values for a k3s-based home infrastructure deployment running on a Proxmox cluster. The infrastructure includes home automation, monitoring, logging, and various self-hosted services.

## Architecture

### Core Infrastructure Components

**Network & Ingress**
- **Traefik**: Ingress controller deployed as DaemonSet with LoadBalancer service (10.1.11.51)
  - Custom TCP/UDP entry points: MQTT (1883), SMTP (587), Syslog UDP (1514), GELF UDP (12201), Syncthing (22000), Kubernetes API (6443), Matter WebSocket (5580)
  - Uses Traefik IngressRoute/IngressRouteTCP CRDs for routing
  - Wildcard TLS certificate managed via cert-manager (wildcard-goepp-net-tls)
- **MetalLB**: L2 load balancer providing IP pool 10.1.11.51-10.1.11.59
  - Node selectors target specific k3s nodes (k3s-prod-11, 12, 13, 15)
- **cert-manager**: Manages TLS certificates with Cloudflare DNS challenge
  - One Helm release per cluster, each with its own values file: `cert-manager/helm/cert-manager-{prod,morgspi,mudderpi}-values.yaml`
  - Every values file must keep `--dns01-recursive-nameservers=1.1.1.1:53,8.8.8.8:53` and `--dns01-recursive-nameservers-only=true`. Without them, DNS-01 zone discovery and propagation checks use the cluster's own resolver (split-horizon on prod, Tailscale MagicDNS on the remote Pis), and renewals stall. On mudderpi this showed up as Cloudflare API calls with an empty zone ID (`/zones//dns_records/...`), and the cert expired
  - The remote Pis use the built-in k3s Traefik; their Issuer and wildcard Certificate are in `traefik/manifests/cert-manager-wildcard-remote-pis.yaml` (namespace `kube-system`)
  - The chart reads the controller image tag from `image.tag`. `global.image` is not a chart key, so setting it there has no effect

**Storage & Data Persistence**
- Most applications use `hostPath` volumes pointing to `/mnt/k3s-prod-data/<app-name>`
- PostgreSQL databases managed by CloudNativePG (CNPG) operator
  - pgAdmin's server list is generated, not hand-maintained: `pgadmin/sync-cnpg-servers.sh` builds `servers.json` and the pgpass file from all CNPG `Cluster` resources and their `<cluster>-app` secrets, writes the `pgadmin-cnpg-servers` ConfigMap and `pgpassfile` Secret (referenced by the Helm values via `serverDefinitions.existingConfigmap`), and loads them into the running pod. Re-run it after adding or removing a CNPG cluster (`--dry-run` prints the generated JSON)
- Node affinity pins workloads to specific nodes for data locality

**Monitoring & Logging**
- **VictoriaMetrics**: Time-series database for metrics (InfluxDB v2 compatible endpoint)
  - Scrape targets use VictoriaMetrics CRDs (`VMPodScrape`, `VMNodeScrape`, etc.); the operator's Prometheus CRD converter is disabled, so `PodMonitor`/`ServiceMonitor` objects are ignored
  - Kubelet is scraped through the API server node proxy: cAdvisor (`cadvisor-metrics`) and PVC usage (`kubelet-volume-stats`, filtered to `kubelet_volume_stats_*`)
  - CNPG: each database cluster has a `VMPodScrape` for its instance pods, and `cnpg/manifests/cnpg-operator-monitor.yaml` scrapes the operator in `cnpg-system`
- **Telegraf**: Metrics collection from MQTT, SNMP, UPSd
- **Grafana**: Visualization (backed by PostgreSQL, uses VictoriaMetrics datasource plugin); anonymous access is disabled, so viewing dashboards requires signing in
- **Graylog**: Log aggregation (StatefulSet)
- **OpenSearch**: Graylog's search backend (Helm); `opensearch-exporter` publishes cluster health metrics, scraped through `prometheus.io/*` Service annotations and used by a Grafana alert
- **AlertManager**: Alert routing

### Home Automation Stack

- **Home Assistant**: Smart home platform with `hostNetwork: true` for mDNS/HomeKit support
- **Zigbee2MQTT**: Two instances (zigbee11, zigbee15), each using a network coordinator over TCP (port 6638), so the pods need no USB access or node pinning
- **Mosquitto**: MQTT broker with password authentication
- **ESPHome**: ESP device management
- **Matter server** (matter.js) and **OpenThread Border Router** (OTBR): Matter controller and Thread border router, both `hostNetwork: true`. OTBR drives a network-attached Thread radio over TCP and needs IPv6 sysctls in every k3s VM; see `otbr/CLAUDE.md`

### AI Agents

- **Hermes Agent**: Gateway (`nousresearch/hermes-agent`, namespace `hermes`) serving the browser Webapp at `hermes-prod.goepp.net` (9120) and the OpenAI-compatible API at `hermes-api-prod.goepp.net` (8642). Most settings live in `config.yaml`/`.env` on the data volume, not the manifest; see `hermes/CLAUDE.md`

### Data Pipeline

1. IoT sensors → MQTT (Mosquitto)
2. Telegraf subscribes to MQTT topics:
   - ESP-CO2 sensors
   - Acurite weather stations
   - Zigbee devices (via zigbee11/zigbee15 coordinators)
3. Telegraf processes data (topic parsing, pivoting, Starlark processors)
4. Output to VictoriaMetrics (InfluxDB v2 API) and back to MQTT for processed metrics
5. Grafana visualizes metrics from VictoriaMetrics

### Deployment Patterns

**Multi-Environment Support**
- Manifests use environment suffixes: `-prod`, `-morgspi`, `-mudderpi`
- Separate Helm values files per environment
- Different node selectors and hostPaths per environment

**Common Resource Patterns**
- New Deployments set `revisionHistoryLimit: 0` to minimize storage (most existing ones do)
- `strategy.type: Recreate` for stateful workloads
- `dnsConfig.options.ndots: "1"` on most Deployments to optimize DNS lookups (see DNS Configuration)
- Secrets often inline in manifests (use `.gitignore` to exclude `*-secrets.yaml`)

## Directory Structure

```
<service-name>/
├── manifests/          # Raw Kubernetes YAML manifests
│   └── <service>-<env>.yaml
└── helm/              # Helm values files
    └── <service>-<env>-values.yaml
```

Each top-level directory represents a service/application. Some use raw manifests, others use Helm charts with custom values.

App-specific notes go in `<service-name>/CLAUDE.md` (loaded only when working in that directory), not in this file.

## Common Commands

### Applying Configurations

```bash
# Apply a specific manifest. Name the context: homeassistant uses the same
# namespace and Deployment name on every cluster
kubectl --context <context> apply -f <service>/manifests/<manifest-file>.yaml

# Don't apply a whole manifests/ directory: it can hold variants for other
# clusters (homeassistant) or one-off Jobs (mongodb-restore.yaml)

# Install/upgrade Helm chart
helm upgrade --install <release-name> <chart-repo>/<chart> \
  --kube-context <context> \
  -f <service>/helm/<values-file>.yaml \
  --namespace <namespace> --create-namespace
```

### Checking Resources

```bash
# Get all resources in a namespace
kubectl get all -n <namespace>

# Check Traefik IngressRoutes
kubectl get ingressroute -A
kubectl get ingressroutetcp -A

# Check MetalLB IP pools
kubectl get ipaddresspools -n metallb-system

# View pod logs
kubectl logs -n <namespace> <pod-name> -f
```

## Key Configuration Details

### DNS Configuration
Most Deployments set `ndots: "1"` to prevent unnecessary DNS queries. Services are accessed via FQDN (e.g., `mosquitto-prod.goepp.net.`).

### Security & Secrets
- Secrets managed via inline YAML (gitignored via `*-secrets.yaml` patterns)
- Mosquitto reads its config from the hostPath `/mnt/k3s-prod-data/mosquitto/config`; the `mosquitto-config` ConfigMap is not mounted
- Grafana database credentials in Secrets referenced by environment variables

### Telegraf Data Processing
Telegraf uses advanced processors:
- **Topic parsing**: Extracts device/field tags from MQTT topic hierarchy
- **Pivot**: Transforms field tags into metric fields
- **Starlark**: Custom scripting for temperature conversion, sea level pressure calculation
- **Lookup**: Maps sensor names to target MQTT topics for feedback loops (e.g., remote temperature to Mitsubishi heat pumps)

### Node Selection & Affinity
- MetalLB L2Advertisement uses node selectors for IP pool availability
- Check node labels: `kubectl get nodes --show-labels`

## Integration Points

- **Ansible (AWX)**: Automation platform for infrastructure configuration management
- **Home Assistant → MQTT → Telegraf → VictoriaMetrics**: Smart home metrics pipeline
- **Zigbee2MQTT → MQTT → Home Assistant**: Zigbee device integration
- **Thread devices → OTBR → IPv6 → Matter server → Home Assistant**: Matter-over-Thread devices
- **cert-manager → Cloudflare**: Automated DNS-01 challenge for wildcard certificates
- **Traefik → Services**: All HTTP/HTTPS ingress routing via IngressRoute CRDs

## Notes for Claude

- When calling `mcp__homeassistant__ha_get_logs`, ask for only what you need: set a low `limit` (start around 20), filter with `entity_id`, `search`, `integration` or `level`, and use a short `hours_back` or `start_time`/`end_time` window. Keep `compact` on, and widen only if the answer isn't there
- Read each `mcp__homeassistant__ha_get_skill_guide` file at most once per session, and only the reference files the current task needs. Reuse what is already in context. Re-read a file only if its content is no longer in context, or if a write call rejects the `BestPracticeKey` as missing or expired (one file is enough to get a new key)
