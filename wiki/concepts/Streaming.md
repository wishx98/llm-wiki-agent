---
title: "Streaming"
type: concept
tags: [a2a, delivery-mechanism]
sources: [overview-a2a-protocol]
last_updated: 2026-04-17
---

## What It Is
Streaming 是 A2A 协议中用于实时、增量式传递 Task 更新的机制。通过流式连接，客户端可在 Task 处理过程中持续接收状态变更（`TaskStatusUpdateEvent`）和产物片段（`TaskArtifactUpdateEvent`），而无需等待 Task 完成。

## Why It Matters
- 降低延迟感知：用户可立即看到代理的进度反馈，而非等待长时间任务完成后才收到结果
- 支持增量产物：大文档或数据集的生成结果可以分块流式传输
- 与异步推送互补：Streaming 适用于保持连接的场景，Push Notification 适用于离线或断连场景

## Key Mechanisms
- **Send Streaming Message**：客户端发送消息并建立流式连接，服务端实时返回更新
- **Subscribe to Task**：对已有 Task 建立流式订阅，获取后续状态更新
- **StreamResponse**：流式响应包装器，每次事件为 `task`、`message`、`statusUpdate` 或 `artifactUpdate` 之一
- **终止条件**：流在 Task 到达终端状态（`COMPLETED`、`FAILED`、`CANCELED`、`REJECTED`）时自动关闭

## Protocol Binding差异
- **JSON-RPC**：基于 JSON-RPC 2.0 批量响应或 Server-Sent Events (SSE)
- **gRPC**：原生支持服务端流式 RPC
- **HTTP+JSON/REST**：基于 SSE 或 Chunked Transfer Encoding

## Differences / Boundaries
- Streaming vs Push Notification：Streaming 需要持久连接，Push Notification 通过客户端提供的 Webhook 异步投递
- Streaming vs 轮询（Polling）：Streaming 是服务端主动推送，轮询是客户端定期查询 `GetTask`
- 代理必须在 Agent Card 中声明 `capabilities.streaming: true` 才支持流式

## Connections
- [[Task]] — Streaming 用于实时追踪 Task 生命周期
- [[Message]] — Send Streaming Message 操作以 Message 发起流式会话
- [[PushNotification]] — 两者都是 Task 更新投递机制，适用场景互补

## Open Questions
- 流式连接意外中断后的恢复机制（resume / replay）是否在未来版本中会标准化？
- 大规模并发流式连接对代理基础设施的压力是否有推荐的最佳实践？
