---
title: "A2A Message"
type: concept
tags: [a2a, message, part, artifact, communication]
sources: [a2a-protocol-overview]
last_updated: 2026-04-16
---

## What It Is
Message 是 A2A 协议中客户端与服务器之间的一次通信回合。每个 Message 包含一个 `role`（标识发送方）和一个或多个 `Part`（内容单元）。Message 用于启动任务、请求澄清、提供状态更新、以及为正在进行的 Task 提供额外输入。

Part 是 Message 或 Artifact 中的最小内容单元，通过 OneOf 机制支持纯文本、原始字节（base64）、URL 引用或结构化数据。

Artifact 是 Agent 为 Task 生成的正式输出，与 Message 分离，确保结果交付的语义清晰。

## Why It Matters
- **模态无关**：通过 Part 的 OneOf 设计，A2A 可同时支持文本、文件、结构化数据和外部引用，无需为每种内容类型定义单独的消息格式。
- **输入/输出分离**：Artifact 专门承载任务结果，Message 专门负责通信，这种分离使客户端能够清晰区分“对话内容”和“正式产出”。
- **扩展性**：Message 和 Artifact 均支持 `extensions` 和 `metadata`，允许在不破坏核心协议的情况下增加领域特定信息。

## Key Fields / Mechanisms

### Message 对象字段
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `messageId` | `string` | 是 | 消息创建者生成的唯一标识（如 UUID） |
| `role` | `Role` | 是 | 发送方角色：`ROLE_USER` 或 `ROLE_AGENT` |
| `parts` | `Part[]` | 是 | 消息内容的容器，必须至少包含一个 Part |
| `contextId` | `string` | 否 | 关联的上下文 ID |
| `taskId` | `string` | 否 | 关联的任务 ID；若同时提供 `contextId`，两者必须匹配 |
| `metadata` | `object` | 否 | 附加键值元数据 |
| `extensions` | `string[]` | 否 | 该消息使用的扩展 URI 列表 |
| `referenceTaskIds` | `string[]` | 否 | 该消息引用的其他任务 ID，用于提供额外上下文 |

### Role
- `ROLE_USER`：消息来自客户端（用户或发起方 Agent）。
- `ROLE_AGENT`：消息来自服务器 Agent。

### Part 对象字段（OneOf）
Part 必须且只能包含以下字段之一：
| 字段 | 类型 | 说明 |
|------|------|------|
| `text` | `string` | 纯文本内容 |
| `raw` | `bytes` | 原始字节内容；JSON 序列化时使用 base64 编码 |
| `url` | `string` | 指向文件内容的 URL |
| `data` | `any` | 任意结构化 JSON 值（对象、数组、字符串、数字、布尔值、null） |

所有 Part 类型还可附带：
- `filename`：可选文件名（如 `document.pdf`）。
- `mediaType`：MIME 类型（如 `text/plain`、`application/json`、`image/png`）。
- `metadata`：与 Part 关联的附加元数据。

### Artifact 对象字段
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `artifactId` | `string` | 是 | 产物唯一标识，必须在同一任务内唯一 |
| `name` | `string` | 否 | 人类可读的产物名称 |
| `description` | `string` | 否 | 产物描述 |
| `parts` | `Part[]` | 是 | 产物内容，必须至少包含一个 Part |
| `metadata` | `object` | 否 | 附加元数据 |
| `extensions` | `string[]` | 否 | 该产物使用的扩展 URI 列表 |

### Message 与 Artifact 的分离
- **Message 用于**：启动任务、澄清请求、状态说明、提供额外输入。
- **Artifact 用于**：交付任务结果（文档、图像、结构化数据）。
- **规范要求**：Message 不应被用来交付任务输出；结果应通过 Task 的 `artifacts` 返回。

### 多轮对话模式
- **Context Continuity**：通过 `contextId` 将多个 Message 和 Task 逻辑分组到同一会话。
- **Task Continuity**：通过 `taskId` 向现有任务发送后续消息。若仅提供 `taskId`，服务器会自动推断 `contextId`。
- **Follow-up Messages**：客户端可使用 `referenceTaskIds` 显式引用相关任务，帮助 Agent 理解请求的上下文和意图。

### 扩展点
Message 和 Artifact 都支持 `extensions` 数组和 `metadata` 对象。扩展通过 URI 标识，可在 `metadata` 中以 URI 为键存储强类型数据。例如：
- 地理位置扩展：在 `metadata` 中提供 `latitude`、`longitude`。
- 引用扩展：在 Artifact 的 `metadata` 中提供文献来源列表。

## Differences / Boundaries
- **Message vs Artifact**：Message 是通信媒介；Artifact 是正式产出。客户端不应将任务结果放在 Message 中返回。
- **Part.text vs Part.data**：`text` 用于纯文本；`data` 用于结构化 JSON。两者互斥，不可同时出现在同一个 Part 中。
- **Part.raw vs Part.url**：`raw` 用于内联传输小文件（base64）；`url` 用于引用外部存储的大文件或需要持久化的资源。

## Examples / Scenarios
- **文本查询**：`{"role": "ROLE_USER", "parts": [{"text": "今天天气如何？"}]}`
- **带图片的分析请求**：`{"role": "ROLE_USER", "parts": [{"text": "分析这张图片"}, {"raw": "iVBORw0KGgo...", "filename": "input.png", "mediaType": "image/png"}]}`
- **结构化数据请求**：客户端在 Part 的 `metadata` 中声明 JSON Schema，要求 Agent 以特定 JSON 格式返回结果。
- **带扩展的消息**：`{"extensions": ["https://example.com/extensions/geolocation/v1"], "metadata": {"https://example.com/extensions/geolocation/v1": {"latitude": 37.7749, "longitude": -122.4194}}}`

## Connections
- [[Agent2AgentProtocol]] — Message 和 Artifact 是 A2A 数据模型的核心组成部分
- [[A2ATask]] — Message 启动和参与 Task；Artifact 是 Task 的输出
- [[A2AStreaming]] — 流式更新可包含 Message 和 Artifact 的增量更新

## Open Questions
- 规范指出并非所有 Message 都保证被持久化到 Task `history` 中；Agent 自行决定持久化策略，这可能导致不同实现在历史完整性上存在差异。
