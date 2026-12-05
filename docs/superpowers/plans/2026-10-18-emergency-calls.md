# Emergency call shortcut implementation plan

Goal: Let an ambulance operator start an isolated call without entering a key, room or participant details.

Architecture: POST /api/emergency/calls accepts only an empty JSON object and authenticates the Next.js server with the existing host bearer key. Generate a UUID room, fixed-role display names and distinct UUID-backed participant identities. Create a two-person LiveKit room, return caller credentials and an expiring office invitation. Reuse /api/join for office redemption. Do not add a shared emergency room or claim to notify an office without a delivery service.

Implementation, executed inline:
- [x] Add HTTP tests for automatic metadata, office redemption, isolated rooms, authentication, invalid input and upstream failure.
- [x] Implement the new route in src/app.js and add it to the Nginx allowlist with rate limits.
- [x] Update API.md, START_HERE.md and NEXTJS_PROMPT.md with the empty-form flow, server-only environment values, office link handling and truthful call states.
- [x] Run source checks, backend tests and Docker verification. Report that Next.js source is in a separate project and provide the exact handoff prompt.

Constraints: Keep port 8080. Do not expose host/admin secrets to the browser. The new call endpoint cannot target arbitrary rooms or identities. No new dependencies. The existing invitation flow remains compatible. No call queue, automatic dispatch, notification delivery, persistent status, invitation revocation or authenticated device identity is implied by this shortcut.
