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

Start writing here.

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



> ## **网络、操作系统与并发计算**
>
> **时代背景：如何让计算机之间建立通信，以及让多个任务共享计算资源。**
>
> | 年份  | 理论 / 技术里程碑            | 工业应用及工程产物     |
> | ----- | ---------------------------- | ---------------------- |
> | 1960s | Packet Switching（分组交换） | ARPANET、互联网基础    |
> | 1965  | Semaphore（信号量）          | 操作系统并发控制       |
> | 1967  | Amdahl's Law                 | 并行计算性能分析       |
> | 1969  | ARPANET                      | 早期计算机网络         |
> | 1969  | Unix                         | 现代操作系统基础       |
> | 1970  | Relational Model（关系模型） | IBM System R、Oracle   |
> | 1972  | B+ Tree 相关早期研究         | 数据库、文件系统索引   |
> | 1973  | Ethernet                     | 局域网、数据中心网络   |
> | 1974  | TCP 早期设计                 | 互联网通信             |
> | 1974  | Monitor（管程）              | Java Monitor、并发编程 |
> | 1976  | Two-Phase Locking（2PL）     | 数据库事务并发控制     |
> | 1976  | System R                     | IBM 关系型数据库研究   |
> | 1970s | Two-Phase Commit（2PC）      | 分布式数据库事务       |
> | 1977  | RAID 相关早期思想            | 后续磁盘冗余存储体系   |
>
> 这一阶段产生的技术，主要构成今天分布式系统的底层基础：OS、Network、Concurrency、Database。

> ## **分布式系统理论奠基**
>
> **时代背景：计算机已经能够互联，但如何保证多台机器协作的正确性？**
>
> | 年份 | 理论 / 算法 / 协议         | 后续工程应用                 |
> | ---- | -------------------------- | ---------------------------- |
> | 1978 | Lamport Clock              | 分布式事件排序               |
> | 1978 | Happens-before             | 因果关系、并发分析           |
> | 1978 | State Machine Replication  | Paxos、Raft 复制状态机       |
> | 1978 | CSP                        | Go Channel、并发模型         |
> | 1979 | Sequential Consistency     | 多处理器、分布式共享内存     |
> | 1979 | Weighted Voting / Quorum   | Dynamo、Cassandra            |
> | 1981 | Three-Phase Commit（3PC）  | 分布式事务研究               |
> | 1981 | TCP/IP 标准化              | 互联网、RPC                  |
> | 1981 | MVCC 经典研究              | PostgreSQL、MySQL、Oracle    |
> | 1982 | Byzantine Generals Problem | BFT、区块链                  |
> | 1983 | DNS                        | 域名解析、服务发现           |
> | 1983 | ACID 术语                  | 事务型数据库                 |
> | 1984 | RPC 经典论文               | ONC RPC、Thrift、gRPC        |
> | 1984 | NFS                        | Sun 分布式文件系统           |
> | 1985 | FLP Impossibility          | 分布式共识理论边界           |
> | 1985 | Chandy-Lamport Snapshot    | Flink Checkpoint、分布式快照 |
> | 1987 | Saga                       | 微服务长事务                 |
> | 1987 | Epidemic Algorithm         | Gossip、反熵同步             |
> | 1988 | Vector Clock               | Dynamo、Riak                 |
> | 1988 | Viewstamped Replication    | 容错复制、共识协议           |
> | 1988 | Partial Synchrony          | 共识协议的活性分析           |
> | 1988 | RAID 经典论文              | 企业级存储系统               |
> | 1989 | Lease                      | 分布式锁、缓存一致性         |
>
> 这个阶段非常重要。今天面试中的很多分布式核心问题，实际上在互联网大规模商业化之前就已经被提出。

> ## **分布式算法成熟与互联网商业化**
>
> **时代背景：互联网开始商业化，企业需要高可用数据库、远程服务、负载均衡和分布式存储。**
>
> | 年份 | 理论 / 技术                      | 工业应用及工程产物           |
> | ---- | -------------------------------- | ---------------------------- |
> | 1990 | Linearizability                  | 强一致性 KV、分布式锁        |
> | 1990 | State Machine Replication 系统化 | 高可用服务                   |
> | 1990 | Paxos 早期论文提交               | 后来的 Chubby、Spanner       |
> | 1991 | World Wide Web                   | Web 服务架构                 |
> | 1992 | ARIES / WAL 恢复机制             | 事务型数据库                 |
> | 1993 | CORBA 早期标准                   | 分布式对象调用               |
> | 1994 | MPI 1.0                          | HPC、分布式并行计算          |
> | 1995 | MySQL                            | Web 应用数据库               |
> | 1995 | Java                             | 企业级后端                   |
> | 1996 | LSM Tree                         | LevelDB、RocksDB、HBase      |
> | 1996 | Java RMI                         | Java 分布式服务              |
> | 1996 | HTTP/1.0                         | Web 服务                     |
> | 1997 | Consistent Hashing               | CDN、分布式缓存、KV Store    |
> | 1997 | HTTP/1.1                         | Web 长连接                   |
> | 1997 | Java RMI / EJB 相关企业生态      | 分布式企业应用               |
> | 1998 | Paxos 正式发表                   | Google、Microsoft 等后续应用 |
> | 1998 | Akamai 成立                      | 商业 CDN                     |
> | 1999 | PBFT                             | 拜占庭容错系统               |
> | 1999 | TCC 相关早期事务研究             | 后续金融分布式事务           |
>
> Paxos 的历史尤其值得注意：1990 年提交论文，1998 年正式发表，2000 年代才随着大规模互联网基础设施的发展进入更广泛的工业实践

> ## **互联网大规模分布式系统爆发**
>
> **时代背景：Google、Amazon、Facebook 等企业面对海量数据和用户，传统单机数据库与服务器架构无法满足需求。**
>
> 这是现代分布式系统最重要的十年之一。
>
> | 年份      | 理论 / 系统                              | 企业或组织           | 后续工程产物         |
> | --------- | ---------------------------------------- | -------------------- | -------------------- |
> | 2000      | CAP 猜想                                 | UC Berkeley          | 分布式数据库选型     |
> | 2000      | REST                                     | Roy Fielding         | RESTful API          |
> | 2000      | Nginx 开始研发（约 2002 年进入开发阶段） | Igor Sysoev          | 反向代理、负载均衡   |
> | 2001      | Paxos Made Simple                        | Microsoft Research   | 共识算法工程化       |
> | 2002      | CAP 定理证明                             | MIT                  | 一致性与可用性分析   |
> | 2002      | DHT 相关研究                             | 学术界               | P2P、分布式路由      |
> | 2003      | GFS                                      | Google               | HDFS                 |
> | 2003      | Memcached                                | LiveJournal          | 分布式缓存           |
> | 2003      | Slurm                                    | HPC 社区             | 集群任务调度         |
> | 2004      | MapReduce                                | Google               | Hadoop、Spark        |
> | 2004      | Nginx 公开发布                           | Nginx                | Web Gateway          |
> | 2004—2008 | Borg 早期生产实践                        | Google               | Kubernetes           |
> | 2005      | Git                                      | Linux 社区           | 分布式版本控制       |
> | 2005      | Thrift 开始研发                          | Facebook             | 跨语言 RPC           |
> | 2006      | Bigtable                                 | Google               | HBase、Cassandra     |
> | 2006      | Chubby                                   | Google               | ZooKeeper 等协调服务 |
> | 2006      | Hadoop                                   | Yahoo / Apache       | 大数据生态           |
> | 2006      | S3                                       | Amazon               | 云对象存储           |
> | 2006      | EC2                                      | Amazon               | 云计算基础设施       |
> | 2006      | Ceph 论文                                | UCSC                 | 分布式存储           |
> | 2006      | CUDA                                     | NVIDIA               | GPU 通用计算         |
> | 2007      | Dynamo                                   | Amazon               | Cassandra、Riak      |
> | 2007      | RabbitMQ                                 | Rabbit Technologies  | 消息队列             |
> | 2007      | Thrift 开源                              | Facebook             | RPC 框架             |
> | 2007      | Linux cgroups 进入主线                   | Google 等            | 容器资源隔离         |
> | 2008      | Cassandra 开源                           | Facebook             | 分布式 NoSQL         |
> | 2008      | HBase                                    | Apache               | 分布式列族数据库     |
> | 2008      | ZooKeeper 开源                           | Yahoo                | 分布式协调           |
> | 2008      | LXC                                      | Linux 社区           | Linux 容器           |
> | 2009      | Redis                                    | Salvatore Sanfilippo | 缓存、KV、消息       |
> | 2009      | Spark 早期研发                           | UC Berkeley          | 分布式计算引擎       |
> | 2009      | Bitcoin 网络上线                         | Bitcoin 社区         | 去中心化账本         |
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

> ## **分布式基础设施开源化**
>
> **时代背景：大型互联网公司的内部基础设施逐渐转化为通用开源组件，中小企业也开始具备构建大规模分布式系统的能力。**
>
> | 年份 | 理论 / 技术 / 系统        | 企业或组织       | 应用方向           |
> | ---- | ------------------------- | ---------------- | ------------------ |
> | 2010 | ZooKeeper 论文            | Yahoo            | 分布式协调         |
> | 2010 | Dapper                    | Google           | 分布式链路追踪     |
> | 2010 | Spark 早期论文            | UC Berkeley      | 内存计算           |
> | 2010 | Percolator                | Google           | 分布式事务         |
> | 2010 | CRDT 早期系统化研究       | 学术界           | 无冲突数据复制     |
> | 2010 | OpenStack                 | NASA / Rackspace | 私有云             |
> | 2010 | Dubbo 早期实践            | Alibaba          | RPC、服务治理      |
> | 2011 | Kafka 开源                | LinkedIn         | 分布式消息日志     |
> | 2011 | LevelDB                   | Google           | LSM 存储引擎       |
> | 2011 | Mesos                     | UC Berkeley      | 集群资源调度       |
> | 2011 | Storm 开源                | Twitter 生态     | 实时流处理         |
> | 2011 | Elasticsearch 早期发展    | Elastic          | 分布式搜索         |
> | 2011 | Dubbo 开源                | Alibaba          | 微服务治理         |
> | 2012 | Spanner                   | Google           | 全球分布式数据库   |
> | 2012 | TrueTime                  | Google           | 全局时间与事务     |
> | 2012 | PACELC                    | Daniel Abadi     | 一致性、延迟权衡   |
> | 2012 | RDD 论文                  | UC Berkeley      | Spark 容错计算     |
> | 2012 | Hystrix 开源              | Netflix          | 熔断、服务隔离     |
> | 2012 | Eureka 开源               | Netflix          | 服务注册发现       |
> | 2012 | DistBelief                | Google           | 分布式深度学习     |
> | 2012 | DynamoDB 上线             | AWS              | 托管 NoSQL         |
> | 2013 | Docker                    | dotCloud         | 容器化部署         |
> | 2013 | etcd                      | CoreOS           | 分布式元数据       |
> | 2013 | RocksDB                   | Facebook         | 高性能存储引擎     |
> | 2013 | Jepsen                    | Kyle Kingsbury   | 分布式正确性测试   |
> | 2013 | The Tail at Scale         | Google           | 尾延迟优化         |
> | 2013 | Omega                     | Google           | 集群调度           |
> | 2014 | Raft 论文                 | Stanford         | etcd、Consul、TiKV |
> | 2014 | Kubernetes 开源           | Google           | 容器编排           |
> | 2014 | Consul                    | HashiCorp        | 服务发现、协调     |
> | 2014 | Flink 进入 Apache         | Apache           | 有状态流处理       |
> | 2014 | Parameter Server 经典论文 | 学术界与工业界   | 分布式机器学习     |
> | 2014 | AWS Lambda                | Amazon           | Serverless         |
> | 2014 | Aurora 发布               | AWS              | 云原生关系数据库   |

> ## **云原生、微服务与分布式数据库**
>
> **时代背景：分布式系统不再只是某个数据库或中间件，而是逐渐成为企业整个软件基础设施的运行方式。**
>
> | 年份 | 技术 / 系统                            | 企业或组织            | 应用方向             |
> | ---- | -------------------------------------- | --------------------- | -------------------- |
> | 2015 | Kubernetes 1.0                         | Google / CNCF         | 容器编排             |
> | 2015 | Borg 论文                              | Google                | 大规模集群管理       |
> | 2015 | gRPC                                   | Google                | 高性能 RPC           |
> | 2015 | HTTP/2                                 | IETF                  | 多路复用通信         |
> | 2015 | Prometheus 公开发布                    | SoundCloud            | 指标监控             |
> | 2015 | TensorFlow                             | Google                | 分布式机器学习       |
> | 2015 | NCCL 早期发布                          | NVIDIA                | GPU 集合通信         |
> | 2015 | NVLink 技术公布后进入产品化阶段        | NVIDIA                | GPU 高速互联         |
> | 2015 | TiDB 早期研发                          | PingCAP               | 分布式 SQL           |
> | 2015 | The Dataflow Model                     | Google                | 流批统一             |
> | 2016 | Google SRE Book                        | Google                | SLO、Error Budget    |
> | 2016 | Envoy                                  | Lyft                  | 服务代理             |
> | 2016 | Linkerd                                | Buoyant               | Service Mesh         |
> | 2016 | Jaeger                                 | Uber                  | 分布式追踪           |
> | 2016 | Apache Beam                            | Google / Apache       | 数据处理统一模型     |
> | 2016 | CockroachDB Beta                       | Cockroach Labs        | 分布式 SQL           |
> | 2016 | TiKV                                   | PingCAP               | 分布式事务 KV        |
> | 2016 | TensorFlow Serving                     | Google                | 模型服务             |
> | 2017 | Istio                                  | Google / IBM / Lyft   | Service Mesh         |
> | 2017 | CockroachDB 1.0                        | Cockroach Labs        | 分布式数据库         |
> | 2017 | TiDB 1.0                               | PingCAP               | 分布式数据库         |
> | 2017 | Kafka Transactions                     | Apache                | 事务消息             |
> | 2017 | Transformer                            | Google                | 大模型计算基础       |
> | 2017 | Horovod                                | Uber                  | 分布式训练           |
> | 2017 | Aurora 经典论文                        | AWS                   | 存算分离数据库       |
> | 2017 | FoundationDB 被 Apple 开源前的内部发展 | Apple                 | 分布式事务数据库     |
> | 2018 | FoundationDB 开源                      | Apple                 | 有序事务 KV          |
> | 2018 | Ray 论文                               | UC Berkeley           | 分布式任务执行       |
> | 2018 | GPipe                                  | Google                | Pipeline Parallelism |
> | 2018 | PyTorch 1.0                            | Facebook              | 深度学习框架         |
> | 2018 | Nacos                                  | Alibaba               | 服务发现、配置管理   |
> | 2018 | Kubernetes GPU Device Plugin 进入 Beta | Kubernetes            | GPU 资源管理         |
> | 2019 | OpenTelemetry                          | CNCF                  | 统一可观测性         |
> | 2019 | Seata                                  | Alibaba 生态          | 分布式事务           |
> | 2019 | Megatron-LM                            | NVIDIA                | Tensor Parallelism   |
> | 2019 | PipeDream                              | Microsoft Research 等 | 流水线并行训练       |
> | 2019 | Delta Lake 开源                        | Databricks            | 湖仓存储             |
> | 2019 | ZeRO 预印本                            | Microsoft             | 模型状态分片         |

> ## **云基础设施与 AI Infra 融合**
>
> **时代背景：传统分布式系统主要处理请求、数据和 CPU 资源，现在开始大规模处理 GPU、模型参数、梯度和张量。**
>
> | 年份 | 技术 / 系统                   | 企业或组织                   | 应用方向                   |
> | ---- | ----------------------------- | ---------------------------- | -------------------------- |
> | 2020 | ZeRO 正式发表                 | Microsoft                    | 分布式训练内存优化         |
> | 2020 | DeepSpeed                     | Microsoft                    | 大模型训练                 |
> | 2020 | PyTorch DDP 论文              | Facebook                     | 梯度同步                   |
> | 2020 | GShard                        | Google                       | MoE、自动分片              |
> | 2020 | Ray Serve                     | Anyscale / Ray               | 分布式模型服务             |
> | 2020 | eBPF 云原生生态发展           | Cilium 等                    | 网络、安全、观测           |
> | 2020 | Apache Iceberg 生态发展       | Netflix / Apache             | 湖仓数据管理               |
> | 2021 | QUIC 标准化                   | IETF                         | 低延迟网络通信             |
> | 2021 | Switch Transformer            | Google                       | Expert Parallelism         |
> | 2021 | Megatron 大规模训练研究       | NVIDIA                       | DP + TP + PP               |
> | 2021 | ZeRO-Infinity                 | Microsoft                    | CPU/NVMe Offload           |
> | 2021 | KRaft 早期版本                | Kafka                        | 去 ZooKeeper 化            |
> | 2021 | Lakehouse 论文                | Databricks 等                | 数据湖与数仓融合           |
> | 2022 | HTTP/3                        | IETF                         | QUIC 上的 HTTP             |
> | 2022 | PyTorch FSDP                  | Meta                         | 参数、梯度、优化器分片     |
> | 2022 | PaLM / Pathways               | Google                       | 大规模分布式训练           |
> | 2022 | Orca                          | Seoul National University 等 | Iteration-level Scheduling |
> | 2022 | FlashAttention                | Stanford 等                  | GPU 内存访问优化           |
> | 2022 | Speculative Decoding 早期研究 | Google 等                    | 推理加速                   |
> | 2022 | Kueue 早期发展                | Kubernetes 社区              | AI/HPC 批任务调度          |
> | 2022 | ChatGPT 上线                  | OpenAI                       | 大规模在线 LLM Serving     |

> ## **大模型分布式基础设施**
>
> **时代背景：模型本身成为超大规模分布式计算任务，GPU 显存、网络带宽、调度效率和推理成本成为核心瓶颈。**
>
> | 年份    | 技术 / 系统                        | 企业或组织            | 应用方向                      |
> | ------- | ---------------------------------- | --------------------- | ----------------------------- |
> | 2023    | PagedAttention                     | UC Berkeley 等        | KV Cache 内存管理             |
> | 2023    | vLLM                               | UC Berkeley           | 高吞吐 LLM Serving            |
> | 2023    | TensorRT-LLM                       | NVIDIA                | GPU 推理优化                  |
> | 2023    | FlashAttention-2                   | 学术界                | Attention Kernel 优化         |
> | 2023    | SGLang 早期研究                    | 学术界                | LLM 程序与推理运行时          |
> | 2023    | Sarathi 早期研究                   | Microsoft Research 等 | Chunked Prefill               |
> | 2023    | AlpaServe                          | UC Berkeley 等        | 模型并行服务                  |
> | 2023    | Splitwise                          | Microsoft Research 等 | Prefill/Decode 分离           |
> | 2024    | DistServe                          | 学术界                | Prefill/Decode 分离           |
> | 2024    | SGLang 论文                        | 学术界                | RadixAttention、前缀缓存      |
> | 2024    | Sarathi-Serve                      | Microsoft Research 等 | 推理调度                      |
> | 2024    | FlashAttention-3                   | 学术界                | Hopper GPU 优化               |
> | 2024    | Mooncake                           | Moonshot AI 等        | KV Cache 中心化架构           |
> | 2024    | NVIDIA Dynamo 前身相关推理架构研究 | 工业界                | 分布式推理                    |
> | 2025    | NVIDIA Dynamo                      | NVIDIA                | 分布式推理运行时              |
> | 2025    | DeepEP                             | DeepSeek              | MoE 专家并行通信              |
> | 2025    | DeepGEMM                           | DeepSeek              | 高性能低精度计算              |
> | 2025    | LMCache 相关研究与生态发展         | 开源社区              | 跨请求、跨实例 KV Cache       |
> | 2025 起 | 分布式推理与异构调度持续演进       | 工业界                | GPU 利用率、Goodput、推理成本 |
>
> 这一阶段可以看作传统分布式技术在 AI 工作负载上的重新组合





```
L1 · 计算机科学基础

Operating System


Concurrency


Memory & I/O


Computer Network


Database Fundamentals






L2 · 分布式理论

Time & Ordering


Failure Model


Consistency


Consensus


CAP / FLP


Distributed Transaction






L3 · 分布式核心机制

Replication


Partitioning


Coordination


Communication


Scheduling


Fault Tolerance






L4 · 分布式工程组件

Distributed Cache


Message Queue


Distributed Database


Distributed Storage


RPC / Gateway


Stream Processing






L5 · 云原生基础设施

Container


Kubernetes


Microservices


Service Mesh


Observability


Cloud Computing





L6 · Backend Infra
High Concurrency

High Availability

Data Infrastructure

Service Platform

Distributed SQL

System Design



L6 · AI Infra
GPU & CUDA

NCCL / RDMA

Distributed Training

Distributed Inference

GPU Scheduling

AI Platform





L7 · Large-scale System Design
Scalability · Reliability · Performance · Cost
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

 



## **分布式共识与一致性**









## 分布式事务











## 分布式存储







## **分布式消息与数据计算**







## **分布式通信与网络**







## **分布式协调与服务治理**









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



## 分布式训练-LLM













## 分布式推理-LLM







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



```
Backend
电商交易系统

微服务架构

Redis / Kafka

MySQL / TiDB

Flink / Elasticsearch



AI Infra
LLM 训练推理平台

Distributed Serving

vLLM / SGLang

PyTorch / DeepSpeed

CUDA / NCCL





共同工程基础设施
Kubernetes


Docker


etcd


RPC


Object Storage


Observability


Load Balancing


Resource Scheduling





分布式核心理论
Consistency


Consensus


Replication


Partitioning


Fault Tolerance


Coordination


Scheduling


Communication





计算机科学基础
OS · Network · Concurrency · Memory · I/O · Hardware
```

