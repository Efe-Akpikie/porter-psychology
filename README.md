# Porter Psychology Services

Next.js web application for **Lara Akinpelu, MS** — Registered Provisional Psychologist (Calgary).

Clients can sign up, book online appointments, send messages, and manage bookings. Lara has an admin dashboard to manage availability, appointments, and client communications.

## Stack

- Next.js 15 (App Router) + TypeScript
- Tailwind CSS v4
- SQLite + Drizzle ORM
- Gmail API (email notifications)
- bcrypt session auth

## Quick start

```bash
# Install dependencies
npm install

# Seed database (creates admin user + sample slots)
npm run db:seed

# Start dev server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000)

### Default admin login (after seed)

- **Email:** `laraakinpelu@gmail.com`
- **Password:** `AdminPass123` (or value of `ADMIN_PASSWORD` in `.env`)

Change the admin password after first login in production.

### Client flow

1. Sign up at `/signup`
2. Book at `/book`
3. Message at `/messages`

## Environment variables

Copy `.env.example` to `.env`:

| Variable | Description |
|----------|-------------|
| `DATABASE_URL` | Path to SQLite file (default `./data/porter.db`) |
| `SESSION_SECRET` | Random string for session security |
| `ADMIN_EMAIL` | Admin account email (seeded on first run) |
| `ADMIN_PASSWORD` | Admin account password (seeded on first run) |
| `ADMIN_NAME` | Admin display name |
| `GMAIL_CLIENT_ID` | Google OAuth client ID |
| `GMAIL_CLIENT_SECRET` | Google OAuth client secret |
| `GMAIL_REFRESH_TOKEN` | Gmail API refresh token |
| `GMAIL_SENDER_EMAIL` | Sender address (Lara's Gmail) |
| `ADMIN_NOTIFICATION_EMAIL` | Where booking/message alerts go |

Without Gmail env vars, emails are logged to the console (dev fallback).

## Gmail API setup

1. Create a project in [Google Cloud Console](https://console.cloud.google.com/)
2. Enable **Gmail API**
3. Create **OAuth 2.0** credentials (Web application)
4. Add redirect URI: `http://localhost:3000/api/auth/gmail/callback`
5. Use [OAuth 2.0 Playground](https://developers.google.com/oauthplayground/) with scope:
   `https://www.googleapis.com/auth/gmail.send`
6. Copy the **refresh token** to `GMAIL_REFRESH_TOKEN` in `.env`

## Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Development server |
| `npm run build` | Production build |
| `npm run start` | Production server |
| `npm run db:seed` | Seed admin + sample availability |
| `npm run db:studio` | Open Drizzle Studio |

## Assets

Replace placeholder images in `public/`:

- `hero.jpg` — hero background (referenced in CSS)
- `lara-profile.jpg` — update `HeroSection.tsx` to use `.jpg` when available

## Mobile & desktop

The app is built mobile-first and tested at 375px (mobile) and 1440px (desktop).

## Future work (out of scope v1)

- Password reset
- Email verification
- Automatic Zoom link generation
- Payment processing
