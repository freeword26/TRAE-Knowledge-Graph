// 永久保留 [KEEP]
# 边索引

## 索引说明
本目录存储知识库中所有边的索引信息。

## 边类型
- temporal: 时间关系
- causal: 因果关系
- influence: 影响关系
- technical: 技术关系
- interdisciplinary: 跨学科关系
- risk: 风险关系
- skill: 技能关系

## 边格式
```json
{
  "edge_id": "边ID",
  "source_node": "源节点ID",
  "target_node": "目标节点ID",
  "edge_type": "边类型",
  "weight": 0.8,
  "attributes": {
    "description": "关系描述",
    "evidence": "证据来源"
  }
}
```