# Plan Web Architecture Skill

一个用于在 Web 网站 / Web 应用开发前生成「大厂上线验收标准」级开发设计书的 Codex Skill。

它的目标不是直接生成业务代码，而是在动手开发之前，先把技术栈选择、系统架构、权限模型、功能闭环、安全设计、数据库、前后端边界、GitHub 部署、自有服务器部署、测试与上线验收标准一次性规划清楚，减少项目开发过程中反复推翻、边写边改架构的问题。

## 为什么做这个 Skill

很多 Web 项目一开始只关注页面和功能，等开发到中后期才发现：

- 权限模型没有提前设计，后台和用户端边界混乱。
- 技术栈选择依赖个人偏好，缺少可解释的取舍依据。
- 数据库表结构、API 契约、部署方式和回滚方案没有统一规划。
- 安全、日志、监控、备份、测试、上线验收被放到最后补。
- 自有服务器部署、GitHub Actions、Docker、Nginx、HTTPS 等工程细节容易临时拼装。

`plan-web-architecture` 希望把这些内容前置到开发设计阶段，让 Codex 在写代码之前先产出一份可评审、可执行、可交付给工程团队的 Web 开发设计书。

## 核心能力

- 生成中文 Web 开发设计书。
- 从一线互联网工程视角梳理网站开发规范。
- 使用技术栈决策矩阵，而不是凭感觉选框架。
- 覆盖前端、后端、数据库、API、安全、权限、部署、观测、测试和验收。
- 同时支持 GitHub 平台部署和自有服务器部署规划。
- 提供上线前 release gates，帮助项目达到可上线、可回滚、可监控的状态。

## 适合场景

- SaaS 后台管理系统
- 企业官网 + 内容发布系统
- 会员、电商、支付类网站
- 内部运营平台
- 需要登录、权限、后台、数据库、部署和上线验收的 Web 项目
- 希望在编码前先完成技术方案评审的项目

## Skill 目录结构

```text
plan-web-architecture/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    ├── design-doc-template.md
    ├── deployment-standards.md
    ├── release-gates.md
    └── stack-decision-matrix.md
```

主要文件说明：

- `SKILL.md`: Skill 入口，定义触发场景、工作流、输出要求和默认标准。
- `design-doc-template.md`: Web 开发设计书模板。
- `stack-decision-matrix.md`: 技术栈选择矩阵，覆盖 Node、Java、Python、CMS/静态站等常见方案。
- `deployment-standards.md`: GitHub 部署与自有服务器部署规范。
- `release-gates.md`: 上线验收、CI、安全、性能、观测、备份与回滚清单。

## 使用方式

将 `plan-web-architecture` 目录放入 Codex 的 skills 目录，例如：

```bash
~/.codex/skills/plan-web-architecture
```

然后在 Codex 中使用：

```text
Use $plan-web-architecture 为一个自有服务器部署的会员电商网站写开发设计书
```

也可以这样描述需求：

```text
使用 plan-web-architecture，从大厂上线验收标准角度，为我的 SaaS 后台管理系统设计开发方案。
要求包含技术栈选择、权限、数据库、API、安全、GitHub Actions、自有服务器部署、测试和上线验收。
```

## 输出内容示例

使用该 Skill 后，Codex 会优先补齐关键约束，然后输出类似以下结构的开发设计书：

- 项目概览
- 需求与功能闭环
- 用户角色与权限
- 技术栈决策矩阵
- 总体架构
- 前端设计
- 后端设计
- 数据库设计
- API 契约
- 安全设计
- 部署与运维
- 观测与告警
- 测试与上线验收
- 里程碑与风险

## 设计原则

- 先设计，后开发。
- 技术选型必须有依据。
- 权限、安全、部署、监控、回滚不是后置项。
- 默认输出能被工程团队直接评审和执行的开发设计书。
- 不追求复杂架构，优先选择稳定、可维护、可落地的工程方案。

## 状态

当前版本已包含：

- Skill 主入口
- 开发设计书模板
- 技术栈决策矩阵
- GitHub 与自有服务器部署规范
- 上线验收标准

后续可以继续扩展：

- 更多行业模板，例如教育、医疗、金融、电商、内容社区。
- 更细的安全合规清单。
- 多云部署参考。
- 设计书示例样本。

## License

本项目基于 MIT License 开源，详见 [LICENSE](LICENSE)。
