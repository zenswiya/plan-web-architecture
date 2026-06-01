# GitHub与自有服务器部署规范

Use this reference when defining deployment architecture, CI/CD, GitHub workflows, Docker, Nginx, HTTPS, migrations, backups, and rollback.

## 目录

- Environment Model
- GitHub Workflow Standard
- GitHub-Hosted Platform Deployment
- Self-Owned Server Standard
- Docker Standards
- Nginx/HTTPS Standards
- Database Migration Standard
- Backup and Restore
- Production Smoke Test
- Rollback Checklist

## Environment Model

Require at least:

- local: developer machine with local services or Docker Compose.
- staging: production-like environment for acceptance and migration rehearsal.
- production: customer-facing environment with backups, monitoring, and restricted access.

Environment rules:

- Never share production secrets with local or staging.
- Use explicit environment variables with documented owner and source.
- Keep build-time and runtime variables separate.
- Store secrets in GitHub Actions secrets, platform secret manager, or server-side `.env` outside Git.

## GitHub Workflow Standard

Recommended branch model:

- `main`: production-ready.
- feature branches: short-lived development work.
- pull request: review, CI, preview/staging deploy when applicable.
- release tag: production release marker for rollback traceability.

Required GitHub Actions stages:

1. checkout
2. install dependencies
3. typecheck/build validation
4. lint
5. unit tests
6. integration tests if services are available
7. security/dependency scan where applicable
8. container build or deploy artifact build
9. staging deploy
10. production deploy with approval gate if risk is high

## GitHub-Hosted Platform Deployment

Use for Vercel, Netlify, Cloudflare Pages, Render, Fly.io, Railway, or similar platforms.

Required decisions:

- Preview deploy policy per PR.
- Production deploy trigger: merge to `main`, tag, or manual approval.
- Build cache and environment variable policy.
- Database migration execution location.
- Rollback: platform rollback, previous image, previous release, or redeploy tag.
- Domain, HTTPS, redirects, and cache invalidation.

Watchpoints:

- Serverless functions have timeout and cold-start limits.
- Long-running jobs should move to workers or managed queues.
- Database connections need pooling in serverless environments.
- File uploads should use object storage, not ephemeral runtime disk.

## Self-Owned Server Standard

Recommended baseline:

- OS: maintained Linux LTS.
- Runtime: Docker Compose for simple systems; Kubernetes only when operational maturity justifies it.
- Reverse proxy: Nginx or Caddy.
- TLS: Let's Encrypt with automatic renewal.
- Process model: containers with restart policy and health checks.
- Logs: container logs shipped or rotated.
- Firewall: only SSH, HTTP, HTTPS, and required internal ports exposed.
- SSH: key-only login, least-privilege users, no password root login.

Suggested topology:

```mermaid
flowchart LR
  U["User"] --> CDN["DNS/CDN optional"]
  CDN --> N["Nginx/Caddy HTTPS"]
  N --> WEB["Web container"]
  WEB --> API["API container"]
  API --> DB["PostgreSQL"]
  API --> R["Redis optional"]
  API --> S["Object storage or mounted volume"]
```

## Docker Standards

Required:

- Multi-stage build for production images when applicable.
- Non-root runtime user where supported.
- Explicit healthcheck.
- Versioned image tags, not only `latest`.
- Separate app, database, cache, and worker services.
- Volumes only for stateful services and uploads.
- `.dockerignore` excludes secrets, local caches, logs, and node_modules/venv.

## Nginx/HTTPS Standards

Required:

- HTTP redirects to HTTPS.
- TLS certificate auto-renewal.
- `X-Forwarded-*` headers set correctly.
- Request body size configured for uploads.
- Static asset caching policy.
- Security headers: HSTS when safe, X-Content-Type-Options, Referrer-Policy, frame policy, CSP when feasible.
- Access/error logs enabled with rotation.

## Database Migration Standard

Required sequence:

1. Backup before risky production migration.
2. Run migration in staging.
3. Verify compatibility with current and next app version when zero downtime is needed.
4. Deploy backward-compatible schema change first.
5. Deploy application change.
6. Remove old schema only after traffic is stable.

Rollback policy:

- Prefer forward-fix for destructive schema changes.
- Keep previous application image available.
- Document whether database rollback is possible.
- Never assume rollback is safe after irreversible data migration.

## Backup and Restore

Required:

- Automated database backup schedule.
- Backup retention period.
- Off-server or managed backup location.
- Restore rehearsal before production launch or before high-risk release.
- Upload/object storage backup if user files are critical.
- Backup access limited and audited.

## Production Smoke Test

Run after deploy:

- Home/public page loads.
- Login/logout works.
- Critical user action works.
- Admin access is restricted and audited.
- API health endpoint returns healthy.
- Database read/write path works.
- Logs and metrics appear.
- Error alert path is active.

## Rollback Checklist

Define:

- Rollback trigger: error rate, latency, failed smoke test, payment failure, data corruption risk.
- Rollback owner and approval.
- Previous image/release/tag.
- Database compatibility.
- Cache invalidation or queue handling.
- User communication if customer impact occurred.
