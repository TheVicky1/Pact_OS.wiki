<p align="center">
  <img src="https://raw.githubusercontent.com/TheVicky1/Pact_OS/main/public/brand/pact-logo.png" alt="PACT OS Monogram Logo" width="64" height="64" />
</p>

<h1 align="center">21. Frequently Asked Questions (FAQ)</h1>

<p align="center">
  <em>Answers to common questions about PACT OS self-hosting, architecture, offline testing, and open-source contributions.</em>
</p>

---

## ❓ General & Self-Hosting Questions

### Q: What is PACT OS?
**A**: PACT OS is an open-source, self-hostable **Personal Operating System** built with Next.js 16, React 19, TypeScript 5, Tailwind CSS v4, and Supabase PostgreSQL. It combines time-blocked planning, habit streaks, integer-cents financial ledgers, deep work focus timers, proof-of-work connectors, and a server-authoritative commitment engine.

### Q: Is PACT OS free, open source, and self-hostable?
**A**: Yes! PACT OS is **MIT Licensed** and includes a production multi-stage `Dockerfile` and `docker-compose.yml` so you can self-host it on your own server, or try the live deployment at [https://pact-os.vercel.app](https://pact-os.vercel.app).

### Q: Who is PACT OS designed for?
**A**: Developers, founders, students, and knowledge workers who want a unified productivity OS with binding accountability, verifiable proof of work (GitHub, LeetCode, Codeforces, Google Calendar), and strict Row Level Security (RLS) privacy.

---

## 💻 Development & Contribution Questions

### Q: Do I need cloud Supabase credentials to run tests?
**A**: No! All **112 domain unit test suites** run **100% offline** locally in under 5 seconds via `npm test`. You do not need a live Supabase account or cloud credentials to develop and run tests.

### Q: Where can I find beginner-friendly issues?
**A**: We maintain a **Curated 360+ Beginner Issue Factory** labeled `good first issue` and `hacktoberfest` on GitHub. Browse [open Good First Issues](https://github.com/TheVicky1/Pact_OS/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) or read our [[Contributing Guide|15-Contributing]].

### Q: What files must NOT be modified by beginner PRs?
**A**:
1. `supabase/migrations/*` (All 26 SQL migration files are frozen).
2. `src/lib/money.ts` (Core integer-cents arithmetic logic).
3. Database RLS policies and authentication security boundaries.

---

## 🏗️ Architecture & Engineering Questions

### Q: Why does PACT OS use integer cents for financial calculations?
**A**: Floating-point math in JavaScript (`0.1 + 0.2 = 0.30000000000000004`) causes rounding errors. Storing currency as `amount_cents` (`bigint`) eliminates IEEE 754 precision drift.

### Q: How does the focus timer generate background audio without downloading audio files?
**A**: PACT OS includes a client-side Web Audio synthesizer (`src/lib/focus/sound.ts`) that generates focus soundscapes directly in the browser via native `AudioContext` oscillators and filters. It consumes 0 network bandwidth and works 100% offline.

### Q: How are deadlines enforced safely across timezones?
**A**: All database timestamps are stored in UTC (`TIMESTAMPTZ`). Day boundaries are converted deterministically using the user's IANA timezone (`profiles.timezone`). Critical deadline evaluations are performed server-side via cron (`/api/cron/sweep-deadlines`).

### Q: How are community contributors recognized?
**A**: Every merged pull request is permanently honored in [CONTRIBUTORS.md](https://github.com/TheVicky1/Pact_OS/blob/main/CONTRIBUTORS.md) (**67+ contributors**) and on the official [GitHub Contributors Graph](https://github.com/TheVicky1/Pact_OS/graphs/contributors).
