---
title: "6G Computing"
type: concept
tags: [3GPP, 6G, computing, SA2, Rel-20, FS_6G_ARC]
sources: [s2-2600181-new-sol-for-computing]
last_updated: 2026-04-16
---

## What It Is
6G Computing 是 3GPP SA2 在 FS_6G_ARC（6G Architecture Study）/ Rel-20 工作项目中提出的核心研究方向之一，目标是在 6G 核心网中原生支持计算服务（computing service），实现通信与计算的端到端协同。与 5G 边缘计算（MEC）主要强调应用本地分流不同，6G Computing 更强调将多样化的计算资源（SaaS、IaaS、PaaS、MaaS）统一纳入 3GPP 控制面管理，并通过用户面增强实现实时的通信 QoS 与计算 QoS 动态协调。

## Why It Matters
- 6G 时代的新型业务（如 XR、全息通信、生成式 AI 终端、自动驾驶）对算力需求急剧增长，UE 自身算力难以满足复杂任务的实时性要求。
- 若让 UE 直接面对 IT 域多样化的资源发现协议（CoAP、JUICE、NACOS、Consul 等），对终端实现和网络安全均不高效；通过 3GPP 核心网提供统一的计算服务请求入口，可显著简化终端实现并增强运营商对计算资源的调度能力。
- 将计算任务的时延、负载等实时信息通过用户面传回网络侧，可使 RAN 调度器同时感知通信状态与计算状态，实现真正的通信-计算协同优化。

## Key Fields / Mechanisms
- **四种计算资源类型**：
  - **SaaS**（Software as a Service）：部署在服务/应用层的资源，如游戏、渲染服务。
  - **IaaS**（Infrastructure as a Service）：基础设施层裸资源，如 xPU（GPU、NPU 等），可按数量消费（如 5 GPUs）。
  - **PaaS**（Platform as a Service）：提供开发平台，如数据库、GitLab，供消费者开发并运行自有任务或模型。
  - **MaaS**（AI model as a Service）：提供 AI 模型平台及潜在模型，如大语言模型服务。
- **两类使用场景**：
  1. UE 根据 AF 或自身需求直接调用计算服务 API；
  2. AS 为到 UE 的下行流量调用计算服务（如 XR 渲染）。
- **控制面统一入口**：UE/AF 通过控制面向 [[ComputingControlFunction|CCF]] 发起计算服务请求，由 CCF 完成授权、CSPF 选择与会话编排。
- **用户面动态协同**：通过增强 GTP-U 头部和 [[ComputingLayerLink|Computing Layer Link]] 实现计算任务信息在网络侧的实时传递，支撑 RAN 的动态调度。
- **灵活部署**：计算站点（Computing Site）可部署在核心网内部并与 CSPF 共址，也可部署在外部 DN 中通过 CSPF 代理接入。

## Differences / Boundaries
- **6G Computing vs 5G MEC**：5G MEC 主要解决应用流量的本地分流与低时延接入问题；6G Computing 则将计算资源本身（IaaS/PaaS/MaaS）作为网络可管理、可调度的服务原语引入控制面与用户面。
- **6G Computing vs A2A-T / AN L4**：A2A-T 聚焦电信运营管理层（OSS/BSS）的多智能体协作；6G Computing 聚焦核心网层（Core Network）的计算卸载与 QoS 协同。两者分属不同层次，但未来可能在 AN L4 的意图编排中调用 6G Computing 的网络能力。
- **Computing Site 的边界**：3GPP 仅对 CSPF 及核心网接口进行标准化，Computing Site 内部的资源管理、虚拟化、容器编排等不属于 3GPP 范围。

## Examples / Scenarios
- **XR 渲染**：UE 发起 XR 应用请求，CCF 选择具备 GPU 渲染能力的 CSPF，建立 PDU Session 和 Computing Layer Link；CSPF 在 DL 数据包 GTP-U 头部标记动态 QoS 需求，RAN 据此优先调度渲染回传流量。
- **大模型推理（MaaS）**：UE 通过 CCF 请求部署在 DN 中的大模型服务，CCF 授权后选择对应的 CSPF；UE 与 CSPF 在 Computing Layer 中标记 TTFT（Time To First Token）和 TPOT（Time Per Output Token）需求，CSPF 根据任务信息将请求路由到负载最低的模型实例。
- **云游戏（SaaS）**：游戏客户端通过核心网计算服务接口请求云端游戏实例，CCF 根据用户签约和 CSPF 负载选择最优游戏服务器前端，并协调 PDU Session 的 QoS 参数以保障交互时延。

## Connections
- [[ComputingControlFunction]] — 6G 计算架构的控制面核心网元 CCF。
- [[ComputingServicePlaneFunction]] — 计算站点在核心网中的前端代理 CSPF。
- [[ComputingLayerLink]] — UE 与 CSPF 之间的计算层逻辑链路。
- [[NetworkAgent]] — 解释计算请求并编排流程的代理实体。
- [[ComputingTask]] — 6G 计算服务执行的基本单元。
- [[3GPP]] — 制定 6G 计算架构标准的技术组织。
- [[A2A-T]] — 电信运营智能体协作协议，与 6G Computing 分属不同层次但可能形成上下层调用关系。

## Open Questions
- PDU Session Establishment/Modification 与计算服务流程的精确交互需要等待 KI#3、KI#4 的结论。
- Network Agent 与 CCF/SCF 的后续交互细节需要与 KI#18 协调。
- UE/RAN/6G UP 之间的动态 QoS 交互需要与 KI#5 协调。
- Computing Layer 头部的精确比特级格式和 GTP-U 增强字段的定义尚未完成。
- MaaS 场景下的 TTFT/TPOT 等指标如何在现有 QoS 框架中精确映射仍需研究。
