---
title: "Big Data知识&开发"
description: ''
date: "2026-12-10"
updatedDate: "2026-12-10"
language: zh-CN
tags:
  - ai infra
categories:
  - ai infra
comments: false
---

# Big Data知识&开发

Start writing here.

必须掌握数据怎么流转、怎么存得下、怎么算得快，以及如何避免拖垮线上业务或算力集群。



#### 1.消息队列（数据进入大数据/AI的唯一入口）

- **核心工具：** **Apache Kafka**
- **必会知识点：**
  - **架构模型：** Topic、Partition（分区并行度）、Consumer Group（消费者组）的关系，为什么增加分区能提高吞吐但消费端实例超过分区数会闲置。
  - **可靠性与一致性：** ACK 机制（0 / 1 / all）、ISR 副本同步机制、消费位移（Offset）提交与消息不丢失/不重复消费（幂等性设计）。
  - **高吞吐原理：** 顺序写磁盘、零拷贝（Zero-Copy `sendfile`）、页缓存（PageCache）利用。

#### 2. 存储格式与数据湖底座（存得省、读得快）

- **核心工具：** **对象存储（AWS S3 / 阿里云 OSS / MinIO）**、**HDFS**，以及列式存储格式 **Parquet / ORC / Arrow**。
- **必会知识点：**
  - **行存 vs 列存：** 为什么业务库（MySQL）用行存，而大数据分析与大模型语料存储普遍用 **Parquet** 列存？（列存按字段连续存放，压缩率极高，且查询或训练只取某几列数据时无需全行扫描，大幅节省 I/O）。
  - **数据湖演进：** 理解“存算分离”架构——计算节点（Spark/Ray）无状态可随时扩缩容，全量冷热数据统一存放在对象存储（S3/OSS）中。



后端工程师接触大数据，主要围绕“海量日志/流水查询（OLAP）”**、**“实时指标与风控”**以及**“离线跑批报表”展开。

#### 1. 实时分析数据库（OLAP 引擎）

- **核心工具：** **ClickHouse** 或 **Apache Doris / StarRocks**。
- **什么时候用：** 当用户账单明细、操作日志、订单历史达到**数十亿行**，MySQL 分库分表也查不动多维统计时，直接同步到 ClickHouse/Doris。
- **必会知识点：**
  - **写入特性：** 为什么 ClickHouse 适合大批量异步写入（Batch Insert），而忌讳高频单条 `INSERT/UPDATE/DELETE`？（底层 MergeTree 引擎异步合并数据块，单条写会产生大量小文件碎片导致性能雪崩）。
  - **加速原理：** 列式存储、稀疏索引、向量化执行引擎。

#### 2. 实时流计算（实时风控、监控与缓存刷新）

- **核心工具：** **Apache Flink**。
- **必会知识点：**
  - **核心概念：** 数据源（Source）-> 算子转换（Transformation）-> 输出（Sink）；时间语义（Event Time 事件时间 vs Processing Time 处理时间）与 Watermark（水位线）如何解决网络延迟导致的乱序数据统计。
  - **容错机制：** 基于 Chandy-Lamport 算法的分布式快照（**Checkpoint**）如何保证节点宕机重启后的精确一次（Exactly-Once）语义。

#### 3. 离线批处理与调度

- **核心工具：** **Apache Spark**（了解基本概念与 PySpark/Spark SQL）、**XXL-JOB / Airflow**。
- **必会知识点：**
  - **数据倾斜（Data Skew）：** 当某个大客户（热点 Key）的数据量占了全库 80%，导致分布式任务中 99 个节点早早算完、1 个节点卡死（长尾效应）时，如何通过“加随机前缀打散（Salting）+ 局部聚合 + 全局聚合”解决。



AI Infra 工程师关注的大数据，核心痛点是“如何将 TB/PB 级非结构化多模态语料高速清洗，并喂饱成百上千张昂贵的 GPU，避免 GPU 算力空转（饥饿）”。

#### 1. 分布式数据处理与离线推理引擎（AI 时代新主力）

- **核心工具：** **Ray Data**、**Apache Spark**、**Dask / Hugging Face Datasets（Streaming）**。
- **必会知识点：**
  - **流式执行与背压（Backpressure）：** 为什么大模型清洗和离线批量推理（如用 vLLM 跑 1 亿条数据打标）时，**Ray Data** 往往比传统 Spark 更顺手？（传统 Spark 倾向于把整个数据集读入内存算完一步再走下一步，容易 OOM；Ray Data 支持 CPU 清洗与 GPU 推理形成**异构流水线（Streaming Execution）**，并自带背压机制——当 GPU 推理变慢时自动放缓 CPU 数据加载速度，防止内存溢出）。
  - **大规模数据去重算法：** 预训练语料清洗中最经典的 **MinHash + LSH（局部敏感哈希）** 分布式去重原理（如何在数十亿文档中高效剔除重复网页）。

#### 2. 高性能分布式存储与数据加载 I/O 优化

- **核心工具：** **JuiceFS / Alluxio**（分布式缓存加速层）、**Lustre / GPFS**（并行文件系统）、**S3 / OSS**。
- **必会知识点：**
  - **小文件灾难（Small Files Problem）：** 图像、音频或短文本训练集通常包含数亿个几 KB 的小文件。直接从对象存储（S3）或普通网络文件系统读取时，海量的元数据请求（Metadata RPC）和随机 I/O 会让读取速度骤降，导致 GPU 利用率掉到 10% 以下。
  - **解决方案：**
    1. **数据打包格式：** 使用 **WebDataset（.tar 分片）**、**MDS（MosaicML Data Shard）** 或 **TFRecord**，把成千上万个小文件顺序打包成几百 MB 的大文件分片，将随机读转化为顺序流式读。
    2. **多级缓存加速：** 利用 **JuiceFS** 或 **Alluxio** 将远程对象存储的数据提前预热（Prefetch）到训练节点的本地 NVMe SSD 或内存中。
  - **分布式 DataLoader 确定性（Deterministic）：** 在多机多卡训练中，如何保证每张卡读到互不重复的数据分片（DistributedSampler），以及在训练中途崩溃从 Checkpoint 恢复时，能够精准跳过已经训练过的数据批次而不重头开始。

#### 3. 向量数据库与混合检索架构（RAG 与 Agent 基础设施）

- **核心工具：** **Milvus** 或 **Qdrant**。
- **必会知识点：**
  - **分布式架构：** 存算分离设计——写入流量先经过消息队列（如 Pulsar/Kafka）保证持久化，查询节点（Query Node）加载分片（Shard）内存索引并行检索，支持标量字段过滤（Metadata Filtering）+ 向量相似度检索的混合查询。
  - **核心索引原理：** **HNSW**（基于图的高召回率、高内存占用）与 **IVF_PQ**（基于聚类倒排 + 乘积量化，牺牲少量精度换取极低内存占用）的选型权衡。
