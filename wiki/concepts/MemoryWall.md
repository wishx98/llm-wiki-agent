---
title: "Memory Wall"
type: concept
tags: [hardware, llm-inference, optimization]
sources: [zyj-gemini-groq-3-lpx]
last_updated: 2026-04-17
---

## What It Is
**Memory Wall（内存墙）** 是指在计算机系统中，处理器计算能力（FLOPS）的增长速度远超内存带宽和延迟改进速度，导致计算核心因等待数据搬运而无法充分发挥算力的现象。在 LLM 推理的 **Decoding** 阶段，Memory Wall 是导致能效低下的核心物理瓶颈。

## Why It Matters
- 现代 GPU 的峰值算力（FLOPS）已经达到 PFLOPS 级别，但 HBM 内存带宽仅有数 TB/s，两者之间的鸿沟越来越大。
- 在 LLM Decoding 中，每生成一个 token 都需要将整套模型权重从 HBM 搬运到计算核心。当 Batch Size = 1 时，计算核心大部分时间都在“等数据”，算力利用率极低。
- Memory Wall 是理解为什么“提升单用户 TPS 会降低系统 TPS per MW”的底层物理原因。

## How It Manifests in LLM Decoding
### 1. 权重搬运瓶颈
- Decode 阶段是矩阵-向量乘法（GEMV），每轮只处理 1 个 token 向量。
- 为了生成这 1 个 token，硬件必须将数十亿甚至数百亿参数的权重从 HBM 读取一次。
- 读取权重的耗时远超实际矩阵乘法的计算耗时。

### 2. Batch Size 的“解药”与局限
- **增大 Batch Size** 是传统 GPU 对抗 Memory Wall 的主要手段：单次搬运的权重可以在缓存中供多个用户复用，分摊搬运成本。
- **局限**：当需要极高的单用户 TPS（如 400-1000 TPS）时，Step Time 必须压到毫秒级，Batch Size 无法做大，Memory Wall 的效应就会完全暴露。

### 3. KV Cache 的额外压力
- 随着上下文长度增加，Decoding 每轮还需读取之前所有 token 的 KV Cache。
- 高 TPS 要求下，KV Cache 的频繁读写进一步加剧了内存带宽的消耗。

## Solutions
### 1. SRAM-First Architecture
- 将模型权重存储在芯片内部的 SRAM 中，而非外部 HBM。
- 极大缩短搬运距离，提升有效带宽（如 [[Groq3LPX|Groq 3 LPX]] 的 40 PB/s SRAM 带宽）。

### 2. Quantization
- 使用 FP8、INT4 等低精度量化，减少权重和激活值的数据量，降低对内存带宽的需求。

### 3. Model Parallelism with High-Speed Interconnect
- 将模型分散到多个加速器上，通过高速互联分担单设备的内存压力。
- 代价是芯片间通信（C2C）开销增加，能效被稀释。

### 4. Batching & Scheduling Optimizations
- 通过 Continuous Batching、PagedAttention 等技术，在延迟可接受的范围内尽可能合并请求，提高权重复用率。

## Connections
- [[LLMInferencePhases]] — Decoding 阶段是 Memory Wall 最严重的环节
- [[LLMInferenceTradeoffs]] — Memory Wall 导致单用户 TPS 与系统能效无法兼得
- [[SRAMFirstArchitecture]] — 跨越 Memory Wall 的硬件架构方案
- [[Groq3LPX]] — 专门针对 Decode 阶段 Memory Wall 设计的加速器
