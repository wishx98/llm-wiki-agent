## [2026-04-17] ingest | zyj 与 Gemini 关于 NVIDIA Groq 3 LPX 的技术讨论

- 来源：`raw/clippings/zyj&‎Gemini提问2.md`（注：`zyj&‎Gemini提问1.md` 为其早期截断版本，内容已包含于完整版本中）
- 操作：摄入关于 NVIDIA Groq 3 LPX 的问答对话，建立 LLM 推理架构与延迟-吞吐权衡知识簇
- 新增页面：
  - `wiki/sources/zyj-gemini-groq-3-lpx.md`
  - `wiki/entities/NVIDIA.md`
  - `wiki/entities/Groq.md`
  - `wiki/entities/Gemini.md`
  - `wiki/concepts/Groq3LPX.md`
  - `wiki/concepts/HeterogeneousInference.md`
  - `wiki/concepts/LLMInferencePhases.md`
  - `wiki/concepts/AttentionFFNDisaggregation.md`
  - `wiki/concepts/DeterministicExecution.md`
  - `wiki/concepts/SRAMFirstArchitecture.md`
  - `wiki/concepts/AgenticAI.md`
  - `wiki/concepts/LLMInferenceTradeoffs.md`
  - `wiki/concepts/SpeculativeDecoding.md`
  - `wiki/concepts/VisionLanguageModel.md`
  - `wiki/concepts/MemoryWall.md`
- 更新页面：`wiki/index.md`、`wiki/overview.md`
- 变更摘要：新增第四大知识簇——LLM 推理硬件与性能优化。涵盖 Prefill/Decoding 阶段差异、Batch Size 与 TPS per MW 的 Pareto 权衡、异构推理（AFD）、SRAM-First 与确定性执行等技术概念，以及 Agentic AI 业务档位与实时 VLM 部署建议。未发现与现有 A2A / A2A-T / 6G Computing 知识簇的矛盾。

## [2026-04-16] ingest | Overview - A2A Protocol

- 来源：`raw/clippings/Overview - A2A Protocol.md`
- 操作：首次摄入 A2A Protocol 官方技术规范
- 新增页面：
  - `wiki/sources/a2a-protocol-overview.md`
  - `wiki/entities/TheLinuxFoundation.md`
  - `wiki/concepts/Agent2AgentProtocol.md`
  - `wiki/concepts/AgentCard.md`
  - `wiki/concepts/A2ATask.md`
  - `wiki/concepts/A2AMessage.md`
  - `wiki/concepts/A2AStreaming.md`
  - `wiki/concepts/A2APushNotifications.md`
  - `wiki/concepts/A2AProtocolBindings.md`
  - `wiki/concepts/ModelContextProtocol.md`
- 更新页面：`wiki/index.md`、`wiki/overview.md`

## [2026-04-16] ingest | IG1453 Agent-to-Agent Protocol for Telecoms (A2A-T) v2.0.0

- 来源：`raw/CN/IG1453_Agent_to_Agent_Protocol_for_Telecoms_A2AT_v2.0.0.pdf`
- 操作：首次摄入 TM Forum A2A-T 电信扩展协议规范
- 新增页面：
  - `wiki/sources/ig1453-agent-to-agent-protocol-for-telecoms-a2at-v2-0-0.md`
  - `wiki/concepts/A2A-T.md`
  - `wiki/concepts/Task-T.md`
  - `wiki/concepts/Event-T.md`
  - `wiki/concepts/Negotiation-T.md`
  - `wiki/concepts/AutonomousNetworksL4.md`
  - `wiki/entities/TMForum.md`
  - `wiki/entities/3GPP.md`
  - `wiki/entities/Huawei.md`
  - `wiki/entities/CMCC.md`
- 更新页面：`wiki/index.md`、`wiki/overview.md`
- 变更摘要：在原有 A2A Protocol 知识簇基础上，新增 A2A-T 电信扩展协议知识簇，涵盖 Task-T、Event-T、Negotiation-T 三个 Profile 及 AN L4 场景定义。补充了 TM Forum、3GPP、华为、中国移动等实体页。

## [2026-04-16] ingest | [KI#22] New Sol: Solution to support 6G Computing

- 来源：`raw/CN/S2-2600181 New Sol for computing.docx`
- 操作：首次摄入 3GPP SA2#173 6G 计算架构贡献稿
- 新增页面：
  - `wiki/sources/s2-2600181-new-sol-for-computing.md`
  - `wiki/concepts/6GComputing.md`
  - `wiki/concepts/ComputingControlFunction.md`
  - `wiki/concepts/ComputingServicePlaneFunction.md`
  - `wiki/concepts/ComputingLayerLink.md`
  - `wiki/concepts/NetworkAgent.md`
  - `wiki/concepts/ComputingTask.md`
  - `wiki/entities/HiSilicon.md`
- 更新页面：`wiki/index.md`、`wiki/overview.md`、`wiki/entities/Huawei.md`
- 变更摘要：新增第三大知识簇——3GPP 6G Computing 架构（FS_6G_ARC / Rel-20 / KI#22）。涵盖 CCF、CSPF、Computing Layer Link、Network Agent 等核心网元与机制，定义了 SaaS/IaaS/PaaS/MaaS 四种计算资源类型及通信-计算动态协同流程。未发现与现有 A2A-T 内容的直接矛盾，两者分属网络层与运营管理层。
