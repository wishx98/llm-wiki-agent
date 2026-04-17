---
title: "Computing Service Plane Function"
type: concept
tags: [3GPP, 6G, computing, NF, CSPF, SA2]
sources: [s2-2600181-new-sol-for-computing]
last_updated: 2026-04-16
---

## What It Is
Computing Service Plane Function（CSPF）是 3GPP 6G 计算架构中新引入的网络功能，作为计算站点（Computing Site）在核心网中的前端代理。CSPF 对内连接各类计算资源，对外代表计算站点与 UE、CCF、6G UP 进行交互，承担注册上报、计算层协调、动态 QoS 映射和性能监测等职责。

## Why It Matters
- 6G 计算资源可能分布在核心网内部（CN）或外部数据网络（DN）中，且由不同厂商、不同技术栈构建。CSPF 为后端的异构计算资源提供了统一的 3GPP 标准化接口。
- 通过 CSPF 代理，3GPP 无需对计算站点内部进行标准化，即可实现计算服务的发现、选择、会话建立和运行时监控，保护了运营商和云服务提供商的部署灵活性。
- CSPF 是通信与计算动态协同的关键节点：它既能解析来自 UE 的 Computing Layer 带内信息，又能将计算侧产生的动态 QoS 需求映射到 GTP-U 头部，进而影响 RAN 调度。

## Key Fields / Mechanisms
- **向 CCF 注册**：CSPF 代表计算站点向 CCF 发送注册请求，携带 CSPF Profile，包括：
  - CSPF ID
  - 支持的计算资源类型（SaaS / IaaS / PaaS / MaaS）
  - 资源能力（如 xPU 数量、应用描述、Model ID、编码/解码/渲染能力等）
  - CSPF 地址（FQDN、IP、端口、协议 ID）
- **Computing Layer 协调**：与 UE 建立并维护 Computing Layer Link，解析计算任务级带内信息（computing task ID、任务类型、优先级、时延监测信息、TTFT/TPOT 等），用于将计算任务路由到合适的计算站点实例或影响计算站点内部调度。
- **下行 QoS 需求下发**：在 DL 方向上，CSPF 基于计算时延和任务发送时间生成动态 QoS 需求，将其标记在发往 6G UP 的 GTP-U 头部；6G UP 再转换为动态 QoS 参数转发给 6G RAN。
- **性能监测与事件上报**：监测正在进行的计算任务性能（计算时延、CSPF 负载、任务失败等），并按 CCF 配置的事件规则（事件触发或周期性）向 CCF 上报。
- **GTP-U 隧道管理**：与 PDU Session 的 Anchor UP 建立 GTP-U 隧道，实现用户面流量的互通。
- **部署选项**：
  - **Option 1**：CSPF 与 6G UP 共址部署；
  - **Option 2/3**：CSPF 部署在 6G UP 之后（N6 侧），计算站点可位于 CSPF 内部或外部 DN 中。

## Differences / Boundaries
- **CSPF vs UPF**：CSPF 不是数据面的通用转发设备，而是计算服务特有的代理功能。在 Option 1 中可与 6G UP 共址，但逻辑功能上独立于 PDU Session 的通用锚点转发。
- **CSPF vs Computing Site**：CSPF 是 3GPP 标准化的网元，Computing Site 则是提供实际计算服务的物理或虚拟资源池（如 GPU 集群、AI 模型推理服务、云游戏服务器），3GPP 不对其内部标准化。
- **CSPF vs CCF**：CSPF 是被管理的对象（向 CCF 注册、接受 CCF 的选择和配置），而 CCF 是控制面管理中心。

## Examples / Scenarios
- **云游戏 SaaS 场景**：CSPF 代表后端的云游戏服务器集群向 CCF 注册，声明支持 "SaaS-云游戏" 及并发会话能力；当 UE 发起游戏请求时，CCF 选择该 CSPF，CSPF 与 UE 建立 Computing Layer Link，接收游戏操作流并在负载高时通过 GTP-U 头部请求 RAN 优先调度下行渲染帧。
- **MaaS 推理场景**：CSPF 管理多个大模型推理实例；收到 UE 的 computing task 后，根据 task ID 和负载情况将请求路由到最空闲的实例；若推理时延增加，CSPF 在 DL 数据包中标记更高的时延预算需求，触发 RAN 的优先调度。
- **IaaS 资源租赁**：CSPF 向 CCF 注册可用的 GPU 数量和型号；CCF 根据用户请求选择具备 5 块特定 GPU 的 CSPF；PDU Session 建立后，CSPF 通过 Computing Layer Link 将虚拟机/容器访问信息传递给 UE。

## Connections
- [[6GComputing]] — CSPF 是 6G 计算架构中连接计算资源与 3GPP 网络的关键网元。
- [[ComputingControlFunction]] — 管理、选择和配置 CSPF 的控制面网元。
- [[ComputingLayerLink]] — CSPF 与 UE 之间的计算层逻辑链路。
- [[ComputingTask]] — CSPF 在 Computing Layer 中识别、路由和监测的执行单元。
- [[NetworkAgent]] — 通过 CCF 间接与 CSPF 建立计算服务的请求方代理。
- [[3GPP]] — CSPF 所属的 3GPP 标准组织。

## Open Questions
- CSPF 与 Computing Site 之间的接口协议（当 CS 位于 DN 中时）不在 3GPP 标准化范围内，可能由运营商与云服务商之间的 SLA 或私有协议定义。
- CSPF 内部的路由/负载均衡策略与 CCF 的选择策略如何协同以避免冲突，规范未详细定义。
- 当 CSPF 与 6G UP 共址时，GTP-U 隧道和 Computing Layer Link 的精确协议分层与头部封装细节有待 KI#4 进一步明确。
