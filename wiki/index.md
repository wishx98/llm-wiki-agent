# Wiki Index

## Overview
- [Overview](overview.md) — 全库动态综合

## Sources
- [Overview - A2A Protocol](sources/a2a-protocol-overview.md) — A2A 协议官方技术规范（v1.0.0），涵盖三层架构、11 个核心操作、三种协议绑定及安全模型
- [IG1453 Agent-to-Agent Protocol for Telecoms (A2A-T) v2.0.0](sources/ig1453-agent-to-agent-protocol-for-telecoms-a2at-v2-0-0.md) — TM Forum 发布的电信领域 A2A 扩展协议，定义 Task-T、Event-T、Negotiation-T 三个 Profile，支持 NL / 3GPP Intent / 混合模式
- [S2-260181 New Sol: Solution to support 6G Computing](sources/s2-2600181-new-sol-for-computing.md) — 3GPP SA2#173 华为/海思联合贡献，定义 6G 计算服务控制面架构（CCF/CSPF）、Computing Layer Link 与通信-计算动态协同机制
- [zyj 与 Gemini 关于 NVIDIA Groq 3 LPX 的技术讨论](sources/zyj-gemini-groq-3-lpx.md) — 围绕 Groq 3 LPX 的问答对话，涵盖异构推理、Prefill/Decoding 差异、延迟-吞吐权衡、Agentic AI 业务档位与实时 VLM 部署建议

## Entities
- [The Linux Foundation](entities/TheLinuxFoundation.md) — A2A 协议的发布组织，非营利性技术标准联盟
- [TM Forum](entities/TMForum.md) — 电信管理论坛，A2A-T 协议与 AN 框架的发布组织
- [3GPP](entities/3GPP.md) — 第三代合作伙伴计划，移动通信标准制定组织，TS 28.312 意图接口的制定者
- [Huawei](entities/Huawei.md) — 全球 ICT 基础设施与智能终端提供商，A2A-T 规范的主要编辑与作者单位
- [CMCC](entities/CMCC.md) — 中国移动通信集团公司，A2A-T 规范作者单位
- [Orange](entities/Orange.md) — 法国跨国电信运营商，A2A-T 关键贡献者单位
- [Telefonica](entities/Telefonica.md) — 西班牙跨国电信运营商，A2A-T 关键贡献者单位
- [Vodafone](entities/Vodafone.md) — 英国跨国电信运营商，A2A-T 关键贡献者单位
- [HiSilicon](entities/HiSilicon.md) — 华为旗下半导体设计公司，S2-2600181 联合提交单位
- [NVIDIA](entities/NVIDIA.md) — 全球领先 GPU 与 AI 基础设施公司，Vera Rubin 平台与 Groq 3 LPX 的发布方
- [Groq](entities/Groq.md) — LPU（Language Processing Unit）架构开创者，Groq 3 LPX 的技术合作方
- [Gemini](entities/Gemini.md) — Google DeepMind 的多模态大语言模型产品

## Concepts
- [Agent2Agent Protocol](concepts/Agent2AgentProtocol.md) — 异构 AI Agent 间通信与协作的开放标准
- [Agent Card](concepts/AgentCard.md) — A2A Agent 的自描述能力发现机制
- [A2A Task](concepts/A2ATask.md) — A2A 的核心工作单元与生命周期状态机
- [A2A Message](concepts/A2AMessage.md) — A2A 的通信消息、Part 与 Artifact 模型
- [A2A Streaming](concepts/A2AStreaming.md) — A2A 的流式实时更新机制
- [A2A Push Notifications](concepts/A2APushNotifications.md) — A2A 的异步 WebHook 推送通知机制
- [A2A Protocol Bindings](concepts/A2AProtocolBindings.md) — JSON-RPC、gRPC、HTTP+JSON/REST 绑定及自定义绑定框架
- [Model Context Protocol](concepts/ModelContextProtocol.md) — AI Agent 与工具/资源连接的标准化协议，与 A2A 互补
- [A2A-T](concepts/A2A-T.md) — 面向电信运营场景的 A2A 扩展协议框架
- [Task-T](concepts/Task-T.md) — A2A-T 的电信任务扩展 Profile，支持 NL / 3GPP Intent / 混合模式
- [Event-T](concepts/Event-T.md) — A2A-T 的网络事件订阅与通知扩展 Profile
- [Negotiation-T](concepts/Negotiation-T.md) — A2A-T 的任务级多轮协商扩展 Profile
- [Autonomous Networks L4](concepts/AutonomousNetworksL4.md) — 自主网络四级，A2A-T 设计的目标场景与成熟度等级
- [6G Computing](concepts/6GComputing.md) — 3GPP 6G 核心网计算服务支持架构，涵盖 SaaS/IaaS/PaaS/MaaS 四类资源
- [Computing Control Function](concepts/ComputingControlFunction.md) — 6G 计算架构中的控制面网元 CCF，负责计算资源发现、授权与 CSPF 选择
- [Computing Service Plane Function](concepts/ComputingServicePlaneFunction.md) — 6G 计算站点在核心网中的前端代理网元 CSPF
- [Computing Layer Link](concepts/ComputingLayerLink.md) — UE 与 CSPF 之间的计算层逻辑链路，用于传输计算任务级带内信息
- [Network Agent](concepts/NetworkAgent.md) — 负责解释计算请求并编排 PDU Session 与计算流程的代理实体
- [Computing Task](concepts/ComputingTask.md) — 6G 计算服务执行的基本单元，在 Computing Layer 中以 task ID 标识
- [Groq 3 LPX](concepts/Groq3LPX.md) — NVIDIA 针对 Vera Rubin 平台的低延迟 LPU 推理加速器
- [Heterogeneous Inference](concepts/HeterogeneousInference.md) — GPU 与 LPU 分工协作的异构推理架构
- [LLM Inference Phases](concepts/LLMInferencePhases.md) — Prefill 与 Decoding 两阶段的计算模式与瓶颈差异
- [Attention-FFN Disaggregation](concepts/AttentionFFNDisaggregation.md) — 将 Attention 与 FFN 拆解到不同硬件执行的离散化服务
- [Deterministic Execution](concepts/DeterministicExecution.md) — 编译器预先编排的确定性调度策略，消除 Jitter
- [SRAM-First Architecture](concepts/SRAMFirstArchitecture.md) — 将模型权重常驻片上 SRAM 以降低访存延迟的架构理念
- [Agentic AI](concepts/AgenticAI.md) — 能够自主推理、协作与闭环决策的智能体 AI
- [LLM Inference Tradeoffs](concepts/LLMInferenceTradeoffs.md) — 单用户 TPS 与系统 TPS per MW 之间的 Pareto 权衡
- [Speculative Decoding](concepts/SpeculativeDecoding.md) — 用小模型草稿+大模型验证的解码加速技术
- [Vision Language Model](concepts/VisionLanguageModel.md) — 能够同时理解视觉与文本输入的多模态大模型
- [Memory Wall](concepts/MemoryWall.md) — 处理器算力增长速度远超内存带宽导致的访存瓶颈

## Syntheses
- [A2A Agent 交互示例](syntheses/a2a-agent-interaction-example.md) — 包含 Agent Card 示例、发现流程与任务交互的 Mermaid 时序图
