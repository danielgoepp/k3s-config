# matter-server

- Runs the matter.js server (`ghcr.io/matter-js/matterjs-server`), which replaced `python-matter-server`. It serves the same WebSocket API on `:5580/ws`, so the Home Assistant Matter integration needs no changes.
- `hostNetwork: true` is required (Matter/Thread needs IPv6 and mDNS on the host network; bridge networking does not work).
- The container runs unprivileged as UID/GID 1000 with a read-only root filesystem. The data folder must be owned by 1000:1000.
- Data lives in `/mnt/k3s-prod-data/matterjs-server` (CephFS). The hostPath uses `type: Directory`, so the pod fails to start if the folder is missing instead of creating an empty one and starting a new fabric. Create the folder by hand on the share before the first deploy:
  `mkdir /mnt/k3s-prod-data/matterjs-server && chown 1000:1000 /mnt/k3s-prod-data/matterjs-server`
- The fabric credentials (`chip.json` and the `<number>.json` node file) cannot be recreated. If they are lost, every Matter device has to be re-paired, so this folder must be included in backups.
