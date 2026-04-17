---
title: "Network Agent"
type: concept
tags: [3GPP, 6G, computing, agent, SA2]
sources: [s2-2600181-new-sol-for-computing]
last_updated: 2026-04-16
---

## What It Is
Network Agent（又称 Computing Agent）是 3GPP 6G 计算架构中提出的一种代理实体，位于 UE 与核心网控制面之间，负责解释来自 UE 或 AF 的计算请求，将其转化为 3GPP 网络可理解的计算资源需求与 QoS 需求，并编排 PDU Session 建立/修改以及计算相关流程。

## Why It Matters
- 计算服务请求通常以应用层语义表达（如 "启动一个 XR 渲染会话"、"调用 GPT-4 模型"），而 3GPP 核心网需要明确的资源类型、数量、QoS 参数才能执行会话管理和资源选择。Network Agent 承担了这两种语义空间之间的翻译角色。
- 通过引入 Network Agent，UE 侧的计算客户端无需深入了解 3GPP 内部流程（如 PDU Session Modification、CSPF 选择、GTP-U 隧道配置），只需通过简化的 API 或 NAS 消息表达意图。
- Network Agent 也是控制面流程的编排者：在获得 CCF 返回的 CSPF 信息后，它触发与 SCF 的交互以建立或修改会话，并在完成后向 UE/AF 反馈结果。

## Key Fields / Mechanisms
- **计算请求解释（Interpret）**：接收来自 UE（通过 NAS）或 AF（通过能力开放接口）的计算服务请求，将其解析为具体的计算资源需求（如 xPU 数量、AI Model ID、应用类型）和通信 QoS 需求（如时延、带宽）。
- **需求生成**：基于解释结果，生成对 CCF 的计算服务请求参数，以及对 SCF 的会话管理参数。
- **流程编排（Orchestrate）**：
  - 向 CCF 发送计算服务请求；
  - 接收 CCF 返回的 CSPF 选择结果和 QoS 需求；
  - 触发 PDU Session Establishment 或 Modification，将 CSPF 信息传递给 SCF；
  - 在 PDU Session 和 Computing Layer Link 建立完成后，向 UE/AF 返回最终响应。
- **反馈与后续交互**：在计算服务提供过程中，Network Agent 可继续代表 UE/AF 调用其他工具（如应用层计算服务 API）或提供状态反馈。

## Differences / Boundaries
- **Network Agent vs UE Application**：UE Application 是计算服务的最终消费者（如云游戏客户端、AI 助手），而 Network Agent 是代理层，负责将应用意图映射到 3GPP 网络流程。
- **Network Agent vs CCF**：CCF 是核心网内的标准化 NF，负责计算资源的发现、选择和授权；Network Agent 更靠近 UE/AF，负责请求的翻译和流程编排。
- **Network Agent vs Connection Agent**：S2-2600181 中提到 "Whether the Computing Agent need to interact with Connection Agent needs coordination with KI#18"，暗示 6G 架构中可能存在独立的 Connection Agent 负责连接管理，Network Agent 则专注于计算服务相关的代理逻辑。两者的职责边界尚待进一步明确。
- **部署位置**：文档中 Network Agent 可以位于 UE 侧（作为终端上的代理），也可以位于网络侧（作为 AF 或核心网边缘的代理），具体部署方式未完全限定。

## Examples / Scenarios
- **AI 助手调用 MaaS**：UE 上的 AI 助手向 Network Agent 发送自然语言请求 "帮我调用一个支持中文的轻量级大模型"；Network Agent 解析为 MaaS 类型、Model ID 范围、TTFT ≤ 300ms，向 CCF 发起请求；获得 CSPF 信息后，Network Agent 触发 PDU Session 修改，最终将模型访问地址和会话信息返回给 AI 助手。
- **云游戏启动**：AF 代表游戏平台向 Network Agent 请求为某 UE 启动云游戏实例；Network Agent 生成 SaaS-游戏类型的计算请求，CCF 选择具备游戏服务能力的 CSPF；Network Agent 编排 PDU Session 建立，协调游戏服务器与 UE 的直连通道。
- **XR 企业应用**：企业边缘 AF 向 Network Agent 请求为多个员工 UE 批量分配 XR 渲染资源；Network Agent 依次为每个 UE 发起计算服务请求和会话管理流程，汇总结果后反馈给企业 OSS。

## Connections
- [[6GComputing]] — Network Agent 是 6G 计算架构中连接终端应用与核心网控制面的关键代理。
- [[ComputingControlFunction]] — Network Agent 向 CCF 发起计算服务请求并接收选择结果。
- [[ComputingServicePlaneFunction]] — Network Agent 通过 CCF 间接促成 UE 与 CSPF 之间的计算服务通道建立。
- [[ComputingLayerLink]] — Network Agent 编排的流程最终促成 Computing Layer Link 的建立。
- [[ComputingTask]] — Network Agent 发起请求所对应的计算服务执行单元。
- [[3GPP]] — 制定 Network Agent 相关标准的技术组织。

## Open Questions
- Network Agent 与 UE 内部其他 Agent（如 Connection Agent、Policy Agent）的职责划分和交互协议需要与 KI#18 协调。
- Network Agent 的精确部署位置（UE 内置、RAN 边缘、核心网边缘、AF 侧）和接口协议（NAS、HTTP、或其他）有待进一步规范。
- Network Agent 是否需要维护计算服务的状态机，以及如何处理多计算任务并发和优先级，文档尚未详细说明。
