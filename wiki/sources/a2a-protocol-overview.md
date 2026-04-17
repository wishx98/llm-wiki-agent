---
title: "Overview - A2A Protocol"
type: source
tags: [specification, protocol, a2a]
date: 2026-04-16
source_file: raw/clippings/Overview - A2A Protocol.md
---

## Context & Scope
- 这是 Agent2Agent (A2A) 协议的官方技术规范文档，最新发布版本为 1.0.0。
- 由 [[TheLinuxFoundation]] 发布，定义了不同 AI Agent 之间如何安全通信、协作并解决复杂问题的开放标准。
- 适用对象：使用不同框架、语言或厂商构建的独立 Agent 系统，目标是实现互操作而无需共享内部状态、内存或工具。

## Structure Map
- **第 1 章 引言**：A2A 的目标与指导原则，规范的三层结构（Canonical Data Model、Abstract Operations、Protocol Bindings）。
- **第 2 章 术语**：RFC 2119 要求语言，以及 A2A 核心概念（Client、Server、Agent Card、Message、Task、Part、Artifact、Streaming、Push Notifications 等）。
- **第 3 章 A2A 协议操作**：11 个核心抽象操作（Send Message、Send Streaming Message、Get Task、List Tasks、Cancel Task、Subscribe to Task、Push Notification CRUD、Get Extended Agent Card），以及操作语义（幂等性、错误处理、异步处理、能力校验、多轮交互、任务更新交付机制、版本控制）。
- **第 4 章 协议数据模型**：基于 Protocol Buffers 的规范数据模型，包括 Task、TaskStatus、TaskState、Message、Role、Part、Artifact、Streaming Events、Push Notification Objects、Agent Discovery Objects、Security Objects 和 Extensions。
- **第 5 章 协议绑定要求与互操作性**：功能等价要求、协议选择协商、方法映射参考、错误码映射、JSON 字段命名规范（camelCase）、数据类型约定、字段存在性与可选性、自定义绑定标识。
- **第 6 章 常见工作流与示例**：基本任务执行、流式任务执行、多轮交互、版本协商错误、任务列表与管理、推送通知设置与使用、文件交换、结构化数据交换、获取认证后的扩展 Agent Card。
- **第 7 章 认证与授权**：协议安全、服务器身份验证、客户端认证流程、服务器认证与授权责任、任务内授权（`TASK_STATE_AUTH_REQUIRED`）。
- **第 8 章 Agent 发现：Agent Card**：Agent Card 的用途、发现机制（Well-Known URI `/.well-known/agent-card.json`、注册表、直接配置）、协议声明要求、Agent Card 数字签名（JCS + JWS）、示例、缓存策略。
- **第 9 章 JSON-RPC 协议绑定**：基于 JSON-RPC 2.0 over HTTP 和 SSE 的绑定，包括核心方法、错误处理和流式实现。
- **第 10 章 gRPC 协议绑定**：基于 Protocol Buffers over HTTP/2 的绑定，遵循 AIP 指南，定义 `A2AService` 的完整 RPC 方法。
- **第 11 章 HTTP+JSON/REST 协议绑定**：基于标准 HTTP 方法和 JSON 的 RESTful 接口，URL 模式、查询参数命名、请求/响应格式、错误处理、SSE 流式。
- **第 12 章 自定义绑定指南**：自定义绑定的要求、数据类型映射、服务参数传输、错误映射、流式支持、认证授权、Agent Card 声明和互操作性测试。
- **第 13 章 安全考虑**：数据访问与授权范围、推送通知安全、扩展 Agent Card 访问控制、传输安全、输入验证、凭据管理、审计监控、速率限制、数据隐私等最佳实践。
- **第 14 章 IANA 考虑**：注册 `application/a2a+json` 媒体类型、`A2A-Version` 和 `A2A-Extensions` HTTP 头字段、`.well-known/agent-card.json` Well-Known URI。
- **附录 A 迁移与遗留兼容性**：重命名的消息和对象、计划弃用时间表、`kind` discriminator 的移除、`extendedAgentCard` 字段迁移。
- **附录 B 与 MCP 的关系**：阐明 A2A 与 MCP（Model Context Protocol）是互补关系——MCP 关注 Agent 与工具/资源的连接，A2A 关注 Agent 之间的对等协作。

## Summary
A2A Protocol 是一个面向企业级场景的开放标准，旨在让异构 AI Agent 能够发现彼此、协商交互模式、管理协作任务并安全交换信息。规范采用三层架构：以 Protocol Buffers 为核心的规范数据模型、与绑定无关的抽象操作层，以及 JSON-RPC、gRPC、HTTP+JSON/REST 三种具体协议绑定。协议原生支持异步长时任务、多轮对话、流式实时更新和 WebHook 推送通知，并通过 Agent Card 实现能力发现，通过标准 Web 安全实践实现企业级认证与授权。

## Section Notes

### 1. 引言
- 关键目标：互操作性（Interoperability）、协作（Collaboration）、发现（Discovery）、灵活性（Flexibility）、安全性（Security）、异步优先（Asynchronicity）。
- 指导原则：简单（复用 HTTP/JSON-RPC/SSE）、企业就绪、异步优先、模态无关（支持文本/音视频/结构化数据/UI 组件引用）、不透明执行。
- 三层架构确保核心语义跨绑定一致，新增绑定无需修改数据模型。

### 2. 术语
- `spec/a2a.proto` 是单一权威的规范性定义；`spec/a2a.json` 仅为便利发布的非规范构建产物。
- 变更控制：重命名时保留旧名称并标记 deprecated，直到下一个 major release；文档锚点必须保留；SDK/Schema 应提供别名。

### 3. A2A 协议操作
- 11 个核心操作：Send Message、Send Streaming Message、Get Task、List Tasks、Cancel Task、Subscribe to Task、Create/Get/List/Delete Push Notification Config、Get Extended Agent Card。
- `SendMessage` 可返回 `Task`（异步跟踪）或 `Message`（直接响应）；`returnImmediately` 控制阻塞/非阻塞模式。
- 错误分类：认证错误、授权错误、验证错误、资源错误、系统错误；A2A 定义了 9 种特定错误类型（TaskNotFoundError、TaskNotCancelableError 等）。
- 能力校验：Agent Card 的 `capabilities` 字段声明可选能力；客户端使用未声明能力时服务器必须返回相应错误。
- 多轮交互：通过 `contextId` 逻辑分组相关任务和消息；通过 `taskId` 继续特定任务；支持 `INPUT_REQUIRED` 和 `AUTH_REQUIRED` 中断状态。
- 任务更新交付：Polling（Get Task）、Streaming（SSE/gRPC server streaming）、Push Notifications（WebHook）三种互补机制。
- 版本控制：使用 `Major.Minor` 格式；客户端必须发送 `A2A-Version` 服务参数；服务器将空值视为 0.3。

### 4. 协议数据模型
- **Task**：核心工作单元，包含 `id`、`contextId`、`status`、`artifacts`、`history`、`metadata`。
- **TaskState**：`submitted`、`working`、`completed`（终态）、`failed`（终态）、`canceled`（终态）、`input-required`（中断）、`rejected`（终态）、`auth-required`（中断）。
- **Message**：通信回合，包含 `messageId`、`role`（`ROLE_USER`/`ROLE_AGENT`）、`parts`、`metadata`、`extensions`、`referenceTaskIds`。
- **Part**：最小内容单元，OneOf：`text`、`raw`（base64）、`url`、`data`（任意 JSON）；均可附带 `filename`、`mediaType`。
- **Artifact**：任务输出，包含 `artifactId`、`name`、`parts`、`metadata`、`extensions`。
- **Streaming Events**：`TaskStatusUpdateEvent` 和 `TaskArtifactUpdateEvent`，通过 `StreamResponse` 包装（OneOf）。
- **Push Notification**：`PushNotificationConfig`（规范中缺失详细字段，由 `TaskPushNotificationConfig` 在 gRPC 绑定中补充）、`AuthenticationInfo`；WebHook 负载使用 `StreamResponse` 格式。
- **Agent Card**：自描述清单，包含 `name`、`description`、`supportedInterfaces`、`version`、`capabilities`、`securitySchemes`、`securityRequirements`、`defaultInputModes`、`defaultOutputModes`、`skills`、`signatures`。
- **Security Objects**：支持 API Key、HTTP Auth（Bearer/Basic/Digest）、OAuth2（含 Authorization Code、Client Credentials、Device Code）、OpenID Connect、mTLS。
- **Extensions**：通过 URI 声明扩展；可在 Message 和 Artifact 的 `extensions` + `metadata` 中传递强类型数据；Agent Card 中可标记 `required: true`。

### 5. 协议绑定要求
- 所有绑定必须提供相同功能集、一致行为、相同错误语义和等效认证。
- JSON 序列化必须使用 camelCase 字段名；枚举值使用 ProtoJSON 约定的 SCREAMING_SNAKE_CASE 字符串。
- 时间戳使用 ISO 8601 UTC（`YYYY-MM-DDTHH:mm:ss.sssZ`）。
- 自定义绑定应使用 URI 作为 `protocolBinding` 标识符。

### 6. 常见工作流
- 基本任务执行：POST `/message:send` → 返回 `Task` 或 `Message`。
- 流式任务：POST `/message:stream` → SSE 流，首条为 `Task` 或 `Message`，后续为 `statusUpdate`/`artifactUpdate`。
- 多轮交互：任务进入 `TASK_STATE_INPUT_REQUIRED`，客户端用相同 `taskId` 发送后续消息。
- 推送通知：在 `SendMessageRequest.configuration` 中附带 `pushNotificationConfig`，任务更新时服务器 POST 到 WebHook。
- 文件交换：Part 使用 `raw`（内联 base64）或 `url`（外部引用）。
- 结构化数据：Part 使用 `data` 字段，可配合 `metadata.schema` 声明 JSON Schema。

### 7. 认证与授权
- A2A 将 Agent 视为标准企业应用，依赖既有 Web 安全实践。
- 生产环境必须使用 HTTPS/TLS 1.3+。
- 任务内授权：Agent 可将任务置为 `TASK_STATE_AUTH_REQUIRED`，由客户端通过带外或扩展方式提供凭据。

### 8. Agent Card
- 必须通过 `/.well-known/agent-card.json` 提供。
- 签名流程：移除默认值 → 排除 `signatures` 字段 → RFC 8785 JCS 规范化 → JWS 签名（`protected`、`signature`、`header`）。
- 缓存：服务器应提供 `Cache-Control` 和 `ETag`；客户端应使用条件请求（`If-None-Match`）。

### 9-11. 协议绑定
- **JSON-RPC**：HTTP POST + SSE；方法名使用 PascalCase；A2A 特定错误码范围 -32001 至 -32099。
- **gRPC**：`A2AService`；服务参数通过 gRPC metadata 传输；错误使用标准 gRPC status + `google.rpc.ErrorInfo`。
- **HTTP+JSON/REST**：RESTful URL 模式；查询参数使用 camelCase；错误返回 `google.rpc.Status` 的 JSON 表示；SSE 用于流式。

### 12. 自定义绑定
- 必须实现所有核心操作、保持数据模型等价、维护操作语义、完整文档化。
- 必须定义服务参数传输机制、错误映射、流式机制（如支持）、认证集成方式。

### 13. 安全考虑
- 所有操作必须实施授权检查；`List Tasks` 和 `Get Task` 必须按调用者授权边界限定范围。
- 推送通知：Agent 应验证 WebHook URL 防止 SSRF；客户端应验证通知来源、实现幂等处理。
- 扩展 Agent Card 必须要求认证，且不应泄露内部服务 URL 或未脱敏凭据。

### 14. IANA 考虑
- 媒体类型 `application/a2a+json`；HTTP 头 `A2A-Version`、`A2A-Extensions`；Well-Known URI `agent-card.json`。

### 附录 A
- v1.0 破坏性变更：移除了 `kind` discriminator，改用 JSON 成员名作为类型标识（例如 `{"text": "..."}` 替代 `{"kind": "text", "text": "..."}`）。
- `extendedAgentCard` 从 AgentCard 顶层字段迁移到 `capabilities.extendedAgentCard`。

### 附录 B
- A2A 与 MCP 互补：MCP 解决 Agent 与工具/资源的连接；A2A 解决 Agent 与 Agent 的对等通信与任务协作。

## Key Mechanisms / Protocol Primitives
- **Task**：有状态的工作单元，具有明确的生命周期状态机。
- **TaskState**：定义任务的生命周期状态（终态：`completed`、`failed`、`canceled`、`rejected`；中断态：`input-required`、`auth-required`；进行态：`submitted`、`working`）。
- **Message + Part**：通信的基本单元；Part 通过 OneOf 支持文本、原始字节（base64）、URL 引用和结构化数据。
- **Artifact**：任务产出的正式载体，与 Message 分离以确保输出语义清晰。
- **Agent Card**：基于 JSON 的能力发现机制，通过 Well-Known URI 发布，支持数字签名。
- **StreamResponse**：流式更新的统一包装器，OneOf 包含 `task`、`message`、`statusUpdate`、`artifactUpdate`。
- **Push Notification Config**：WebHook 机制，用于异步任务更新通知。
- **Protocol Bindings**：JSON-RPC、gRPC、HTTP+JSON/REST 三种标准绑定，以及自定义绑定的扩展框架。
- **Extensions**：通过 URI 标识的扩展机制，允许向后兼容地增加功能。
- **Service Parameters**：以 `a2a-` 为前缀的水平适用参数（如 `A2A-Version`、`A2A-Extensions`），通过绑定特定机制传输（HTTP 头、gRPC metadata）。
- **Security Schemes**：API Key、HTTP Auth、OAuth2、OpenID Connect、mTLS 的完整安全模型。

## Key Claims
- A2A 使不同框架、语言或厂商的 Agent 能够在不共享内部状态的情况下协作。
- 协议原生支持异步长时任务、流式实时更新和 WebHook 推送通知。
- `spec/a2a.proto` 是唯一的规范性数据源；所有绑定和 SDK 必须由此生成。
- A2A 与 MCP 是互补而非竞争关系：MCP 面向工具调用，A2A 面向 Agent 间协作。

## Key Quotes
> "The Agent2Agent (A2A) Protocol is an open standard designed to facilitate communication and interoperability between independent, potentially opaque AI agent systems."
> — 引言，定义 A2A 的核心定位

> "Agents collaborate based on declared capabilities and exchanged information, without needing to share their internal thoughts, plans, or tool implementations."
> — 指导原则：不透明执行

> "The file `spec/a2a.proto` is the single authoritative normative definition of all protocol data objects and request/response messages."
> — 规范性声明

> "A2A and MCP are complementary protocols designed for different aspects of agentic systems... Think of MCP as the 'how-to' for an agent to use a specific capability or access a resource. A2A provides an application-level protocol for agents to discover each other, negotiate interaction modalities, manage shared tasks, and exchange conversational context or complex results."
> — 附录 B，与 MCP 的关系

## Connections
- [[Agent2AgentProtocol]] — 本文档是 A2A 协议的官方规范来源。
- [[AgentCard]] — 第 8 章详细定义了 Agent Card 的发现机制、结构与签名。
- [[A2ATask]] — 第 4 章定义了 Task 作为核心工作单元及其状态机。
- [[A2AMessage]] — 第 4 章定义了 Message、Part、Artifact 的数据模型。
- [[A2AStreaming]] — 第 3.1.2、3.1.6、3.5 节及第 9-11 章定义了流式更新机制。
- [[A2APushNotifications]] — 第 3.1.7-3.1.10、4.3、6.6 节定义了推送通知机制。
- [[A2AProtocolBindings]] — 第 5、9、10、11、12 章定义了协议绑定与互操作性要求。
- [[TheLinuxFoundation]] — 规范的发布组织。

## Open Questions / Ambiguities
- `PushNotificationConfig` 消息在第 4.3.1 节中被标记为 "Message not found"，规范正文未给出其完整字段定义，而是在 gRPC 绑定的 `TaskPushNotificationConfig` 中补充了部分字段；非 gRPC 绑定中其精确结构仍略有模糊。
- `CreateTaskPushNotificationConfigRequest` 同样在多个位置被标记为 "Message not found"，其请求对象结构在规范中未明确给出。

## Contradictions
- 无（当前 wiki 为空，未发现与现有内容的矛盾）。
