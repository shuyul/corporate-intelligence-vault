---
title: RAG 检索增强生成
aliases:
  - RAG
  - Retrieval Augmented Generation
layer: L2-工程实践
tags:
  - status/seed
  - type/concept
created: 2026-04-21
updated: 2026-04-21
description: RAG架构设计、文档处理、质量优化
publish: "true"
---

# L2-RAG 检索增强生成

> 让 AI 基于企业私有知识回答问题——最普遍的企业 AI 落地模式。


## 核心知识图谱

### 1. RAG 架构
- [[基础 RAG 流程]] — 文档解析 → 分块 → Embedding → 检索 → 生成
- [[高级 RAG 架构]] — Query 改写 / HyDE / Self-RAG / Graph RAG / Agentic RAG
- [[混合检索]] — 向量检索 + 关键词检索（BM25）+ Reranking

### 2. 文档处理
- [[文档解析工具]] — Unstructured / LlamaParse / Docling / PyMuPDF
- [[分块策略]] — 固定长度 / 语义分块 / 递归分块，Chunk 大小与重叠优化
- [[多模态文档]] — 表格提取、图片理解、PDF 布局分析

### 3. 质量优化
- [[检索质量评测]] — 召回率 / MRR / NDCG，端到端评测
- [[回答质量评测]] — 忠实度 / 相关性 / 完整性，RAGAS 框架
- [[失败模式分析]] — 检索失败 vs 生成幻觉 vs 问题理解错误

## 企业落地关注点

RAG 是目前企业 AI 落地最成熟的模式，但"做出来"和"做好"之间差距巨大。80% 的 RAG 系统在检索环节就丢失了正确答案。
