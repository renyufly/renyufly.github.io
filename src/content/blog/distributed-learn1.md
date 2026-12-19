---
title: "分布式系统&工程-学习"
description: ''
date: "2026-12-07"
updatedDate: "2026-12-07"
language: zh-CN
tags:
  - 分布式系统
  - 软件架构
  - system design
  - LLM
  - ai infra
categories:
  - 分布式系统
  - 软件架构
  - system design
  - ai infra
  - LLM
comments: false
---

# 分布式系统&工程-学习

> 01
>
> **分布式系统基础**
>
> Partial Failure、网络、时钟、系统模型
>
> 当前章节
>
> 02
>
> **并发控制与分布式协调**
>
> Lock、CAS、Lease、Fencing Token
>
> 03
>
> **分布式一致性理论**
>
> CAP、PACELC、一致性模型
>
> 04
>
> **数据复制与共识算法**
>
> Replication、Quorum、Raft、Paxos
>
> 05
>
> **数据分片与分布式存储**
>
> Sharding、Consistent Hashing、LSM Tree
>
> 06
>
> **分布式事务**
>
> ACID、MVCC、2PC、Saga、TCC
>
> 07
>
> **分布式通信与网络**
>
> TCP、RPC、gRPC、RDMA
>
> 08
>
> **分布式消息系统**
>
> Kafka、MQ、消息可靠性、幂等
>
> 09
>
> **高并发与高可用架构**
>
> 缓存、限流、熔断、负载均衡
>
> 10
>
> **分布式计算与任务调度**
>
> MapReduce、Ray、Kubernetes
>
> 11
>
> **AI Infra 硬件与通信基础**
>
> GPU、CUDA、NCCL、Roofline
>
> 12
>
> **分布式模型训练**
>
> DP、TP、PP、FSDP、ZeRO
>
> 13
>
> **LLM 推理与服务架构**
>
> KV Cache、Batching、vLLM、调度
>
> 14
>
> **System Design 综合面试**
>
> Backend & AI Infra 架构设计



```mermaid
flowchart TD
    A["计算机系统基础<br/>OS · Network · Concurrency · Memory"]

    B["分布式系统理论<br/>Consistency · Consensus · Logical Clock"]

    C["分布式系统核心机制<br/>Replication · Sharding · Transaction"]

    D["分布式工程实践<br/>Storage · Cache · MQ · Coordination"]

    E["系统可靠性<br/>Fault Tolerance · Backpressure · Observability"]

    A --> B --> C --> D --> E

    E --> F1
    E --> G1

    subgraph Backend["Backend Engineering"]
        F1["数据库与存储引擎"]
        F2["微服务与服务治理"]
        F3["高并发与高可用架构"]
        F4["分布式后端系统设计"]

        F1 --> F2 --> F3 --> F4
    end

    subgraph AIInfra["AI Infrastructure"]
        G1["GPU 架构与 CUDA"]
        G2["高性能网络与 NCCL"]
        G3["分布式训练"]
        G4["LLM 推理与性能优化"]
        G5["GPU 集群与资源调度"]
        G6["AI Infrastructure 系统设计"]

        G1 --> G2
        G2 --> G3
        G1 --> G4
        G2 --> G5
        G3 --> G6
        G4 --> G6
        G5 --> G6
    end

    F4 --> H
    G6 --> H

    H["System Design<br/>Requirements · Architecture · Trade-offs"]

    H --> I["高级工程实践<br/>Paper · Source Code · Implementation · Benchmark"]

    I --> J["面试训练<br/>Technical Depth · Mock Interview · Communication"]

    J --> K([AI Infra / Backend Engineer])

    J -. 知识漏洞复盘 .-> A
    J -. 分布式原理复习 .-> B
    J -. 架构设计复盘 .-> H

    style A fill:#e3f2fd,color:#0d47a1
    style B fill:#ede7f6,color:#4527a0
    style C fill:#ede7f6,color:#4527a0
    style D fill:#e0f2f1,color:#004d40
    style E fill:#e0f2f1,color:#004d40
    style Backend fill:#e8f5e9,color:#1b5e20
    style AIInfra fill:#fff3e0,color:#e65100
    style H fill:#fce4ec,color:#880e4f
```





## 技术演进历史

1960—1977

**计算机网络与并发基础**

分组交换、ARPANET、进程、并发、TCP

1978—1989

**分布式理论奠基**

逻辑时钟、分布式事务、拜占庭将军、FLP、RPC

1990—1999

**分布式算法与互联网商业化**

Paxos、MVCC、分布式快照、CDN、一致性哈希

2000—2009

**互联网大规模分布式系统**

CAP、GFS、MapReduce、Bigtable、Dynamo

2010—2014

**分布式基础设施开源化**

Kafka、Spark、Raft、etcd、Spanner、Docker

2015—2019

**云原生与微服务时代**

Kubernetes、Service Mesh、Serverless、分布式数据库

2020—2022

**云基础设施与 AI 计算融合**

存算分离、湖仓一体、ZeRO、FSDP、大规模训练

2023—至今

**大模型与异构分布式计算**

LLM Serving、PagedAttention、GPU 集群调度、推理分离

四次重心转移：

**让计算机能够互联 → 让多台计算机正确协作 → 让海量机器高效可靠地协作 → 让异构计算资源以更低成本协作。**



> ## **互联网大规模分布式系统爆发**
>
> **时代背景：Google、Amazon、Facebook 等企业面对海量数据和用户，传统单机数据库与服务器架构无法满足需求。**
>
> 其中 Google 的 GFS、MapReduce、Bigtable、Chubby，以及 Amazon 的 Dynamo，直接影响了后来大量开源基础设施的设计

```mermaid
flowchart TD
    G["Google 工业实践"]
    A["Amazon 工业实践"]
    G --> GFS["GFS · 2003"]
    G --> MR["MapReduce · 2004"]
    G --> BT["Bigtable · 2006"]
    G --> CH["Chubby · 2006"]
    A --> DY["Dynamo · 2007"]
    GFS --> HDFS["HDFS"]
    MR --> HD["Hadoop MapReduce"]
    BT --> HB["HBase"]
    BT --> CA["Cassandra"]
    DY --> CA
    DY --> RI["Riak"]
    CH --> ZK["ZooKeeper"]
    HD --> SP["Spark"]
```





| 根本问题                 | 对应技术体系                    |
| ------------------------ | ------------------------------- |
| 多台机器如何通信？       | Network、RPC                    |
| 如何确定事件的先后顺序？ | Clock、Causality                |
| 如何让多台机器达成一致？ | Consensus                       |
| 如何让数据不丢失？       | Replication、Durability         |
| 如何让数据突破单机容量？ | Partitioning                    |
| 如何保证数据正确？       | Consistency、Transaction        |
| 如何协调共享资源？       | Lock、Lease、Coordination       |
| 如何处理大量计算任务？   | Scheduling、Parallelism         |
| 如何处理机器和网络故障？ | Fault Tolerance                 |
| 如何承载海量请求？       | Load Balancing、Caching         |
| 如何避免系统过载？       | Backpressure、Load Shedding     |
| 如何知道系统是否正常？   | Observability、SLO              |
| 如何提高资源利用率？     | Batching、Pooling、Bin Packing  |
| 如何降低通信与计算成本？ | Locality、Overlap、Optimization |



| 技术领域           | Backend 电商项目       | AI Infra 项目            |
| ------------------ | ---------------------- | ------------------------ |
| 01. 分布式理论     | CAP、FLP               | CAP、FLP                 |
| 02. 分布式时间     | Clock、事件排序        | 任务状态、事件排序       |
| 03. 分布式共识     | 数据库、etcd           | 集群控制面               |
| 04. 分布式一致性   | 订单、库存             | 元数据、模型版本         |
| 05. 分布式锁与协调 | 共享资源、任务互斥     | Leader Election          |
| 06. 分布式事务     | 支付、库存、Saga       | 资源预留、任务状态协调   |
| 07. 分布式存储     | TiDB、Ceph、S3         | Dataset、Checkpoint      |
| 08. 分布式缓存     | Redis、Memcached       | KV Cache、Prefix Cache   |
| 09. 分布式消息     | Kafka、RocketMQ        | 任务队列、事件总线       |
| 10. 分布式计算     | Spark、Flink           | DDP、TP、PP、Ray         |
| 11. 分布式网络     | RPC、CDN、Service Mesh | RDMA、NCCL、NVLink       |
| 12. 分布式调度     | Kubernetes、Airflow    | Slurm、Volcano、Kueue    |
| 13. 分布式服务治理 | Nacos、Envoy           | Model Router、Gateway    |
| 14. 分布式容错     | Failover、Retry        | Elastic Training、Resume |
| 15. 分布式可观测性 | Prometheus、OTel       | DCGM、Nsight、OTe        |



| 技术领域    | 工程应用            | 底层实现实验                  |
| ----------- | ------------------- | ----------------------------- |
| 分布式锁    | 使用 etcd           | 实现 Lease + Fencing Token 锁 |
| 分布式共识  | 使用 etcd           | 手写 Mini-Raft                |
| 分布式缓存  | 使用 Redis          | 实现分片 KV Cache             |
| 分布式存储  | 使用 TiKV           | 实现 Raft KV Store            |
| 分布式消息  | 使用 Kafka          | 实现持久化消息日志            |
| 分布式事务  | 使用 Saga           | 实现事务协调器                |
| 分布式计算  | 使用 Spark          | 实现 Mini-MapReduce           |
| 分布式网络  | 使用 gRPC           | 实现 RPC Framework            |
| 分布式调度  | 使用 Kubernetes     | 实现 Task Scheduler           |
| 分布式容错  | 使用 Failover       | 实现故障检测与恢复            |
| AI 集合通信 | 使用 NCCL           | 实现教学版 Ring AllReduce     |
| AI 推理调度 | 使用 vLLM           | 实现 Continuous Batching      |
| AI 内存管理 | 使用 PagedAttention | 实现 KV Block Allocator       |





## 分布式计算

**分布式计算（Distributed Computing）**，本质上是将一个单台计算机（节点）算不过来、存不下、或者为了防止单点故障而必须拆分的大任务，拆解成多个子任务，分发给网络中多台独立的计算机（集群）协同执行，最终对外呈现为一个统一的高性能、高可用系统。

核心只有两件事：**任务/数据怎么拆分（并行与分片）**，以及 **节点之间怎么通信与保持一致（同步与容错）**。

- 后端领域：处理的是**海量用户的并发请求**和**结构化业务数据的读写**。单个请求的计算量极小（通常几毫秒），难点在于“人多、数据杂、不能出错”。  目标：高并发、高可用、数据一致性

  | 应用场景                 |                                                              |      |
  | ------------------------ | ------------------------------------------------------------ | ---- |
  | 分布式服务（微服务架构） | 单体应用拆分为用户、订单、支付等独立服务，通过 RPC（如 gRPC、Dubbo）或 HTTP 通信，配合网关、注册中心（Nacos/Consul）实现负载均衡与熔断降级 |      |
  | 分布式存储与数据库       | 单库扛不住 TB 级数据时，通过**分库分表**（ShardingSphere）、分布式数据库（TiDB、CockroachDB）或分布式缓存（Redis Cluster）将数据进行哈希或范围分片存储 |      |
  | 分布式消息队列           | Kafka、RocketMQ 削峰填谷，实现系统间的异步解耦与事件驱动     |      |
  | 分布式共识与协调         | Raft、Paxos 算法（如 etcd、ZooKeeper）解决多节点选主、分布式锁和配置同步问题 |      |

- LLM领域：处理的是**极高密度的矩阵运算（AI 算力** 和 **数十 GB 乃至数 TB 级模型权重在显存中的驻留**。哪怕只有 1 个请求，单张显卡也可能算不动、装不下

  | 应用场景                           |                                                              |      |
  | ---------------------------------- | ------------------------------------------------------------ | ---- |
  | 分布式训练与微调（显存与算力切分） | 采用 **3D 并行**及显存优化策略                               |      |
  | 分布式推理与服务（吞吐与延迟优化） | 跨卡模型切分、多副本负载均衡、PD 分离架构（Prefill-Decode Disaggregation）、大规模离线批量推理 |      |
  | 分布式数据处理与后训练（RLHF）     | 海量语料清洗-分布式流式处理框架、强化学习对齐（RLHF / GRPO） |      |

> Ray 是目前 AI 与大模型领域最主流的开源通用分布式计算框架之一。
>
> 与 Spark（偏重传统大数据 SQL/批处理）或 DeepSpeed/Megatron-LM（专精底层张量/流水线训练通信）不同，**Ray 的核心定位是“Python 原生的分布式 AI 计算引擎与编排底座”**。它让你用极少的代码改动（例如加一个 `@ray.remote` 装饰器），就能把单机 Python 函数或类无缝扩展到成百上千个节点的异构（CPU + GPU）集群上运行。
>
> > 传统方案需要用 Spark 洗数据、用 Slurm/MPI 跑训练、再用 Kubernetes + FastAPI 写推理服务，组件割裂；Ray 用同一套 Python 框架打通了从 CPU 数据预处理到多卡 GPU 训练、推理的全链路

 









## **分布式协调与服务治理**

### 雪花算法

雪花算法（Snowflake Algorithm）是 Twitter 在 2010 年前后推出的一种**分布式唯一 ID 生成算法（Distributed Unique ID Generation）**。

解决的核心问题是：在一个拥有大量服务器的分布式系统中，如何让**每台服务器独立、高效**地生成**全局唯一、趋势递增的 ID**，而不需要每次生成 ID 时都进行网络通信或访问中心数据库。

> **ID Generation（标识符生成）与去中心化协调**问题

> 例如，订单服务开始水平扩容，数据库开始分库分表。如果每个数据库独立自增，就可能出现 ID 冲突。如果所有服务都访问同一个 ID 数据库，又会引入中心化瓶颈和额外的网络开销。

希望 ID 生成器满足以下要求：

| 需求              | 原因                       |
| ----------------- | -------------------------- |
| Global Uniqueness | 全局唯一，不发生 ID 冲突   |
| High Throughput   | 支持高并发生成             |
| Low Latency       | 不依赖每次远程 RPC         |
| High Availability | 不依赖单个中心节点         |
| Roughly Ordered   | 趋势递增，有利于数据库索引 |
| Compact           | 占用较少的存储空间         |

雪花算法的核心思想：**唯一 ID = 时间戳 + 机器标识 + 毫秒内序列号。**

经典 Twitter Snowflake 使用一个 64-bit 整数存储 ID：

```
符号位
固定为 0，保证 ID 为非负整数
1 bit

时间戳
当前时间与自定义 Epoch 的毫秒差值
41 bits

数据中心 ID
最多 32 个数据中心
5 bits

机器 ID  （Worker ID）
每个数据中心最多 32 个节点
5 bits

序列号
每个节点每毫秒最多生成 4096 个 ID
12 bits
```

- 使用 41 bits 表示毫秒级时间戳（Timestamp）：2^41 ms = 69.7 年

  为了避免浪费时间戳空间，通常不会直接使用 Unix Timestamp，而是设置一个业务自己的起始时间 Epoch。

  例如，选择 2025 年 1 月 1 日作为 Epoch，那么这套 ID 空间大约可以使用到 2094 年。

  时间戳的作用是区分不同时间生成的 ID，同时提供趋势递增的特性。

- 机器标识 （Worker ID） 的作用是：即使两台服务器在同一毫秒生成 ID，也不会发生冲突。

- 序列号（Sequence）：使用 12 bits 区分同一节点、同一毫秒内生成的多个 ID。

  当进入新的毫秒时，序列号重新从 0 开始。



本质上，雪花算法把整个 ID 空间划分成三个维度：

- 时间维度：不同毫秒生成不同 ID。
- 空间维度：不同节点生成不同 ID。
- 并发维度：同一节点、同一毫秒内使用序列号区分。

只要三个字段的组合不重复，最终生成的 ID 就不会重复。

这实际上是一种 **ID Namespace Partitioning（ID 命名空间分区）**。通过提前划分 ID 空间，消除了生成 ID 时节点之间的实时协调需求。

```mermaid
flowchart TD
    A[请求生成 ID] --> B[获取当前时间戳]
    B --> C{是否发生时钟回拨}
    C -->|是| D[拒绝请求或等待时钟恢复]
    C -->|否| E{是否与上次时间戳相同}
    E -->|否| F[Sequence = 0]
    E -->|是| G[Sequence += 1]
    G --> H{序列号是否溢出}
    H -->|是| I[等待下一毫秒]
    I --> F
    H -->|否| J[更新时间戳状态]
    F --> J
    J --> K[位运算拼接 ID]
    K --> L[返回 ID]
```



- 整个正常执行过程只涉及本地时钟、本地内存和整数运算，不需要访问数据库，也不需要与其他节点通信。

```py
import time
import threading

class Snowflake:
    EPOCH = 1735689600000  # 2025-01-01 UTC
    MAX_TIMESTAMP = (1 << 41) - 1
    MAX_SEQUENCE = (1 << 12) - 1

    def __init__(self, datacenter_id, worker_id):
        if not 0 <= datacenter_id < 32:
            raise ValueError("Invalid datacenter ID")

        if not 0 <= worker_id < 32:
            raise ValueError("Invalid worker ID")

        self.datacenter_id = datacenter_id
        self.worker_id = worker_id

        self.last_timestamp = -1
        self.sequence = 0
        self.lock = threading.Lock()

    def _now(self):
        return time.time_ns() // 1_000_000

    def _wait_next_ms(self, last_timestamp):
        while True:
            timestamp = self._now()

            if timestamp < last_timestamp:
                raise RuntimeError("Clock moved backwards")

            if timestamp > last_timestamp:
                return timestamp

            time.sleep(0.0001)

    def next_id(self):
        with self.lock:
            timestamp = self._now()

            # 1. 检测时钟回拨
            if timestamp < self.last_timestamp:
                raise RuntimeError("Clock moved backwards")

            # 2. 同一毫秒内递增序列号
            if timestamp == self.last_timestamp:
                if self.sequence == self.MAX_SEQUENCE:
                    timestamp = self._wait_next_ms(
                        self.last_timestamp
                    )
                    self.sequence = 0
                else:
                    self.sequence += 1
            else:
                self.sequence = 0

            # 3. 检查时间戳范围
            delta = timestamp - self.EPOCH

            if not 0 <= delta <= self.MAX_TIMESTAMP:
                raise RuntimeError("Timestamp out of range")

            self.last_timestamp = timestamp

            # 4. 拼接 ID
            return (
                (delta << 22)
                | (self.datacenter_id << 17)
                | (self.worker_id << 12)
                | self.sequence
            )

generator = Snowflake(datacenter_id=1, worker_id=2)

for _ in range(10):
    print(generator.next_id())
```



**Failure：雪花算法的核心故障场景**

1.**时钟回拨（Clock Rollback）**：服务器的物理时钟并不保证单调递增。NTP 校时、虚拟机迁移、人工修改时间等操作，都可能导致系统时钟回拨。

| 方案           | 原理                        | 代价                           |
| -------------- | --------------------------- | ------------------------------ |
| 拒绝生成       | 检测回拨后直接报错          | 降低可用性                     |
| 阻塞等待       | 等待物理时钟追上历史时间    | 增加延迟                       |
| 逻辑时间       | 使用不回退的逻辑时间推进 ID | 可能偏离真实时间，需要处理重启 |
| 更换 Worker ID | 使用新的、未冲突的 ID 空间  | 消耗机器标识空间               |
| 持久化时间水位 | 保存已使用的最大时间边界    | 增加存储与恢复复杂度           |

- 生产中可以对小幅回拨进行有限等待，对大幅回拨停止服务并告警。

2.**Worker ID 冲突**：Worker ID 的分配本身就是一个分布式协调问题。

```mermaid
flowchart TD
    A[etcd / ZooKeeper] -->|分配 Worker 1| B[Instance A]
    A -->|分配 Worker 2| C[Instance B]
    A -->|分配 Worker 3| D[Instance C]
    B --> E[本地生成 ID]
    C --> F[本地生成 ID]
    D --> G[本地生成 ID]
```

常见分配方式包括静态配置、数据库注册、etcd / ZooKeeper 协调、Kubernetes StatefulSet Ordinal（需要保证全局命名空间不冲突）。

但是，引入 Lease（租约）之后还会出现一个更深层的问题：

假设 A 因为网络分区失去了租约，协调服务将 Worker ID 1 分配给 B，而 A 仍然在本地生成 ID。

此时两个节点可能同时使用 Worker ID 1。

**仅仅使用分布式锁或租约分配 Worker ID，并不足以绝对保证唯一性。** 还需要处理旧节点停止生成、Worker ID 安全复用、时间水位隔离等问题。

这与 Split Brain、Lease、Fencing Token 等分布式协调问题有直接联系。

3.**序列号耗尽**: 一个节点在同一毫秒内已经生成了 4096 个 ID，第 4097 个请求怎么办？

经典做法是等待下一毫秒。

这意味着 Snowflake 虽然是纯本地生成算法，但也不是完全无等待的（Wait-free）。

在极端并发下，可能产生排队、锁竞争和尾延迟上升。

4.**服务重启**：生产环境需要考虑持久化时间水位、重启等待、安全分配新的 Worker ID 等机制。



**不保证全局严格递增，只保证在正常运行条件下单个生成器内部严格递增，以及跨节点趋势递增。**

因为节点之间存在 Clock Skew（时钟偏差），后生成的 ID 反而可能更小。

即使两个节点时钟完全同步，同一毫秒内 ID 的大小也由 Worker ID 和 Sequence 决定，而不是真实的事件发生顺序。

因此，Snowflake ID 不能直接用来实现：

- 全局严格事件排序。
- 分布式事务的提交顺序。
- 因果关系（Causal Ordering）判断。
- Linearizability 保证。

这些问题需要借助 Logical Clock、HLC、共识协议或全局 Sequencer 等其他机制。



**雪花算法适合数据库主键**

Snowflake 相比随机 UUID v4，通常具有更好的索引写入局部性、更紧凑的主键存储空间。

Snowflake 使用 8 字节整数，而 UUID 原始表示需要 16 字节。

不过，递增主键也可能导致索引尾部写入热点。在 Range Sharding（范围分片）的分布式数据库中，还可能导致新数据集中写入最后一个分片。

因此，趋势递增不是在所有存储架构中都具有优势。



分布式ID生成：

| 方案           | 是否需要远程协调 | 有序性             | 主要问题              |
| -------------- | ---------------- | ------------------ | --------------------- |
| MySQL 自增 ID  | 每次分配         | 单实例递增         | 中心化瓶颈            |
| Redis INCR     | 每次分配         | 单计数器递增       | 网络开销、故障切换    |
| UUID v4        | 不需要           | 无序               | 索引局部性较差        |
| UUID v7        | 不需要           | 时间趋势递增       | 128 bits、概率唯一    |
| 数据库号段模式 | 批量分配时       | 趋势递增或局部递增 | 号段浪费、补充号段    |
| Snowflake      | 节点注册等阶段   | 趋势递增           | 时钟与 Worker ID 管理 |



## **不同业务 ID 的常见生成方式**

| ID 类型                   | 常见生成方式                  | 核心考虑               |
| ------------------------- | ----------------------------- | ---------------------- |
| Order ID（订单 ID）       | Snowflake、UUID v7、号段模式  | 唯一性、索引效率       |
| Order Number（订单编号）  | 日期 + 业务编码 + 序列号      | 用户可读、客服查询     |
| Payment ID（支付 ID）     | UUID、Snowflake               | 唯一性、交易关联       |
| Transaction ID（交易 ID） | UUID、Snowflake、支付平台分配 | 交易追踪、对账         |
| Event ID（事件 ID）       | UUID v4/v7                    | 去中心化生成、事件去重 |
| Message ID（消息 ID）     | UUID、消息中间件分配          | 消息追踪、去重         |
| Request ID（请求 ID）     | UUID v4/v7                    | 跨服务请求关联         |
| Trace ID（链路 ID）       | 128-bit 随机 ID               | 分布式链路追踪         |
| User ID（用户 ID）        | 数据库自增、Snowflake、UUID   | 主键、分片             |
| Session ID（会话 ID）     | 密码学安全随机数              | 不可预测性、安全性     |
| Job ID（任务 ID）         | UUID、Snowflake               | 分布式任务管理         |
| Idempotency Key（幂等键） | UUID、业务唯一键              | 防止重复执行           |





## **分布式资源调度与云计算**













### 分布式工具

- 云原生与底层资源调度层：无论是传统后端还是大模型推理部署，现代企业基本都运行在容器与调度平台上

  - **Kubernetes（K8s）：** 工业界事实标准的分布式容器编排引擎。

    > Pod 调度机制、Service 负载均衡、HPA 自动扩缩容、Operator 原理。在 LLM 领域，K8s 结合 NVIDIA GPU Operator 和 Volcano/Kueue 调度器广泛用于推理服务编排和训练集群管理（与 Slurm 形成双雄格局）。

  - Slurm （Simple Linux Utility for Resource Management）：集群资源管理器与作业调度器。Slurm 负责维护任务队列、分配节点权限、监控硬件健康，并在任务开始时同时拉起所有分配节点上的进程。

    > 工程师写一个提交脚本（`sbatch`），声明“我需要 8 台机器、共 64 张 H100 显卡，运行 48 小时”。Slurm 会在集群有空闲资源时把这 64 张卡锁定分配给他，并自动配置好环境变量让 PyTorch / DeepSpeed 开始分布式训练



LLM：工具主要围绕**突破单卡显存限制、多卡/多机高带宽计算通信、推理显存调度与高吞吐路由**构建

- 分布式训练与显存优化框架：

  - DeepSpeed：将模型参数、梯度和优化器状态切分到多张显卡上，显著降低单卡显存占用。

    > 用 8 张 80GB 显存的 GPU 微调一个 70B 参数的模型时，单卡根本装不下完整的模型权重与优化器状态；开启 DeepSpeed ZeRO-3 后，每张卡只保存 1/8 的状态，计算时通过高速互联按需拉取

  - Megatron-LM / Megatron-Core（NVIDIA）：为**超大规模** Transformer 设计的**底层训练库**，核心能力是原生支持高效的张量并行（TP）、流水线并行（PP）和专家并行（EP）

    > 训练千亿级参数的基座模型（如 Llama-3 405B 或大型 MoE 模型）时，需要跨几十甚至上百台服务器协同，通常会用 Megatron-Core 将单层矩阵乘法切分到单机 8 卡（**NVLink 通信**），再将不同网络层切分到多台机器间流水线执行

  - PyTorch FSDP：yTorch 原生内置的全分片数据并行模块，设计理念类似 DeepSpeed ZeRO，无需引入重型第三方依赖即可实现跨卡参数分片。

    > 使用纯 PyTorch 技术栈进行中小规模集群（如 16 卡或 32 卡）的模型继续预训练或全量微调时，直接调用 `FSDP` 包装模型即可实现显存切分与多机梯度同步。

- 分布式推理网关与流量调度:

  - Higress / LiteLLM / vLLM Semantic Router： 针对大模型 API 的专用网关，不仅做负载均衡，还能基于 Token 速率限制、KV Cache 命中率感知路由、多模型故障自动切换（Fallback） 进行调度。

- 分布式推理引擎与跨节点路由：

  - vLLM / SGLang： 高吞吐大模型推理引擎，通过 PagedAttention / RadixAttention 管理显存中的 KV Cache，并原生支持多卡张量并行（TP）与流水线并行（PP）。

    > 部署一个 70B 或 405B 模型对外提供高并发对话 API 时，单卡显存不足，启动 vLLM 时指定 `--tensor-parallel-size 8`，它会自动把模型切分到 8 张卡上协同解码；
    >
    > SGLang 还能在多节点部署时根据 Prompt 前缀缓存（Prefix Cache）命中率将相同上下文的请求路由到同一台机器，避免重复计算

  - llm-d / NVIDIA Dynamo / ByteDance AIBrix：面向 Kubernetes 集群的分布式推理编排与 PD 分离（Prefill-Decode Disaggregation） 框架。

  - TensorRT-LLM（NVIDIA）： 针对 NVIDIA GPU 深度压榨硬件性能的推理引擎，支持 FP8/INT4 量化、算子融合与 In-flight Batching，常与 Triton Inference Server 配合使用

    > 常与 vLLM/SGLang 对比吞吐与延迟。

  - Triton Inference Server（NVIDIA）： 生产级多框架模型推理服务框架，支持多模型并发执行（Concurrent Model Execution）与动态批处理（Dynamic Batching）。

  - llama.cpp： 侧重端侧、CPU 及跨平台异构推理的轻量级框架，支持 GGUF 量化格式。

- 分布式工作流与强化学习编排：

  - Ray（Ray Data / Ray Train / Ray Serve）：通用 Python 分布式计算底座，负责在异构（CPU + GPU）集群上统一**调度**数据处理、模型训练、推理服务与强化学习多模型协同。

    > 用 `Ray Data` 调度 100 个 CPU 节点清洗和切分十亿级网页文本，同时流水线式喂给 32 个 GPU 节点上的 vLLM 实例做批量向量化或打标
    >
    > 使用基于 Ray 构建的 **veRL** 或 **OpenRLHF**，在同一个集群中同时分配不同数量的 GPU 分别运行 Actor（生成回答）、Reward（打分）和 Reference（参考）模型，实现多角色协同采样与权重更新

- 分布式网络通信与存储底座：

  - NCCL（NVIDIA Collective Communications Library）：专门负责多 GPU 之间以及跨节点 InfiniBand/RoCE 网卡之间的高速集合通信（如 `AllReduce` 梯度求和、`AllGather` 参数聚合）。

    > 每次反向传播算出梯度后，所有 GPU 通过 NCCL 在毫秒级内完成梯度同步，确保每张卡上的模型权重在下一步更新时完全一致。

    > 机内走 NVLink，机间走 IB 或无损以太网 RoCE，以及 GPUDirect RDMA 零拷贝原理

  - **Lustre / JuiceFS / Alluxio：** 高性能分布式文件系统/缓存加速层。千卡训练集群同时读取 TB 级数据集和保存几十 GB 的 Checkpoint 时，普通存储会被瞬间打垮，必须依赖这类分布式存储。

- 分布式数据工程与特征/向量存储：

  - Milvus / Qdrant / Weaviate： 分布式向量数据库，用于十亿级向量的分布式分片索引（HNSW、IVF）与高并发相似度检索（RAG 系统的核心组件）。
  - Dask / Hugging Face Datasets（Streaming 模式）： 轻量级 Python 分布式数据处理库，常在中小规模清洗任务中作为 Spark 或 Ray Data 的替代方案出现。



后端领域：

工具主要围绕**高并发请求分发、微服务治理、分布式数据分片存储、异步削峰与状态一致性**构建。

- 分布式流量入口与微服务治理：

  - Nginx / Envoy / Kong：反向代理、API 网关与七层负载均衡，将海量外部用户请求按策略分发到后端多台应用服务器。

    > 每秒有数万次商品详情页访问，**网关层**（如 Envoy 或 Nginx）**将流量轮询分发**给后端 50 个无状态应用节点，一旦某个节点宕机立即自动摘除流量。

  - Spring Cloud / Dubbo / gRPC：让拆分后的独立业务服务像调用本地函数一样跨网络通信。

    >  用户下单时，“订单服务”通过 gRPC 或 Dubbo **调用**“库存服务”扣减库存、调用“优惠券服务”核销券码，**各服务独立部署、互不阻塞**。

  - Nacos / Consul / etcd： 服务注册中心、动态配置中心与分布式协调组件（etcd 底层基于 Raft 共识算法）。

    > 当“支付服务”因为流量激增自动扩容了 10 台新机器时，**新实例向 Nacos 注册自己的 IP 和端口**，“订单服务”实时感知变化并开始**向新机器发送请求**；同时运维人员修改 Nacos 中的限流阈值，所有节点秒级生效。

  - Apache ZooKeeper： 早期大数据（Kafka/Hadoop）和后端（Dubbo）最经典的分布式协调组件（基于 ZAB 协议）

    > 常将其与 etcd（Raft 协议）和 Nacos（CP/AP 切换）做对比。

  - Istio： 通过 Sidecar（边车模式，通常基于 Envoy）把服务发现、熔断、限流、灰度发布和加密通信从业务代码中剥离出来下沉到基础设施层


- 分布式存储、数据库与缓存：

  - Redis Cluster：分布式内存键值数据库，将数据按哈希槽（Hash Slot）分散存储在多个节点上，提供**微秒级高并发读写**。

    > 社交平台的热门微博榜单或秒杀活动的库存计数器，单机内存和网卡扛不住百万级 QPS，通过 Redis Cluster 将数据分片到几十个节点共同扛住读压力。

  - TiDB / CockroachDB / ShardingSphere：分布式**关系型数据库**或分库分表中间件，突破单机 MySQL 的存储容量与写入并发上限。

    > 金融或大型电商系统的历史订单表积累到百亿行、数十 TB 时，单机数据库查询和备份已瘫痪；使用 TiDB 或 ShardingSphere 按用户 ID 将数据自动水平**拆分到多台存储节点**，对外依然保持标准 SQL 事务体验。

  - Elasticsearch / Ceph / MinIO：分别解决海量**非结构化文本的分布式全文检索**，以及海量图片、视频、日志文件的分布式对象/块存储。

    > 电商平台的商品搜索框使用 Elasticsearch 在**毫秒内从数亿商品中检索关键词**；用户上传的短视频和头像则切分多副本存放在 MinIO 或 Ceph 集群中防止硬盘损坏丢失。

  - Memcached： 纯内存分布式缓存，多线程模型

  - ClickHouse / Doris： 分布式列式分析数据库，后端做海量日志检索和实时多维报表时极高频使用

- 分布式消息队列（异步解耦与削峰）：

  - Apache Kafka / RocketMQ：分布式发布-订阅消息系统，支持高吞吐持久化存储与多消费者并行消费。

    > 抢购活动零点开启瞬间涌入 50 万笔下单请求，后端先将**订单请求快速写入** RocketMQ **队列**，保护数据库不被打垮，下游的库存、积分、物流系统再**按各自的处理能力从队列中平稳拉取并消费**消息。

- 分布式限流与熔断：

  - Sentinel / Resilience4j： 防止高并发下单个节点故障引发整个微服务集群雪崩（熔断、降级、令牌桶/漏桶限流）。

- 分布式事务与任务调度：

  - Seata：解决微服务拆分后**跨多个独立数据库**的分布式**事务一致性**问题。

    > 转账业务中，A 银行账户扣款成功但 B 银行账户入账超时，Seata 协调两个独立数据库执行回滚，确保资金既不凭空多出也不莫名消失。

  - XXL-JOB / ElasticJob：分布式**定时任务调度**平台，支持任务分片并行执行与故障转移。

    > 银行每天凌晨需要对 1 亿个账户进行日终计息，调度平台把这 1 亿个账户拆成 100 个分片，分发给 20 台服务器同时跑批，将原本 5 小时的计算压缩到 15 分钟内完成。

- 分布式链路追踪与可观测性：

  - SkyWalking / Jaeger / Zipkin： 微服务调用链跨越几十个节点时，用来**定位哪一个服务响应慢或报错**。
  - Prometheus + Grafana： 分布式集群指标采集、监控与告警。

| **职能层**              | **LLM 领域典型工具**                                         | **传统后端领域典型工具**                                     |
| ----------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| **任务/流量分发与路由** | Ray Serve、llm-d、SGLang Router（看重前缀缓存命中率与显存负载） | Nginx、Envoy、Spring Cloud Gateway（看重轮询、连接数与接口路径） |
| **核心计算/业务执行**   | DeepSpeed、Megatron-LM、vLLM、SGLang（切分矩阵乘法与 KV Cache） | Spring Boot、Go Gin、gRPC、Dubbo（执行业务逻辑与 CRUD）      |
| **海量数据/状态存储**   | HBM 显存分片、分布式文件系统（Lustre/CPFS 存海量权重与语料） | TiDB、MySQL 分库分表、Redis Cluster、Kafka                   |
| **底层通信与协调**      | NCCL（GPU 间高速集合通信）、Ray Core（异构资源调度）         | etcd、Nacos、ZooKeeper（服务发现、分布式锁、配置同步）       |

| **层级**                        | **职责定位**                     | **典型代表工具**                                             | **形象比喻**                                            |
| ------------------------------- | -------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------- |
| **第一层：算力与资源调度层**    | 管物理机、管显卡分配、管任务排队 | **Slurm**（超算/AI训练集群常用）、**Kubernetes / K8s**（云原生/后端/推理常用） | **包工头 / 调度中心**：决定把哪几台卡车分给哪个施工队。 |
| **第二层：分布式计算/编排框架** | 把代码和数据拆到分到的机器上跑   | **Spark**（离线大数据）、**Flink**（实时大数据）、**Ray**（AI 异构任务编排）、**DeepSpeed**（大模型训练） | **施工方法与流水线**：决定工人怎么分工搬砖。            |
| **第三层：底层通信与存储层**    | 机器之间传数据、存数据           | **NCCL**（GPU 间高速通信）、**Kafka**（实时数据管道）、**HDFS / S3**（海量存储） | **高速公路与仓库**：负责运送材料和存放成品。            |

大数据与工作流编排领域（连接后端与 AI 的桥梁）：

> **大数据系统（Kafka + Spark + Flink）** 负责把分散在后端各处的“数据孤岛”收集起来，通过分布式清洗、关联、脱敏和格式转换，提炼成高质量的 Token 语料或特征向量。
>
> 

- **Apache Spark：** 分布式**离线批处理**引擎。存储在分布式文件系统（如 HDFS、对象存储 S3）里的 PB 级海量数据切分成许多分区（RDD / DataFrame），分发给集群中的几十上百个 Worker 节点在内存中并行计算，最后汇总结果。

  > 电商平台每天凌晨用 Spark 跑一遍昨天全站几亿条订单日志，统计各品类的销售额和转化率。
  >
  > 大模型预训练之前，很多团队会用 Spark 对从互联网抓取的数十 TB 网页文本进行分布式去重、敏感词过滤和格式清洗。

- **Apache Flink：** 分布式**实时流计算**引擎。原生流式架构。数据像水流一样源源不断地从消息队列（如 Kafka）涌入，Flink 在多台机器上建立起分布式流水线算子，**数据来一条就立刻处理一条**，延迟通常在**毫秒级**。同时它通过分布式快照（Checkpoint）机制，保证节点宕机时数据既不丢也不重算（Exactly-Once）。

  > 用户刷信用卡的瞬间，Flink 在几十毫秒内聚合该用户过去 5 分钟的异地消费频次、设备指纹等状态，实时拦截盗刷交易。
  >
  > 抖音、淘宝等 App 根据你刚刚点赞或停留的视频，用 Flink 实时计算你的兴趣特征并更新推荐列表。
  >
  > 双十一期间屏幕上每秒跳动的实时成交额统计。

- **Apache Airflow / Prefect / Kubeflow：** 分布式**工作流编排**工具（DAG 调度器）。

  > 每天定时自动触发：先跑 Spark 清洗昨天的数据 -> 校验数据质量 -> 触发 Ray/DeepSpeed 增量微调模型 -> 跑评估脚本 -> 自动更新模型服务。   

- **Apache Hadoop（HDFS + YARN）：** 大数据时代的奠基石。HDFS 是分布式文件系统，YARN 是早期资源调度器（现在正逐步被 K8s 和对象存储 S3/OSS 替代，但大数据原理仍会涉及）





> 全景举例：
>
>  1：在线业务发生（传统后端分布式主场）
>
> 双十一零点，100 万用户同时打开 App 搜索商品、咨询客服、下单支付。
>
> - **流量接入与路由：** 请求首先打到 **Nginx / Envoy** 网关，通过负载均衡分发给后端成百上千个无状态微服务实例（由 **K8s** 托管，通过 **Nacos / etcd** 做服务发现）。
> - **高并发读写：** 抢购商品的库存扣减直接在内存分片的 **Redis Cluster** 中完成（微秒级响应）；用户的核心订单数据则通过分库分表中间件或分布式数据库（**TiDB**）持久化落盘；如果涉及跨库转账，由 **Seata** 保证分布式事务一致性。
> - **异步解耦与事件发出：** 下单、点击、客服对话等海量行为日志不能直接同步写入分析库，否则会拖垮业务系统。后端服务把这些事件迅速丢进分布式消息队列 **Kafka / RocketMQ** 中，实现“削峰填谷”。
> - **监控兜底：** 全程由 **SkyWalking** 追踪接口调用链路，**Prometheus + Grafana** 监控服务器负载。
>
> 2：数据汇聚、清洗与特征提炼（大数据工程主场）
>
>  后端源源不断地往 **Kafka** 里灌入每秒数十万条的原始日志，这些数据杂乱无章，既不能直接做经营分析，也不能直接喂给 AI 训练。
>
> - **实时流处理（毫秒级响应）：** **Apache Flink**  实时消费 **Kafka** 中的交易事件，在内存中做滑动窗口统计（例如“某账号 1 分钟内异地登录并大额下单”），**毫秒级触发风控拦截**，同时将**实时统计结果**写入 **ClickHouse / Doris** 供运营大屏展示。
> - **海量落盘与离线批处理（TB/PB 级加工）：** **Kafka** 中的全量原始日志与业务数据库切片被**定期同步到分布式存储**（**HDFS / 对象存储 S3**）的数据湖中。每天凌晨，工作流调度器 **Airflow** 自动触发 **Apache Spark** 任务，对过去 24 小时的几十 TB 用户对话日志、商品评论和行为轨迹进行分布式去重、脱敏、质量过滤和特征拼接。
>
> 3：模型训练、对齐与评估（AI 训练分布式主场）
>
> 算法团队希望利用清洗出来的海量高质量电商客服对话和商品数据，训练一个专属的“电商导购大模型”。
>
> - **算力申请与调度：** 通过 **Slurm**（或 K8s 上的训练调度器）向集群申请 32 台配备 8 张 GPU 的服务器，并将 **JuiceFS / Lustre** 高性能分布式存储挂载到每台机器上，确保训练时能高速读取刚才 **Spark** 产出的语料。
> - **分布式预训练与微调：** 启动 **Ray Train** 协调多机任务，底层结合 **DeepSpeed（ZeRO-3）** 和 **Megatron-LM（张量并行 + 流水线并行）** 把庞大的模型权重切分到 256 张显卡中。每次计算完梯度，所有 GPU 通过高速网络（**NVLink + InfiniBand**）和 **NCCL** 库在毫秒级完成梯度同步。
> - **强化学习对齐（RLHF / GRPO）：** 为了让模型回答更符合导购规范，团队使用基于 **Ray** 构建的强化学习框架（如 **veRL**），在集群中同时调度“生成模型、奖励打分模型、参考模型”协同采样并更新权重。
> - **向量知识库构建：** 与此同时，利用 **Ray Data** 调度 **vLLM** 进行大规模离线批量推理，把全站几亿件商品的说明书转化为向量，存入分布式向量数据库 **Milvus / Qdrant** 中。
>
> 4：智能推理上线，反哺前端用户（AI 推理与后端融合主场）
>
> 新模型训练并评估通过，正式上线替代旧版客服机器人，服务百万用户。
>
> - **分布式推理部署：** 运维团队在 **K8s** 上通过 **Ray Serve** 或 **Triton Inference Server** 拉起多组 **vLLM / SGLang / TensorRT-LLM** 推理实例（单模型跨 8 卡张量并行，多副本横向扩容，超长上下文场景甚至启用 **PD 分离**架构）。
> - **智能网关路由：** 用户在 App 里向 AI 助手提问时，请求经过 AI 专用网关（**Higress / LiteLLM**），网关根据问题长度、Token 限流策略以及哪台 GPU 机器上有现成的 **KV Cache 前缀缓存**，精准路由到最优节点。
> - **RAG 闭环协同：** 推理服务一边通过 **gRPC** 调取阶段 1 的后端“订单/物流微服务”查用户快递状态，一边查询阶段 3 的 **Milvus** 向量库检索商品参数，最后生成回答返回给用户——而用户对这次回答的“点赞或点踩”，又会作为新日志流入 **Kafka**，开启下一轮数据闭环。





## 项目中用法

- **Backend 项目：构建一个类似Amazon 的分布式电商交易平台。**

假设平台拥有千万级用户、百万级商品，需要支持商品搜索、购物车、下单、库存扣减、支付、物流、秒杀以及实时数据分析。

```mermaid
flowchart TD
    U["Web / App 用户"] --> CDN["CDN / DNS"]
    CDN --> LB["Nginx / Load Balancer"]
    LB --> GW["API Gateway"]
    GW --> US["用户服务"]
    GW --> PS["商品服务"]
    GW --> OS["订单服务"]
    GW --> SS["搜索服务"]
    GW --> CS["购物车服务"]
    OS --> IS["库存服务"]
    OS --> PAY["支付服务"]
    PS --> R["Redis Cluster"]
    CS --> R
    US --> DB["MySQL 分布式数据库集群"]
    PS --> DB
    OS --> DB
    IS --> DB
    PAY --> DB
    SS --> ES["Elasticsearch"]
    DB --> CDC["CDC / Debezium"]
    CDC --> MQ["Kafka Cluster"]
    OS --> MQ
    MQ --> LS["物流服务"]
    MQ --> NS["通知服务"]
    MQ --> FL["Flink / Spark"]
    FL --> OL["ClickHouse / 数据湖"]
    PS --> S3["S3 / 对象存储"]
```

```
支撑整个平台的基础设施
服务协调
etcd / ZooKeeper / Nacos

资源调度
Docker / Kubernetes

服务通信
gRPC / Dubbo / Envoy

可观测性
Prometheus / Grafana / OTel

可靠性
Retry / Circuit Breaker / SLO

数据正确性
Raft / MVCC / Saga / 2PC
```

**演进状况：**

单机应用：解决基本业务需求

```
Client Backend MySQL
```

| 引入知识                     | 工程技术   |
| ---------------------------- | ---------- |
| Process、Thread、Concurrency | Java / Go  |
| TCP、HTTP                    | Web Server |
| B+ Tree、Index               | MySQL      |
| ACID、MVCC、2PL              | InnoDB     |
| WAL、Crash Recovery          | Redo Log   |
| Connection Pool              | HikariCP   |



应用水平扩容：单台服务器扛不住请求

| 引入知识           | 工程技术       |
| ------------------ | -------------- |
| Load Balancing     | Nginx、HAProxy |
| Stateless Service  | 无状态应用     |
| Session Sharing    | Redis、Token   |
| Health Check       | 心跳与探活     |
| Horizontal Scaling | 多实例部署     |
| Reverse Proxy      | Nginx          |

- 数据库仍然只有一台

分布式缓存：数据库读取压力过大

| 引入知识              | 工程技术             |
| --------------------- | -------------------- |
| Cache Aside           | Redis                |
| TTL、LRU、LFU         | 缓存淘汰             |
| Consistent Hashing    | Memcached 客户端分片 |
| Hash Slot             | Redis Cluster        |
| Replication、Failover | Redis Sentinel       |
| Cache Invalidation    | 缓存一致性           |
| Hotspot               | 热 Key 治理          |

开始遇到缓存穿透、击穿、雪崩以及数据库与缓存一致性问题



数据库分布式化：单机容量和可用性达到瓶颈

| 引入知识             | 工程技术          |
| -------------------- | ----------------- |
| Leader-Follower      | MySQL Replication |
| Read/Write Splitting | ProxySQL          |
| Sharding             | ShardingSphere    |
| Data Migration       | 在线扩缩容        |
| Consensus、Raft      | TiKV、CockroachDB |
| Quorum               | 多副本一致性      |
| CAP、PACELC          | 数据库架构选型    |
| LSM Tree             | RocksDB、TiKV     |

可以选择 MySQL 分库分表路线，也可以选择 TiDB 等分布式数据库路线



微服务拆分：单体应用越来越难维护

| 引入知识                 | 工程技术              |
| ------------------------ | --------------------- |
| RPC、Serialization       | gRPC、Protobuf、Dubbo |
| Service Discovery        | Nacos、Consul         |
| Distributed Coordination | etcd、ZooKeeper       |
| Lease、Heartbeat         | 服务注册与探活        |
| Configuration Management | Nacos                 |
| API Gateway              | Kong、APISIX          |
| Service Mesh             | Envoy、Istio          |

原本的本地函数调用变成了网络调用，Partial Failure 成为日常问题



分布式事务：跨服务下单如何保证正确性

| 引入知识             | 工程技术             |
| -------------------- | -------------------- |
| 2PC、XA              | 分布式数据库事务     |
| Saga、TCC            | Seata、业务补偿      |
| Idempotency          | 幂等键、唯一索引     |
| Distributed Lock     | etcd、ZooKeeper      |
| Fencing Token        | 防止过期锁持有者写入 |
| Transactional Outbox | DB + Kafka           |
| Eventual Consistency | 异步业务协调         |

这是分布式理论与实际业务结合最紧密的阶段之一



消息队列：同步调用链太长，服务耦合严重

| 引入知识                 | 工程技术          |
| ------------------------ | ----------------- |
| Pub/Sub、Event Streaming | Kafka             |
| Append-only Log          | Kafka Partition   |
| Consumer Group、Offset   | 消费者协调        |
| At-least-once            | 消息可靠投递      |
| Exactly-once             | Kafka 事务、Flink |
| Retry、DLQ               | 消费失败处理      |
| Backpressure             | 消费速率控制      |
| CDC                      | Debezium、Canal   |

物流、通知、积分等非核心业务逐渐从下单关键路径中移出



大数据与搜索：业务数据产生新的价值

| 业务需求     | 引入技术                | 工程工具      |
| ------------ | ----------------------- | ------------- |
| 商品全文搜索 | Inverted Index          | Elasticsearch |
| 实时销售统计 | Stream Processing       | Flink         |
| 历史订单分析 | Batch Processing        | Spark         |
| 多维度报表   | Columnar Storage、OLAP  | ClickHouse    |
| 海量图片存储 | Object Storage          | S3、MinIO     |
| 海量离线数据 | Distributed File System | HDFS          |
| 实时数据同步 | CDC                     | Debezium      |
| 数据湖       | Lakehouse               | Iceberg       |

由 OLTP 交易系统逐渐演进出独立的数据基础设施



云原生：几百个服务如何部署和管理

| 引入知识                   | 工程技术             |
| -------------------------- | -------------------- |
| Namespace、cgroups         | Docker               |
| Container Runtime          | containerd           |
| Cluster Scheduling         | Kubernetes           |
| Bin Packing                | Kubernetes Scheduler |
| Control Plane / Data Plane | Kubernetes           |
| Declarative State          | Controller、Operator |
| Consensus                  | etcd / Raft          |
| Autoscaling                | HPA、KEDA            |
| Rolling Update             | Deployment           |
| Workflow Scheduling        | Airflow、Argo        |

分布式系统开始负责管理其他分布式系统



高可用与可靠性：应对秒杀、故障和突发流量

| 引入知识               | 工程技术               |
| ---------------------- | ---------------------- |
| Rate Limiting          | Token Bucket、Redis    |
| Circuit Breaker        | Sentinel、Resilience4j |
| Bulkhead               | 线程池与资源隔离       |
| Retry、Backoff、Jitter | RPC Client             |
| Load Shedding          | Gateway                |
| Metrics                | Prometheus             |
| Logging                | ELK、Loki              |
| Distributed Tracing    | OpenTelemetry、Jaeger  |
| Chaos Engineering      | Chaos Mesh             |
| Consistency Testing    | Jepsen                 |
| SLI、SLO、Error Budget | SRE                    |

最终目标从功能可用变成稳定、可靠、可扩展、可观测且成本可控



```mermaid
sequenceDiagram
    participant U as 用户
    participant G as Gateway
    participant O as 订单服务
    participant R as Redis
    participant I as 库存服务
    participant D as Database
    participant P as 支付服务
    participant K as Kafka
    participant L as 物流服务

    U->>G: 提交订单
    Note over G: HTTP / 限流 / 负载均衡
    G->>O: RPC
    O->>R: 查询商品缓存
    R-->>O: 商品信息
    O->>D: 创建待支付订单
    Note over D: MVCC / WAL / 幂等
    O->>I: 预留库存
    I->>D: 库存事务
    O->>P: 发起支付
    P-->>O: 支付成功
    O->>D: 更新订单 + Outbox
    D-->>K: CDC 发布订单事件
    K-->>L: 异步消费
    O-->>G: 返回订单结果
    G-->>U: 下单成功
```





- **AI Infra 项目：构建一个类似 ChatGPT 的大模型训练与推理服务平台**

构建一个支持多模型、多用户、多 GPU 的 LLM 平台。

不仅要能够训练模型，还要支持模型部署、在线推理、流式输出、自动扩缩容、GPU 资源管理和故障恢复。

```mermaid
flowchart TD
    U["用户 / API Client"] --> GW["LLM API Gateway"]
    GW --> RT["Model Router"]
    RT --> SC["Inference Scheduler"]
    SC --> PF["Prefill GPU Workers"]
    SC --> DC["Decode GPU Workers"]
    PF --> KV["Distributed KV Cache"]
    KV --> DC
    DC --> OUT["Streaming Response"]
    OUT --> U
    DATA["Training Dataset"] --> ST["S3 / Distributed Storage"]
    ST --> TR["Distributed Training"]
    TR --> GPU["GPU Cluster"]
    TR --> CK["Distributed Checkpoint"]
    CK --> MR["Model Registry"]
    MR --> PF
    MR --> DC
    CP["Kubernetes / Ray / Slurm"] -.-> GPU
    CP -.-> PF
    CP -.-> DC
    ET["etcd / Metadata"] -.-> CP
```

```
Application
Chat API、模型管理、多租户

Serving & Training
vLLM、SGLang、PyTorch、DeepSpeed

Distributed Runtime
Ray、NCCL、MPI

Resource Orchestration
Kubernetes、Slurm、Kueue

OS & Driver
Linux、CUDA Driver、RDMA

Hardware
GPU、HBM、NVLink、InfiniBand
```

单机单 GPU：能够运行模型

| 引入知识                  | 工程技术       |
| ------------------------- | -------------- |
| GPU Architecture          | SM、Warp       |
| GPU Memory Hierarchy      | HBM、SRAM      |
| Parallel Computing        | CUDA           |
| Tensor Computation        | PyTorch        |
| Matrix Multiplication     | cuBLAS         |
| Automatic Differentiation | Autograd       |
| Compute / Memory Bound    | Roofline Model |

此时主要是并行计算问题，还没有复杂的跨机器通信



多 GPU 数据并行：单 GPU 训练速度太慢

| 引入知识                 | 工程技术                 |
| ------------------------ | ------------------------ |
| Data Parallelism         | PyTorch DDP              |
| Collective Communication | NCCL                     |
| AllReduce                | Gradient Synchronization |
| Synchronization Barrier  | 同步训练                 |
| Straggler                | 慢 Worker 分析           |
| Communication Overlap    | Gradient Bucketing       |

传统分布式系统中的复制、数据分片和同步机制开始进入 AI 训练



模型并行：模型已经无法放入单张 GPU

| 引入知识                 | 工程技术         |
| ------------------------ | ---------------- |
| Tensor Parallelism       | Megatron-LM      |
| Pipeline Parallelism     | GPipe、PipeDream |
| Parameter Sharding       | FSDP             |
| Optimizer State Sharding | ZeRO             |
| AllGather、ReduceScatter | NCCL             |
| Expert Parallelism       | MoE、DeepEP      |
| Activation Checkpointing | PyTorch          |
| Mixed Precision          | BF16、FP16、FP8  |

这里的核心问题与数据库 Sharding 有一定相似性，但分片对象变成了模型参数、张量、梯度和优化器状态



跨机器训练：单台服务器的 GPU 数量不够

| 引入知识                 | 工程技术                 |
| ------------------------ | ------------------------ |
| GPU Interconnect         | NVLink、NVSwitch         |
| RDMA                     | InfiniBand、RoCE         |
| Zero-copy / DMA          | GPUDirect RDMA           |
| Network Topology         | Fat Tree、Rail-optimized |
| Collective Algorithm     | Ring、Tree               |
| Bandwidth / Latency      | NCCL Benchmark           |
| Data Locality            | Topology-aware Placement |
| Communication Bottleneck | Nsight、Profiling        |

性能瓶颈从单 GPU 算力扩展到了 GPU 之间的数据传输



训练平台化：如何管理几千张 GPU

> 技术演进：Slurm → Borg → Kubernetes → Ray

| 引入知识                   | 工程技术              |
| -------------------------- | --------------------- |
| Distributed Scheduling     | Kubernetes、Slurm     |
| Gang Scheduling            | Volcano               |
| Resource Quota             | Kueue                 |
| Bin Packing                | GPU Scheduler         |
| Priority、Preemption       | 批任务调度            |
| Distributed Task Execution | Ray                   |
| Resource Isolation         | cgroups、Container    |
| GPU Resource Management    | NVIDIA GPU Operator   |
| Control Plane              | Kubernetes API Server |
| Consensus                  | etcd、Raft            |

AI Infra 与传统云原生基础设施在这一阶段正式汇合



训练容错：训练几天后某台机器宕机

| 引入知识               | 工程技术            |
| ---------------------- | ------------------- |
| Distributed Checkpoint | PyTorch DCP         |
| Failure Detection      | Heartbeat           |
| Crash Recovery         | Checkpoint Resume   |
| Elastic Training       | TorchElastic        |
| Distributed Storage    | S3、Lustre、Ceph    |
| Metadata Consistency   | Checkpoint Manifest |
| Straggler Mitigation   | Worker Monitoring   |
| RPO / RTO              | 恢复策略            |

训练 Checkpoint 与传统分布式快照都涉及一致状态的保存和恢复



模型在线服务：训练完成后如何对外提供 API

| 引入知识           | 工程技术                 |
| ------------------ | ------------------------ |
| REST、HTTP、RPC    | FastAPI、gRPC            |
| Streaming Response | SSE                      |
| Model Serving      | vLLM、Triton Server      |
| Load Balancing     | Model Router             |
| Service Discovery  | Kubernetes Service       |
| Model Replication  | 多推理实例               |
| Autoscaling        | KEDA、Ray Serve          |
| Multi-tenancy      | Quota、Admission Control |

这一阶段与传统后端的服务部署高度相似



推理引擎优化：GPU 利用率低，显存不足

| 引入知识             | 工程技术            |
| -------------------- | ------------------- |
| Prefill / Decode     | LLM Runtime         |
| Continuous Batching  | vLLM、Orca          |
| KV Cache             | Transformer Runtime |
| Paging               | PagedAttention      |
| Prefix Caching       | SGLang、vLLM        |
| Chunked Prefill      | Sarathi-Serve       |
| Speculative Decoding | 推理加速            |
| Quantization         | AWQ、GPTQ、FP8      |
| Attention Kernel     | FlashAttention      |

传统操作系统的内存管理、任务调度、缓存思想在 GPU Runtime 中再次出现



分布式推理：单体推理引擎无法同时满足吞吐与延迟

| 入知识                        | 工程技术              |
| ----------------------------- | --------------------- |
| Prefill/Decode Disaggregation | DistServe             |
| Distributed KV Cache          | Mooncake、LMCache     |
| High-speed Data Transfer      | RDMA、NIXL            |
| Cache-aware Routing           | Dynamo                |
| Independent Scaling           | Prefill / Decode Pool |
| Distributed Scheduling        | Ray、Serving Runtime  |
| Load Balancing                | Token-aware Routing   |
| Resource Disaggregation       | GPU Resource Pools    |

分布式缓存、数据局部性、服务解耦、负载均衡等传统技术再次被组合



生产级 AI 平台：优化稳定性、性能与成本

| 引入知识             | 工程技术          |
| -------------------- | ----------------- |
| TTFT、TPOT、ITL      | 推理延迟监控      |
| Throughput、Goodput  | Serving Benchmark |
| GPU Utilization      | DCGM Exporter     |
| GPU Profiling        | Nsight Systems    |
| Metrics、Tracing     | Prometheus、OTel  |
| Admission Control    | Token Budget      |
| Backpressure         | Request Queue     |
| Rate Limiting        | 用户 Token 配额   |
| Fault Tolerance      | Worker Recovery   |
| SLO-aware Scheduling | 延迟约束调度      |
| Capacity Planning    | GPU 容量规划      |
| Cost Optimization    | Cost per Token    |

最终目标不再是让模型能够运行，而是在满足服务质量约束的情况下，最大化 GPU 有效产出



```mermaid
sequenceDiagram
    participant U as 用户
    participant G as LLM Gateway
    participant R as Model Router
    participant S as Scheduler
    participant P as Prefill Worker
    participant K as KV Cache
    participant D as Decode Worker

    U->>G: 提交 Prompt
    Note over G: 鉴权 / 限流 / Token配额
    G->>R: 选择模型与实例
    R->>S: 提交推理请求
    Note over S: Admission Control / Batching
    S->>P: 执行 Prefill
    Note over P: GPU / CUDA / Attention / TP
    P->>K: 写入 KV Cache
    K->>D: 传输 KV Cache
    Note over K,D: RDMA / 网络带宽 / 数据局部性
    loop Autoregressive Decoding
        D->>D: Continuous Batching
        D->>D: 生成 Token
        D-->>G: 返回 Token
        G-->>U: SSE 流式输出
    end
```



| 根本问题     | 电商 Backend               | LLM AI Infra               |
| ------------ | -------------------------- | -------------------------- |
| 单机性能不足 | 应用水平扩容               | 多 GPU、模型副本           |
| 单机容量不足 | 数据库 Sharding            | 模型参数 Sharding          |
| 多机数据同步 | Replication                | Gradient Synchronization   |
| 请求分发     | Nginx                      | Model Router               |
| 热点资源     | Redis Hot Key              | 热门模型、热门 Prefix      |
| 缓存管理     | Redis Cache                | KV Cache                   |
| 内存管理     | OS Virtual Memory          | PagedAttention             |
| 并发执行     | Thread Pool                | Continuous Batching        |
| 任务拆分     | Microservices              | Model Parallelism          |
| 流水线执行   | 数据处理 Pipeline          | Pipeline Parallelism       |
| 网络通信     | gRPC、TCP                  | NCCL、RDMA                 |
| 数据局部性   | Shard-aware Routing        | KV-aware Routing           |
| 资源调度     | Kubernetes                 | GPU Scheduler              |
| 资源碎片     | CPU / Memory Fragmentation | GPU / HBM Fragmentation    |
| 持久化       | WAL、Snapshot              | Training Checkpoint        |
| 故障恢复     | Replica Failover           | Worker Restart、Resume     |
| 元数据协调   | etcd、ZooKeeper            | etcd、集群控制面           |
| 数据存储     | MySQL、S3                  | Dataset、Model、Checkpoint |
| 任务积压     | Kafka Lag                  | Inference Queue            |
| 流量过载     | Rate Limiting              | Admission Control          |
| 服务隔离     | Bulkhead                   | GPU Resource Isolation     |
| 性能优化     | QPS、P99                   | Tokens/s、TTFT、TPOT       |
| 服务质量     | SLO                        | Inference SLO              |
| 成本优化     | Cost per Request           | Cost per Token             |



## 分布式系统基础

**分布式系统（Distributed System）**是由多个独立计算节点组成，通过网络进行通信和协调，共同完成某项任务或提供某种服务的系统。

重要的是三个特征：

**独立执行、网络通信、协同工作。**

- 单机系统中，可以通过共享内存、锁、原子操作来协调不同线程。
- 但是到了分布式系统中，每台机器都有自己的内存、时钟、运行状态，无法直接知道其他机器正在发生什么。

最核心的问题：**如何让多个无法直接共享状态、通信不可靠、可能独立发生故障的节点，正确地协同工作？**

> | 对比维度   | Scale Up (垂直扩展) | Scale Out (**水平扩展**)   |
> | ---------- | ------------------- | -------------------------- |
> |            | 提升单台机器的性能  | 增加机器数量，共同承担任务 |
> | 实现复杂度 | 较低                | 较高                       |
> | 扩展上限   | 受单机硬件限制      | 通常更高                   |
> | 通信开销   | 较低                | 存在网络开销               |
> | 故障影响   | 容易形成单点故障    | 可通过冗余降低             |
> | 数据一致性 | 相对简单            | 相对复杂                   |
> | 成本       | 高端硬件可能昂贵    | 可使用多台普通机器         |

**五个核心目标：**

| 目标            | 含义     | 工程技术                               |
| --------------- | -------- | -------------------------------------- |
| Scalability     | 可扩展性 | Sharding、Load Balancing               |
| Availability    | 可用性   | Replication、Failover                  |
| Performance     | 性能     | Parallel Computing、Cache              |
| Capacity        | 资源容量 | Distributed Storage、Model Parallelism |
| Fault Tolerance | 容错能力 | Consensus、Checkpoint                  |

- **基本权衡：用通信和协调的复杂度，换取更大的资源规模、性能与可靠性潜力。**

**本质困难：Partial Failure (局部故障)**：系统中的一部分组件发生故障，而其他组件仍然正常运行。

> 五种不同的真实状态，在调用者眼中可能完全一样。就是分布式系统中的**不确定性（Uncertainty）**。

> **Timeout 不等于 Failure**：
>
> - 请求超时，不代表请求没有执行。
> - 节点没有响应，不代表节点已经宕机。
> - 没有收到成功确认，不代表操作没有成功。
> - 发送消息成功，不代表对方已经完成业务处理。
>
> 因此 需要 Failure Detector、Heartbeat、Lease、Consensus 等机制。

**Timeout（超时）**：不能无限等待，等待本身会占用系统资源，包括线程、连接、内存、请求队列等。

下游服务变慢，可能逐渐耗尽上游资源，最终导致整个调用链崩溃，即 Cascading Failure（级联故障）。

**Retry（重试）**：网络可能发生临时故障，那么请求失败之后，可以尝试重新发送。但会引入两个问题：

1. 重复执行同一个业务操作。
2. 放大系统负载，产生 Retry Storm（重试风暴）。

> 通常需要限制重试次数、设置端到端 Deadline，并采用 Exponential Backoff（指数退避：每次失败后等待更长时间再重试）、Jitter（随机抖动：在退避时间中引入随机性，避免大量客户端在同一时间重新发送）和 Retry Budget（重试预算）。

**Idempotency（幂等性）**：对同一个逻辑操作执行一次和**执行多次**，产生的**预期业务效果相同**。

```sql
-- 非幂等：执行两次会扣款两次
UPDATE account
SET balance = balance - 100
WHERE id = 1;
-- 在无其他并发修改的简单场景下是幂等的
UPDATE account
SET status = 'FROZEN'
WHERE id = 1;
```

| 基础问题          | Backend 应用   | AI Infra 应用        |
| ----------------- | -------------- | -------------------- |
| 单机资源不足      | 数据库分库分表 | Tensor Parallelism   |
| 局部故障          | 微服务实例宕机 | GPU Worker 故障      |
| Timeout           | RPC 请求超时   | 推理请求超时         |
| Retry             | 支付请求重试   | 训练任务重新执行     |
| Idempotency       | 防止重复扣款   | 防止重复提交逻辑任务 |
| Retry Storm       | 微服务级联故障 | 大量任务重复调度     |
| Failure Detection | 服务健康检查   | Worker Heartbeat     |
| Fault Recovery    | 主从切换       | Checkpoint & Resume  |



**Network Partition（网络分区）**：由于网络故障，分布式系统中的部分节点之间**无法正常通信**，即使这些节点本身仍然正常运行。

- 常见原因包括交换机故障、路由异常、防火墙配置错误、跨机房网络中断、严重拥塞等。

> 有一个主从复制数据库：
>
> - Node A：Leader，负责处理写入。
> - Node B：Follower，负责复制数据。
>
> 突然，A 和 B 之间的网络断开。B 无法收到 A 的心跳，于是认为 A 已经宕机，并将自己提升为 Leader。
>
> 但实际上，A 仍然正常运行。此时系统出现了两个 Leader，这就是 **Split Brain（脑裂）**。
>
> - 每台机器都只能根据自己的局部信息做决策：**Local correctness（局部正确）不代表 Global correctness（全局正确）**
>
> > 可以引入 Majority Quorum（多数派法定人数）。

| 系统       | 网络分区可能造成的问题          |
| ---------- | ------------------------------- |
| Redis      | 主从切换期间产生双主、数据丢失  |
| etcd       | 少数派无法提交新的写入          |
| Kafka      | 副本同步异常、Leader 切换       |
| Kubernetes | Node 状态异常、任务重复调度风险 |
| 分布式训练 | NCCL 通信阻塞、训练任务中断     |
| 分布式推理 | Worker 失联、请求执行状态未知   |

**分布式系统中的时间问题**：在分布式系统中，每台机器都有自己的物理时钟。不存在一个天然准确、所有节点都能直接访问的全局时钟。

| 概念        | 中文     | 本质                                 |
| ----------- | -------- | ------------------------------------ |
| Clock Drift | 时钟漂移 | 时钟运行速率存在偏差                 |
| Clock Skew  | 时钟偏差 | 同一真实时刻，不同时钟的读数存在差异 |

- 时钟漂移通常使用 ppm（parts per million，百万分之一）衡量。

- 在没有额外时钟误差保证的情况下，不能简单地通过比较不同机器的 Timestamp 来确定事件的真实先后关系。

**同步物理时钟：**

| 技术      | 全称                       | 典型应用                 |
| --------- | -------------------------- | ------------------------ |
| NTP       | Network Time Protocol      | 普通服务器时间同步       |
| PTP       | Precision Time Protocol    | 金融交易、高精度数据中心 |
| GPS Clock | GPS 授时时钟               | 高精度时间基准           |
| TrueTime  | 带有不确定性区间的时间 API | Google Spanner           |

- NTP 可以减少机器之间的时钟偏差，但**不能保证所有**机器的**时间完全一致**。
- TrueTime 则采用了思想：**不假装时间是绝对准确的，而是显式暴露时间的不确定性。**

操作系统通常提供两种不同用途的时钟：

| 对比                 | Wall Clock       | Monotonic Clock    |
| -------------------- | ---------------- | ------------------ |
| 中文                 | 墙上时钟         | 单调时钟           |
| 用途                 | 获取当前日期时间 | 测量经过的时间     |
| 是否可能回拨         | 是               | **不会向后跳变**   |
| 是否对应现实日期     | 是               | 否                 |
| 是否适合计算耗时     | 不推荐           | 适合               |
| 是否适合记录日志时间 | 是               | 否                 |
| Python               | `time.time()`    | `time.monotonic()` |
| Linux                | `CLOCK_REALTIME` | `CLOCK_MONOTONIC`  |

> 以下场景应该优先使用单调时钟测量本地经过时间：
>
> - RPC Timeout、Retry Deadline。
> - Benchmark、Latency、TTFT、TPOT。
> - 本地定时器、心跳间隔。
> - 本地限流器的时间间隔计算。
> - 本地缓存过期时间间隔。

- 不同机器的 Monotonic Clock 读数通常不能直接比较

**Happens-before（先发生关系）**：
