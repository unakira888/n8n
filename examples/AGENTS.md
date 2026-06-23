# Cursor Agent 配置说明

本仓库是 **Cursor 配套配置分享包**（Rules / Skills / 子代理 / MCP），克隆后复制到 `.cursor/` 即可在本机项目里使用。

## 安装

按 [`CURSOR-5MIN-SETUP.md`](./CURSOR-5MIN-SETUP.md) 操作：Git 克隆仓库 → 复制 `examples/` 到 `.cursor/`（约 10 分钟，含首次安装 Git）。

## Cursor 与 n8n 分工

| 层 | 工具 | 职责 |
|----|------|------|
| 设计/生成 | Cursor Agent + Skill/子代理 | Plan、JSON、Rule 约束、verifier |
| 运行/集成 | n8n | 触发、鉴权、Executions、Activate |

## 推荐工作流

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

1. workflow JSON：遵循 [`rules/n8n-workflow.mdc`](rules/n8n-workflow.mdc)
2. 密钥：禁止写入 Git；n8n Credentials 或 UI 填 HTTP key
3. 范围最小化：用户指定文件时不扩散

## MCP 与 n8n 联调

- MCP 模板：[`mcp.json`](./mcp.json)
- Webhook：`N8N_WEBHOOK_TEST_URL`（见根目录 `.env.example`）
- API：`N8N_API_KEY`

## 指令

| 指令 | 含义 |
|------|------|
| `/确认` | 方案认可，进入架构与 JSON |
| `/构建` | 生成或更新 workflow JSON |
| `/状态` | 查看当前项目进度 |

## 模板复制（克隆后执行一次）

```bash
mkdir -p .cursor/rules .cursor/skills/pr-description .cursor/skills/n8n-agent-design .cursor/agents
cp examples/rules/*.mdc .cursor/rules/
cp examples/skills/pr-description/SKILL.md .cursor/skills/pr-description/
cp examples/skills/n8n-agent-design/SKILL.md .cursor/skills/n8n-agent-design/
cp examples/agents/*.md .cursor/agents/
cp .env.example .env
```

**迭代约定：** 修改 agents/skills/rules 时，同步更新 `examples/` 与 `.cursor/` 两份。
