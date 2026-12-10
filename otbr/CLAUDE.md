# otbr

OpenThread Border Router (`bnutzer/otbr-tcp`) for the SLZB-06 (CC2652P) flashed with Thread RCP firmware. `otbr-agent` reaches the radio over TCP (Spinel on port 6638) through socat, so the pod is not tied to a machine with a USB device. matter-server does not talk to the radio: it reaches Thread devices over IPv6, routed through OTBR.

## Environment layers

"Host" is ambiguous here, so these notes name the layer each time:

1. **Proxmox host**: the hypervisor. Its Linux bridge (e.g. `vmbr0`) connects the VMs to the LAN at layer 2. It does not route the Thread traffic and needs no sysctls.
2. **k3s VM** (`k3s-prod-11`, `12`, `13`, `15`): Ubuntu VMs on Proxmox, each a k3s node. The LAN interface inside the VM is `eth0`.
3. **k3s**: the Kubernetes cluster running on those VMs.
4. **Pod/container**: OTBR, matter-server and Home Assistant all use `hostNetwork: true`. In this setup "host network" means the **k3s VM's** network namespace, not the Proxmox host's. `wpan0`, the routes, and the sysctls below all live in the k3s VM.

## Radio

- SMLIGHT "Thread to remote OTBR" mode (SLZB web UI → Mode), supported on all SLZB coordinators.
- Serial settings per SMLIGHT: baud 460800, hardware flow control **off**. The image enables flow control by default (`OTBR_RCP_ADDITIONAL_ARGS=&uart-flow-control`), so the manifest sets that variable to an empty string.

## Pod

- `OTBR_BACKBONE_IF=eth0`: the k3s VM's LAN interface. OTBR sends router advertisements and mDNS on it and creates the `wpan0` TUN interface in the k3s VM.
- Runs with `NET_ADMIN`/`NET_RAW` only, not privileged. `/dev/net/tun` is in containerd's default device allowlist (the `tun` module must be available in the k3s VM kernel; Ubuntu has it).
- `OTBR_LOG_LEVEL_INT=5` (notice). The image default is 6 (info), which logs every Thread packet received (~19k lines/hour into Graylog) and set off the high-log-volume alert. Level 5 keeps warnings and notices such as `NoAck`/`ChannelAccessFailure` send failures and TREL peer address changes.
- `strategy: Recreate`: two `otbr-agent` instances must never drive the same radio.
- Data lives in `/mnt/k3s-prod-data/otbr`, mounted at `/var/lib/thread`. It holds the active dataset (network key, PAN ID, channel). If it is lost, OTBR forms a new Thread network and every Thread device has to be re-paired, so this folder must be included in backups. The hostPath uses `type: Directory`, so create it before the first deploy.
- The REST API on 8081 has no authentication and is reachable on the k3s VM's IP. The Home Assistant OTBR integration uses it, through the `otbr-rest` Service.
- **Home Assistant OTBR integration URL:** `http://otbr-rest.otbr.svc.cluster.local:8081`. Use the Service name, not a node IP, because the pod is not pinned and can move between k3s VMs. This resolves from HA because HA runs with `dnsPolicy: ClusterFirstWithHostNet`.

## Routing (k3s VM sysctls)

Nothing is pinned. OTBR advertises a route to the Thread prefix in its router advertisements on the LAN, and whichever k3s VM runs matter-server or Home Assistant learns it from there. Every k3s VM therefore needs these sysctls (for example in `/etc/sysctl.d/60-otbr.conf`):

```ini
net.ipv6.conf.all.forwarding = 1
net.ipv6.conf.eth0.accept_ra = 2
net.ipv6.conf.eth0.accept_ra_rt_info_max_plen = 64
net.ipv6.conf.eth0.accept_ra_from_local = 1
```

- `forwarding = 1` is needed in whichever k3s VM runs OTBR.
- With forwarding on, the kernel ignores router advertisements unless `accept_ra = 2`.
- `accept_ra_rt_info_max_plen = 64` lets a k3s VM accept the /64 route OTBR advertises.
- `accept_ra_from_local = 1` covers OTBR and matter-server landing on the same k3s VM.

Check: in the k3s VM running matter-server, `ip -6 route show proto ra` should show `fd…::/64 via fe80::… dev eth0` for the Thread prefix, with OTBR's k3s VM as the `via` address. A `fd…::/64` route without `via` is an on-link LAN prefix, not a Thread route. Routes `via` other addresses belong to other border routers (the HomePods run their own Apple Thread network).

## Thread network

- OTBR is a router in the **Apple Thread network** (`MyHome3551370`, extended PAN ID `0abbb5fa71544baf`) shared with the HomePods. This is deliberate:
  - iOS commissions Matter devices onto the Apple network whenever HomePods (Apple border routers) are present, even if HA prefers a different network. A separate HA network would stay empty when pairing from an iPhone.
  - A Thread network is defined by its dataset, not by any one device. OTBR holds the dataset in its data folder, so when the HomePods are removed it carries on as leader and devices stay on the same network without re-pairing. Keep some mains-powered Thread devices around as routers so the mesh still covers the house.
- Check with the REST API: `/node/state` (`router` or `leader`; `child` briefly after joining), `/node/network-name`, `/node/ext-panid`. Do not fetch `/node/dataset/active` into logs or chat: it contains the network key.
- When the Home Assistant OTBR integration is added, HA pushes its **preferred** Thread dataset to the border router, but only if the border router has no active dataset yet. To move OTBR to a different network: set that network as preferred in HA (Thread → Configure), delete the OTBR integration, factory-reset OTBR (`curl -X DELETE http://<otbr>:8081/node`), re-add the integration (URL above), then run Sync Thread Credentials on the phone. Thread → OTBR ⋮ → Reset border router instead forms a **new** network.
- After a reset, the border router's mDNS name changes (it ends in its new extended address) and the old `_meshcop._udp` record is not withdrawn. Caches (HA, Macs, HomePods) keep showing the old name with the old network for up to ~75 minutes. A direct query (`dig -p 5353 @224.0.0.251 _meshcop._udp.local PTR`) shows only what is live.
- `Firewall - failed to update ipsets` / `ipset flush otbr-ingress-allow-dst-swap` errors in the log are harmless: the image does not set up OTBR's optional ingress filter ipsets. Routing works without them.
- The SLZB-06 runs TI's early-access Thread 1.4 RCP firmware (`thread-v1.4-ti-1.0-ea-1.0`). Suspect it first if the radio link is unstable.

## Proxmox layer

Router advertisements and mDNS between the k3s VMs and the rest of the LAN pass through the Proxmox bridge, so it must forward IPv6 multicast:

- If the Proxmox firewall is enabled on the VM NICs, it must allow ICMPv6 (router advertisements, neighbor discovery) and mDNS (UDP 5353).
- Linux bridge multicast snooping (`/sys/class/net/vmbr0/bridge/multicast_snooping`) can drop IPv6 multicast when there is no MLD querier on the LAN. If commissioning or discovery is flaky, check this first.
