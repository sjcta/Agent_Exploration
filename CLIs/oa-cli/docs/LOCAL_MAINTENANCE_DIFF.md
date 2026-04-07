# OA-CLI 本地维护分支说明（Jeson）

- 分支：`jeson/oa-v0.3.0-maintenance`
- 基线：`main`（上游 `Amyssjj/Agent_Exploration`）
- 目标：在不破坏上游可升级性的前提下，沉淀 Jeson 团队的口径修复与展示修复。

---

## 1. 为什么要有这个分支

当前线上行为与上游默认实现在以下方面存在偏差：

1) **Cron 聚合口径**
- 现象：分项 rate 看起来合理，但总计/平均 rate 容易偏高。
- 维护策略：统一为 strict 口径，避免出现“总计 100% 但有 skipped”的误导。

2) **Team Health 图表口径混淆**
- 现象：柱（总会话）与线（交互会话）同图，文案不够明确。
- 维护策略：明确 `incl. cron` / `excl. cron`，并在 tooltip 显示每个 agent（含 0）。

3) **外部项目耦合风险**
- 现象：指标计算若硬依赖 graph-memory/mem9，部署和迁移容易混乱。
- 维护策略：OA 核心指标默认只依赖 OA 项目内数据源；外部能力仅作为可选 adapter。

---

## 2. 与上游的差异边界（原则）

本分支允许改：
- `CLIs/oa-cli/src/oa/pipelines/*`（指标口径）
- `CLIs/oa-cli/src/oa/server.py`（API 数据组织）
- `CLIs/oa-cli/src/oa/dashboard/*`（图例/tooltip/文案）

本分支禁止改：
- 与 OA 无关的上游项目目录
- 将 graph-memory/mem9 作为 OA 必要依赖
- 直接提交运行时 site-packages 热补丁

---

## 3. 版本化计划

### v0.3.0-jeson.1（口径修正 + 去耦合）
- Cron：strict success_rate（success/total_runs）
- Team Health：
  - 柱：Total Sessions (incl. cron)
  - 线：Effective Sessions (excl. cron)
- Tooltip：显示每个 agent（含 0）
- memory_discipline：移除对 graph-memory/mem9 的硬依赖

### v0.3.1-jeson.2（展示一致）
- 统一图例/tooltip 文案
- 最后一天标注 `in-progress`
- 增加口径说明

### v0.4.0-jeson.3（工程化）
- 回归测试覆盖：
  - `cron_rate_strict`
  - `interactive_le_total`
  - `tooltip_show_all_agents`
- 发布 changelog + rollback 指南

---

## 4. 当前状态说明

- 该分支用于承接“本地热修”向“源码可维护变更”的迁移。
- 运行时改动（site-packages/minified）不再作为长期方案。
- 所有功能差异应在该分支落地后再部署。

