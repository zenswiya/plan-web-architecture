# 技术栈选择矩阵

Use this reference before recommending a technology stack. Do not choose a stack only because it is familiar. Score options against the project constraints and explain tradeoffs.

## Scoring Method

Score each dimension from 1 to 5:

- 1 = poor fit or high risk
- 3 = acceptable with known tradeoffs
- 5 = strong fit with low operational risk

Recommended dimensions:

| 维度 | 权重 | 评分关注点 |
| --- | ---: | --- |
| 业务适配 | 20% | 项目类型、迭代速度、复杂度、长期演进 |
| 团队适配 | 15% | 团队经验、招聘难度、学习成本、维护能力 |
| 性能与扩展 | 15% | 首屏、并发、后台任务、水平扩展 |
| SEO与内容 | 10% | 是否需要 SSR/SSG、内容索引、国际化 |
| 安全与合规 | 15% | 权限、审计、依赖安全、企业集成 |
| 成本 | 10% | 服务器、平台、数据库、运维人力 |
| 部署适配 | 15% | GitHub部署、自有服务器、Docker、K8s、回滚 |

Weighted score formula:

`total = sum(score * weight)`

## Common Candidate Stacks

### Node Full Stack

Typical composition:

- Frontend: Next.js or Remix
- Backend: Next.js API routes, NestJS, Fastify, or Express
- Database: PostgreSQL
- Cache/queue: Redis when needed
- ORM/query: Prisma, Drizzle, or Kysely
- Deployment: Vercel/Netlify/Fly.io, or Docker + Nginx on self-owned server

Best fit:

- Product MVPs and SaaS dashboards
- SEO-sensitive marketing + app hybrid sites
- Teams strong in TypeScript
- Projects needing fast iteration and shared types

Risks:

- Overusing full-stack framework APIs can blur service boundaries.
- Long-running jobs and heavy compute usually need worker processes.
- Self-hosted SSR needs process management and caching discipline.

### Java Enterprise Stack

Typical composition:

- Frontend: React, Vue, or Angular
- Backend: Spring Boot
- Database: PostgreSQL or MySQL
- Cache/queue: Redis, RabbitMQ, Kafka when justified
- Deployment: Docker, Kubernetes, or self-owned server with Nginx

Best fit:

- Enterprise systems with complex domain rules
- Strong backend boundaries and compliance needs
- Teams with Java/Spring experience
- Multi-service systems with long lifecycle

Risks:

- Higher initial ceremony for small projects.
- Frontend/backend contract management must be explicit.
- Operational complexity grows quickly if microservices are introduced too early.

### Python Web Stack

Typical composition:

- Frontend: React/Vue/Next.js, or server-rendered templates for simple sites
- Backend: Django, FastAPI, or Flask
- Database: PostgreSQL
- Cache/queue: Redis + Celery/RQ when needed
- Deployment: Docker + Gunicorn/Uvicorn + Nginx

Best fit:

- Content/admin-heavy systems
- Data, AI, automation, or internal tools
- Teams strong in Python

Risks:

- Frontend typing and API contracts need extra discipline.
- Async jobs and concurrency model must be chosen early.
- SEO usually needs either server rendering or a separate frontend framework.

### Static/CMS-Oriented Stack

Typical composition:

- Frontend: Astro, Next.js SSG, Nuxt, or static generator
- CMS: Headless CMS, Git-based CMS, or custom admin
- Database: CMS-managed or PostgreSQL
- Deployment: CDN/static hosting plus API if needed

Best fit:

- Corporate websites, documentation, blogs, marketing pages
- SEO-first content systems
- Low operational budget

Risks:

- User-specific dynamic features can complicate architecture.
- Preview, content permissions, and publishing workflows must be planned.
- Custom admin may turn a static site into a full product.

## Decision Rules

- If SEO and public content are critical, prefer SSR/SSG/hybrid over pure SPA.
- If the project is a data-backed SaaS with TypeScript team strength, start with Node full stack unless enterprise constraints dominate.
- If permissions, audit, workflow, and enterprise integration dominate, consider Java/Spring or a modular backend.
- If content publishing is the core business, consider CMS-oriented architecture before custom admin development.
- If the deployment target is a single self-owned server, prefer a simple Docker Compose topology before Kubernetes.
- If the system has private data, require authentication, authorization, audit logs, backups, and secret management regardless of stack.

## Output Format

Use this table in the design document:

| 候选方案 | 业务适配 | 团队适配 | 性能扩展 | SEO内容 | 安全合规 | 成本 | 部署适配 | 加权结论 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |

Then write:

- 推荐方案:
- 推荐理由:
- 主要取舍:
- 不采用其他方案的原因:
- 触发重新选型的条件:
