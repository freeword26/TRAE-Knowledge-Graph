// 永久保留 [KEEP]
# 医药级严谨性知识图谱系统 - 系统架构文档

## 1. 系统概述

本系统是一个基于 **HugeGraph** 和 **语义检索** 的医药级严谨性生成系统，采用 **Self-RAG** 架构，确保每个生成步骤都经过"证据对齐"。系统支持 **全链路溯源（Lineage）**、**确定性核查（Fact-Checking）** 以及 **版本差异增量显示**。

系统采用 **五角色协同架构**：**math-professor（数学教授）、master-mentor（全能导师）、wen-shi-expert（文史哲专家，含semantic-search-expert功能模块）、learning-hacker（学习黑客）、enterprise-doctor（企业医生）**，实现全流程覆盖。

### 1.1 核心目标

- **医药级严谨性**：通过多维检索、证据评分、幻觉检测确保生成内容的准确性和可靠性
- **全链路溯源**：记录从查询到响应的完整链路，支持审计和回溯
- **确定性核查**：基于图数据库中的确定性三元组知识进行事实核查
- **版本差异显示**：支持内容版本管理，显示版本间的差异
- **五角色协同**：通过不同角色的专业能力互补，实现全流程的知识管理和内容生成

### 1.2 技术栈

- **图数据库**：HugeGraph（开源图数据库）
- **向量数据库**：Chroma/Qdrant（轻量化向量库）
- **检索算法**：语义检索 + 图查询
- **评分机制**：Chain of Thought (CoT) 证据评分
- **检测机制**：幻觉检测、严谨性评分
- **角色架构**：五角色协同工作流

### 1.3 五角色定位

- **math-professor（数学教授）**：数学建模、算法审计、逻辑验证、知识图谱构建、数据库架构设计的主导者
- **master-mentor（全能导师）**：知识库构建主导者、跨域知识融合、质量把控、全局协调
- **wen-shi-expert（文史哲专家）**：人文社科与知识管理专家、语义理解、知识提取、知识卡片生成、语义检索与知识匹配（含semantic-search-expert功能模块）
- **learning-hacker（学习黑客）**：学习路径设计、技能树构建、知识卡片应用、学习效果评估
- **enterprise-doctor（企业医生）**：医药级严谨性工作流专家、医疗健康行业项目、严谨性验证、医学知识库构建、医学数据分析

## 2. 系统架构

### 2.1 整体架构图

```
┌─────────────────────────────────────────────────────────────────┐
│                        用户查询接口                              │
│                    (REST API / SDK)                             │
└────────────────────────┬────────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│                     Self-RAG 工作流引擎                          │
│                  (MedicalGradeKnowledgeSystem)                   │
│                                                                   │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │                  五角色协同层                            │  │
│  │                                                           │  │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │  │
│  │  │math-professor│  │master-mentor │  │wen-shi-expert│  │  │
│  │  │  数学教授    │  │  全能导师    │  │  文史哲专家  │  │  │
│  │  │              │  │              │  │              │  │  │
│  │  │- 形式化推导  │  │- 知识库构建  │  │- 语义理解    │  │  │
│  │  │- 算法审计    │  │- 跨域融合    │  │- 知识提取    │  │  │
│  │  │- 逻辑验证    │  │- 质量把控    │  │- 知识卡片    │  │  │
│  │  │- 图谱构建    │  │- 全局协调    │  │- 语义检索    │  │  │
│  │  └──────────────┘  └──────────────┘  └──────────────┘  │  │
│  │                                                           │  │
│  │  ┌──────────────┐  ┌──────────────┐                      │  │
│  │  │learning-hacker│ │enterprise-    │                      │  │
│  │  │  学习黑客    │ │doctor        │                      │  │
│  │  │              │ │  企业医生    │                      │  │
│  │  │- 学习路径    │ │              │                      │  │
│  │  │- 技能树构建  │ │- 严谨性验证  │                      │  │
│  │  │- 知识卡片    │ │- 医学知识库  │                      │  │
│  │  │- 效果评估    │ │- 医学分析    │                      │  │
│  │  └──────────────┘  └──────────────┘                      │  │
│  └───────────────────────────────────────────────────────────┘  │
└──────┬──────────────────────────────────────────┬───────────────┘
       │                                          │
       ▼                                          ▼
┌──────────────────────────┐          ┌──────────────────────────┐
│   Agent 1-2              │          │   Agent 3-4              │
│   (Vector检索)           │          │   (Graph查询)            │
│                          │          │                          │
│  - 查询改写              │          │  - 实体三元组查询        │
│  - 语义检索              │          │  - 邻居节点查询          │
│  - Context Injection     │          │  - 路径查找              │
│  - 结果去重              │          │  - 子图提取              │
└────────┬─────────────────┘          └────────┬─────────────────┘
         │                                     │
         └──────────────┬────────────────────┘
                        ▼
              ┌──────────────────────────┐
              │   证据评分系统           │
              │   (EvidenceGrader)       │
              │                          │
              │  - 相关性评分            │
              │  - 一致性评分            │
              │  - 完整性评分            │
              │  - 综合评分              │
              └────────┬─────────────────┘
                       │
                       ▼
              ┌──────────────────────────┐
              │   内容生成               │
              │   (Generation)          │
              │                          │
              │  - 基于证据生成          │
              │  - 多轮迭代              │
              │  - 质量控制              │
              └────────┬─────────────────┘
                       │
                       ▼
              ┌──────────────────────────┐
              │   幻觉检测               │
              │   (HallucinationDetector)│
              │                          │
              │  - 声明提取              │
              │  - 证据验证              │
              │  - 一致性检查            │
              │  - 幻觉评分              │
              └────────┬─────────────────┘
                       │
                       ▼
              ┌──────────────────────────┐
              │   严谨性评分             │
              │   (RigorScoringSystem)   │
              │                          │
              │  - 准确性评分            │
              │  - 完整性评分            │
              │  - 一致性评分            │
              │  - 相关性评分            │
              │  - 清晰度评分            │
              │  - 可验证性评分          │
              └────────┬─────────────────┘
                       │
                       ▼
              ┌──────────────────────────┐
              │   全链路溯源             │
              │   (FullChainLineage)     │
              │                          │
              │  - 追踪链记录            │
              │  - 版本差异计算          │
              │  - 谱系树可视化          │
              │  - 导出功能              │
              └────────┬─────────────────┘
                       │
                       ▼
              ┌──────────────────────────┐
              │   响应返回               │
              │   (Response)             │
              │                          │
              │  - 生成内容              │
              │  - 严谨性评分            │
              │  - 溯源信息              │
              │  - 版本差异              │
              └──────────────────────────┘
```

### 2.2 模块依赖关系

```
MedicalGradeKnowledgeSystem (主系统)
├── FiveRoleCollaboration (五角色协同模块)
│   ├── math_professor (数学教授模块)
│   │   ├── formal_derivation (形式化推导)
│   │   ├── algorithm_auditing (算法审计)
│   │   ├── logical_verification (逻辑验证)
│   │   ├── knowledge_graph_construction (知识图谱构建)
│   │   └── database_architecture_design (数据库架构设计)
│   ├── master_mentor (全能导师模块)
│   │   ├── knowledge_base_construction (知识库构建)
│   │   ├── cross_domain_fusion (跨域融合)
│   │   ├── quality_control (质量把控)
│   │   └── global_coordination (全局协调)
│   ├── wen_shi_expert (文史哲专家模块)
│   │   ├── semantic_understanding (语义理解)
│   │   ├── knowledge_extraction (知识提取)
│   │   ├── knowledge_card_generation (知识卡片生成)
│   │   └── semantic_retrieval (语义检索 - 含semantic-search-expert功能模块)
│   ├── learning_hacker (学习黑客模块)
│   │   ├── learning_path_design (学习路径设计)
│   │   ├── skill_tree_construction (技能树构建)
│   │   ├── knowledge_card_application (知识卡片应用)
│   │   └── learning_effect_assessment (学习效果评估)
│   └── enterprise_doctor (企业医生模块)
│       ├── rigor_verification (严谨性验证)
│       ├── medical_knowledge_base (医学知识库构建)
│       ├── medical_data_analysis (医学数据分析)
│       └── medical_decision_support (医学决策支持)
├── HugeGraph (图数据库模块)
│   ├── knowledge_system.py (知识图谱系统)
│   └── graph_query_api.py (图查询 API)
├── SemanticRetrieval (语义检索模块)
│   └── semantic_retrieval_system.py (语义检索系统)
└── MedicalGradeRigor (严谨性模块)
    ├── self_rag_workflow.py (Self-RAG 工作流)
    ├── rigor_scoring_system.py (严谨性评分系统)
    └── full_chain_lineage.py (全链路溯源系统)
```

## 3. 五角色协同架构详解

### 3.1 角色定位与职责

#### 3.1.1 math-professor（数学教授）- 数学建模与算法审计专家

**核心定位**：数学建模、算法审计、逻辑验证、知识图谱构建、数据库架构设计的主导者

**主要职责**：
- 形式化推导：数学建模、公理应用、归纳法证明、反证法证明、构造法证明、形式化验证、LaTeX公式渲染
- 算法审计：时间复杂度分析、空间复杂度分析、性能瓶颈识别、优化方案设计、算法正确性证明、复杂度库查询、审计验证集应用
- 逻辑验证：形式化验证、不变式分析、矛盾检测、漏洞识别、逻辑一致性检查、前置/后置条件验证、循环不变式验证
- 知识图谱构建：图谱设计、图论算法应用、Gremlin查询优化、GNN推理、图谱关系设计、图谱性能优化、图论算法库查询
- 数据库架构设计：向量数据库构建、图数据库构建、时序数据库构建、元数据库构建、配置数据库构建、缓存数据库构建、日志数据库构建、文件系统数据库构建

**技术特点**：
- 擅长数学公理与公式集（图论、线性代数、非线性动力学、统计学分布模型）
- 熟练使用算法复杂度库（排序、搜索、图遍历的时间/空间复杂度分析）
- 掌握审计验证集（逻辑悖论、代码逻辑漏洞的数学证明模型）
- 精通Gremlin优化向量（针对HugeGraph的图查询语句路径优化，追求O(log n)级效率）

#### 3.1.2 master-mentor（全能导师）- 知识库构建与跨域融合专家

**核心定位**：知识库构建主导者、跨域知识融合、质量把控、全局协调

**主要职责**：
- 知识库构建：知识库架构设计、知识库内容管理、知识库质量控制、知识库版本管理
- 跨域融合：IT项目与非IT项目融合、多领域知识整合、跨角色知识共享、知识图谱跨域连接
- 质量把控：内容质量评估、知识卡片验证、知识一致性检查、知识完整性验证
- 全局协调：角色协同管理、任务分配协调、进度跟踪管理、资源优化配置

**技术特点**：
- 深刻理解OADI循环和T1-T45流水线
- 熟练掌握知识卡片系统（原子笔记、概念笔记、方法笔记、主题笔记、索引笔记、行动笔记）
- 精通跨域知识融合技术
- 具备全局视角和协调能力

#### 3.1.3 wen-shi-expert（文史哲专家）- 语义理解与知识提取专家

**核心定位**：人文社科与知识管理专家、语义理解、知识提取、知识卡片生成、语义检索与知识匹配

**主要职责**：
- 语义理解：全流程（T1-T45）语义理解、自然语言处理、语义分析、语义推理
- 知识提取：实体识别、关系抽取、属性提取、事件抽取、知识图谱构建
- 知识卡片生成：原子笔记生成、概念笔记生成、方法笔记生成、主题笔记生成、索引笔记生成、行动笔记生成
- 语义检索与知识匹配（semantic-search-expert功能模块）：语义检索系统、知识匹配算法、查询改写策略、结果排序优化

**技术特点**：
- 精通语义检索技术（同义词扩展、层次扩展、上下文扩展、查询分解）
- 熟练使用向量数据库（Chroma/Qdrant）
- 掌握知识卡片生成和验证技术
- 具备深厚的人文社科背景

#### 3.1.4 learning-hacker（学习黑客）- 学习路径设计与技能树构建专家

**核心定位**：学习路径设计、技能树构建、知识卡片应用、学习效果评估

**主要职责**：
- 学习路径设计：个性化学习路径规划、学习目标设定、学习进度跟踪、学习效果优化
- 技能树构建：技能树架构设计、技能节点定义、技能关系映射、技能等级评估
- 知识卡片应用：知识卡片推荐、知识卡片关联、知识卡片应用场景、知识卡片效果评估
- 学习效果评估：学习效果量化、学习行为分析、学习成果验证、学习路径优化

**技术特点**：
- 精通学习科学理论
- 熟练掌握技能树构建技术
- 具备数据分析和机器学习能力
- 擅长个性化推荐算法

#### 3.1.5 enterprise-doctor（企业医生）- 医药级严谨性工作流专家

**核心定位**：医药级严谨性工作流专家、医疗健康行业项目、严谨性验证、医学知识库构建、医学数据分析

**主要职责**：
- 严谨性验证：医药级严谨性验证、事实核查、证据验证、一致性检查、完整性验证
- 医学知识库构建：医学知识图谱构建、医学知识卡片生成、医学知识库管理、医学知识库更新
- 医学数据分析：医学数据处理、医学统计分析、医学数据可视化、医学数据挖掘
- 医学决策支持：医学诊断辅助、医学治疗方案推荐、医学风险评估、医学预后预测

**技术特点**：
- 精通医药级严谨性工作流
- 熟练掌握Self-RAG架构
- 具备深厚的医学背景
- 精通严谨性评分系统（准确性、完整性、一致性、相关性、清晰度、可验证性）

### 3.2 角色协同关系

#### 3.2.1 协同架构

```
┌─────────────────────────────────────────────────────────────┐
│                     五角色协同架构                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌──────────────┐                                          │
│  │math-professor│  ← 主导者（数学建模、算法审计、逻辑验证）  │
│  │  数学教授    │                                          │
│  └──────┬───────┘                                          │
│         │                                                  │
│         ├── 互补协同 ───────────────────────────────┐      │
│         │                                            │      │
│  ┌──────▼───────┐                          ┌────────▼─────┐│
│  │master-mentor │  ← 知识库构建主导者           │wen-shi-     ││
│  │  全能导师    │                            │expert        ││
│  └──────────────┘                            │文史哲专家    ││
│                                             └──────────────┘│
│         │                                            │      │
│         │                                            │      │
│  ┌──────▼───────┐                          ┌────────▼─────┐│
│  │learning-     │                          │enterprise-    ││
│  │hacker        │                          │doctor         ││
│  │学习黑客      │                          │企业医生       ││
│  └──────────────┘                          └──────────────┘│
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

#### 3.2.2 协同模式

**主导者模式**
- math-professor作为三角色中的主导者，负责数学建模、算法审计、逻辑验证等核心任务
- master-mentor和wen-shi-expert作为知识库构建的主导者，负责知识库构建、跨域融合、语义理解等任务

**互补协同模式**
- master-mentor与wen-shi-expert之间为互补协同关系
- master-mentor负责全局协调、质量把控、跨域融合
- wen-shi-expert负责语义理解、知识提取、知识卡片生成、语义检索
- 两者共同主导知识库构建，实现优势互补

**专业分工模式**
- learning-hacker专注于学习路径设计、技能树构建、知识卡片应用、学习效果评估
- enterprise-doctor专注于医药级严谨性工作流、严谨性验证、医学知识库构建、医学数据分析

**跨角色协作模式**
- 五角色之间通过共享知识库、协同工作流、统一接口实现跨角色协作
- 每个角色都有明确的职责边界和协作接口
- 通过角色协同层实现统一管理和协调

### 3.3 协同工作流

#### 3.3.1 知识库构建工作流

```
1. 需求分析（master-mentor主导）
   ↓
2. 语义理解（wen-shi-expert）
   ↓
3. 知识提取（wen-shi-expert）
   ↓
4. 知识卡片生成（wen-shi-expert）
   ↓
5. 逻辑验证（math-professor）
   ↓
6. 质量把控（master-mentor）
   ↓
7. 跨域融合（master-mentor）
   ↓
8. 知识图谱构建（math-professor）
   ↓
9. 严谨性验证（enterprise-doctor）
   ↓
10. 知识库更新（master-mentor）
```

#### 3.3.2 学习路径设计工作流

```
1. 学习需求分析（learning-hacker）
   ↓
2. 技能树构建（learning-hacker）
   ↓
3. 知识卡片推荐（learning-hacker）
   ↓
4. 学习路径规划（learning-hacker）
   ↓
5. 学习效果评估（learning-hacker）
   ↓
6. 路径优化（learning-hacker + math-professor）
```

#### 3.3.3 严谨性验证工作流

```
1. 内容生成（wen-shi-expert）
   ↓
2. 事实核查（enterprise-doctor）
   ↓
3. 证据验证（enterprise-doctor）
   ↓
4. 一致性检查（math-professor）
   ↓
5. 完整性验证（enterprise-doctor）
   ↓
6. 严谨性评分（enterprise-doctor）
   ↓
7. 质量把控（master-mentor）
```

## 4. 核心模块详解

### 4.1 HugeGraph 知识关联系统

#### 4.1.1 模块功能

- **图谱管理**：连接和管理 HugeGraph 实例
- **模式定义**：定义顶点和边的模式
- **CRUD 操作**：节点和边的增删改查
- **Gremlin 查询**：执行复杂的图查询
- **统计信息**：获取图谱的统计信息

#### 4.1.2 核心类

**HugeGraphKnowledgeSystem**
```python
class HugeGraphKnowledgeSystem:
    def __init__(self, config_path: str)
    def connect(self) -> bool
    def initialize_schema(self) -> bool
    def add_vertex(self, label: str, properties: Dict) -> Optional[Dict]
    def add_edge(self, label: str, out_vertex: str, in_vertex: str, 
                 properties: Optional[Dict] = None) -> Optional[Dict]
    def execute_gremlin(self, script: str) -> Optional[Dict]
    def get_statistics(self) -> Dict[str, Any]
```

#### 4.1.3 数据模型

**顶点类型**
- IT：IT 脚本节点
- KNO：非 IT 知识节点
- Person：人物节点
- Organization：组织节点
- Project：项目节点
- Task：任务节点
- Document：文档节点
- Concept：概念节点
- Skill：技能节点

**边类型**
- SUB_TASK_OF：子任务关系
- DEPENDS_ON：依赖关系
- REFERENCES：引用关系
- RELATED_TO：相关关系
- BELONGS_TO：属于关系
- MANAGES：管理关系
- REQUIRES：需要关系

### 4.2 图查询 API 接口

#### 4.2.1 模块功能

- **实体三元组查询**：查询实体的所有三元组关系
- **邻居节点查询**：查询实体的邻居节点
- **路径查找**：查找两个实体之间的最短路径
- **子图提取**：提取实体的子图
- **中心性分析**：PageRank、度中心性等

#### 4.2.2 核心类

**Agent3_4_QueryInterface**
```python
class Agent3_4_QueryInterface:
    def __init__(self, knowledge_system: HugeGraphKnowledgeSystem)
    def query_entity_triples(self, entity: str, 
                            entity_type: Optional[str] = None) -> Dict[str, Any]
    def query_entity_relations(self, entity: str, 
                                relation_types: Optional[List[str]] = None) -> Dict[str, Any]
    def query_entity_context(self, entity: str, max_depth: int = 2) -> Dict[str, Any]
    def query_entity_path(self, source: str, target: str, 
                          max_depth: int = 3) -> Dict[str, Any]
    def get_knowledge_structure(self, entity: str) -> Dict[str, Any]
```

### 4.3 语义检索系统

#### 4.3.1 模块功能

- **查询改写**：同义词扩展、层次扩展、上下文扩展、查询分解
- **语义检索**：基于向量相似度的语义检索
- **Context Injection**：将检索到的内容注入到 LLM 上下文中
- **结果去重**：去除重复的检索结果

#### 4.3.2 核心类

**Agent1_2_SemanticInterface**
```python
class Agent1_2_SemanticInterface:
    def __init__(self, synonym_dict: Optional[Dict] = None,
                 max_context_length: int = 4000)
    def semantic_search(self, query: str, 
                        max_results: int = 20,
                        strategies: Optional[List[QueryRewriteStrategy]] = None) -> Dict[str, Any]
    def get_context_for_llm(self, query: str, max_results: int = 10) -> str
```

#### 4.3.3 查询改写策略

**同义词扩展 (Synonym Expansion)**
- 使用同义词词典扩展查询
- 生成多个语义相似的查询

**层次扩展 (Hierarchy Expansion)**
- 基于实体类型的层次关系扩展查询
- 例如："政策" → "行业政策" → "财税政策"

**上下文扩展 (Context Expansion)**
- 添加上下文前缀扩展查询
- 例如："政策" → "关于政策" → "涉及政策"

**查询分解 (Query Decomposition)**
- 将复合查询分解为多个简单查询
- 例如："政策和技术" → "政策" + "技术"

### 4.4 Self-RAG 工作流

#### 4.4.1 模块功能

- **并行检索**：同时执行向量检索和图查询
- **证据评分**：对检索到的证据进行多维度评分
- **内容生成**：基于评分后的证据生成内容
- **幻觉检测**：检测生成内容中的幻觉
- **工作流管理**：管理整个工作流的执行

#### 4.4.2 核心类

**SelfRAGWorkflow**
```python
class SelfRAGWorkflow:
    def __init__(self, semantic_interface: Agent1_2_SemanticInterface,
                 graph_interface: Agent3_4_QueryInterface)
    def execute_workflow(self, query: str,
                         max_vector_results: int = 10,
                         max_graph_results: int = 10,
                         min_evidence_score: float = 0.6,
                         max_hallucination_score: float = 0.3) -> Dict[str, Any]
```

#### 4.4.3 工作流步骤

**步骤 1：并行检索**
- Agent 1-2：执行向量检索
- Agent 3-4：执行图查询
- 合并检索结果

**步骤 2：证据评分**
- 计算每个证据的相关性评分
- 计算每个证据的一致性评分
- 计算每个证据的完整性评分
- 计算综合评分并过滤

**步骤 3：内容生成**
- 基于评分后的证据生成内容
- 支持多轮迭代生成

**步骤 4：幻觉检测**
- 提取生成内容中的声明
- 验证每个声明的真实性
- 计算幻觉评分

**步骤 5：结果返回**
- 返回生成内容
- 返回严谨性评分
- 返回溯源信息

### 4.5 严谨性评分系统

#### 4.5.1 模块功能

- **多维度评分**：准确性、完整性、一致性、相关性、清晰度、可验证性
- **综合评估**：基于维度权重计算综合评分
- **建议生成**：根据评分结果生成改进建议

#### 4.5.2 核心类

**RigorScoringSystem**
```python
class RigorScoringSystem:
    def __init__(self, dimension_weights: Optional[Dict[RigorDimension, float]] = None)
    def assess_rigor(self, content: str,
                    evidence: List[Dict[str, Any]],
                    query: str,
                    context: Optional[Dict[str, Any]] = None) -> OverallRigorAssessment
```

#### 4.5.3 评分维度

**准确性 (Accuracy)**
- 证据验证度
- 官方来源比例
- 内容长度合理性

**完整性 (Completeness)**
- 内容长度
- 查询词覆盖率

**一致性 (Consistency)**
- 与之前内容的一致性
- 证据来源的多样性

**相关性 (Relevance)**
- 与查询的相似度
- 关键词匹配度

**清晰度 (Clarity)**
- 句子长度
- 专业术语使用

**可验证性 (Verifiability)**
- 证据数量
- 官方证据比例

### 4.6 全链路溯源系统

#### 4.6.1 模块功能

- **追踪链记录**：记录每个工作流的完整执行链路
- **版本差异计算**：计算内容版本之间的差异
- **谱系树可视化**：可视化内容的版本谱系
- **导出功能**：导出追踪链和版本差异

#### 4.6.2 核心类

**FullChainLineageSystem**
```python
class FullChainLineageSystem:
    def create_trace_chain(self, workflow_id: str, 
                           initial_data: Optional[Dict[str, Any]] = None) -> TraceChain
    def add_trace_event(self, chain_id: str, 
                       event_type: TraceEventType,
                       data: Dict[str, Any],
                       parent_event_id: Optional[str] = None,
                       metadata: Optional[Dict[str, Any]] = None) -> TraceEvent
    def create_lineage_tree(self, root_content: str, 
                           metadata: Optional[Dict[str, Any]] = None) -> LineageTree
    def create_version_diff(self, old_node_id: str, 
                           new_node_id: str,
                           tree_id: str) -> VersionDiff
```

#### 4.6.3 追踪事件类型

- QUERY_RECEIVED：查询接收
- RETRIEVAL_STARTED：检索开始
- EVIDENCE_RETRIEVED：证据检索
- EVIDENCE_GRADED：证据评分
- GENERATION_STARTED：生成开始
- GENERATION_COMPLETED：生成完成
- VERIFICATION_STARTED：验证开始
- VERIFICATION_COMPLETED：验证完成
- RESPONSE_RETURNED：响应返回
- ERROR_OCCURRED：错误发生

## 5. 数据流

### 5.1 查询处理流程

```
用户查询
    ↓
五角色协同处理
    ├─ math-professor：逻辑验证、算法审计
    ├─ master-mentor：全局协调、质量把控
    ├─ wen-shi-expert：语义理解、知识提取
    ├─ learning-hacker：学习路径规划（如适用）
    └─ enterprise-doctor：严谨性验证（如适用）
    ↓
查询改写（同义词扩展、层次扩展、上下文扩展、查询分解）
    ↓
并行检索
    ├─ 向量检索（Agent 1-2）
    └─ 图查询（Agent 3-4）
    ↓
证据合并
    ↓
证据评分（相关性、一致性、完整性）
    ↓
证据过滤（基于评分阈值）
    ↓
内容生成（基于过滤后的证据）
    ↓
幻觉检测（声明提取、证据验证、一致性检查）
    ↓
严谨性评分（准确性、完整性、一致性、相关性、清晰度、可验证性）
    ↓
五角色协同验证
    ├─ math-professor：逻辑一致性检查
    ├─ master-mentor：质量把控
    ├─ wen-shi-expert：语义一致性检查
    ├─ learning-hacker：学习效果评估（如适用）
    └─ enterprise-doctor：医药级严谨性验证（如适用）
    ↓
全链路溯源（记录所有步骤）
    ↓
响应返回（生成内容 + 评分 + 溯源信息）
```

### 5.2 数据存储

**HugeGraph**
- 存储实体节点（IT 脚本、非 IT 知识）
- 存储实体关系（三元组）
- 支持复杂的图查询

**向量数据库**
- 存储文档的向量表示
- 支持语义相似度检索
- 提供 Context Injection

**内存缓存**
- 缓存查询结果
- 缓存图谱数据
- 提高查询性能

**追踪数据库**
- 存储追踪链
- 存储版本差异
- 支持溯源查询

## 6. 性能优化

### 6.1 查询优化

- **索引优化**：为常用查询字段创建索引
- **查询缓存**：缓存常用查询结果
- **批量操作**：支持批量节点和边的操作
- **异步执行**：支持异步查询和生成

### 6.2 存储优化

- **数据分片**：大规模数据的分片存储
- **压缩存储**：压缩历史数据
- **定期清理**：清理过期数据
- **备份机制**：定期备份数据

### 6.3 并发优化

- **连接池**：数据库连接池管理
- **并发控制**：限制最大并发数
- **负载均衡**：多实例负载均衡
- **资源限制**：限制资源使用

## 7. 安全性

### 7.1 访问控制

- **身份认证**：支持 API Key 认证
- **权限管理**：基于角色的访问控制
- **审计日志**：记录所有访问和操作

### 7.2 数据安全

- **数据加密**：支持数据传输和存储加密
- **数据脱敏**：敏感数据脱敏处理
- **数据备份**：定期数据备份

### 7.3 系统安全

- **输入验证**：严格的输入验证
- **SQL 注入防护**：参数化查询
- **XSS 防护**：输出转义

## 8. 监控和运维

### 8.1 监控指标

- **系统指标**：CPU、内存、磁盘、网络
- **应用指标**：查询响应时间、错误率、吞吐量
- **业务指标**：查询成功率、严谨性评分分布

### 8.2 日志管理

- **访问日志**：记录所有访问请求
- **错误日志**：记录所有错误信息
- **审计日志**：记录所有关键操作

### 8.3 告警机制

- **系统告警**：系统资源告警
- **应用告警**：应用错误告警
- **业务告警**：业务异常告警

## 9. 扩展性

### 9.1 水平扩展

- **多实例部署**：支持多实例部署
- **负载均衡**：支持负载均衡
- **数据分片**：支持数据分片

### 9.2 功能扩展

- **插件机制**：支持插件扩展
- **自定义评分**：支持自定义评分维度
- **自定义检索**：支持自定义检索策略

## 10. 未来规划

### 10.1 短期规划

- 集成轻量化向量库（Chroma/Qdrant）
- 实现 RESTful API 接口
- 添加 Web 管理界面
- 完善五角色协同工作流
- 优化角色协同机制

### 10.2 中期规划

- 支持多语言查询
- 增强幻觉检测能力
- 优化性能和稳定性
- 扩展五角色协同场景
- 增强跨角色知识共享

### 10.3 长期规划

- 支持分布式部署
- 增强安全性
- 支持更多数据源
- 实现自适应角色协同
- 构建开放的角色生态

## 11. 总结

本系统通过结合 HugeGraph 的图查询能力和语义检索的向量检索能力，实现了医药级的严谨性生成系统。系统采用 Self-RAG 架构，确保每个生成步骤都经过证据对齐，并通过全链路溯源、确定性核查和版本差异增量显示，提供了完整的审计和回溯能力。

系统采用**五角色协同架构**，通过不同角色的专业能力互补，实现全流程的知识管理和内容生成：

- **math-professor（数学教授）**：作为三角色中的主导者，负责数学建模、算法审计、逻辑验证、知识图谱构建、数据库架构设计等核心任务
- **master-mentor（全能导师）**：作为知识库构建的主导者，负责知识库构建、跨域融合、质量把控、全局协调
- **wen-shi-expert（文史哲专家）**：作为知识库构建的主导者，负责语义理解、知识提取、知识卡片生成、语义检索与知识匹配（含semantic-search-expert功能模块）
- **learning-hacker（学习黑客）**：专注于学习路径设计、技能树构建、知识卡片应用、学习效果评估
- **enterprise-doctor（企业医生）**：专注于医药级严谨性工作流、严谨性验证、医学知识库构建、医学数据分析

系统的核心优势在于：

1. **严谨性**：通过多维检索、证据评分、幻觉检测确保生成内容的准确性和可靠性
2. **可追溯性**：通过全链路溯源记录每个步骤，支持审计和回溯
3. **可扩展性**：模块化设计，支持功能扩展和性能优化
4. **易用性**：提供简洁的 API 接口和详细的使用文档
5. **协同性**：通过五角色协同架构，实现专业能力互补和全流程覆盖
6. **灵活性**：支持不同场景下的角色组合和工作流定制

系统适用于需要高严谨性要求的领域，如医疗、金融、法律等，能够为用户提供准确、可靠、可追溯的生成内容。通过五角色协同架构，系统能够更好地满足不同领域的专业需求，提供更加精准和高效的知识服务。