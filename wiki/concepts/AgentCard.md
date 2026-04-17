---
title: "AgentCard"
type: concept
tags: [a2a, discovery, core-primitive]
sources: [overview-a2a-protocol]
last_updated: 2026-04-17
---

## What It Is
Agent Card 是 A2A Server 发布的 JSON 元数据文档，描述了代理的身份、能力（capabilities）、技能（skills）、服务端点（endpoint）以及认证要求。它是 A2A 协议中实现代理发现（Agent Discovery）的核心机制。

## Why It Matters
- 客户端无需预先了解代理内部实现，仅通过 Agent Card 即可判断该代理能否完成特定任务
- 支持动态发现：代理能力变更时更新 Agent Card，客户端可重新获取
- 安全协商：Agent Card 声明支持的认证方案（OAuth2、API Key、mTLS 等）

## Key Fields / Mechanisms
- `name` / `description` / `url`：代理基本信息
- `version`：Agent Card 版本
- `capabilities`：能力声明，包括是否支持流式、推送通知、扩展 Agent Card 等
- `skills`：代理提供的具体技能列表（`AgentSkill`）
- `interfaces`：支持的协议绑定与版本（`AgentInterface`）
- `securitySchemes` / `security`：认证方案声明
- `extensions`：扩展声明列表
- `signature`：可选的 JWS 签名（`AgentCardSignature`）

## Discovery Mechanisms
- 公开发现：通过固定路径 `.well-known/agent-card.json` 获取
- 扩展 Agent Card：认证后通过 `GetExtendedAgentCard` 获取更详细信息（需 `capabilities.extendedAgentCard: true`）

## Differences / Boundaries
- Agent Card 描述的是"代理能做什么"，而非"某个任务的状态"
- 公开 Agent Card 与扩展 Agent Card 的区别在于后者需要认证，可能包含更敏感的技能或配置
- Agent Card 不是实时任务通信的一部分，而是会话前的协商阶段

## Connections
- [[Task]] — 客户端根据 Agent Card 判断代理是否适合处理某类 Task
- [[Message]] — Agent Card 中的 `acceptedInputModes` 影响客户端如何构造 Message
- [[Streaming]] — `capabilities.streaming` 声明是否支持流式更新
- [[PushNotification]] — `capabilities.pushNotifications` 声明是否支持推送通知

## Open Questions
- Agent Card 的缓存策略（TTL、版本检查）在不同客户端实现中是否足够一致？
- 签名验证失败时的降级行为（fallback）规范是否充分？
