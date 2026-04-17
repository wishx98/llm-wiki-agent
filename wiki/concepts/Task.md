---
title: "Task"
type: concept
tags: [a2a, core-primitive]
sources: [overview-a2a-protocol]
last_updated: 2026-04-17
---

## What It Is
Task 是 A2A 协议中最基本的工作单元，由唯一 ID 标识，具有状态并在定义好的生命周期中推进。客户端通过向 A2A Server 发送消息来创建或继续 Task，Server 负责处理并返回状态更新与产物（Artifact）。

## Why It Matters
- Task 封装了从请求发起到完成的完整代理协作过程
- 状态机设计使客户端能够追踪异步、长时间运行或需要人机协作的任务
- 支持多轮交互（multi-turn），允许代理在需要时请求额外输入或授权

## Key Fields / Mechanisms
- `id`：唯一标识符
- `status`：当前状态（`TaskStatus`）
- `artifacts`：代理生成的输出产物列表
- `history`：消息历史记录
- `metadata`：扩展用的键值对

## TaskState 生命周期
| 状态 | 类型 | 说明 |
|---|---|---|
| `SUBMITTED` | 初始 | 任务已提交 |
| `WORKING` | 进行中 | 代理正在处理 |
| `INPUT_REQUIRED` | 中断 | 需要用户额外输入 |
| `AUTH_REQUIRED` | 中断 | 需要用户授权 |
| `COMPLETED` | 终止 | 成功完成 |
| `FAILED` | 终止 | 处理失败 |
| `CANCELED` | 终止 | 已取消 |
| `REJECTED` | 终止 | 被代理拒绝 |

## Differences / Boundaries
- Task 与 Message 的区别：Message 是通信回合，Task 是管理工作单元
- Task 与 Artifact 的区别：Artifact 是 Task 的输出产物
- 终端状态（terminal）一旦到达，Task 不再接受新消息

## Connections
- [[AgentCard]] — 代理通过 Agent Card 声明其能处理的 Task 类型与能力
- [[Message]] — Task 通过 Message 序列推进
- [[Part]] — Message 和 Artifact 由 Part 组成
- [[Streaming]] — 客户端可通过流式更新实时追踪 Task 状态
- [[PushNotification]] — 长时 Task 可通过推送通知异步获取更新

## Open Questions
- 不同绑定（JSON-RPC、gRPC、REST）下 Task 状态通知的时序保证是否一致？
- `historyLength` 语义在不同实现中的上限差异是否需要标准化？
