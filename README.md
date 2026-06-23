# 运营投流监控 Agent

> n8n 自托管 · 每小时监控投流数据 · DeepSeek 分析 · 飞书告警 · **全链路快照与操作审计**

---

## 项目进度

| 阶段 | 状态 |
|------|------|
| 需求分析 | ✅ 已完成 |
| 架构设计 | ✅ 已完成（含审计层，2026-06 修订） |
| JSON 构建 | ⏳ 待 `/构建` |

---

## 需求摘要

| 维度 | 说明 |
|------|------|
| **触发** | 每小时 Cron（`0 * * * *`） |
| **P0** | 全 Stub 跑通结构 + 审计写入（可倒查） |
| **P1** | **B 站三连 MAPI** + 花火 Bitable + 真实快照入库 |
| **P2+** | B 站改价 Tool、护栏 auto_safe |
| **P3+** | 巨量广告 / 千川 / 其它国内投流平台（后置） |
| **智能** | Ad Ops Agent + DeepSeek + Structured Output Parser |
| **输出** | 飞书 post 告警与建议；V1 默认 `notify_only` |
| **审计** | 每次运行：指标快照 + 操作记录 → 飞书多维表格（可倒查） |

---

## 审计核查结论（架构修订说明）

**原架构缺口：** 仅有 n8n Executions 内存日志，**没有**跨次运行的指标快照库与操作审计库；飞书推送后无法按「某单元 / 某次改价 / 某小时消耗」倒查。

**现已补充「审计层」**，贯穿 P0 起每条主链路：

| 记录类型 | 何时写入 | 用途 |
|----------|----------|------|
| **指标快照** `metrics_snapshots` | Merge + Compute Delta 之后 | 每小时各平台/单元指标、环比、异常标记 |
| **操作审计** `operation_audit` | Agent 决策、改价 Tool、飞书发送、错误分支 | 谁在何时做了什么、前后值、成功/失败 |

> P0 即写入 **Stub 数据 + 真实审计表结构**（或 Stub 写表），确保「结构跑通 = 审计跑通」，而非上线后再补。

---

## 数据流架构（含审计层）

```mermaid
flowchart TB
  subgraph main [主工作流 cursor-ad-ops-monitor]
    T1[Schedule Hourly]
    T2[Set Config + runId]
    T3[Fetch Data Sources]
    T3a[Bilibili Stub / MAPI]
    T3b[Huohuo Stub / Bitable]
    T3c[Other Platforms Stub P3+]
    T6[Merge + Compute Delta]
    T6a[Write Metrics Snapshots]
    T8[Set Agent Input]
    T9[Ad Ops Agent]
    T10[DeepSeek]
    T11[Structured Output Parser]
    T12[Route Action]
    T13[Send Feishu Report]
    T13a[Audit feishu_sent]
    T15[Tool Adjust Bid]
    T15a[Audit bid_attempt / bid_result]
    T14[Send Feishu Error]
    T14a[Audit error]

    T1 --> T2 --> T3
    T3 --> T3a & T3b & T3c --> T6
    T6 --> T6a --> T8 --> T9
    T10 --> T9
    T11 --> T9
    T15 --> T9
    T9 --> T12
    T12 --> T13 --> T13a
    T12 -->|auto_safe| T15 --> T15a --> T13
    T3 -.fail.-> T14 --> T14a
  end

  subgraph audit [飞书多维表格 审计库 P0 起]
    BT1[(metrics_snapshots)]
    BT2[(operation_audit)]
    BT3[(huohuo_orders 花火台账 P1)]
  end

  T6a --> BT1
  T13a & T14a & T15a --> BT2
  T3b -.P1.-> BT3
```

---

## 审计表结构（飞书 Bitable）

### 表 1：`metrics_snapshots`（指标快照）

| 字段 | 类型 | 说明 |
|------|------|------|
| `run_id` | 文本 | 本次执行 UUID（Set Config 生成） |
| `snapshot_at` | 日期 | 采集时间 |
| `platform` | 单选 | `bilibili_sanlian` / `huohuo` / `oceanengine`（P3+）/ `stub` |
| `entity_type` | 单选 | account / campaign / unit / archive / order |
| `entity_id` | 文本 | 平台实体 ID |
| `entity_name` | 文本 | 名称 |
| `metrics_json` | 文本 | 消耗、曝光、点击、转化、CPA、CTR、bid 等 JSON |
| `delta_pct` | 数字 | 环比变化 % |
| `is_anomaly` | 复选框 | 是否超阈值 |
| `phase` | 单选 | P0_stub / P1_live |

### 表 2：`operation_audit`（操作审计）

| 字段 | 类型 | 说明 |
|------|------|------|
| `run_id` | 文本 | 关联快照批次 |
| `logged_at` | 日期 | 记录时间 |
| `event_type` | 单选 | 见下表 |
| `platform` | 单选 | 同快照 |
| `entity_id` | 文本 | 可选 |
| `action` | 文本 | notify_only / auto_safe / escalate / error |
| `operator` | 单选 | system / agent / human |
| `before_value` | 文本 | 改价前出价等 |
| `after_value` | 文本 | 改价后出价等 |
| `status` | 单选 | success / failed / skipped |
| `detail_json` | 文本 | Agent 建议全文、API 响应摘要、错误信息 |
| `feishu_msg_id` | 文本 | 飞书消息 ID（便于关联） |

**`event_type` 枚举：**

| 值 | 含义 |
|----|------|
| `run_start` | 本轮定时任务开始 |
| `data_fetch` | 拉数成功/失败（含 stub） |
| `snapshot_written` | 快照写入完成 |
| `agent_decision` | Agent 结构化输出 |
| `bid_attempt` | 调用改价 Tool |
| `bid_result` | 改价 API 返回 |
| `feishu_sent` | 飞书消息已发 |
| `error` | 任一分支错误 |

### 表 3：`huohuo_orders`（花火台账，P1）

字段见 [花火双链路](#花火双链路)。

---

## 节点清单（修订）

### 主工作流

| # | 节点 | 功能 |
|---|------|------|
| 1 | Schedule Hourly | `0 * * * *` |
| 2 | Set Config | 开关、阈值、**runId**、审计表 token |
| 3 | Fetch Bilibili | P0 Stub / P1 MAPI |
| 4 | Fetch Huohuo | P0 Stub / P1 Bitable 读 |
| 5 | Fetch Other Platforms | P3+ Stub 占位（巨量/千川等） |
| 6 | Merge + Compute Delta | 统一 schema + 环比 |
| **7** | **Write Metrics Snapshots** | **→ Bitable `metrics_snapshots`** |
| 8 | Set Agent Input | agentPayload |
| 9 | Ad Ops Agent | 分析 + 决策 |
| 10 | DeepSeek Chat Model | 推理 |
| 11 | Structured Output Parser | JSON Schema |
| 12 | Route Action | notify / auto_safe / escalate |
| 13 | Send Feishu Report | 运营群 post |
| **14** | **Audit Log Nodes** | **各分支 → `operation_audit`** |
| 15 | Tool Adjust Bid | P2 起 B 站改价 |
| 16 | Send Feishu Error | 错误告警 |

### 改价子流程（P2 起）

| # | 节点 | 功能 |
|---|------|------|
| 17 | executeWorkflowTrigger | platform, entityId, newBid, runId |
| 18 | Switch By Platform | P2 仅 `bilibili_sanlian` |
| 19 | Update Bilibili Bid HTTP | MAPI 单元出价 |
| 20 | Set Tool Response | 含 before/after 供审计 |

---

## 花火双链路

| 链路 | 内容 | Phase |
|------|------|-------|
| **A 商单订单** | 订单元数据 | P1 读 `huohuo_orders` |
| **B 投放效果** | 稿件在三连上的消耗、转化 | P1 MAPI 稿件维度 → 写入 `metrics_snapshots` |

---

## 开发阶段计划（修订）

```mermaid
flowchart LR
  P0[P0 全Stub+审计] --> P1[P1 B站MAPI+花火]
  P1 --> P2[P2 B站改价+护栏]
  P2 --> P3[P3 巨量广告]
  P3 --> P4[P4 千川]
  P4 --> P5[P5 其它国内平台]
```

| Phase | 目标 | 数据源 | 审计 | 改价 |
|-------|------|--------|------|------|
| **P0** | **结构 + 审计跑通** | B站/花火/其它 **全 Stub** | ✅ 写 snapshots + audit（可 mock） | ❌ Tool 骨架不调用 |
| **P1** | **B 站主平台落地** | 三连 MAPI 真实拉数 + 花火 Bitable | ✅ 真实指标入库 | ❌ notify_only |
| **P2** | B 站闭环 | MAPI 单元列表 + 改价 API | ✅ bid_attempt/result | ✅ B站护栏改价 |
| **P3** | 巨量广告 | Ocean Engine v3 | ✅ 同上 | 可选 |
| **P4** | 千川 | Qianchuan API | ✅ 同上 | 可选 |
| **P5** | 扩展 | 腾讯/快手/小红书等 | ✅ 同上 | 按平台 |

**P0 验收标准：**

- [ ] Cron 触发 → Stub 数据 → Compute Delta → **快照表有记录**
- [ ] Agent 输出 → 飞书 post → **audit 有 agent_decision + feishu_sent**
- [ ] 故意失败一条 → **audit 有 error**，主链路不中断
- [ ] 能按 `run_id` 在 Bitable 倒查一次完整执行

**P1 验收标准：**

- [ ] MAPI 主体全账户拉数成功（或部分账户失败可审计）
- [ ] 花火订单与 B 站单元通过 `archive_id` 关联展示
- [ ] 快照表 `phase=P1_live` 可区分 Stub 历史

---

## Set Config 示例（P0）

```json
{
  "runId": "={{ $execution.id }}",
  "phase": "P0",
  "bilibiliEnabled": false,
  "bilibiliAuthScope": "entity_all_accounts",
  "huohuoEnabled": false,
  "otherPlatformsEnabled": false,
  "auditBitableAppToken": "<审计库 token>",
  "auditSnapshotsTableId": "<metrics_snapshots>",
  "auditOperationsTableId": "<operation_audit>",
  "huohuoBitableAppToken": "<P1>",
  "huohuoBitableTableId": "<P1>",
  "deltaThresholdPct": 20,
  "maxBidChangePct": 15,
  "defaultAction": "notify_only",
  "feishuChatId": "oc_xxx"
}
```

---

## Agent 输出 Schema

```json
{
  "action": "notify_only | auto_safe | escalate",
  "summary": "string",
  "riskLevel": "low | medium | high",
  "recommendations": [
    {
      "platform": "bilibili_sanlian",
      "entityId": "string",
      "entityName": "string",
      "currentBid": 0,
      "suggestedBid": 0,
      "reason": "string",
      "linkedHuohuoOrderId": "optional"
    }
  ]
}
```

---

## 错误处理

| 场景 | 处理 | 审计 |
|------|------|------|
| Stub 模式 | 正常标记 `platform=stub` | `data_fetch` success |
| MAPI 未开通 P0 | Stub 继续 | 记录 `phase=P0_stub` |
| Bitable 写失败 | 飞书 Error + **不阻断 Agent**（可配置） | `error` + 本地 n8n Execution 保留 |
| Agent 解析失败 | 飞书发原始 metrics | `agent_decision` status=failed |
| 改价失败 P2 | 飞书告警 | `bid_result` status=failed |

---

## Import 后必做

1. 安装 `n8n-nodes-feishu-lark`
2. 创建飞书 Bitable **三张表**（或 P0 先建 audit 两表）
3. 配置 DeepSeek、飞书 Lark 凭据
4. Set Config 填审计表 token / table_id
5. P0：`bilibiliEnabled: false`，全 Stub
6. Tool 自引用 + **Activate**（P0 亦建议 Activate 以便 toolWorkflow 联调）

---

## 指令

| 指令 | 含义 |
|------|------|
| `/构建` | 按 **P0（全 Stub + 审计）** 生成 JSON + setup 文档 |
| `/状态` | 对照本文件进度 |

---

## 相关文档

- [README-20260618.md](./README-20260618.md) — Cursor Agent 教程归档
- [TUTORIAL.md](./TUTORIAL.md) — 教程概念详解
