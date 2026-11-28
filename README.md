# Tensoupdate

Anime and entertainment daily updates. Dark purple theme, calendar, daily feed, notifications and an admin dashboard.

## Structure
- `public/index.html` – the whole frontend (HTML, CSS, JS). Calls `/api/*`; if no backend is found it runs in browser-only demo mode.
- `server.js` – Express API and static file server.
- SQLite database – one `updates` table (`id, title, category, date, body, created_at`), created automatically on first start.

## API
| Method | Path | Auth | Purpose |
|---|---|---|---|
| POST | `/api/login` | no | `{password}` returns `{token}` (valid 12 h) |
| GET | `/api/updates` | no | optional `?date=YYYY-MM-DD` or `?month=YYYY-MM` |
| POST | `/api/updates` | Bearer token | `{title, category, date, body}` |
| DELETE | `/api/updates/:id` | Bearer token | remove an update |

## Run locally
Requires Node 20 or newer.
```
npm install
cp .env.example .env     # then edit the two secrets
npm run dev
```
Open http://localhost:3000 and use the Admin tab with your `ADMIN_PASSWORD`.

## Host it (Render, about 10 minutes)
1. Push this folder to a GitHub repository.
2. On render.com choose New, then Web Service, and connect the repository.
3. Build command: `npm install`. Start command: `npm start`.
4. Add a Disk (paid instance) mounted at `/var/data`. SQLite needs it, because free instances lose files on every deploy.
5. Environment variables: `ADMIN_PASSWORD`, `TOKEN_SECRET` (long random string), `DB_PATH=/var/data/dailypulse.db`.
6. Deploy. Render gives you an HTTPS URL; add your own domain under Settings, Custom Domains.

Railway and Fly.io work the same way: attach a volume, point `DB_PATH` at it, set the two secrets.
To go free-tier or multi-server, swap SQLite for hosted Postgres (Neon or Supabase) and replace the queries in `server.js`.

## Notifications
Visitors choose categories in the bell menu. New updates appear as in-page alerts, and as browser notifications if allowed, while the site is open (it checks every 60 seconds). Alerts when the site is closed need Web Push (service worker plus VAPID keys), which is not included.

## Before going live
Use a long unique admin password, keep `TOKEN_SECRET` private, and serve only over HTTPS (Render does this for you).
