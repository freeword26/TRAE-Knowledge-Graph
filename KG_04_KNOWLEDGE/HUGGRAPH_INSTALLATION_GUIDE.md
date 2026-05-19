// 永久保留 [KEEP]
---
title: HUGGRAPH_INSTALLATION_GUIDE
source: HUGGRAPH_INSTALLATION_GUIDE.md
created: 2026-01-06T17:52:06.794542
modified: 2026-01-06T17:52:06.849873
tags: [project-document, auto-synced]
created_at: 2026-02-01 13:01:36
modified_at: 2026-02-01 13:01:36
---

# Apache HugeGraph Installation Guide
# Apache HugeGraph 安装指南

## 系统要求

### 基础要求
- **操作系统**: Windows 10/11 或 Windows Server
- **内存**: 最少 4GB，推荐 8GB+
- **磁盘空间**: 最少 10GB，推荐 20GB+
- **网络**: 需要网络连接以下载安装包

### 必需软件
1. **Java JDK 11+** (必需)
   - 下载地址: https://adoptium.net/
   - 推荐版本: Eclipse Temurin 11 (OpenJDK 11)
   - 环境变量配置: `JAVA_HOME`

2. **Python 3.8+** (推荐)
   - 用于运行导入脚本
   - 需要的库: `requests`

## 安装步骤

### 步骤 1: 安装 Java JDK 11

1. 下载 Eclipse Temurin 11 (x64 JDK)
   ```
   https://adoptium.net/temurin/releases/?package=jdk&version=11
   ```

2. 运行安装程序 (建议安装到 `C:\Java\jdk-11`)

3. 配置环境变量:
   ```
   系统属性 -> 高级 -> 环境变量
   
   新建系统变量:
     变量名: JAVA_HOME
     变量值: C:\Java\jdk-11
   
   编辑Path变量，添加:
     %JAVA_HOME%\bin
   ```

4. 验证安装:
   ```cmd
   java -version
   javac -version
   ```

### 步骤 2: 下载 HugeGraph

1. 创建安装目录:
   ```cmd
   mkdir C:\HugeGraph
   cd C:\HugeGraph
   ```

2. 下载 HugeGraph Server (选择最新稳定版):
   ```
   https://hugegraph.apache.org/cn/download/
   
   下载文件示例:
   hugegraph-1.3.0.zip
   ```

3. 解压文件:
   ```cmd
   unzip hugegraph-1.3.0.zip
   cd hugegraph-1.3.0
   ```

### 步骤 3: 配置 HugeGraph

1. 编辑配置文件 `conf/restful.properties`:
   ```properties
   #  gremlin服务端口
   gremlin.port=8182
   
   #  RESTful API服务端口
   restserver.port=8080
   
   #  图表存储backend (rocksdb, mysql, cassandra, hbase)
   backend=rocksdb
   
   #  RocksDB配置
   rocksdb.data_path=./data/rocksdb
   rocksdb.wal_path=./data/rocksdb
   ```

2. 创建数据目录:
   ```cmd
   mkdir data
   ```

### 步骤 4: 启动 HugeGraph

1. 启动服务 (前台运行):
   ```cmd
   bin\start-hugegraph.bat
   ```

2. 启动服务 (后台运行):
   ```cmd
   bin\start-hugegraph.bat --daemon
   ```

3. 等待服务启动 (约10-30秒):
   ```
   Starting HugeGraphServer...
   Started in XX seconds
   ```

### 步骤 5: 验证安装

1. 检查服务状态:
   ```cmd
   curl http://localhost:8080/graph/graphs
   ```
   预期输出:
   ```json
   {"graphs":["hugegraph"]}
   ```

2. 检查图信息:
   ```cmd
   curl http://localhost:8080/graphspaces/hugegraph/graphs/hugegraph
   ```

3. 打开 Hubble 可视化界面 (如果已安装):
   ```
   http://localhost:8088
   ```

## 安装 Python 依赖

```cmd
pip install requests
```

## 运行导入脚本

### 方式 1: 单独导入单个 Agent

```cmd
cd f:\OB批处理\-Scripts\Python

# 导入 Agent1
python agent1_hugegraph_importer.py --server http://localhost:8080

# 导入 Agent2
python agent2_hugegraph_importer.py --server http://localhost:8080

# 导入 Agent3
python agent3_hugegraph_importer.py --server http://localhost:8080
```

### 方式 2: 批量导入所有 Agents

```cmd
cd f:\OB批处理\-Scripts\Python

# 导入所有 Agents
python hugegraph_multi_agent_importer.py --server http://localhost:8080

# 只导入指定的 Agents
python hugegraph_multi_agent_importer.py --server http://localhost:8080 --agents Agent1 Agent2

# 清除现有数据后重新导入
python hugegraph_multi_agent_importer.py --server http://localhost:8080 --clear
```

## 查看导入结果

1. 查看生成的报告:
   ```cmd
   type agent1_hugegraph_import_report.json
   type agent2_hugegraph_import_report.json
   type agent3_hugegraph_import_report.json
   type hugegraph_multi_agent_import_report.json
   ```

2. 使用 Gremlin 查询验证:

   查询所有顶点:
   ```cmd
   curl -X POST "http://localhost:8080/gremlin" \
        -H "Content-Type: application/json" \
        -d '{"gremlin": "g.V().count()"}'
   ```

   查询所有边:
   ```cmd
   curl -X POST "http://localhost:8080/gremlin" \
        -H "Content-Type: application/json" \
        -d '{"gremlin": "g.E().count()"}'
   ```

## 常用管理命令

### 停止服务
```cmd
# 如果是前台运行，按 Ctrl+C

# 如果是后台运行
taskkill /F /IM java.exe
```

### 查看日志
```cmd
# HugeGraph 日志
type logs\hugegraph.log

# Gremlin 日志
type logs\gremlin-server.log
```

### 清除图数据
```cmd
# 通过 REST API 清除
curl -X DELETE "http://localhost:8080/graphspaces/hugegraph/graphs/hugegraph/clear" \
     -H "Content-Type: application/json"
```

## 故障排除

### 问题 1: Java 未找到
```
错误: Unable to find any JVMs matching version "11"
```
解决: 确保 JAVA_HOME 环境变量正确设置，并指向 JDK 11

### 问题 2: 端口被占用
```
错误: Port 8080 already in use
```
解决: 停止占用端口的进程，或修改 `conf/restful.properties` 中的端口

### 问题 3: 连接被拒绝
```
错误: Connection refused
```
解决:
1. 确认服务已启动
2. 检查防火墙设置
3. 验证 URL 和端口正确

### 问题 4: 内存不足
```
错误: OutOfMemoryError
```
解决: 编辑 `bin/hugegraph.sh`，增加 JVM 内存:
```bash
JVM_OPTS="-Xms4g -Xmx8g"
```

## 卸载 HugeGraph

1. 停止服务
2. 删除安装目录: `C:\HugeGraph`
3. 删除数据目录 (如果需要): `C:\HugeGraph\data`
4. 删除环境变量 (如果添加了)

## 参考链接

- 官方文档: https://hugegraph.apache.org/cn/
- GitHub: https://github.com/apache/hugegraph
- 下载地址: https://hugegraph.apache.org/cn/download/
- Gremlin 文档: https://tinkerpop.apache.org/gremlin.html