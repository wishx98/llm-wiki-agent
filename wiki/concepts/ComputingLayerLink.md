---
title: "Computing Layer Link"
type: concept
tags: [3GPP, 6G, computing, protocol, user-plane, SA2]
sources: [s2-2600181-new-sol-for-computing]
last_updated: 2026-04-16
---

## What It Is
Computing Layer Link 是 3GPP 6G 计算架构中提出的 UE 与 CSPF（Computing Service Plane Function）之间的逻辑链路，专门用于在计算服务提供过程中传输计算任务级的带内信息（in-band information）。它运行在 Session Layer（PDU Session + GTP-U Tunnel）之上，为通信与计算的动态协同提供用户面数据通道。

## Why It Matters
- 在 6G 计算场景中，网络侧（尤其是 CSPF 和 RAN）需要实时了解每个计算任务的特征和状态，才能做出精准的调度和路由决策。
- 将这些信息嵌入到应用层载荷之外、作为独立的 Computing Layer 头部携带，可以使网络中间节点（如 CSPF、6G UP）在不解析应用层私有协议的情况下获取必要的任务元数据。
- Computing Layer Link 是 Proposal 2（通信 QoS 与计算 QoS 动态协调）和 Proposal 3（计算站点前端）落地的关键用户面机制。

## Key Fields / Mechanisms
- **建立触发**：由 [[ComputingControlFunction|CCF]] 在计算服务授权和 CSPF 选择完成后发起。CCF 向 CSPF 发送计算层所需信息（如 UE 地址、RTT 需求规则），并向 UE 下发所选 CSPF 的地址信息；UE 与 CSPF 据此建立 Computing Layer Link。
- **协议栈位置**：
  - 底层：UE ↔ 6G UP 基于 PDU Session（假设为 IP 类型）；6G UP ↔ CSPF 基于 GTP-U Tunnel，与 PDU Session 1:1 映射。
  - 上层：Computing Layer 位于 Session Layer 之上，承载计算任务相关的带内控制信息。
- **Computing Layer 头部信息**（针对每个 computing task）：
  - **computing task ID**：任务唯一标识，用于同一任务的数据包关联。
  - **computing task type**：任务类型，可对应不同的资源调度策略。
  - **Sequence number / Total number of payload**：任务内载荷分片的序列号与总数。
  - **Priority of the computing task**：任务优先级，用于 CSPF 和计算站点的调度。
  - **Delay monitoring information**：任务首包或每包的发送时间，用于端到端时延测量。
  - **Scheduling Requirement**：
    - 计算任务吞吐量需求；
    - 特定资源类型的专用指标，如 MaaS 的 TTFT（Time To First Token）和 TPOT（Time Per Output Token）。
- **两种使用模式**：
  - **双向模式**：UE 与 CSPF 之间需要直接交换计算任务信息（如 UL 计算请求、DL 计算结果反馈）。
  - **纯 DL 旁路模式**：当计算资源仅用于 DL 流量处理时（如 AS 为 UE 调用 XR 渲染），流量经 6G UP → CSPF → UE，Computing Layer Link 不是必需的。

## Differences / Boundaries
- **Computing Layer vs Session Layer**：Session Layer（PDU Session + GTP-U）提供通用的 IP 连通性和基本的 QoS 管道；Computing Layer 则在 Session Layer 之上增加了计算任务语义，使网络侧能够识别并优化“计算流”。
- **Computing Layer vs Application Layer**：Application Layer 承载具体的计算服务载荷（如 JUICE、NACOS、Consul 等 IT 域协议数据）；Computing Layer 的载荷部分不被 3GPP 规定，但头部是 3GPP 标准化的，用于网络侧调度。
- **Computing Layer Link 不是始终必需**：对于纯 DL 计算流量，可直接通过 6G UP → CSPF 路径转发，无需建立 Computing Layer Link。

## Examples / Scenarios
- **MaaS 大模型推理**：UE 发送一个自然语言查询，在 Computing Layer 头部标记 task ID = 1001、task type = MaaS、TTFT 需求 ≤ 200ms；CSPF 收到后识别该任务，将其路由到延迟最低的推理实例，并在返回结果时通过 GTP-U 头部请求 RAN 优先调度。
- **XR 渲染协同**：UE 在 Computing Layer 中标记每帧渲染请求的优先级和发送时间戳；CSPF 根据历史时延数据选择最优渲染服务器，若检测到计算侧排队时延增加，则主动在 GTP-U 头部提升该流的 QoS 等级。
- **批量 IaaS 计算**：UE 将一个大型计算任务拆分为多个子任务，每个子任务在 Computing Layer 中携带序列号和总数；CSPF 确保同一 task ID 的所有子任务路由到同一计算站点实例（规范假设）。

## Connections
- [[6GComputing]] — Computing Layer Link 是 6G 计算架构中实现通信-计算协同的关键用户面机制。
- [[ComputingControlFunction]] — 负责触发并配置 Computing Layer Link 建立的控制面网元。
- [[ComputingServicePlaneFunction]] — Computing Layer Link 的对端节点，负责解析头部信息并执行调度。
- [[ComputingTask]] — Computing Layer 头部所标识和描述的基本执行单元。
- [[NetworkAgent]] — 在控制面请求计算服务，并间接促成 Computing Layer Link 建立的代理实体。
- [[3GPP]] — 制定 Computing Layer Link 相关标准的组织。

## Open Questions
- Computing Layer 头部的精确比特级格式、字段长度、编码方式尚未在 S2-2600181 中定义，需要后续规范补充。
- Computing Layer 与现有传输层协议（如 TCP、QUIC）的共存方式（是封装在 UDP 载荷中还是作为 IP 选项/扩展头）尚未明确。
- 当 PDU Session 发生切换或漫游时，Computing Layer Link 的状态如何平滑迁移，需要进一步研究。
- 对于纯 DL 模式不建立 Computing Layer Link 的边界条件（哪些应用/流量属于纯 DL）需要更清晰的判定规则。
