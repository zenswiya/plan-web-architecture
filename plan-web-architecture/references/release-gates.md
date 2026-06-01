# 上线验收标准

Use this reference to define launch gates. A project should not be described as production-ready unless each required gate is passed, waived with an owner, or explicitly out of scope.

## Gate 1: 需求与架构冻结

Required:

- Business goals, non-goals, user roles, and core flows are documented.
- Public API contracts and permission rules are reviewed.
- Database entities, indexes, migrations, backup, and retention are reviewed.
- Third-party dependencies and failure modes are documented.
- Deployment target and rollback path are selected.

## Gate 2: Code Review and Branch Policy

Required:

- Main branch is protected.
- Pull requests require review before merge.
- CI must pass before merge.
- Secrets are not committed.
- Generated files, snapshots, and migrations are intentionally reviewed.
- Risky changes include migration, rollback, and monitoring notes.

## Gate 3: CI Quality Checks

Required checks:

- Install/build succeeds from a clean checkout.
- Type check passes where applicable.
- Lint passes.
- Unit tests pass.
- Integration tests pass for API and database boundaries.
- E2E tests cover critical user journeys.
- Migration check runs on a staging-like database.

Recommended checks:

- Dependency vulnerability scan.
- License scan when commercial distribution matters.
- Container image build and scan.
- Bundle size/performance budget check for frontend.

## Gate 4: Security Review

Required:

- Authentication and authorization are tested.
- Role boundaries are covered by negative tests.
- CSRF protection is defined for cookie sessions.
- XSS protection and output escaping are verified.
- SQL injection protection relies on parameterized queries or ORM safeguards.
- Uploads define type, size, storage, access, and malware scan policy.
- Rate limits exist for login, password reset, 支付/payment, expensive queries, and public write APIs.
- 支付 callbacks verify signature, idempotency, amount, order ownership, and reconciliation status.
- CORS, CSP, cookie flags, HTTPS, and security headers are configured.
- Secrets are stored in environment/secret manager, not code.

## Gate 5: Performance and Reliability

Required:

- Frontend performance budget is defined.
- Core pages meet agreed LCP, CLS, and INP targets.
- API latency and error-rate targets are defined.
- Slow query plan is checked for critical database queries.
- Cache strategy is explicit where caching is used.
- Background jobs have retry and dead-letter handling.
- External service failures have timeout, retry, fallback, and alert strategy.

Common baseline:

- Public content pages: LCP <= 2.5s on target network/device.
- Interactive app pages: stable INP and no blocking loading loops.
- API p95 latency target is defined per endpoint class.
- Error rate alert threshold is defined before launch.

## Gate 6: Observability

Required:

- Structured logs include request id, user id when legal, route, status, latency, and error code.
- Metrics cover traffic, latency, error rate, saturation, queue depth, and business-critical events.
- Alerts have severity, owner, and response expectation.
- Production dashboard exists before launch.
- Runbook covers deploy, rollback, database restore, and incident triage.

## Gate 7: Data and Operations

Required:

- Production database backup schedule is configured.
- Restore procedure is tested or rehearsed.
- Migration order and rollback/forward-fix strategy are documented.
- Data retention and deletion policy are defined.
- Admin destructive actions are audited.
- Production access is least-privilege and traceable.

## Gate 8: Release Readiness

Required:

- Staging acceptance has passed.
- Smoke tests are defined for production after deploy.
- Rollback trigger conditions are defined.
- Owner is assigned for release, monitoring, and rollback.
- Known risks have mitigation or explicit acceptance.

## Acceptance Checklist

Use this checklist in the final design document:

| 验收项 | 标准 | 负责人 | 状态 | 备注 |
| --- | --- | --- | --- | --- |
| 架构评审 | 核心决策、权限、数据、部署已确认 |  |  |  |
| 代码质量 | CI、review、typecheck、lint、test通过 |  |  |  |
| 安全 | 鉴权、授权、注入、XSS、CSRF、密钥、限流已验证 |  |  |  |
| 性能 | 核心页面/API达到预算 |  |  |  |
| 数据 | 迁移、备份、恢复、保留策略已验证 |  |  |  |
| 观测 | 日志、指标、告警、runbook可用 |  |  |  |
| 部署 | staging验证、生产发布、回滚路径明确 |  |  |  |
