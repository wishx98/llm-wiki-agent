---
title: "IG1453 Agent-to-Agent Protocol for Telecoms (A2A-T) v2.0.0"
type: source
tags: [telecom, A2A, protocol, TM-Forum, autonomous-networks]
date: 2026-01-20
source_file: raw/CN/IG1453_Agent_to_Agent_Protocol_for_Telecoms_A2AT_v2.0.0.pdf
---

## Context & Scope
- 这是 TM Forum 发布的 ICT 领域多智能体交互框架指南，文档编号 IG1453，版本 2.0.0。
- 面向自主网络（Autonomous Networks, AN）场景，解决跨层、跨域、跨业务的智能体协作问题。
- 基于谷歌 A2A（Agent-to-Agent）协议进行电信领域扩展，提出 A2A-T 协议栈。
- 成熟度：Beta Release；发布状态：Pre-production；团队批准日期：2026-01-20。

## Structure Map
- **Executive Summary / Introduction** — 阐述 ICT 领域 A2A 的核心特征（专业性、实时性、安全性）与 AN L4 高价值场景。
- **Scenarios** — 描述跨层、跨域、跨业务、人机交互四类典型交互场景。
- **Gap Analysis** — 对比通用 A2A 与电信需求差距，明确需要扩展的方向。
- **A2A-T Protocol Stack** — 定义传输层（HTTP+RESTful）、交互方法层、消息层、内容层的扩展思路。
- **Extension Methods** — 说明 A2A 的四种扩展机制及激活流程（Declaration → Specification → Activation）。
- **Protocol Description** — 核心内容，定义 Task-T、Event-T、Negotiation-T 三个可互操作 Profile 及安全扩展。
- **Terms & Abbreviations / References / Administrative Appendix** — 术语表、参考文献、版本历史与致谢。

## Summary
IG1453 在通用 A2A 协议基础上，为电信运营场景定义了 A2A-T 扩展框架，包含三个互操作 Profile：Telecom Task Extension（Task-T）用于电信意图的任务分配与执行；Event Subscription（Event-T）支持网络事件的订阅与推送；Task Negotiation Extension（Negotiation-T）提供任务目标澄清、可行性评估与动态信息补全的多轮协商能力。A2A-T 兼容自然语言、3GPP 结构化意图数据模型（TS 28.312）以及混合模式，以兼顾自然语言的灵活性与结构化数据的精确性。

## Section Notes
### Executive Summary & Introduction
- AN 功能架构标准 IG1251C 定义了三层层次结构，各层/域依赖智能体实现闭环管理。
- ICT 任务具有三大特征：高度专业复杂（如无线故障 15 大类 189 种根因）、实时性要求高、涉及大量隐私敏感数据。
- 需要安全可追溯、任务级多轮协商、兼顾结构化精度与自然语言效率的交互框架。

### Scenarios
- **Cross-layer interactions**：业务层-服务层-网络层交互，例如投诉工单处理。
- **Cross-domain interactions**：跨技术域或管理维护域，例如无线域与回传网络域的故障管理协作。
- **Cross-service interactions**：故障触发服务保障与节能策略调整，涉及不同服务间智能体协作。
- **Human-Agent Interaction**：协调避免决策冲突，评估是否需要人工介入。

### Gap Analysis
- 通用 A2A 已覆盖：注册发现、Agent 描述、任务状态、任务处理（支持文本/结构化/多模态数据）、HTTP+RESTful 传输、多种认证方式。
- A2A 缺失电信所需能力：专业术语的精确表达、任务级动态协商修正、订阅通知机制、安全治理与可追溯性。

### A2A-T Protocol Stack
- 传输层：HTTP+RESTful（继承 A2A）。
- 交互方法层：继承 A2A 基本操作。
- 消息层：继承 Task、Message、Part、Artifact、Agent Card，扩展安全可追溯机制与任务多轮协商。
- 内容层：定义结构化提示模板，平衡自然语言处理效率与结构化语言精度。

### Extension Methods
- A2A 支持四种扩展机制：Data-only、Profile、Method（Extended Skills）、State Machine。
- 扩展生效范围：仅对声明该扩展的 Agent 生效，不支持全局通用扩展。
- 激活步骤：
  1. Extension Declaration：在 AgentCapabilities 中声明 AgentExtension。
  2. Extension Specification Documentation：定义唯一 URI、params schema、新增数据结构、请求-响应流。
  3. Extension Activation & Usage：请求通过 `X-A2AExtensions` Header 激活；响应通过 `X-A2A-Extensions` Header 返回已成功激活的扩展列表。

### Protocol Description — Telecom Task Extension (Task-T)
- **设计原则**：最大化复用 A2A 现有机制；支持自然语言（NL）和 3GPP 结构化数据两种表达形式。
- **NL URI**：`https://projects.tmforum.org/a2aproject/telecommunication/extensions/TASK-T/NL/v1`
- **3GPP Intent URI**：`https://projects.tmforum.org/a2aproject/telecommunication/extensions/TASK-T/3GPP_Intent/v19.0`
- **Task-T 数据模型属性**：
  - Task Description（任务描述）
  - Target Type（任务类型，可选）
  - Target Object（任务目标对象，可选）
  - Environmental Information（环境上下文，可选）
  - Constraints（约束/优先级，可选）
  - Expected Output（期望输出格式，可选）
- **提示模板示例**：故障修复、投诉处理、能效优化、性能优化四种 AN L4 高价值场景。
- **3GPP Intent 模式**：兼容 TS 28.312 R19 的 Intent YAML schema，支持 RadioNetworkExpectation、RadioServiceExpectation 等。
- **使用示例**：分别给出纯自然语言故障修复、结构化数据 RAN 节能、混合模式无线业务交付的激活方式与请求/响应体示例。

### Protocol Description — Network Event Subscription and Notification (Event-T)
- **背景**：AN L4 提供主动模式（Proactive，自下而上）和被动模式（Reactive，自上而下）。
- **能力扩展**：`telecom-event-subscription-notification-metadata`
- **NL URI**：`https://projects.tmforum.org/a2aproject/telecommunication/extensions/Sub-Pub-T/NL/v1`
- **3GPP Intent URI**：`https://projects.tmforum.org/a2aproject/telecommunication/extensions/Sub-Pub-T/3GPP-intent/v19.0`
- **Event-T 数据模型属性**：
  - Subscription Instructions（订阅说明）
  - Event Subject（事件主题，可选）
  - Notification Conditions（通知触发条件，可选）
  - Associated Objects（关联对象/区域，可选）
  - Event Data Reporting Format（事件数据报告格式，可选）
  - Status（订阅是否成功）
- **提示模板示例**：网络故障事件订阅、能效优化事件订阅、网络质量优化事件订阅。

### Protocol Description — Task Negotiation Extension (Negotiation-T)
- **涵盖三类协商**：
  1. **Target Negotiation（目标协商/意图澄清）**：解决任务目标歧义，例如是否触发关联操作。
  2. **Feasibility Negotiation（可行性协商）**：评估资源可用性、时间约束是否可满足，避免资源冲突。
  3. **Information Negotiation（信息协商）**：任务执行过程中由执行方向请求方主动索取必要信息，支持投诉处理与跨服务（东西向）任务。
- **能力扩展**：`negotiation-metadata`
- **NL URI**：`https://projects.tmforum.org/a2aproject/telecommunication/extensions/Negotiation-T/NL/v1`
- **3GPP URI**：`https://projects.tmforum.org/a2aproject/telecommunication/extensions/TASK-T/3GPP-intent/v19.0`
- **Negotiation-T 数据模型属性**：
  - 目标协商：Objective Confirmation、Original Objective、Objective Recognition、Follow-Up Information
  - 可行性协商：Feasibility Confirmation、Task Information、Constraints、Output Format
  - 信息协商：Information Supplement Request、Required Information Items、Output Format Specification、Data Return Confirmation、Data Request Rejection、Reason for Rejection Explanation、Alternative Solution Proposal
- **使用示例**：给出目标协商、可行性协商、信息协商的完整请求/响应 JSON 示例，展示如何在 `metadata` 中携带扩展内容。

### Security Extension
- 安全扩展将依据 IG1251E 和 IG1436 的相关定义进行扩展（本文档未展开详细规范）。

## Key Mechanisms / Protocol Primitives
- **Agent Card Extension**：通过在 `capabilities.extensions` 中声明 URI 与描述，告知对端支持 A2A-T 的哪些 Profile。
- **X-A2A-Extensions Header**：HTTP 请求/响应头，用于激活扩展；请求方发送希望激活的扩展列表，响应方返回实际激活的扩展列表。
- **Message.metadata 承载扩展内容**：本文档统一采用 `metadata` 方式描述扩展激活，实现 MAY 同时支持 `message.parts` 机制。
- **Task-T / Event-T / Negotiation-T URI 体系**：TM Forum 为每个 Profile 定义了独立版本化 URI，区分 NL 模式与 3GPP Intent 模式。
- **混合模式支持**：同一次交互可同时激活多个扩展 URI，例如在无线业务交付场景中同时携带 NL 描述与 3GPP Intent 结构化数据。
- **向后兼容性**：A2A-T 通过将电信数据模型放入 `Message.part` 的 `metadata` 或 `data` 块，实现对 TMF921、3GPP TS 28.312 等已部署意图接口的兼容。

## Key Claims
- ICT 领域任务具有高专业性、高复杂性和强实时性，通用 A2A 协议需要电信专属扩展才能满足实际运营需求。
- 结构化语言在确定性任务执行中具有精度与稳定性优势，而自然语言在处理抽象、模糊任务时更具灵活性；A2A-T 通过统一框架支持 NL、结构化数据、混合三种模式。
- 多轮协商（目标澄清、可行性确认、信息补全）是处理跨域、跨服务、动态网络环境的必要机制。
- 安全与可追溯性（security governance and traceability）是电信网络大规模引入智能体代理后的关键要求。

## Key Quotes
> "The A2A-T protocol is tailored for AN scenarios, facilitating effective multi-agent communication and collaboration. This extension aims to enhance interoperability and efficiency in complex telecommunications environments by providing a standardized interaction framework among agents across various layers and domains." — Executive Summary

> "To achieve AN L4, the industry has defined a series of standardized interfaces (including intent), such as the TM Forum's intent interface TMF921 and 3GPP's intent interface as defined in 3GPP TS 28.312." — Protocol Description

> "A2A-T share one high-level, technology-neutral information model and can bind to NL, 3GPP, or IETF while preserving meaning in a common envelope." — Protocol Description

> "As agent capabilities grow, ensuring their security and trustworthiness becomes essential. Especially, the use of agentic AI solutions has introduced numerous new attack vectors, and efforts are still underway to find solutions that ensure security within the operational paradigm." — Introduction

## Connections
- [[Agent2AgentProtocol]] — A2A-T 基于 Google A2A 协议进行电信领域扩展，继承其传输层、消息层与 Agent Card 机制。
- [[A2ATask]] — Task-T 扩展在通用 A2A Task 基础上增加了电信领域结构化提示模板与 3GPP Intent 兼容能力。
- [[A2AMessage]] — A2A-T 通过 Message 的 `metadata` 或 `parts` 承载扩展内容，并通过 `X-A2A-Extensions` Header 激活扩展。
- [[A2A-T]] — A2A-T 是本文档定义的核心概念，即面向电信业的 Agent-to-Agent 扩展协议。
- [[Task-T]] — Task-T 是 A2A-T 的三大 Profile 之一，负责电信意图的任务描述与执行。
- [[Event-T]] — Event-T 是 A2A-T 的三大 Profile 之一，负责网络事件的订阅与通知。
- [[Negotiation-T]] — Negotiation-T 是 A2A-T 的三大 Profile 之一，负责任务目标协商、可行性协商与信息协商。
- [[AutonomousNetworksL4]] — AN L4 是 A2A-T 设计的主要目标场景，文档多次引用 IG1251C/E 定义的三层架构与 20 个高价值场景。
- [[TMForum]] — TM Forum 是本文档的发布组织，也是 TMF921 意图接口的定义者。
- [[3GPP]] — 3GPP TS 28.312 是 A2A-T 兼容的结构化意图数据模型来源之一。
- [[Huawei]] — 华为（Zitao Wang、Kevin McDonnell、Lorenzo Cipriani 等）是本文档的主要编辑与作者单位之一。
- [[CMCC]] — 中国移动（Yuan Yao）是本文档作者之一。
- [[Orange]] — Orange（Benoit Radier）是本文档的关键贡献者之一。
- [[Telefonica]] — Telefonica（Pedro Garcia Parra）是本文档的关键贡献者之一。
- [[Vodafone]] — Vodafone（Richard Kilmurray）是本文档的关键贡献者之一。

## Open Questions / Ambiguities
- 安全扩展仅声明将依据 IG1251E 和 IG1436 展开，但未给出具体规范细节，后续版本需补充。
- 关于 3GPP Intent 模式的实际有效性与高效解析能力，文档明确指出 "remain to be validated"。
- Event-T 和 Negotiation-T 的 3GPP Intent 模式示例在文档中相对薄弱，主要使用示例集中在 NL 模式。
- 标准化推荐解决方案（standardized recommendation solutions）声明将在下一版本提供。

## Contradictions
- 无明确与现有 wiki 内容冲突之处。本文档 v2.0.0 与早期可能存在的 A2A-T v1.0.0 描述相比，扩展了 Event-T 和 Negotiation-T 的详细规范，并增加了混合模式使用示例。
