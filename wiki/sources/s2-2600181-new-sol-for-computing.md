---
title: "[KI#22] New Sol: Solution to support 6G Computing"
type: source
tags: [3GPP, SA2, 6G, computing, Rel-20, FS_6G_ARC]
date: 2026-02-13
source_file: raw/CN/S2-2600181 New Sol for computing.docx
---

## Context & Scope
- 本文档是 3GPP TSG-SA WG2 第 173 次会议（Goa, IN, 2026年2月9–13日）的技术贡献稿，编号 S2-2600181，由华为与海思联合提交。
- 文档针对 FS_6G_ARC / Rel-20 工作项目中的 Key Issue #22（6G computing support），提出一套支持 6G 计算服务的架构与流程方案。
- 文档状态：供会议批准（Approval）。

## Structure Map
- **Discussion** — 问题背景、两种计算服务提供场景、四种计算资源类型、三项核心提案
- **6 Solutions / 6.22 Solutions to KI#22** — 方案映射表、高层原则
- **6.22.Y.1 Description** — 定义、总体描述、计算架构（含各网元功能定义）
- **6.22.Y.2 Procedures** — 计算服务提供的完整流程、资源注册、授权、计算层链路建立、通信与计算动态协同
- **6.22.Y.3 Protocol stacks** — UE、6G RAN、6G UPF、CSPF 之间的协议栈，提出 Session Layer 与 Computing Layer 两层
- **6.22.Y.4 Services, Entities and Interfaces** — 网元与接口的功能汇总

## Summary
本贡献提出在 3GPP 6G 核心网中引入计算支持架构，核心思想是：UE 或 AF 通过控制面向计算资源控制器（CCF）发起计算服务请求，由 CCF 选择合适的计算站点前端（CSPF），并建立 UE 与 CSPF 之间的 Computing Layer Link；同时，在用户面通过增强 GTP-U 头部实现通信 QoS 与计算 QoS 的实时动态协同。方案定义了四种计算资源类型（SaaS、IaaS、PaaS、MaaS），引入了 CCF、CSPF、Network Agent、SCF、6G UP 等新网元或增强网元，并给出了详细的注册、授权、会话建立、动态协调流程。

## Section Notes
### Discussion
- 计算服务提供的两类场景：
  1. UE 根据 AF 或自身需求直接调用计算服务 API；
  2. AS 为到 UE 的下行流量（如 XR 渲染）调用计算服务 API。
- 四种计算资源类型：
  - SaaS（Software as a Service）：应用/服务层，如游戏、渲染；
  - IaaS（Infrastructure as a Service）：基础设施层，如 xPU（GPU 等）裸资源；
  - PaaS（Platform as a Service）：开发平台，如数据库、GitLab；
  - MaaS（AI model as a Service）：AI 模型平台，如 ChatGPT 类服务。
- **Proposal 1**：UE/AF 通过控制面向 CCF（Computing Control Function）请求计算服务。
- **Proposal 2**：在用户面（on-path）通过 GTP-U 头部实现端到端 QoS 需求的实时 QoS 参数协商，用于调度。
- **Proposal 3**：为计算站点引入统一前端（front end of computing site），即 CSPF（Computing Service Plane Function）。

### 6.22.Y.1 Description — Definition & Architecture
- **Computing resource type**：定义了 SaaS、IaaS、PaaS、MaaS 四类资源。
- **Computing task**：在特定计算资源类型中执行计算服务的一个请求或进程单元。
- **新引入网元**：
  - **CCF**：负责发现内部/外部计算站点、授权、控制 UE 与 CSPF 之间的计算层。
  - **Network Agent / Computing Agent**：解释计算请求，生成资源与 QoS 需求，编排 PDU 会话建立/修改或计算相关流程。
  - **CSPF**：代表计算站点处理 UE 与核心网之间的端到端计算层，负责与通信的协调。
  - **CS（Computing Site）**：提供各类计算服务，3GPP 不对其内部标准化；可部署在 CSPF 内部（Option 1/2）或 DN 中通过 CSPF 管理（Option 3）。

### 6.22.Y.2 Procedures
#### Computing service provision
1. Network Agent（Computing Agent）向 CCF 发送计算服务请求（含所需资源，如 xPU 数量、AI Model 等）。
2. CCF 从 UDM 获取签约数据并进行授权。
3. 授权失败则直接拒绝。
4. CCF 基于请求或内部逻辑（如移动性事件、性能事件报告）选择 CSPF，并确定通信 QoS 需求，回复 Computing Agent。
5. Computing Agent 触发 PDU Session 建立或修改；SCF 将选定的 CSPF 信息（GTP-U Tunnel 信息）下发给 6G UP。若 CSPF 与 6G UP 共址，则直接选择该 UP。
6. CCF 通过 computing control request 将 PDU Session 的用户面信息发给 CSPF，CSPF 与 PDU Session 的 Anchor UP 建立 GTP-U 隧道。
7. CCF 按需建立 Computing Layer Link，并向 Network Agent 返回计算服务响应。
8. Computing Layer Link 建立后，可进行通信与计算的动态协调。
9. CCF 在 CSPF 中配置性能事件（如计算时延、CSPF 负载、计算任务失败），CSPF 按事件触发或周期性上报；该步骤可能重新触发步骤 4。

#### Computing resource registration
1. CSPF 向 CCF 发送注册请求，携带 CSPF Profile（CSPF ID、支持的计算资源类型及能力、CSPF 地址等）。
2. CCF 存储 CSPF Profile。
3. CCF 向 CSPF 返回 Ack。

#### Computing service authorization
0. CCF 收到授权触发。
1. CCF 从 UDM 获取签约数据，判断用户是否允许使用特定计算资源。
2. CCF 决定是否授权计算服务；成功后进入 CSPF 选择阶段。

#### Computing Layer Link Establishment
0. CCF 收到建立 Computing Layer Link 的触发（来自消费者或内部逻辑）。
1. CCF 通过 computing control request 向 CSPF 发送计算层所需信息（如 UE 地址、RTT 需求等规则）。
2. CCF 向 UE 发送所选 CSPF 的地址信息，UE 与 CSPF 建立计算层链路。
3. CSPF 向 CCF 上报链路建立结果。

#### Dynamic coordination between communication and computing
1. **动态计算服务调整（UL）**：UE 在 Computing Layer 中对上行数据包标记 computing task ID、首包发送时间等信息；CSPF 基于 CCF 配置（如 RTT 需求）将该任务路由到合适的计算站点实例，或影响计算站点的调度。
2. **动态 DL 时延调整（DL）**：CSPF 基于计算时延和任务发送时间生成动态 QoS 需求，标记在 DL 数据包的 GTP-U 头部；6G UP 将其转换为动态 QoS 参数并通过 GTP-U 头部转发给 6G RAN，用于下行调度。

### 6.22.Y.3 Protocol stacks
- **Session Layer**：UE 到 6G UP 基于 PDU Session（假设为 IP 类型），6G UP 到 CSPF 基于 GTP-U Tunnel，与 PDU Session 1:1 映射；GTP-U 被增强以携带动态 QoS 调整数据。
- **Computing Layer**：UE 与 CSPF 之间的协调层，头部携带计算任务级带内信息（in-band），包括：
  - computing task ID
  - computing task type
  - payload 序列号/总数
  - 任务优先级
  - 时延监测信息（发送时间）
  - 调度需求（吞吐量、TTFT、TPOT 等 MaaS 专用指标）
- Computing Layer 的载荷（应用层）不在本文档中规定，可复用 IT 领域现有协议（如 JUICE、NACOS、Consul）。

### 6.22.Y.4 Services, Entities and Interfaces
- 重复汇总了 Network Agent、CCF、CSPF、SCF、6G UP、6G RAN、Computing Site 的功能与部署选项。

## Key Mechanisms / Protocol Primitives
- **CCF（Computing Control Function）**：控制面 NF，负责计算资源发现、CSPF 选择、授权、Computing Layer Link 建立、性能事件订阅。
- **CSPF（Computing Service Plane Function）**：计算站点在核心网中的前端代理，负责注册、与 UE 的 Computing Layer 协调、下行 QoS 需求下发、性能监测与上报。
- **Network Agent / Computing Agent**：解释计算请求并编排 6G PDU Session 与计算相关流程的智能代理。
- **Computing Layer Link**：UE 与 CSPF 之间的逻辑链路，用于传输计算任务级带内信息，支撑动态负载均衡与调度。
- **Computing task**：计算服务执行的基本单元，在 Computing Layer 中以 task ID 标识。
- **GTP-U 增强**：用于在 DL 数据包头部携带动态 QoS 需求，实现通信与计算的实时协同。
- **SCF（Session Control Function）**：负责 6G 会话管理，在计算服务提供流程中执行 PDU Session 建立/修改。

## Key Claims
- 由 UE/AF 通过控制面统一向 CCF 请求计算服务，比让 UE 直接支持多种 IT 域协议（CoAP、JUICE、NACOS、Consul 等）更高效、更可扩展。
- 将计算任务信息通过用户面的 Computing Layer 和增强 GTP-U 头部传递，可实现通信 QoS 与计算 QoS 的动态协调。
- 为计算站点引入 CSPF 作为统一前端，可兼容部署在 CN 内部或 DN 外部的计算资源。

## Key Quotes
> "It is not sufficient and efficient for the 3GPP UE and 3GPP Core Network to support multiple protocols. But it is beneficial to have a unified request mechanism from UE/AF to the Core Network for the computing service in a similar way."
> — 统一控制面请求机制的核心论据。

> "The potential benefits to support computing service by 3GPP Core Network is to have dynamic coordination between communication QoS and computing QoS."
> — 3GPP 核心网支持计算服务的主要价值主张。

## Connections
- [[Huawei]] — 本文档的提交单位之一。
- [[HiSilicon]] — 本文档的联合提交单位（华为半导体子公司）。
- [[3GPP]] — 本文档所属的移动通信标准组织。
- [[6GComputing]] — 本文档的核心主题：6G 计算服务支持架构。
- [[ComputingControlFunction]] — 本文档新引入的关键控制面网元 CCF。
- [[ComputingServicePlaneFunction]] — 本文档新引入的计算站点前端网元 CSPF。
- [[ComputingLayerLink]] — 本文档提出的 UE-CSPF 计算层链路机制。
- [[NetworkAgent]] — 负责解释计算请求并编排流程的代理实体。
- [[ComputingTask]] — 计算服务执行的基本单元定义。

## Open Questions / Ambiguities
- PDU Session Establishment/Modification 的具体细节需要与 KI#3、KI#4 协调。
- Network Agent 与 NFs（CCF、SCF）的后续交互细节需要与 KI#18 协调。
- UE、RAN、6G UP 之间的动态 QoS 交互需要与 KI#5 的解决方案协调。
- Computing Layer 头部的精确比特级定义尚未给出，仅列出了需携带的信息字段。
- GTP-U 增强的具体格式（用于动态 QoS）有待进一步规范。
- 当计算资源仅用于 DL 流量时，Computing Layer Link 不是必需的，但这一简化路径的边界条件需进一步明确。

## Contradictions
- 无与现有 wiki 内容的直接矛盾。本文档聚焦 3GPP 核心网层计算架构（FS_6G_ARC），而现有 wiki 主要覆盖 TM Forum 的 A2A-T 电信管理代理协作协议。两者属于 6G 生态系统的不同层次：A2A-T 偏向运营管理层（OSS/BSS）的多智能体协作，本文档偏向网络层（Core Network）的计算卸载与 QoS 协同。
