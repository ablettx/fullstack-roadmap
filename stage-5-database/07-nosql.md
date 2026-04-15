# 5.7 NoSQL 与专用数据库

> 目标：了解 NoSQL 分类与适用场景，按需选型。

---

## 一、分类全景

| 类型 | 代表 | 适用 |
|------|------|------|
| **文档** | MongoDB | 半结构化、聚合读 |
| **键值** | Redis、DynamoDB | 高性能简单读写 |
| **列族** | Cassandra、HBase | 超大规模写密集 |
| **图** | Neo4j、NebulaGraph | 关系查询 |
| **时序** | InfluxDB、TimescaleDB | 监控、IoT |
| **搜索** | Elasticsearch、OpenSearch | 全文检索、日志 |
| **向量** | pgvector、Milvus、Pinecone | AI Embedding 检索 |

## 二、MongoDB

### 特点
- BSON 文档、schemaless（但建议用 schema 校验）
- 副本集 / 分片原生
- 聚合 pipeline 强大

### 场景
- 动态结构（每篇文档字段不同）
- 嵌套文档天然（订单 + items）
- 快速原型

### 建模
- **嵌入** vs **引用**：强关联嵌入（小集合），弱关联引用
- **读多场景**：适度反范式
- 索引：单字段、复合、text、地理

```js
db.orders.createIndex({ userId: 1, createdAt: -1 });
db.products.find({ "specs.cpu": "M3" });
```

### 事务
4.0+ 支持多文档事务（副本集）。**能嵌入就嵌入，避免跨文档事务**。

### 对比 PG
- PG 也有 JSONB，很多 MongoDB 场景 PG 够用
- MongoDB 水平扩展更成熟

## 三、Elasticsearch

### 场景
- 全文搜索（中文要分词器 IK / jieba）
- 日志分析（ELK / EFK）
- 聚合统计（实时分析）

### 核心概念
- Index（库）、Document（行）、Mapping（schema）
- 倒排索引
- 分片 + 副本

### 建模要点
- **不当主库**：ES 非事务型，容忍丢 / 重
- 数据源头在 PG/MySQL → 同步到 ES（logstash / CDC）
- Mapping 要预先设计，动态 mapping 有坑

```json
POST /products/_search
{
  "query": {
    "bool": {
      "must": [{ "match": { "name": "手机" } }],
      "filter": [{ "range": { "price": { "lte": 5000 } } }]
    }
  },
  "aggs": { "brands": { "terms": { "field": "brand.keyword" } } }
}
```

## 四、时序数据库

### 场景
- 监控指标
- IoT 传感器
- 交易行情

### 特点
- 时间为一等公民，按时间分片
- 高压缩比、高写入吞吐
- 专用查询（downsampling、保留策略）

### 选型
- **TimescaleDB**：PG 扩展，SQL 友好
- **InfluxDB**：独立系统，InfluxQL / Flux
- **ClickHouse**：也常用，列存，分析场景

## 五、图数据库

### 场景
- 社交网络
- 推荐、风控
- 知识图谱

### 例：Neo4j Cypher
```cypher
MATCH (u:User {id: '42'})-[:FRIEND*1..2]-(fof:User)
RETURN DISTINCT fof
LIMIT 20
```
多跳关系查询碾压关系型。

## 六、向量数据库

### 场景
- LLM RAG
- 语义搜索
- 图像 / 音频相似检索

### 选型
- **pgvector**：PG 扩展，小中型项目首选
- **Milvus / Qdrant / Weaviate**：独立系统，大规模
- **Pinecone**：托管，开箱即用

```sql
CREATE TABLE docs (
  id UUID PRIMARY KEY,
  content TEXT,
  embedding vector(1536)
);
CREATE INDEX ON docs USING hnsw (embedding vector_cosine_ops);

SELECT id, content
FROM docs
ORDER BY embedding <=> $1
LIMIT 5;
```

## 七、选型原则

### 默认先 PG
- 事务强、SQL 熟悉、JSON/全文/向量都有扩展
- 单机千万级稳如狗

### 何时加 NoSQL
- PG 已触天花板（读写 QPS、延迟）
- 场景专用（全文、时序、图、向量）
- 成本评估过了（运维 / 学习）

### 避免误区
- "大数据所以用 NoSQL"：实际量不大时是给自己找事
- "反正简单所以 Mongo"：事务场景踩坑
- ES 当主库：非事务，会丢数据

## 八、多存储协同

典型架构：
```
PG (主库，事务)
  ↓ CDC / 双写
Redis (缓存)
ES   (全文搜索)
ClickHouse (分析)
```

**单一真源**：业务数据永远以 PG 为准，其他是副本 / 索引。

## 九、一致性

- 主库事务内 + 异步同步下游 → **最终一致**
- 关键场景（下单扣款）禁止依赖最终一致
- CDC（Debezium 读 binlog）是主流同步方案

## 十、动手

1. 用 MongoDB 建一个订单集合，写嵌入式文档
2. 用 ES 做商品搜索（含分词 + 聚合）
3. 用 pgvector 做一个 RAG demo
4. 用 TimescaleDB 存一天的监控数据，出聚合图

---

← 返回 [阶段 5 README](./README.md)
