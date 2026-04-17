---
title: "Computing Task"
type: concept
tags: [3GPP, 6G, computing, SA2]
sources: [s2-2600181-new-sol-for-computing]
last_updated: 2026-04-16
---

## What It Is
Computing Task 是 3GPP 6G 计算架构中定义的计算服务执行基本单元，指在特定计算资源类型（SaaS、IaaS、PaaS、MaaS）中执行计算服务的一个请求或进程。它是 6G Computing 中进行资源调度、负载均衡、时延监测和 QoS 协同的最小可操作粒度。

## Why It Matters
- 在 6G 网络中，一个 PDU Session 可能同时承载多种计算服务和多个并发的计算请求。若不引入 "任务" 这一粒度，网络侧将无法区分不同计算流的特征和 QoS 需求。
- Computing Task 作为标识单元，使 CSPF 能够将同一任务的数据包路由到同一计算站点实例，避免状态分散导致的性能劣化。
- 通过在用户面的 Computing Layer 中标记 computing task ID 和相关元数据，RAN 和 CSPF 可以基于任务级别（而非仅会话级别）进行精细化的调度和资源分配。

## Key Fields / Mechanisms
- **定义范围**：一个 Computing Task 可以是：
  - 一个向 AI 模型发送的推理请求（MaaS）；
  - 一个游戏帧的渲染请求（SaaS）；
  - 一个提交到 GPU 集群的计算进程（IaaS）；
  - 一个调用开发平台 API 的任务（PaaS）。
- **标识机制**：每个 Computing Task 拥有一个 **computing task ID**，用于在 UE、CSPF 和计算站点之间关联属于同一任务的所有数据包。
- **任务级带内信息（Computing Layer Header）**：
  - **computing task ID**：任务唯一标识符；
  - **computing task type**：任务所属的计算资源类型（SaaS / IaaS / PaaS / MaaS）；
  - **Sequence number / Total number**：任务内数据分片的序列信息；
  - **Priority**：任务优先级，用于 CSPF 和 RAN 的调度决策；
  - **Delay monitoring information**：任务首包或每包的发送时间戳，用于端到端时延测量；
  - **Scheduling Requirement**：吞吐量需求、资源类型专用指标（如 MaaS 的 TTFT / TPOT）。
- **任务路由约束**：规范假设同一 computing task 需要被路由到同一计算站点实例，以保证计算状态的一致性（如模型对话上下文、游戏状态、渲染流水线状态）。
- **性能监测对象**：CSPF 监测的正是 Computing Task 级别的性能指标，包括计算时延、CSPF 负载、任务失败事件等。

## Differences / Boundaries
- **Computing Task vs PDU Session**：PDU Session 是 3GPP 网络中 UE 与数据网络之间的通用 IP 连接，可能同时承载多个 Computing Task；Computing Task 则是在 PDU Session 之上通过 Computing Layer 语义标识的特定计算流。
- **Computing Task vs Application Session**：Application Session 是应用层视角的用户交互会话（如一次云游戏对局），可能包含多个 Computing Task（如每一帧渲染请求、每一次 AI 查询）。
- **Computing Task vs QoS Flow**：QoS Flow 是 3GPP 网络中用于区分不同 QoS 要求的数据流；一个 QoS Flow 可能承载多个 Computing Task，而一个 Computing Task 的数据也可能跨越多个 QoS Flow（尤其在动态 QoS 调整时）。

## Examples / Scenarios
- **MaaS 对话查询**：用户在 AI 助手中提出一个问题，Network Agent 将其封装为一个 Computing Task（task ID = 1001，type = MaaS）；UE 在 Computing Layer 头部标记该 task ID 和 TTFT 需求；CSPF 将该任务路由到特定的大模型推理实例，并在后续对话轮次中保持同一 task ID 指向同一实例。
- **XR 渲染帧序列**：XR 应用将每一帧渲染请求作为一个独立的 Computing Task，每个 task 携带序列号和优先级；CSPF 根据计算站点负载决定由哪个渲染节点处理，并在 GTP-U 头部标记对应的动态 QoS 需求。
- **IaaS 批量计算**：科研人员通过 UE 提交一个需要 5 GPU 的批量训练任务；该任务作为一个 Computing Task 被标识，CSPF 确保其所有数据包都路由到分配了 5 GPU 的同一计算站点实例。

## Connections
- [[6GComputing]] — Computing Task 是 6G 计算服务架构的核心执行单元。
- [[ComputingLayerLink]] — Computing Task 的标识和元数据通过 Computing Layer Link 在 UE 与 CSPF 之间传递。
- [[ComputingServicePlaneFunction]] — 负责基于 Computing Task 的信息进行路由、负载均衡和性能监测。
- [[ComputingControlFunction]] — 通过性能事件订阅间接感知 Computing Task 的运行状态。
- [[NetworkAgent]] — 发起包含 Computing Task 需求的计算服务请求的代理实体。
- [[3GPP]] — 制定 Computing Task 相关标准的技术组织。

## Open Questions
- computing task ID 的分配机制（由 UE 分配、由 Network Agent 分配还是由 CCF/CSPF 分配）在 S2-2600181 中尚未明确。
- Computing Task 的生命周期管理（如何开始、何时结束、超时策略、状态迁移）需要后续规范补充。
- 当计算任务发生失败或计算站点实例故障时，任务迁移（task migration）到另一实例的机制及其对状态一致性的影响未详细定义。
- MaaS 场景中的 TTFT / TPOT 等指标如何映射到现有的 3GPP QoS 参数集（如 5QI、GBR/MBR）仍需研究。
