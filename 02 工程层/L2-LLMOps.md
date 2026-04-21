---
title: LLMOps
aliases:
  - MLOps
  - 模型运维
layer: L2-工程实践
tags:
  - status/seed
  - type/concept
created: 2026-04-21
updated: 2026-04-21
description: 模型部署监控、成本优化、评测与持续迭代
publish: "true"
---

# L2-LLMOps

> AI 系统的运维——部署、监控、迭代的工程闭环。


## 核心知识图谱

### 1. 部署与服务化
- [[模型服务架构]] — API Gateway / 负载均衡 / 模型路由 / 降级策略
- [[缓存策略]] — Semantic Cache / Prompt Cache / KV Cache 复用
- [[成本优化]] — 模型路由（小模型处理简单任务），批处理，Token 预算控制

### 2. 监控与可观测性
- [[LLM 监控指标]] — 延迟 / 吞吐 / 错误率 / Token 用量 / 成本
- [[质量监控]] — 输出质量采样，用户满意度追踪，幻觉检测
- [[工具链]] — LangSmith / Langfuse / Phoenix / Helicone

### 3. 评测与迭代
- [[评测框架设计]] — 自动评测 + 人工评审，评测集管理
- [[持续改进]] — 用户反馈收集 → 问题归因 → Prompt/RAG/模型优化
