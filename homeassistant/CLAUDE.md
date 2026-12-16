# Home Assistant

These notes cover the Kubernetes deployment only. Automations, scripts, dashboards, templates and naming conventions belong to the HA config directory, which is its own git repo (`danielgoepp/homeassistant`) with its own `CLAUDE.md`: `/mnt/k3s-prod-data/homeassistant` on the nodes, `/Volumes/k3s-prod-data/homeassistant` over SMB.

## Instances

| | prod | morgspi / mudderpi |
|---|---|---|
| kubectl context | `k3s-prod` | `k3s-morgspi` / `k3s-mudderpi` |
| Hostname | `homeassistant-prod.goepp.net` | `morgspi-ha.goepp.net` / `mudderpi-ha.goepp.net` |
| `/config` hostPath | `/mnt/k3s-prod-data/homeassistant` | `/k3s/homeassistant/config` |
| Network | `hostNetwork: true` | pod network |
| Privileges | `NET_ADMIN`, `NET_RAW` | `privileged: true` |
| Recorder | PostgreSQL (CNPG) | SQLite in `/config` |
| Zigbee | Zigbee2MQTT over MQTT | ZHA (`zigbee.db` in `/config`) |

- All three use the namespace and Deployment name `homeassistant`, so check the kubectl context before applying a manifest or restarting
- `manifests/homeassistant-lab.yaml` is for a separate lab cluster and uses the floating `stable` tag

## Pod

- `strategy: Recreate` with one replica: two HA instances must never share a `/config` directory
- The container runs as root. Running as non-root is not supported upstream and has been tried here without success (permissions, s6, Python dependency installs); don't add `runAsUser`
- This is the Container install type, so there are no add-ons. Mosquitto, Zigbee2MQTT, ESPHome, Matter server and the rest are separate deployments in this repo
- The prod hostPath has no `type`, so a missing share is not caught: HA would start on an empty directory and show onboarding. If that happens, check the mount on the node and don't complete onboarding

### hostNetwork (prod)

- Needed for mDNS discovery and the HomeKit bridge. `dnsPolicy: ClusterFirstWithHostNet` must stay with it, because integrations use `*.svc.cluster.local` names
- Every port HA opens is exposed on the node's IP, including 8123 (plain HTTP, bypassing Traefik) and 21064 (HomeKit bridge, set in `/config/homekit.yaml`; keep it in step with the manifest)
- The pod is not pinned, so its IP changes when it moves between nodes. Other services should use the hostname or the `homeassistant` Service, never a node IP

## Configuration outside the manifest

- **Reverse proxy**: the HTTP settings are no longer in `configuration.yaml`. HA migrated them to `.storage/http`, and they are edited in the UI. Don't add an `http:` block back. Trusted proxies:
  - prod: `192.168.0.0/16` (Calico pod network) and `10.1.11.0/24` (k3s nodes)
  - Remote Pis: `10.0.0.0/8` (covers the default k3s pod network, `10.42.0.0/16`)
  - A new instance returns 400 through Traefik until "Trust X-Forwarded-For" and the trusted proxies are set
- **Database (prod)**: `recorder.db_url` comes from `recorder_db_url` in `/config/secrets.yaml` and points at `homeassistant-prod-rw.cnpg-homeassistant.svc.cluster.local`. No Kubernetes Secret is mounted, so if the CNPG app password changes, `secrets.yaml` must be updated by hand
- **In-cluster integrations (prod)**, set in the UI by Service name:
  - Matter: `ws://matter-server.matter.svc.cluster.local:5580/ws`
  - OTBR: `http://otbr-rest.otbr.svc.cluster.local:8081` (Thread routing: `otbr/CLAUDE.md`)
  - Wyoming: `wyoming-{whisper,piper,openwakeword}.rhasspy.svc.cluster.local`
  - MQTT: `mosquitto-prod.goepp.net.`
- **Music Assistant** shows a node IP as its URL. That is expected: zeroconf discovery rewrites it to the address the server announces, so it follows the pod to a new node, and a Service name set by hand would be overwritten

## Related files in this repo

- `cnpg/manifests/cnpg-homeassistant-prod.yaml`: database cluster (2 instances), daily backup to Garage with 3-day retention, and its metrics scrape
- `victoriametrics/manifests/victoriametrics-vms-prod-vmagent.yaml`: scrapes `/api/prometheus` on prod and mudderpi (not morgspi), using long-lived HA tokens in Secrets. Which entities are exported on prod is decided by `/config/prometheus.yaml`
- `fluent-bit/helm/fluent-bit-prod-values.yaml`: strips ANSI colors from HA logs and joins multi-line tracebacks. It matches `kube.var.log.pods.homeassistant*`, so renaming the namespace breaks it

## Backups and restore

- HA writes a nightly backup to `/config/backups` and keeps the last few. On prod the recorder history is in PostgreSQL, so restoring it is a separate CNPG restore
- `.storage/` holds what can't be rebuilt from YAML: integrations, device and entity registries, users, and HomeKit pairings. Git tracks only `.storage/lovelace*`, so a clone of the config repo is not enough to restore from

## Checks

```bash
kubectl --context k3s-prod -n homeassistant logs deploy/homeassistant --tail=100
# Validate the YAML config before restarting
kubectl --context k3s-prod -n homeassistant exec deploy/homeassistant -- python -m homeassistant --script check_config -c /config
kubectl --context k3s-prod -n homeassistant rollout restart deploy/homeassistant
```
