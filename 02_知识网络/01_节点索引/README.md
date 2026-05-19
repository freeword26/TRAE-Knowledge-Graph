// 永久保留 [KEEP]
# 节点索引

## 索引说明
本目录存储知识库中所有节点的索引信息。

## 节点类型
- CASE: 行业历史案例
- DECADE: 10年统计周期
- DOM: 行业领域
- FUSION: 跨学科融合
- KNOW: 行业知识
- PER: 代表人物
- RISK: 行业风险
- SKILL: 行业技能
- TECH: 技术升级迭代
- TREND: 行业趋势

## 索引格式
```json
{
  "node_id": "节点ID",
  "node_type": "节点类型",
  "node_name": "节点名称",
  "attributes": {
    "industry": "所属行业",
    "year": "年份",
    "discipline": "基础学科"
  },
  "connections": ["连接的节点ID列表"]
}
```