// 永久保留 [KEEP]
---
title: HUGEGRAPH_INTEGRATION_GUIDE
source: HUGEGRAPH_INTEGRATION_GUIDE.md
created: 2026-01-07T04:25:10.615313
modified: 2026-01-07T04:25:10.678345
tags: [project-document, auto-synced]
created_at: 2026-02-01 13:01:35
modified_at: 2026-02-01 13:01:35
---

# HugeGraph图数据库集成指南

## 1. 概述

本指南详细介绍如何将现有知识架构与HugeGraph图数据库集成，包括数据迁移、API扩展和应用开发。

## 2. 数据迁移

### 2.1 技能树数据迁移

**迁移步骤：**

1. **准备迁移环境**
   ```bash
   # 安装依赖
   pip install requests
   ```

2. **创建迁移脚本**
   ```python
   # migrate_skill_tree.py
   import requests
   import json
   
   # 配置
   HUGE_GRAPH_URL = "http://localhost:8080"
   GRAPH_NAME = "knowledge_graph"
   JSON_FILE = "f:\\OB批处理\\agent3_skill_tree.json"
   
   # 初始化会话
   session = requests.Session()
   session.headers.update({"Content-Type": "application/json"})
   
   # 确保图存在
   try:
       session.get(f"{HUGE_GRAPH_URL}/graphs/{GRAPH_NAME}")
   except requests.exceptions.HTTPError:
       # 创建图
       data = {"name": GRAPH_NAME, "backend": "rocksdb"}
       session.post(f"{HUGE_GRAPH_URL}/graphs", json=data)
   
   # 读取JSON文件
   with open(JSON_FILE, "r", encoding="utf-8") as f:
       skill_tree = json.load(f)
   
   BASE_URL = f"{HUGE_GRAPH_URL}/graphs/{GRAPH_NAME}"
   
   # 迁移节点
   for node_id, node in skill_tree["skill_tree"]["nodes"].items():
       vertex_data = {
           "label": "skill",
           "properties": {
               "skill_id": node_id,
               "name": node["name"],
               "domain": node["domain"],
               "stage": node["stage"],
               "description": node["description"],
               "importance": node["importance"]
           }
       }
       response = session.post(f"{BASE_URL}/graph/vertices", json=vertex_data)
       print(f"迁移节点 {node['name']}: {response.status_code}")
   
   # 迁移关系
   for rel in skill_tree["skill_tree"]["relationships"]:
       # 获取源顶点ID
       source_query = {"gremlin": f"g.V().has('skill_id', '{rel['source']}').id()"}
       source_response = session.post(f"{BASE_URL}/gremlin", json=source_query)
       source_id = source_response.json()["result"]["data"][0]
       
       # 获取目标顶点ID
       target_query = {"gremlin": f"g.V().has('skill_id', '{rel['target']}').id()"}
       target_response = session.post(f"{BASE_URL}/gremlin", json=target_query)
       target_id = target_response.json()["result"]["data"][0]
       
       # 创建边
       edge_data = {
           "label": "requires",
           "outV": source_id,
           "inV": target_id,
           "properties": {
               "description": rel["description"]
           }
       }
       response = session.post(f"{BASE_URL}/graph/edges", json=edge_data)
       print(f"迁移关系 {rel['source']} → {rel['target']}: {response.status_code}")
   ```

3. **执行迁移**
   ```bash
   python migrate_skill_tree.py
   ```

### 2.2 数学与美学知识图谱迁移

**迁移步骤：**

1. **准备迁移脚本**
   ```python
   # migrate_math_aesthetic.py
   import requests
   import json
   
   # 配置与上述脚本相同
   JSON_FILE = "f:\\OB批处理\\math_aesthetic_skill_tree.json"
   
   # 读取JSON文件
   with open(JSON_FILE, "r", encoding="utf-8") as f:
       knowledge_graph = json.load(f)
   
   # 迁移节点
   for node_id, node in knowledge_graph["knowledge_graph"]["nodes"].items():
       vertex_data = {
           "label": "knowledge_node",
           "properties": {
               "node_id": node_id,
               "name": node["name"],
               "domain": node["domain"],
               "stage": node["stage"],
               "description": node["description"],
               "importance": node["importance"]
           }
       }
       response = session.post(f"{BASE_URL}/graph/vertices", json=vertex_data)
       print(f"迁移节点 {node['name']}: {response.status_code}")
   
   # 迁移关系
   for rel in knowledge_graph["knowledge_graph"]["relationships"]:
       # 获取源顶点ID
       source_query = {"gremlin": f"g.V().has('node_id', '{rel['source']}').id()"}
       source_response = session.post(f"{BASE_URL}/gremlin", json=source_query)
       source_id = source_response.json()["result"]["data"][0]
       
       # 获取目标顶点ID
       target_query = {"gremlin": f"g.V().has('node_id', '{rel['target']}').id()"}
       target_response = session.post(f"{BASE_URL}/gremlin", json=target_query)
       target_id = target_response.json()["result"]["data"][0]
       
       # 创建边
       edge_data = {
           "label": rel["label"],  # 使用关系类型作为边标签
           "outV": source_id,
           "inV": target_id,
           "properties": {
               "description": rel["description"]
           }
       }
       response = session.post(f"{BASE_URL}/graph/edges", json=edge_data)
       print(f"迁移关系 {rel['source']} → {rel['target']}: {response.status_code}")
   ```

2. **执行迁移**
   ```bash
   python migrate_math_aesthetic.py
   ```

## 3. API扩展

### 3.1 扩展SOLO API服务器

**修改api_server.py**

```python
# 在api_server.py中添加图数据库相关端点

@app.get("/api/knowledge/graph")
async def get_graph_data():
    """获取完整的知识图谱数据"""
    # 调用HugeGraph API获取数据
    # ...
    return {"graph_data": graph_data}

@app.get("/api/knowledge/skill/{skill_id}")
async def get_skill_detail(skill_id: str):
    """获取技能详细信息"""
    # 调用HugeGraph API查询特定技能
    # ...
    return {"skill": skill_data}

@app.get("/api/knowledge/related/{skill_id}")
async def get_related_skills(skill_id: str):
    """获取相关技能"""
    # 调用HugeGraph API查询相关技能
    # ...
    return {"related_skills": related_skills}
```

## 4. 集成验证

### 4.1 验证数据迁移

```bash
# 查询所有技能节点
curl -X POST http://localhost:8080/graphs/knowledge_graph/gremlin \
  -H "Content-Type: application/json" \
  -d '{"gremlin": "g.V().hasLabel('skill').count()"}'

# 查询所有关系
curl -X POST http://localhost:8080/graphs/knowledge_graph/gremlin \
  -H "Content-Type: application/json" \
  -d '{"gremlin": "g.E().count()"}'
```

### 4.2 验证API集成

```bash
# 测试SOLO API的知识图谱端点
curl http://localhost:8001/api/knowledge/graph
curl http://localhost:8001/api/knowledge/skill/knowledge_integration_basics
curl http://localhost:8001/api/knowledge/related/knowledge_integration_basics
```

## 5. 最佳实践

1. **数据建模**
   - 为不同类型的实体使用不同的顶点标签
   - 为不同类型的关系使用不同的边标签
   - 合理设计属性，避免过多冗余

2. **性能优化**
   - 为常用查询创建索引
   - 批量导入数据时使用批量API
   - 避免深度过大的图遍历

3. **安全考虑**
   - 配置适当的访问控制
   - 对敏感数据进行加密
   - 定期备份图数据

## 6. 故障排除

### 6.1 常见错误

1. **连接错误**
   ```
   requests.exceptions.ConnectionError: HTTPConnectionPool(host='localhost', port=8080): Max retries exceeded with url
   ```
   - 解决方案：检查HugeGraph服务器是否运行

2. **顶点不存在错误**
   ```
   {"errors":[{"code":"404","message":"Vertex not found"}]}
   ```
   - 解决方案：确保顶点ID正确，或顶点已创建

3. **查询语法错误**
   ```
   {"errors":[{"code":"400","message":"Gremlin script invalid"}]}
   ```
   - 解决方案：检查Gremlin查询语法

### 6.2 日志查看

```bash
# 查看HugeGraph服务器日志
# Linux: tail -f logs/hugegraph-server.log
# Windows: 查看HUGE_GRAPH_HOME/logs目录下的日志文件
```