# 项目 Agent 说明

本仓库用于 **Cursor Agent 教程** 与 **n8n 工作流协同**。Agent 在本项目中应遵循以下约定。

## 项目目标

- 按 [`README-20260618.md`](../README-20260618.md) 章节完成练手与验收打钩（教程归档）
- 活跃业务项目见 [`README.md`](../README.md)
- 生成、维护可导入 n8n 的 [`workflow.json`](../workflow.json)
- 概念与操作细节见 [`TUTORIAL.md`](../TUTORIAL.md)

## 工作流文件约定

| 类型 | 文件 | 示例 |
|------|------|------|
| 教程章节 | `workflow.json` | `cursor-ch7-support-triage` |
| 独立案例（可选） | `workflow-{slug}.json` | 新项目按需创建 |

规范：[`examples/rules/n8n-workflow.mdc`](rules/n8n-workflow.mdc)

## Cursor 与 n8n 分工

| 层 | 工具 | 职责 |
|----|------|------|
| 设计/生成 | Cursor Agent + Skill/子代理 | Plan、JSON、Rule 约束、verifier |
| 运行/集成 | n8n | 触发、鉴权、Executions、Activate |

## 推荐工作流

### 教程流（单 Agent）

```text
Prompt → 生成 workflow.json → Import n8n → Execute
```

### 复杂流（Plan + Skill + 子代理）

```text
Plan → /确认 → n8n-agent-design Skill
→ n8n-json-builder → verifier
→ Import n8n → Activate → E2E 验收
```

## 子代理

| 子代理 | 何时调用 |
|--------|----------|
| `n8n-json-builder` | 新建/重写 workflow JSON |
| `verifier` | JSON 生成后、Import 前 |

## Skill

| Skill | 用途 |
|-------|------|
| `n8n-agent-design` | 需求→方案→/构建 主流程 |
| `pr-description` | PR Summary / Test plan |

## 文件修改原则

1. 练手打钩：只按 README 改，不在 TUTORIAL 重复维护打钩
2. workflow JSON：遵循 n8n-workflow Rule；说明是否需 re-Import / Activate
3. 密钥：禁止写入 Git；n8n Credentials 或 UI 填 HTTP key
4. 范围最小化：用户指定文件时不扩散

## MCP 与 n8n 联调

- MCP 模板：`examples/mcp.json`
- Webhook：`N8N_WEBHOOK_TEST_URL`
- API：`N8N_API_KEY`

## 指令

| 指令 | 含义 |
|------|------|
| `/确认` | 方案认可，进入架构与 JSON |
| `/构建` | 生成/更新 workflow JSON |
| `/状态` | README 进度与验收清单 |

## 模板复制（首次克隆后）

> **给同事的快速入口：** 按步骤打勾见 [`CURSOR-5MIN-SETUP.md`](./CURSOR-5MIN-SETUP.md)（含 Windows PowerShell 与验收清单）。

```bash
mkdir -p .cursor/rules .cursor/skills/pr-description .cursor/skills/n8n-agent-design .cursor/agents
cp examples/rules/*.mdc .cursor/rules/
cp examples/skills/pr-description/SKILL.md .cursor/skills/pr-description/
cp examples/skills/n8n-agent-design/SKILL.md .cursor/skills/n8n-agent-design/
cp examples/agents/*.md .cursor/agents/
cp .env.example .env
```

**迭代约定：** 修改 agents/skills/rules 时，同步更新 `examples/` 与 `.cursor/` 两份。
