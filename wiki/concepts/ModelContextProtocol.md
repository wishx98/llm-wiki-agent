---
title: "Model Context Protocol"
type: concept
tags: [mcp, protocol, agent, tools]
sources: []
last_updated: 2026-04-16
---

## What It Is
Model Context Protocol（MCP）是一种开放协议，专注于标准化 AI 模型和 Agent 如何连接和交互**工具、API、数据源及其他外部资源**。它定义了描述工具能力（类似于 LLM 中的函数调用）、传递输入和接收结构化输出的结构化方式。

## Why It Matters
- **工具标准化**：为 Agent 与外部世界交互提供统一接口。
- **资源访问**：让 Agent 能够发现和使用各种数据源与服务。
- **与 A2A 互补**：MCP 解决 "Agent 如何使用能力"，而 [[Agent2AgentProtocol|A2A]] 解决 "Agent 之间如何协作"。

## Connections
- [[Agent2AgentProtocol]] — A2A 与 MCP 是互补协议

## Open Questions
- 待补充 MCP 的详细规范来源。
