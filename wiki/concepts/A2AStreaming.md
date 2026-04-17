---
title: "A2A Streaming"
type: concept
tags: [a2a, streaming, sse, real-time]
sources: [a2a-protocol-overview]
last_updated: 2026-04-16
---

## What It Is
A2A Streaming 是 A2A 协议提供的实时增量更新机制，允许客户端在任务处理过程中持续接收状态变化和产物更新，而无需轮询。协议通过两种操作支持流式更新：`SendStreamingMessage`（发送消息并同时订阅更新）和 `SubscribeToTask`（为已有任务建立流式订阅）。

流式实现依赖于绑定特定的技术：JSON-RPC 和 HTTP+JSON/REST 使用 Server-Sent Events (SSE)，gRPC 使用服务端流式 RPC。

## Why It Matters
- **低延迟**：客户端可在 Agent 生成状态变更或产物的瞬间收到通知，适合交互式应用和实时仪表板。
- **减少开销**：相比轮询，流式避免了大量冗余请求和网络开销。
- **增量交付**：长时任务（如报告生成）可分段返回产物，提升用户体验和系统响应性。
- **多观察者支持**：同一任务可同时存在多个活跃流，允许多个客户端独立监控同一任务。

## Key Fields / Mechanisms

### StreamResponse
流式响应的统一包装对象，必须且只能包含以下字段之一：
| 字段 | 说明 |
|------|------|
| `task` | 包含任务当前状态的 `Task` 对象 |
| `message` | 包含 Agent 回复的 `Message` 对象（仅用于简单直接响应） |
| `statusUpdate` | `TaskStatusUpdateEvent`，指示任务状态变更 |
| `artifactUpdate` | `TaskArtifactUpdateEvent`，指示产物生成或更新 |

### TaskStatusUpdateEvent
通知客户端任务状态发生变化的事件：
- `taskId`：发生变更的任务 ID（必填）
- `contextId`：任务所属的上下文 ID（必填）
- `status`：新的 `TaskStatus`（必填）
- `metadata`：可选附加元数据

### TaskArtifactUpdateEvent
通知客户端有新的产物或产物增量更新的事件：
- `taskId`：任务 ID（必填）
- `contextId`：上下文 ID（必填）
- `artifact`：生成的 `Artifact`（必填）
- `append`：若为 `true`，表示应将该产物内容追加到同 ID 的前一产物上
- `lastChunk`：若为 `true`，表示这是该产物的最后一个分块
- `metadata`：可选附加元数据

### 流式模式

#### 1. Message-only Stream
若 Agent 返回 `Message`（而非 `Task`），流中必须只包含一个 `Message` 对象，然后立即关闭。不提供任务跟踪或状态更新。

#### 2. Task Lifecycle Stream
若 Agent 返回 `Task`，流必须以该 `Task` 对象开头，随后发送零个或多个 `TaskStatusUpdateEvent` / `TaskArtifactUpdateEvent`，直到任务进入终态（`completed`、`failed`、`canceled`、`rejected`）时关闭。

### 事件顺序保证
- 所有实现必须按生成顺序交付事件，不得在传输过程中重排序。
- 流式响应是线性有序序列：首先一个 `Task`（或单个 `Message`），然后是零个或多个状态/产物更新事件，最后关闭。

### 多流并发
- 一个任务可同时存在多个活跃流（来自同一客户端的多个连接或不同客户端）。
- 事件必须广播到该任务的所有活跃流。
- 每个流必须收到相同顺序的相同事件。
- 关闭一个流不会影响同一任务的其他活跃流。
- 任务生命周期独立于任何单个流的生命周期。

### 绑定实现
- **JSON-RPC**：HTTP 200，响应 `Content-Type: text/event-stream`；SSE `data` 字段包含 JSON-RPC 结果对象，其 `result` 为 `StreamResponse`。
- **HTTP+JSON/REST**：`POST /message:stream` 或 `POST /tasks/{id}:subscribe` 返回 SSE 流；`data` 字段直接包含 `StreamResponse` 的 JSON 序列化。
- **gRPC**：`SendStreamingMessage` 和 `SubscribeToTask` 返回 `stream StreamResponse` 服务端流。

### 能力校验
- 若 Agent Card 的 `capabilities.streaming` 为 `false` 或不存在，尝试调用流式操作必须返回 `UnsupportedOperationError`。
- `SubscribeToTask` 对处于终态的任务调用时，也必须返回 `UnsupportedOperationError`。

## Differences / Boundaries
- **Streaming vs Polling**：流式提供实时更新但需维持持久连接；轮询实现简单但延迟较高。
- **Streaming vs Push Notifications**：流式要求客户端与服务器保持活跃连接；推送通知通过 WebHook 主动联系客户端，更适合事件驱动和断连场景。
- **SSE vs gRPC Streaming**：SSE 基于 HTTP，易于在浏览器和防火墙环境中使用；gRPC 流基于 HTTP/2，性能更高但基础设施要求更严格。

## Examples / Scenarios
- **实时报告生成**：客户端请求生成长篇报告，SSE 流逐步发送 `artifactUpdate`（报告段落）和 `statusUpdate`（`working` → `completed`）。
- **多用户监控**：团队中的多个成员通过各自的浏览器连接同时订阅同一任务，各自收到相同的进度更新。
- **断线重连**：客户端网络中断后，通过 `SubscribeToTask` 重新建立新流，继续接收后续更新（可能错过中断期间的事件）。

## Connections
- [[Agent2AgentProtocol]] — 流式是 A2A 协议的原生能力之一
- [[A2ATask]] — 流式用于跟踪 Task 的生命周期和状态变更
- [[A2AMessage]] — 流式可携带 Message 和 Artifact 更新
- [[A2AProtocolBindings]] — 流式在不同协议绑定中的具体实现

## Open Questions
- 流式断线后的事件丢失问题规范未提供自动重放机制；客户端需依赖轮询或推送通知作为兜底策略。
