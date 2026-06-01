# Web开发设计书模板

Use this template when producing the final Chinese development design document. Keep sections concise, but do not omit decisions that affect implementation, security, deployment, or launch acceptance.

## 目录

- 1. 项目概览
- 2. 需求与功能闭环
- 3. 用户角色与权限
- 4. 技术栈决策
- 5. 总体架构
- 6. 前端设计
- 7. 后端设计
- 8. 数据库设计
- 9. API契约
- 10. 安全设计
- 11. 部署与运维
- 12. 观测与告警
- 13. 测试与上线验收
- 14. 里程碑

## 1. 项目概览

- 项目名称:
- 业务目标:
- 目标用户:
- 核心场景:
- 成功指标:
- 非目标范围:
- 关键假设:

## 2. 需求与功能闭环

Describe every core flow as a closed loop: entry, action, validation, persistence, notification, success state, failure state, retry path, and audit/logging.

Required flow table:

| 功能域 | 入口 | 主流程 | 异常/失败 | 数据落点 | 通知/回调 | 验收标准 |
| --- | --- | --- | --- | --- | --- | --- |

Include:

- Anonymous user flow
- Registered user flow
- Admin/operator flow
- 支付、内容、搜索、上传 flow if applicable
- Account recovery and data export/deletion if applicable

## 3. 用户角色与权限

Define the permission model before API and database design.

Recommended RBAC table:

| 角色 | 可访问模块 | 可执行操作 | 数据范围 | 审计要求 |
| --- | --- | --- | --- | --- |

Required decisions:

- Authentication method: session, JWT, OAuth/OIDC, SSO, or mixed.
- Authorization location: route guard, API middleware, domain service, database row policy.
- Admin isolation: separate admin route, separate app, or same app with strict guards.
- Audit log events: login, permission changes, data export, destructive writes, payment/refund, config changes.

## 4. 技术栈决策

Use `stack-decision-matrix.md` before writing this section.

Required content:

- Candidate stacks and scores.
- Recommended stack and rationale.
- Explicit tradeoffs.
- Fallback stack if project constraints change.
- Version policy and LTS preference.

## 5. 总体架构

Include a Mermaid architecture diagram when the system has more than one runtime component.

Cover:

- Client applications
- API/backend services
- Database and cache
- File/object storage
- Async jobs and schedulers
- Third-party services
- CI/CD and runtime environments

## 6. 前端设计

Required decisions:

- Framework and rendering mode: SPA, SSR, SSG, hybrid, or island architecture.
- Routing and layout strategy.
- State management: URL state, server state, client state, form state.
- API client and error handling.
- Component structure and design system usage.
- Form validation and optimistic update policy.
- Accessibility baseline: keyboard, focus, semantics, contrast.
- Performance budget: JS size, LCP, CLS, INP, image strategy.
- SEO strategy if public content exists.

## 7. 后端设计

Required decisions:

- Service boundaries and module ownership.
- API style: REST, GraphQL, RPC, or mixed.
- Validation and error code convention.
- Idempotency for writes and payments.
- Rate limiting and abuse prevention.
- Async jobs, queues, retry, and dead-letter handling.
- Third-party integration boundaries.
- Configuration and secret loading.

## 8. 数据库设计

Include:

- Core entities and relationships.
- Table ownership by module.
- Primary keys, foreign keys, unique constraints.
- Index strategy for main queries.
- Soft delete or hard delete policy.
- Migration strategy.
- Backup, restore, retention, and data lifecycle.
- Seed data and test fixtures if needed.

Suggested table:

| 实体 | 关键字段 | 关系 | 索引 | 生命周期 | 权限边界 |
| --- | --- | --- | --- | --- | --- |

## 9. API契约

Include representative endpoint/resource contracts:

| API | 方法 | 权限 | 请求 | 响应 | 错误码 | 幂等/分页 |
| --- | --- | --- | --- | --- | --- | --- |

Required conventions:

- Validation errors are stable and machine-readable.
- Pagination has explicit order and cursor/page policy.
- Destructive operations require permission and audit.
- 支付、退款、订单状态变更 must define idempotency, callback verification, reconciliation, and audit policy.
- File uploads define type, size, scanning, storage, and access URL policy.

## 10. 安全设计

Cover:

- Identity and session lifecycle.
- Password and MFA policy if applicable.
- Authorization enforcement points.
- CSRF, XSS, SQL injection, SSRF, upload, and dependency risks.
- Secret management and environment isolation.
- HTTPS, cookies, CORS, CSP, and security headers.
- Audit logs and anomaly detection.
- Personal data minimization and retention.

## 11. 部署与运维

Use `deployment-standards.md`.

Include:

- Environments: local, staging, production.
- CI/CD flow.
- GitHub branch and PR policy.
- Runtime topology.
- Database migration and rollback sequence.
- Backup/restore plan.
- Domain, HTTPS, Nginx or gateway policy.

## 12. 观测与告警

Include:

- Structured logging fields.
- Metrics: traffic, latency, error rate, saturation, queue depth, business metrics.
- Tracing boundaries for external calls.
- Alert levels and owners.
- Dashboards and runbook references.

## 13. 测试与上线验收

Use `release-gates.md`.

Include:

- Unit, integration, E2E, security, performance, compatibility, and migration tests.
- Acceptance scenarios by role.
- Launch checklist.
- Rollback checklist.
- Known risks and mitigation.

## 14. 里程碑

Define stages:

- Architecture review
- UI/API contract freeze
- Database migration review
- MVP implementation
- Internal testing
- Staging acceptance
- Production launch
- Post-launch review
