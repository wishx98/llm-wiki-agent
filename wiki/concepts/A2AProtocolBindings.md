---
title: "A2A Protocol Bindings"
type: concept
tags: [a2a, protocol, json-rpc, grpc, rest]
sources: [a2a-protocol-overview]
last_updated: 2026-04-16
---

## What It Is
A2A Protocol Bindings 是将 A2A 的规范数据模型和抽象操作映射到具体传输协议的实现层。A2A 规范定义了三种标准协议绑定：JSON-RPC、gRPC 和 HTTP+JSON/REST，并提供了自定义绑定的扩展框架。所有绑定都必须提供功能等价的行为、一致的错误语义和等效的认证支持。

## Why It Matters
- **互操作性保证**：无论 Agent 选择哪种底层协议，核心语义和操作行为保持一致。
- **灵活性**：不同团队和基础设施可自由选择最适合自己的协议（如浏览器优先选 HTTP+JSON，高性能后端优先选 gRPC）。
- **可扩展性**：自定义绑定框架允许社区为特定传输机制（如 WebSocket、MQTT）创建符合规范的绑定。

## Key Fields / Mechanisms

### 方法映射参考
| 功能 | JSON-RPC 方法 | gRPC 方法 | REST 端点 |
|------|---------------|-----------|-----------|
| Send message | `SendMessage` | `SendMessage` | `POST /message:send` |
| Stream message | `SendStreamingMessage` | `SendStreamingMessage` | `POST /message:stream` |
| Get task | `GetTask` | `GetTask` | `GET /tasks/{id}` |
| List tasks | `ListTasks` | `ListTasks` | `GET /tasks` |
| Cancel task | `CancelTask` | `CancelTask` | `POST /tasks/{id}:cancel` |
| Subscribe to task | `SubscribeToTask` | `SubscribeToTask` | `POST /tasks/{id}:subscribe` |
| Create push config | `CreateTaskPushNotificationConfig` | `CreateTaskPushNotificationConfig` | `POST /tasks/{id}/pushNotificationConfigs` |
| Get push config | `GetTaskPushNotificationConfig` | `GetTaskPushNotificationConfig` | `GET /tasks/{id}/pushNotificationConfigs/{configId}` |
| List push configs | `ListTaskPushNotificationConfigs` | `ListTaskPushNotificationConfigs` | `GET /tasks/{id}/pushNotificationConfigs` |
| Delete push config | `DeleteTaskPushNotificationConfig` | `DeleteTaskPushNotificationConfig` | `DELETE /tasks/{id}/pushNotificationConfigs/{configId}` |
| Get extended Agent Card | `GetExtendedAgentCard` | `GetExtendedAgentCard` | `GET /extendedAgentCard` |

### 错误码映射
A2A 定义了 9 种特定错误类型，各绑定映射如下：

| A2A 错误类型 | JSON-RPC Code | gRPC Status | HTTP Status |
|--------------|---------------|-------------|-------------|
| `TaskNotFoundError` | `-32001` | `NOT_FOUND` | `404` |
| `TaskNotCancelableError` | `-32002` | `FAILED_PRECONDITION` | `400` |
| `PushNotificationNotSupportedError` | `-32003` | `FAILED_PRECONDITION` | `400` |
| `UnsupportedOperationError` | `-32004` | `FAILED_PRECONDITION` | `400` |
| `ContentTypeNotSupportedError` | `-32005` | `INVALID_ARGUMENT` | `400` |
| `InvalidAgentResponseError` | `-32006` | `INTERNAL` | `500` |
| `ExtendedAgentCardNotConfiguredError` | `-32007` | `FAILED_PRECONDITION` | `400` |
| `ExtensionSupportRequiredError` | `-32008` | `FAILED_PRECONDITION` | `400` |
| `VersionNotSupportedError` | `-32009` | `FAILED_PRECONDITION` | `400` |

### JSON-RPC 绑定
- **传输**：JSON-RPC 2.0 over HTTP(S)。
- **内容类型**：`application/json`。
- **方法名**：PascalCase（如 `SendMessage`）。
- **流式**：Server-Sent Events (`text/event-stream`)。
- **SSE 格式**：`data: {"jsonrpc": "2.0", "id": ..., "result": {...}}`。
- **服务参数**：通过 HTTP 请求头传输（如 `A2A-Version`、`A2A-Extensions`）。
- **错误结构**：标准 JSON-RPC 2.0 error object；A2A 特定错误码范围为 `-32001` 至 `-32099`；`error.data` 数组中的对象必须包含 `@type` 键。

### gRPC 绑定
- **传输**：gRPC over HTTP/2 with TLS。
- **定义**：使用规范性的 `specification/a2a.proto`。
- **序列化**：Protocol Buffers v3。
- **服务**：实现 `A2AService` gRPC 服务。
- **服务参数**：通过 gRPC metadata（headers）传输；键名会被自动转为小写。
- **流式**：服务端流式 RPC（`stream StreamResponse`）。
- **错误结构**：标准 gRPC status + `google.rpc.Status`；A2A 特定错误必须在 `status.details` 中包含 `google.rpc.ErrorInfo`，其中 `reason` 为 UPPER_SNAKE_CASE 错误名（如 `TASK_NOT_FOUND`），`domain` 为 `a2a-protocol.org`。

### HTTP+JSON/REST 绑定
- **传输**：HTTP(S) + JSON。
- **内容类型**：`application/json`（规范注册媒体类型 `application/a2a+json`）。
- **方法**：标准 HTTP 动词（GET、POST、DELETE）。
- **URL 模式**：RESTful 资源导向路径。
- **查询参数**：使用 camelCase 以匹配 Proto JSON 序列化（如 `?contextId=uuid&pageSize=50`）。
- **流式**：Server-Sent Events。
- **错误结构**：`google.rpc.Status` 的 JSON 表示，包装在响应体的 `error` 字段中；A2A 特定错误必须在 `error.details` 中包含 `google.rpc.ErrorInfo`。

### 数据类型约定
- **JSON 字段名**：必须使用 camelCase（如 `protocolVersion`、`contextId`）。
- **枚举值**：使用 ProtoJSON 约定的 SCREAMING_SNAKE_CASE 字符串（如 `"TASK_STATE_COMPLETED"`、`"ROLE_USER"`）。
- **时间戳**：ISO 8601 UTC 格式，毫秒精度（如 `2025-10-28T10:30:00.000Z`）。
- **字段存在性**：使用 `google.api.field_behavior = REQUIRED` 标记必填字段；`optional` 关键字用于区分显式设置与省略。

### 自定义绑定
自定义绑定必须满足以下要求：
1. 实现所有核心操作。
2. 使用与规范功能等价的数据结构。
3. 保持与抽象操作定义一致的行为语义。
4. 完整文档化绑定规范。
5. 定义服务参数传输机制。
6. 提供所有 A2A 错误类型的映射。
7. 文档化流式支持（若支持）和认证集成方式。
8. 使用 URI 作为 `protocolBinding` 标识符并在 Agent Card 中声明。

## Differences / Boundaries
- **JSON-RPC vs REST**：JSON-RPC 更适合 RPC 风格的调用和已有 JSON-RPC 基础设施；REST 更适合资源导向的思维和浏览器原生集成。
- **gRPC vs HTTP 绑定**：gRPC 提供强类型、高性能和二进制传输，但需要 HTTP/2 和相应代理支持；HTTP+JSON 兼容性最广，调试最直观。
- **标准绑定 vs 自定义绑定**：标准绑定由规范直接定义，生态支持最完善；自定义绑定需自行文档化并确保互操作性测试。

## Examples / Scenarios
- **浏览器应用**：选择 HTTP+JSON/REST 绑定，直接通过 `fetch` 调用 `POST /message:send` 和使用 `EventSource` 接收 SSE 流。
- **微服务后端**：选择 gRPC 绑定，利用强类型 proto 定义和 HTTP/2 多路复用实现高吞吐 Agent 间通信。
- **旧系统集成**：选择 JSON-RPC 绑定，通过现有 JSON-RPC 客户端库快速集成。
- **IoT 场景**：自定义 WebSocket 或 MQTT 绑定，通过 Agent Card 声明自定义 `protocolBinding` URI。

## Connections
- [[Agent2AgentProtocol]] — 协议绑定是 A2A 三层架构中的最底层
- [[AgentCard]] — `supportedInterfaces` 字段声明 Agent 支持的协议绑定
- [[A2AStreaming]] — 流式机制在不同绑定中的具体实现
- [[A2APushNotifications]] — WebHook 使用 HTTP 绑定格式，与主协议绑定无关

## Open Questions
- 自定义绑定在主流框架和 SDK 中的支持程度尚不明确，目前生态可能仍以三种标准绑定为主。
