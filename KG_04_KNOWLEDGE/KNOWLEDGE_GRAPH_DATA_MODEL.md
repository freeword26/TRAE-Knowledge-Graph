// 永久保留 [KEEP]
---
title: KNOWLEDGE_GRAPH_DATA_MODEL
source: KNOWLEDGE_GRAPH_DATA_MODEL.md
created: 2026-01-08T02:39:33.181949
modified: 2026-01-08T02:48:25.150980
tags: [project-document, auto-synced]
created_at: 2026-02-01 13:01:38
modified_at: 2026-02-01 13:01:38
---

# 知识图谱数据模型设计

## 1. 概述

本文档定义了基于HugeGraph的知识图谱数据模型，用于构建四个核心知识库：常识库、博学库、通用技能库和通识库。

## 2. 顶点类型设计

### 2.1 常识库顶点类型 (`CommonSense`)

| 属性名 | 数据类型 | 描述 | 是否必填 |
|--------|---------|------|---------|
| `id` | String | 唯一标识符 | 是 |
| `name` | String | 常识名称 | 是 |
| `category` | String | 常识类别（如生活常识、社会规范等） | 是 |
| `description` | String | 常识描述 | 是 |
| `importance` | Integer | 重要程度（1-5） | 否 |
| `applicable_scenarios` | String | 适用场景 | 否 |
| `source` | String | 知识来源 | 否 |
| `last_updated` | Date | 最后更新时间 | 否 |

### 2.2 博学库顶点类型 (`KnowledgeDomain`)

| 属性名 | 数据类型 | 描述 | 是否必填 |
|--------|---------|------|---------|
| `id` | String | 唯一标识符 | 是 |
| `name` | String | 领域名称 | 是 |
| `field` | String | 学科领域（如科学、人文、技术等） | 是 |
| `subfield` | String | 子领域 | 否 |
| `description` | String | 领域描述 | 是 |
| `depth` | Integer | 知识深度（1-5） | 否 |
| `related_fields` | String | 相关领域 | 否 |
| `resources` | String | 参考资源 | 否 |
| `last_updated` | Date | 最后更新时间 | 否 |

### 2.3 通用技能库顶点类型 (`SkillCategory`)

| 属性名 | 数据类型 | 描述 | 是否必填 |
|--------|---------|------|---------|
| `id` | String | 唯一标识符 | 是 |
| `name` | String | 技能名称 | 是 |
| `category` | String | 技能类别（如认知、社交、自我管理等） | 是 |
| `subcategory` | String | 子类别 | 否 |
| `description` | String | 技能描述 | 是 |
| `difficulty` | Integer | 难度等级（1-5） | 否 |
| `application_areas` | String | 应用领域 | 否 |
| `development_path` | String | 发展路径 | 否 |
| `last_updated` | Date | 最后更新时间 | 否 |

### 2.4 通识库顶点类型 (`GeneralEducation`)

| 属性名 | 数据类型 | 描述 | 是否必填 |
|--------|---------|------|---------|
| `id` | String | 唯一标识符 | 是 |
| `name` | String | 通识主题 | 是 |
| `theme` | String | 教育主题（如批判性思维、人文素养等） | 是 |
| `description` | String | 主题描述 | 是 |
| `core_concepts` | String | 核心概念 | 否 |
| `learning_objectives` | String | 学习目标 | 否 |
| `interdisciplinary_connections` | String | 跨学科连接 | 否 |
| `last_updated` | Date | 最后更新时间 | 否 |

### 2.5 词库顶点类型 (`Lexicon`)

| 属性名 | 数据类型 | 描述 | 是否必填 |
|--------|---------|------|---------|
| `id` | String | 唯一标识符 | 是 |
| `term` | String | 词条名称 | 是 |
| `part_of_speech` | String | 词性 | 否 |
| `definition` | String | 释义 | 是 |
| `category` | String | 词库类别 | 是 |
| `source` | String | 来源（Agent3） | 是 |
| `frequency` | Integer | 使用频率 | 否 |
| `related_terms` | String | 相关词条 | 否 |
| `last_updated` | Date | 最后更新时间 | 否 |

### 2.6 文档/模板顶点类型 (`DocumentTemplate`)

| 属性名 | 数据类型 | 描述 | 是否必填 |
|--------|---------|------|---------|
| `id` | String | 唯一标识符 | 是 |
| `title` | String | 文档标题 | 是 |
| `type` | String | 文档类型（如模板、笔记、指南等） | 是 |
| `content_summary` | String | 内容摘要 | 是 |
| `applicable_knowledge_base` | String | 适用知识库 | 是 |
| `tags` | String | 标签 | 否 |
| `creation_date` | Date | 创建日期 | 否 |
| `last_updated` | Date | 最后更新时间 | 否 |

## 3. 边类型设计

### 3.1 跨库关系边类型

| 边类型 | 源顶点类型 | 目标顶点类型 | 描述 | 属性 |
|--------|------------|--------------|------|------|
| `APPLIES_TO` | `SkillCategory` | `CommonSense` | 技能应用于常识场景 | `strength`: 关联强度(1-5) |
| `BUILDS_ON` | `KnowledgeDomain` | `CommonSense` | 博学建立在常识基础上 | `dependency_level`: 依赖程度(1-5) |
| `INFORMS` | `GeneralEducation` | `CommonSense` | 通识指导常识应用 | `influence`: 影响力(1-5) |
| `INFORMS` | `GeneralEducation` | `KnowledgeDomain` | 通识指导知识领域 | `influence`: 影响力(1-5) |
| `INFORMS` | `GeneralEducation` | `SkillCategory` | 通识指导技能发展 | `influence`: 影响力(1-5) |
| `REQUIRES` | `SkillCategory` | `KnowledgeDomain` | 技能需要特定领域知识 | `importance`: 重要性(1-5) |
| `RELATED_TO` | `Lexicon` | `CommonSense` | 词条与常识相关 | `relevance`: 相关程度(1-5) |
| `BELONGS_TO` | `Lexicon` | `KnowledgeDomain` | 词条属于知识领域 | `relevance`: 相关程度(1-5) |
| `APPLIES_TO` | `Lexicon` | `SkillCategory` | 词条应用于技能 | `relevance`: 相关程度(1-5) |
| `CONTRIBUTES_TO` | `Lexicon` | `GeneralEducation` | 词条贡献于通识 | `relevance`: 相关程度(1-5) |

### 3.2 库内关系边类型

| 边类型 | 源顶点类型 | 目标顶点类型 | 描述 | 属性 |
|--------|------------|--------------|------|------|
| `RELATED` | `CommonSense` | `CommonSense` | 相关常识 | `relevance`: 相关程度(1-5) |
| `RELATED` | `KnowledgeDomain` | `KnowledgeDomain` | 相关知识领域 | `relevance`: 相关程度(1-5) |
| `RELATED` | `SkillCategory` | `SkillCategory` | 相关技能 | `relevance`: 相关程度(1-5) |
| `RELATED` | `GeneralEducation` | `GeneralEducation` | 相关通识主题 | `relevance`: 相关程度(1-5) |
| `PREREQUISITE` | `CommonSense` | `CommonSense` | 前置常识 | `required_level`: 必需程度(1-5) |
| `PREREQUISITE` | `KnowledgeDomain` | `KnowledgeDomain` | 前置知识领域 | `required_level`: 必需程度(1-5) |
| `PREREQUISITE` | `SkillCategory` | `SkillCategory` | 前置技能 | `required_level`: 必需程度(1-5) |
| `PREREQUISITE` | `GeneralEducation` | `GeneralEducation` | 前置通识主题 | `required_level`: 必需程度(1-5) |
| `ADVANCES_TO` | `CommonSense` | `CommonSense` | 进阶常识 | `difficulty_increase`: 难度提升(1-5) |
| `ADVANCES_TO` | `KnowledgeDomain` | `KnowledgeDomain` | 进阶知识领域 | `difficulty_increase`: 难度提升(1-5) |
| `ADVANCES_TO` | `SkillCategory` | `SkillCategory` | 进阶技能 | `difficulty_increase`: 难度提升(1-5) |
| `ADVANCES_TO` | `GeneralEducation` | `GeneralEducation` | 进阶通识主题 | `difficulty_increase`: 难度提升(1-5) |
| `RELATED` | `Lexicon` | `Lexicon` | 相关词条 | `relevance`: 相关程度(1-5) |
| `SYNONYM_OF` | `Lexicon` | `Lexicon` | 同义词关系 | `strength`: 同义强度(1-5) |
| `ANTONYM_OF` | `Lexicon` | `Lexicon` | 反义词关系 | `strength`: 反义强度(1-5) |
| `DERIVED_FROM` | `Lexicon` | `Lexicon` | 派生关系 | `strength`: 派生强度(1-5) |

### 3.3 文档关联边类型

| 边类型 | 源顶点类型 | 目标顶点类型 | 描述 | 属性 |
|--------|------------|--------------|------|------|
| `BELONGS_TO` | `DocumentTemplate` | `CommonSense` | 文档属于常识库 | `relevance`: 相关程度(1-5) |
| `BELONGS_TO` | `DocumentTemplate` | `KnowledgeDomain` | 文档属于博学库 | `relevance`: 相关程度(1-5) |
| `BELONGS_TO` | `DocumentTemplate` | `SkillCategory` | 文档属于通用技能库 | `relevance`: 相关程度(1-5) |
| `BELONGS_TO` | `DocumentTemplate` | `GeneralEducation` | 文档属于通识库 | `relevance`: 相关程度(1-5) |
| `BELONGS_TO` | `DocumentTemplate` | `Lexicon` | 文档属于词库 | `relevance`: 相关程度(1-5) |

## 4. 索引设计

### 4.1 顶点索引

| 顶点类型 | 索引名 | 索引属性 | 索引类型 |
|----------|--------|----------|----------|
| `CommonSense` | `by_name` | `name` | UNIQUE |
| `CommonSense` | `by_category` | `category` | SEARCH |
| `KnowledgeDomain` | `by_name` | `name` | UNIQUE |
| `KnowledgeDomain` | `by_field` | `field` | SEARCH |
| `SkillCategory` | `by_name` | `name` | UNIQUE |
| `SkillCategory` | `by_category` | `category` | SEARCH |
| `GeneralEducation` | `by_name` | `name` | UNIQUE |
| `GeneralEducation` | `by_theme` | `theme` | SEARCH |
| `DocumentTemplate` | `by_title` | `title` | UNIQUE |
| `DocumentTemplate` | `by_type` | `type` | SEARCH |
| `Lexicon` | `by_term` | `term` | UNIQUE |
| `Lexicon` | `by_category` | `category` | SEARCH |
| `Lexicon` | `by_source` | `source` | SEARCH |
| `Lexicon` | `by_frequency` | `frequency` | RANGE |

### 4.2 边索引

| 边类型 | 索引名 | 索引属性 | 索引类型 |
|--------|--------|----------|----------|
| `APPLIES_TO` | `by_strength` | `strength` | RANGE |
| `BUILDS_ON` | `by_dependency` | `dependency_level` | RANGE |
| `INFORMS` | `by_influence` | `influence` | RANGE |
| `REQUIRES` | `by_importance` | `importance` | RANGE |
| `BELONGS_TO` | `by_relevance` | `relevance` | RANGE |
| `RELATED_TO` | `by_relevance` | `relevance` | RANGE |
| `CONTRIBUTES_TO` | `by_relevance` | `relevance` | RANGE |
| `SYNONYM_OF` | `by_strength` | `strength` | RANGE |
| `ANTONYM_OF` | `by_strength` | `strength` | RANGE |
| `DERIVED_FROM` | `by_strength` | `strength` | RANGE |

## 5. 数据导入策略

1. **初始化顶点**：
   - 先创建四个核心知识库的顶点
   - 然后创建词库顶点
   - 最后创建文档/模板顶点

2. **建立关系**：
   - 先建立库内关系
   - 然后建立跨库关系
   - 最后建立文档关联关系

3. **批量导入**：
   - 使用HugeGraph的批量导入API
   - 按顶点类型和边类型分批导入

## 6. 查询优化

1. **常用查询模式**：
   - 基于类别/领域的顶点查询
   - 基于关系的路径查询
   - 基于属性的过滤查询

2. **索引优化**：
   - 为常用查询字段创建适当索引
   - 定期更新索引统计信息

3. **查询性能**：
   - 对于复杂查询，使用Gremlin的优化技巧
   - 考虑使用缓存机制加速频繁查询

## 7. 维护与扩展

1. **数据更新策略**：
   - 定期更新顶点和边属性
   - 跟踪知识的时效性

2. **模型扩展**：
   - 可根据需要添加新的顶点类型和边类型
   - 可扩展现有顶点和边的属性

3. **数据质量**：
   - 定期检查数据一致性
   - 确保关系的完整性