# Hermes Agent

`manifests/hermes-prod.yaml` runs `nousresearch/hermes-agent` as `gateway run` (one replica, `Recreate`; never run two gateways on the same data directory). State lives in the hostPath `/mnt/k3s-prod-data/hermes`, mounted at `/opt/data`. The directory must exist before the pod starts (no `DirectoryOrCreate`).

## Startup and permissions

- The image starts as root under s6-overlay `/init`. Its setup hook fixes ownership of `/opt/data` (the hermes user is UID 10000), seeds `config.yaml`/`.env`/`SOUL.md` on first boot, then drops to `hermes` for the gateway. This is the supported path; don't set `runAsUser`. Use `HERMES_UID`/`HERMES_GID` to change file ownership instead
- `kubectl exec ... hermes <cmd>` drops to the hermes user automatically, so files it writes stay readable by the gateway
- First boot syncs dependencies and bundled skills for 2+ minutes. The `startupProbe` (GET `/health` on 8642, up to 5 min) covers this

## Configuration: manifest vs data volume

- The manifest sets only `API_SERVER_ENABLED`, `API_SERVER_HOST=0.0.0.0` (default is loopback, unreachable from the Service) and `API_SERVER_KEY` from the Secret `hermes` (`manifests/hermes-secrets.yaml`, gitignored)
- Hermes loads `/opt/data/.env` with override, so any uncommented `API_SERVER_*` line there silently beats the manifest. `hermes setup` may write one; keep the `.env` copy commented out
- Everything else is in `/opt/data/config.yaml`:
  - `webapp:` enables the Webapp (`host: 0.0.0.0`, `port: 9120`, `public_url: https://hermes-prod.goepp.net`). It runs inside the gateway; there are no env vars for it. Use it rather than the deprecated standalone dashboard (`HERMES_DASHBOARD=1`, 9119)
  - `dashboard.trusted_proxies: ["192.168.0.0/16"]` (Calico pod network) lets Hermes trust Traefik's `X-Forwarded-*` headers. The Webapp's listener reads this from the `dashboard:` section despite the name
  - `dashboard.basic_auth` holds the Webapp login (set with `hermes webapp password`). A non-loopback Webapp refuses to start without an auth provider
  - `terminal.backend: "local"`: there is no Docker daemon in the pod, so the image's `docker` sandbox backend can't work. Explicit `terminal` keys override `TERMINAL_ENV` in `.env`
  - `browser.chromium_args: ["--disable-dev-shm-usage"]` instead of a larger `/dev/shm` volume

## Known log noise

- `GPT-Live: the ChatGPT sign-in is unavailable (AuthError)`: the Webapp's voice status check probes every realtime engine even though `voice.voice_chat_mode` is `chained`. Harmless without an OpenAI credential
- `API server is network-accessible (0.0.0.0) AND the terminal backend is 'local'`: expected. Anyone with the API key can run commands in the pod
