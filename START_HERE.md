# Start the backend and your separate Next.js app

This repository runs two Docker services: the Node API on **8080**, and the LiveKit media server on **7880** (plus media ports 7881/TCP and 7882/UDP). Your Next.js application is a separate project, usually on port 3000. You do not need to install the LiveKit binary locally.

## 1. Generate configuration once

With Docker and Docker Compose available, run from this repository:

```bash
docker run --rm --user "$(id -u):$(id -g)" \
  -v "$PWD:/workspace" -w /workspace node:24-alpine node scripts/setup.js
```

This creates private `.env` and `config/livekit.yaml` files with matching random credentials. It intentionally refuses to overwrite existing files. **If both files already exist, skip this step.**

The backend `.env` includes:

```dotenv
HOST=127.0.0.1
PORT=8080
NODE_ENV=development
FRONTEND_URL=http://localhost:3000
BACKEND_API_KEY=<random administrator key>
INVITE_SIGNING_SECRET=<random invitation signing secret>
HOST_ACCESS_KEY=<random host key for invitation generation>
LIVEKIT_URL=http://127.0.0.1:7880
LIVEKIT_WS_URL=ws://127.0.0.1:7880
LIVEKIT_API_KEY=<matching LiveKit API key>
LIVEKIT_API_SECRET=<matching LiveKit API secret>
```

Use actual generated values, not these placeholders. Compose overrides HOST and LIVEKIT_URL for internal Docker networking. Older `.env` files using `INVITE_CREATOR_KEY` still work; rename that setting to `HOST_ACCESS_KEY` when convenient. If both names are present, their values must match. Do not commit either generated file.

## 2. Start the backend and media server

```bash
docker compose up --build --detach --wait --remove-orphans
docker compose ps
curl --fail http://127.0.0.1:8080/health
```

Expected response: `{"status":"ok"}`. Both services should be running and the backend should be healthy. `--remove-orphans` removes the former React web container if it remains from an older setup.

For logs and shutdown:

```bash
docker compose logs --tail=100 backend livekit
docker compose down
```

After changing `.env` or source code, rerun the `up --build` command to recreate containers. A plain `docker compose restart` does not reload changed environment values.

## 3. Configure and start Next.js

In your separate Next.js project, set `.env.local`:

```dotenv
LIVEKIT_BACKEND_URL=http://127.0.0.1:8080
LIVEKIT_HOST_ACCESS_KEY=<same value as backend HOST_ACCESS_KEY>
```

Then implement the server proxy routes and client meeting flow described in [the API reference](docs/API.md). Give your coding assistant that file and [the Next.js implementation prompt](docs/NEXTJS_PROMPT.md).

Install that project's dependencies using its package manager, then run its development script, for example:

```bash
npm install
npm run dev
```

Open the URL printed by Next.js (normally `http://localhost:3000`). The backend URL on 8080 is an API, not the frontend page.

## 4. Start an ambulance call

Apply [the Next.js prompt](docs/NEXTJS_PROMPT.md) in your separate frontend project. The operator then sees **Contact central office**, without room/name/key fields.

1. Clicking the button sends `{}` to the Next.js call route. Its server forwards to `POST /api/emergency/calls` using the privately configured host key.
2. The backend generates a private room, operator credentials and an office invitation. The operator connects using the returned credentials.
3. Display the backend-provided `office.url` and show **Waiting for central office — share the call link**. Copy/share the link by SMS; use `office.smsText` for its message. This does not send SMS automatically.
4. Opening the link starts office redemption through `/api/join` and connection automatically. If the browser requires an action for microphone/playback, show one **Join / Enable audio** button. No name/room/key form.
5. Show the connected state only after the office identity actually appears in the room.

The office link expires after 15 minutes and grants access to whoever possesses it. This version does not notify the office or provide an incoming-call dashboard. Staff identities are not authenticated by this shortcut; restrict deployment to authorized access before operational use. The generic invitation APIs/CLI remain available for other workflows; see [API.md](docs/API.md).

Different operators can repeat this simultaneously: every call has its own room and office link.

## 5. Production

Set backend `FRONTEND_URL=https://your-nextjs-domain.example` to the real public Next.js origin, then recreate the backend container. The default localhost link works on this computer only.

See [the deployment guide](docs/GUIDE.md). Configure trusted HTTPS for Next.js/backend and WSS for LiveKit. Set the Next.js backend URL to your deployed backend URL. If the Node API runs on Fly.io, its internal listening port must be 8080 and HOST must be `0.0.0.0`; the Ubuntu media server remains separate. Both the Node service and participant browsers must be able to reach their configured LiveKit endpoints.


Room capacity is configured in the backend `.env` with `ROOM_PARTICIPANT_LIMIT=5` (integer 2–1000, includes the ambulance operator). Change it and run `docker compose up --detach --build --wait` to recreate the backend. This applies to newly created emergency rooms; existing rooms retain their original limits. The generic administrator room-creation API still accepts its own `maxParticipants` value.

Capacity alone does not give a shared office link separate participant identities: this link still represents one office participant. Reusing it can replace that participant. Additional simultaneous people need separate identities/invitations.
