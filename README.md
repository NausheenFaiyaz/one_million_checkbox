# 1 Million Checkboxes

Realtime collaborative checkbox board built for Web Dev Cohort 2026 using Node.js, Express, Socket.IO, Redis, custom rate limiting, and OIDC authentication.

## Live Demo

- Deployed Project: `https://one-million-checkbox-5a41.onrender.com`
- YouTube Demo (Unlisted): `https://youtu.be/7dYR40oMuNk?si=MCpGaDO2nql1-pa6`

## Project Overview

This project is a real-time shared checkbox board where authenticated users can toggle checkboxes and see updates instantly across all connected clients.

Core goals implemented:

- realtime updates with WebSockets
- backend state persistence with Redis
- cross-instance synchronization with Redis Pub/Sub
- custom rate limiting logic (no external rate-limit package)
- OIDC-based login flow using my own auth provider: `https://token-shinobi.onrender.com/`

## OIDC Provider Used

This app uses my own OIDC/OAuth 2.0 authentication service:

- `https://token-shinobi.onrender.com/`

The checkbox app redirects users to TokenShinobi for login, exchanges authorization code for token, and validates access tokens with JWKS.

## Tech Stack

- Node.js
- Express
- Socket.IO
- Redis (Valkey-compatible)
- ioredis
- jsonwebtoken
- HTML, CSS, Vanilla JavaScript
- Docker Compose (for local Redis)

## Features Implemented

- OIDC login redirect flow
- Auth code exchange (`POST /auth/exchange`)
- JWT signature verification using JWKS
- Realtime checkbox sync over Socket.IO
- Redis hash storage for checkbox state
- Redis Pub/Sub broadcast for multi-instance consistency
- Custom Redis-based cooldown rate limit: 1 checkbox change per user every 5 seconds
- Logged-in user name shown on home page
- Logout button
- Token-aware login and callback handling
- TokenShinobi-inspired UI color theme

## Project Structure

```text
.
|-- .env.example
|-- docker-compose.yml
|-- index.js
|-- package.json
|-- redis-connection.js
|-- public/
|   |-- login.html
|   |-- auth.html
|   `-- index.html
`-- README.md
```

## Environment Variables

Create `.env` from `.env.example`.

| Variable | Required | Description |
| --- | --- | --- |
| `PORT` | No | App port. Default: `8000` |
| `AUTH_ORIGIN` | Yes | OIDC provider base URL. For your hosted service use `https://token-shinobi.onrender.com/` |
| `AUTH_CLIENT_ID` | Yes | OAuth client ID issued by TokenShinobi |
| `AUTH_CLIENT_SECRET` | Yes | OAuth client secret issued by TokenShinobi |
| `AUTH_REDIRECT_URI` | Recommended | Callback URL registered in OIDC client (example: `http://localhost:8000/auth`) |
| `CHECKBOX_COUNT` | No | Number of checkboxes. Default: `500` |
| `RATE_LIMIT_WINDOW_MS` | No | Cooldown duration per user between checkbox changes. Default: `5000` |
| `REDIS_URL` | Optional | Full Redis connection string |
| `REDIS_HOST` | Required if `REDIS_URL` is not set | Redis host (default local: `127.0.0.1`) |
| `REDIS_PORT` | Required if `REDIS_URL` is not set | Redis port (default local: `6379`) |

## Local Setup (Step by Step)

1. Install dependencies

```bash
npm install
```

2. Create env file

```bash
cp .env.example .env
```

PowerShell:

```powershell
Copy-Item .env.example .env
```

3. Fill `.env` with your TokenShinobi client credentials

```env
AUTH_ORIGIN=https://token-shinobi.onrender.com/
AUTH_CLIENT_ID=your_client_id
AUTH_CLIENT_SECRET=your_client_secret
AUTH_REDIRECT_URI=http://localhost:8000/auth
```

4. Start Redis

```bash
docker compose up -d
```

5. Run the app

```bash
npm run dev
```

or

```bash
npm start
```

6. Open

- `http://localhost:8000`

## Authentication Flow

1. User opens `/`.
2. `public/login.html` checks local `accessToken`.
3. If token is missing/invalid, user is redirected to `/login`.
4. Backend `/login` redirects user to TokenShinobi login page with `client_id` and `redirect_uri`.
5. After login, TokenShinobi redirects back to `/auth?code=...`.
6. `public/auth.html` sends code to `POST /auth/exchange`.
7. Backend exchanges code for access token through TokenShinobi token endpoint.
8. Access token is stored in `localStorage` and user is redirected to `/home`.
9. Each checkbox action sends the access token; backend verifies token with JWKS.

## WebSocket Flow

1. User loads `/home` and socket connects.
2. Server sends full board state via `server:checkbox:status`.
3. On toggle, client emits `client:checkbox:change` with `index`, `checked`, and `accessToken`.
4. Server validates token, applies rate limiter, updates Redis + memory, and emits `server:checkbox:change`.
5. Server publishes change on Redis Pub/Sub channel.
6. Other instances receive Pub/Sub message and rebroadcast updates to their clients.

## Redis Design

- Checkbox state key: `checkbox:state` (Redis hash)
- Hash field: checkbox index
- Hash value: `"true"` / `"false"`
- Pub/Sub channel: `checkbox:change`

This keeps state restorable after refresh and shareable across server instances.

## Custom Rate Limiting Logic

Implemented without `express-rate-limit` or similar packages.

- Key pattern: `ratelimit:checkbox:cooldown:user:<userId>`
- On each toggle attempt, backend uses Redis `SET key value PX <window> NX`
- If `SET` succeeds: action is allowed
- If `SET` fails (key exists): action is rejected
- Default policy: **1 successful checkbox change per 5 seconds per user**

Rejected actions emit `server:error`, and frontend reverts checkbox state.

## API Routes

- `GET /` - login shell
- `GET /login` - redirect to TokenShinobi login
- `GET /auth` - callback page
- `POST /auth/exchange` - authorization code -> access token
- `GET /home` - checkbox board
- `GET /config` - board config (count + rate-limit window)
- `GET /health` - health check

## Socket Events

- Client -> Server
- `client:checkbox:change`

- Server -> Client
- `server:checkbox:status`
- `server:checkbox:change`
- `server:checkbox:user`
- `server:error`

## Abuse Protection

- Every checkbox action requires valid JWT
- JWT is verified against OIDC JWKS
- Cooldown rate limiting blocks rapid spam toggles
- Rejected actions are rolled back on client

## How To Demo (for Submission Video)

1. Show login via TokenShinobi.
2. Show successful redirect back to `/home`.
3. Open two browsers/windows with different users.
4. Toggle checkbox in one window and show live update in the other.
5. Rapidly click multiple boxes under 5 seconds and show rate limiter rejection.
6. Show username display and logout flow.

## Submission Checklist

- Public GitHub repo link
- Live deployed URL (if available)
- YouTube unlisted demo video link (compulsory)
- This README
- `.env.example` present and correct

## Notes

- If port `8000` is busy, change `PORT` in `.env` and update OIDC redirect URL accordingly.
- Ensure the same redirect URI is registered in your TokenShinobi client config.

## License

ISC
