# Cursor Agent 系统教程

> 从零到多 Agent 的流程化学习路径 · 建议 7～14 天完成  
> **协同目标：** 学完后能用 Cursor Agent 设计、生成、校验 n8n 工作流，并与 n8n 自动化链路配合运行

---

## 这是什么

一套 **循序渐进** 的 Cursor Agent 教程，覆盖：

```
单体 Agent → Rules → Skills → MCP → Plan → 子代理 → Multi-Agent → n8n 协同
```

每一章均包含：


| 模块          | 说明                     |
| ----------- | ---------------------- |
| **学习目标**    | 本章要掌握的能力               |
| **核心概念**    | 与 Cursor / n8n 相关的关键术语 |
| **n8n 协同点** | 本章能力如何落到 n8n 自动化场景     |
| **练手案例**    | 分步骤任务 + 注释说明（可直接照着做）   |
| **验收清单**    | 勾选全部 `[ ]` 后再进入下一章     |
| **常见问题**    | 易错点与排查方向               |


> **建议：** 不要跳章。Multi-Agent 是编排层，单体能力没打牢，并行只会放大问题；n8n 负责 **触发与集成**，Cursor Agent 负责 **理解需求、生成配置、代码级校验**，两者分工明确后再组合。

---

## 怎么用

1. **按章学习：** 从下方 [第 0 章](#第-0-章环境与界面) 开始，顺序阅读「核心概念 → n8n 协同点 → 练手案例」
2. **动手完成：** 每个练手案例按步骤执行，步骤内的 `[ ]` 为**子任务**，章末「验收清单」为**章节总验收**
3. **勾选进度：** 完成一章后，在 [学习进度总览](#学习进度总览) 与对应章节验收清单中打钩 `[x]`
4. **配套资源（已就绪，复制到 `.cursor/` 后生效）：**
  - `[TUTORIAL.md](./TUTORIAL.md)` — 各章概念与操作的展开说明（与 README 同步维护）
  - `[examples/](./examples/)` — Rules、Skills、MCP、子代理模板（见 `[examples/AGENTS.md](./examples/AGENTS.md)` 复制命令）
  - `[workflow.json](./workflow.json)` — 第 1 章示例工作流，第 7 章在此基础上演进
  - `[.env.example](./.env.example)` — n8n Webhook/API 环境变量模板（复制为 `.env`，勿提交 Git）
  - 练手任务的**详细步骤与打钩清单以本 README 为准**

---

## 推荐目录结构

学习过程中按章创建以下文件，便于与 n8n 项目共用同一仓库：

```
cursor-agent-tutorial/
├── README.md                      # 入口 + 练手案例 + 验收清单
├── TUTORIAL.md                    # 概念与操作详解
├── workflow.json                  # n8n 可导入工作流（第 1 章示例，第 7 章演进）
├── .env.example                   # n8n 环境变量模板 → 复制为 .env
├── examples/
│   ├── AGENTS.md                  # 项目 Agent 说明 + 模板复制命令
│   ├── mcp.json                   # MCP 配置（fetch；n8n 联调用 .env + HTTP）
│   ├── rules/
│   │   ├── coding-standards.mdc
│   │   └── n8n-workflow.mdc
│   ├── skills/
│   │   ├── pr-description/SKILL.md
│   │   └── n8n-agent-design/SKILL.md
│   └── agents/
│       ├── verifier.md
│       └── n8n-json-builder.md
└── .cursor/                       # 从 examples/ 复制后本地生效（勿提交 .env）
    ├── rules/
    ├── skills/
    └── agents/
```

**首次克隆后一键复制（也可在 TUTORIAL 附录 A 查看）：**

```bash
mkdir -p .cursor/rules .cursor/skills/pr-description .cursor/skills/n8n-agent-design .cursor/agents
cp examples/rules/*.mdc .cursor/rules/
cp examples/skills/pr-description/SKILL.md .cursor/skills/pr-description/
cp examples/skills/n8n-agent-design/SKILL.md .cursor/skills/n8n-agent-design/
cp examples/agents/*.md .cursor/agents/
cp .env.example .env
```

---

## n8n 协同架构（全局视图）

学完本教程后，典型协作模式如下：

```mermaid
flowchart LR
    subgraph Cursor["Cursor Agent 层"]
        A[需求理解 / Plan]
        B[Rules + Skills]
        C[生成 workflow.json]
        D[子代理校验]
    end
    subgraph n8n["n8n 自动化层"]
        E[Webhook / 定时触发]
        F[AI Agent 节点]
        G[HTTP / 数据库 / 邮件等]
    end
    A --> B --> C --> D
    D -->|导入或 API 部署| E
    E --> F --> G
    G -->|回调 / 日志| MCP
    MCP --> Cursor
```




| 层级         | 职责                                      | 典型产物                             |
| ---------- | --------------------------------------- | -------------------------------- |
| **Cursor** | 需求分析、架构设计、JSON 生成、静态校验、文档               | `workflow.json`、`SKILL.md`、Rules |
| **n8n**    | 调度触发、鉴权、外部系统集成、生产运行                     | 已激活工作流、执行日志                      |
| **衔接方式**   | Webhook、n8n Public API、手动导入 JSON、Git 同步 | MCP 读日志 / 触发测试 Run               |


**环境建议：** n8n 使用**自托管版本**（Community / Business），以使用完整 **AI Agent 节点** 与自定义 MCP；n8n Cloud 的 Agent 能力可能受限，复杂场景优先自托管。

---

## 学习进度总览


| 章节  | 主题               | 预计时间  | 章节完成    |
| --- | ---------------- | ----- | ------- |
| 0   | 环境与界面            | 30 分钟 | `[`x`]` |
| 1   | 单体 Agent 基础      | 1 天   | `[`x`]` |
| 2   | Rules 规则体系       | 1 天   | `[ ]`   |
| 3   | Skills 技能体系      | 1 天   | `[ ]`   |
| 4   | MCP 外部工具         | 1～2 天 | `[ ]`   |
| 5   | Plan 模式          | 0.5 天 | `[ ]`   |
| 6   | 子代理 Subagents    | 1 天   | `[ ]`   |
| 7   | 多 Agent + n8n 协同 | 1～2 天 | `[ ]`   |


---

## 第 0 章：环境与界面

### 学习目标

- 熟悉 Cursor 的 Chat、Agent、Composer 入口与模式切换
- 完成 n8n 本地或 Docker 安装，能打开编辑器并手动创建一个空工作流

### 核心概念

- **Agent 模式：** 可读写工作区、调用终端与工具的多步执行模式
- **Ask / Agent / Plan：** 只读问答、自动执行、先规划后执行
- **n8n 工作流：** 由触发器 + 节点 + 连接组成的自动化图

### n8n 协同点

- 本章不写复杂逻辑，目标是 **「Cursor 与 n8n 在同一台机器或可访问的网络内」**，为后续导入 JSON、Webhook 联调做准备

### 练手案例 0-A：Cursor 环境自检

> **案例说明：** 确认 Agent 能读文件、跑命令，避免后续章节环境问题。


| 步骤  | 操作                                                   | 注释                                    |
| --- | ---------------------------------------------------- | ------------------------------------- |
| 1   | 在 Cursor 中打开本仓库根目录                                   | 确保左侧文件树能看到 `README.md`                |
| 2   | 切换到 **Agent** 模式，输入：「读取 README.md 并用三句话总结」           | 验证 Agent 具备 `@Read` 类文件访问能力           |
| 3   | 让 Agent 执行：`node -v` 或 `python --version`（按本机已安装运行时） | 验证终端可用；若无 Node，记录后续 n8n 用 Docker 安装   |
| 4   | 在 Chat 中 `@README.md` 引用文件后再提问                       | 理解 **显式上下文引用**，后续 `@workflow.json` 同理 |


**子任务打钩：**

- [x] 已成功打开本仓库为 Cursor 工作区
- [x] Agent 模式能读取并总结 `README.md`
- [x] 终端命令有正常输出（或已确认用 Docker 替代本机 Node）
- [x] 尝试过 `@` 引用文件提问

### 练手案例 0-B：n8n 环境就绪

> **案例说明：** 安装 n8n 并创建第一个空工作流，建立「自动化画布」概念。


| 步骤  | 操作                                                                           | 注释                            |
| --- | ---------------------------------------------------------------------------- | ----------------------------- |
| 1   | 任选一种方式安装 n8n：Docker `n8nio/n8n`、npm `n8n`、或官方 Desktop                        | 自托管推荐 Docker，端口默认 `5678`      |
| 2   | 浏览器打开 `http://localhost:5678`，完成首次登录/注册                                      | 记录访问 URL，第 4 章 Webhook 会用到    |
| 3   | 新建工作流，添加 **Manual Trigger** + **Set** 节点，Set 中增加字段 `source: cursor-tutorial` | 手动 Execute 一次，在 OUTPUT 中看到该字段 |
| 4   | 将工作流命名为 `cursor-ch0-sandbox`，**不必激活**                                        | 命名规范与第 2 章 Rules 对齐           |


**子任务打钩：**

- [x] n8n 可访问且能登录
- [x] 已创建含 Manual Trigger 的测试工作流
- [x] Execute 后在 Set 节点 OUTPUT 中看到 `source: cursor-tutorial`
- [x] 工作流已保存为 `cursor-ch0-sandbox`

### 第 0 章验收清单

- [x] 能说明 Chat / Agent / Plan 三种模式的区别
- [x] 完成练手案例 0-A、0-B 的全部子任务
- [x] 记录 n8n 访问地址（如 `http://localhost:5678`）供后续章节使用

### 常见问题


| 现象              | 处理                                 |
| --------------- | ---------------------------------- |
| Agent 无法跑终端     | 检查 Cursor 设置中的终端/沙箱权限              |
| n8n 端口被占用       | 修改 Docker 映射端口，如 `-p 5679:5678`    |
| 看不到 AI Agent 节点 | 确认 n8n 版本 ≥ 1.x 且为自托管；Cloud 部分能力受限 |


---

## 第 1 章：单体 Agent 基础

### 学习目标

- 会用自然语言驱动 Agent 完成「读 → 改 → 验证」闭环
- 能用 Agent 生成一份**最小可导入**的 n8n 工作流 JSON

### 核心概念

- **Prompt 结构：** 目标、约束、验收标准、输出格式
- **n8n 导出 JSON：** 工作流图的结构化表示，可 Import from File 导入

### n8n 协同点

- 单体 Agent 是 **n8n JSON 的第一生产者**：先用 Agent 生成 `Manual Trigger → Set` 的最小流，再导入 n8n 验证

### 练手案例 1-A：README 小改 + 自检

> **案例说明：** 练习「提需求 → Agent 修改 → 人工 diff 验收」，不涉及 n8n。


| 步骤  | 操作                                              | 注释                    |
| --- | ----------------------------------------------- | --------------------- |
| 1   | 新建分支或备份（可选）                                     | 便于对比 Agent 改动         |
| 2   | 对 Agent 说：「在 README 学习进度总览表下方增加一行说明：勾选请用 `[x]`」 | 约束输出范围，避免无关文件改动       |
| 3   | 在 Source Control 中查看 diff                       | 仅应改动 `README.md` 相关段落 |
| 4   | 若改动有误，用「只改 XXX，不要动 YYY」纠正                       | 练习 **增量修正** Prompt    |


**子任务打钩：**

- [x] Agent 完成了预期 markdown 修改
- [x] diff 范围符合预期，无无关文件
- [x] 至少做过一次 Prompt 纠正

### 练手案例 1-B：生成首个 n8n workflow.json

> **案例说明：** 用 Agent 生成符合 n8n 导入格式的 JSON，并在 n8n 中成功导入。


| 步骤  | 操作                                                     | 注释                                            |
| --- | ------------------------------------------------------ | --------------------------------------------- |
| 1   | 对 Agent 明确输出要求，示例 Prompt 见下方                           | **必须**要求「仅输出合法 JSON，节点含 Manual Trigger + Set」 |
| 2   | 将 Agent 输出保存为仓库根目录 `workflow.json`                     | 先不追求节点 ID 完美，以能导入为准                           |
| 3   | n8n：**Workflow → Import from File** 选择 `workflow.json` | 导入后打开 graph 检查连线                              |
| 4   | Execute workflow，确认 Set 节点输出与 Prompt 一致                | 失败则把 n8n 报错贴回 Agent 修复 JSON                   |


**推荐 Prompt 模板（可复制）：**

```text
请在项目根目录创建 workflow.json，内容为 n8n 可导入的工作流 JSON。
要求：
1. 一个 Manual Trigger 连接一个 Set 节点
2. Set 节点写入字段：project=cursor-agent-tutorial, chapter=1
3. 节点 name 使用英文，便于后续 Rules 校验
4. 只创建/修改 workflow.json，不要改其他文件
验收：JSON 可被 n8n Import from File 成功导入。
```

**子任务打钩：**

- [x] 根目录存在 `workflow.json`
- [x] n8n 导入无报错
- [x] Manual Trigger → Set 连线正确
- [x] Execute 后 OUTPUT 含 `project` 与 `chapter` 字段

### 第 1 章验收清单

- [x] 能写一个含「目标 / 约束 / 验收」三要素的 Agent Prompt
- [x] 练手案例 1-A、1-B 子任务全部完成
- [x] 成功将 Agent 生成的 JSON 导入 n8n 并执行一次

### 常见问题


| 现象           | 处理                                 |
| ------------ | ---------------------------------- |
| JSON 导入失败    | 让 Agent 对照 n8n 导出的一份简单 JSON 对齐字段结构 |
| Agent 改了多余文件 | Prompt 中加「只修改 workflow.json」       |


---

## 第 2 章：Rules 规则体系

### 学习目标

- 理解 Project Rules（`.cursor/rules/*.mdc`）如何持续影响 Agent 行为
- 建立 **n8n 工作流命名与 JSON 结构** 的项目级规范

### 核心概念

- **Rule 类型：** Always / Auto Attached / Agent Requested / Manual
- **globs：** 仅编辑匹配路径时注入规则，如 `**/workflow.json`

### n8n 协同点

- 用 Rules 固定：`workflow 命名前缀`、`必含 AI Agent 节点时的连接模式`、`禁止硬编码 API Key` 等，减少 Agent 每次重复说明

### 练手案例 2-A：通用编码规范 Rule

> **案例说明：** 从模板复制 Rule，感受 Agent 写代码时的风格约束。


| 步骤  | 操作                                                                            | 注释                        |
| --- | ----------------------------------------------------------------------------- | ------------------------- |
| 1   | 执行上方「首次克隆后一键复制」，或仅复制 `examples/rules/coding-standards.mdc` → `.cursor/rules/` | `alwaysApply: true` 影响全项目 |
| 2   | 要求 Agent 新建一个 `utils/formatDate.ts`（或 `.js`）                                  | 观察是否遵循 Rule 中的命名、注释约定     |
| 3   | 故意违反 Rule 让 Agent 重构                                                          | 验证 Rule 是否被读取             |


**子任务打钩：**

- [x] `.cursor/rules/` 下至少有一条生效的 Rule
- [x] Agent 生成代码风格与 Rule 一致
- [x] 能说明该 Rule 是 always 还是 glob 触发

### 练手案例 2-B：n8n 工作流 Rule

> **案例说明：** 专门为 `workflow.json` 定义结构规范，服务后续自动生成。


| 步骤  | 操作                                                                      | 注释                       |
| --- | ----------------------------------------------------------------------- | ------------------------ |
| 1   | 确认 `examples/rules/n8n-workflow.mdc` 已复制到 `.cursor/rules/`              | 模板已存在于 `examples/rules/` |
| 2   | Rule 内容至少包含：节点 `name` 英文、工作流 `name` 以 `cursor-` 前缀、JSON 中不得出现真实 API Key | 密钥一律用 n8n Credentials    |
| 3   | 让 Agent **重新生成** 第 1 章 workflow.json                                    | 对比应用 Rule 前后 diff        |
| 4   | 再次 Import 到 n8n 并 Execute                                               | 确认规范未破坏可运行性              |


**n8n-workflow Rule 要点（写入 Rule 文件）：**

```markdown
- workflow.name 必须以 cursor- 开头
- 节点 name 使用英文 PascalCase 或 n8n 默认风格
- 不得在 JSON 中硬编码 secret、token、password
- 若包含 AI Agent 节点，必须同时定义 lmChat 模型子节点连接（LangChain 类连接）
```

**子任务打钩：**

- [x] `n8n-workflow.mdc` 已创建并对 `workflow.json` 生效
- [x] regenerated 的 JSON 满足命名与前缀约定
- [x] n8n 导入并 Execute 成功
- [x] JSON 中无 plaintext 密钥

### 第 2 章验收清单

- [x] 能解释 Rule 四种应用类型的区别
- [x] 练手案例 2-A、2-B 子任务全部完成
- [x] 至少一条 Rule 专门服务 n8n JSON 生成

### 常见问题


| 现象       | 处理                                  |
| -------- | ----------------------------------- |
| Rule 不生效 | 检查文件是否在 `.cursor/rules/`，扩展名 `.mdc` |
| glob 未触发 | 编辑时需打开或 `@workflow.json` 引用目标文件     |


---

## 第 3 章：Skills 技能体系

### 学习目标

- 创建可复用的 `SKILL.md`，让 Agent 在特定任务上按固定流程执行
- 编写 **n8n AI Agent 工作流设计** Skill，统一需求→方案→JSON 流程

### 核心概念

- **Skill：** 存放在 `.cursor/skills/` 或用户 skills 目录，Agent 按描述自动选用
- **与 Rule 区别：** Rule 偏约束；Skill 偏 **分步骤操作手册**

### n8n 协同点

- 将「需求分析 → 节点清单 → 架构确认 → 生成 workflow.json」固化为 Skill，与你后续 n8n 产品化流程一致

### 练手案例 3-A：PR 描述 Skill（模板练习）

> **案例说明：** 先用通用 Skill 熟悉目录结构与 frontmatter。


| 步骤  | 操作                                                                              | 注释                         |
| --- | ------------------------------------------------------------------------------- | -------------------------- |
| 1   | 复制 `examples/skills/pr-description/SKILL.md` 到 `.cursor/skills/pr-description/` | 保持 `name`、`description` 清晰 |
| 2   | 模拟一次 git 改动，让 Agent 「按 pr-description skill 写 PR 描述」                            | 验证 Agent 是否读取 Skill 步骤     |
| 3   | 检查输出是否含 Summary / Test plan 结构                                                  | 与 Skill 内模板一致              |


**子任务打钩：**

- [ ] Skill 文件路径正确
- [ ] Agent 显式按 Skill 步骤输出
- [ ] 输出结构符合 Skill 模板

### 练手案例 3-B：n8n AI Agent 设计 Skill

> **案例说明：** 创建本仓库核心 Skill，后续第 7 章多 Agent 编排会复用。


| 步骤  | 操作                                                                                  | 注释                                 |
| --- | ----------------------------------------------------------------------------------- | ---------------------------------- |
| 1   | 复制 `examples/skills/n8n-agent-design/SKILL.md` → `.cursor/skills/n8n-agent-design/` | 模板已含完整 `/确认` → `/构建` 流程            |
| 2   | Skill 必须定义阶段：`需求澄清 → 方案表 → /确认 → 架构 → /构建 JSON`                                     | 与 README 章节验收对齐                    |
| 3   | 用真实小需求测试：「Webhook 收到表单后，AI Agent 分类并写入 Set 节点输出」                                    | Agent 应先出节点清单，**等你确认后再生成 JSON**    |
| 4   | 生成 JSON 导入 n8n 测试                                                                   | Webhook 路径记录到 README 或 TUTORIAL 备忘 |


**Skill 必须包含的章节（检查清单）：**

- [ ] 何时启用本 Skill（description 关键词：n8n、workflow、AI Agent）
- [ ] 默认模型约定（如 DeepSeek v3 / 用户指定覆盖）
- [ ] 节点清单表格模板（序号、节点名、类型、功能）
- [ ] AI Agent + 工具节点的标准连接说明（tools → Agent，lm → Agent）
- [ ] 输出 `workflow.json` 的文件路径与命名规则（引用第 2 章 Rule）

**子任务打钩：**

- [ ] `n8n-agent-design/SKILL.md` 已创建
- [ ] 测试需求产出节点清单且经人工确认后才生成 JSON
- [ ] 工作流在 n8n 中可导入；Webhook 触发有响应（若已测）

### 第 3 章验收清单

- [ ] 能说明 Skill 与 Rule 的分工
- [ ] 练手案例 3-A、3-B 子任务全部完成
- [ ] n8n-agent-design Skill 可独立支撑一次「从需求到 JSON」的完整流程

### 常见问题


| 现象              | 处理                                                          |
| --------------- | ----------------------------------------------------------- |
| Agent 未加载 Skill | 检查 `description` 是否含任务关键词；对话中显式提「使用 n8n-agent-design skill」 |
| 跳过确认直接构建        | 在 Skill 中写明「用户输入 /确认 前禁止写 workflow.json」                    |


---

## 第 4 章：MCP 外部工具

### 学习目标

- 配置 MCP Server，使 Agent 能调用外部能力（HTTP、浏览器、n8n API 等）
- 理解 **Cursor MCP** 与 **n8n 节点集成** 的边界

### 核心概念

- **MCP：** Model Context Protocol，为 Agent 提供工具与资源
- **n8n Public API：** 管理端点，可列出/激活/执行工作流（需 API Key）

### n8n 协同点


| 方式      | Cursor 侧                  | n8n 侧                 |
| ------- | ------------------------- | --------------------- |
| Webhook | Agent 用 HTTP 工具 POST 测试数据 | Webhook 节点接收          |
| n8n API | MCP 或 curl 触发 Execute     | Settings → API 创建 Key |
| 日志回读    | MCP 读文件或 HTTP 拉取执行记录      | Executions 列表         |


### 练手案例 4-A：启用示例 MCP

> **案例说明：** 使用仓库 `examples/mcp.json` 配置至少一个 MCP（如 cursor-ide-browser 或官方文档示例）。


| 步骤  | 操作                                      | 注释                       |
| --- | --------------------------------------- | ------------------------ |
| 1   | 将 `examples/mcp.json` 合并到 Cursor MCP 配置 | 路径：Cursor Settings → MCP |
| 2   | 重启或刷新 MCP，确认 Server 状态为 connected       | 失败则查看 MCP 日志             |
| 3   | 让 Agent 调用该 MCP 的一个只读工具（如 list、fetch）   | 验证工具 schema 被正确读取        |


**子任务打钩：**

- [ ] 至少一个 MCP Server 连接成功
- [ ] Agent 成功调用 MCP 工具并返回结果
- [ ] 能说明该 MCP 提供的工具名称与用途

### 练手案例 4-B：n8n Webhook 联调

> **案例说明：** n8n 侧 Webhook 收请求，Cursor 侧 Agent 通过 HTTP 发起测试。


| 步骤  | 操作                                                                         | 注释                            |
| --- | -------------------------------------------------------------------------- | ----------------------------- |
| 1   | 在 n8n 新建工作流：`Webhook` → `Set`（写入 `receivedAt`、`body`）                      | Webhook Method: POST          |
| 2   | **激活** 工作流，复制 Test URL                                                     | Production URL 需工作流激活         |
| 3   | 将 Webhook URL 写入 `examples/mcp.json` 同级备忘或 `.env.example`（勿提交真实密钥）         | 仅示例变量名 `N8N_WEBHOOK_TEST_URL` |
| 4   | 让 Agent 用 curl 或 HTTP Request 向 Webhook POST `{"event":"cursor-mcp-test"}` | 在 n8n Executions 看到成功记录       |


**子任务打钩：**

- [ ] Webhook 工作流已激活
- [ ] Cursor 侧成功 POST 且 n8n 有 Execution
- [ ] Set 节点 OUTPUT 含 POST body 内容

### 练手案例 4-C（可选）：n8n API 执行工作流

> **案例说明：** 通过 n8n API 触发已有 workflow id，为第 7 章自动化部署打基础。


| 步骤  | 操作                                                                       | 注释                                         |
| --- | ------------------------------------------------------------------------ | ------------------------------------------ |
| 1   | n8n Settings → API → 创建 API Key                                          | Key 仅存 n8n Credentials 或本机 env，**勿写入 Git** |
| 2   | 记录目标 workflow id（URL 或 API 列表）                                           |                                            |
| 3   | Agent 使用 HTTP 工具调用 `POST /api/v1/workflows/{id}/activate` 或 execute 相关端点 | 以你 n8n 版本文档为准                              |
| 4   | 核对 Executions                                                            | API 与手动 Execute 结果一致                       |


**子任务打钩：**

- [ ] API Key 已创建且未泄露到仓库
- [ ] 成功通过 API 触发或激活工作流
- [ ] 能口述 Webhook 与 API 两种衔接方式的适用场景

### 第 4 章验收清单

- [ ] 练手案例 4-A、4-B 子任务全部完成（4-C 可选但推荐）
- [ ] 能画简单数据流：Cursor → Webhook → n8n 节点链
- [ ] 掌握「密钥不进仓库」原则

### 常见问题


| 现象          | 处理                             |
| ----------- | ------------------------------ |
| Webhook 404 | 工作流未激活或 URL 用错 Test/Production |
| MCP 工具报错    | 先读 tools schema 再调用；检查权限       |


---

## 第 5 章：Plan 模式

### 学习目标

- 对复杂 n8n 流 **先 Plan 再 Agent 构建**，减少返工
- 会把 Plan 输出与第 3 章 Skill 的「节点清单」对齐

### 核心概念

- **Plan 模式：** 只读规划，不直接改文件；适合架构与节点选型
- **适用边界：** 多分支、多系统集成、需人工确认的工作流

### n8n 协同点

- 复杂流（如：Webhook → 清洗 → AI Agent → 条件分支 → Slack + 数据库）必须先 Plan，再 `/构建` JSON

### 练手案例 5-A：Plan 一个三节点以上的 n8n 流

> **案例说明：** 只出规划，不写 JSON。


| 步骤  | 操作                                                         | 注释               |
| --- | ---------------------------------------------------------- | ---------------- |
| 1   | 切换到 **Plan** 模式                                            | 确认不会自动改文件        |
| 2   | 输入需求：「设计 n8n 工作流：每日 9 点定时拉取 RSS，AI Agent 摘要，结果通过 Email 发送」 | 故意跨触发、AI、通知三类节点  |
| 3   | 检查 Plan 是否含：触发器选型、节点列表、数据流、失败重试策略                          | 与 Skill 中方案表字段对齐 |
| 4   | 人工标注修改意见后再开 Agent 实现                                       | 模拟 `/确认` 流程      |


**Plan 输出应包含（打钩）：**

- [ ] 触发器类型及 cron 表达式思路
- [ ] 每个节点 name / type / 输入输出说明
- [ ] AI Agent 与 lmChat、工具的连接关系
- [ ] 错误处理或 Error Workflow 建议

**子任务打钩：**

- [ ] 使用 Plan 模式完成上述需求规划
- [ ] Plan 未擅自修改仓库文件
- [ ] 规划经人工确认后再进入 Agent 构建（可放在第 7 章统一构建）

### 练手案例 5-B：Plan vs 直接 Agent 对比

> **案例说明：** 同一需求各做一次，体会返工率差异。


| 步骤  | 操作                                                      | 注释         |
| --- | ------------------------------------------------------- | ---------- |
| 1   | 需求：「Webhook 接收 GitHub issue，AI 判断 priority，高优先级发 Slack」 | 中等复杂度      |
| 2   | 记录直接 Agent 模式的修改次数与导入失败次数                               |            |
| 3   | 记录 Plan → Agent 模式的修改次数                                 | 预期 Plan 更少 |


**子任务打钩：**

- [ ] 完成对比记录（表格或简短笔记即可）
- [ ] 能说明何种 n8n 场景必须用 Plan（≥3 集成、含分支/循环）

### 第 5 章验收清单

- [ ] 练手案例 5-A、5-B 子任务全部完成
- [ ] 至少一个复杂 n8n 需求完成 Plan 且含 AI Agent 连接说明
- [ ] 理解 Plan 与 n8n-agent-design Skill 的衔接关系

### 常见问题


| 现象         | 处理                    |
| ---------- | --------------------- |
| Plan 过粗    | 要求「按 n8n 节点类型逐项列出」    |
| Plan 直接改代码 | 确认当前为 Plan 模式而非 Agent |


---

## 第 6 章：子代理 Subagents

### 学习目标

- 配置自定义子代理（如 verifier、n8n-json-builder），分工校验与生成
- 理解 **子代理** 与 **n8n 单工作流内 AI Agent 节点** 的层次差异

### 核心概念


| 概念              | 所在层    | 作用                   |
| --------------- | ------ | -------------------- |
| Cursor Subagent | IDE 编排 | 专责验证 JSON、安全审查、探索代码库 |
| n8n AI Agent 节点 | 运行时    | 生产环境工具调用与对话推理        |


### n8n 协同点

- **生成** 与 **校验** 分离：`n8n-json-builder` 子代理生成 JSON，`verifier` 子代理对照 Rule 检查后再导入 n8n

### 练手案例 6-A：verifier 子代理

> **案例说明：** 复制 `examples/agents/verifier.md`，专责挑错。


| 步骤  | 操作                                                                 | 注释            |
| --- | ------------------------------------------------------------------ | ------------- |
| 1   | 将 `examples/agents/verifier.md` 放到 `.cursor/agents/` 或用户 agents 目录 | 以 Cursor 文档为准 |
| 2   | 故意让 Agent 生成一份有问题的 `workflow.json`（如缺连接、含 fake API key）            | 测试数据          |
| 3   | 启动 verifier 子代理审查该 JSON                                            | 应指出 Rule 违反项  |
| 4   | 修复后再次 verifier 直至通过                                                |               |


**verifier 应检查项（打钩）：**

- [ ] workflow.name 前缀 `cursor-`
- [ ] 无硬编码密钥
- [ ] Manual/Webhook Trigger 存在且可达
- [ ] AI Agent 若有，则 lmChat 已连接

**子任务打钩：**

- [ ] verifier 子代理可调用
- [ ] 能检出故意植入的错误
- [ ] 修复后 verifier 通过

### 练手案例 6-B：n8n-json-builder 子代理

> **案例说明：** 专责生成 JSON，与 verifier 组成流水线。


| 步骤  | 操作                                                           | 注释                                 |
| --- | ------------------------------------------------------------ | ---------------------------------- |
| 1   | 复制 `examples/agents/n8n-json-builder.md` → `.cursor/agents/` | 模板已声明只输出 JSON，遵循 n8n-workflow Rule |
| 2   | 主 Agent 接收用户需求 → 调用 n8n-json-builder 生成 → 调用 verifier 审查     | 模拟第 7 章编排                          |
| 3   | 通过后 Import n8n Execute                                       |                                    |
| 4   | 记录一次失败→修复→再验证的完整日志                                           | 可写在 TUTORIAL.md                    |


**子任务打钩：**

- [ ] n8n-json-builder 子代理已配置
- [ ] 完成一次 builder → verifier → n8n 导入闭环
- [ ] 能说明为何不在 verifier 里同时生成 JSON（职责分离）

### 第 6 章验收清单

- [ ] 练手案例 6-A、6-B 子任务全部完成
- [ ] 至少两个子代理分工明确（生成 / 验证）
- [ ] 对照 n8n 官方说明，能区分 Cursor 子代理与 n8n AI Agent 节点

### 常见问题


| 现象          | 处理                                                    |
| ----------- | ----------------------------------------------------- |
| 子代理未被调用     | 主 Agent Prompt 中写明「先调用 n8n-json-builder，再调用 verifier」 |
| verifier 误报 | 细化 verifier.md 检查清单，与 Rule 同步                         |


---

## 第 7 章：多 Agent + n8n 协同

### 学习目标

- 编排 **Plan → Skill → 子代理生成/校验 → MCP 触发 n8n → 回读 Execution** 全链路
- 交付一份可导入、可激活、可Webhook/API 触发的 **生产级示例 workflow.json**

### 核心概念

- **编排：** 顺序与并行由 Cursor 主 Agent + 子代理完成；**运行时**由 n8n 调度
- **人机协同：** n8n 负责 7×24 触发；Cursor 负责变更 workflow 与排错

### n8n 协同点（本章总目标）

```text
需求 → Plan 节点清单 → /确认 → n8n-json-builder 生成 JSON
     → verifier 校验 → 导入 n8n → MCP/Webhook 测试
     → Executions 回读 → 文档更新（README 进度 / TUTORIAL）
```

### 练手案例 7-A：端到端协同流

> **案例说明：** 完成一个含 **Webhook + AI Agent（或 Code/Set 模拟）+ 结构化输出** 的工作流，从 Cursor 全链路交付。


| 阶段       | 操作                                                                             | 注释                         |
| -------- | ------------------------------------------------------------------------------ | -------------------------- |
| **需求**   | 示例：「客户提交 support 表单 Webhook，AI 分类为 billing/technical/other，写入 Set 并返回 JSON 响应」 | 可替换为你的真实业务                 |
| **Plan** | Plan 模式输出节点表与连接图                                                               | 含 Error 分支更佳               |
| **确认**   | 人工回复 `/确认` 或等效确认语                                                              | 对齐 Skill 流程                |
| **构建**   | n8n-json-builder 生成 `workflow.json`                                            | 应用第 2、3 章 Rule/Skill       |
| **校验**   | verifier 子代理审查                                                                 | 不通过则回到构建                   |
| **部署**   | n8n Import → Activate                                                          |                            |
| **联调**   | Agent 经 MCP/HTTP POST Webhook 样例数据                                             | 至少 3 条不同 classification 用例 |
| **回读**   | 在 n8n Executions 核对 OUTPUT；可选 API 拉取日志                                         | 截图或笔记记入 TUTORIAL           |
| **文档**   | 更新 README 进度总览与本章打钩                                                            | 保持单一事实来源                   |


**分类测试用例（POST body 示例）：**

```json
{"ticketId":"T-001","message":"无法开具发票","email":"a@example.com"}
{"ticketId":"T-002","message":"API 返回 500","email":"b@example.com"}
{"ticketId":"T-003","message":"你好","email":"c@example.com"}
```

**子任务打钩：**

- [ ] Plan 节点清单已确认
- [ ] `workflow.json` 通过 verifier
- [ ] n8n 工作流已激活
- [ ] 3 条 Webhook 测试用例 Executions 均成功
- [ ] 响应体或 Set OUTPUT 含 `category` 字段且分类合理
- [ ] README 第 7 章与学习进度总览已勾选

### 练手案例 7-B：变更迭代（模拟生产）

> **案例说明：** 模拟「需求变更」：增加 Slack 通知节点，走同一编排 pipeline。


| 步骤  | 操作                                              | 注释                  |
| --- | ----------------------------------------------- | ------------------- |
| 1   | 新需求：「当 category=billing 时，额外 Slack 通知 #finance」 | 变更前先 Plan 增量        |
| 2   | 重复 构建 → 校验 → 导入（可 n8n 内 Save 或覆盖导入）             | 注意版本管理              |
| 3   | 仅 billing 用例触发 Slack（或 Set 模拟 slackSent: true）  | 无 Slack 凭据可用 Set 模拟 |
| 4   | verifier 增加对 Slack 节点/credential 引用检查           | 更新 Rule/verifier    |


**子任务打钩：**

- [ ] 增量 Plan 已记录
- [ ] billing 用例走新分支成功
- [ ] non-billing 用例不误触发通知分支
- [ ] verifier 与 Rule 已同步更新

### 第 7 章验收清单

- [ ] 练手案例 7-A、7-B 全部子任务完成
- [ ] 具备「Cursor 设计 + n8n 运行 + MCP/Webhook 联调」完整闭环
- [ ] 仓库内 `workflow.json` 与 n8n 中激活版本一致（或文档说明差异）
- [ ] 全教程 [学习进度总览](#学习进度总览) 八章均已 `[x]`

### 常见问题


| 现象                   | 处理                                              |
| -------------------- | ----------------------------------------------- |
| AI Agent 节点导入失败      | 检查 n8n 版本与 LangChain 节点连接；先用 Set 模拟再通过 Agent 替换 |
| Webhook 生产/测试 URL 混淆 | 激活后用 Production URL；测试阶段用 Listen 模式             |
| Cursor 与 n8n 状态不同步   | 以 n8n Executions 为准；workflow.json 入 Git 作版本源    |


---

## 官方文档

### Cursor

- [Cursor 文档（中文）](https://cursor.com/cn/docs)
- [子代理 Subagents](https://cursor.com/cn/docs/subagents.md)
- [Rules](https://cursor.com/docs/context/rules)
- [Skills](https://cursor.com/docs/context/skills)
- [Plan 模式](https://cursor.com/docs/agent/planning)
- [MCP](https://cursor.com/docs/context/mcp)

### n8n（协同参考）

- [n8n 文档](https://docs.n8n.io/)
- [AI Agent 节点](https://docs.n8n.io/integrations/builtin/cluster-nodes/root-nodes/n8n-nodes-langchain.agent/)
- [Webhook 节点](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.webhook/)
- [n8n API](https://docs.n8n.io/api/)
- [工作流模板库](https://n8n.io/workflows/)

---

## 附录：指令与维护约定


| 指令 / 场景 | 含义                                                 |
| ------- | -------------------------------------------------- |
| `/确认`   | 方案阶段结束，可进入架构与 JSON 构建（与 n8n-agent-design Skill 一致） |
| `/构建`   | 生成或更新 `workflow.json`                              |
| `/状态`   | 对照本 README 进度总览与各章验收清单                             |
| 进度勾选    | 仅在本 README 打钩                                      |


**维护原则：** `README.md` 为练手案例与验收清单的**唯一权威**；`TUTORIAL.md` 补充概念深度；`workflow.json` 为 n8n 可导入产物。三者内容冲突时，以本章验收标准与 n8n 实际 Executions 结果为准修正文档。

---

**最后建议：** 完成第 7 章后，用真实业务替换练手案例中的示例需求，保留 Rule + Skill + 双子代理 + n8n 激活工作流这一套协同骨架，即可持续扩展自动化能力。