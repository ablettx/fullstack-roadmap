# 8.8 数据工程

> 方向：从在线业务走向离线 / 流式数据处理，支撑数据产品。

---

## 一、知识地图

```
数据源 → 采集 → 存储（Lake / Warehouse）→ 处理（Batch / Stream）→ 应用
                                                                     ├─ BI / 看板
                                                                     ├─ 推荐 / 风控
                                                                     └─ ML / AI
```

## 二、数据采集

### CDC（变更数据捕获）
- **Debezium**：读 MySQL binlog / PG WAL → Kafka
- 零侵入同步业务库到数仓 / ES / Redis

### 埋点
- 前端：SDK 上报（点击、曝光、PV）
- 服务端：关键事件日志
- 工具：Snowplow、GrowingIO、自建

### 日志采集
- **Filebeat / Fluent Bit / Vector**：轻量 agent
- 送到 Kafka / ES / S3

## 三、存储：Lake vs Warehouse vs Lakehouse

| 类型 | 代表 | 特点 |
|------|------|------|
| **Data Warehouse** | Snowflake、BigQuery、Redshift、Doris | 结构化、快、贵 |
| **Data Lake** | S3 + Parquet、HDFS | 便宜、灵活、查询需引擎 |
| **Lakehouse** | Iceberg / Delta Lake / Hudi | 湖的成本 + 仓的能力 |

趋势：**Lakehouse**。

### 表格式
- **Parquet**：列存、高压缩
- **Iceberg / Delta / Hudi**：事务、schema 演化、time travel

## 四、批处理

### 引擎
- **Spark**（生态王者）
- **ClickHouse**（列存 OLAP，查询极快）
- **Doris / StarRocks**（实时数仓新贵）
- **DuckDB**（单机 OLAP，神器）
- **Trino / Presto**（跨源联邦查询）

### 示例：Spark
```python
df = spark.read.parquet("s3://bucket/events")
(df.filter("event_type = 'purchase'")
   .groupBy("user_id")
   .agg(sum("amount").alias("total"))
   .write.mode("overwrite")
   .parquet("s3://bucket/user_total"))
```

## 五、流处理

### 引擎
- **Flink**（最强，状态 + exactly-once）
- **Kafka Streams**（轻量）
- **Spark Structured Streaming**

### 核心概念
- **事件时间 vs 处理时间**
- **水位线（Watermark）**：处理乱序
- **窗口**：翻滚 / 滑动 / 会话
- **状态管理**：RocksDB 后端

### 场景
- 实时大屏
- 风控 / 反欺诈
- 实时推荐特征
- 监控告警

## 六、调度与编排

### 任务调度
- **Airflow**（Python DAG，生态最大）
- **Dagster**（更现代，强类型 + 资产导向）
- **Prefect**（类似，Pythonic）
- **DolphinScheduler**（国产，中文友好）

### DAG 示例（Airflow）
```python
with DAG('daily_etl', schedule='@daily') as dag:
    extract = PythonOperator(task_id='extract', python_callable=...)
    transform = SparkSubmitOperator(task_id='transform', ...)
    load = PythonOperator(task_id='load', ...)
    extract >> transform >> load
```

## 七、建模

### 维度建模（Kimball）
- **事实表**：度量（订单、点击）
- **维表**：属性（用户、商品、时间）
- **星型 / 雪花** schema

### 分层
```
ODS → DWD → DWS → ADS
原始   明细   汇总   应用
```

### 数据质量
- **Great Expectations** / **Soda Core**
- 非空、范围、唯一、分布
- 数据测试进 CI

## 八、BI 与看板

- **Metabase**（免费 / 易用）
- **Superset**（Apache，强大）
- **Looker**（Google）
- **Tableau / PowerBI**（商业）

## 九、实时数仓架构

### Lambda
```
批路径：Kafka → S3 → Spark → 结果
流路径：Kafka → Flink → 结果
前端合并
```
**问题**：双链路维护。

### Kappa
```
Kafka → Flink → 结果（历史回放靠 Kafka 保留）
```
**主流趋势**。

## 十、向量 + 特征

### 特征存储（Feature Store）
- **Feast** / **Tecton** / 阿里 Hologres
- 统一在线 / 离线特征（避免训推不一致）

### 向量
见 8.5：pgvector / Milvus / Pinecone

## 十一、数据治理

- **元数据**：Atlas / DataHub / Amundsen
- **血缘**：谁产出、谁消费
- **权限**：行 / 列级
- **合规**：GDPR、数据分级

## 十二、成本优化

- 冷数据归档（S3 IA / Glacier）
- 压缩 + 列存
- 分区 + 小文件合并
- 查询成本监控（BigQuery / Snowflake）

## 十三、学习路径

1. 熟练一门**批处理引擎**（Spark / ClickHouse）
2. 搭建一个小**数据管道**（CDC + 调度 + 看板）
3. 再进**流处理**（Flink）
4. 学**建模理论**（Kimball）
5. 结合业务做一个**指标体系**

## 十四、动手

1. 用 Debezium + Kafka + Flink 实时同步订单到 ClickHouse
2. 用 DuckDB 对 1000 万行 Parquet 做聚合
3. 用 Airflow 编排一个 ETL DAG
4. 用 Metabase 搭一个业务看板

---

← 返回 [阶段 8 README](./README.md)
