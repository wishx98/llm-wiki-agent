---
title: "A2A Task"
type: concept
tags: [a2a, task, lifecycle, state-machine]
sources: [a2a-protocol-overview]
last_updated: 2026-04-16
---

## What It Is
Task 是 A2A 协议中的核心工作单元，代表一个由 Agent 处理的有状态任务。每个 Task 都有唯一的 `id`，并经历一个定义明确的生命周期状态机。Task 将客户端发送的 Message 与 Agent 生成的 Artifact（产物）关联在一起，并提供 `history` 字段记录交互历史。

## Why It Matters
- **状态跟踪**：Task 使客户端能够跟踪长时异步请求的处理进度，而不必保持持久连接。
- **多轮交互**：通过 Task ID，客户端可以向同一任务发送后续消息，实现多轮对话和澄清。
- **结果聚合**：Task 的 `artifacts` 字段正式承载任务输出，与中间通信的 Message 分离，语义清晰。
- **上下文分组**：`contextId` 允许将多个相关 Task 和 Message 逻辑分组到同一会话中。

## Key Fields / Mechanisms

### Task 对象字段
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `id` | `string` | 是 | 服务器生成的唯一标识（如 UUID） |
| `contextId` | `string` | 否 | 上下文标识符，用于逻辑分组相关任务和消息 |
| `status` | `TaskStatus` | 是 | 当前状态，包含 `state` 和可选的 `message` |
| `artifacts` | `Artifact[]` | 否 | 任务生成的输出产物集合 |
| `history` | `Message[]` | 否 | 任务执行过程中的交互历史 |
| `metadata` | `object` | 否 | 自定义键值元数据 |

### TaskStatus
- `state`：`TaskState`（必填），当前任务状态。
- `message`：`Message`（可选），与状态关联的说明消息（例如请求额外输入时的提示）。
- `timestamp`：ISO 8601 UTC 时间戳，记录状态变更时间。

### TaskState 状态机
| 状态值 | 类型 | 说明 |
|--------|------|------|
| `TASK_STATE_SUBMITTED` | 进行中 | 任务已提交并被确认 |
| `TASK_STATE_WORKING` | 进行中 | 任务正被 Agent 积极处理 |
| `TASK_STATE_COMPLETED` | 终态 | 任务成功完成 |
| `TASK_STATE_FAILED` | 终态 | 任务执行出错 |
| `TASK_STATE_CANCELED` | 终态 | 任务在完成前被取消 |
| `TASK_STATE_REJECTED` | 终态 | Agent 决定不执行该任务 |
| `TASK_STATE_INPUT_REQUIRED` | 中断态 | 需要额外用户输入才能继续 |
| `TASK_STATE_AUTH_REQUIRED` | 中断态 | 需要认证/授权才能继续 |

**状态规则**：
- 终态任务（`completed`、`failed`、`canceled`、`rejected`）不再接受新消息；向其发送消息将返回 `UnsupportedOperationError`。
- 中断态任务（`input-required`、`auth-required`）可通过客户端发送后续消息恢复。
- 订阅流式更新（`SubscribeToTask`）仅对非终态任务有效；对终态任务调用将返回错误。

### 任务更新交付机制
客户端可通过三种互补机制获取任务更新：
1. **Polling（轮询）**：调用 `GetTask` 定期查询状态。适用于简单集成或防火墙受限环境。
2. **Streaming（流式）**：通过 `SendStreamingMessage` 或 `SubscribeToTask` 建立持久连接，实时接收 `TaskStatusUpdateEvent` 和 `TaskArtifactUpdateEvent`。低延迟，适合交互式应用。
3. **Push Notifications（推送通知）**：配置 WebHook，Agent 在状态变更时主动 POST 通知。适合服务器到服务器集成和长时任务。

### 任务取消
- 调用 `CancelTask` 请求取消正在进行的任务。
- 若任务已处于终态，返回 `TaskNotCancelableError`。
- 取消操作是幂等的。

### 任务列表
- `ListTasks` 支持按 `contextId`、`status`、`statusTimestampAfter` 过滤，并支持基于游标的分页（`pageToken` / `nextPageToken`）。
- 默认按状态时间戳降序排列（最近更新优先）。
- `includeArtifacts` 默认为 `false` 以减少负载；为 `false` 时 `artifacts` 字段必须完全省略。

### historyLength 语义
- 未设置：无限制，服务器返回其默认数量。
- `0`：不返回任何历史消息；`history` 字段应省略。
- `> 0`：最多返回指定数量的最近消息。

## Differences / Boundaries
- **Task vs Message**：Task 是有状态的工作容器；Message 是单次通信回合。Task 可包含多个 Message（在 `history` 中），而 Message 可启动一个新的 Task。
- **Artifact vs Message**：Artifact 是任务输出，应优先用于交付结果；Message 用于沟通（发起任务、澄清、状态说明）。
- **终态 vs 中断态**：终态表示任务已结束，不可恢复；中断态表示任务暂停等待外部输入，可恢复。

## Examples / Scenarios
- **基本任务**：客户端发送 "今天天气如何？" → 服务器创建 Task → Task 进入 `working` → 完成后变为 `completed`，`artifacts` 中包含天气文本。
- **流式任务**：客户端请求 "写一份气候变化详细报告" → 服务器返回 Task 并开始 SSE 流，逐步发送 `artifactUpdate`（报告片段）和 `statusUpdate`（状态变更）。
- **多轮订票**：客户端发送 "帮我订机票" → Task 变为 `input-required`，`status.message` 询问出发地和目的地 → 客户端回复 "从旧金山到纽约" → Task 恢复 `working`。
- **任务内授权**：Agent 需要调用外部 API 但需要 OAuth token → Task 变为 `auth-required` → 客户端通过带外方式提供凭据后任务继续。

## Connections
- [[Agent2AgentProtocol]] — Task 是 A2A 协议的核心原语
- [[A2AMessage]] — Message 构成 Task 的输入和交互历史
- [[A2AStreaming]] — 流式机制用于实时跟踪 Task 进度
- [[A2APushNotifications]] — 推送通知用于异步获取 Task 更新

## Open Questions
- 不同实现对于 `history` 中消息的持久化策略可能存在差异；规范指出 Agent 自行决定哪些 Message 被持久化，客户端不应默认依赖完整历史。
