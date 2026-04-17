---
title: "Event-T"
type: concept
tags: [telecom, A2A, event, subscription, notification, autonomous-networks]
sources: [ig1453-agent-to-agent-protocol-for-telecoms-a2at-v2-0-0]
last_updated: 2026-04-16
---

## What It Is
Event-T（Network Event Subscription and Notification）是 [[A2A-T]] 框架中负责网络事件订阅与通知的 Profile。它为上层 Agent（如业务层、服务层）感知下层网络 Agent 的事件提供了结构化机制，支持自下而上的主动模式（Proactive）闭环管理，也可在任务执行过程中动态推送网络状态更新。

## Why It Matters
- AN L4 存在两种闭环模式：主动模式（网络自动发现问题并触发任务）和被动模式（工程师/客户自上而下发起任务）。
- 上层 Agent 需要实时感知网络层事件（如故障发生、性能劣化、节能状态变化），以触发跨域故障管理、服务保障或节能策略调整。
- 通用 A2A 协议缺乏原生的订阅-发布机制，Event-T 填补了这一空白，使网络事件能够成为任务触发器和动态修正输入。

## Key Fields / Mechanisms
- **扩展 URI**：
  - NL 模式：`https://projects.tmforum.org/a2aproject/telecommunication/extensions/Sub-Pub-T/NL/v1`
  - 3GPP Intent 模式：`https://projects.tmforum.org/a2aproject/telecommunication/extensions/Sub-Pub-T/3GPP-intent/v19.0`
- **Agent Card 声明**：Agent 在 `capabilities.extensions` 中声明支持 Event-T 的 URI，并说明将扩展内容放入 `Message.metadata`。
- **Event-T 数据模型属性（Sub-Pub-T）**：
  - **Subscription Instructions**：订阅说明，描述事件订阅与通知的基本需求。
  - **Event Subject**（可选）：事件主题类型，如 incident（故障事件）、energy-efficiency optimization（能效优化事件）、network quality optimization（网络质量优化事件）。
  - **Notification Conditions**（可选）：通知触发条件，如故障级别达到 critical、性能指标超过阈值、意图满足状态变化。
  - **Associated Objects**（可选）：关联对象或区域，如监控区域、相关自治域。
  - **Event Data Reporting Format**（可选）：期望的事件报告格式，便于与后续任务关联。
  - **Status**：订阅是否成功。
- **提示模板示例**：文档提供了网络故障事件订阅、能效优化事件订阅、网络质量优化事件订阅三种 Markdown 模板。

## Differences / Boundaries
- **Event-T vs A2A Push Notifications**：A2A 的 Push Notifications 是任务级更新推送机制，而 Event-T 是网络事件级的订阅-发布机制。两者可以互补使用：Event-T 触发任务，Push Notifications 推送任务状态更新。
- **Event-T 生产者 vs 消费者**：在 Event-T 中，生产者 Agent（网络层）是事件的发布方，消费者 Agent（业务/服务层）是订阅方；与传统 pub/sub 不同，消息方向是从网络层向上层推送。
- **Event-T vs 轮询**：相比上层 Agent 持续轮询网络状态，Event-T 的事件驱动方式更符合实时性和效率要求。

## Examples / Scenarios
- **故障事件订阅**：服务层 Agent 向网络层 Agent 订阅 critical 级别故障事件。当网络层检测到 "单波光功率故障" 时，主动推送包含故障 ID、根因分析、影响级别和修复建议的事件报告。
- **能效优化事件订阅**：订阅每日定时推送或意图满足状态变化推送，网络层 Agent 在节能意图未满足时主动上报意图报告 ID、满足度信息和预期执行结果列表。
- **网络质量优化事件订阅**：设定阈值条件（如基站下行时延 > xx ms），当条件满足时，网络层 Agent 推送包含优化状态、性能指标对比、扩容/规划建议的 CSV 格式报告。

## Connections
- [[A2A-T]] — Event-T 是 A2A-T 的三大 Profile 之一。
- [[A2AMessage]] — Event-T 的订阅请求与事件通知通过 A2A Message 传递。
- [[A2APushNotifications]] — A2A 的推送通知机制可与 Event-T 配合使用，分别处理事件触发和任务状态更新。
- [[Task-T]] — Event-T 推送的事件常作为 Task-T 任务分配的触发器。
- [[AutonomousNetworksL4]] — Event-T 支撑 AN L4 主动模式闭环。

## Open Questions
- Event-T 的 3GPP Intent 模式在文档中描述较为简略，实际使用示例主要集中在自然语言模式，结构化模式的工程实践有待补充。
- 对于大规模网络中的海量事件过滤、聚合与优先级排序，文档未给出详细机制，可能需要结合具体平台实现。
