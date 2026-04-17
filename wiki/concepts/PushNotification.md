---
title: "PushNotification"
type: concept
tags: [a2a, delivery-mechanism]
sources: [overview-a2a-protocol]
last_updated: 2026-04-17
---

## What It Is
Push Notification（推送通知）是 A2A 协议中用于异步投递 Task 更新的机制。客户端为特定 Task 配置一个 Webhook URL，当 Task 状态变化或有新产物时，A2A Server 主动向该 URL 发送 HTTP POST 请求携带更新负载。

## Why It Matters
- 支持长时任务：客户端无需保持长连接即可在任务完成后收到通知
- 适合离线/移动场景：客户端可在断连后通过推送重新同步任务状态
- 与流式机制互补：Streaming 提供实时增量更新，Push Notification 提供可靠的异步投递

## Key Fields / Mechanisms
- `PushNotificationConfig`：推送配置对象，包含 Webhook URL、认证信息等
- `AuthenticationInfo`：Webhooks 的认证方案（如 Bearer Token、OAuth2）
- 配置生命周期：Create → Get → List → Delete
- 负载格式：使用 `StreamResponse` 作为推送 payload，与流式事件格式一致

## Security Considerations
- Webhook URL 必须是 HTTPS
- 推荐使用 `AuthenticationInfo` 对推送请求进行认证
- 客户端应验证推送请求的签名或 Token，防止伪造通知
- 配置在 Task 完成后或显式删除前持续有效

## Differences / Boundaries
- Push Notification vs Streaming：Push 不需要持久连接，适合离线；Streaming 需要实时连接，适合在线交互
- Push Notification vs 轮询：Push 是服务端主动投递，轮询是客户端主动查询
- 代理必须在 Agent Card 中声明 `capabilities.pushNotifications: true` 才支持推送

## Connections
- [[Task]] — 推送配置绑定到特定 Task
- [[Streaming]] — 两者共享 `StreamResponse` 作为事件格式，但投递通道不同
- [[AgentCard]] — 能力声明决定代理是否支持推送

## Open Questions
- 推送失败（Webhook 不可用）时的重试策略（指数退避、死信队列）是否由规范约束？
- 批量推送（多个 Task 更新合并为一个请求）是否在未来版本中考虑？
