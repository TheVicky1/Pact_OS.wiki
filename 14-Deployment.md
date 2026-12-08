<p align="center">
  <img src="https://raw.githubusercontent.com/TheVicky1/Pact_OS/main/public/brand/pact-logo.png" alt="PACT OS Monogram Logo" width="64" height="64" />
</p>

<h1 align="center">14. Production Deployment &amp; Self-Hosting Runbook</h1>

<p align="center">
  <em>Step-by-step cloud deployment (Vercel + Supabase) and self-hosted Docker deployment instructions for PACT OS.</em>
</p>

---

## 🚀 Deployment Options

PACT OS supports two production deployment paths:

1. **Managed Cloud (Recommended for Teams/Personal Cloud)**: **Vercel Edge** + **Supabase PostgreSQL** (see live deployment at [https://pact-os.vercel.app](https://pact-os.vercel.app)).
2. **Self-Hosted Containerized Stack**: Multi-stage production `Dockerfile` + `docker-compose.yml` running on any VPS, homelab, or container orchestrator.

```mermaid
graph LR
    Git[Git Repository main branch] --> Vercel[Vercel Edge / Docker Host]
    Vercel --> Build[Next.js 16 Production Build]
    Build --> Functions[Server Actions & API Routes]
    Functions --> Supabase[(Supabase PostgreSQL Database)]
    VercelCron[Vercel Cron / pg_cron] -->|Scheduled| Sweeper[/api/cron/sweep-deadlines]
```

---

## 🐳 Option A: Self-Hosting with Docker & Docker Compose

PACT OS ships with a production multi-stage `Dockerfile` and `docker-compose.yml`:

```bash
# 1. Clone repository & configure environment
git clone https://github.com/TheVicky1/Pact_OS.git
cd Pact_OS
cp .env.example .env.local

# 2. Fill in your Supabase & CRON_SECRET keys in .env.local, then build & run
docker compose up -d --build

# 3. Verify operational readiness probe
curl -I http://localhost:3000/api/health
```

---

## ☁️ Option B: Vercel + Supabase Production Deployment

### Pre-Deployment Checklist

- [ ] All 26 SQL migrations pushed to production Supabase instance (`npx supabase db push --linked`).
- [ ] Environment variables configured on Vercel Dashboard.
- [ ] `CRON_SECRET` generated and synchronized between Vercel and `/api/cron/sweep-deadlines`.
- [ ] Row Level Security (RLS) enabled on 100% of user tables.
- [ ] Domain name and SSL certificates provisioned.

### Production Environment Variables

| Variable | Description | Security Level |
| :--- | :--- | :--- |
| `NEXT_PUBLIC_SUPABASE_URL` | Production Supabase URL | Public |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase Anonymous Key | Public |
| `SUPABASE_SERVICE_ROLE_KEY` | Supabase Service Role Key | **CONFIDENTIAL (Server-Only)** |
| `CRON_SECRET` | Timing-safe Bearer secret for `/api/cron/sweep-deadlines` | **CONFIDENTIAL (Server-Only)** |
| `NEXT_PUBLIC_APP_URL` | Authoritative production domain (e.g. `https://pact-os.vercel.app`) | Public |

### Step-by-Step Cloud Deployment

1. **Push Database Migrations**:
   ```bash
   npx supabase db push --linked
   ```
2. **Deploy to Vercel**:
   ```bash
   vercel --prod
   ```
3. **Post-Deployment Smoke Verification**:
   ```bash
   npm run release:check
   ```
   Verify that `/api/health` returns HTTP `200 OK` and database connectivity status `ok`.
