# Prompt: Next.js 16 App Router emergency calling

Copy the following prompt into the AI agent working in your Next.js project. Attach `docs/API.md` from this backend. The backend is implemented here; the separate Next.js source has not been changed.

```text
Implement this flow in my existing Next.js 16 App Router application. Inspect the repository, installed versions, styling and package manager first. Use current official Next.js/LiveKit documentation. Make the changes and run the relevant checks; do not stop at a plan.

The ambulance operator taps Contact central office. The backend creates an independent private call, selects names/identities/permissions, and returns the office URL and SMS text. The operator copies or shares that URL by SMS. Opening the link starts the office join flow without any room/name/key form. Other ambulance operators can do this concurrently in separate rooms.

Use the attached API.md as the backend contract. Do not duplicate call/room/name/token/invitation/URL generation in Next.js. Do not install a LiveKit media server in this project.

CONFIGURATION
Next.js server-only .env.local:
LIVEKIT_BACKEND_URL=http://127.0.0.1:8080
LIVEKIT_HOST_ACCESS_KEY=<same value as backend HOST_ACCESS_KEY>

Document that the BACKEND .env also needs FRONTEND_URL pointing to this Next.js origin, locally http://localhost:3000 and in production its real HTTPS origin. The backend uses it to generate the office URL. Never generate or rewrite that URL in the browser. Never use NEXT_PUBLIC_ for bearer credentials or print secrets. An administrator configures the secret once; operators never enter it. Provide .env.example placeholders only.

SERVER ROUTES
Use app/api/emergency/calls/route.ts and app/api/join/route.ts (or corresponding src/app paths). Follow the current App Router conventions and existing project types.

POST /api/emergency/calls:
- Browser sends JSON {} only. Reject extra fields and non-object bodies.
- Forward fixed {} to backend POST /api/emergency/calls with Content-Type application/json and Authorization: Bearer <server-only LIVEKIT_HOST_ACCESS_KEY>.
- Use fixed paths, small body limits, same-origin browser request checks, no-store and an upstream timeout. Preserve safe status/errors. Validate the success payload; fail clearly on missing configuration without exposing credentials.
- Do not forward client bearer headers, accept arbitrary upstream URLs, or expose room/admin/general invitation APIs with the server key.

Backend 201 response:
{
  callId: string,
  room: string,
  caller: {token: string, serverUrl: string, expiresIn: number, room: string, identity: string, canPublish: true},
  office: {invitation: string, identity: string, expiresAt: number, url: string, smsText: string}
}

POST /api/join:
- Accept only JSON {invitation: string} and forward to backend POST /api/join without a host/admin bearer key.
- Enforce JSON/body limits, timeout and no-store. Preserve safe errors, especially invalid/expired invitation 401.
- Success is {token, serverUrl, expiresIn, room, identity, canPublish}.

OPERATOR SCREEN
- Replace the operator invitation form with one large Contact central office button. No room, name, key, identity, role, phone-number or TTL fields.
- Check microphone support/permission after the user action before creating the call; stop temporary preview tracks. Begin audio-first, camera off, with optional video during the call.
- Disable duplicate start clicks. Create calls only from the explicit action, never a mount effect. Do not automatically repeat a timed-out POST: a prior attempt may already have created a room. An explicit retry can create a new call.
- Connect with caller.token and caller.serverUrl. Keep credentials in memory only.
- Display office.url directly. Provide Copy office link and Share by SMS actions using the backend's office.smsText and office.url. Use platform sharing/SMS composer capabilities after checking browser support, and provide copy/selectable-text fallbacks. Opening a composer/share sheet is not evidence an SMS was sent or delivered. No provider or recipient configuration exists for automatic SMS sending.
- Show Preparing call, Connecting, Waiting for central office, Connected to central office, Reconnecting and Call ended based on actual SDK events. Office connection requires the returned office.identity to be present, including if already present on initial connection; update on departure. Local room connection does not establish office presence or microphone/audio readiness.
- Provide large mute/unmute and End call controls, plus optional video controls. Clearly handle microphone denial, blocked playback and network failure, with an action to retry or use the organization's existing emergency communication channel.

OFFICE PAGE
- Implement app/office/page.tsx with a client meeting component. The backend URL is /office#invitation=<encoded-code>.
- On opening, read the fragment on the client, validate basic length/shape, keep the code in memory, and remove it using history.replaceState. Avoid query strings, browser persistent storage, analytics and invitation logging.
- Redeem the invitation via same-origin POST /api/join and initiate the room connection automatically. Do not ask for any name, room, key or invitation form. Do not perform redemption in a GET route or during server rendering/link previews.
- Browsers may require user action for microphone permission/audio playback; handle this with one clear Join / Enable audio button when necessary. Denied capture should still allow listening when possible, with a visible microphone-off state.
- Handle Strict Mode/effect cleanup and request cancellation so duplicate effects cannot establish duplicate LiveKit connections. On real unmount stop tracks and disconnect.
- Handle missing, malformed or expired invitation clearly. The link expires in 15 minutes and is reusable until expiry. Reloading after fragment removal loses the code: explain reopening the original SMS link if needed. Do not claim staff identity is verified merely because the invitation assigns an office display name.

MEDIA AND MULTIPLE CALLS
- Use compatible livekit-client and LiveKit React packages already installed or add them following current official docs. Keep browser media code client-only and SSR-safe.
- Render remote audio exactly once; handle autoplay failure with a clear action. No camera capture until explicitly enabled.
- Each call belongs to the returned UUID room. Never hardcode a shared room or reuse the same participant identity between calls. Keep component state isolated; no singleton room shared across concurrent call screens.
- Reconnect the current room using SDK support; never create a new call on transient disconnect. Stop media on leave/unmount. End call is a local disconnect; backend has no cancellation/revocation/resume endpoint. Do not promise that leaving revokes the office link or ends all participants.

ACCESS AND LIMITS
- There is no automatic SMS service, notification queue or office dashboard. Do not label a call Sent/Delivered/Ringing unless an actual implementation provides that evidence.
- A public Next.js creation endpoint without session protection lets anyone create isolated rooms. Origin checks/rate limits do not authenticate staff. Use existing authorized deployment access/sessions if available and document this limitation without adding operator key fields.
- Call isolation is supported; media capacity depends on deployed server/network resources. Do not promise unlimited concurrent calls.

VALIDATION
Run relevant type, lint and production build checks. Test two different operators creating calls simultaneously and two office sessions joining the matching links. Verify isolated media, office arrival/departure, audio playback, permission denial, clipboard/SMS fallback, expired link, duplicate clicks, reconnect and cleanup. Confirm the host key is absent from browser traffic and bundle. Update the local/production setup guide and report checks you could and could not execute.
```

Official references: [App Router Route Handlers](https://nextjs.org/docs/app/api-reference/file-conventions/route), [server environment variables](https://nextjs.org/docs/app/guides/environment-variables).


Backend capacity update: emergency rooms use server-configured `ROOM_PARTICIPANT_LIMIT`, default 5 total participants. Do not hardcode a two-person capacity in the UI. The existing office invitation still has one fixed identity; increasing capacity does not make one link support distinct simultaneous office participants. No API payload changes are required for this configuration update.
