# Cursor 配套配置 · Git 安装指南

> 从 GitHub 克隆本仓库，把 **Rules / Skills / 子代理 / MCP** 装到自己的 Cursor 项目里。  
> 仓库地址：**https://github.com/unakira888/n8n.git**

---

## 你会得到什么

| 组件 | 装完后 Agent 能做什么 |
|------|------------------------|
| **Rules** | 编码规范、n8n JSON 生成约束 |
| **Skills** | n8n 工作流设计（`/确认` `/构建`）、PR 描述生成 |
| **子代理** | `n8n-json-builder` 写 JSON、`verifier` 校验 JSON |
| **MCP（可选）** | Agent 通过 fetch 等工具访问 HTTP |

---

## 第 1 步：安装 Git（首次使用才需要）

- [ ] 打开 [https://git-scm.com/download/win](https://git-scm.com/download/win) 下载并安装 Git for Windows
- [ ] 安装时一路 **Next** 即可（默认选项够用）
- [ ] 安装完成后，打开 **PowerShell** 或 **Cursor 内置终端**，输入：

```powershell
git --version
```

- [ ] 能看到类似 `git version 2.x.x` 即表示安装成功

---

## 第 2 步：克隆仓库到本地

### 2.1 选一个存放目录

例如你想放在 `D:\Projects`，先进入该目录：

```powershell
cd D:\Projects
```

> 若目录不存在，先创建：`New-Item -ItemType Directory -Force -Path D:\Projects`

### 2.2 执行克隆

```powershell
git clone https://github.com/unakira888/n8n.git
```

- [ ] 命令结束后，当前目录下出现 **`n8n`** 文件夹

### 2.3 进入仓库

```powershell
cd n8n
```

### 2.4 确认文件齐全

```powershell
Get-ChildItem
```

应至少看到：

```text
examples/       ← Rules、Skills、子代理、MCP 模板
.env.example    ← 环境变量模板
README.md       ← 仓库说明
```

- [ ] 能看到 `examples` 文件夹

---

## 第 3 步：用 Cursor 打开仓库

1. 启动 **Cursor**
2. 菜单 **File → Open Folder…**（或 **文件 → 打开文件夹**）
3. 选择刚才克隆的 **`n8n`** 文件夹（例如 `D:\Projects\n8n`）
4. 若弹出「是否信任此文件夹」，点 **Yes / 信任**

- [ ] Cursor 左侧文件树能看到 `examples`、`README.md`

> **项目根目录** = 能看到 `examples` 文件夹的那一层，不是 `examples` 里面。

---

## 第 4 步：复制配置到 `.cursor/`（核心步骤）

`examples/` 是**模板**；复制到 `.cursor/` 后 Cursor 才会真正读取。

### 4.1 打开终端

在 Cursor 里按 **Ctrl + `**（反引号）打开终端，确认路径在仓库根目录（提示符含 `n8n`）。

若不在，先执行：

```powershell
cd D:\Projects\n8n    # 改成你的实际路径
```

### 4.2 创建目录并复制（Windows PowerShell）

```powershell
New-Item -ItemType Directory -Force -Path .cursor/rules, .cursor/skills/pr-description, .cursor/skills/n8n-agent-design, .cursor/agents | Out-Null
Copy-Item examples/rules/*.mdc .cursor/rules/
Copy-Item examples/skills/pr-description/SKILL.md .cursor/skills/pr-description/
Copy-Item examples/skills/n8n-agent-design/SKILL.md .cursor/skills/n8n-agent-design/
Copy-Item examples/agents/*.md .cursor/agents/
```

### 4.3 检查复制结果

```powershell
Get-ChildItem -Recurse .cursor
```

目录应类似：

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

## 第 5 步：配置环境变量

```powershell
Copy-Item .env.example .env
```

用 Cursor 打开 `.env`，按需修改（本地 n8n 可先保持默认）：

```env
N8N_BASE_URL=http://localhost:5678
N8N_WEBHOOK_TEST_URL=http://localhost:5678/webhook-test/your-path
N8N_API_KEY=
```

- [ ] 已有 `.env` 文件
- [ ] **不要**把 `.env` 提交到 Git（仓库已忽略该文件）
- [ ] 若暂不做 n8n 联调，`N8N_API_KEY` 可留空

---

## 第 6 步：配置 MCP（可选）

仅当你需要 Agent 调用外部 HTTP 工具时做这一步。

### 6.1 安装 Python 依赖

```powershell
pip install mcp-server-fetch
```

- [ ] `pip` 命令可用；若报错，先安装 [Python](https://www.python.org/downloads/) 并勾选 **Add to PATH**

### 6.2 复制 MCP 配置

```powershell
Copy-Item examples/mcp.json .cursor/mcp.json
```

### 6.3 重载 Cursor 并检查

1. **Ctrl + Shift + P** → 输入 **Developer: Reload Window** → 回车
2. 打开 **Settings → MCP**
3. 确认 `fetch` 状态为 **Connected**（绿色）

- [ ] MCP `fetch` 已 Connected
- [ ] 若 Error，点 **Show Output**，常见原因：未装 `mcp-server-fetch` 或 `python` 不在 PATH

---

## 第 7 步：验证是否生效

### 7.1 检查 Rules

1. **Settings → Rules**
2. 应能看到项目 Rules（如 `coding-standards`、`n8n-workflow`）

- [ ] 能看到项目 Rules

### 7.2 检查 Skills

在 Agent 对话里输入：

```text
帮我设计一个 Webhook 触发的 n8n AI Agent 工作流
```

- [ ] Agent 会按 n8n 相关 Skill 引导（如 `/确认` → `/构建` 流程）

### 7.3 检查子代理（可选）

```text
请用 verifier 子代理检查 workflow.json
```

- [ ] （可选）verifier / n8n-json-builder 能被调用

---

## 完成 ✅

全部打勾后，Cursor Agent 配置已就绪。

**常用指令：**

| 指令 | 作用 |
|------|------|
| `/确认` | 认可方案，进入架构设计 |
| `/构建` | 生成或更新 workflow JSON |
| `/状态` | 查看当前项目进度 |

**延伸阅读：** [`AGENTS.md`](./AGENTS.md)

---

## 以后如何更新配置

当仓库有更新时，在本地 `n8n` 目录执行：

```powershell
git pull
```

然后**重新执行第 4 步**（把 `examples/` 再复制到 `.cursor/`），因为 `.cursor/` 不会随 `git pull` 自动更新。

若你改过 `.cursor/` 里的文件，`git pull` 前建议先备份 `.cursor/`。

---

## 分享给别人

只需发 **仓库地址** 和 **本文件链接**：

```text
https://github.com/unakira888/n8n.git
```

安装步骤：克隆 → 打开 Cursor → 按本文第 4～7 步操作。  
**密钥**（API Key、Webhook URL）各自填写，不要分享 `.env` 文件。

---

## 常见问题

| 现象 | 处理 |
|------|------|
| `git clone` 要登录 | 用 GitHub 账号；HTTPS 推送/拉取需 Personal Access Token 或 [GitHub Desktop](https://desktop.github.com/) |
| `git clone` 很慢 | 检查网络；可试 GitHub Desktop 图形界面克隆 |
| Rule 不生效 | 确认 `.cursor/rules/*.mdc` 存在；Reload Window |
| Skill 不被选用 | 确认路径是 `.cursor/skills/<名>/SKILL.md`，不是 `examples/` |
| MCP 报 Error | `pip install mcp-server-fetch`；终端执行 `python --version` 确认 Python 可用 |
| 子代理找不到 | 确认文件在 `.cursor/agents/` |
| `.env` 被 Git 跟踪 | 不要 `git add .env`；只保留 `.env.example` 在仓库里 |

---

## 附录：macOS / Linux / Git Bash 一键命令

克隆并进入仓库后，在**仓库根目录**执行：

```bash
git clone https://github.com/unakira888/n8n.git
cd n8n

mkdir -p .cursor/rules .cursor/skills/pr-description .cursor/skills/n8n-agent-design .cursor/agents
cp examples/rules/*.mdc .cursor/rules/
cp examples/skills/pr-description/SKILL.md .cursor/skills/pr-description/
cp examples/skills/n8n-agent-design/SKILL.md .cursor/skills/n8n-agent-design/
cp examples/agents/*.md .cursor/agents/
cp .env.example .env
cp examples/mcp.json .cursor/mcp.json   # 可选：MCP
pip install mcp-server-fetch            # 可选：MCP 依赖
```

然后用 Cursor **Open Folder** 打开 `n8n`，**Reload Window**，按上文第 7 步验收。
