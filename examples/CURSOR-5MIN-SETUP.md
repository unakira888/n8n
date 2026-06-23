# Cursor 配套配置 · 5 分钟安装清单

> 把本项目的 **Rules / Skills / 子代理 / MCP** 装到自己的 Cursor 里。  
> **不会 Git 也没关系** — 看下面「方式 A」即可。

---

## 先选一种拿文件的方式

| 方式 | 适合谁 | 需要 Git？ |
|------|--------|:----------:|
| **A. 复制文件夹 / 发 zip** | 新手、同事之间传配置 | 否 |
| **B. Git 克隆** | 团队长期协作、有 GitHub 账号 | 是 |

---

## 方式 A：不用 Git（推荐新手）

### 你是「分享者」（把配置给别人）

1. 打开文件夹 `E:\CursorPrac`（或你放项目的那个目录）
2. 把整个文件夹 **压缩成 zip**（右键 → 发送到 → 压缩文件夹）
3. 用微信 / 邮件 / 网盘 把 zip 发给对方
4. 同时把本文件 `examples/CURSOR-5MIN-SETUP.md` 发过去（zip 里已包含，可不再单独发）

**至少要包含这些目录/文件：**

```text
examples/          ← Rules、Skills、MCP 模板（必带）
.env.example       ← 环境变量模板（必带）
CURSOR-5MIN-SETUP.md 在 examples/ 里
```

### 你是「接收者」（别人发给你 zip）

1. 解压 zip 到任意位置，例如 `D:\CursorPrac`
2. 打开 **Cursor** → 菜单 **File → Open Folder** → 选解压后的 `CursorPrac` 文件夹
3. 从下面 **「第 1 步」** 开始做（复制 `examples` → `.cursor`）

> **项目根目录** = 能看到 `examples` 文件夹、`README.md` 的那一层，不是 `examples` 里面。

---

## 方式 B：用 Git 克隆（可选，团队用）

**「仓库地址」是什么？**  
就是 GitHub / GitLab 等网站上的一个链接，形如：

```text
https://github.com/你的用户名/CursorPrac.git
```

别人用这个链接可以把整个项目下载到电脑。  
**你现在的 `E:\CursorPrac` 只在本地，还没有上传到 GitHub，所以没有这个地址。** 不影响使用方式 A 分享。

若以后想要仓库地址：

1. 注册 [GitHub](https://github.com/) 账号
2. 网站右上角 **+** → **New repository** → 起名 `CursorPrac` → Create
3. 页面上会显示 **HTTPS 地址**（就是仓库地址）
4. 在本机项目里按 GitHub 提示 `git push` 上传（需要时再学即可）

克隆命令（**只有对方给了仓库地址**才用）：

```bash
git clone https://github.com/某人/CursorPrac.git
cd CursorPrac
```

然后用 Cursor **Open Folder** 打开该文件夹，从 **「第 1 步」** 继续。

---

## 你会得到什么

| 组件 | 装完后 Agent 能做什么 |
|------|------------------------|
| **Rules** | 编码规范、n8n JSON 生成约束 |
| **Skills** | n8n 工作流设计（`/确认` `/构建`）、PR 描述生成 |
| **子代理** | `n8n-json-builder` 写 JSON、`verifier` 校验 JSON |
| **MCP（可选）** | Agent 通过 fetch 等工具访问 HTTP |

---

## 第 0 步：准备（1 分钟）

- [ ] 已安装 [Cursor](https://cursor.com/)
- [ ] 项目已在电脑上（**方式 A：解压 zip** 或 **方式 B：git clone**）
- [ ] 用 Cursor **Open Folder** 打开了**项目根目录**（能看到 `examples` 文件夹）

> **Windows 用户：** 在 Cursor 里按 `` Ctrl+` `` 打开终端，确认当前目录是项目根。  
> **macOS / Linux 用户：** 用文末「附录：Bash 一键命令」。

---

## 第 1 步：复制 Rules / Skills / 子代理（2 分钟）

在 **仓库根目录** 打开终端，执行：

### Windows（PowerShell）

```powershell
New-Item -ItemType Directory -Force -Path .cursor/rules, .cursor/skills/pr-description, .cursor/skills/n8n-agent-design, .cursor/agents | Out-Null
Copy-Item examples/rules/*.mdc .cursor/rules/
Copy-Item examples/skills/pr-description/SKILL.md .cursor/skills/pr-description/
Copy-Item examples/skills/n8n-agent-design/SKILL.md .cursor/skills/n8n-agent-design/
Copy-Item examples/agents/*.md .cursor/agents/
```

### 复制完成后，目录应类似：

```text
.cursor/
├── rules/
│   ├── coding-standards.mdc
│   └── n8n-workflow.mdc
├── skills/
│   ├── n8n-agent-design/SKILL.md
│   └── pr-description/SKILL.md
└── agents/
    ├── n8n-json-builder.md
    └── verifier.md
```

- [ ] `.cursor/rules/` 下有 2 个 `.mdc` 文件
- [ ] `.cursor/skills/` 下有 2 个 Skill 目录
- [ ] `.cursor/agents/` 下有 2 个 `.md` 文件

---

## 第 2 步：配置环境变量（30 秒）

```powershell
Copy-Item .env.example .env
```

用编辑器打开 `.env`，按需填写（本地 n8n 可先保持默认）：

```env
N8N_BASE_URL=http://localhost:5678
N8N_WEBHOOK_TEST_URL=http://localhost:5678/webhook-test/your-path
N8N_API_KEY=
```

- [ ] 已有 `.env` 文件（**勿提交 Git**）
- [ ] 若暂不做 n8n 联调，可先留空 `N8N_API_KEY`

---

## 第 3 步：配置 MCP（可选，1 分钟）

仅当你需要 Agent 调用外部 HTTP 工具时做这一步。

### 3.1 安装 Python 依赖

```powershell
pip install mcp-server-fetch
```

### 3.2 写入 MCP 配置

**方式 A（推荐，跟项目走）：** 复制模板到项目

```powershell
Copy-Item examples/mcp.json .cursor/mcp.json
```

**方式 B：** Cursor **Settings → MCP**，把 `examples/mcp.json` 里 `mcpServers` 段合并进去。

### 3.3 重载并检查

- [ ] Cursor 命令面板（`Ctrl+Shift+P`）→ **Developer: Reload Window**
- [ ] **Settings → MCP** 里 `fetch` 显示 **Connected**（绿色）
- [ ] 若 Error，点 **Show Output** 看是否缺 Python 或包未安装

---

## 第 4 步：验证是否生效（1 分钟）

### 4.1 Rule 是否生效

1. 在 Cursor 打开任意 `.ts` 或项目文件
2. **Settings → Rules**，应能看到项目 Rules（如 `coding-standards`、`n8n-workflow`）

- [ ] 能看到项目 Rules

### 4.2 Skill 是否生效

在 Agent 对话里输入：

```text
/状态
```

或描述 n8n 相关需求，例如：

```text
帮我设计一个 Webhook 触发的 n8n AI Agent 工作流
```

- [ ] Agent 能识别 n8n 相关 Skill（会按 `/确认` → `/构建` 流程引导）

### 4.3 子代理（进阶，可选）

生成 workflow JSON 后，可说：

```text
请用 verifier 子代理检查 workflow.json
```

- [ ] （可选）verifier / n8n-json-builder 能被调用

---

## 完成 ✅

全部打勾后，你已有与分享者一致的 Cursor Agent 配置。

**常用指令（在本项目 Chat 里）：**

| 指令 | 作用 |
|------|------|
| `/确认` | 认可方案，进入架构设计 |
| `/构建` | 生成或更新 `workflow.json` |
| `/状态` | 查看 README 进度 |

**延伸阅读：**

- 项目约定：[`AGENTS.md`](./AGENTS.md)
- 概念详解：[`../TUTORIAL.md`](../TUTORIAL.md)

---

## 常见问题（30 秒排查）

| 现象 | 处理 |
|------|------|
| Rule 不生效 | 确认 `.cursor/rules/*.mdc` 存在；Reload Window |
| Skill 不被选用 | 确认路径是 `.cursor/skills/<名>/SKILL.md`，不是 `examples/` |
| MCP 报 Error | `pip install mcp-server-fetch`；确认 `python` 在 PATH 里 |
| 子代理找不到 | 确认文件在 `.cursor/agents/`，文件名与 Agent 配置一致 |
| `.env` 被 Git 跟踪 | 不要 `git add .env`；只提交 `.env.example` |

---

## 分享给别人时，你需要给的三样东西

1. **zip 压缩包**（整个项目文件夹，至少含 `examples/` 和 `.env.example`）— **不用 Git 就这样发**
2. **本文件** `examples/CURSOR-5MIN-SETUP.md`（zip 里已有可不再单独发）
3. **密钥说明**：API Key、Webhook URL 各自填自己的，不要发 `.env` 真值

> 若已上传到 GitHub，也可以只发 **仓库地址**（见上文「方式 B」），代替 zip。

---

## 附录：Bash 一键命令（macOS / Linux / Git Bash）

在仓库根目录执行：

```bash
mkdir -p .cursor/rules .cursor/skills/pr-description .cursor/skills/n8n-agent-design .cursor/agents
cp examples/rules/*.mdc .cursor/rules/
cp examples/skills/pr-description/SKILL.md .cursor/skills/pr-description/
cp examples/skills/n8n-agent-design/SKILL.md .cursor/skills/n8n-agent-design/
cp examples/agents/*.md .cursor/agents/
cp .env.example .env
cp examples/mcp.json .cursor/mcp.json   # 可选：MCP
pip install mcp-server-fetch            # 可选：MCP 依赖
```

然后 **Reload Window**，按上文第 4 步验收。
