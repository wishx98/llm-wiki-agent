---
title: "Task-T"
type: concept
tags: [telecom, A2A, task, intent, autonomous-networks]
sources: [ig1453-agent-to-agent-protocol-for-telecoms-a2at-v2-0-0]
last_updated: 2026-04-16
---

## What It Is
Task-T（Telecom Task Extension）是 [[A2A-T]] 框架中负责电信领域任务描述与执行的 Profile。它在通用 [[A2ATask|A2A Task]] 基础上，通过扩展 `AgentCard` 和 `Message.metadata`，为 ICT 运营场景提供了结构化提示模板与 3GPP Intent 数据模型的兼容能力。

## Why It Matters
- 电信网络管理任务场景相对明确且聚焦（TM Forum 为 AN L4 定义了 20 个高价值场景），结构化语言能显著提升任务交互的准确性和效率。
- 同时，跨域协作和用户投诉等任务往往以自然语言输入，存在模糊性。Task-T 通过统一框架同时支持自然语言的灵活性和结构化数据的精确性。
- 它隔离了不同 Agent 内置 LLM 在任务处理上的差异，提升了跨厂商、跨框架智能体的互操作性。

## Key Fields / Mechanisms
- **扩展 URI**：
  - NL 模式：`https://projects.tmforum.org/a2aproject/telecommunication/extensions/TASK-T/NL/v1`
  - 3GPP Intent 模式：`https://projects.tmforum.org/a2aproject/telecommunication/extensions/TASK-T/3GPP_Intent/v19.0`
- **Agent Card 声明**：在 `capabilities.extensions` 中声明支持的 Task-T URI，并描述如何将扩展内容加入 `metadata` 字段。
- **Task-T 数据模型属性**：
  - **Task Description**：任务的基本需求描述，可用自然语言或结构化数据表达。
  - **Target Type**（可选）：任务类型，如故障管理（Fault Repair）、投诉处理（Complaint Handling）、能效优化（Energy Efficiency Optimization）、性能优化（Performance Optimization）。
  - **Target Object**（可选）：任务目标及相关信息，如故障序列号列表、投诉工单号、意图 ID。
  - **Environmental Information**（可选）：环境上下文，如故障发生时间、地点、相邻管理域、相关 Agent。
  - **Constraints**（可选）：任务优先级等约束，用于解决任务目标冲突。
  - **Expected Output**（可选）：期望结果格式，建议包含任务是否成功、操作记录、人工干预建议等。
- **提示模板**：基于 Markdown 格式定义，使用 `##` 作为元模型属性标识符。文档给出了故障修复、投诉处理、能效优化、性能优化四种场景的模板示例。
- **3GPP Intent 兼容**：支持将 3GPP TS 28.312 R19 的 Intent YAML schema 放入 `Message.part.data`，实现结构化任务下发与意图报告回传。

## Differences / Boundaries
- **Task-T vs A2A Task**：Task-T 不改变 A2A Task 的生命周期状态机，仅在内容层增强任务描述的领域语义。
- **Task-T NL vs 3GPP Intent 模式**：NL 模式适合抽象、模糊任务；3GPP Intent 模式适合精确、已标准化定义的任务。两者可独立使用，也可在混合模式中同时使用。
- **Task-T vs TMF921**：Task-T 不是替代 TMF921 意图接口，而是通过 A2A 的消息封装机制兼容已有意图数据模型。

## Examples / Scenarios
- **自然语言故障修复**：请求方在 `metadata` 中使用 Task-T NL 模板描述 "X 市 4G 基站中断故障"，执行方返回包含根因和修复建议的诊断结果。
- **结构化 RAN 节能**：请求方在 `part.data` 中嵌入 3GPP Intent，定义覆盖区域多边形、能耗上限（RANEnergyConsumption < 1000）、吞吐下限（AveULRANUEThpt > 100）。执行方返回 `IntentReport`，包含目标满足度与冲突报告。
- **混合模式无线业务保障**：请求方同时使用 `part.text` 描述大型音乐活动背景，以及 `part.data.Intent` 定义时延、吞吐、并发用户数等精确 KPI，实现灵活且精确的任务分配。

## Connections
- [[A2A-T]] — Task-T 是 A2A-T 框架的三大 Profile 之一。
- [[A2ATask]] — 通用 A2A Task 是 Task-T 扩展的底层载体。
- [[A2AMessage]] — Task-T 扩展内容通过 Message 的 `metadata` 或 `parts` 传递。
- [[AgentCard]] — Agent 通过 Agent Card 声明是否支持 Task-T 及具体模式（NL / 3GPP Intent）。
- [[AutonomousNetworksL4]] — Task-T 的模板设计基于 AN L4 的 20 个高价值场景抽象而来。
- [[3GPP]] — 3GPP TS 28.312 是 Task-T 3GPP Intent 模式的数据模型来源。

## Open Questions
- 3GPP Intent 模式嵌入 A2A Message 后的实际解析效率和工程落地效果仍需更多案例验证。
- 除文档给出的 4 个高价值场景模板外，其他跨场景、跨服务任务的通用模板设计仍有待社区补充。
