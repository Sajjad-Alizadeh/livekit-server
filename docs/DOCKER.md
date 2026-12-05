# Docker operation

See [START_HERE.md](../START_HERE.md) for first-time configuration and the separate Next.js frontend.

Local startup (two services: backend and LiveKit):

```bash
docker compose up --build --detach --wait --remove-orphans
docker compose ps
curl --fail http://127.0.0.1:8080/health
```

The API listens on port 8080 inside the container and is published on loopback port 8080. LiveKit signaling is published on loopback 7880; media uses 7881/TCP and 7882/UDP. This local setup is for browsers on this computer.

```bash
docker compose logs --follow --tail=100 backend livekit
docker compose down
```

After editing source or `.env`, use `up --build --detach --wait` again. After changing LiveKit YAML, restart LiveKit as well:

```bash
docker compose restart livekit
```

Generate a code without installing the LiveKit binary:

```bash
docker compose exec -T backend node scripts/invite.js \
  --room demo --identity alice --name Alice --role publisher --ttl 900
```

For Ubuntu use the standalone production configuration:

```bash
docker compose -f compose.ubuntu.yaml up --build --detach --wait --remove-orphans
```

Prepare production environment values, DNS, TLS and firewall rules first; see [GUIDE.md](GUIDE.md). This file uses Linux host networking, with the backend on `127.0.0.1:8080`. It does not run a frontend container. The Nginx example forwards approved API paths to 8080 and LiveKit signaling to 7880.

If a port is allocated, check for another stack/process using 8080/7880/7881/7882. If startup fails because `.env` or `config/livekit.yaml` is missing, follow the setup step in START_HERE. If backend readiness fails, check LiveKit logs, connectivity and matching API credentials. Never print secrets in shared logs.
