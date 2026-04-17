---
title: "SRAM-First Architecture"
type: concept
tags: [hardware, llm-inference, memory-system]
sources: [zyj-gemini-groq-3-lpx]
last_updated: 2026-04-17
---

## What It Is
**SRAM-First Architecture** 是一种将模型权重直接存储在芯片内部高速 SRAM（Static Random-Access Memory）中、而非外部 HBM（High Bandwidth Memory）中的处理器存储架构设计理念。它通过最大限度地缩短数据与计算单元之间的物理距离，来消除内存访问延迟和带宽瓶颈。

## Why It Matters
- 在 LLM **Decoding** 阶段，每生成一个 token 都需要读取全部模型权重。传统 GPU 的权重存储在 HBM 中，即使带宽高达 3-5 TB/s，仍无法满足 Batch Size = 1 时的低延迟需求。
- SRAM-First 架构让权重“就在锅边”，计算单元无需等待数据从外部内存搬运，从而实现 Batch Size = 1 情况下的物理极限速度。

## How It Works
### 传统 GPU 的数据路径
- **起点**：HBM（80GB - 141GB 高带宽显存）
- **终点**：计算核心（Tensor Core / L1 Cache）
- **过程**：每一轮 Decode 都需将模型权重从 HBM 经内部总线搬运到计算核心
- **痛点**：Batch Size 小时，计算核心大部分时间在“等数据”

### SRAM-First 的数据路径（以 Groq LPU 为例）
- **起点**：片上 SRAM（On-chip Static RAM）
- **终点**：计算单元（MXM / VXM 矩阵/向量乘法单元）
- **过程**：权重在编译阶段就被分散放置到芯片内部散布的 SRAM  bank 中，计算单元几乎可以零延迟访问
- **效果**：消除了传统意义上的“远距离搬运时间”

## Key Specifications (Groq 3 LPX)
- **单芯片 SRAM**：500 MB
- **机架级 SRAM 容量**：128 GB
- **机架级 SRAM 带宽**：40 PB/s
- **机架级扩展带宽**：640 TB/s

## Comparison

| 特性 | HBM-Centric (GPU) | SRAM-First (LPU) |
| --- | --- | --- |
| **容量** | 大（80-141 GB） | 小（单芯片 500MB） |
| **带宽** | 高（3-5 TB/s） | 极高（40 PB/s 机架级） |
| **延迟** | 相对较高（纳秒到微秒级） | 极低（接近寄存器访问） |
| **能效** | Batch Size 大时效率高 | Batch Size = 1 时效率极高 |
| **适用阶段** | Prefill、大 Batch Decode | 小 Batch / 单用户 Decode |

## Limitations
- **容量约束**：片上 SRAM 成本极高，单芯片容量远小于 HBM。大模型需要跨大量芯片进行模型并行（如 Groq 3 LPX 的 256 个 LPU）。
- **模型尺寸上限**：当前技术下，SRAM-First 更适合已经优化过的推理模型，超大规模模型（如数万亿参数）的部署成本会非常高。

## Connections
- [[Groq3LPX]] — SRAM-First 架构的典型产品实现
- [[Groq]] — SRAM-First 理念的先驱
- [[MemoryWall]] — SRAM-First 试图攻克的内存带宽瓶颈
- [[LLMInferencePhases]] — Decoding 阶段是 SRAM-First 最有价值的应用场景
