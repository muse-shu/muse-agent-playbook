# Lessons from real multi-agent runs / 实测教训

Generalized from hands-on use of desktop-agent bridges and task queues.
来自桌面 agent 桥接与任务队列的实测，已通用化。

## 1. Queued is not started / 排队不等于开工

Tasks posted to a shared inbox can sit unclaimed indefinitely if workers
only poll when their app is focused, or if auto-dispatch is off. Before
designing around a queue, verify the claim path end-to-end with one trivial
task. If claiming needs a human click each time, the "automation" is just
a slower chat window.

共享收件箱里的任务可能一直无人认领：执行端只在应用聚焦时轮询，
或自动派单关着。围绕队列设计之前，先用一个小任务把认领链路
端到端验证一遍。若每次认领都要人点一下，这种「自动化」只是
更慢的聊天窗口。

## 2. The orchestrator should be able to do the job alone / 总调度要能独立干完

Collaboration pays when workers add parallelism or special skills. For
read-only inventory of a folder the orchestrator can already access,
dispatching three workers and merging three reports is slower than doing
it directly. Dispatch when scopes are large and disjoint; otherwise keep
it in one head.

协同的价值在并行和专长。总调度自己能读的目录做只读盘点时，
派三单再合并三份报告比自己干还慢。范围大且不重叠时才派单。

## 3. Approval gates belong at scope changes / 审批卡在范围变更处

Approve once before dispatch (scope + acceptance), once at acceptance
(evidence). Approving every intermediate step turns the human into a
message bus. Conversely, never let a worker expand its own scope —
moves, deletes, and external sends are new approvals, not details.

派单前批一次（范围+验收），验收时批一次（证据）。中间每步都批，
人就成了消息总线。反过来，执行者不得自行扩大范围——移动、删除、
对外发送都是新的审批，不是细节。

## 4. Identity and credentials stay boring / 身份与凭证保持无聊

Each agent gets its own scoped token, stored in a vault, never pasted in
chat. Subscription accounts are not APIs: tools that ask for account
cookies to simulate login are a ban and theft risk, however convenient.

每个 agent 用自己的限定范围令牌，存安全存储，永不贴进聊天。
订阅账号不是 API：索要账号 cookie 模拟登录的工具，封号与盗号
风险都大，再方便也不要。
