# Configuration and deployment

Follow [START_HERE.md](../START_HERE.md) locally. [API.md](API.md) defines every HTTP endpoint. This backend and the LiveKit media server are distinct services; deploying only Node does not host audio/video rooms.

## Environment values

| Setting | Purpose |
| --- | --- |
| HOST | Native default `127.0.0.1`; use `0.0.0.0` inside a bridge-networked container or on Fly.io |
| ROOM_PARTICIPANT_LIMIT | Emergency-room total capacity, default 5; integer 2–1000; applies to newly created rooms |
| PORT | Backend listening port; default and Docker configuration `8080` |
| FRONTEND_URL | Public Next.js origin used by the backend to generate office URLs; default development `http://localhost:3000`, explicitly set HTTPS in production |
| NODE_ENV | `development` locally, `production` on a real server |
| HOST_ACCESS_KEY | Independent host bearer secret, at least 32 characters, for invitation and emergency-call generation |
| INVITE_CREATOR_KEY | Legacy alias for HOST_ACCESS_KEY; if both are set they must match |
| BACKEND_API_KEY | Independent administrator bearer secret, at least 32 characters |
| INVITE_SIGNING_SECRET | Independent signing secret, at least 32 characters |
| LIVEKIT_URL | HTTP/HTTPS origin reached by the Node server for LiveKit API calls |
| LIVEKIT_WS_URL | WS/WSS origin reached directly by participant browsers |
| LIVEKIT_API_KEY | LiveKit API key matching its YAML configuration |
| LIVEKIT_API_SECRET | LiveKit API secret matching its YAML configuration |

Keep credentials in private environment values. Setup creates `.env` and `config/livekit.yaml` with restricted permissions and never overwrites existing credentials. Docker images exclude these files and receive settings at runtime. Production rejects the LiveKit development key, short LiveKit secrets, and a browser URL without WSS.

## Self-hosted Ubuntu deployment

Use a fresh deployment directory and provision DNS names for your Node API and LiveKit server. Generate production configuration once:

```bash
docker run --rm --user "$(id -u):$(id -g)" \
  -v "$PWD:/workspace" -w /workspace node:24-alpine node scripts/setup.js \
  --production --domain livekit.example.com
```

Replace the domain with yours. If files already exist, update them deliberately instead; setup refuses to overwrite them. The production YAML enables external-IP discovery and media TCP 7881 / UDP 7882.

Install/configure a host TLS reverse proxy and trusted certificates. Adapt `config/nginx.example.conf` with your real API/media domains and certificate paths. The template exposes emergency-call/invitation/join/health routes on the API domain and proxies media signaling with WebSocket upgrade support on the LiveKit domain. Administrator APIs are kept private. Provision certificates before enabling the TLS server blocks. The template applies rate limits to invitation and join requests.

Start the services:

```bash
docker compose -f compose.ubuntu.yaml up --build --detach --wait --remove-orphans
```

Allow public TCP 80/443 and media TCP 7881 / UDP 7882 in host and provider firewalls. Keep the backend's 8080 and LiveKit signaling's 7880 inaccessible directly from the public internet. The Ubuntu configuration uses host networking; firewall and binding rules matter. Configure TURN separately if participants on restrictive networks need it; this setup does not provision TURN.

Deploy Next.js separately with trusted HTTPS and server-only `LIVEKIT_BACKEND_URL=https://api.example.com`. Browsers connect directly to `wss://livekit.example.com` from the backend response. The Next.js server must reach the backend, and Node must reach LiveKit's HTTP API. Test two participants with different identities, remote audio, publisher/viewer access, reconnects and permissions before release.

## Node API on Fly.io, media on Ubuntu

Use this repository's Dockerfile for the Node API. Configure Fly's `internal_port` as `8080`, and runtime `HOST=0.0.0.0`, `PORT=8080`, `NODE_ENV=production`. Set backend/host/signing and LiveKit credentials as platform secrets. Use a reachable HTTPS LiveKit origin for `LIVEKIT_URL` and the browser-reachable WSS origin for `LIVEKIT_WS_URL`. On Fly, `127.0.0.1:7880` would refer to the Fly machine, not your Ubuntu server.

The supplied Ubuntu Nginx template hides administrator paths; the LiveKit API domain must accept the SDK's authenticated server API requests if Node runs remotely. Your reverse proxy must support that deployment arrangement. This repository does not currently include Fly provisioning configuration. Verify the provider's current pricing and deployment documentation before provisioning.

## Verification

`/health` checks the Node process only. `/api/ready` checks actual LiveKit API connectivity and needs the administrator bearer key. Docker uses the readiness endpoint for its health check. A 401 usually indicates the wrong type of key; a 502/503 upstream error calls for checking LiveKit reachability and matching credentials. See [API.md](API.md) for all validation and error details.
