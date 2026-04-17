---
title: "Vision Language Model"
type: concept
tags: [multimodal, ai, llm-inference, real-time]
sources: [zyj-gemini-groq-3-lpx]
last_updated: 2026-04-17
---

## What It Is
**Vision Language Model（VLM，视觉语言模型）** 是一种能够同时理解图像/视频和文本输入，并生成文本响应的多模态大语言模型。它将视觉编码器（Vision Encoder）与语言模型（LLM）结合，使 AI 具备了“看”和“说”的能力。

## Why It Matters
- VLM 是连接物理世界与数字智能的关键桥梁，广泛应用于视觉问答（VQA）、图像描述、文档理解、实时视频分析等领域。
- 在 [[AgenticAI|Agentic AI]] 和具身智能（Embodied AI）中，VLM 负责将摄像头捕获的视觉信号转化为可供决策的语义信息。
- VLM 的推理延迟比纯文本模型更高，因为视觉输入会产生大量额外的 Token 和 KV Cache 开销。

## Architecture
1. **Vision Encoder**：将输入图像或视频帧编码为视觉 Token（Visual Tokens）。例如，一张 1024×1024 的图像可能产生 1000+ 个视觉 Token。
2. **Projector / Adapter**：将视觉特征映射到语言模型的嵌入空间。
3. **LLM Backbone**：接收视觉 Token 和文本 Token 的拼接序列，进行自回归生成。

## TPS Classification for VLM Applications
根据对话来源，VLM 应用可按实时性需求归入不同的 TPS 档位：

### 50 - 100 TPS：静态视觉问答
- **场景**：拍照翻译、OCR 文档识别、医疗影像分析、架构图理解。
- **特点**：通常是一问一答的单次交互，用户可接受 1-3 秒的响应时间。
- **代表模型**：Qwen2-VL-7B、Llama-3.2-Vision-11B（量化后）。

### 200 - 400 TPS：实时视频描述
- **场景**：AR 眼镜导盲、工业质检、运动赛事即时解说、实时环境描述。
- **特点**：需要连续处理视频帧流，模型必须在下一帧画面过旧之前生成描述，避免滞后。
- **实测数据（2026 年 Meta Ray-Ban AI 眼镜）**：
  - 首帧响应时间（TTFT）：800ms - 1.2s
  - Token 生成速率：100 - 300 TPS
  - 视频帧逻辑采样：2 - 5 FPS（非逐帧处理）

### 500 - 1000+ TPS：具身智能与机器人闭环
- **场景**：自动驾驶、人形机器人抓取、无人机穿梭。
- **特点**：VLA（Vision-Language-Action）模式，输出直接是发给执行器（Actuator）的控制信号，要求毫秒级闭环延迟。
- **硬件需求**：必须依赖 [[Groq3LPX|Groq 3 LPX]] 级别的低延迟加速器，传统 GPU 难以满足。

## Deployment Best Practices (from source)
### 视频参数设置
- **帧率**：逻辑采样 2 - 5 FPS，不要逐帧传给 VLM。
- **分辨率**：
  - 常规巡航：448×448 或 672×672
  - 精细识别：动态切换至 2K/4K 单帧并进行 Tile 切片
- **配合端侧模型**：前端运行轻量级 YOLO（30 FPS）负责碰撞检测，VLM 负责低频语义描述。

### 工程优化
- **动态 Token 压缩**：限制视觉 Token 进入 KV Cache 的数量，或只保留最近 3-5 帧的记忆。
- **量化**：使用 FP8 或 INT4 量化，减少权重搬运量。
- **流式输出**：采用 SSE（Server-Sent Events）协议，降低首字延迟（TTFT）。
- **投机采样**：用 1B 小模型作为 Draft Model，7B 模型校验，提升 1.5 - 2 倍 TPS。

## Performance of Mainstream VLMs (2025-2026)
| 模型规模 | 代表模型 | 单用户 TPS |
| --- | --- | --- |
| 1B - 8B | Qwen2-VL-7B, Phi-3.5 Vision | 80 - 150 TPS |
| 15B - 70B | GPT-4o-mini, Gemini 1.5 Flash | 40 - 90 TPS |
| 100B+ MoE | GPT-4o, Gemini 1.5 Pro | 15 - 30 TPS |

## Connections
- [[AgenticAI]] — VLM 是智能体感知物理世界的核心组件
- [[Groq3LPX]] — 支撑实时 VLM 低延迟推理的硬件基础
- [[SpeculativeDecoding]] — 提升 VLM 实时性的算法优化手段
- [[LLMInferencePhases]] — VLM 的 Prefill 阶段因视觉 Token 数量巨大而更加沉重
- [[Gemini]] — 对话中提及的多模态模型代表
