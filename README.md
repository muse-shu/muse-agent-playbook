# muse-agent-playbook

A practical playbook for running multi-agent collaboration with a personal
AI agent as orchestrator: task decomposition, dispatch templates, acceptance
checklists, and handoff records — distilled from real use, including the
failures.

> 中文：以个人 AI 智能体为总调度的多 agent 协同实战手册——任务拆分、
> 派单模板、验收清单、交接记录格式，来自真实使用，包括踩过的坑。

## Core idea / 核心思路

One orchestrator owns decomposition, acceptance criteria, and synthesis.
Worker agents each claim one scoped task, work in isolation, and return
evidence (diffs, reports, checklists) — not just claims of completion.
The human approves scope before dispatch and accepts results at the end.

一个总调度负责拆任务、定验收标准、汇总；每个执行 agent 认领一个
范围明确的子任务、隔离工作、交付证据（diff、报告、清单），而不是
一句「已完成」。人只在派单前批范围、最后验收。

## What's inside / 内容

- [templates/task-brief.md](templates/task-brief.md) — dispatch template /
  派单模板（目标、范围、验收标准、不做事项）
- [templates/acceptance-checklist.md](templates/acceptance-checklist.md) —
  acceptance checklist / 验收清单
- [templates/handoff-record.md](templates/handoff-record.md) — handoff
  record format / 交接记录格式
- [lessons.md](lessons.md) — lessons from real multi-agent runs /
  实测教训（通用化表述）

## Rules that actually matter / 真正管用的规则

1. **Read-only first.** Inventory before mutation; moves and deletes need
   a separate approval round. / 先只读盘点，移动删除另行批准。
2. **Scope paths, not vibes.** Every task names the exact directories or
   files it may touch, and what is out of scope. / 写明可碰路径与禁区。
3. **Evidence over claims.** Accept on diffs and reports you can inspect,
   not on a worker's self-assessment. / 以可检查的证据验收。
4. **Short chains.** Dispatch → claim → work → review. Every extra hop
   (queues, relays, manual copy-paste) costs more than it saves. /
   链路越短越好，多一跳就多一份损耗。
5. **One owner per task.** Parallelism comes from disjoint scopes, not
   from several agents editing the same thing. / 并行靠范围不重叠。

## License

MIT
