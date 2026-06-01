---
name: plan-web-architecture
description: "Create launch-ready Web site and Web app development design documents before implementation. Use when Codex needs to plan a professional Web project from a large-tech-company perspective, choose a stack with a decision matrix, define architecture, permissions, feature loops, frontend, backend, database, security, GitHub deployment, self-hosted deployment, testing, release gates, and acceptance standards before writing code."
---

# Plan Web Architecture

## Overview

Use this skill to create a Chinese Web development design document before coding. The output must be implementation-ready for engineers and aligned with large internet company launch review expectations.

Do not generate business code by default. Produce a design document that makes technical decisions explicit enough to avoid changing architecture while developing.

## Workflow

1. Collect missing constraints before planning:
   - Business type and core user journey
   - User roles, permission boundaries, and admin needs
   - Required modules such as login, payment, CMS, dashboard, search, notifications, file upload, SEO, or internationalization
   - Expected traffic, data size, latency, availability, budget, and team skills
   - Deployment target: GitHub-hosted platforms, cloud container platform, or self-owned server
   - Compliance, audit, privacy, and data retention requirements

2. Load references as needed:
   - Use `references/design-doc-template.md` for the final document structure.
   - Use `references/stack-decision-matrix.md` before recommending any stack.
   - Use `references/deployment-standards.md` when GitHub, Docker, server, Nginx, HTTPS, CI/CD, migration, backup, or rollback appears.
   - Use `references/release-gates.md` for上线验收标准, test planning, quality gates, monitoring, and release readiness.

3. Decide the stack with a matrix, not intuition:
   - List 2-4 viable options.
   - Score each option by project fit, team fit, performance, SEO, security, cost, operational complexity, and deployment fit.
   - Recommend one option and name fallback conditions.

4. Produce the development design document in Chinese:
   - Start with a concise executive summary.
   - Include architecture diagrams in Mermaid when useful.
   - Define public interfaces, permission rules, data flow, storage, failure modes, security controls, deployment, observability, tests, and acceptance criteria.
   - Mark assumptions explicitly when the user did not provide enough information.

## Required Output Standards

The design document must include:

- 目标与范围: business goals, non-goals, success metrics.
- 角色与权限: RBAC or ABAC model, auth flow, admin scope, audit requirements.
- 功能闭环: core flows from entry to completion, error/retry/notification paths.
- 前端架构: framework choice, routing, state, component organization, accessibility, performance, SEO.
- 后端架构: service boundaries, API style, domain modules, async jobs, third-party integrations.
- 数据库设计: entities, relationships, indexes, migration strategy, backup and retention.
- API与契约: endpoint/resource design, request/response shape, validation, idempotency, pagination, error codes.
- 安全设计: identity, authorization, secrets, input validation, CSRF/XSS/SQL injection protection, rate limits, audit logs.
- 部署方案: GitHub workflow and self-hosted option when applicable.
- 观测与运维: logs, metrics, tracing, alerts, dashboards, runbook, rollback.
- 测试与验收: unit, integration, E2E, security, performance, release gates.

## Defaults

- Use Chinese for the final document unless the user asks for another language.
- Prefer boring, maintainable architecture over novelty.
- Prefer PostgreSQL for relational business systems unless the matrix shows a stronger fit.
- Prefer Redis only when there is a clear cache, lock, rate-limit, session, or queue need.
- Prefer Docker-based deployment for self-owned servers.
- Require environment separation: local, staging, production.
- Require CI checks before merge and before production deploy.
- Require a rollback and database migration strategy for production.

## Refusal Criteria

Do not declare a project ready for implementation if any of these are unresolved:

- No user role and permission boundary is defined.
- No deployment target or operating model is defined.
- No database ownership and migration strategy is defined for a data-backed system.
- No authentication, authorization, or secret management strategy is defined for systems with private data.
- No release gate, rollback, or monitoring path is defined for production launch.
