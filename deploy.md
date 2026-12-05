# Deploy on Ubuntu

The Ubuntu Compose stack runs the Node API and LiveKit on one server. Deploy the Next.js frontend separately. Run the commands below from the repository root on the server.

## 1. Set up production configuration

Install Docker Engine with the Compose plugin and Nginx. Point your API and LiveKit DNS records at the server's public IP. Replace the example domains below with your real domains.

On a fresh server checkout, generate `.env` and `config/livekit.yaml` together:

```bash
docker run --rm --user "$(id -u):$(id -g)" \
  -v "$PWD:/workspace" -w /workspace node:24-alpine node scripts/setup.js \
  --production --domain livekit.example.com
```

Keep both files private. On redeploy, reuse the existing production pair so the credentials still match.

In the backend `.env`, confirm these values and keep the generated secrets:

```dotenv
NODE_ENV=production
FRONTEND_URL=https://calls.example.com
LIVEKIT_WS_URL=wss://livekit.example.com
```

`NODE_ENV=development` in `.env.example` is for local use with HTTP and WebSocket URLs on loopback. Use `production` on the server. The Ubuntu Compose file also sets it explicitly. Production requires WSS for LiveKit, rejects development LiveKit credentials, and requires an HTTPS `FRONTEND_URL` when set. Set `FRONTEND_URL` to enable emergency calls.

## 2. Configure HTTPS and the firewall

Copy the Nginx template to `/etc/nginx/sites-available/livekit` and replace the API and LiveKit domains and TLS certificate paths. Obtain trusted certificates, then symlink the file into `/etc/nginx/sites-enabled/` and run `sudo nginx -t` followed by `sudo systemctl reload nginx`. Nginx forwards the API to `127.0.0.1:8080` and LiveKit signaling to `127.0.0.1:7880`. [Nginx template](config/nginx.example.conf)

Allow inbound TCP `80`, `443`, `7881` and UDP `7882` in the server and cloud firewalls. TCP `7881` and UDP `7882` carry LiveKit media. Keep `8080` and `7880` private. [LiveKit firewall reference](https://docs.livekit.io/transport/self-hosting/ports-firewall/)

## 3. Start and verify

```bash
npm run docker:up
npm run docker:ps
curl --fail https://api.example.com/health
```

The backend should be healthy and `/health` should return `{"status":"ok"}`. `docker:up` builds the backend and waits for its LiveKit readiness check.

Use `npm run docker:logs` to follow logs and `npm run docker:down` to stop the stack. To deploy a new revision or apply backend `.env` changes, run `npm run docker:up` again.

The npm wrappers require Node.js and npm on the host. For a Docker-only host, use the corresponding `docker compose -f compose.ubuntu.yaml` commands:

```bash
docker compose -f compose.ubuntu.yaml up --build --detach --wait
docker compose -f compose.ubuntu.yaml ps
docker compose -f compose.ubuntu.yaml logs --follow --tail=100
docker compose -f compose.ubuntu.yaml down
```

## 4. Connect the frontend

In the Next.js deployment, set `LIVEKIT_BACKEND_URL=https://api.example.com` and set the server-only `LIVEKIT_HOST_ACCESS_KEY` to the backend's `HOST_ACCESS_KEY`. Keep the key out of `NEXT_PUBLIC_` variables. Open the HTTPS frontend, start a call, and join its office link from a second device to confirm audio works.
