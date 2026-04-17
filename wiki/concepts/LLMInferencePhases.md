---
title: "LLM Inference Phases"
type: concept
tags: [llm-inference, architecture]
sources: [zyj-gemini-groq-3-lpx]
last_updated: 2026-04-17
---

## What It Is
LLM 推理通常被划分为两个连续的阶段：**Prefill（预填充）** 和 **Decoding（解码）**。这两个阶段在数学运算形式、数据局部性、硬件瓶颈和能效特征上存在本质差异，是理解现代推理系统设计与异构硬件分工的基础。

## Phase 1: Prefill（预填充）
### 定义
Prefill 阶段负责一次性处理用户的完整输入 Prompt，计算每个输入 token 的表示，并生成初始的 KV Cache（Key-Value Cache）。

### 计算模式
- **数学运算**：矩阵-矩阵乘法（GEMM, General Matrix Multiply）。
- **输入形式**：整个 Prompt 被组织成一个矩阵（Prompt Length × Hidden Dimension）。
- **权重复用**：权重从 HBM 搬运到缓存后，会与 Prompt 中的所有 token 连续进行计算，复用率极高。

### 瓶颈特征
- **Compute-Bound（计算密集型）**：由于矩阵规模较大，GPU 的数万个计算核心可以被充分填满。
- **Batch Size 影响较小**：即使 Batch Size = 1，只要 Prompt 足够长（如 512 或 2048 tokens），GPU 依然能保持高利用率。

### 硬件偏好
- 擅长大规模并行计算的 **GPU**（如 NVIDIA Rubin）是 Prefill 的理想选择。

---

## Phase 2: Decoding（解码）
### 定义
Decoding 阶段是自回归地逐个生成输出 token 的过程。每生成一个新 token，都需要将其作为下一轮的输入，并读取之前所有 token 的 KV Cache。

### 计算模式
- **数学运算**：矩阵-向量乘法（GEMV, General Matrix-Vector Multiply）。
- **输入形式**：每轮只有一个新产生的 token 向量（1 × Hidden Dimension）。
- **权重复用**：除非 Batch Size 很大，否则搬运进来的巨大权重矩阵只与一个薄薄的向量相乘，复用率极低。

### 瓶颈特征
- **Memory-Bound（访存密集型）**：核心算力大部分时间处于闲置状态，等待权重和 KV Cache 从 HBM 搬运过来。
- **Batch Size 影响极大**：Batch Size 小（如 1）时，算力利用率极低，是系统能效的“黑洞”。

### 硬件偏好
- 擅长极速数据存取的 **LPU**（如 Groq 3 LPX）或高带宽加速器更适合 Decode 阶段。

---

## 对比总结

| 特性 | Prefill | Decoding |
| --- | --- | --- |
| **输入形式** | 整个 Prompt（矩阵） | 单个 Token（向量） |
| **数学运算** | GEMM（矩阵×矩阵） | GEMV（矩阵×向量） |
| **算力利用率** | 高（能喂饱 GPU 核心） | 低（核心大部分时间在等数据） |
| **瓶颈所在** | 算力上限（FLOPS） | 内存带宽（Bandwidth） |
| **Batch Size 敏感度** | 低（Prompt 长度弥补） | 高（决定权重复用率） |
| **硬件偏好** | GPU（高并行） | LPU（高带宽/低延迟） |

## Why the Distinction Matters
- Prefill 是“一劳永逸”的投资：一次性完成，产出 KV Cache。
- Decoding 是“分期付款”的漫长消耗：为了提升单用户 TPS，系统必须在 Decoding 阶段付出不成比例的能效代价。
- 这正是 **异构推理** 存在的根本原因：让 GPU 负责 Prefill，让 LPU 负责 Decoding，实现“大卡车运货 + 摩托车闪送”的最优组合。

## Connections
- [[HeterogeneousInference]] — 基于两阶段差异的硬件分工架构
- [[Groq3LPX]] — 专门优化 Decoding 阶段的 LPU 产品
- [[MemoryWall]] — Decoding 阶段的主要瓶颈
- [[LLMInferenceTradeoffs]] — 两阶段差异导致的延迟-吞吐权衡
