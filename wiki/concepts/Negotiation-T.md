---
title: "Negotiation-T"
type: concept
tags: [telecom, A2A, negotiation, task, autonomous-networks]
sources: [ig1453-agent-to-agent-protocol-for-telecoms-a2at-v2-0-0]
last_updated: 2026-04-16
---

## What It Is
Negotiation-T（Task Negotiation Extension）是 [[A2A-T]] 框架中负责任务级多轮协商的 Profile。它为电信运营场景中常见的任务目标歧义、资源冲突、信息缺失等问题提供了标准化的协商协议，支持任务执行前的目标澄清与可行性确认，以及执行过程中的动态信息补全。

## Why It Matters
- 电信任务往往涉及跨域、跨服务协作，任务发起方提供的初始信息可能存在歧义或不完整，直接执行容易导致错误或不一致的结果。
- 网络状态实时变化，任务执行过程中可能出现资源不可用（如协作 Agent 正处理其他任务）、时间约束无法满足等情况，需要动态协商调整。
- 通用 A2A 仅支持用户界面能力协商（如 iframe、视频、Web 表单），缺乏任务语义级的协商机制。Negotiation-T 填补了这一空白。

## Key Fields / Mechanisms
- **扩展 URI**：
  - NL 模式：`https://projects.tmforum.org/a2aproject/telecommunication/extensions/Negotiation-T/NL/v1`
  - 3GPP Intent 模式：`https://projects.tmforum.org/a2aproject/telecommunication/extensions/TASK-T/3GPP-intent/v19.0`
- **Agent Card 声明**：Agent 在 `capabilities.extensions` 中声明支持 Negotiation-T，描述将协商扩展内容放入 `Message.metadata`。
- **三类协商**：
  1. **Target Negotiation（目标协商 / 意图澄清）**
     - 解决任务目标歧义，例如用户说 "尽快处理" 时，明确是仅需定位根因，还是需要同步执行修复与恢复验证。
     - 关键属性：Objective Confirmation、Original Objective、Objective Recognition、Follow-Up Information。
  2. **Feasibility Negotiation（可行性协商）**
     - 评估任务在当前条件下的可执行性，避免资源不可用或性能要求无法满足的情况。
     - 关键属性：Feasibility Confirmation、Task Information、Constraints、Output Format（包含可行性状态、决策解释、不可行时的替代建议、风险与依赖说明）。
  3. **Information Negotiation（信息协商）**
     - 任务执行过程中，执行方向请求方主动索取必要信息，或请求方对无法提供的信息提出替代方案。
     - 关键属性：Information Supplement Request、Required Information Items、Output Format Specification、Data Return Confirmation、Data Request Rejection、Reason for Rejection Explanation、Alternative Solution Proposal。
- **激活方式**：通过 HTTP Header `X-A2A-Extensions` 携带 Negotiation-T URI 激活扩展，协商内容通过 `Message.metadata` 以 Markdown 模板形式传递。

## Differences / Boundaries
- **Negotiation-T vs A2A 原生协商**：A2A 原生仅支持 UI 能力协商，Negotiation-T 扩展到了任务语义层面（目标、可行性、信息）。
- **Negotiation-T vs Multi-Agent Orchestra**：目标冲突的最终裁决可能由 Multi-Agent Orchestra（IG1251E 定义）处理，而 Negotiation-T 提供的是 Agent 之间的协议级协商手段，Orchestra 可在协商失败时介入。
- **Negotiation-T 的主动性**：目标协商和可行性协商通常由任务请求方或执行方主动发起；信息协商则由执行方在任务执行过程中主动向请求方提出。

## Examples / Scenarios
- **目标协商**：用户输入 "XX 小区断网，尽快处理"，执行方返回意图识别结果（主意图：处理小区断网故障；可能流程：故障定位、修复、恢复验证），并追问 "是否需要同步执行修复？是否有现场资源权限？"，请求方澄清后任务继续。
- **可行性协商**：请求方要求 10 分钟内完成某集群基站故障群组的初步诊断。执行方评估后发现所需协作 Agent 正忙，返回 "不可行" 并建议 "由 Agent Foo 替代执行或 10 分钟后重试"。
- **信息协商**：执行方在定位跨域车载通信中断问题时，发现缺少核心网参数表和跨域交换日志，向请求方发起信息补充请求；请求方无法提供完整数据，提出替代方案（提供脱敏后的汇总统计、边界 AMF 映射表、5 分钟粒度平均无线测量数据），执行方选择接受替代方案后继续任务。

## Connections
- [[A2A-T]] — Negotiation-T 是 A2A-T 的三大 Profile 之一。
- [[A2ATask]] — 协商发生在 Task 生命周期中，可能改变 Task 的执行路径或触发子任务。
- [[A2AMessage]] — 协商请求与响应通过 A2A Message 传递，协商内容通常置于 `metadata` 中。
- [[Task-T]] — 协商的结果往往转化为更精确的 Task-T 任务描述。
- [[AutonomousNetworksL4]] — Negotiation-T 支撑 AN L4 中复杂、模糊、跨域任务的可靠执行。

## Open Questions
- 当协商陷入僵局时，Multi-Agent Orchestra 的介入时机和仲裁机制在 A2A-T 中尚未细化。
- 信息协商中的数据权限、脱敏策略、隐私边界需要结合 IG1436 等安全规范进一步明确。
- 3GPP Intent 模式下的协商模板和结构化数据绑定示例在文档中相对较少，需要后续版本补充。
