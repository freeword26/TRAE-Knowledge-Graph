// 永久保留 [KEEP]
# 医药级严谨性知识图谱系统 - 主目录

**版本**: v5.0
**创建日期**: 2026-02-15
**更新日期**: 2026-02-15
**作者**: 医药级严谨性知识图谱系统

---

## 📌 系统概述

本系统是一个基于 **HugeGraph** 和 **语义检索** 的医药级严谨性生成系统，采用 **Self-RAG** 架构，确保每个生成步骤都经过"证据对齐"。系统支持 **全链路溯源（Lineage）**、**确定性核查（Fact-Checking）** 以及 **版本差异增量显示**。

系统集成到 **T1-T45流水线五角色协同管理方案**中，作为 **enterprise-doctor（企业医生）** 角色的核心功能模块，为医疗健康行业项目提供医药级严谨性验证。

---

## 🏗️ 系统架构

### 五层架构模型

```mermaid
graph TB
    A[输入层<br/>PMO项目目录] --> B[路由层<br/>任务路由器]
    B --> C[管理层<br/>五角色管理目录]
    C --> D[交互层<br/>知识交互接口]
    D --> E[索引层<br/>统一知识索引]
    
    A --> A1[03_IT类项目<br/>learning-hacker输入]
    A --> A2[04_非IT项目管理<br/>四角色输入]
    
    B --> B1[项目类型识别]
    B --> B2[行业识别]
    B --> B3[角色路由]
    
    C --> C1[math-professor]
    C --> C2[master-mentor]
    C --> C3[wen-shi-expert]
    C --> C4[learning-hacker]
    C --> C5[enterprise-doctor]
    
    D --> D1[知识查询接口]
    D --> D2[知识引用接口]
    D --> D3[知识更新通知]
    
    E --> E1[知识索引系统]
    E --> E2[引用日志]
    E --> E3[通知日志]
    
    style A fill:#e3f2fd,stroke:#1976d2,stroke-width:3px
    style B fill:#fff3e0,stroke:#f57c00,stroke-width:2px
    style C fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px
    style D fill:#e8f5e9,stroke:#388e3c,stroke-width:2px
    style E fill:#fce4ec,stroke:#c2185b,stroke-width:2px
```

---

## 📥 输入层：PMO项目目录

### 双输入入口架构

#### 输入入口1：03_IT类项目（learning-hacker专用）

**目录路径**：`f:\软件开发\系统桌面\PMO\03_IT类项目`

**主要角色**：learning-hacker（学习高手）

**适用项目类型**：
- IT项目
- 自动化脚本开发
- 向量数据库项目
- FAISS索引项目
- 语义索引项目

**核心职责**：
- 向量生成
- 语义索引构建
- 自动化脚本开发
- 数据清洗和预处理
- FAISS索引优化

#### 输入入口2：04_非IT项目管理（四角色共用）

**目录路径**：`f:\软件开发\系统桌面\PMO\04_非IT项目管理`

**主要角色**：math-professor、master-mentor、wen-shi-expert、enterprise-doctor

**适用项目类型**：
- QC_质量控制
- PS_流程优化
- RD_研发
- WF_工作流
- CH_变更管理
- ST_标准
- MA_维护
- OP_运营
- AS_解决方案
- EX_执行
- IN_指标
- PL_规划
- IND_行业项目

**核心职责**：
- 项目类型识别
- 行业识别
- 任务路由
- 知识推送

---

## 🎯 五角色定位与职责

### 1. math-professor（数学教授）

**核心定位**：数学建模与数据分析专家

**主要职责**：
- 质量控制项目（QC）
- 研发项目（RD）
- 标准项目（ST）
- 指标项目（IN）
- 解决方案项目（AS）
- 医疗健康行业项目（IND-MED）
- 金融行业项目（IND-FIN）
- 技术行业项目（IND-TECH）
- 农业行业项目（IND-AGRICULTURE）
- 建筑行业项目（IND-ARCH）

**管理目录**：
- 主目录：`[02_Storage]/统一资源池管理器/`
- 次目录：`[02_Storage]/3_统一技能库（共享资源池）/`
- 三级目录：`[02_Storage]/RJK_归档文件/`
- 四级目录：`[03_Output]/1_知识项目处理/`

**核心技能**：
- 数学建模
- 数据分析
- 统计分析
- GNN建模
- 知识图谱构建

### 2. master-mentor（全能导师）

**核心定位**：项目管理与质量审核专家

**主要职责**：
- 工作流项目（WF）
- 变更管理项目（CH）
- 维护项目（MA）
- 运营项目（OP）
- 执行项目（EX）
- 法律行业项目（IND-LAW）
- 教育行业项目（IND-EDU）
- 体育行业项目（IND-SPORTS）
- 旅游行业项目（IND-TOURISM）
- 传媒行业项目（IND-MEDIA）

**管理目录**：
- 主目录：`3_任务执行中枢（TAPD)/`
- 次目录：`3_任务执行中枢（TAPD)/百科全书系统/`

**核心技能**：
- 项目管理
- 质量审核
- 任务协调
- 流程优化
- 百科全书管理

### 3. wen-shi-expert（文史哲教授）

**核心定位**：人文社科与知识管理专家

**主要职责**：
- 流程优化项目（PS）
- 规划项目（PL）
- 艺术行业项目（IND-ART）
- 音乐行业项目（IND-MUSIC）
- 语义检索与知识匹配（semantic-search-expert功能模块）

**管理目录**：
- 主目录：`[03_Output]/2_角色工作台（AI角色专属）/wen-shi-expert（文史哲专家）`
- 次目录：`[03_Output]/1_领域知识库/OBC_词库/`
- 三级目录：`[03_Output]/1_领域知识库/知识卡片/`
- 四级目录：`[03_Output]/1_领域知识库/语义处理/`

**核心技能**：
- 词库管理
- 知识卡片管理
- 语义处理
- 跨域融合
- 知识提取
- 语义检索算法
- 知识匹配与推荐
- 语义相似度计算
- 检索结果排序
- 检索性能优化

### 4. learning-hacker（学习高手）

**核心定位**：向量生成与自动化脚本专家

**主要职责**：
- IT项目（来自03_IT类项目）
- 自动化脚本开发
- 向量数据库项目
- FAISS索引项目
- 语义索引项目
- 研发项目（RD）协作
- 执行项目（EX）协作
- 维护项目（MA）协作

**管理目录**：
- 主目录：`[03_Output]/2_角色工作台（AI角色专属）/learning-hacker/`
- 输出目录：`3_任务执行中枢（TAPD)/私人图书馆/`

**核心技能**：
- 向量生成
- 语义索引
- 自动化脚本开发
- 脚本优化
- 数据清洗
- FAISS索引

### 5. enterprise-doctor（企业医生）

**核心定位**：医药级严谨性工作流专家

**主要职责**：
- 医疗健康行业项目（IND-MED）
- 医药级严谨性验证
- 医学知识库构建
- 医学数据分析
- 医学决策支持

**管理目录**：
- 主目录：`[03_Output]/4_知识图谱/`
- 次目录：`[03_Output]/1_领域知识库/03_多领域知识库/医疗健康知识库`

**核心技能**：
- 医学知识库构建
- 医药级严谨性验证
- 医学数据分析
- 医学决策支持
- 医学知识图谱构建
- 语义索引
- 自动化脚本开发
- 脚本优化
- 数据清洗
- FAISS索引

---

## 📁 系统目录结构

### 完整目录结构

```
f:\软件开发\
├── 系统桌面\PMO\                  # 输入层
│   ├── 03_IT类项目/               # learning-hacker输入入口
│   │   ├── 向量数据库/
│   │   ├── 自动化脚本/
│   │   ├── FAISS/
│   │   └── README.md
│   │
│   └── 04_非IT项目管理/            # 四角色输入入口
│       ├── AS_解决方案/
│       ├── CH_变更管理/
│       ├── EX_执行/
│       ├── IND_行业项目/
│       ├── IN_指标/
│       ├── MA_维护/
│       ├── OP_运营/
│       ├── PL_规划/
│       ├── PS_流程优化/
│       ├── QC_质量控制/
│       ├── RD_研发/
│       ├── ST_标准/
│       ├── WF_工作流/
│       ├── industry_templates.json
│       ├── create_industry_project.py
│       └── README.md
│
├── [02_Storage]\                  # 管理层
│   ├── 统一资源池管理器/           # math-professor管理目录
│   │   ├── 设备管理图谱/
│   │   ├── 供应链图谱/
│   │   ├── 产品创新图谱/
│   │   ├── 生产流程图谱/
│   │   ├── 跨域知识图谱/
│   │   ├── unified_knowledge_index.py
│   │   ├── knowledge_interaction_interface.py
│   │   ├── initialize_collaboration_system.py
│   │   ├── task_router.py
│   │   ├── knowledge_index.json
│   │   ├── reference_log.json
│   │   └── notification_log.json
│   │
│   ├── 3_统一技能库（共享资源池）/ # math-professor管理目录
│   │   ├── 数学建模技能/
│   │   ├── 数据分析技能/
│   │   ├── 统计分析技能/
│   │   ├── GNN建模技能/
│   │   └── 知识图谱构建技能/
│   │
│   └── RJK_归档文件/              # math-professor管理目录
│       ├── 历史数据归档/
│       ├── 模型归档/
│       └── 分析报告归档/
│
├── [03_Output]\                    # 管理层
│   ├── 1_知识项目处理/            # math-professor管理目录
│   │   ├── 向量数据库/
│   │   ├── 知识图谱/
│   │   ├── 数据处理脚本/
│   │   └── 分析报告/
│   │
│   ├── 1_领域知识库/              # wen-shi-expert管理目录
│   │   ├── 03_多领域知识库/
│   │   │   ├── 医疗健康知识库/
│   │   │   ├── 行业历史知识库/
│   │   │   └── 跨域锚点系统/
│   │   ├── OBC_词库/
│   │   ├── 知识卡片/
│   │   └── 语义处理/
│   │
│   ├── 2_角色工作台（AI角色专属）/ # 角色工作台
│   │   ├── math-professor/
│   │   ├── master-mentor/
│   │   ├── wen-shi-expert/
│   │   │   ├── 01_管理目录/
│   │   │   ├── 02_输出目录/
│   │   │   └── 跨域锚点系统/
│   │   ├── learning-hacker/
│   │   └── enterprise-doctor/
│   │
│   └── 4_知识图谱/               # enterprise-doctor管理目录
│       ├── HugeGraph/
│       │   ├── knowledge_system.py
│       │   ├── graph_query_api.py
│       │   └── hugegraph_manager.py
│       ├── SemanticRetrieval/
│       │   └── semantic_retrieval_system.py
│       ├── MedicalGradeRigor/
│       │   ├── self_rag_workflow.py
│       │   ├── rigor_scoring_system.py
│       │   └── full_chain_lineage.py
│       ├── config/
│       │   ├── system_config.json
│       │   └── knowledge_graph_config.json
│       ├── README.md
│       ├── SYSTEM_ARCHITECTURE.md
│       ├── main.py
│       ├── test_system.py
│       └── test_simplified.py
│
└── 3_任务执行中枢（TAPD)\        # 输出层
    ├── 00_系统文档/               # master-mentor管理目录
    ├── 06_文档资料/               # master-mentor管理目录
    ├── 07_问题集/                 # master-mentor管理目录
    ├── 99_索引文件/               # master-mentor管理目录
    ├── T1-T45流水线/              # master-mentor管理目录
    │   ├── 第一轮_基线构建_T1-T15/
    │   ├── 第二轮_动态调优_T16-T30/
    │   ├── 第三轮_固化与进化_T31-T45/
    │   └── 白箱化验证点/
    ├── 百科全书系统/               # master-mentor管理目录
    │   ├── 00_系统文档/
    │   ├── 01_基础学科知识库/
    │   ├── 02_通用知识库/
    │   ├── 03_领域知识库/
    │   └── 04_行业知识库/
    └── 私人图书馆/                # learning-hacker输出目录
        ├── 向量数据库/
        ├── 自动化脚本/
        ├── FAISS索引/
        └── 语义索引/
```

---

## 🔄 五角色协作关系

### 协作矩阵

| 角色 | math-professor | master-mentor | wen-shi-expert | learning-hacker | enterprise-doctor |
|------|----------------|---------------|----------------|-----------------|------------------|
| **math-professor** | - | 质量审核 | 知识共享 | 向量生成协作 | 医学分析协作 |
| **master-mentor** | 质量审核 | - | 任务协调 | 脚本开发协作 | 医学项目管理 |
| **wen-shi-expert** | 知识共享 | 任务协调 | - | 语义处理协作 | 医学知识共享 |
| **learning-hacker** | 向量生成协作 | 脚本开发协作 | 语义处理协作 | - | 医学向量生成 |
| **enterprise-doctor** | 医学分析协作 | 医学项目管理 | 医学知识共享 | 医学向量生成 | - |

### 协作场景

#### 场景1：医疗健康行业项目（IND-MED）

**主要角色**：enterprise-doctor
**协作角色**：math-professor、wen-shi-expert、learning-hacker

**协作流程**：
1. enterprise-doctor接收医疗健康项目
2. wen-shi-expert提供医学知识库
3. math-professor进行医学数据分析
4. learning-hacker生成医学向量索引
5. wen-shi-expert优化医学语义检索
6. enterprise-doctor进行医药级严谨性验证
7. enterprise-doctor输出医疗报告

#### 场景2：语义检索优化项目

**主要角色**：wen-shi-expert（语义检索功能）
**协作角色**：learning-hacker、math-professor

**协作流程**：
1. wen-shi-expert接收语义检索优化项目
2. wen-shi-expert分析检索性能瓶颈
3. learning-hacker优化向量索引
4. math-professor进行检索算法优化
5. wen-shi-expert输出检索优化报告

#### 场景3：医药级严谨性验证项目

**主要角色**：enterprise-doctor
**协作角色**：wen-shi-expert、math-professor、learning-hacker

**协作流程**：
1. enterprise-doctor接收严谨性验证项目
2. wen-shi-expert提供医学知识库
3. learning-hacker生成医学向量索引
4. enterprise-doctor执行Self-RAG工作流
5. enterprise-doctor进行严谨性评分
6. enterprise-doctor进行幻觉检测
7. enterprise-doctor输出严谨性报告

---

## 📊 核心模块详解

### 1. HugeGraph 知识关联系统

**文件**: `HugeGraph/knowledge_system.py`

**功能**:
- HugeGraph 连接和管理
- 图谱模式定义
- 节点和边的 CRUD 操作
- Gremlin 查询执行
- 统计信息获取

**主要类**:
- `HugeGraphKnowledgeSystem`: 知识图谱系统核心类

### 2. 图查询 API 接口

**文件**: `HugeGraph/graph_query_api.py`

**功能**:
- 实体三元组查询
- 邻居节点查询
- 路径查找
- 子图提取
- PageRank 和中心性分析

**主要类**:
- `GraphQueryAPI`: 图查询 API
- `Agent3_4_QueryInterface`: Agent 3 & 4 专用接口

### 3. 语义检索系统

**文件**: `SemanticRetrieval/semantic_retrieval_system.py`

**功能**:
- 查询改写（同义词扩展、层次扩展、上下文扩展、查询分解）
- 语义检索
- Context Injection
- 结果去重和排序

**主要类**:
- `QueryRewriter`: 查询改写器
- `ContextInjector`: 上下文注入器
- `SemanticRetriever`: 语义检索器
- `Agent1_2_SemanticInterface`: Agent 1 & 2 专用接口

### 4. Self-RAG 工作流

**文件**: `MedicalGradeRigor/self_rag_workflow.py`

**功能**:
- 并行检索（Vector + Graph）
- 证据评分
- 内容生成
- 幻觉检测
- 工作流执行

**主要类**:
- `EvidenceGrader`: 证据评分器
- `HallucinationDetector`: 幻觉检测器
- `SelfRAGWorkflow`: Self-RAG 工作流引擎

### 5. 严谨性评分系统

**文件**: `MedicalGradeRigor/rigor_scoring_system.py`

**功能**:
- 多维度严谨性评分
- 准确性、完整性、一致性、相关性、清晰度、可验证性
- 综合评估和建议生成

**主要类**:
- `RigorScoringSystem`: 严谨性评分系统
- `LineageTrackingSystem`: 溯源跟踪系统

### 6. 全链路溯源系统

**文件**: `MedicalGradeRigor/full_chain_lineage.py`

**功能**:
- 追踪链记录
- 版本差异计算
- 谱系树可视化
- 导出功能

**主要类**:
- `FullChainLineageSystem`: 全链路溯源系统

---

## 🎯 核心特性

### 1. 医药级严谨性工作流

#### 多维检索并行 (Hybrid Retrieval)

- **Agent 1-2 (Vector)**：从向量库中提取语义相关的临床试验、药典描述
- **Agent 3-4 (Graph)**：从图数据库中提取确定性的实体关系（如：药物A -> 禁忌 -> 症状B），作为硬性约束

#### 严谨性评分 (Grading)

使用 LangChain 的 `Chain of Thought` (CoT) 对检索到的片段进行评分，剔除低相关或冲突信息。

#### 幻觉检测 (Hallucination Check)

在文字生成后，增加一个独立的 **Verification Agent**，对比生成内容与 HugeGraph 中的三元组知识，若不一致则立即打回重写。

### 2. 全链路溯源 (Full Chain Lineage)

系统记录从查询到响应的完整链路，包括：

- 查询接收
- 检索过程
- 证据评分
- 内容生成
- 验证过程
- 响应返回

每个步骤都有时间戳、数据来源和元数据记录。

### 3. 确定性核查 (Fact-Checking)

通过图数据库中的确定性三元组知识，对生成内容进行核查：

- 实体关系验证
- 事实一致性检查
- 逻辑完整性评估

### 4. 版本差异增量显示 (Version Diff)

系统支持内容版本管理，能够：

- 追踪内容变更历史
- 显示版本间的差异
- 提供增量更新视图

---

## 📋 配置说明

### 系统配置文件

**文件**: `config/system_config.json`

**主要配置项**:

1. **HugeGraph 配置**
   - host, port, graph
   - timeout, retry_count
   - connection_pool_size

2. **向量数据库配置**
   - type (chroma/qdrant)
   - host, port
   - collection_name
   - embedding_model

3. **语义检索配置**
   - max_context_length
   - max_results_per_query
   - query_rewrite_strategies

4. **Self-RAG 工作流配置**
   - parallel_retrieval
   - evidence_grading
   - hallucination_detection
   - generation

5. **严谨性评分配置**
   - dimensions (accuracy, completeness, consistency, etc.)
   - overall_thresholds

6. **溯源跟踪配置**
   - enabled
   - max_chain_depth
   - retention_days

---

## 🚀 使用指南

### 快速开始

1. **安装依赖**
```bash
pip install requests networkx
```

2. **配置系统**
编辑 `config/system_config.json`，设置 HugeGraph 和向量数据库连接信息。

3. **初始化系统**
```python
from HugeGraph.knowledge_system import HugeGraphKnowledgeSystem

system = HugeGraphKnowledgeSystem('config/system_config.json')
if system.connect():
    system.initialize_schema()
```

4. **执行查询**
```python
from MedicalGradeRigor.self_rag_workflow import SelfRAGWorkflow

workflow = SelfRAGWorkflow(semantic_interface, graph_interface)
result = workflow.execute_workflow('你的查询问题')
```

### API 接口

系统提供 RESTful API 接口，支持以下操作：

- `POST /api/query` - 执行查询
- `GET /api/lineage/{chain_id}` - 获取追踪链
- `GET /api/diff/{diff_id}` - 获取版本差异
- `GET /api/statistics` - 获取系统统计信息

---

## 📊 监控指标

### 输入层监控指标

| 指标名称 | 目标值 | 监控频率 | 告警阈值 |
|---------|-------|---------|---------|
| **IT项目创建成功率** | >99% | 每小时 | <95% |
| **非IT项目创建成功率** | >99% | 每小时 | <95% |
| **项目类型识别准确率** | >98% | 每小时 | <90% |
| **行业识别准确率** | >98% | 每小时 | <90% |
| **任务路由成功率** | >99% | 每小时 | <95% |

### 管理层监控指标

| 指标名称 | 目标值 | 监控频率 | 告警阈值 |
|---------|-------|---------|---------|
| **知识查询响应时间** | <1秒 | 实时 | >3秒 |
| **知识引用成功率** | >99% | 每小时 | <95% |
| **知识索引更新延迟** | <5秒 | 实时 | >30秒 |
| **跨角色协作成功率** | >98% | 每小时 | <90% |

### 输出层监控指标

| 指标名称 | 目标值 | 监控频率 | 告警阈值 |
|---------|-------|---------|---------|
| **任务执行成功率** | >98% | 每小时 | <90% |
| **知识沉淀成功率** | >98% | 每小时 | <90% |
| **报告生成成功率** | >99% | 每小时 | <95% |
| **输出文件完整性** | 100% | 每小时 | <95% |

---

## 📝 相关文档

- **README.md**: 系统使用文档
- **SYSTEM_ARCHITECTURE.md**: 系统架构文档
- **config/system_config.json**: 系统配置文件
- **config/knowledge_graph_config.json**: 知识图谱配置文件
- **wen-shi-expert目录管理总览.md**: wen-shi-expert目录管理文档
- **T1-T45流水线四角色协同管理方案_含输入层.md**: 五角色协同管理方案

---

## 🔚 文档结束

本主目录文档详细描述了医药级严谨性知识图谱系统的完整架构、五角色协同管理、核心模块功能、配置说明和使用指南。系统基于 HugeGraph 和语义检索，采用 Self-RAG 架构，支持全链路溯源、确定性核查和版本差异增量显示，为医疗健康行业项目提供医药级的严谨性验证。

系统已完全集成到 T1-T45流水线五角色协同管理方案中，作为 enterprise-doctor（企业医生）角色的核心功能模块，实现了与 math-professor、master-mentor、wen-shi-expert、learning-hacker 的无缝协作。