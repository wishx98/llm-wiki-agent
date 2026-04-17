---
title: "A2A Agent 交互示例"
type: synthesis
tags: [a2a, example, agent-card, mermaid]
sources: [a2a-protocol-overview]
last_updated: 2026-04-16
---

本文综合了 A2A 协议的核心概念，展示了一个完整的 Agent 交互示例，包括 Agent Card 的结构、发现流程，以及典型任务交互的 Mermaid 时序图。

---

## 1. Agent Card 长什么样？

Agent Card 是一个自描述的 JSON 文档，A2A Server 必须通过 Well-Known URI `/.well-known/agent-card.json` 公开提供。下面是一个来自 [[AgentCard]] 的简化示例（基于规范中的样例）：

```json
{
  "name": "GeoSpatial Route Planner Agent",
  "description": "提供高级路线规划、交通分析和自定义地图生成服务。",
  "version": "1.2.0",
  "supportedInterfaces": [
    {
      "url": "https://georoute-agent.example.com/a2a/v1",
      "protocolBinding": "HTTP+JSON",
      "protocolVersion": "1.0"
    },
    {
      "url": "https://georoute-agent.example.com/a2a/grpc",
      "protocolBinding": "GRPC",
      "protocolVersion": "1.0"
    }
  ],
  "provider": {
    "organization": "Example Geo Services Inc.",
    "url": "https://www.examplegeoservices.com"
  },
  "capabilities": {
    "streaming": true,
    "pushNotifications": true,
    "extendedAgentCard": true
  },
  "securitySchemes": {
    "google": {
      "openIdConnectSecurityScheme": {
        "openIdConnectUrl": "https://accounts.google.com/.well-known/openid-configuration"
      }
    }
  },
  "securityRequirements": [
    { "google": ["openid", "profile", "email"] }
  ],
  "defaultInputModes": ["application/json", "text/plain"],
  "defaultOutputModes": ["application/json", "image/png"],
  "skills": [
    {
      "id": "route-optimizer-traffic",
      "name": "Traffic-Aware Route Optimizer",
      "description": "考虑实时交通状况计算最优驾驶路线。",
      "tags": ["maps", "routing", "traffic"],
      "examples": [
        "规划从 '1600 Amphitheatre Parkway, Mountain View, CA' 到 'SFO' 的路线，避开收费站。",
        "{\"origin\": {\"lat\": 37.422, \"lng\": -122.084}, \"destination\": {\"lat\": 37.7749, \"lng\": -122.4194}}"
      ],
      "inputModes": ["application/json", "text/plain"],
      "outputModes": ["application/json", "application/vnd.geo+json", "text/html"]
    }
  ],
  "signatures": [
    {
      "protected": "eyJhbGciOiJFUzI1NiIsInR5cCI6IkpPU0UiLCJraWQiOiJrZXktMSJ9",
      "signature": "QFdkNLNszlGj3z3u0YQGt_T9LixY3qtdQpZmsTdDHDe3fXV9y9-B3m2-XgCpzuhiLt8E0tV6HXoZKHv4GtHgKQ"
    }
  ]
}
```

### Agent Card 的关键信息
- `supportedInterfaces`：告诉客户端可以用什么协议与我通信（这里优先是 `HTTP+JSON`，其次是 `gRPC`）[[AgentCard]]
- `capabilities`：声明可选能力，比如是否支持流式 (`streaming: true`) 或推送通知 (`pushNotifications: true`) [[AgentCard]]
- `skills`：列出 Agent 会做什么，每个技能都有 `inputModes` / `outputModes`，客户端可以据此判断该 Agent 是否能处理自己的请求 [[AgentCard]]
- `signatures`：JWS 数字签名，客户端可以验证这张卡没有被篡改 [[AgentCard]]

---

## 2. 交互流程：从发现到完成任务

假设有一个 **旅行规划 Agent（Client）** 想要帮用户规划路线，但它自己不会算地图，于是它通过 A2A 协议发现并调用上面的 **GeoSpatial Route Planner Agent（Server）**。

交互分为三个阶段：**发现 → 发送任务 → 接收结果**。

```mermaid
sequenceDiagram
    autonumber
    participant C as 旅行规划 Agent<br/>(A2A Client)
    participant S as GeoSpatial Agent<br/>(A2A Server)

    Note over C,S: 阶段 1：发现与协商
    C->>S: GET /.well-known/agent-card.json
    S-->>C: 返回 Agent Card JSON
    C->>C: 解析 capabilities 和 skills<br/>确认支持 routing + HTTP+JSON

    Note over C,S: 阶段 2：发起任务
    C->>S: POST /message:send<br/>{ message: { role:"ROLE_USER",<br/>parts:[{text:"从 Googleplex 到 SFO，避开收费站"}] } }
    S-->>C: 返回 Task<br/>{ id:"task-123", status:{state:"TASK_STATE_WORKING"} }

    Note over C,S: 阶段 3：获取结果
    S->>S: 计算路线...
    C->>S: GET /tasks/task-123<br/>(Polling 查询状态)
    S-->>C: 返回 Task<br/>status:{state:"TASK_STATE_COMPLETED"},<br/>artifacts:[{name:"Route",<br/>parts:[{text:"最佳路线: US-101, 约 35 分钟"}]}]
```

### 详细说明

1. **发现（Discovery）**
   - Client 向 Server 的 `/.well-known/agent-card.json` 发送 GET 请求，获取 [[AgentCard]]
   - Client 检查 `skills` 发现存在 `route-optimizer-traffic`，且 `supportedInterfaces` 中有自己支持的 `HTTP+JSON`，于是决定使用 `https://georoute-agent.example.com/a2a/v1` 作为服务端点 [[A2AProtocolBindings]]

2. **发起任务（Send Message）**
   - Client 通过 HTTP+JSON 绑定的 `POST /message:send` 发送一个 [[A2AMessage]]
   - Message 的 `role` 是 `ROLE_USER`，`parts` 中包含一个 `text` Part，内容是用户的路线请求 [[A2AMessage]]
   - Server 创建一个 [[A2ATask]]，返回 `taskId: task-123`，初始状态为 `TASK_STATE_WORKING` [[A2ATask]]

3. **接收结果（Get Task / Polling）**
   - 由于这是一个简单快速的任务，Client 选择用轮询（Polling）方式查询
   - Client 调用 `GET /tasks/task-123`（即 [[A2AProtocolBindings]] 中的 `GetTask`）
   - 当任务完成后，Server 返回 `TASK_STATE_COMPLETED`，并在 `artifacts` 中附带最终的路线结果 [[A2ATask]]
   - **注意**：结果放在 `artifacts` 中返回，而不是放在 `message` 中——这是 A2A 规范明确要求的：Message 用于通信，Artifact 用于交付正式产出 [[A2AMessage]]

---

## 3. 变体：多轮交互（需要补充信息）

如果 Server 发现用户没有提供出发地，它可以将任务置为 `input-required` 中断态，等待 Client 补充信息：

```mermaid
sequenceDiagram
    autonumber
    participant C as 旅行规划 Agent<br/>(Client)
    participant S as GeoSpatial Agent<br/>(Server)

    C->>S: POST /message:send<br/>{message:{parts:[{text:"帮我规划去 SFO 的路线"}]}}
    S-->>C: Task {id:"task-456",<br/>status:{state:"TASK_STATE_INPUT_REQUIRED",<br/>message:{role:"ROLE_AGENT",<br/>parts:[{text:"请告诉我出发地"}]}}}

    Note over C,S: Client 补充信息
    C->>S: POST /message:send<br/>{message:{taskId:"task-456",<br/>role:"ROLE_USER",<br/>parts:[{text:"从 Googleplex 出发"}]}}
    S-->>C: Task {status:{state:"TASK_STATE_WORKING"}}

    S->>S: 计算路线...
    C->>S: GET /tasks/task-456
    S-->>C: Task {status:{state:"TASK_STATE_COMPLETED"},<br/>artifacts:[{parts:[{text:"路线: US-101, 35 分钟"}]}]}
```

在这个变体中：
- Server 利用 `TASK_STATE_INPUT_REQUIRED` 状态主动请求更多信息 [[A2ATask]]
- Client 在后续 Message 中带上同一个 `taskId`，继续这个任务 [[A2AMessage]]
- 这是 A2A 支持 **多轮对话** 的典型模式 [[Agent2AgentProtocol]]

---

## 4. 变体：流式实时更新

如果任务耗时较长（比如生成一份复杂的城市交通报告），Client 可以改用流式接口：

```mermaid
sequenceDiagram
    autonumber
    participant C as 旅行规划 Agent<br/>(Client)
    participant S as GeoSpatial Agent<br/>(Server)

    C->>S: POST /message:stream<br/>{message:{parts:[{text:"生成一份湾区交通报告"}]}}
    S-->>C: SSE Stream starts

    S-->>C: data: {task:{id:"task-789",<br/>status:{state:"TASK_STATE_WORKING"}}}
    S-->>C: data: {artifactUpdate:{<br/>artifact:{parts:[{text:"# 湾区交通报告\n\n..."}]}}}
    S-->>C: data: {artifactUpdate:{<br/>artifact:{parts:[{text:"...第2章: 101高速..."}]}}}
    S-->>C: data: {statusUpdate:{<br/>status:{state:"TASK_STATE_COMPLETED"}}}
    Note over C,S: Stream closed
```

- Client 调用 `POST /message:stream`（HTTP+JSON 绑定）或 `SubscribeToTask` 来建立 Server-Sent Events (SSE) 连接 [[A2AStreaming]]
- Server 先返回 `Task` 对象，然后逐步发送 `artifactUpdate`（报告片段）和 `statusUpdate`（状态变更）[[A2AStreaming]]
- 当任务到达终态（`completed`）时，流自动关闭 [[A2ATask]]

---

## Sources
- [[Agent2AgentProtocol]] — A2A 协议的核心定位与交互模式
- [[AgentCard]] — Agent Card 的结构、发现机制与签名
- [[A2ATask]] — Task 状态机与多轮交互能力
- [[A2AMessage]] — Message、Part、Artifact 的语义分离
- [[A2AProtocolBindings]] — HTTP+JSON/REST 绑定的方法映射与端点定义
- [[A2AStreaming]] — 流式更新机制与时序
