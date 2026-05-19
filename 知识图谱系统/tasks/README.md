// 永久保留 [KEEP]
# 术语级单元提取（IPC分类+LLM术语发现）

## 任务信息

| 任务ID | 任务名称 | 优先级 | 预计时长 | 负责Agent | 状态 |
|-------|---------|--------|---------|-----------|------|
| P1-02 | 术语级单元提取（IPC分类+LLM术语发现） | 高 | 1天 | KnowledgeExtractorAgent | 🔄 进行中 |

## 任务描述

实现术语级单元提取功能，包括：

1. **术语提取**：从增强文档中提取技术术语
2. **IPC分类**：对提取的术语进行IPC国际专利分类
3. **LLM术语发现**：利用大语言模型发现潜在术语
4. **术语数据库**：构建术语知识库

## 技术实现

### 核心功能

- **pattern_based**：基于模式的术语提取
- **frequency_based**：基于频率的术语提取
- **llm_based**：基于LLM的术语提取
- **IPC分类**：基于技术领域的自动分类

### 目录结构

```
P1-02_术语级单元提取/
├── src/
│   ├── config.py          # 配置文件
│   └── term_extractor.py   # 术语提取核心实现
├── data/
│   ├── input/             # 输入文档
│   ├── output/            # 输出结果
│   ├── terms/             # 术语存储
│   └── ipc_mapping/       # IPC分类映射
├── logs/                  # 日志文件
├── run_task.py            # 主执行脚本
└── README.md              # 本文档
```

## 环境要求

- Python 3.9+
- 依赖库：无需额外依赖

## 执行方式

### 方法1：直接运行

```bash
# 进入任务目录
cd "f:\软件开发\00-项目规划\02_项目规划\tasks\P1-02_术语级单元提取"

# 运行任务
python run_task.py
```

### 方法2：指定参数运行

```bash
# 指定输入和输出目录
python run_task.py --input "path/to/input" --output "path/to/output"

# 启用详细日志
python run_task.py --verbose
```

## 参数说明

| 参数 | 类型 | 说明 | 默认值 |
|------|------|------|--------|
| --input | str | 输入文档目录路径 | data/input |
| --output | str | 输出结果目录路径 | data/output |
| --verbose | bool | 启用详细日志 | False |

## 输入数据

### 方式1：自动准备

如果 `data/input` 目录为空，系统会自动：
1. 检查 `P1-01_语义增强预处理实现/data/output` 目录
2. 如果存在，使用其中的增强文档
3. 如果不存在，创建示例文档

### 方式2：手动准备

将需要处理的文档放入 `data/input` 目录，支持以下格式：
- .txt
- .md

## 输出结果

处理完成后，结果会保存在 `data/output` 目录：

- `terms_*.json`：每个文档的术语提取结果
- `batch_report.json`：批处理报告
- `task_report.json`：任务执行报告
- `term_statistics.json`：术语统计信息
- `error_report.json`（仅当失败时）：错误报告

## 批处理报告示例

```json
{
  "total_documents": 3,
  "total_terms_extracted": 15,
  "average_terms_per_document": 5,
  "average_quality_score": 0.85,
  "timestamp": 1707465600.0
}
```

## 任务报告示例

```json
{
  "task_id": "P1-02",
  "task_name": "术语级单元提取（IPC分类+LLM术语发现）",
  "start_time": "2026-02-09T10:00:00",
  "end_time": "2026-02-09T10:05:30",
  "status": "completed",
  "progress": 100,
  "results": {
    "total_documents": 3,
    "total_terms_extracted": 15,
    "execution_time_seconds": 330.5,
    "average_execution_time_per_document": 110.17,
    "output_directory": "data/output"
  }
}
```

## 术语数据库

术语数据库保存在 `data/term_database.json`，包含：

```json
{
  "知识图谱": {
    "count": 3,
    "ipc_class": "G",
    "first_seen": 1707465600.0,
    "last_seen": 1707465600.0
  },
  "向量数据库": {
    "count": 2,
    "ipc_class": "G",
    "first_seen": 1707465600.0,
    "last_seen": 1707465600.0
  }
}
```

## 日志文件

日志文件位于 `logs/` 目录：
- `term_extractor.log`：术语提取器日志
- `task_executor.log`：任务执行器日志

## 质量评估

系统会对每个文档的术语提取结果进行质量评估，评估指标包括：

1. **分类覆盖率**：术语被分类的比例
2. **平均置信度**：术语提取的平均置信度

综合评分范围：0-1.0，大于0.7视为合格。

## 故障排除

### 常见问题

1. **输入目录为空**
   - 解决方案：系统会自动使用P1-01的增强文档或创建示例文档

2. **P1-01增强文档不存在**
   - 解决方案：系统会创建示例文档

3. **执行失败**
   - 查看 `logs/` 目录下的日志文件
   - 查看 `data/output/error_report.json`

## 后续任务

完成本任务后，将进入：
- **P1-03**：片段级单元提取（语义边界+关键句+上下文窗口）

## 联系方式

- **负责人**：KnowledgeExtractorAgent
- **端口**：8001
- **监控地址**：http://localhost:8001