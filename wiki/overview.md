---
title: "Wiki Overview"
type: overview
tags: []
last_updated: 2026-04-17
---

# Wiki Overview

当前语料库围绕 **A2A（Agent2Agent）协议** 展开。A2A 是由 The Linux Foundation 支持的一项开放标准，旨在让独立的 AI Agent 系统能够安全地发现彼此、协商交互方式并协作完成复杂任务。

## 主要知识簇

### 1. 协议核心层
- **[[Task]]** — 状态驱动的工作单元，支持多轮交互与长时运行
- **[[Message]]** — 基于 `role` + `parts` 的通信回合
- **[[Part]]** — 统一承载文本、文件、结构化数据的多模态内容原子

### 2. 发现与协商
- **[[AgentCard]]** — 代理自描述元数据，声明能力、技能、端点与安全方案

### 3. 更新投递机制
- **[[Streaming]]** — 实时流式状态/产物更新，适合在线高交互场景
- **[[PushNotification]]** — Webhook 异步推送，适合离线或长时任务场景

### 4. 协议绑定
当前规范定义了三种正式绑定：
- JSON-RPC 2.0 + Server-Sent Events
- gRPC
- HTTP+JSON/REST

## 语料状态
- 当前仅包含一份官方规范来源（[[sources/overview-a2a-protocol.md]]）
- 尚未收录与 MCP（Model Context Protocol）的对比分析、实现案例或社区讨论
- 概念页为最小种子集，随着新来源加入可进一步扩展（如 SecurityScheme、OAuth2、Extension 等）
