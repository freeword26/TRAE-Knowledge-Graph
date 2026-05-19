// 永久保留 [KEEP]
# 医药级严谨性知识图谱系统

## 系统概述

本系统是一个基于 **HugeGraph** 和 **语义检索** 的医药级严谨性生成系统，支持 **全链路溯源（Lineage）**、**确定性核查（Fact-Checking）** 以及 **版本差异增量显示**。系统采用 **Self-RAG** 架构，确保每个生成步骤都经过"证据对齐"。

## 核心特性

### 1. 医药级严谨性工作流 (Medical-Grade Workflow)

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

## 系统架构

```
┌─────────────────────────────────────────────────────────────┐
│                     用户查询接口                              │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────┐
│                  Self-RAG 工作流引擎                          │
└──────┬──────────────────────────────────────────┬───────────┘
       │                                          │
       ▼                                          ▼
┌──────────────────┐                    ┌──────────────────┐
│  Agent 1-2       │                    │  Agent 3-4       │
│  (Vector检索)     │                    │  (Graph查询)     │
└────────┬─────────┘                    └────────┬─────────┘
         │                                       │
         └──────────────┬────────────────────────┘
                        ▼
              ┌──────────────────┐
              │  证据评分系统     │
              │  (Evidence       │
              │   Grading)       │
              └────────┬─────────┘
                       │
                       ▼
              ┌──────────────────┐
              │  内容生成         │
              │  (Generation)    │
              └────────┬─────────┘
                       │
                       ▼
              ┌──────────────────┐
              │  幻觉检测         │
              │  (Hallucination   │
              │   Detection)     │
              └────────┬─────────┘
                       │
                       ▼
              ┌──────────────────┐
              │  严谨性评分       │
              │  (Rigor Scoring)  │
              └────────┬─────────┘
                       │
                       ▼
              ┌──────────────────┐
              │  全链路溯源       │
              │  (Lineage)       │
              └────────┬─────────┘
                       │
                       ▼
              ┌──────────────────┐
              │  版本差异显示     │
              │  (Version Diff)  │
              └────────┬─────────┘
                       │
                       ▼
              ┌──────────────────┐
              │  响应返回         │
              └──────────────────┘
```

## 核心模块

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

**使用示例**:
```python
from HugeGraph.knowledge_system import HugeGraphKnowledgeSystem

system = HugeGraphKnowledgeSystem('config/system_config.json')
if system.connect():
    system.initialize_schema()
    
    # 添加节点
    system.add_vertex('Concept', {
        'name': '财税政策',
        'node_type': 'concept'
    })
    
    # 添加边
    system.add_edge('BELONGS_TO', 'vertex_id_1', 'vertex_id_2')
```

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

**使用示例**:
```python
from HugeGraph.graph_query_api import Agent3_4_QueryInterface
from HugeGraph.knowledge_system import HugeGraphKnowledgeSystem

knowledge_system = HugeGraphKnowledgeSystem('config/system_config.json')
agent_interface = Agent3_4_QueryInterface(knowledge_system)

# 查询实体三元组
result = agent_interface.query_entity_triples('财税政策')

# 查询实体上下文
context = agent_interface.query_entity_context('财税政策', max_depth=2)

# 查询实体路径
path = agent_interface.query_entity_path('财税政策', '法规', max_depth=3)
```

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

**使用示例**:
```python
from SemanticRetrieval.semantic_retrieval_system import Agent1_2_SemanticInterface

agent_interface = Agent1_2_SemanticInterface()

# 语义搜索
result = agent_interface.semantic_search('财税政策的相关规定', max_results=10)

# 获取 LLM 上下文
context = agent_interface.get_context_for_llm('财税政策', max_results=10)
```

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

**使用示例**:
```python
from MedicalGradeRigor.self_rag_workflow import SelfRAGWorkflow
from SemanticRetrieval.semantic_retrieval_system import Agent1_2_SemanticInterface
from HugeGraph.graph_query_api import Agent3_4_QueryInterface
from HugeGraph.knowledge_system import HugeGraphKnowledgeSystem

knowledge_system = HugeGraphKnowledgeSystem('config/system_config.json')
semantic_interface = Agent1_2_SemanticInterface()
graph_interface = Agent3_4_QueryInterface(knowledge_system)

workflow = SelfRAGWorkflow(semantic_interface, graph_interface)

# 执行工作流
result = workflow.execute_workflow(
    query='财税政策的相关规定',
    max_vector_results=10,
    max_graph_results=10,
    min_evidence_score=0.6,
    max_hallucination_score=0.3
)
```

### 5. 严谨性评分系统

**文件**: `MedicalGradeRigor/rigor_scoring_system.py`

**功能**:
- 多维度严谨性评分
- 准确性、完整性、一致性、相关性、清晰度、可验证性
- 综合评估和建议生成

**主要类**:
- `RigorScoringSystem`: 严谨性评分系统
- `LineageTrackingSystem`: 溯源跟踪系统

**使用示例**:
```python
from MedicalGradeRigor.rigor_scoring_system import RigorScoringSystem

rigor_system = RigorScoringSystem()

assessment = rigor_system.assess_rigor(
    content='生成的内容',
    evidence=[{'verified': True, 'source_type': 'official'}],
    query='查询问题'
)

print(f"Overall Score: {assessment.overall_score:.2f}")
print(f"Verification Status: {assessment.verification_status.value}")
```

### 6. 全链路溯源系统

**文件**: `MedicalGradeRigor/full_chain_lineage.py`

**功能**:
- 追踪链记录
- 版本差异计算
- 谱系树可视化
- 导出功能

**主要类**:
- `FullChainLineageSystem`: 全链路溯源系统

**使用示例**:
```python
from MedicalGradeRigor.full_chain_lineage import FullChainLineageSystem

lineage_system = FullChainLineageSystem()

# 创建追踪链
chain = lineage_system.create_trace_chain('workflow_id')
lineage_system.add_trace_event(chain.chain_id, TraceEventType.QUERY_RECEIVED, {'query': 'test'})

# 创建谱系树
tree = lineage_system.create_lineage_tree('初始内容')
node_v2 = lineage_system.add_lineage_node(tree.tree_id, '更新后的内容', tree.root_node_id)

# 创建版本差异
diff = lineage_system.create_version_diff(tree.root_node_id, node_v2.node_id, tree.tree_id)

# 可视化谱系树
print(lineage_system.visualize_lineage_tree(tree.tree_id))
```

## 配置说明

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

## 使用指南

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

### 性能优化

1. **启用缓存**
```json
{
  "cache": {
    "enabled": true,
    "type": "memory",
    "max_size": 1000,
    "ttl": 3600
  }
}
```

2. **调整并发查询数**
```json
{
  "performance": {
    "max_concurrent_queries": 10
  }
}
```

3. **优化查询策略**
- 使用查询改写减少检索次数
- 设置合理的相似度阈值
- 限制返回结果数量

## 监控和日志

系统提供详细的监控和日志功能：

- 查询性能监控
- 错误跟踪
- 资源使用统计
- 工作流执行日志

## 最佳实践

1. **证据质量**
- 优先使用官方来源
- 验证证据的一致性
- 定期更新知识库

2. **严谨性评分**
- 根据应用场景调整维度权重
- 设置合理的阈值
- 定期审查评分结果

3. **溯源管理**
- 定期清理过期数据
- 导出重要追踪链
- 建立备份机制

## 故障排除

### 常见问题

1. **HugeGraph 连接失败**
   - 检查 host 和 port 配置
   - 确认 HugeGraph 服务正在运行
   - 检查网络连接

2. **查询超时**
   - 增加 timeout 配置
   - 优化查询语句
   - 减少返回结果数量

3. **幻觉检测误报**
   - 调整 max_hallucination_score
   - 改进 claim extraction 方法
   - 增加图数据库中的三元组知识

## 扩展开发

### 添加新的评分维度

```python
class CustomRigorScoringSystem(RigorScoringSystem):
    def _score_custom_dimension(self, content, evidence, query):
        # 自定义评分逻辑
        return RigorScore(
            dimension=RigorDimension.CUSTOM,
            score=0.8,
            weight=0.1,
            reasoning="自定义评分",
            evidence_count=len(evidence),
            timestamp=datetime.now()
        )
```

### 集成新的向量数据库

```python
class CustomVectorRetriever:
    def __init__(self, config):
        # 初始化自定义向量数据库
        pass
    
    def search(self, query, max_results):
        # 实现搜索逻辑
        pass
```

## 许可证

本系统仅供学习和研究使用。

## 联系方式

如有问题或建议，请联系开发团队。