---
title: "Speculative Decoding"
type: concept
tags: [llm-inference, optimization, decoding]
sources: [zyj-gemini-groq-3-lpx]
last_updated: 2026-04-17
---

## What It Is
**Speculative Decoding（投机采样）** 是一种通过使用一个小型、快速的“草稿模型”（Draft Model）提前生成候选 token 序列，再由大型、精确的“目标模型”（Target Model）一次性并行验证这些候选的推理加速技术。它可以在不改变输出分布的前提下，提升有效解码速度。

## Why It Matters
- 在 [[AgenticAI|Agentic AI]] 和实时交互场景中，1000+ TPS 的“思维速度”成为目标，但大型目标模型本身的 Decode 速度受限于内存带宽。
- 投机采样利用小模型的高速生成能力“打草稿”，让大模型从“逐 token 生成”转变为“逐块验证”，从而在单位时间内产出更多被接受的 token。
- 在对话来源中，投机采样被列为 1000+ TPS 档位的典型应用技术之一。

## How It Works
1. **草稿生成**：小模型（Draft Model）快速自回归地生成一段候选 token 序列（如 5-10 个 token）。
2. **并行验证**：大模型（Target Model）一次性并行计算这些候选 token 的条件概率。
3. **接受/拒绝**：
   - 从第一个 token 开始逐个比对，如果草稿 token 与大模型分布一致（按一定概率接受），则继续。
   - 一旦遇到不一致的 token，就拒绝该 token 及之后的所有草稿 token，改由大模型重新生成正确的 token。
4. **循环**：用新的正确 token 作为起点，再次进入草稿生成阶段。

## Key Benefits
- **速度提升**：如果草稿模型质量足够高，有效 TPS 可提升 1.5 - 2 倍甚至更多。
- **输出质量不变**：由于每个被接受的 token 都经过大模型验证，最终输出分布与大模型直接生成完全一致。
- **低延迟场景价值高**：在需要极速响应的 Agent 系统中，投机采样可以显著缩短用户感知到的“思考时间”。

## Challenges
- **草稿模型选择**：草稿模型必须足够快（参数量小、架构简单），同时又与目标模型保持较高的分布一致性，否则接受率低，加速效果不明显。
- **显存占用**：同时加载草稿模型和目标模型会增加显存需求。
- **序列长度限制**：候选序列越长，验证失败的概率越高，通常存在一个最优的草稿长度（如 4-8 tokens）。

## Deployment Example (from source)
在对话来源推荐的实时 VLM 部署方案中：
- **目标模型**：Qwen2.5-VL-7B
- **草稿模型**：Qwen-1B
- **预期效果**：单用户 TPS 提升 1.5 - 2 倍，适合算力冗余的场景。

## Connections
- [[AgenticAI]] — 投机采样的主要需求驱动场景
- [[Groq3LPX]] — 1000+ TPS 硬件目标与投机采样算法的协同
- [[LLMInferencePhases]] — 投机采样作用于 Decoding 阶段
- [[VisionLanguageModel]] — 实时 VLM 部署中投机采样的应用示例
