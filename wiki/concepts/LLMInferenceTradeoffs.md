---
title: "LLM Inference Tradeoffs"
type: concept
tags: [llm-inference, optimization, hardware]
sources: [zyj-gemini-groq-3-lpx]
last_updated: 2026-04-17
---

## What It Is
**LLM Inference Tradeoffs** 指的是在大语言模型推理系统中，**单用户生成速度（TPS per User）** 与 **系统总体能效（TPS per MW）** 之间的根本性权衡。这种权衡通常以 **Pareto Frontier** 的形式呈现：提升一端必然以牺牲另一端为代价。

## Why It Matters
- 部署 LLM 服务时，运营者需要在“用户体验（快）”和“运营成本（省）”之间做出选择。
- 对于面向人类的聊天应用，20-50 TPS 已足够，可以追求高 Batch Size 来提升 TPS per MW。
- 对于 [[AgenticAI|Agentic AI]]，1000 TPS 的“思维速度”成为刚需，此时系统能效会急剧下降，硬件成本飙升。

## The Core Tradeoff

### TPS per User（单用户每秒 token 数）
- 衡量单个请求的体验流畅度。
- 由 **Step Time（生成单个 token 的总耗时）** 决定：TPS = 1 / Step Time。
- 要提升 TPS per User，必须 **减小 Batch Size**，让硬件快速响应单个请求。

### TPS per MW（每兆瓦总吞吐量）
- 衡量单位电力成本下系统能处理的总 token 数，决定运营经济性。
- 要提升 TPS per MW，必须 **增大 Batch Size**，让单次权重搬运的能耗被更多用户分摊。

### 冲突点
- **Batch Size 增大** → Step Time 变长 → TPS per User 下降。
- **Batch Size 减小** → 算力利用率骤降 → TPS per MW 下降。

## Why Decoding Is the Bottleneck
这种权衡的“能效黑洞”主要来自 **Decoding 阶段**，而非 Prefill 阶段：

- **Prefill**：矩阵-矩阵乘法（GEMM），Prompt 长度提供天然并行度，权重复用率高，能效始终较好。
- **Decoding**：矩阵-向量乘法（GEMV），每轮只处理 1 个 token。为了追求 1000 TPS，Step Time 必须压到 1 毫秒以内，系统被迫在 Batch Size = 1 的状态下高频空转，大量电力消耗在“搬运权重”上，而实际计算极少。

即使在 **大规模并发** 场景下（如 100 个用户同时请求 400 TPS），由于物理 Step Time 的限制（400 TPS 要求 Step Time < 2.5ms），这些请求无法被合并成一个大 Batch，必须“摊开”到大量硬件上，导致 **低密度部署** 和能效稀释。

## The Pareto Frontier
Figure 10（NVIDIA 博客中的图表）揭示的正是这一曲线：
- **左下角（高能效区）**：Batch Size 大，延迟高（20-50 TPS），适合低成本 C 端服务。
- **右上角（高速度区）**：Batch Size 极小，延迟极低（500-1000+ TPS），适合 Agentic AI，但电费成本极高。
- **Groq 3 LPX 的目标**：通过 SRAM-First 和确定性执行，将整个 Pareto Frontier 向右上角推移——在不增加巨额电费的前提下，实现更高的单用户 TPS。

## Business Tier Implications
| TPS 分段 | 优化目标 | 商业模式 |
| --- | --- | --- |
| < 100 | 最大化 TPS per MW | 低成本订阅、广告变现 |
| 100 - 400 | 平衡体验与成本 | 生产力工具订阅（Pro 版） |
| 500 - 1000+ | 最大化 TPS per User | 高端 Agent 服务、实时系统 |

## Connections
- [[LLMInferencePhases]] — 解释了为什么权衡主要来自 Decoding 而非 Prefill
- [[Groq3LPX]] — 试图打破这一权衡的硬件方案
- [[HeterogeneousInference]] — 通过硬件分工来缓解权衡压力的架构策略
- [[AgenticAI]] — 推动权衡向“高 TPS per User”极端移动的需求来源
- [[MemoryWall]] — 造成这一权衡的底层物理瓶颈
