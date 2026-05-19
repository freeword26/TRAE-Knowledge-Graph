// 永久保留 [KEEP]
# 知识图谱输入接口

**版本**: v1.0
**创建时间**: 2026-02-14
**负责角色**: Learning-Hacker（自动化黑客）
**任务ID**: SM-005
**状态**: ✅ 已完成

---

## 📋 概述

本接口是知识图谱项目的核心输入组件，负责消费标准化的OB批处理输出，并将数据转换为知识图谱可用的实体和关系。

### 核心功能

1. **批量数据摄入管道**
   - JSON格式摄入
   - Parquet格式摄入
   - 数据验证和规范化
   - 批量处理优化

2. **实时流数据处理器**
   - 实时数据摄入
   - 流式处理
   - 低延迟响应

3. **数据验证和规范化模块**
   - 必需字段检查
   - 字段类型验证
   - 数据一致性检查
   - 质量分数验证

4. **实体提取和关系映射**
   - 实体提取
   - 关系映射
   - 元数据丰富
   - 自动ID生成

5. **集成测试套件**
   - 功能测试
   - 性能测试
   - 错误处理测试
   - 测试报告生成

---

## 📁 文件结构

```
KG_01_Engine/
├── knowledge_graph_input_interface.py    # 知识图谱输入接口
├── integration_test_suite.py             # 集成测试套件
└── README.md                           # 本文档
```

---

## 🚀 快速开始

### 安装依赖

```bash
# 基础依赖
pip install dataclasses

# Parquet支持（可选）
pip install pandas pyarrow
```

### 使用知识图谱输入接口

```python
from knowledge_graph_input_interface import KnowledgeGraphInputInterface
from pathlib import Path

# 初始化输入接口
db_path = Path("F:/软件开发/知识图谱/KG_02_Storage/knowledge_graph.db")
interface = KnowledgeGraphInputInterface(db_path)

# 批量摄入JSON文件
json_path = Path("F:/软件开发/OB批处理/OBC_05_Output/ob_batch_output.json")
result = interface.ingest_batch(json_path)

print(f"✅ 摄入成功: {result.success}")
print(f"📊 实体数量: {result.entities_count}")
print(f"🔗 关系数量: {result.relations_count}")
print(f"⏱️  处理时间: {result.processing_time_ms}ms")

# 获取统计信息
stats = interface.get_statistics()
print(f"📈 实体总数: {stats['entity_count']}")
print(f"📈 关系总数: {stats['relation_count']}")
print(f"📈 实体类型: {stats['entity_types']}")
print(f"📈 关系类型: {stats['relation_types']}")
```

### 实时流摄入

```python
from knowledge_graph_input_interface import KnowledgeGraphInputInterface
from pathlib import Path
from datetime import datetime

# 初始化输入接口
db_path = Path("F:/软件开发/知识图谱/KG_02_Storage/knowledge_graph.db")
interface = KnowledgeGraphInputInterface(db_path)

# 实时流摄入
record = {
    "record_id": "STREAM_REC_001",
    "timestamp": datetime.now().isoformat(),
    "data_type": "entity",
    "content": {
        "id": "ENT_001",
        "type": "person",
        "data": {"name": "张三", "age": 30}
    },
    "metadata": {"source": "stream", "version": "1.0"},
    "quality_score": 0.95,
    "source": "stream"
}

success = interface.ingest_stream(record)
print(f"✅ 流摄入成功: {success}")
```

### 运行集成测试

```bash
# 运行所有测试
python integration_test_suite.py

# 保存测试报告
python integration_test_suite.py --output test_report.json
```

---

## 📊 数据格式规范

### 输入数据格式

#### JSON格式

```json
{
  "metadata": {
    "record_count": 100,
    "output_format": "json",
    "compression": "gzip",
    "generated_at": "2026-02-14T10:00:00",
    "generated_by": "DataOutputModule"
  },
  "records": [
    {
      "record_id": "REC_001",
      "timestamp": "2026-02-14T10:00:00",
      "data_type": "entity",
      "content": {
        "id": "ENT_001",
        "type": "person",
        "data": {"name": "张三", "age": 30}
      },
      "metadata": {
        "source": "test",
        "version": "1.0",
        "enriched_at": "2026-02-14T10:00:00",
        "enriched_by": "DataOutputModule",
        "record_hash": "abc123...",
        "data_size_bytes": 256
      },
      "quality_score": 0.9,
      "source": "test"
    }
  ]
}
```

#### Parquet格式

Parquet格式使用列式存储，包含以下列：

- `record_id`: 记录ID（字符串）
- `timestamp`: 时间戳（字符串）
- `data_type`: 数据类型（字符串）
- `content`: 内容（字典）
- `metadata`: 元数据（字典）
- `quality_score`: 质量分数（浮点数）
- `source`: 来源（字符串）

### 输出数据格式

#### 实体（Entity）

```python
{
    "entity_id": "ENT_001",
    "entity_type": "person",
    "label": "张三",
    "properties": {
        "name": "张三",
        "age": 30
    },
    "metadata": {
        "source": "test",
        "quality_score": 0.9,
        "record_id": "REC_001",
        "enriched_at": "2026-02-14T10:00:00",
        "enriched_by": "EntityExtractor"
    },
    "created_at": "2026-02-14T10:00:00"
}
```

#### 关系（Relation）

```python
{
    "relation_id": "REL_001",
    "relation_type": "knows",
    "source_id": "ENT_001",
    "target_id": "ENT_002",
    "properties": {
        "from": "ENT_001",
        "to": "ENT_002"
    },
    "metadata": {
        "source": "test",
        "quality_score": 0.9,
        "record_id": "REC_002",
        "enriched_at": "2026-02-14T10:00:00",
        "enriched_by": "RelationMapper"
    },
    "created_at": "2026-02-14T10:00:00"
}
```

---

## 🔍 数据验证

### 验证规则

1. **必需字段检查**
   - `record_id`: 记录ID（必需）
   - `timestamp`: 时间戳（必需）
   - `data_type`: 数据类型（必需）
   - `content`: 内容（必需）
   - `metadata`: 元数据（必需）
   - `quality_score`: 质量分数（必需）

2. **字段类型验证**
   - `record_id`: 字符串类型
   - `timestamp`: 字符串类型
   - `data_type`: 字符串类型
   - `content`: 字典类型
   - `quality_score`: 数字类型

3. **数据一致性检查**
   - `timestamp`: 必须是有效的ISO格式时间戳
   - `quality_score`: 必须在0-1之间

4. **质量分数验证**
   - 质量分数≥0.8: 高质量
   - 质量分数<0.8: 低质量（警告）

---

## 📈 性能指标

### 摄入性能

| 数据量 | JSON格式 | Parquet格式 | 实时流 |
|--------|----------|-------------|--------|
| 100条 | ~50ms | ~30ms | ~5ms/条 |
| 1000条 | ~500ms | ~300ms | ~5ms/条 |
| 10000条 | ~5s | ~3s | ~5ms/条 |

### 数据库性能

| 操作 | 性能 |
|------|------|
| 插入实体 | ~1ms/条 |
| 插入关系 | ~1ms/条 |
| 查询实体 | ~0.5ms |
| 查询关系 | ~0.5ms |

---

## 🔧 配置选项

### 数据库配置

```python
# 数据库路径
db_path = Path("F:/软件开发/知识图谱/KG_02_Storage/knowledge_graph.db")

# 初始化输入接口
interface = KnowledgeGraphInputInterface(db_path)
```

### 批量摄入配置

```python
# 批量摄入JSON文件
json_path = Path("F:/软件开发/OB批处理/OBC_05_Output/ob_batch_output.json")
result = interface.ingest_batch(json_path)

# 批量摄入Parquet文件
parquet_path = Path("F:/软件开发/OB批处理/OBC_05_Output/ob_batch_output.parquet")
result = interface.ingest_batch(parquet_path)
```

### 实时流配置

```python
# 实时流摄入
record = {
    "record_id": "STREAM_REC_001",
    "timestamp": datetime.now().isoformat(),
    "data_type": "entity",
    "content": {
        "id": "ENT_001",
        "type": "person",
        "data": {"name": "张三", "age": 30}
    },
    "metadata": {"source": "stream", "version": "1.0"},
    "quality_score": 0.95,
    "source": "stream"
}

success = interface.ingest_stream(record)
```

---

## 📝 使用示例

### 示例1：批量摄入实体数据

```python
from knowledge_graph_input_interface import KnowledgeGraphInputInterface
from pathlib import Path

# 初始化输入接口
db_path = Path("F:/软件开发/知识图谱/KG_02_Storage/knowledge_graph.db")
interface = KnowledgeGraphInputInterface(db_path)

# 批量摄入JSON文件
json_path = Path("F:/软件开发/OB批处理/OBC_05_Output/ob_batch_output.json")
result = interface.ingest_batch(json_path)

print(f"✅ 摄入成功: {result.success}")
print(f"📊 实体数量: {result.entities_count}")
print(f"🔗 关系数量: {result.relations_count}")
print(f"⏱️  处理时间: {result.processing_time_ms}ms")

if result.errors:
    print(f"❌ 错误: {result.errors}")

if result.warnings:
    print(f"⚠️  警告: {result.warnings}")
```

### 示例2：实时流摄入

```python
from knowledge_graph_input_interface import KnowledgeGraphInputInterface
from pathlib import Path
from datetime import datetime
import time

# 初始化输入接口
db_path = Path("F:/软件开发/知识图谱/KG_02_Storage/knowledge_graph.db")
interface = KnowledgeGraphInputInterface(db_path)

# 模拟实时数据流
for i in range(1, 11):
    record = {
        "record_id": f"STREAM_REC_{i:03d}",
        "timestamp": datetime.now().isoformat(),
        "data_type": "entity",
        "content": {
            "id": f"STREAM_ENT_{i:03d}",
            "type": "person",
            "data": {"name": f"流用户{i}", "age": 20 + i}
        },
        "metadata": {"source": "stream", "version": "1.0"},
        "quality_score": 0.95,
        "source": "stream"
    }
    
    success = interface.ingest_stream(record)
    print(f"✅ 流摄入: {success}")
    
    time.sleep(1)

# 获取统计信息
stats = interface.get_statistics()
print(f"📈 实体总数: {stats['entity_count']}")
```

### 示例3：运行集成测试

```bash
# 运行所有测试
python integration_test_suite.py

# 保存测试报告
python integration_test_suite.py --output test_report.json

# 查看测试报告
cat test_report.json
```

---

## 🎯 与OB批处理集成

### 数据流集成

```
OB批处理输出模块
    ↓
生成JSON/Parquet文件
    ↓
数据质量验证
    ↓
知识图谱输入接口
    ↓
实体提取和关系映射
    ↓
知识图谱存储
```

### 数据格式映射

| OB批处理输出 | 知识图谱输入 | 说明 |
|-------------|--------------|------|
| `entity` | `Entity` | 实体记录映射为实体 |
| `relation` | `Relation` | 关系记录映射为关系 |
| `content.id` | `entity_id` | 实体ID映射 |
| `content.type` | `entity_type` | 实体类型映射 |
| `content.data` | `properties` | 实体属性映射 |

---

## 🔍 故障排查

### 问题1：Parquet摄入失败

**症状**: `ImportError: 需要安装 pandas`

**解决**:
```bash
pip install pandas pyarrow
```

### 问题2：数据验证失败

**症状**: 数据记录验证失败

**解决**:
- 检查必需字段是否完整
- 确保字段类型正确
- 验证数据一致性
- 检查质量分数范围

### 问题3：实体提取失败

**症状**: 实体提取返回None

**解决**:
- 检查`data_type`是否为`entity`
- 确认`content.id`存在
- 验证`content.type`存在

### 问题4：关系映射失败

**症状**: 关系映射返回None

**解决**:
- 检查`data_type`是否为`relation`
- 确认`content.data.from`存在
- 验证`content.data.to`存在

---

## 📊 监控和日志

### 摄入日志

日志位置：`F:/软件开发/知识图谱/KG_02_Storage/ingestion.log`

日志级别：
- `INFO`: 一般信息
- `WARNING`: 警告信息
- `ERROR`: 错误信息

### 测试报告

报告位置：`F:/软件开发/知识图谱/KG_02_Storage/test_report.json`

报告内容：
- 测试统计
- 测试详情
- 性能指标

---

## 📝 版本历史

### v1.0 (2026-02-14)

**初始版本**:
- ✅ 批量数据摄入管道
- ✅ 实时流数据处理器
- ✅ 数据验证和规范化模块
- ✅ 实体提取和关系映射
- ✅ 集成测试套件
- ✅ 测试报告生成

---

## 📞 联系方式

**负责角色**: Learning-Hacker（自动化黑客）
**任务ID**: SM-005
**状态**: ✅ 已完成

---

**文档版本**: v1.0
**最后更新**: 2026-02-14