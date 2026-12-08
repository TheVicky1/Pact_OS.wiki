<p align="center">
  <img src="https://raw.githubusercontent.com/TheVicky1/Pact_OS/main/public/brand/pact-logo.png" alt="PACT OS Monogram Logo - Personal Operating System" width="96" height="96" />
</p>

<h1 align="center">PACT OS: Open-Source Personal Operating System</h1>

<p align="center">
  <strong>A System for Keeping Promises to Yourself.</strong><br />
  <em>Turn Intent Into Discipline.</em>
</p>

<p align="center">
  <a href="https://pact-os.vercel.app"><img src="https://img.shields.io/badge/Live_App-pact--os.vercel.app-000000.svg?style=for-the-badge&logo=vercel&logoColor=white" alt="Live App" /></a>
  <a href="https://github.com/TheVicky1/Pact_OS/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/TheVicky1/Pact_OS/ci.yml?style=for-the-badge&logo=githubactions&logoColor=white&label=CI" alt="CI" /></a>
  <a href="https://github.com/TheVicky1/Pact_OS/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-MIT-d4af37.svg?style=for-the-badge" alt="MIT License" /></a>
  <a href="14-Deployment"><img src="https://img.shields.io/badge/Docker-Self--Hosted-2496ED.svg?style=for-the-badge&logo=docker&logoColor=white" alt="Docker Self-Hosted" /></a>
</p>

<p align="center">
  <a href="https://github.com/TheVicky1/Pact_OS/graphs/contributors"><img src="https://img.shields.io/github/contributors/TheVicky1/Pact_OS?style=for-the-badge&color=d4af37" alt="Contributors" /></a>
  <a href="https://github.com/TheVicky1/Pact_OS/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22"><img src="https://img.shields.io/github/issues/TheVicky1/Pact_OS/good%20first%20issue?style=for-the-badge&color=7057ff&label=Good%20First%20Issues" alt="Good First Issues" /></a>
  <a href="https://hacktoberfest.com/"><img src="https://img.shields.io/badge/Hacktoberfest-2026-ff79c6.svg?style=for-the-badge&logo=hacktoberfest&logoColor=white" alt="Hacktoberfest 2026" /></a>
  <a href="15-Contributing"><img src="https://img.shields.io/badge/PRs-Welcome-0e8a16.svg?style=for-the-badge" alt="PRs Welcome" /></a>
</p>

<p align="center">
  <a href="https://nextjs.org/"><img src="https://img.shields.io/badge/Next.js-16.3-050505.svg?style=for-the-badge&logo=next.js&logoColor=white" alt="Next.js 16.3" /></a>
  <a href="https://react.dev/"><img src="https://img.shields.io/badge/React-19.2-050505.svg?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React 19.2" /></a>
  <a href="https://www.typescriptlang.org/"><img src="https://img.shields.io/badge/TypeScript-5.9-050505.svg?style=for-the-badge&logo=typescript&logoColor=3178C6" alt="TypeScript 5.9" /></a>
  <a href="https://tailwindcss.com/"><img src="https://img.shields.io/badge/Tailwind_CSS-v4-050505.svg?style=for-the-badge&logo=tailwindcss&logoColor=38BDF8" alt="Tailwind CSS v4" /></a>
  <a href="https://supabase.com/"><img src="https://img.shields.io/badge/Supabase-PostgreSQL-050505.svg?style=for-the-badge&logo=supabase&logoColor=3ECF8E" alt="Supabase PostgreSQL" /></a>
</p>

<p align="center">
  <a href="https://pact-os.vercel.app"><strong>Live Demo</strong></a> ·
  <a href="https://drive.google.com/drive/folders/1xGLSrxhbWLSaos2wKePvCGBnK0MoVRdQ?usp=sharing">Video Walkthrough</a> ·
  <a href="#-quick-start--self-hosting">Quick Start</a> ·
  <a href="#-14-integrated-subsystems">Core Features</a> ·
  <a href="#%EF%B8%8F-production-technology-stack">Architecture</a> ·
  <a href="https://github.com/TheVicky1/Pact_OS/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22">Good First Issues</a> ·
  <a href="21-FAQ">FAQ</a>
</p>

---

## ⚡ What is PACT OS?

**PACT OS** is an open-source, self-hostable **Personal Operating System** built with **Next.js 16**, **React 19**, **TypeScript 5 (Strict Mode)**, **Tailwind CSS v4**, and **Supabase PostgreSQL**. Designed to close the gap between intention and execution, PACT OS unifies **time-blocked daily planning**, **habit & streak engines**, **deep work Pomodoro timers with offline Web Audio**, **integer-cents financial ledgers**, **objective proof-of-work verification** (GitHub, LeetCode, Codeforces, Google Calendar), and **server-authoritative accountability contracts**.

> *"Intent is easy. Execution is difficult."*  
> Most productivity apps, to-do lists, and habit trackers encourage **passive accumulation**. PACT OS replaces passive checklists with **enforceable deadlines, confidential consequences, and real-world proof verification**.

```mermaid
graph TD
    A[Strategic Goals & Intent] --> B[Time-Blocked Commitment]
    B --> C{Server-Authoritative Deadline}
    C -->|Proof Verified / Completed| D[Streak Momentum & Discipline Analytics]
    C -->|Deadline Missed| E[Automated Consequence State Machine]
```

---

## 🎯 Why PACT OS?

| Traditional To-Do & Productivity Apps | PACT OS (Personal Operating System) |
| :--- | :--- |
| Tasks can be postponed endlessly with zero friction | **Server-Authoritative Deadlines** with binding consequence states |
| Floating-point finance trackers suffer rounding drift | **Integer-Cents Ledger** (`amount_cents` `bigint`) with zero float math |
| Focus timers stream external audio and leak telemetry | **100% Offline Web Audio Synthesizer** built on native `AudioContext` |
| Self-reported "done" buttons without verification | **Proof-of-Work Connectors** for GitHub, LeetCode, Codeforces & Google Calendar |
| Closed-source SaaS lock-in | **MIT Licensed & Self-Hostable** via Docker, Vercel, and Supabase |

---

## ✨ 14 Integrated Subsystems

PACT OS combines 14 cohesive subsystems inside an **Obsidian & PACT Gold** executive interface:

| Subsystem | Core Capabilities | Architectural Highlight |
| :--- | :--- | :--- |
| **Command Center** | Daily situational dashboard, 3D celestial planetary hero, `Cmd+K` search | Server-rendered metrics + low-latency client state |
| **Tasks & Backlog** | Priority matrix, duration estimates, bulk actions, speed-sealing | Speed-first commitment modal (`< 5s` capture) |
| **Time-Blocking Planner** | Day, Week, and Month views with drag-and-drop scheduling | Deterministic local-to-UTC IANA timezone math |
| **Goals & Milestones** | Multi-level strategic targets linked to scoped projects | Parent-child progress rollups & target deadlines |
| **Projects** | Deliverable containers grouping tasks and phase completion | Scoped execution tracking across sprints |
| **Accountability Engine** | Binding commitments with confidential consequences & max 2 waivers/week | Automated state machine & payload masking |
| **Deep Work Focus Timer** | Pomodoro & Flow intervals, deep work logging, ambient focus soundscapes | Zero-dependency Web Audio `AudioContext` synth |
| **Habits & Routines** | Morning Kickoff / Evening Wind-down templates, streak engines | Server-side day-boundary & leap-year safe math |
| **Finance & Cash Flow** | Transaction ledger, recurring expenses, budget ceiling alerts | Strict integer-cents arithmetic (`src/lib/money.ts`) |
| **Weekly Review** | 5-step guided Sunday reflection & priority calibration ritual | Structured review state & carryover automation |
| **Analytics & Scoring** | Follow-through velocity, completion ratios, discipline trends | Server-computed behavioral & velocity scoring |
| **Integrations & Proofs** | Bi-directional Google Calendar OAuth sync + GitHub, LeetCode, Codeforces | Server-validated GraphQL/REST proof connectors |
| **Autonomous Sweeper** | Background cron (`/api/cron/sweep-deadlines`) for expired deadlines | Timing-safe `CRON_SECRET` & grace-period evaluation |
| **Settings & Portability** | Profile, timezone, WebAuthn passkeys, RFC 4180 ZIP/JSON/CSV exports | Row Level Security (RLS) on 100% of user tables |

---

## 🚀 Quick Start & Self-Hosting

### Option 1: Local Development (Zero Cloud DB Required for Tests)

```bash
# 1. Clone the repository
git clone https://github.com/TheVicky1/Pact_OS.git
cd Pact_OS

# 2. Install reproducible dependencies (Node.js v20+ & npm v10+)
npm ci

# 3. Copy local environment template
cp .env.example .env.local

# 4. Start the Next.js development server
npm run dev
```

Verify locally with `npm run lint`, `npm run typecheck`, `npm test` (runs **112 offline test suites** in seconds), and `npm run build`.

### Option 2: Self-Host with Docker & Docker Compose

```bash
# Build and start containerized PACT OS
docker compose up -d --build

# Verify health endpoint
curl -I http://localhost:3000/api/health
```

> 👉 Full walkthroughs: [[Local Development Guide|11-Development]] · [[Production Deployment & Docker Runbook|14-Deployment]] · [[Troubleshooting|20-Troubleshooting]]

---

## 🏗️ Production Technology Stack

```mermaid
graph LR
    UI[Next.js 16 + React 19 + Tailwind v4] --> Actions[Server Actions + Zod v4]
    Actions --> DB[(Supabase PostgreSQL 15+)]
    Actions --> RLS[Row Level Security]
    UI --> WebAudio[Offline Web Audio Synth]
    DB --> Cron[Vercel Cron & pg_cron Sweeper]
```

- **Framework**: Next.js 16 (App Router, React Server Components, Server Actions) & React 19
- **Language & Validation**: TypeScript 5 (Strict Mode) & Zod v4 schemas on 100% of mutations
- **Styling & Motion**: Tailwind CSS v4, Obsidian (`#050505`) & PACT Gold (`#D4AF37`) tokens, Framer Motion, Lucide React
- **Database & Auth**: Supabase PostgreSQL 15+, `@supabase/ssr` cookie auth, WebAuthn passkeys, 100% RLS coverage
- **Testing & CI**: Automated GitHub Actions quality gates, secret scanner, dependency audit, and 112+ unit/security suites

---

## 📚 Complete Wiki Directory

### 🧭 Product, UX & Design
| Page | What You'll Learn |
| :--- | :--- |
| [[01. Product Overview\|01-Product-Overview]] | Mission, execution-gap philosophy, commitment hierarchy, and core workflows |
| [[02. Features & Subsystems\|02-Features]] | Deep dive into all 14 PACT OS modules |
| [[22. Design System\|22-Design-System]] | Obsidian canvas, specular borders, PACT Gold palette, 3D celestial hero |
| [[24. User Flows & UX\|24-User-Flows-and-UX]] | Speed-first `<5s` commitment capture & Sunday Weekly Review ritual |
| [[21. FAQ\|21-FAQ]] | Answers on self-hosting, offline testing, architecture, and contributing |

### ⚙️ Architecture, Data & Security
| Page | What You'll Learn |
| :--- | :--- |
| [[03. System Architecture\|03-Architecture]] | Next.js App Router boundaries, Server Actions, and data flow |
| [[04. Codebase Tour\|04-Codebase-Tour]] | Directory map (`src/app`, `src/features`, `src/lib`, `supabase`, `tests`) |
| [[05. Domain Model\|05-Domain-Model]] | Entities, relationships, and TypeScript contracts |
| [[06. Database Architecture\|06-Database]] | Supabase PostgreSQL schema, indexes, and 26 frozen migrations |
| [[07. Security & Privacy\|07-Security]] | Threat model, 28-point security matrix, RLS, and passkeys |
| [[08. Financial System\|08-Financial-System]] | Integer-cents (`amount_cents`) ledger math & budget rules |
| [[09. Consequence Engine\|09-Consequence-System]] | Deadline state machine, breach escalation, and waiver quotas |
| [[10. External Integrations\|10-Integrations]] | Google Calendar OAuth sync + GitHub, LeetCode, and Codeforces proofs |
| [[25. API & Route Handlers\|25-API-and-Route-Handlers]] | Route handlers, `/api/health`, export endpoints, and `/api/cron/sweep-deadlines` |
| [[26. Data Portability & Sync\|26-Data-Portability-and-Sync]] | Offline queue & sanitized RFC 4180 ZIP/JSON/CSV account exports |
| [[27. Discipline Velocity Math\|27-Discipline-Intelligence-and-Analytics]] | Velocity scoring formulas, behavioral engines, and streak multipliers |

### 🛠️ Developers, Testing & Operations
| Page | What You'll Learn |
| :--- | :--- |
| [[11. Development Guide\|11-Development]] | Prerequisites, `.env.local`, developer scripts, and offline testing |
| [[12. Testing & QA Matrix\|12-Testing]] | 112-suite domain & security test matrix and verification scripts |
| [[13. CI/CD Pipeline\|13-CI-CD]] | GitHub Actions quality gates, link checks, and secret scanning |
| [[14. Production Deployment\|14-Deployment]] | Docker self-hosting, Vercel Edge deployment, and Supabase push |
| [[23. Performance Optimization\|23-Performance-Optimization]] | RSC caching, DB indexing, and zero-network Web Audio synthesis |
| [[20. Troubleshooting\|20-Troubleshooting]] | Fixes for common local setup, build, RLS, and Git issues |

### 🌱 Open Source, Community & Governance
| Page | What You'll Learn |
| :--- | :--- |
| [[15. Contributing Guide\|15-Contributing]] | 8-step quick start, micro-contribution standard, and 360+ curated issues |
| [[16. Contributor Journey\|16-Contributor-Journey]] | From first issue claim to merged PR and Hall of Fame |
| [[17. GitHub Community\|17-GitHub-Community]] | Discussions, labels taxonomy, and community standards |
| [[18. Project Roadmap\|18-Roadmap]] | Completed milestones and upcoming product roadmap |
| [[19. Releases & History\|19-Releases]] | Semantic versioning and release history |
| [[28. Maintainer Runbook\|28-Maintainer-Runbook]] | PR review checklist, triage SLA, and issue factory governance |

---

## 🌱 Open Source & Beginner-Friendly Contributions

PACT OS is built to be one of the most welcoming **TypeScript / Next.js** repositories for first-time and experienced contributors alike:

- **⚡ Zero-Database Local Verification**: Run all **112 test suites** offline with `npm test` (no cloud credentials needed).
- **🎯 Micro-Contribution Standard**: **360+ scoped issues** across 9+ curated catalogs; most require editing **1 source file + 1 test file** in 5-30 minutes.
- **🚀 Fast Maintainer Reviews**: Priority review turnaround (target under 48 hours).
- **🏛️ Permanent Recognition**: **67+ contributors** honored in [`CONTRIBUTORS.md`](https://github.com/TheVicky1/Pact_OS/blob/main/CONTRIBUTORS.md) and the [GitHub Contributors Graph](https://github.com/TheVicky1/Pact_OS/graphs/contributors).

👉 **[Browse Good First Issues](https://github.com/TheVicky1/Pact_OS/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22)** · **[Read the Contributing Guide](15-Contributing)** · **[Star PACT OS on GitHub](https://github.com/TheVicky1/Pact_OS)**

---

<sub>**Keywords & Topics:** `personal-operating-system` · `productivity-app` · `self-hosted` · `time-blocking` · `habit-tracker` · `accountability-app` · `nextjs-16` · `react-19` · `typescript` · `supabase` · `postgresql` · `tailwindcss-v4` · `docker` · `open-source` · `good-first-issue` · `hacktoberfest`</sub>
