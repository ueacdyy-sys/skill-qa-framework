# Skill QA Framework

Visio QA 的泛化：不限于 Visio，做成通用的"Agent 产出物质量门禁"。

## 架构
- `core/` — 通用检测引擎
- `rules/` — 领域专项规则（Visio/前端/数据库/Skill）
- `integrations/` — MCP Server / Codex Hook / CLI

## 先做
- 把 Visio QA 的 geometry_qa 提取为独立 MCP Server
- 然后扩展到前端视觉回归检测

## 许可证

[MIT + NO CLAUDE License (MITNC-1.0)](LICENSE)
