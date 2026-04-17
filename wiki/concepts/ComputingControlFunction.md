---
title: "Computing Control Function"
type: concept
tags: [3GPP, 6G, computing, NF, CCF, SA2]
sources: [s2-2600181-new-sol-for-computing]
last_updated: 2026-04-16
---

## What It Is
Computing Control Function（CCF）是 3GPP 6G 计算架构中新引入的控制面网络功能（NF），作为 UE/AF 与计算资源之间的统一控制入口。CCF 负责接收计算服务请求、执行用户授权、发现并选择合适的计算站点前端（CSPF）、建立 Computing Layer Link，并订阅来自 CSPF 的性能事件以支持动态重选。

## Why It Matters
- 在 6G 计算生态中，存在多样化的 IT 域资源发现协议（如 CoAP、JUICE、NACOS、Consul）。若要求 UE 直接支持所有协议，将显著增加终端复杂度和能耗。
- CCF 将复杂的资源发现、能力匹配、位置选择逻辑集中到网络侧，使 UE 只需通过单一、标准化的控制面接口即可获取各类计算服务。
- CCF 还承担了通信与计算协同的关键角色：在选择 CSPF 时不仅考虑计算资源能力，还需兼顾通信 QoS 需求（如时延、带宽），从而为后续的用户面动态协调奠定基础。

## Key Fields / Mechanisms
- **计算服务请求接收**：接收来自 [[NetworkAgent|Network Agent / Computing Agent]] 的计算服务请求，请求中包含所需计算资源类型及规格（如 xPU 数量、AI Model ID 等）。
- **授权管理**：从 UDM 获取用户签约数据，判断该用户是否被允许使用特定计算资源；授权失败时直接拒绝请求。
- **CSPF 注册管理**：接收并存储 CSPF 发来的注册信息（CSPF Profile），包括 CSPF ID、支持的计算资源类型、资源能力、地址（FQDN/IP/端口/协议 ID）等。
- **CSPF 选择**：基于计算服务请求、CSPF 的注册信息、当前网络状态（如 UE 位置、通信 QoS 需求）以及内部逻辑（如性能事件报告、UE 移动性）选择最优 CSPF。
- **Computing Layer Link 建立**：向所选 CSPF 和 UE 下发建立 Computing Layer Link 所需的信息（如 UE 地址、CSPF 地址、RTT 需求等规则）。
- **用户面隧道管理**：通过 computing control request 将 PDU Session 的用户面信息（GTP-U Tunnel 信息）发送给 CSPF，并协调 6G UP 与 CSPF 之间的隧道建立。
- **性能事件订阅**：在 CSPF 中配置性能事件（计算时延、CSPF 负载、计算任务失败等），事件可配置为事件触发或周期性上报；事件触发时可设定阈值和最小上报间隔。

## Differences / Boundaries
- **CCF vs SMF / SCF**：CCF 不替代 6G 的会话管理功能（由 SCF 负责 PDU Session 的建立与修改），而是与 SCF 协同工作。CCF 决定需要哪个 CSPF，SCF 负责将 CSPF 信息映射到 PDU Session 和 UPF 配置中。
- **CCF vs MEC Orchestrator**：传统 MEC Orchestrator 主要管理边缘应用的生命周期和流量规则；CCF 则将计算资源本身（IaaS/PaaS/MaaS）作为网络可调度原语，并深度参与通信 QoS 与计算 QoS 的联合决策。
- **CCF 的边界**：CCF 不直接处理计算任务的执行或应用层协议解析；这些由后端的 Computing Site 负责，CCF 仅通过 CSPF 进行代理管理。

## Examples / Scenarios
- **XR 渲染场景**：Computing Agent 向 CCF 请求 "XR 渲染服务"，CCF 从 UDM 确认用户签约允许使用 GPU 资源；随后 CCF 查询已注册的 CSPF，选择具备足够 GPU 能力且距 UE 最近的 CSPF，回复 Computing Agent 并触发 PDU Session 修改流程。
- **MaaS 负载均衡**：CSPF 上报 GPU 利用率超过阈值事件，CCF 收到后触发重新评估，可能为后续计算任务选择另一个负载较低的 CSPF，或在需要时通知现有 Computing Agent 进行会话更新。
- **移动性事件响应**：当 UE 发生跨区移动时，CCF 基于内部逻辑判断是否需要将 CSPF 重选到更靠近新位置的实例，从而保持低时延的计算服务体验。

## Connections
- [[6GComputing]] — CCF 是 6G 计算架构的核心控制面网元。
- [[ComputingServicePlaneFunction]] — CCF 发现、选择并管理的对象。
- [[ComputingLayerLink]] — 由 CCF 发起建立的 UE-CSPF 计算层链路。
- [[NetworkAgent]] — 向 CCF 发起计算服务请求的代理实体。
- [[ComputingTask]] — CCF 通过 CSPF 间接感知的计算服务执行单元。
- [[3GPP]] — CCF 所属的 3GPP 标准组织。

## Open Questions
- CCF 与 SCF 的接口细节（如何传递 CSPF 信息、如何协同选择 6G UP）需要与 KI#4 协调。
- CCF 与 Network Agent 的后续交互模式（是否需要多轮协商、如何支持异步通知）需要与 KI#18 协调。
- CCF 内部的选择算法（计算资源能力 vs 通信 QoS 的联合优化权重）在规范中仅作功能性描述，具体策略由实现决定。
