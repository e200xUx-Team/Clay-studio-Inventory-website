# Bug Report & Fixes — Clay Studio Dashboard

Findings from black-box testing (running the app and hitting endpoints) and
white-box testing (reading the code). Ordered by severity.

---

## 1. CRITICAL — Data not shared on Vercel (the main complaint)

**Symptom:** A teammate signs up but the admin doesn't see them; data appears
and disappears depending on who's looking.

**Cause (`db/sqlite-shim.js`):** The app kept the whole database in one SQLite
file and, on Vercel, wrote it to `/tmp/studio.db`. On Vercel:
- `/tmp` is wiped on every cold start, and
- every concurrent serverless instance has its **own private** `/tmp`.

So a signup landing on instance A and the admin's dashboard reading instance B
were literally looking at different databases. No code patch to the file-based
approach can fix this — the database has to live **outside** the function.

**Fix:** Replaced `sql.js` + `/tmp` with **libSQL (Turso)** — hosted SQLite
reachable over the network, so every instance shares one database. The SQL
dialect is unchanged. Locally it falls back to a `db/studio.db` file using the
same client, so dev and prod run identical code.
→ Set `TURSO_DATABASE_URL` + `TURSO_AUTH_TOKEN` on Vercel (see README).

## 2. CRITICAL — Admin approval didn't stick

Same root cause as #1. The pending user lived on one instance; the admin's
"approve" hit another; the user's next login hit a third where they were still
pending. Fixed by the shared database — verified end-to-end (signup → admin
sees pending → approve → user logs in).

## 3. HIGH — OTP request hung / errored

**Two causes:**
- (Shared-DB) The OTP row was written on one instance and the verify step ran
  on another → "No OTP found." Fixed by #1.
- (`db/mailer.js`) `isMailerConfigured()` returned `true` for the placeholder
  values shipped in `.env` (`your-gmail@gmail.com` / `xxxx-xxxx-xxxx-xxxx`).
  The app then tried to authenticate to Gmail with fake credentials, so
  `/forgot-password` **hung** (and would 500 in production). This broke OTP even
  locally.

**Fix:** `isMailerConfigured()` now rejects placeholder/blank values, and the
SMTP transport has connection/socket timeouts so it can never hang a request.
With email unconfigured in dev, the reset screen shows the code (dev fallback);
in production, configure `GMAIL_USER` + `GMAIL_APP_PASS` to actually send it.

## 4. MEDIUM — Async reliability (introduced by the DB change, handled)

A networked DB means queries can reject. Express 4 does **not** auto-forward
async errors, and an unhandled rejection can crash a serverless function.
Added (`server.js`): a wrapper that forwards any handler rejection to a JSON
error handler (returns `500` instead of hanging), and `getDB()` now resets on
failure so the next request can retry instead of being stuck forever.

## 5. MEDIUM — `localhost:3000` confusion

Most "can't reach the server" reports come from opening `public/index.html`
directly (a `file://` URL) instead of starting the server. The app already
detects this and shows guidance; `START_HERE.txt` reiterates: run a start
script (or `npm run dev`) and open `http://localhost:3000`. Also fixed the doc
mismatch — the local default admin `admin@eplane.ai / admin123` only seeds when
**no** `ADMIN_*` vars are set; since `.env` defines them, use those instead.

## 6. LOW — Misc cleanups

- `package.json` listed `sql.js` and a misleading "needs a C++ compiler" note
  (the real dep didn't). Now `@libsql/client`, pure JS, note corrected.
- `vercel.json` no longer needs the `sql.js` WASM include.
- `.gitignore` extended to cover libSQL sidecar files.
- `.env` Gmail placeholders blanked so the local dev OTP fallback works.

---

## Security notes (please action)

- A real admin password and JWT secret were sitting in `.env`. `.env` is
  gitignored (good), but **rotate the JWT secret and admin passwords**, and use
  a *different* `JWT_SECRET` on Vercel than locally.
- `ADMIN_PASS_2` was a placeholder (`your-secure-password`); set a real one.

## How it was verified

End-to-end on the libSQL backend: health, admin login, signup→pending, admin
sees pending user, approve, approved-user login, inventory create/update/delete,
and the full OTP reset flow (request → on-screen code → verify → reset → login
with new password). Also confirmed two independent connections to one database
see each other's writes — the shared behavior that `/tmp` could never provide.

---

## 7. Added — Pre-approved team members

Seeded these four teammates as **approved users** so they can log in straight
away (no manual approval), all with the shared starting password `Pdux@2026`:

- imthiyas.ahamed@eplane.ai (Imthiyas Ahamed)
- ethihas@eplane.ai (Ethiyas)
- abhishek.hedaoo@eplane.ai (Abhishek Hedaoo)
- arjun.m@eplane.ai (Arjun M)

Implemented in `db/init.js` (`seedTeamMembers`). The password comes from
`TEAM_DEFAULT_PASSWORD` (set in `.env` locally and in Vercel env vars). Seeding
only **creates** missing accounts — if someone changes their password later, a
redeploy will not reset it. To add/remove people without editing code, set
`TEAM_MEMBER_EMAILS` to a comma-separated list.

**Please ask each teammate to change this shared password after first login.**
Once you set `TURSO_DATABASE_URL` on Vercel, these accounts are created in the
shared database on the next deploy and everyone sees the same data.
