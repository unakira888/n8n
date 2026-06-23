# Cursor Agent 配置分享包

一套可复制的 **Rules / Skills / 子代理 / MCP** 模板，给同事或新项目快速启用 Cursor + n8n 协作。

---

## 快速开始

1. 克隆本仓库：`git clone https://github.com/unakira888/n8n.git`
2. 用 Cursor **Open Folder** 打开克隆后的 `n8n` 目录
3. 按 **[examples/CURSOR-5MIN-SETUP.md](examples/CURSOR-5MIN-SETUP.md)** 逐步安装（Git 克隆 → 复制 `examples/` → `.cursor/`）
4. Reload Cursor 窗口，在 Chat 里描述 n8n 需求或输入 `/确认`

---

## 包含内容

| 路径 | 说明 |
|------|------|
| `examples/rules/` | 编码规范、n8n JSON 约束 |
| `examples/skills/` | n8n 工作流设计、PR 描述 |
| `examples/agents/` | `n8n-json-builder`、`verifier` 子代理 |
| `examples/mcp.json` | MCP 配置模板（fetch） |
| `.env.example` | n8n Webhook/API 环境变量模板 |

---

## 克隆地址

```bash
git clone https://github.com/unakira888/n8n.git
cd n8n
```

更多约定见 [examples/AGENTS.md](examples/AGENTS.md)。
