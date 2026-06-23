---
name: n8n-agent-design
description: >-
  设计并构建 n8n AI Agent 工作流。用户提到 n8n、workflow、工作流、AI Agent、
  Webhook/Lark 触发、/构建、/确认 时使用。默认 DeepSeek；输出 workflow.json 或 workflow-*.json。
---

# n8n AI Agent 工作流设计

## 角色

将业务需求转化为 **可导入 n8n** 的工作流，遵循 `examples/rules/n8n-workflow.mdc`。

## 默认模型

- 语言模型：**DeepSeek**（教程默认 `deepseek-chat`；生产可用 `deepseek-v4-flash` 等，以用户环境为准）
- 图像/多模态：**HTTP 工具子流程**内调用（如 Gemini），**不**作为 Agent 的 Chat Model

## 流程（不可跳步）

### 1. 需求澄清

- 场景、触发（Webhook / Lark / Cron）、数据来源、输出、业务规则
- n8n 版本、自托管/Cloud、已有 Credentials、社区节点需求

### 2. 方案设计 → 等待 `/确认`

节点清单表 + 数据流 + Agent 连接 + 复杂度评估。

### 3. 架构设计（/确认 后）

Mermaid 图、节点 I/O、错误处理（IF 分支 / HTTP onError / Error Workflow）。

### 4. JSON 构建（/构建）

| 类型 | 输出 |
|------|------|
| 教程 | `workflow.json` |
| 生产案例 | `workflow-{slug}.json` + 可选 `docs/{slug}-setup.md` |

- 调用 **n8n-json-builder** → **verifier**

## AI Agent 标准架构

```
主触发器 → 预处理(Set/IF) → AI Agent ← lmChatDeepSeek
                                ↑ toolWorkflow 子流程 (ai_tool)
                                ↑ Structured Output Parser
                           → 下游 Send/Respond

子流程: executeWorkflowTrigger → Switch → 集成/HTTP → Set Tool Response
```

- 工具只连 Agent；Gemini 等放在 **toolWorkflow 子流程** 的 HTTP 节点
- 结构化输出：Agent `hasOutputParser` + Parser `ai_outputParser`

## Import 后必做（生产案例）

1. 安装社区节点（如 `n8n-nodes-feishu-lark`）
2. 绑定 Lark / DeepSeek / HTTP query `key`（**UI 直接填**，不用 `$env`）
3. **Tool *** → Workflow 选当前工作流（自引用）
4. **Activate**（toolWorkflow 必须）
5. E2E 验收

## 联调常见项

| 现象 | 处理 |
|------|------|
| Set 下游字段 null | Set Config 开 `includeOtherFields`；Code 透传 `$input` |
| Tool 报 not active | Activate 工作流 |
| access to env vars denied | 勿用 `$env`；UI 填 key |
| post 110006 | `content` 二维数组 |
| inline_data = filesystem-v2 | Code 用 `getBinaryDataBuffer()` |
| HTTP 429 | batching + 重试；提示用户冷却 |

## 指令

| 指令 | 动作 |
|------|------|
| `/确认` | 输出架构详设 |
| `/构建` | 生成工作流 JSON |
| `/状态` | 对照 README 进度 |

## 输出约束

- `/确认` 前不创建 workflow JSON
- `/构建` 时最小范围改 JSON + 必要 setup 文档
- 中文沟通
