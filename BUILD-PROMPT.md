---
project: Porter Psychology Services
practitioner: Lara Akinpelu, MS
stack: Next.js 15 App Router, TypeScript, Tailwind, SQLite, Drizzle, Gmail API
platforms: mobile AND desktop (mandatory)
design_reference: ins.html
agent_mode: implement_without_clarifying_questions
---

# AGENT BUILD PROMPT — Porter Psychology Services

## AGENT DIRECTIVE (read first)

You are building a production-ready Next.js web app. Follow this document as the **single source of truth**.

**Before writing code:**
1. Read this entire file
2. Read every skill listed in §SKILLS
3. Read `ins.html` for design and copy
4. Run the design-system command in §SKILLS

**Hard rules:**
- MUST work on **mobile (375px)** and **desktop (1440px)** — see §RESPONSIVE
- MUST use Next.js App Router + SQLite + Gmail API only (no other external APIs)
- MUST hash passwords; MUST NOT store plaintext passwords
- MUST run `npm run build` before marking complete
- MUST use Server Actions for mutations (not client-side fetch to custom REST)
- DO NOT ask clarifying questions unless physically blocked (missing file, env impossible)
- DO NOT skip mobile layout — mobile is not an afterthought
- DO NOT use emoji as UI icons — use Lucide SVG icons
- DO NOT commit `.env` or `data/porter.db`

**When errors occur:** read and follow `.cursor/skills/agent-debug-workflow/SKILL.md`

---

## §SKILLS (read in order)

| # | Skill path | When |
|---|------------|------|
| 1 | `.cursor/skills/ui-ux-pro-max/SKILL.md` | Design system, a11y checklist |
| 2 | `.cursor/skills/responsive-mobile-first/SKILL.md` | **Every layout/component** |
| 3 | `.cursor/skills/porter-psychology-services/SKILL.md` | Business rules |
| 4 | `.cursor/skills/nextjs-sqlite-stack/SKILL.md` | DB, auth, structure |
| 5 | `.cursor/skills/gmail-api-integration/SKILL.md` | All email |
| 6 | `.cursor/skills/agent-debug-workflow/SKILL.md` | Build failures, bugs, QA |

**Design system command (run once at start):**
```bash
python .cursor/skills/ui-ux-pro-max/scripts/search.py "healthcare psychology counselling Calgary professional warm" --design-system --persist -p "Porter Psychology Services"
```
Cross-check output with §DESIGN tokens (`ins.html` wins on conflict).

---

## §REFERENCE FILES

| File | Purpose |
|------|---------|
| `ins.html` | Primary design + copy reference |
| `info.txt` | Bio, focus areas, contact details |
| `Porter Pyschology Services.md` | Original requirements |
| `hero.jpg`, `lara-profile.jpg` | Copy to `public/` if present |

---

## §MISSION

Build **Porter Psychology Services** for **Lara Akinpelu, MS**, Registered Provisional Psychologist (Calgary).

**Users:**
- **Clients** — sign up/login, view about content, book online appointments, message Lara, cancel own appointments
- **Admin (Lara)** — manage calendar availability, view/cancel appointments (with email to client), view messages

**Meetings:** Online only (v1). Lara receives email notification and sets up Zoom manually.

---

## §TECH STACK (fixed — do not substitute)

```
Framework:     Next.js 15+ App Router, TypeScript
UI:            Tailwind CSS, React Server Components (default)
Database:      SQLite via better-sqlite3 → data/porter.db
ORM:           Drizzle ORM
Auth:          bcrypt + httpOnly session cookies
Validation:    Zod
Email:         Gmail API (googleapis) — ONLY external API
Dates:         date-fns + date-fns-tz → America/Edmonton
Icons:         lucide-react
```

App directory: create at repo root OR `porter-psychology/` — pick one, stay consistent.

---

## §RESPONSIVE (MANDATORY — PC + MOBILE)

**Requirement:** Every page MUST be fully functional and visually polished on:
- **Mobile:** 375×667 (iPhone SE baseline)
- **Desktop:** 1440×900

Follow `.cursor/skills/responsive-mobile-first/SKILL.md` for all implementation details.

### MUST implement

| Area | Mobile (<768px) | Desktop (≥1024px) |
|------|-----------------|-------------------|
| **Navigation** | Second-row links OR hamburger drawer; logo + CTA always visible | Horizontal nav like `ins.html` |
| **Hero** | Stacked: text then image | Two-column grid (`lg:grid-cols-12`) |
| **Service cards** | 1 column | 3 columns (`md:grid-cols-3`) |
| **About** | Bio then credentials card | Side-by-side at `lg:` |
| **Forms** | Full-width inputs + full-width submit | Auto-width submit OK |
| **Booking calendar** | Day/list view OR scrollable month; slots min 44px tap height | Full month/week grid |
| **Booking modal** | Full-screen / bottom sheet | Centered dialog |
| **Admin tables** | Card layout OR `overflow-x-auto` wrapper | Full table |
| **Admin sidebar** | Collapsible drawer or bottom nav | Fixed sidebar |
| **Contact** | `tel:` links work; copy buttons + toast | Same + hover states |
| **Footer** | Stacked columns | 2–3 column grid |

### MUST NOT

- Horizontal page scroll on any viewport
- Hover-only actions without touch alternative
- Font size <16px on `<input>` / `<textarea>` (prevents iOS zoom)
- Content hidden behind fixed header (add matching `padding-top`)
- Desktop-only calendar that breaks on touch

### QA viewports (test all before done)

```
375px — mobile
768px — tablet
1024px — desktop
1440px — wide desktop
```

Include in §ACCEPTANCE CRITERIA verification.

---

## §DESIGN (from ins.html)

### Fonts (next/font/google)
- Headings: **Lora** (serif)
- Body: **Figtree** (sans), ~17px, antialiased

### Tailwind color tokens
```js
ink: "#141210", muted: "#494641", paper: "#e8e4de", panel: "#f0ebe4",
surface: "#ddd8d0", line: "#c9c3ba", accent: "#5c483c", accent-hover: "#4a3a30",
cream: "#ddd6cc", blush: "#d2c7bc", sage: "#4f5e4f", sage-muted: "#c8d0c8",
mist: "#c5ced4", slate: "#3d4e56", clay: "#956d45"
```

### Layout tokens
- Max content: `72rem` · Prose measure: `42rem`
- Section label: uppercase, `letter-spacing: 0.14em`
- Cards: `rounded-2xl`, `border-line`, `shadow-soft`, hover `shadow-lift`
- Header: fixed, gradient accent bar, backdrop blur
- Footer: dark ink gradient

### Accessibility
- WCAG AA contrast
- Visible focus rings
- `cursor-pointer` on interactive elements
- `prefers-reduced-motion` respected
- All images: meaningful `alt` text

---

## §CONTENT

### Contact (display everywhere relevant)
```
Name:    Lara Akinpelu, MS
Title:   Registered Provisional Psychologist, College of Alberta Psychologists
Address: Suite 200 – 1209 59 Ave SE, Calgary, Alberta T2H 2P6
Phone:   (403) 255-8577  ·  Alt: (403) 255-8570
Email:   laraakinpelu@gmail.com
```

### Page sections (port from ins.html)
1. Hero — credentials badge, headline, call + book CTAs
2. Focus of practice — 3 service cards
3. About — biography + credentials sidebar
4. Approach — philosophy + 4 principle cards
5. Writing — 2 external article links (do not scrape)
6. Contact — phone/email with **copy-to-clipboard** buttons

### External article URLs (link only)
- https://calgarycouplescounselling.com/how-to-prepare-for-your-first-couples-counselling-session/
- https://calgarycouplescounselling.com/the-power-of-forgiveness-how-to-transform-hurt-into-healing/

### Focus areas
Anxiety, Anger, Anger Management, Autism, ADHD, Christian Counseling, Communication, Depression, Grief and Loss, Parenting, Relationship issues, Suicide, Stress

---

## §ROLES & AUTH

### Route access
```
PUBLIC:     /login, /signup, /api/auth/gmail/callback
CLIENT:     /dashboard, /book, /messages, /about, /contact, /privacy
ADMIN:      /admin/*
```

### Guest
- Redirect all non-public routes → `/login`

### Client signup
- Fields: name, email, password
- Password: **8–16 characters** (inclusive)
- Hash with bcrypt cost ≥12
- Role: `client`
- Auto-login → redirect `/dashboard`

### Client login
- Email + password → session cookie (7-day expiry, httpOnly, sameSite=lax, secure in prod)

### Admin
- Single admin seeded from env on first run
- All `/admin/*` routes: middleware + Server Action role check (`role === 'admin'`)

---

## §DATABASE SCHEMA

File: `data/porter.db` (gitignored)

### users
```
id TEXT PK (uuid)
name TEXT NOT NULL
email TEXT UNIQUE NOT NULL
password_hash TEXT NOT NULL
role TEXT NOT NULL  -- 'client' | 'admin'
phone TEXT
created_at TEXT
updated_at TEXT
```

### sessions
```
id TEXT PK
user_id TEXT FK → users.id
token_hash TEXT NOT NULL
expires_at TEXT NOT NULL
created_at TEXT
```

### availability_slots
```
id TEXT PK
start_at TEXT NOT NULL  -- UTC ISO
end_at TEXT NOT NULL
duration_minutes INTEGER DEFAULT 50
is_blocked INTEGER DEFAULT 0
notes TEXT
created_at TEXT
```

### appointments
```
id TEXT PK
user_id TEXT FK → users.id
slot_id TEXT FK → availability_slots.id  -- nullable
start_at TEXT NOT NULL
end_at TEXT NOT NULL
concern TEXT NOT NULL
status TEXT NOT NULL
  -- 'pending' | 'confirmed' | 'cancelled_by_client' | 'cancelled_by_admin'
cancelled_at TEXT
cancellation_note TEXT
created_at TEXT
```

### messages
```
id TEXT PK
user_id TEXT FK → users.id
subject TEXT NOT NULL
body TEXT NOT NULL
sent_at TEXT NOT NULL
gmail_message_id TEXT
```

**Indexes:** users.email, appointments.user_id, appointments.start_at, availability_slots.start_at

---

## §FEATURES

### F1 — Authentication
**Files:** `app/(auth)/login/page.tsx`, `app/(auth)/signup/page.tsx`, `lib/auth.ts`, `lib/session.ts`, `middleware.ts`

**Server Actions:**
- `signupAction` — validate (Zod), hash password, create user, login
- `loginAction` — verify, create session
- `logoutAction` — destroy session, clear cookie

**Mobile:** forms full-width; large tap targets on submit.

---

### F2 — Client dashboard (`/dashboard`)
- Welcome + client name
- Upcoming appointments (next 5) with cancel button + confirm dialog
- Quick links: Book, Message, About
- Content sections from ins.html below or linked

**Mobile:** appointment cards stacked; cancel button full-width.

---

### F3 — Booking (`/book`)

**UI:**
- Calendar showing Lara's open slots (booked/blocked hidden)
- Tap/click slot → modal/sheet with:
  - concern textarea (required, min 20 chars)
  - phone (pre-fill from profile)
  - submit

**Server Action `bookAppointmentAction`:**
1. Transaction: verify slot still free
2. Insert appointment (status: `pending`)
3. Link/book slot
4. Gmail notify Lara (§GMAIL)
5. Redirect dashboard with success

**Mobile:** see §RESPONSIVE calendar rules.

---

### F4 — Client cancel appointment
**Server Action `cancelAppointmentAction`:**
- status → `cancelled_by_client`, free slot, Gmail notify Lara
- Confirm dialog before action

---

### F5 — Messaging (`/messages`)
- Form: subject + body
- History list (client's own messages from DB)
- **Server Action `sendMessageAction`:** save DB + Gmail to Lara, Reply-To = client email

**Mobile:** form and history stacked full-width.

---

### F6 — Contact
- Phone, alt phone, email displayed
- Copy-to-clipboard buttons with toast
- `tel:` and `mailto:` links (critical for mobile)

---

### F7 — Admin calendar (`/admin/calendar`)
- View all slots (available / booked / blocked — color coded)
- Add availability (date range, time, duration 50min default)
- Block/remove individual slots

**Server Actions:** `adminCreateSlotsAction`, `adminBlockSlotAction`

**Mobile:** admin sidebar collapses; slot actions reachable by touch.

---

### F8 — Admin appointments (`/admin/appointments`)
- Table/card list: client, email, datetime, concern, status
- Filter by status
- Cancel → modal with **editable email preview** → `adminCancelAppointmentAction`
  - status → `cancelled_by_admin`, free slot, Gmail to client

---

### F9 — Admin messages (`/admin/messages`)
- Read-only list of all client messages

---

## §GMAIL API (only external API)

See `.cursor/skills/gmail-api-integration/SKILL.md`

### Triggers
| Event | To | Subject |
|-------|-----|---------|
| New booking | Lara | `[Porter Psychology] New appointment — {name} — {date}` |
| Client cancel | Lara | `[Porter Psychology] Client cancelled — {name}` |
| Admin cancel | Client | `[Porter Psychology] Appointment cancelled — {date}` |
| Client message | Lara | `[Porter Psychology] Message from {name}` |

### New booking email body (minimum)
```
Client: {name}
Email: {email}
Phone: {phone}
Date/Time: {America/Edmonton formatted}
Concern: {concern}
Appointment ID: {id}
Please set up the online meeting (Zoom) and contact the client.
```

### Dev fallback
If Gmail env vars missing: `console.log` email payload — **do not crash**.

---

## §ENV VARS

Create `.env.example`:
```env
DATABASE_URL=./data/porter.db
SESSION_SECRET=generate-a-long-random-string
ADMIN_EMAIL=laraakinpelu@gmail.com
ADMIN_PASSWORD=change-me-on-first-login
ADMIN_NAME=Lara Akinpelu
GMAIL_CLIENT_ID=
GMAIL_CLIENT_SECRET=
GMAIL_REFRESH_TOKEN=
GMAIL_SENDER_EMAIL=laraakinpelu@gmail.com
ADMIN_NOTIFICATION_EMAIL=laraakinpelu@gmail.com
NEXT_PUBLIC_APP_URL=http://localhost:3000
TZ=America/Edmonton
```

---

## §ROUTES

```
/                    → authed ? /dashboard : /login
/login               → login form
/signup              → signup form
/dashboard           → client home
/book                → booking calendar
/messages            → messaging
/about               → about content
/contact             → contact + copy buttons
/privacy             → privacy stub
/admin               → /admin/calendar
/admin/calendar      → availability management
/admin/appointments  → appointment management
/admin/messages      → message inbox
```

---

## §COMPONENTS (create these)

```
Shared:       Header, Footer, SectionLabel, Card, Button, CopyButton, ConfirmDialog
Auth:         LoginForm, SignupForm
Booking:      AvailabilityCalendar, BookingModal, AppointmentCard
Admin:        AdminSidebar, AdminCalendar, SlotCreateForm, AppointmentsTable,
              CancelAppointmentModal, MessagesTable
Content:      HeroSection, FocusSection, AboutSection, ApproachSection,
              WritingSection, ContactSection
```

Copy text from `ins.html` where possible.

---

## §SERVER ACTIONS (complete list)

```
signupAction
loginAction
logoutAction
bookAppointmentAction
cancelAppointmentAction
sendMessageAction
adminCreateSlotsAction
adminBlockSlotAction
adminCancelAppointmentAction
```

Route Handler (dev only): `GET /api/auth/gmail/callback`

---

## §PROJECT STRUCTURE

```
app/
  (auth)/login/page.tsx
  (auth)/signup/page.tsx
  (client)/dashboard/page.tsx
  (client)/book/page.tsx
  (client)/messages/page.tsx
  (client)/about/page.tsx
  (client)/contact/page.tsx
  admin/layout.tsx
  admin/calendar/page.tsx
  admin/appointments/page.tsx
  admin/messages/page.tsx
  privacy/page.tsx
  layout.tsx
components/
lib/db.ts, lib/auth.ts, lib/session.ts, lib/gmail.ts
drizzle/schema.ts
middleware.ts
scripts/seed.ts
data/porter.db          # gitignored
public/hero.jpg, public/lara-profile.jpg
```

---

## §NPM SCRIPTS

```json
{
  "dev": "next dev",
  "build": "next build",
  "start": "next start",
  "db:generate": "drizzle-kit generate",
  "db:migrate": "drizzle-kit migrate",
  "db:seed": "tsx scripts/seed.ts",
  "db:studio": "drizzle-kit studio"
}
```

---

## §IMPLEMENTATION ORDER (execute sequentially)

```
STEP 1  Scaffold Next.js + Tailwind + Drizzle + folder structure
STEP 2  Design tokens + fonts + root layout (mobile-first base)
STEP 3  Database schema, migrations, seed admin
STEP 4  Auth (signup, login, logout, middleware)
STEP 5  Header/Footer + content sections from ins.html
STEP 6  Admin calendar (slot CRUD)
STEP 7  Client booking flow + Gmail notify
STEP 8  Cancellations (client + admin + emails)
STEP 9  Messaging + Gmail
STEP 10 Contact copy buttons
STEP 11 Privacy page + README (setup, Gmail OAuth, env vars)
STEP 12 QA: npm run build + mobile/desktop checklist (§ACCEPTANCE)
```

After each STEP: if error → use agent-debug-workflow skill before continuing.

---

## §SECURITY

- bcrypt passwords; never log passwords
- httpOnly session cookies
- Zod validate all Server Action inputs
- Admin role check in every admin Server Action
- Rate limit login: 5 failures / email / 15 min
- Plain-text email bodies (no unsanitized HTML from user input)

---

## §ACCEPTANCE CRITERIA (all must pass)

### Auth & data
- [ ] Unauthenticated users redirected to `/login`
- [ ] Signup: password 8–16 chars, stored hashed
- [ ] Login/logout with persistent session
- [ ] SQLite persists users, sessions, slots, appointments, messages

### Features
- [ ] Client sees about/content matching ins.html
- [ ] Contact phone/email copyable to clipboard
- [ ] Admin manages availability on calendar
- [ ] Client books open slot with concern text
- [ ] Lara receives Gmail on new booking
- [ ] Client cancels own appointment
- [ ] Admin cancels with editable email to client via Gmail
- [ ] Client messages Lara via Gmail (Reply-To set)

### UI & responsive (CRITICAL)
- [ ] **Mobile 375px:** no horizontal scroll; nav works; all forms submittable
- [ ] **Mobile 375px:** calendar slots tappable; booking modal fully usable
- [ ] **Mobile 375px:** `tel:` links dial phone numbers
- [ ] **Desktop 1440px:** matches ins.html layout (multi-column, horizontal nav)
- [ ] **Tablet 768px:** no broken layouts between mobile and desktop
- [ ] UI uses ins.html palette, Lora/Figtree, professional warm aesthetic
- [ ] Accessible: focus rings, contrast, keyboard navigation

### Build & docs
- [ ] `npm run build` passes with zero errors
- [ ] `.env.example` + README with Gmail setup steps

---

## §OUT OF SCOPE (v1 — do not build)

- Payments
- Auto Zoom link generation
- SMS / push notifications
- Multi-practitioner
- Email verification / password reset

---

## §ASSETS

Copy to `public/`:
- `hero.jpg` → `/hero.jpg` (hero background, `next/image` priority)
- `lara-profile.jpg` → `/lara-profile.jpg`

---

## §TRIGGER PHRASE

When the user says **"read BUILD-PROMPT.md and build the site"**:
1. Read this file completely
2. Read all §SKILLS
3. Execute §IMPLEMENTATION ORDER STEP 1–12
4. Verify every §ACCEPTANCE CRITERIA checkbox
5. Report what was built and how to run it

---

*End of agent build prompt.*
