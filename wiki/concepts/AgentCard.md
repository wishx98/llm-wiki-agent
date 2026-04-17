---
title: "Agent Card"
type: concept
tags: [a2a, discovery, metadata, agent]
sources: [a2a-protocol-overview]
last_updated: 2026-04-16
---

## What It Is
Agent Card 是 A2A Server（远程 Agent）发布的自描述元数据文档，采用 JSON 格式。它描述了 Agent 的身份、能力、技能、服务端点和认证要求，是客户端发现 Agent 并配置交互的基础。

A2A Server 必须通过 Well-Known URI `/.well-known/agent-card.json` 公开提供 Agent Card。

## Why It Matters
- **能力发现**：客户端通过解析 Agent Card 了解 Agent 支持哪些操作（如流式、推送通知）、支持哪些协议绑定、具备哪些技能。
- **协议协商**：`supportedInterfaces` 字段按优先级列出支持的协议绑定和版本，客户端据此选择合适的通信方式。
- **认证前置**：`securitySchemes` 和 `securityRequirements` 让客户端在发起请求前即可准备必要的凭据。
- **可信验证**：Agent Card 可通过 JSON Web Signature (JWS) 签名，客户端可验证其真实性和完整性。

## Key Fields / Mechanisms

### 核心字段
| 字段 | 说明 |
|------|------|
| `name` | 人类可读的 Agent 名称（必填） |
| `description` | Agent 的用途描述（必填） |
| `version` | Agent 版本号，如 `1.0.0`（必填） |
| `supportedInterfaces` | 支持的接口列表（`AgentInterface` 数组，必填），按优先级排序 |
| `capabilities` | 可选能力声明（`AgentCapabilities`，必填） |
| `skills` | Agent 支持的技能列表（`AgentSkill` 数组，必填） |
| `defaultInputModes` / `defaultOutputModes` | 默认支持的输入/输出媒体类型（必填） |
| `securitySchemes` | 认证方案定义（`SecurityScheme` 映射） |
| `securityRequirements` | 访问该 Agent 所需的安全要求 |
| `signatures` | JWS 签名数组（可选） |
| `provider` | 服务提供商信息（`AgentProvider`） |
| `documentationUrl` / `iconUrl` | 文档和图标链接 |

### AgentCapabilities
- `streaming`：`true` 表示支持流式响应。
- `pushNotifications`：`true` 表示支持推送通知。
- `extendedAgentCard`：`true` 表示支持通过认证获取更详细的扩展 Agent Card。
- `extensions`：支持的协议扩展列表（`AgentExtension` 数组）。

### AgentInterface
- `url`：接口可用的绝对 HTTPS URL。
- `protocolBinding`：协议绑定标识，标准值为 `JSONRPC`、`GRPC`、`HTTP+JSON`；自定义绑定建议使用 URI。
- `protocolVersion`：暴露的 A2A 协议版本，如 `0.3`、`1.0`。
- `tenant`：请求时使用的可选租户 ID。

### AgentSkill
- `id`：技能唯一标识。
- `name` / `description`：技能名称和详细描述。
- `tags`：关键词标签。
- `examples`：示例提示或场景。
- `inputModes` / `outputModes`：该技能覆盖的输入/输出媒体类型。
- `securityRequirements`：该技能特有的安全要求。

### Agent Card 签名
为确保真实性和完整性，Agent Card 可使用 JWS 签名：
1. **准备载荷**：移除默认值字段，排除 `signatures` 字段本身。
2. **规范化**：使用 RFC 8785 JSON Canonicalization Scheme (JCS) 对 JSON 进行规范化。
3. **签名**：使用 JWS 计算签名，生成 `AgentCardSignature` 对象（包含 `protected`、`signature`、`header`）。
4. **验证**：客户端按相同流程重新规范化并验证签名。

### 缓存
- 服务器应提供 `Cache-Control`（含 `max-age`）和 `ETag`（基于版本或内容哈希）。
- 客户端应遵循 RFC 9111 缓存语义，并在过期后使用条件请求（`If-None-Match`）避免重复下载。

### 扩展 Agent Card
- 若 `capabilities.extendedAgentCard` 为 `true`，认证客户端可调用 `GetExtendedAgentCard` 获取包含额外技能或详细信息的完整 Agent Card。
- 该操作必须使用 `AgentCard.securitySchemes` 中声明的认证方案之一进行认证。

## Differences / Boundaries
- **公开 Agent Card vs 扩展 Agent Card**：公开卡面向所有客户端，扩展卡仅面向已认证客户端，可能包含更多技能、配额或组织特定配置。
- **Agent Card vs OpenAPI**：Agent Card 是面向 Agent 生态的轻量级发现文档，强调技能、能力声明和 A2A 协议绑定；OpenAPI 则是面向人类开发者的完整 API 规范。

## Examples / Scenarios
- **Well-Known 发现**：`GET https://agent.example.com/.well-known/agent-card.json`
- **协议选择**：客户端解析 `supportedInterfaces`，优先选择列表中第一个自己支持的绑定（如 HTTP+JSON）。
- **能力校验**：客户端在调用流式操作前检查 `capabilities.streaming`，避免收到 `UnsupportedOperationError`。
- **扩展能力获取**：客户端发现 `extendedAgentCard: true`，完成 OAuth 后获取包含私有技能的扩展卡。

## Connections
- [[Agent2AgentProtocol]] — Agent Card 是 A2A 协议的能力发现原语
- [[A2AProtocolBindings]] — Agent Card 中声明的 `supportedInterfaces` 决定可用绑定
- [[A2APushNotifications]] — `capabilities.pushNotifications` 控制推送通知可用性
- [[A2AStreaming]] — `capabilities.streaming` 控制流式更新可用性

## Open Questions
- 自定义绑定的 URI 命名约定在实际生态中尚未形成广泛共识，不同厂商可能采用不同的 URI 方案。
