# Sector Network Dashboard (Astro SSR)

Astro + Auth.js (Discord OAuth) + Prisma (Postgres) dashboard to manage **Network Roles** across multiple Discord servers.

## Deploy (Vercel)
1) Push to GitHub
2) Import project into Vercel
3) Add env vars from `.env.example`
4) Run migrations once: `npx prisma migrate deploy`

## Discord Redirect URI
Add this redirect URI in Discord Developer Portal:
- `https://YOUR_DOMAIN/api/auth/callback/discord`

## Bot integration
Your Python bot:
- `/authorize` writes `AuthCode` into the same Postgres `DATABASE_URL` (bot uses PANEL_DATABASE_URL)
- sync worker reads `SyncAction` and adds/removes roles

