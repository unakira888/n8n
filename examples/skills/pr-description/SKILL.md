---
name: pr-description
description: >-
  根据 git diff 生成 Pull Request 描述，含 Summary 与 Test plan。在用户要求写 PR
  描述、提交 PR、或合并前总结改动时使用。
---

# PR 描述生成

## 何时使用

- 用户说「写 PR 描述」「生成 PR」「总结这次改动」
- 完成一功能分支、准备创建 Pull Request 前

## 步骤

1. 运行 `git status` 与 `git diff`（若已指定 base 分支，使用 `git diff main...HEAD`）
2. 阅读改动文件，理解 **为什么改** 而非只列文件名
3. 按下方模板输出，使用仓库实际语言（本仓库中文优先）

## 输出模板

```markdown
## Summary

- （1～3 条要点，说明目的与影响）

## Test plan

- [ ] （可执行的验证步骤 1）
- [ ] （可执行的验证步骤 2）
```

## 约束

- Summary 聚焦「why」，不要堆砌文件列表
- Test plan 必须可手动执行；涉及 n8n 时写明 Import / Activate / toolWorkflow 自引用 / E2E 步骤
- 不要编造未发生的测试
- 若 diff 为空，说明当前无改动，不要虚构 PR 内容
