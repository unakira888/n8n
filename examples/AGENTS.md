# 项目 Agent 说明

本仓库用于 **Cursor Agent 教程** 与 **n8n 工作流协同**。Agent 在本项目中应遵循以下约定。

## 项目目标

- 按 [`README.md`](../README.md) 章节完成练手与验收打钩
- 生成、维护可导入 n8n 的 [`workflow.json`](../workflow.json)
- 概念与操作细节见 [`TUTORIAL.md`](../TUTORIAL.md)

## Cursor 与 n8n 分工

| 层 | 工具 | 职责 |
|----|------|------|
| 设计/生成 | Cursor Agent | 需求分析、Plan、JSON 生成、Rule/Skill 约束、子代理校验 |
| 运行/集成 | n8n | 触发、鉴权、外部系统、生产 Executions |

## 文件修改原则

1. **练手打钩与案例步骤：** 只按 README 修改，不在 TUTORIAL 重复维护打钩状态
2. **workflow.json：** 遵循 `examples/rules/n8n-workflow.mdc`；修改后说明是否需在 n8n 重新 Import
3. **密钥：** 禁止写入 Git；使用 `.env`（见 `.env.example`）或 n8n Credentials
4. **范围最小化：** 用户指定只改某文件时，不扩散改动

## 推荐工作流

### 简单 n8n 流（单 Agent）

```text
用户 Prompt（含目标/约束/验收）→ Agent 生成 workflow.json → 提示用户在 n8n Import + Execute
```

### 复杂 n8n 流（Plan + Skill + 子代理）

```text
Plan 出节点清单 → 用户 /确认 → n8n-agent-design Skill
→ n8n-json-builder 子代理生成 JSON → verifier 子代理审查
→ Import n8n → MCP/curl Webhook 测试
```

## 子代理使用时机

| 子代理 | 何时调用 |
|--------|----------|
| `n8n-json-builder` | 需要新建或重写 `workflow.json` |
| `verifier` | JSON 生成后、导入 n8n 前 |

## MCP 与 n8n 联调

- MCP 配置模板：`examples/mcp.json`
- Webhook 测试 URL 环境变量：`N8N_WEBHOOK_TEST_URL`
- API Key 环境变量：`N8N_API_KEY`（勿提交仓库）

## 指令

| 指令 | 含义 |
|------|------|
| `/确认` | 方案已认可，可进入架构与 JSON 构建 |
| `/构建` | 生成或更新 `workflow.json` |
| `/状态` | 对照 README 学习进度与各章验收清单 |

## 模板复制（首次克隆后）

```bash
mkdir -p .cursor/rules .cursor/skills/n8n-agent-design .cursor/agents
cp examples/rules/*.mdc .cursor/rules/
cp examples/skills/n8n-agent-design/SKILL.md .cursor/skills/n8n-agent-design/
cp examples/agents/*.md .cursor/agents/
cp .env.example .env
```
