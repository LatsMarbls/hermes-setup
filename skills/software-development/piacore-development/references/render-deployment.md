# Render Deployment for Laravel + Inertia + PiaCore Projects

Quick reference for deploying PiaCore-based Laravel apps to Render's free tier.

## Architecture

```
GitHub (main branch)
  → GitHub Actions (lint + deploy hook)
    → Render Web Service (PHP runtime, Laravel)
      → Render PostgreSQL (free 1GB)
        → Render Cron Jobs (6 scheduled commands)
```

## Setup Steps

### 1. Create Render Account
- https://render.com — sign up with GitHub
- No credit card needed for free tier

### 2. Create PostgreSQL Database
- Dashboard → New → PostgreSQL
- Name: `{project}-db`
- Instance: Free
- Wait for creation, copy **Internal Database URL**

### 3. Web Service Configuration
- Dashboard → New → Web Service
- Connect GitHub repo
- Settings:
  - **Runtime**: PHP
  - **Build Command**: `composer install --optimize-autoloader --no-dev`
  - **Start Command**: `php artisan serve --host=0.0.0.0 --port=$PORT`
  - **Health Check Path**: `/login`
  - **Branch**: `main` (auto-deploy on push)

### Environment Variables (must set)
```env
APP_KEY=base64:...                  # php artisan key:generate --show
APP_ENV=production
APP_DEBUG=false
APP_URL=https://{project}.onrender.com

DB_CONNECTION=pgsql
DB_URL=<Internal Database URL from Render PostgreSQL>

SESSION_DRIVER=database
QUEUE_CONNECTION=database

LOG_CHANNEL=stack
```

### Project-specific vars (examples)
```env
# Piana Trader
ALPHA_VANTAGE_API_KEY=your_key
DISCORD_WEBHOOK_URL=your_webhook   # optional, can set in-app
```

### 4. Run Migrations (post-deploy)
```bash
# Via Render Shell or one-time job
php artisan migrate --force
php artisan piacore:install --no-migrations --create-admin
php artisan key:generate --force   # if not already set
```

### 5. Cron Jobs

Render cron jobs run in **UTC**. PH timezone (UTC+8) offsets:

| PH Time | UTC Time | Cron Expression |
|---------|----------|----------------|
| 8:00 AM | 00:00 | `0 0 * * *` |
| 12:00 PM | 04:00 | `0 4 * * *` |
| 8:00 PM | 12:00 | `0 12 * * *` |

#### Typical 6-cron setup (stock tracking app)
```
Piana:morning-briefing   0 0 * * *    (8AM PH)
Piana:midday-update      0 4 * * *    (12PM PH)
Piana:closing-summary    0 12 * * *   (8PM PH)
Piana:check-alerts       */5 * * * *  (every 5 min)
Piana:refresh-prices     0 * * * *    (hourly)
Piana:portfolio-snapshot 0 12 * * *   (daily)
```

Each cron job:
1. Render Dashboard → New → Cron Job
2. Connect web service
3. Command: `php artisan {project}:{command}`
4. Schedule: cron expression

### 6. Seed Initial Data
```bash
php artisan db:seed --class=StockSeeder  # stock tracking apps
```

## GitHub Actions Auto-Deploy

```yaml
# .github/workflows/deploy.yml
name: Deploy to Render

on:
  push:
    branches: [main]

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: shivammathur/setup-php@v2
        with: { php-version: '8.2' }
      - run: composer install --optimize-autoloader --no-dev
      - run: ./vendor/bin/pint --test

  deploy:
    needs: lint
    runs-on: ubuntu-latest
    steps:
      - name: Trigger Render Deploy
        run: curl -X POST "${{ secrets.RENDER_DEPLOY_HOOK_URL }}"
```

**Setup:**
1. Render dashboard → Web Service → Settings → Deploy Hook → copy URL
2. GitHub repo → Settings → Secrets → Add `RENDER_DEPLOY_HOOK_URL`

## Custom Domain
- Render dashboard → Settings → Custom Domain
- Add DNS CNAME pointing to `{project}.onrender.com`
- Update `APP_URL` env var

## Pitfalls

- **Free tier sleep**: Render free web services spin down after 15 min of inactivity (~50s cold start). Use a UptimeRobot ping every 5 min, or upgrade to paid ($7/mo for non-sleep).
- **Composer timeout**: Some packages fail during build. Pre-install famously tricky ones (scheb/yahoo-finance-api) and dump-autoload manually.
- **Key generation**: `APP_KEY` must be set BEFORE first deploy. If Laravel can't decrypt session, it throws 403 on every page.
- **Storage**: Render free tier has ephemeral filesystem. Don't rely on `storage/app/*` for persistence. Use S3 or DB for user uploads.
- **Queue**: Render free doesn't support background workers. Use `QUEUE_CONNECTION=sync` or upgrade to a Worker service.

## Monitoring
- Render dashboard → Logs (real-time streaming)
- Error logs: `storage/logs/laravel.log` (via Render Shell)
- Health checks: Render pings `/login` every 5 min
- Uptime: Render free tier includes basic monitoring

## Alternative DB: Supabase
- Free: 500MB PostgreSQL
- Connection string: `postgresql://postgres:...@db.xxx.supabase.co:5432/postgres`
- Set as `DB_URL` in Render env vars
