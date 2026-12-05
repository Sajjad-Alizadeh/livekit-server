# Self-hosted LiveKit Node.js backend

Dockerized Node API and LiveKit media server, with a field-free ambulance call shortcut and room-specific invitation codes. The frontend lives in your separate Next.js application.

Start with [START_HERE.md](START_HERE.md). The backend listens on **http://127.0.0.1:8080** locally.

- [All API contracts and examples](docs/API.md)
- [Prompt for your Next.js coding assistant](docs/NEXTJS_PROMPT.md)
- [Docker commands](docs/DOCKER.md)
- [Invitation access and permissions](docs/INVITATIONS.md)
- [Configuration and production deployment](docs/GUIDE.md)

`HOST_ACCESS_KEY` authorizes invitation and emergency-call creation; the backend validates it. `BACKEND_API_KEY` authorizes private administrative APIs. `INVITE_SIGNING_SECRET` signs invitation codes. Keep these independent secrets private.

Run source checks with `npm run check` and tests with `npm test` (Node.js 24 or newer). Running the backend itself through Docker does not require a local Node.js or LiveKit installation.

Emergency call creation returns `office.url` and `office.smsText` ready to share. Set backend `FRONTEND_URL` to your public Next.js origin before deployment. Calls use separate rooms and support simultaneous operators; automatic SMS sending is not configured.
