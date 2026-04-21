---
title: Vault 使用指南
type: guide
description: Obsidian 知识库使用说明与推荐配置
created: 2026-04-21
updated: 2026-04-21
publish: "true"
---

# Vault 使用指南

## 快速上手

1. 将整个 `vault` 文件夹用 Obsidian 打开
2. 从 `00 HOME.md` 开始浏览架构全貌
3. 点击任意 `[[双链]]` 进入子主题
4. 用 Templates 文件夹中的模板创建新笔记

## Obsidian 推荐设置

### 核心插件（内置）
- **模板**：设置模板文件夹为 `Templates`
- **关系图谱**：可视化知识网络
- **反向链接**：查看哪些笔记引用了当前笔记
- **大纲**：快速浏览笔记结构

### 推荐社区插件
- **Dataview** — 用查询语法动态聚合笔记（如：列出所有 #status/seed 的笔记）
- **Templater** — 更强大的模板功能
- **Calendar** — 日记与日历视图
- **Excalidraw** — 画架构图和思维导图

### Dataview 常用查询示例

列出所有待填充的笔记：
```dataview
LIST FROM #status/seed
SORT file.name ASC
```

按层级分组浏览：
```dataview
TABLE layer, tags
FROM ""
WHERE layer
GROUP BY layer
```

## 日常使用工作流

1. **学习时**：遇到新概念 → 找到对应的层级 → 在对应笔记中填充 → 添加 `[[双链]]`
2. **阅读时**：看到好文章/论文 → 用笔记模板记录 → 关联到知识架构中
3. **实践时**：做项目遇到问题 → 在对应模块记录实操经验 → 标记 `#source/practice`
4. **每周**：回顾 Graph View，发现孤立笔记，补充连接

## 命名规范

- 层级前缀：`L1-` / `L2-` / ... / `L6-`
- 案例：`案例-公司名-场景`
- 工具：`工具-名称`
- 日志：`YYYY-MM-DD 学习日志`
