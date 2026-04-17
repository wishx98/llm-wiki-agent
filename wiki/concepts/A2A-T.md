---
title: "A2A-T"
type: concept
tags: [telecom, A2A, protocol, TM-Forum, autonomous-networks]
sources: [ig1453-agent-to-agent-protocol-for-telecoms-a2at-v2-0-0]
last_updated: 2026-04-16
---

## What It Is
A2A-T（Agent-to-Agent Protocol for Telecoms）是 TM Forum 在通用 [[Agent2AgentProtocol|A2A]] 协议基础上，为电信/ICT 运营场景定义的扩展框架。它保留了 A2A 的传输层（HTTP+RESTful）、消息层（Task、Message、Part、Artifact、Agent Card）和交互方法层，在内容层增加了电信领域专属的结构化提示模板、网络事件订阅机制和多轮任务协商机制。

## Why It Matters
- 电信网络管理任务具有高度专业性（如无线故障 15 大类 189 种根因）、强实时性（网络潮汐、节假日、热点事件导致状态快速变化）和高安全敏感性（大量隐私数据）。
- 通用 A2A 协议缺乏电信领域所需的专业术语精确表达、任务级动态协商、网络事件订阅通知以及安全治理与可追溯性能力。
- A2A-T 为 AN L4（Autonomous Networks Level 4）的跨层、跨域、跨业务多智能体闭环协作提供了标准化交互框架。

## Key Fields / Mechanisms
- **三个互操作 Profile**：
  - [[Task-T]]：电信任务扩展，负责任务描述与执行。
  - [[Event-T]]：网络事件订阅与通知扩展。
  - [[Negotiation-T]]：任务协商扩展，支持目标澄清、可行性确认与信息补全。
- **扩展声明与激活**：
  - Agent 在 `AgentCard.capabilities.extensions` 中声明支持的扩展 URI。
  - 请求通过 HTTP Header `X-A2A-Extensions` 激活扩展。
  - 响应通过 `X-A2A-Extensions` 返回实际激活的扩展列表。
  - 扩展内容通过 `Message.metadata`（或 `message.parts`）承载。
- **三种表达模式**：
  - 自然语言（NL）模式
  - 3GPP 结构化意图数据模式（兼容 TS 28.312）
  - NL + 结构化混合模式

## Differences / Boundaries
- **A2A-T vs A2A**：A2A-T 不是替代 A2A，而是基于 A2A 扩展机制的领域 Profile。所有 A2A 基础原语（Task、Message、Agent Card 等）保持不变。
- **A2A-T vs MCP**：A2A-T 与 MCP（Model Context Protocol）同样是互补关系——MCP 解决 Agent 与工具/资源的连接，A2A-T 解决电信场景中 Agent 之间的对等协作。
- **A2A-T vs TMF921 / 3GPP TS 28.312**：A2A-T 向后兼容这些已部署的意图接口标准，通过 `Message.part` 的 `metadata` 和 `data` 块嵌入现有结构化数据模型，而非重新定义。

## Examples / Scenarios
- **故障修复**：网络层 Agent 收到自然语言描述的故障修复任务后，返回结构化诊断结果（根因、修复建议、域专属信息）。
- **RAN 节能**：服务层 Agent 向网络层 Agent 下发 3GPP Intent 结构的节能目标（覆盖区域、能耗上限、吞吐下限），网络层 Agent 返回意图满足度报告。
- **无线业务保障**：在大型活动期间，混合使用自然语言描述活动背景与 3GPP Intent 定义时延/吞吐目标，实现精确的业务保障任务分配。

## Connections
- [[Agent2AgentProtocol]] — A2A-T 的底层基础协议。
- [[A2ATask]] — A2A Task 原语是 Task-T 扩展的载体。
- [[A2AMessage]] — A2A Message + Part 是 Event-T 和 Negotiation-T 扩展内容的承载单元。
- [[AgentCard]] — Agent Card 的 `capabilities.extensions` 字段用于声明 A2A-T Profile 支持情况。
- [[Task-T]] — A2A-T 的任务扩展 Profile。
- [[Event-T]] — A2A-T 的事件订阅 Profile。
- [[Negotiation-T]] — A2A-T 的协商扩展 Profile。
- [[AutonomousNetworksL4]] — A2A-T 设计的主要目标场景。
- [[TMForum]] — A2A-T 的发布组织。

## Open Questions
- 3GPP Intent 模式在实际部署中的高效解析能力仍需验证（文档原文 "remain to be validated"）。
- 安全扩展目前仅声明将依据 IG1251E 和 IG1436 展开，详细规范有待后续版本补充。
- 标准化推荐解决方案（standardized recommendation solutions）计划在下一版本提供。
