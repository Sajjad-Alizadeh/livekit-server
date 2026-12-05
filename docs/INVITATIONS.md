# Invitation access

Hosts call `POST /api/invitations` with `Authorization: Bearer <HOST_ACCESS_KEY>`. The backend reads the key from its environment and validates it before signing an invitation. Setup generates a random host key; an existing `INVITE_CREATOR_KEY` remains compatible. Missing configuration disables creation with HTTP 503. Invalid credentials return 401.

The host key is separate from the administrator key and invitation-signing secret. It permits creation for any room; it is not scoped to one host or room. Without user accounts, give it only to trusted hosts. Do not hardcode it in the frontend, persist it in browser storage or expose it through a public environment variable.

The Next.js host form can collect the key in memory and forward it through a same-origin server route. The backend performs validation and signing. If you later store the key only on the Next.js server, require authenticated, authorized host access before using it; otherwise a public proxy would allow everyone to create codes.

Guests redeem a signed invitation using `POST /api/join`. They do not need the host key or administrator key. Invitations bind the room, participant identity, name, permissions and expiry. `publisher` can publish and subscribe; `viewer` can subscribe only. Invitation expiry defaults to 900 seconds and allows 1–86400 seconds. Codes are reusable until expiry. Generate unique identities for different participants in the same room.

The returned LiveKit connection token expires within 600 seconds or the invitation's remaining lifetime, whichever is shorter. Expiry does not end an existing call. There is no single-use invitation store or per-code revocation endpoint. Rotating the signing secret invalidates all invitation codes, but does not revoke existing LiveKit tokens or disconnect sessions.

See [API.md](API.md) for complete payloads and errors, [NEXTJS_PROMPT.md](NEXTJS_PROMPT.md) for frontend implementation, and [START_HERE.md](../START_HERE.md) for Docker commands.


## Ambulance shortcut

Use `POST /api/emergency/calls` with `{}` for the emergency UX. The Next.js server supplies the host key from `LIVEKIT_HOST_ACCESS_KEY`; no operator key/name/room fields are shown. The backend generates a private two-person room and a distinct office invitation. Share the office link; the office redeems it via `/api/join`. See [API.md](API.md) and [NEXTJS_PROMPT.md](NEXTJS_PROMPT.md). Keep the generic invitation API protected. Never inject the server key into an anonymous arbitrary-invitation proxy. The shortcut creates isolated new rooms only but still needs deployment access controls for real staff use.
