---
title: "Heterogeneous Inference"
type: concept
tags: [llm-inference, architecture, hardware]
sources: [zyj-gemini-groq-3-lpx]
last_updated: 2026-04-17
---

## What It Is
**Heterogeneous Inference（异构推理）** 是指在 LLM 推理系统中，根据不同计算阶段的特性，将任务分配给专门优化的异构硬件（如 GPU 与 LPU）协同执行的架构策略。它打破了“一种硬件处理所有阶段”的传统模式，让每种硬件只负责自己最擅长的部分。

## Why It Matters
- LLM 推理的 **Prefill** 和 **Decoding** 两阶段在计算模式、瓶颈和硬件偏好上存在本质差异。
- 通用 GPU 虽然算力强大，但在 Decoding 阶段的矩阵-向量乘法（GEMV）中，受限于 HBM 内存带宽，效率极低。
- 异构推理通过“扬长避短”，试图同时实现高吞吐（Throughput）与低延迟（Latency），将 Pareto Frontier 推向更优的右上角。

## How It Works
在 [[NVIDIA]] 的 Vera Rubin 平台中，异构推理的典型分工如下：

| 阶段 | 计算特性 | 负责硬件 | 原因 |
| --- | --- | --- | --- |
| **Prefill** | 矩阵-矩阵乘法（GEMM），Compute-Bound | GPU（Vera Rubin NVL72） | GPU 擅长大规模并行计算，Prompt 长度提供天然并行度 |
| **Decode Attention** | 随上下文增长的 KV Cache 读取 | GPU（Vera Rubin NVL72） | GPU 拥有大容量 HBM，适合存储和读取庞大的 KV Cache |
| **Decode FFN/MoE** | 矩阵-向量乘法（GEMV），Memory-Bound | LPU（Groq 3 LPX） | LPU 的 SRAM-First 架构和确定性调度可实现极低延迟 |

## Key Enabler: AFD
- **AFD（Attention-FFN Disaggregation）** 是异构推理的软件编排基础。
- 通过 [[NVIDIA]] Dynamo，系统将推理任务动态拆解：Attention 计算留在 GPU，FFN/MoE 计算卸载到 LPU。
- 两者通过高速互联（如 NVLink 或定制 C2C 链路）交换中间激活值，实现无缝接力。

## Benefits
- **延迟降低**：LPU 专门优化 Batch Size = 1 的 Decode，单用户 TPS 可突破 1000。
- **吞吐提升**：GPU 专注于 Prefill 和大 Batch Attention，发挥其并行计算优势。
- **能效优化**：避免让 GPU 在“小巷子里开航母”，将低效的 Decode 工作交给更合适的硬件。

## Connections
- [[Groq3LPX]] — 异构推理中的 LPU 代表产品
- [[LLMInferencePhases]] — Prefill 与 Decoding 的差异是异构推理存在的根本原因
- [[AttentionFFNDisaggregation]] — 异构推理的软件编排机制
- [[LLMInferenceTradeoffs]] — 异构推理试图优化的延迟-吞吐权衡
