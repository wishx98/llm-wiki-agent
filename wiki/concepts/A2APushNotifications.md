---
title: "A2A Push Notifications"
type: concept
tags: [a2a, push-notification, webhook, async]
sources: [a2a-protocol-overview]
last_updated: 2026-04-16
---

## What It Is
A2A Push Notifications 是一种异步任务更新交付机制，允许 Agent 在任务状态发生变化时，通过 HTTP POST 请求主动向客户端注册的 WebHook URL 发送通知。这种方式使客户端无需维持持久连接或频繁轮询即可获取长时任务的更新。

协议通过四个操作管理推送通知配置：Create、Get、List、Delete Push Notification Config。

## Why It Matters
- **异步解耦**：适合服务器到服务器的集成、事件驱动架构和客户端可能处于离线状态的场景。
- **资源效率**：相比流式连接，推送通知不占用持久连接，降低客户端和服务器资源消耗。
- **长时任务友好**：对于需要数分钟甚至数小时完成的任务，推送通知是获取完成通知的理想方式。
- **与协议绑定无关**：无论 Agent 的主协议绑定是 JSON-RPC、gRPC 还是 HTTP+JSON，WebHook 调用都使用纯 HTTP 和 JSON 负载（遵循 HTTP 绑定定义）。

## Key Fields / Mechanisms

### TaskPushNotificationConfig（gRPC 绑定中的补充定义）
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `id` | `string` | 否 | 推送配置的唯一标识（如 UUID） |
| `taskId` | `string` | 否 | 关联的任务 ID |
| `url` | `string` | 是 | WebHook 接收地址 |
| `token` | `string` | 否 | 任务或会话级别的唯一令牌 |
| `authentication` | `AuthenticationInfo` | 否 | 通知请求所需的认证信息 |

### AuthenticationInfo
定义 WebHook 请求的认证方式：
- `scheme`：HTTP 认证方案（如 `Bearer`、`Basic`、`Digest`），来自 IANA 注册表。
- `credentials`：凭据内容，格式取决于 scheme（如 Bearer token）。

### WebHook 负载格式
推送通知的 HTTP POST 请求体使用与流式操作相同的 `StreamResponse` 格式，必须且只能包含以下字段之一：
- `task`：当前任务状态的 `Task` 对象
- `message`：`Message` 对象
- `statusUpdate`：`TaskStatusUpdateEvent`
- `artifactUpdate`：`TaskArtifactUpdateEvent`

**请求示例**：
```http
POST /webhook/a2a-notifications HTTP/1.1
Host: client.example.com
Authorization: Bearer server-generated-jwt
Content-Type: application/a2a+json
X-A2A-Notification-Token: secure-client-token-for-task-aaa

{
  "statusUpdate": {
    "taskId": "task-uuid",
    "status": {
      "state": "TASK_STATE_COMPLETED",
      "timestamp": "2024-03-15T18:30:00Z"
    }
  }
}
```

### 推送通知操作
- **Create**：为任务创建推送通知配置。在 `SendMessage` 时可通过 `configuration.taskPushNotificationConfig` 直接附带配置。
- **Get**：检索单个推送通知配置。
- **List**：列出任务的所有推送通知配置，支持分页。
- **Delete**：删除推送通知配置；该操作是幂等的。

### 客户端责任
- 必须以 HTTP 2xx 状态码响应以确认成功接收。
- 应幂等处理通知，因为可能出现重复投递。
- 必须验证负载中的 `taskId` 是否为自己创建的已知任务。
- 应验证通知来源的真实性（通过 `AuthenticationInfo` 或 `token`）。
- 应实施速率限制，防止 WebHook 被淹没。
- WebHook URL 应使用 HTTPS。

### 服务器（Agent）责任
- 必须在 WebHook 请求中包含 `PushNotificationConfig.authentication` 中指定的认证凭据。
- 必须至少尝试向每个配置的 WebHook 投递一次。
- 应实现带指数退避的重试逻辑（推荐 WebHook 超时：10-30 秒）。
- 可在连续失败一定次数后停止投递。
- **SSRF 防护**：应验证 WebHook URL，拒绝私有 IP 范围（`127.0.0.0/8`、`10.0.0.0/8`、`172.16.0.0/12`、`192.168.0.0/16`）、localhost 和链路本地地址；必要时实施 URL 白名单。

### 能力校验
- 若 Agent Card 的 `capabilities.pushNotifications` 为 `false` 或不存在，任何推送通知相关操作必须返回 `PushNotificationNotSupportedError`。

### 配置持久性
- 推送通知配置在任务完成或显式删除之前必须保持有效。

## Differences / Boundaries
- **Push Notifications vs Streaming**：推送通知不要求持久连接，适合异步和离线场景；流式提供更低延迟的实时更新，但需要维持连接。
- **Push Notifications vs Polling**：推送通知由服务器主动触发；轮询由客户端主动查询。推送更适合事件驱动架构，轮询更适合简单集成。
- **WebHook 绑定独立性**：无论 Agent 使用 JSON-RPC 还是 gRPC 作为主协议，WebHook 调用始终使用 HTTP + JSON（HTTP 绑定格式）。

## Examples / Scenarios
- **长时报告生成**：客户端请求生成 Q1 销售报告并附带 `pushNotificationConfig`；数小时后任务完成，Agent POST 通知到客户端 WebHook。
- **事件驱动架构**：企业工作流平台注册 WebHook 接收多个 Agent 的任务完成事件，触发下游流程。
- **移动/离线客户端**：用户移动应用在后台时，通过推送通知在任务完成后提醒用户，无需保持 SSE 连接。

## Connections
- [[Agent2AgentProtocol]] — 推送通知是 A2A 协议的三种任务更新交付机制之一
- [[A2ATask]] — 推送通知用于异步获取 Task 的状态和产物更新
- [[A2AStreaming]] — 与流式更新互补，适用于不同场景
- [[AgentCard]] — `capabilities.pushNotifications` 决定推送通知是否可用

## Open Questions
- 规范正文中 `PushNotificationConfig`（第 4.3.1 节）和 `CreateTaskPushNotificationConfigRequest` 的完整字段定义存在缺失标记（"Message not found"），gRPC 绑定的 `TaskPushNotificationConfig` 补充了部分字段，但非 gRPC 场景下的精确结构仍略有模糊。
