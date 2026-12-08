<p align="center">
  <img src="https://raw.githubusercontent.com/TheVicky1/Pact_OS/main/public/brand/pact-logo.png" alt="PACT OS Monogram Logo" width="64" height="64" />
</p>

<h1 align="center">11. Local Development Guide &amp; Workflows</h1>

<p align="center">
  <em>Developer setup instructions, local development commands, Docker setup, and offline verification for PACT OS.</em>
</p>

---

## 💻 Prerequisites

- **Node.js**: `v20.x` (LTS recommended)
- **Package Manager**: `npm` (v10+)
- **Git**: `v2.30+`
- **OS**: macOS, Linux, or Windows (PowerShell / WSL2)

---

## 🚀 Quickstart Setup

```bash
# 1. Clone your fork or the repository
git clone https://github.com/TheVicky1/Pact_OS.git
cd Pact_OS

# 2. Install reproducible dependencies
npm ci

# 3. Configure local environment variables
cp .env.example .env.local

# 4. Start local development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser to access PACT OS.

### 🐳 Local Containerized Setup (Docker Compose)

```bash
# Build and start containerized PACT OS
docker compose up -d --build

# Verify operational readiness probe
curl -I http://localhost:3000/api/health
```

---

## 🔑 Environment Configuration (`.env.local`)

```env
# Supabase Configuration
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key

# Cron Security
CRON_SECRET=your-timing-safe-cron-secret

# Application URL
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

---

## 🛠️ Developer Scripts Cheatsheet

| Task | Command | Description |
| :--- | :--- | :--- |
| **Development Server** | `npm run dev` | Starts Next.js 16 development server on port 3000 |
| **Typecheck** | `npm run typecheck` *(or `npx tsc --noEmit`)* | Executes strict TypeScript compiler checks across the codebase |
| **ESLint Check** | `npm run lint` | Runs Next.js ESLint static analysis |
| **Run Unit Tests** | `npm test` | Runs all 112 domain test suites offline (`< 5s` duration) |
| **Release Preflight** | `npm run release:check` | Runs preflight release readiness audit |
| **Markdown Link Audit** | `node scratch/check-links.mjs` | Audits 100% of relative Markdown documentation links |
| **Secret Scan** | `node scratch/secret-scan.mjs` | Scans repository for leaked credentials or keys |
| **Production Build** | `npm run build` | Compiles production Next.js App Router bundle |

---

## ⚡ 100% Offline Testing Reassurance

> [!NOTE]
> All **112 domain unit test suites** run **100% offline** without needing a live Supabase database or cloud network connection. Test mocks simulate PostgreSQL databases and external APIs locally in under 5 seconds.
