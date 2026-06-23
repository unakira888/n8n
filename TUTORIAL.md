# Cursor Agent 系统教程 · 概念与操作详解

> **配套文档：** 练手案例、子任务打钩与章节验收清单以 [`README-20260618.md`](./README-20260618.md) 为准（教程归档，2026-06-18）。  
> 当前活跃项目见 [`README.md`](./README.md)。
> 本文档展开各章**概念、操作步骤、原理与排错**，与 `README-20260618.md` 同步维护。

---

## 文档分工

| 文件 | 职责 |
|------|------|
| `README.md` | 当前活跃项目（运营投流监控 Agent） |
| `README-20260618.md` | 教程入口、进度追踪、练手案例、验收打钩（归档） |
| `TUTORIAL.md` | 本文件：概念深度、界面操作、n8n 衔接原理 |
| `examples/` | 可复制模板（Rules / Skills / MCP / 子代理） |
| `workflow.json` | n8n 可导入工作流产物（随章节演进） |

---

## 第 0 章：环境与界面

### 0.1 Cursor 三种模式

| 模式 | 读写工作区 | 改文件 | 跑终端 | 典型用途 |
|------|:----------:|:------:|:------:|----------|
| **Ask** | 读 | 否 | 受限 | 问答、读代码、方案讨论 |
| **Agent** | 读写 | 是 | 是 | 实现功能、生成 JSON、联调 |
| **Plan** | 读 | 否 | 否 | 复杂 n8n 流架构设计 |

**操作路径：** 在 Chat 输入框上方或侧边选择模式；或使用快捷键（以 Cursor 当前版本文档为准）。

### 0.2 上下文引用 `@`

- `@README.md`、`@workflow.json`：将文件内容注入对话上下文
- `@Codebase`：语义搜索整个仓库
- 与 n8n 协同：生成 JSON 时务必 `@examples/rules/n8n-workflow.mdc` 与 `@workflow.json`，确保 Rule 生效

### 0.3 n8n 安装（自托管推荐）

**Docker（推荐）：**

```bash
docker volume create n8n_data
docker run -d --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n n8nio/n8n
```

**访问：** `http://localhost:5678`

**首次使用：** 创建 Owner 账号 → 进入 Editor → 左上角 **+** 新建工作流。

### 0.4 Manual Trigger + Set 手动验证

1. 添加 **Manual Trigger** 节点（搜索 `Manual`）
2. 添加 **Edit Fields (Set)** 节点
3. 在 Set 中 **Add Field**：Name=`source`，Value=`cursor-tutorial`
4. 连线：Manual Trigger → Set
5. 点击 **Execute workflow**，选中 Set 节点查看 OUTPUT

### 0.5 本章与 n8n 的关系

本章不追求自动化复杂度，只确认：**Cursor 能读写仓库，n8n 能执行最简单的工作流**。后续章节在此之上叠加 Agent 生成 JSON 与 Webhook 联调。

---

## 第 1 章：单体 Agent 基础

### 1.1 高质量 Prompt 三要素

```text
【目标】要交付什么（如：创建 workflow.json）
【约束】不能做什么（如：只改一个文件、禁止硬编码密钥）
【验收】怎样算完成（如：n8n Import 成功且 Execute 有预期字段）
```

### 1.2 Agent 执行闭环

```mermaid
flowchart LR
    P[Prompt] --> A[Agent 执行]
    A --> D[Diff / 产物]
    D --> V[人工或 n8n 验证]
    V -->|失败| F[反馈错误信息]
    F --> A
    V -->|通过| OK[验收打钩]
```

### 1.3 n8n workflow.json 结构

| 字段 | 说明 |
|------|------|
| `name` | 工作流名称，本教程要求 `cursor-` 前缀 |
| `nodes[]` | 节点数组：id、name、type、typeVersion、position、parameters |
| `connections` | 以**节点 name** 为 key 的连线对象 |
| `active` | 是否激活；Webhook 生产环境需 `true` |
| `settings` | 如 `executionOrder: v1` |

**常用节点 type：**

| 节点 | type |
|------|------|
| Manual Trigger | `n8n-nodes-base.manualTrigger` |
| Webhook | `n8n-nodes-base.webhook` |
| Set | `n8n-nodes-base.set` |
| HTTP Request | `n8n-nodes-base.httpRequest` |

**connections 示例：**

```json
"connections": {
  "Manual Trigger": {
    "main": [[{ "node": "Set Fields", "type": "main", "index": 0 }]]
  }
}
```

### 1.4 导入与排错

**导入：** Editor 右上角 **⋯** → **Import from File** → 选择 `workflow.json`

| 报错类型 | 常见原因 |
|----------|----------|
| JSON 语法错误 |  trailing comma、引号未闭合 |
| Unknown node type | type 字符串错误或 n8n 版本无该节点 |
| 导入成功但无连线 | `connections` 中 node 名称与 `nodes[].name` 不一致 |

**排错技巧：** 在 n8n 手动搭一个最小流 → **Download** 导出 → 让 Agent 对照官方导出格式修改 `workflow.json`。

---

## 第 2 章：Rules 规则体系

### 2.1 Rule 文件位置与生效

- 模板：`examples/rules/*.mdc`
- 生效：复制到 `.cursor/rules/`（或 Cursor Settings → Rules 指向项目规则）
- 格式：YAML frontmatter + Markdown 正文

### 2.2 四种应用类型

| 类型 | frontmatter | 行为 |
|------|-------------|------|
| Always | `alwaysApply: true` | 每次对话注入 |
| Auto Attached | `globs: **/*.ts` | 匹配文件在上下文中时注入 |
| Agent Requested | 仅 `description` | Agent 按需引用 |
| Manual | 无 always/globs | 用户 `@规则名` 手动启用 |

### 2.3 本仓库两条核心 Rule

| 文件 | 作用 |
|------|------|
| `coding-standards.mdc` | TS/JS 命名、注释、错误处理 |
| `n8n-workflow.mdc` | `workflow.json` 命名、禁密钥、AI Agent 连接 |

**启用 n8n Rule 的操作：**

```bash
mkdir -p .cursor/rules
cp examples/rules/n8n-workflow.mdc .cursor/rules/
```

编辑 `workflow.json` 时，在对话中 `@workflow.json` 以确保 glob 命中。

### 2.4 Rule 与 n8n Credentials

n8n 导出 JSON **可能含 credential 名称与 id**，但不应含明文 secret。Rule 强制：

- 密钥、Token 使用 n8n Credentials UI 配置
- JSON 中 `credentials` 块只引用 `{ "id": "...", "name": "..." }` 占位

---

## 第 3 章：Skills 技能体系

### 3.1 Skill 与 Rule 的分工

| | Rule | Skill |
|---|------|-------|
| 本质 | 约束与规范 | 分步骤操作手册 |
| 触发 | always / glob / 手动 | description 关键词 + 用户点名 |
| n8n 场景 | JSON 不能写什么 | 从需求到 `/构建` 的完整流程 |

### 3.2 Skill 安装

```bash
mkdir -p .cursor/skills/n8n-agent-design
cp examples/skills/n8n-agent-design/SKILL.md .cursor/skills/n8n-agent-design/
```

### 3.3 n8n AI Agent 标准连接（LangChain）

当工作流含 **AI Agent** 节点时，n8n 要求：

```text
lmChatDeepSeek（或同类 lmChat）──ai_languageModel──▶ AI Agent
工具节点（HTTP、Code 等）      ──tools────────────▶ AI Agent
触发器 / 上游节点              ──main─────────────▶ AI Agent
AI Agent                       ──main─────────────▶ 下游节点
```

**禁止：** 工具节点直接连下游业务节点（须由 Agent 调度）；本教程 Skill 与 Rule 均强调此模式。

### 3.4 指令与 Skill 阶段对应

| 用户指令 | Skill 阶段 |
|----------|------------|
| 描述需求 | 需求澄清 |
| 确认信息 | 环境确认 |
| `/确认` | 进入架构设计 |
| `/构建` | 生成 `workflow.json` |
| `/状态` | 对照 README 进度 |

---

## 第 4 章：MCP 外部工具

### 4.1 MCP 在协同链中的位置

```mermaid
sequenceDiagram
    participant C as Cursor Agent
    participant M as MCP Server
    participant N as n8n Webhook/API
    C->>M: 调用 HTTP/浏览器等工具
    M->>N: POST Webhook 或 REST
    N-->>M: Execution 结果
    M-->>C: 工具返回
```

### 4.2 配置 MCP

1. 打开 Cursor **Settings → MCP**
2. 合并 `examples/mcp.json` 中的 `mcpServers`（或整文件替换，注意备份）
3. 重启 MCP / 重载窗口，确认 Server 为 **Connected**

### 4.3 n8n Webhook 测试

n8n Webhook 有两套 URL（详见 README「Webhook Test URL 与 Production URL」附录）：

| 模式 | URL | 前提 |
|------|-----|------|
| **Test** | `https://你的域名/webhook-test/{path}` | 打开工作流，Webhook 节点 **Listen for test event** |
| **Production** | `https://你的域名/webhook/{path}` | 工作流 **Active** |

**练习阶段（未 Activate / 未 Publish）推荐 Test URL。**

**n8n 侧：**

1. 添加 Webhook 节点，Method=`POST`，Path 自定（如 `support-form` 或 `cursor-test`）
2. **Test 模式：** 点 Webhook 节点 **Listen for test event**
3. **Production 模式：** **Activate** 工作流，使用 Production URL

**Cursor 侧（PowerShell 示例，Test URL）：**

```powershell
Invoke-RestMethod -Uri "https://webn8n.panlusion.com/webhook-test/support-form" -Method POST -ContentType "application/json" -Body '{"ticketId":"T-001","email":"a@example.com","message":"无法开具发票"}'
```

**curl 等价（Production URL，需 Activate）：**

```bash
curl -X POST "https://你的域名/webhook/cursor-test" \
  -H "Content-Type: application/json" \
  -d '{"event":"cursor-mcp-test"}'
```

**环境变量：** 复制 `.env.example` 为 `.env`，`N8N_WEBHOOK_TEST_URL` 填你实际使用的 URL（Test 或 Production）。

### 4.4 n8n Public API 要点

- 路径：`/api/v1/...`（具体以 [n8n API 文档](https://docs.n8n.io/api/) 为准）
- 认证：Header `X-N8N-API-KEY`
- 用途：列出工作流、激活、触发执行（第 7 章可选）

---

## 第 5 章：Plan 模式

### 5.1 何时必须用 Plan

- 节点数 ≥ 3 且含分支/循环
- 多系统集成（Webhook + AI + 邮件/Slack/DB）
- 需要先人工确认节点清单再写 JSON

### 5.2 Plan 输出模板（与 Skill 对齐）

Plan 应产出：

1. **节点清单表**（序号、name、type、功能）
2. **Mermaid 或 ASCII 数据流图**
3. **AI Agent 连接说明**（若有）
4. **失败重试 / Error Workflow 建议**
5. **验收标准**（与 README 章节验收一致）

### 5.3 Plan → Agent  handoff

```text
Plan 模式输出方案 → 用户 /确认 → Agent 模式 + n8n-agent-design Skill → /构建
```

不要在 Plan 模式直接写 `workflow.json`；避免规划与实现混在一起难以 review。

---

## 第 6 章：子代理 Subagents

### 6.1 安装子代理

```bash
mkdir -p .cursor/agents
cp examples/agents/verifier.md .cursor/agents/
cp examples/agents/n8n-json-builder.md .cursor/agents/
```

### 6.2 子代理 vs n8n AI Agent 节点

| | Cursor Subagent | n8n AI Agent 节点 |
|---|-----------------|-------------------|
| 运行环境 | Cursor IDE | n8n 运行时 |
| 职责 | 生成/校验 JSON、探索代码库 | 生产环境推理与工具调用 |
| 触发 | 主 Agent 委派 / Task 工具 | Webhook、Cron 等 |

### 6.3 推荐流水线

```text
主 Agent 收需求
  → n8n-json-builder：只写 workflow.json
  → verifier：对照 Rule 审查
  → 人工或主 Agent：Import n8n + Execute
```

**主 Agent Prompt 示例：**

```text
请使用 n8n-json-builder 子代理生成 workflow.json，
完成后使用 verifier 子代理审查，不通过则修复后再审，通过后再汇报。
```

---

## 第 7 章：多 Agent + n8n 协同

### 7.1 端到端流水线

```mermaid
flowchart TB
    R[业务需求] --> PL[Plan 节点清单]
    PL --> CF{用户 /确认}
    CF -->|否| PL
    CF -->|是| B[n8n-json-builder]
    B --> V[verifier]
    V -->|失败| B
    V -->|通过| I[n8n Import + Activate]
    I --> T[MCP/curl Webhook 测试]
    T --> E[Executions 回读]
    E --> DOC[更新 README 打钩]
```

### 7.2 第 7 章示例流（Support 分类）

**逻辑：**

```text
Webhook POST → Set 规范化字段 → AI Agent 分类 → Set 输出 category → Respond to Webhook
```

**测试用例：** 见 README 第 7 章 `练手案例 7-A` 中三条 POST body。

### 7.3 变更管理

- **Git：** `workflow.json` 入版本库作源真相
- **n8n：** Import 覆盖或 UI 手动合并；激活前在 Test 环境 Execute
- **文档：** 变更后同步 README 进度与 TUTORIAL 排错笔记

### 7.4 生产检查清单

- [ ] `workflow.name` 以 `cursor-` 开头
- [ ] 无 plaintext 密钥
- [ ] Webhook 使用 Production URL（工作流已激活）
- [ ] Error 分支或 Error Workflow 已配置（推荐）
- [ ] Executions 保留策略符合合规要求

---

## 附录 A：文件复制速查

```bash
# Rules
mkdir -p .cursor/rules
cp examples/rules/*.mdc .cursor/rules/

# Skills
mkdir -p .cursor/skills/pr-description .cursor/skills/n8n-agent-design
cp examples/skills/pr-description/SKILL.md .cursor/skills/pr-description/
cp examples/skills/n8n-agent-design/SKILL.md .cursor/skills/n8n-agent-design/

# Subagents
mkdir -p .cursor/agents
cp examples/agents/*.md .cursor/agents/

# 环境变量
cp .env.example .env
```

## 附录 B：与 README 冲突时如何处理

1. **练手步骤与打钩：** 以 README 为准  
2. **n8n 能否跑通：** 以 n8n Executions 为准  
3. **JSON 规范：** 以 `examples/rules/n8n-workflow.mdc` 为准  
4. 发现冲突后，先修产物（JSON/配置），再同步更新 README 与 TUTORIAL

## 附录 C：官方链接

- [Cursor 文档（中文）](https://cursor.com/cn/docs)
- [n8n 文档](https://docs.n8n.io/)
- [n8n AI Agent 节点](https://docs.n8n.io/integrations/builtin/cluster-nodes/root-nodes/n8n-nodes-langchain.agent/)
- [n8n 导入导出](https://docs.n8n.io/workflows/export-import/)

---

*最后更新：与 README 第 0～7 章结构对齐。*
