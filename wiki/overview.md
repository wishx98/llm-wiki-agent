# Wiki Overview

本 Wiki 目前包含四大知识簇：通用 [[Agent2AgentProtocol|A2A Protocol]] 协议规范、电信运营场景下的 [[A2A-T]] 扩展框架、由 3GPP SA2 正在研究的 [[6GComputing|6G 计算服务架构]]（FS_6G_ARC / Rel-20），以及由 [[NVIDIA]] Groq 3 LPX 引发的 [[LLMInferenceTradeoffs|LLM 推理架构与延迟-吞吐权衡]]。前两者聚焦智能体之间的协作协议，第三者聚焦 3GPP 核心网如何原生支持计算卸载，第四者聚焦支撑 Agentic AI 的底层推理硬件与性能优化原理。

## 当前知识簇

### A2A Protocol 规范体系
A2A 是一个面向企业级场景的开放标准，旨在让使用不同框架、语言或厂商构建的 AI Agent 能够安全地发现彼此、协商交互模式、管理协作任务并交换信息，而无需共享内部状态、记忆或工具实现。

该规范的核心知识体系包括：

1. **协议架构**：采用三层架构——Canonical Data Model（以 `spec/a2a.proto` 为唯一权威定义）、Abstract Operations（11 个与绑定无关的核心操作）、Protocol Bindings（JSON-RPC、gRPC、HTTP+JSON/REST 及自定义绑定框架）。

2. **核心原语**：
   - [[A2ATask|Task]]：有状态的工作单元，具有完整生命周期状态机（`submitted` → `working` → 终态/中断态）。
   - [[A2AMessage|Message + Part]]：模态无关的通信单元，支持文本、文件（base64/URL）、结构化数据。
   - [[A2AMessage|Artifact]]：与 Message 分离的任务正式产出。
   - [[AgentCard|Agent Card]]：通过 Well-Known URI 发布的自描述 JSON 文档，支持 JWS 数字签名，用于能力发现和协议协商。

3. **任务更新交付机制**：三种互补方式满足不同场景需求：
   - Polling（`GetTask`）：简单、通用。
   - [[A2AStreaming|Streaming]]：基于 SSE 或 gRPC server streaming 的实时更新，低延迟。
   - [[A2APushNotifications|Push Notifications]]：基于 WebHook 的异步通知，适合长时任务和事件驱动架构。

4. **安全模型**：将 Agent 视为标准企业应用，依赖 TLS、标准 Web 认证授权实践，支持 API Key、HTTP Auth、OAuth2（含 Authorization Code / Client Credentials / Device Code）、OpenID Connect 和 mTLS。任务内授权通过 `TASK_STATE_AUTH_REQUIRED` 状态实现。

5. **与 MCP 的关系**：A2A 与 MCP（Model Context Protocol）是互补协议——MCP 解决 Agent 与工具/资源的连接问题，A2A 解决 Agent 之间的对等协作问题。

### 3GPP 6G 计算服务架构（FS_6G_ARC / Rel-20）
该知识簇来自 3GPP SA2 的 FS_6G_ARC 工作项目，聚焦如何在 6G 核心网中引入原生计算支持，实现通信与计算的端到端协同。其核心知识体系包括：

1. **计算服务请求统一入口**：UE 或 AF 不直接面对多样化的 IT 域协议（CoAP、JUICE、NACOS、Consul 等），而是通过控制面向 [[ComputingControlFunction|CCF]] 发起统一的计算服务请求，由 CCF 完成授权、计算站点前端选择与会话编排。

2. **核心网元与角色**：
   - [[ComputingControlFunction|CCF]]：控制面 NF，负责计算资源发现、CSPF 选择、授权、Computing Layer Link 建立与性能事件订阅。
   - [[ComputingServicePlaneFunction|CSPF]]：计算站点在核心网中的前端代理，承担注册、UE 计算层协调、下行 QoS 需求映射与性能监测上报。
   - [[NetworkAgent|Network Agent / Computing Agent]]：解释计算请求并编排 PDU Session 建立/修改及计算相关流程的代理实体。
   - SCF（Session Control Function）：负责 6G 会话管理，在计算服务流程中执行 PDU Session 建立或修改。

3. **通信与计算的动态协同机制**：
   - 在控制面完成 CSPF 选择后，在用户面建立增强的 GTP-U 隧道（6G UP ↔ CSPF）。
   - 通过 [[ComputingLayerLink|Computing Layer Link]] 在 UE 与 CSPF 之间传输计算任务级带内信息（computing task ID、任务类型、优先级、时延监测信息、TTFT/TPOT 等 MaaS 专用指标）。
   - CSPF 将动态 QoS 需求标记在 DL 数据包的 GTP-U 头部，6G UP 转换为动态 QoS 参数后下发给 6G RAN，实现调度层面的实时协同。

4. **四种计算资源类型**：SaaS（应用层服务，如游戏/渲染）、IaaS（基础设施裸资源，如 xPU）、PaaS（开发平台，如数据库/GitLab）、MaaS（AI 模型平台，如大模型服务）。

5. **部署灵活性**：计算站点（Computing Site）可部署在核心网内部并与 CSPF 共址（Option 1/2），也可部署在外部数据网络（DN）中通过 CSPF 代理接入（Option 3）。

### A2A-T 电信扩展协议体系
A2A-T（Agent-to-Agent Protocol for Telecoms）是 TM Forum 在通用 A2A 基础上为 ICT 运营场景定义的扩展框架，核心目标是支撑 [[AutonomousNetworksL4|AN L4]] 的跨层、跨域、跨业务多智能体闭环协作。

该体系的核心知识体系包括：

1. **三个互操作 Profile**：
   - [[Task-T|Telecom Task Extension (Task-T)]]：电信意图的任务描述与执行，支持自然语言结构化提示模板和 3GPP Intent 数据模型（TS 28.312）。
   - [[Event-T|Event Subscription (Event-T)]]：网络事件订阅与通知机制，支撑自下而上的主动模式（Proactive）闭环。
   - [[Negotiation-T|Task Negotiation Extension (Negotiation-T)]]：任务级多轮协商，涵盖目标澄清（Target Negotiation）、可行性确认（Feasibility Negotiation）与动态信息补全（Information Negotiation）。

2. **表达模式**：为兼顾自然语言的灵活性与结构化数据的精确性，A2A-T 定义了三种内容承载模式——纯自然语言（NL）、3GPP 结构化意图数据、NL + 结构化混合模式。

3. **扩展激活机制**：通过 `AgentCard.capabilities.extensions` 声明支持的 Profile，通过 HTTP Header `X-A2A-Extensions` 在请求-响应中激活扩展，扩展内容通过 `Message.metadata` 或 `message.parts` 承载。

4. **兼容性与生态**：A2A-T 向后兼容已部署的 TM Forum TMF921 和 3GPP TS 28.312 意图接口，并与 IG1251C/E 定义的三层 AN 架构对齐。

### LLM 推理架构与延迟-吞吐权衡
该知识簇来自一份关于 [[NVIDIA]] Groq 3 LPX 的技术问答对话，聚焦支撑 [[AgenticAI|Agentic AI]] 的底层推理硬件与优化原理。其核心知识体系包括：

1. **Prefill 与 Decoding 的本质差异**：
   - [[LLMInferencePhases|Prefill]] 是矩阵-矩阵乘法（GEMM），Compute-Bound，Prompt 长度提供天然并行度。
   - [[LLMInferencePhases|Decoding]] 是矩阵-向量乘法（GEMV），Memory-Bound，权重复用率极低，是系统能效的“黑洞”。

2. **延迟-吞吐的 Pareto 权衡**：
   - 提升 [[LLMInferenceTradeoffs|TPS per User]] 必须减小 Batch Size，导致算力利用率骤降，系统 [[LLMInferenceTradeoffs|TPS per MW]] 下降。
   - 即使在大规模并发下，极高的单用户 TPS（如 400+）也会因物理 Step Time 限制而被迫采用低密度硬件部署。

3. **异构推理架构**：
   - [[HeterogeneousInference|异构推理]] 让 GPU（大卡车）负责 Prefill 与 Attention，[[Groq3LPX|LPU（Groq 3 LPX）]]（闪送摩托车）负责 Decode 中的 FFN/MoE。
   - [[AttentionFFNDisaggregation|AFD]] 通过 NVIDIA Dynamo 将两者拆解，通过高速互联交换中间激活值。

4. **LPU 的三大技术创新**：
   - [[SRAMFirstArchitecture|SRAM-First]]：权重常驻片上 SRAM，消除 HBM 搬运延迟。
   - [[DeterministicExecution|确定性执行]]：编译器预先编排调度，消除 Jitter 和尾部延迟。
   - 机架级互联：256 个 LPU 提供 315 PFLOPS、128 GB SRAM、40 PB/s 带宽。

5. **业务档位与应用映射**：
   - <100 TPS：面向人类的“阅读速度”，追求 Batch Size 最大化。
   - 100-400 TPS：生产力工具与推理模型（CoT）。
   - 500-800 TPS：多 Agent 协作。
   - 1000+ TPS：实时系统与 [[SpeculativeDecoding|投机采样]]，需要 LPU 级别的硬件支持。

6. **实时多模态应用**：
   - [[VisionLanguageModel|VLM]] 实时视觉导盲属于 200-400 TPS 档位，具身智能（VLA）属于 500-1000+ TPS 档位。
   - 工程实践包括端侧 YOLO + 云端 VLM 协同、动态分辨率切换、KV Cache 压缩、量化与投机采样。

## 语料覆盖状态
- **规范来源**：
  - [[sources/a2a-protocol-overview|A2A Protocol 官方规范]]（已完整收录）
  - [[sources/ig1453-agent-to-agent-protocol-for-telecoms-a2at-v2-0-0|IG1453 A2A-T v2.0.0]]（已完整收录）
  - [[sources/s2-2600181-new-sol-for-computing|S2-2600181 6G Computing]]（已完整收录）
  - [[sources/zyj-gemini-groq-3-lpx|zyj 与 Gemini 关于 Groq 3 LPX 的技术讨论]]（已完整收录）
- **概念页面**：7 个核心 A2A 概念页 + 5 个 A2A-T 概念页 + 5 个 6G 计算架构概念页 + 11 个 LLM 推理架构概念页已建立
- **实体页面**：8 个电信领域实体页 + 3 个 AI 硬件领域实体页已建立（含 NVIDIA、Groq、Gemini）
- **综合页**：待后续查询沉淀

## 待补充方向
- 随着语料增加，观察 A2A 协议在真实产品中的落地案例和实现差异。
- 补充 MCP 的详细规范，以深化对 "A2A vs MCP" 互补关系的理解。
- 跟踪 A2A 自定义绑定和扩展生态的演化。
- 补充 A2A-T 安全扩展（IG1251E / IG1436）的详细规范。
- 验证 A2A-T 3GPP Intent 模式在实际部署中的解析效率与工程实践。
- 跟踪 3GPP SA2 FS_6G_ARC 中 KI#3、KI#4、KI#5、KI#18 与 KI#22 的协调进展，补充 PDU Session、QoS、Agent 交互的详细规范。
- 观察 6G 计算架构与 A2A-T / AN L4 运营智能体框架之间是否存在协同或映射关系。
- 补充 NVIDIA Groq 3 LPX 的官方技术白皮书或实测基准数据，验证对话中的性能声明（如 35 倍能效提升、1000 TPS 实测值）。
- 跟踪 AFD（Attention-FFN Disaggregation）在真实数据中心中的部署案例与工程挑战。
- 补充 MCP（Model Context Protocol）的详细规范，以深化对 Agent 工具链生态的理解。
- 探索 6G Computing 中的 MaaS（Model as a Service）与 Groq 3 LPX 推理加速之间是否存在网络-算力协同设计空间。
