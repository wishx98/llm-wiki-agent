---
title: "Attention-FFN Disaggregation"
type: concept
tags: [llm-inference, architecture, optimization]
sources: [zyj-gemini-groq-3-lpx]
last_updated: 2026-04-17
---

## What It Is
**Attention-FFN Disaggregation（AFD，注意力-前馈网络离散化服务）** 是一种将 Transformer 解码层中的 **Attention 计算** 与 **FFN（Feed-Forward Network）/ MoE 计算** 拆解到不同硬件上执行的推理优化技术。它通过高速互联交换中间激活值，使每种硬件都能运行自己最擅长的部分。

## Why It Matters
- 在 LLM Decoding 阶段，Attention 和 FFN 的硬件需求不同：
  - **Attention**：随上下文增长，KV Cache 占用巨大，需要大容量高带宽内存（HBM）。
  - **FFN/MoE**：对延迟极度敏感，需要极高的片上 SRAM 带宽和确定性调度。
- AFD 让 GPU 和 LPU 各自发挥所长，是 [[HeterogeneousInference|异构推理]] 的核心软件编排机制。

## How It Works
1. **任务拆解**：在每一层 Decode 中，系统先将输入激活值交给 GPU 计算 Attention（包括 KV Cache 的读取和更新）。
2. **中间值交换**：Attention 的输出（中间激活值）通过高速互联（如 NVLink 或定制芯片间链路）传输给 LPU。
3. **FFN 执行**：LPU 利用其片上 SRAM 和确定性执行，极速完成 FFN 或 MoE 专家路由计算。
4. **结果回传**：LPU 将结果返回 GPU，进入下一层的 Attention 计算，或直接输出 token。

## Key Benefits
- **内存与延迟解耦**：GPU 继续用大容量 HBM 管理 KV Cache，LPU 用小容量极速 SRAM 处理 FFN，互不拖累。
- **专家并行优化**：对于 MoE 模型，FFN 专家可以在 LPU 上实现更细粒度的路由和低延迟激活。
- **系统级效率提升**：避免了“让所有计算都在同一种内存体系下完成”导致的资源错配。

## Enabling Software
- **NVIDIA Dynamo**：负责在 Vera Rubin + Groq 3 LPX 平台上实现 AFD 的任务编排、调度与中间激活值路由。

## Connections
- [[HeterogeneousInference]] — AFD 是实现异构推理的关键机制
- [[Groq3LPX]] — AFD 中的 FFN/MoE 执行端硬件
- [[LLMInferencePhases]] — AFD 主要作用于 Decoding 阶段
- [[SRAMFirstArchitecture]] — LPU 执行 FFN 的内存基础
