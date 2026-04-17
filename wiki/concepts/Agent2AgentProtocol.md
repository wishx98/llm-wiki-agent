---
title: "Agent2Agent Protocol"
type: concept
tags: [protocol, a2a, agent, interoperability]
sources: [a2a-protocol-overview]
last_updated: 2026-04-16
---

## What It Is
Agent2Agent Protocol（简称 A2A）是一个开放标准，旨在让独立、可能互不透明的 AI Agent 系统之间能够安全地通信、协作并共同解决复杂问题。它由 [[TheLinuxFoundation]] 发布，最新版本为 1.0.0。

A2A 的核心理念是：Agent 之间基于声明的能力和交换的信息进行协作，无需共享彼此的内部状态、记忆或工具实现。这使得使用不同框架、编程语言或由不同厂商构建的 Agent 能够互操作。

## Why It Matters
- **互操作性**：弥合异构 Agent 系统之间的通信鸿沟。
- **协作**：支持 Agent 之间委派任务、交换上下文并协同处理复杂用户请求。
- **发现**：允许客户端动态发现其他 Agent 的能力。
- **灵活性**：支持同步请求/响应、流式实时更新和异步推送通知。
- **企业就绪**：遵循标准 Web 安全实践，支持认证、授权、追踪和监控。

## Key Fields / Mechanisms

### 三层架构
A2A 规范采用三层架构，确保核心语义跨所有协议绑定保持一致：
1. **Layer 1: Canonical Data Model** — 以 Protocol Buffers 定义的核心数据结构和消息格式，是协议中立的规范源（`spec/a2a.proto` 为唯一权威定义）。
2. **Layer 2: Abstract Operations** — 与绑定无关的抽象操作层，定义所有 A2A 实现必须支持的基本能力（如 Send Message、Get Task 等）。
3. **Layer 3: Protocol Bindings** — 将抽象操作和数据结构映射到具体协议（JSON-RPC、gRPC、HTTP+JSON/REST）。

### 11 个核心抽象操作
- `SendMessage` / `SendStreamingMessage`：发送消息并启动或继续任务
- `GetTask` / `ListTasks` / `CancelTask`：任务查询与管理
- `SubscribeToTask`：订阅任务流式更新
- `Create/Get/List/DeleteTaskPushNotificationConfig`：推送通知配置管理
- `GetExtendedAgentCard`：获取认证后的扩展 Agent Card

### 服务参数（Service Parameters）
以 `a2a-` 为前缀的水平适用参数，通过绑定特定机制传输：
- `A2A-Version`：客户端使用的协议版本（`Major.Minor` 格式，如 `1.0`）。
- `A2A-Extensions`：客户端希望使用的扩展 URI 列表（逗号分隔）。

### 版本控制
- 使用 `Major.Minor` 标识协议版本；Patch 版本不影响兼容性。
- 客户端必须发送 `A2A-Version`；服务器将空值视为 `0.3`。
- 不支持的版本返回 `VersionNotSupportedError`。

## Differences / Boundaries
- **A2A vs MCP**：A2A 与 [[ModelContextProtocol|MCP]] 是互补关系。MCP 关注 Agent 如何连接和使用工具、API、数据源；A2A 关注独立 Agent 之间如何以对等方式通信、发现能力、管理共享任务。
- **A2A vs 传统 API**：A2A 是专为 Agentic 系统设计的应用层协议，支持任务生命周期管理、多轮对话、流式更新和异步通知，而不仅是单次请求/响应。

## Examples / Scenarios
- **基本任务执行**：客户端向 Agent 发送问题，Agent 返回一个已完成任务及其产物（Artifact）。
- **流式报告生成**：客户端请求生成长篇报告，Agent 通过 SSE 流实时发送状态更新和分段产物。
- **多轮订票对话**：Agent 在信息不足时将任务置为 `input-required` 状态，客户端补充信息后任务继续执行。
- **跨 Agent 协作链**：一个 A2A Client Agent 将任务委派给 A2A Server Agent，后者在内部使用 MCP 调用多个工具来完成任务。

## Connections
- [[AgentCard]] — A2A 的能力发现机制
- [[A2ATask]] — A2A 的核心工作单元与状态机
- [[A2AMessage]] — A2A 的通信消息模型
- [[A2AStreaming]] — 流式更新机制
- [[A2APushNotifications]] — 异步推送通知机制
- [[A2AProtocolBindings]] — 协议绑定规范
- [[TheLinuxFoundation]] — 规范的发布组织

## Open Questions
- 自定义绑定在生态中的实际采用程度仍需观察；目前以 JSON-RPC 和 HTTP+JSON/REST 绑定为主流。
