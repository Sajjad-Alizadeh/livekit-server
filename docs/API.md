# Backend API reference for the Next.js application

Local base URL: `http://127.0.0.1:8080`. Production: your backend HTTPS URL.
All POST bodies must be JSON objects with `Content-Type: application/json`.
All responses are JSON, except HEAD responses have no body. Responses use `Cache-Control: no-store`.

## Authentication

| Access | Header | Where to use |
| --- | --- | --- |
| Public | No Authorization header | `/`, `/health`, `/api/join` |
| Host | `Authorization: Bearer <HOST_ACCESS_KEY>` | `POST /api/invitations`, `POST /api/emergency/calls` |
| Administrator | `Authorization: Bearer <BACKEND_API_KEY>` | `/api/ready`, `/api/rooms`, `/api/token` |

The backend reads `HOST_ACCESS_KEY` from its private environment and validates it with a timing-safe comparison. Use an independent random value of at least 32 characters. Setup generates it automatically. `INVITE_CREATOR_KEY` remains a supported legacy name; if both names are supplied they must match. Without either key, invitation creation returns 503. Host keys cannot administer rooms; administrator keys cannot create invitations.

Never hardcode real keys in source, commit `.env`, or place keys in `NEXT_PUBLIC_*` variables. The backend does not provide an endpoint to retrieve secrets. It does not implement user accounts, login, or host sessions.

## All routes

| Method | Path | Authentication | Success |
| --- | --- | --- | --- |
| GET / HEAD | `/` | Public | 200 |
| GET / HEAD | `/health` | Public | 200 |
| POST | `/api/invitations` | Host | 201 |
| POST | `/api/emergency/calls` | Host (Next.js server supplies it) | 201 |
| POST | `/api/join` | Invitation in body | 200 |
| POST | `/api/token` | Administrator | 200 |
| GET | `/api/rooms` | Administrator | 200 |
| POST | `/api/rooms` | Administrator | 201 |
| GET | `/api/ready` | Administrator | 200 |

### POST /api/emergency/calls — start an ambulance/office call

This is the preferred emergency UX endpoint. The operator enters no host key, room name, participant name, role or expiry. The backend also generates the complete office URL and SMS text using its configured FRONTEND_URL. Next.js supplies the host bearer key from server-only configuration; the browser sends only `{}` to its same-origin call route.

Backend request: `POST /api/emergency/calls`, `Authorization: Bearer <HOST_ACCESS_KEY>`, JSON body `{}`. All extra fields are rejected with 400. An empty HTTP body is invalid: send the JSON object.

201 response (IDs, code and expiry below are examples):

```json
{
  "callId": "dd70a981-7bd3-4325-8d7e-e097784607d0",
  "room": "emergency-dd70a981-7bd3-4325-8d7e-e097784607d0",
  "caller": {
    "token": "<livekit-jwt>",
    "serverUrl": "ws://127.0.0.1:7880",
    "expiresIn": 600,
    "room": "emergency-dd70a981-7bd3-4325-8d7e-e097784607d0",
    "identity": "ambulance-dd70a981-7bd3-4325-8d7e-e097784607d0",
    "canPublish": true
  },
  "office": {
    "invitation": "<signed-office-invitation>",
    "url": "https://calls.example.com/office#invitation=<signed-office-invitation>",
    "smsText": "Ambulance call: https://calls.example.com/office#invitation=<signed-office-invitation>",
    "identity": "office-dd70a981-7bd3-4325-8d7e-e097784607d0",
    "expiresAt": 1900000000
  }
}
```

Each request creates a different room with `maxParticipants: roomParticipantLimit` (default 5, from `ROOM_PARTICIPANT_LIMIT`) and `emptyTimeout: 300`. The backend assigns display names `Ambulance operator` and `Central emergency office`. Both can publish and subscribe; neither receives administration grants. These labels are assigned roles, not verified staff identities. Client fields cannot select an existing room or arbitrary identity. A LiveKit failure returns 502 rather than successful call credentials. Concurrent requests generate independent rooms, identities and office links. Multiple calls may be active at the same time, subject to the media server/network capacity.

Use `caller` credentials to connect the operator. Display/copy/share the returned `office.url` unchanged, and use `office.smsText` for the SMS composer or platform share sheet. Next.js must not generate the URL itself. The backend generates this format:

```text
https://your-nextjs-app.example/office#invitation=<URL-encoded-office-invitation>
```

Share that link by SMS using the operator device or an existing communication channel. The backend returns SMS text but does not send SMS, select recipients, or report SMS delivery. A composer opening is not evidence a message was sent. The office page reads the fragment in a client component, removes it from the address bar with `history.replaceState`, and keeps the code only in memory. A fragment avoids sending the code in the initial HTTP request. Opening the office page should redeem the invitation via `/api/join` and attempt to connect automatically. Show a single **Join / Enable audio** action if browser media permissions/autoplay require it; do not ask for a name, room or key. Avoid redemption during SSR or GET link previews. Do not put an ambulance caller token in the link or include tracking scripts on this page. Reloading after the fragment has been removed requires reopening the original link.

The office invitation lasts 900 seconds. The initial ambulance token lasts 600 seconds, so establish the operator connection promptly. This endpoint does not send a notification, maintain an incoming-call queue, or persist call status. Display **Waiting for central office — share the call link** until the returned office identity is observed in the LiveKit room. Display **Connected to central office** only when that participant is actually present, and update on its departure/reconnecting state. Microphone publishing/playback readiness is distinct from participant presence.

The office link is a reusable bearer capability until expiry. Anyone possessing it can join in the office role. Ending a local call disconnects the local participant; it does not revoke the office invitation or remotely end every connection. There is no server cancellation/resume endpoint. Preserve the current call in memory and disable duplicate start clicks. Do not automatically retry a timed-out creation POST: it may have already created a room. A fresh start creates a fresh room/link.

Backend `.env`:

```dotenv
# Set to the real public Next.js origin before sharing links off this computer.
FRONTEND_URL=http://localhost:3000
```

Only a bare HTTP/HTTPS origin is allowed: no credentials, path, query or fragment. Production requires HTTPS and explicit configuration; missing production configuration makes call creation return 503 before creating a room. Development defaults to `http://localhost:3000`. The backend never derives the link origin from request Host/forwarded headers or request fields. Office links are credentials, so keep them private.

Next.js server-only `.env.local`:

```dotenv
LIVEKIT_BACKEND_URL=http://127.0.0.1:8080
LIVEKIT_HOST_ACCESS_KEY=<same value as backend HOST_ACCESS_KEY>
```

The limited Next.js emergency proxy sends a fixed `{}` body and adds the server key only to `/api/emergency/calls`. Do not use it to expose generic invitation or administrator APIs. No host key is sent to the browser.

An unauthenticated Next.js call route permits anyone who can reach it to create isolated new calls. This prototype does not authenticate staff. Restrict deployment to authorized devices/network or add authenticated sessions before operational use; rate limits alone do not establish staff identity. The operator UX needs no login form in this link-based prototype.

### POST /api/invitations — generate an invitation

```json
{"room":"demo","identity":"alice-unique-id","name":"Alice","role":"publisher","ttl":900}
```

| Field | Required | Type / rules | Default |
| --- | --- | --- | --- |
| room | Yes | Nonblank string, 1–128 characters | — |
| identity | Yes | Nonblank string, 1–128 characters; unique participant identity within the room | — |
| name | No | Nonblank string, 1–128 characters | identity |
| role | No | `publisher` or `viewer` | publisher |
| ttl | No | Integer, 1–86400 seconds | 900 |

201 response:

```json
{"invitation":"<signed-invitation-code>","room":"demo","identity":"alice-unique-id","role":"publisher","expiresAt":1900000000}
```

`expiresAt` is Unix time in seconds (the number above is illustrative). Publishers can send audio/video/data and subscribe. Viewers can subscribe but cannot publish. The invitation contains signed room, identity, display name, role and expiry. Clients cannot override them when joining. Codes are reusable until expiry and are not individually revocable. Generate a separate identity/code per participant; sharing one identity among multiple devices can replace an existing connection. Rotating `INVITE_SIGNING_SECRET` invalidates all outstanding invitation codes, but does not revoke already-issued LiveKit tokens or disconnect participants.

### POST /api/join — redeem a code

No bearer key required:

```json
{"invitation":"<signed-invitation-code>"}
```

200 response:

```json
{"token":"<livekit-jwt>","serverUrl":"ws://127.0.0.1:7880","expiresIn":600,"room":"demo","identity":"alice-unique-id","canPublish":true}
```

`expiresIn` is seconds, capped at 600 and the invitation's remaining lifetime. `serverUrl` comes from the backend's `LIVEKIT_WS_URL`; production uses `wss://`. Use this URL and token to connect the LiveKit browser SDK. Invalid, tampered or expired codes return 401. Do not send room, identity or permission fields to this endpoint.

Token expiry controls authorization to connect; it is not a timer that ends an existing call.

### POST /api/token — administrator token issuance

Requires `BACKEND_API_KEY`; ordinary guests should use `/api/join`.

```json
{"room":"demo","identity":"service-user","name":"Service user","canPublish":false,"canSubscribe":true}
```

`room` and `identity` required; optional `name` follows the same 128-character rules. Optional `canPublish` and `canSubscribe` are booleans, both default true. This endpoint does not grant room administration. `canPublishData` follows `canPublish`.

200 response:

```json
{"token":"<livekit-jwt>","serverUrl":"ws://127.0.0.1:7880","expiresIn":600}
```

### POST /api/rooms — create a room

Requires `BACKEND_API_KEY`:

```json
{"name":"demo","maxParticipants":20,"emptyTimeout":600}
```

`name` required, nonblank string up to 128 characters. Optional `maxParticipants`: integer 1–1000, default 20. Optional `emptyTimeout`: integer 1–86400 seconds, default 600; passed to LiveKit's empty-room timeout.

201 response:

```json
{"room":{"sid":"RM_example","name":"demo","numParticipants":0,"maxParticipants":20,"emptyTimeout":600}}
```

You normally do not need to precreate a room for invitation joining; LiveKit can create it when the first participant connects.

### GET /api/rooms — list rooms

Requires `BACKEND_API_KEY`. No body or supported filters. 200 response:

```json
{"rooms":[{"sid":"RM_example","name":"demo","numParticipants":1,"maxParticipants":20,"emptyTimeout":600}]}
```

An empty list is `{"rooms":[]}`.

### GET /api/ready — check the LiveKit connection

Requires `BACKEND_API_KEY`. Calls LiveKit's room listing API. 200 response:

```json
{"status":"ok","livekit":"connected"}
```

503 if LiveKit cannot be reached or its credentials are invalid.

### GET /health and HEAD /health — process liveness

Public. GET returns 200 `{"status":"ok"}`. HEAD returns 200 without a body. This does not check LiveKit connectivity.

### GET / and HEAD / — service information

Public. GET returns 200 `{"message":"LiveKit Node.js backend"}`. HEAD returns 200 without a body.

## Errors and validation

Error shape: `{"error":"Human-readable message."}`. Never assume a successful response before checking HTTP status.

| Status | Meaning |
| --- | --- |
| 400 | Invalid JSON, missing/invalid fields, unknown fields, invalid role |
| 401 | Missing/invalid bearer key, or invalid/expired invitation |
| 404 | Unknown endpoint |
| 405 | Unsupported method (`Allow` header lists accepted methods) |
| 413 | Request body larger than 16 KiB |
| 415 | POST without `Content-Type: application/json` |
| 502 | LiveKit upstream operation failed |
| 503 | Readiness upstream failure, or invitation creation disabled |

Strings must be nonblank and contain no ASCII control characters. Most strings allow up to 128 characters; invitation input allows up to 4096. Unknown JSON fields are rejected. Numeric fields require integers, not numeric strings. Authentication is checked before methods/bodies on protected routes. No DELETE/PATCH room or participant-management API is exposed by this backend.

## Next.js integration contract

Use same-origin Next.js server routes for browser requests, forwarding `/api/emergency/calls` and `/api/join` for the emergency flow. Keep the advanced invitation proxy only if still needed. It currently has no browser CORS configuration. The Next.js server environment needs:

```dotenv
LIVEKIT_BACKEND_URL=http://127.0.0.1:8080
```

Use the backend's HTTPS URL when deployed separately. If Next.js runs in a container, `127.0.0.1` means that container: use a reachable backend hostname instead (for example `http://backend:8080` on a shared Docker network).

For the optional advanced invitation flow, the host can enter the host key into a password field held only in component memory. Send it in the Authorization header to the Next.js invitation route, which forwards that header unchanged. The backend validates it. Never persist the key to localStorage/sessionStorage or put it in URLs. Clear it when the host form closes. Guests supply only the invitation code to the Next.js join route.

Do not put a server-stored host key into an anonymously callable generic invitation proxy: that would let anyone generate invitations. If you later want to hide the key from hosts entirely, protect the Next.js route with real host authentication/authorization before injecting a server-only key.

Forward status codes and JSON safely, use request timeouts and `cache: 'no-store'`, avoid logging request bodies, bearer headers, codes or tokens, and do not create an unrestricted proxy. Keep administrator routes private. In production the supplied Nginx template exposes emergency-call creation, join, invitations and health only.

Build a client-only LiveKit meeting UI using the installed SDK's current documentation. Use the returned `token`, `serverUrl` and `canPublish`; include remote audio playback, leave, device permissions and failure states. Viewers must not request capture. Stop tracks and disconnect on leave/unmount. Browser camera/microphone access requires localhost or trusted HTTPS.

## Copyable requests

Create an emergency call (server/admin shell only; the operator uses the Next.js button):

```bash
curl --fail-with-body http://127.0.0.1:8080/api/emergency/calls \
  -H "Authorization: Bearer $HOST_ACCESS_KEY" \
  -H 'Content-Type: application/json' \
  --data '{}'
```

The host key must already be set privately in the shell. The response includes private connection credentials and an office invitation; do not paste it into shared logs.

Advanced invitation workflow:

Set `HOST_ACCESS_KEY` in your shell privately to the backend's configured host key, then:

```bash
curl --fail-with-body http://127.0.0.1:8080/api/invitations \
  -H "Authorization: Bearer $HOST_ACCESS_KEY" \
  -H 'Content-Type: application/json' \
  --data '{"room":"demo","identity":"alice","name":"Alice","role":"publisher","ttl":900}'
```

Copy `invitation` from that response:

```bash
curl --fail-with-body http://127.0.0.1:8080/api/join \
  -H 'Content-Type: application/json' \
  --data '{"invitation":"PASTE_CODE_HERE"}'
```


Room capacity is configured in the backend `.env` with `ROOM_PARTICIPANT_LIMIT=5` (integer 2–1000, includes the ambulance operator). Change it and run `docker compose up --detach --build --wait` to recreate the backend. This applies to newly created emergency rooms; existing rooms retain their original limits. The generic administrator room-creation API still accepts its own `maxParticipants` value.

Capacity alone does not give a shared office link separate participant identities: this link still represents one office participant. Reusing it can replace that participant. Additional simultaneous people need separate identities/invitations.
