---
title: "缓存&Redis"
description: ''
date: "2026-12-05"
updatedDate: "2026-12-05"
language: zh-CN
tags:
  - 缓存 Cache
  - 面试八股
  - 系统设计
  - Redis
categories:
  - 缓存 Cache
  - 面试八股
  - 系统设计
comments: false
---

# 缓存 & Redis

> 目录
>
> | 章节     | 学习内容                   | 重要程度 |
> | -------- | -------------------------- | -------- |
> | 第一章   | 缓存基础与局部性原理       | ★★★★★    |
> | 第二章   | 缓存读写策略               | ★★★★★    |
> | 第三章   | Redis 基础与命令           | ★★★★★    |
> | 第四章   | Redis 数据类型与应用场景   | ★★★★★    |
> | 第五章   | Redis 底层数据结构         | ★★★★★    |
> | 第六章   | Redis 线程模型与高性能原理 | ★★★★★    |
> | 第七章   | 过期删除与内存淘汰机制     | ★★★★★    |
> | 第八章   | 缓存穿透、击穿、雪崩       | ★★★★★    |
> | 第九章   | 缓存与数据库一致性         | ★★★★★    |
> | 第十章   | RDB、AOF 持久化机制        | ★★★★★    |
> | 第十一章 | 主从复制                   | ★★★★     |
> | 第十二章 | Sentinel 哨兵机制          | ★★★★     |
> | 第十三章 | Redis Cluster 集群         | ★★★★     |
> | 第十四章 | 事务、Lua、Pipeline        | ★★★★     |
> | 第十五章 | 分布式锁与 Redlock         | ★★★★★    |
> | 第十六章 | 热 Key、大 Key 与性能优化  | ★★★★     |
> | 第十七章 | 多级缓存与本地缓存         | ★★★★     |
> | 第十八章 | Redis 实战与系统设计       |          |

## Cache 概念

缓存（Cache）是一种将数据副本或计算结果存放在访问速度更快的存储介质中，从而减少重复访问或重复计算的技术。

本质是：**利用额外的存储空间和一定的维护成本，换取更低的访问延迟和更高的系统吞吐量。**

不同存储介质的典型访问延迟数量级：

| 存储介质     | 典型访问延迟  |
| ------------ | ------------- |
| L1 Cache     | 约 1 ns       |
| L2 Cache     | 数 ns         |
| L3 Cache     | 数十 ns       |
| **RAM 内存** | 约 100 ns     |
| SSD          | 数十至数百 μs |
| HDD          | 数 ms         |

- Redis 的数据主要**存储在内存**中，而传统关系型数据库需要维护磁盘上的持久化数据

缓存能够有效工作的理论基础之一就是**局部性原理（Principle of Locality）**：

- **时间局部性（Temporal Locality）**

  如果一个数据刚刚被访问，那么它在不久的将来可能再次被访问。（把最近访问的数据放入缓存 - 热门商品被大量用户反复查询）

- **空间局部性（Spatial Locality）**

  如果一个数据被访问，那么与它在存储空间中相邻的数据也可能很快被访问。

  > Redis 这样的业务缓存，时间局部性和业务热点通常更加重要。Redis 不会像 CPU Cache 一样自动加载相邻的 Key。

| 概念       | 英文              | 含义                       |
| ---------- | ----------------- | -------------------------- |
| 缓存命中   | **Cache Hit**     | 请求的数据存在于缓存中     |
| 缓存未命中 | Cache Miss        | 请求的数据不存在于缓存中   |
| 缓存命中率 | **Hit Rate**      | 命中次数占总查询次数的比例 |
| 缓存回填   | Cache Population  | 将查询得到的数据写入缓存   |
| 缓存失效   | Invalidation      | 使缓存中的数据不再有效     |
| 缓存淘汰   | **Eviction**      | 根据策略移除缓存数据       |
| 缓存过期   | **Expiration**    | 数据超过有效时间           |
| 缓存预热   | Cache **Warm-up** | 提前将数据加载到缓存       |
| 热点数据   | **Hot Data**      | 被频繁访问的数据           |
| 冷数据     | Cold Data         | 很少被访问的数据           |
| 生存时间   | **TTL**           | **缓存数据的有效时长**     |

缓存不是 Redis 独有的技术，它存在于整个计算机系统中：

- 客户端 ：浏览器缓存, 客户端缓存 
- CDN ：图片, 视频, 静态资源缓存
- 应用服务器 ：本地缓存: Caffeine, Map 
- 分布式缓存 ：Redis, Memcached
- 数据库 ：MySQL Buffer Pool

> 重点是本地缓存和分布式缓存

**本地缓存（Local Cache）**：将数据存储在应用程序自身的进程内存中。 例如使用 Java 的 HashMap、Go 的 Map 实现简单的本地缓存.

> 例如：国家代码、商品分类、错误码映射、静态配置、访问频繁但很少变化的数据。
>
> 这种数据没有必要每次都通过网络查询 Redis。
>
> 其特点是数据量小、修改频率低、对访问延迟敏感，并且可以接受每个实例保存一份副本。

优点是没有额外的网络通信开销，访问速度非常快，实现相对简单。

缺点是容量受进程内存限制，多实例之间不能直接共享数据，进程重启后普通内存缓存会丢失。

**分布式缓存（Distributed Cache）**：将缓存独立部署为一个服务，使多个应用实例可以共享缓存数据。

> 例如：用户登录 Session、商品详情、全局排行榜、分布式限流计数器。

> Redis 是最典型的实现之一。

- 两者都可以使用内存，区别在于内存属于哪个进程，以及访问方式。
- Redis 可以和后端应用部署在同一台机器上，但它们仍然是不同的进程。
- 单实例 Redis 也可以为多个分布式应用实例提供共享缓存服务。Redis Cluster 则进一步解决数据分片、容量扩展等问题。
- Redis 与数据库之间仍然存在一致性问题，Redis 主从节点之间也可能存在复制延迟。
- 分布式缓存 与 本地缓存 两者解决的问题不同，需要根据业务需求选择。

```sh
# 多级缓存（Multi-level Cache） 架构 —— 高并发系统
请求
  ▼
本地缓存（L1）
  │ 未命中
  ▼
Redis 缓存（L2）
  │ 未命中
  ▼
MySQL 数据库
```

**Redis（Remote Dictionary Server）**是一种主要基于内存的键值数据存储系统。

它不仅可以作为缓存，也可以作为数据库以及多种后端基础设施的实现组件。

> **缓存是一种技术思想，而 Redis 是能够实现这种思想的工具之一。**

| 数据类型    | 典型应用场景       |
| ----------- | ------------------ |
| String      | 普通缓存、计数器   |
| Hash        | 用户信息、商品属性 |
| List        | 简单消息队列       |
| Set         | 去重、共同好友     |
| Sorted Set  | 排行榜、延迟任务   |
| Bitmap      | 用户签到           |
| HyperLogLog | UV 统计            |
| GEO         | 地理位置查询       |
| Stream      | 消息队列、事件流   |

一般而言，适合缓存的数据具有以下特征：

- 读多写少。
- 存在重复访问。
- 原始查询或计算成本较高。
- 可以接受一定程度的数据延迟，或者具备可靠的一致性保障机制。

> 比如：热门商品详情 、新闻文章 、系统配置信息 、用户基本信息 、耗时的计算结果

引入缓存的代价：

| 问题         | 产生原因                       |
| ------------ | ------------------------------ |
| 数据一致性   | 同一份业务数据存在多个副本     |
| 缓存穿透     | 请求持续查询不存在的数据       |
| 缓存击穿     | 热点缓存失效，大量请求同时查库 |
| 缓存雪崩     | 大量缓存失效或缓存服务不可用   |
| 内存容量限制 | 内存空间有限                   |
| 系统可用性   | 增加了新的服务依赖             |
| 系统复杂性   | 需要维护过期、淘汰、同步等机制 |
| 热 Key 问题  | 大量请求集中访问某个 Key       |

## 缓存读写策略（Cache Patterns）

| 策略              | 中文名称 | 核心思想                   |
| ----------------- | -------- | -------------------------- |
| **Cache Aside** ⭐ | 旁路缓存 | 应用负责管理缓存与数据库   |
| Read Through      | 读穿透   | 缓存层负责读取数据库       |
| Write Through     | 写穿透   | 缓存层同步写入数据库       |
| Write Back        | 异步回写 | 先写缓存，再异步写入数据库 |

- Read Through 主要描述读操作，Write Through 和 Write Back 主要描述写操作，因此它们可以组合使用.

### **Cache Aside（旁路缓存）**：

缓存和数据库彼此独立，不需要知道对方的存在。由应用程序直接管理缓存和数据库。

```mermaid
flowchart TD
    A[读取请求] --> B[查询 Redis]
    B --> C{缓存命中?}
    C -->|是| D[返回缓存数据]
    C -->|否| E[查询 MySQL]
    E --> F[回填 Redis]
    F --> G[返回数据]
```

-  Lazy Loading（懒加载）：**数据只有在被访问时，才需要被加载到缓存中。**

  > Cache Aside 也可以配合**缓存预热**使用

Cache Aside 的经典写操作流程是：

1. 更新数据库。
2. 删除对应的缓存。

- 删除缓存，而不是直接更新缓存。之后，当新的读请求到达时，由读请求负责重新建立缓存

- **避免无意义的缓存更新**：只有真正发生读请求时，才需要重新构建缓存
- **缓存的数据可能不是数据库中的原始数据**：之后有读请求时，再重新构建完整数据
- **减少并发写操作导致的数据不一致**

> **先更新数据库，再删除缓存，是一种降低不一致风险的常用策略，而不是严格的一致性保证。**

| 优点                   | 缺点                   |
| ---------------------- | ---------------------- |
| 实现简单、灵活         | 应用需要维护缓存逻辑   |
| 缓存与数据库**解耦**   | 存在数据一致性问题     |
| **按需加载**数据       | 首次访问延迟较高       |
| **适合读多写少**的业务 | 可能发生并发回填       |
| 可以设计缓存故障降级   | 可能发生缓存击穿、雪崩 |

典型应用场景：商品详情、用户信息、文章内容、系统配置、查询结果缓存。

### **Read Through（读穿透）**

应用程序只需要向缓存层发起读取请求。如果缓存未命中，由缓存层负责查询数据库、回填缓存并返回结果。

（应用层读取时 只会 调用缓存接口， 不会另外访问数据库）

- Cache Aside 应用负责查询数据库和回填缓存
- Read Through 缓存层负责查询数据库和回填缓存

> Read Through 只是将这些逻辑封装到了缓存层

Redis 原生不支持 Read Through 。普通 Redis 不会在 GET 未命中时自动查询 MySQL。如果不存在，Redis 只会返回 nil，不会主动执行 SQL。

- 要实现 Read Through，需要额外的缓存框架、缓存代理或封装了数据加载器的缓存访问层。

  例如 Java Caffeine 的 LoadingCache 就可以实现类似的自动加载行为。

| 优点                     | 缺点                       |
| ------------------------ | -------------------------- |
| 业务代码更加简洁         | 缓存层实现更加复杂         |
| 缓存加载**逻辑统一**     | 缓存层需要了解数据加载方式 |
| 可以**集中管理回填策略** | 首次读取仍然需要访问数据库 |

### **Write Through（写穿透）**

应用程序通过缓存层执行写操作，由缓存层同步更新缓存和数据库。

在典型实现中，只有数据库写入和必要的缓存更新完成之后，才向应用返回写入成功。

| 优点                       | 缺点                         |
| -------------------------- | ---------------------------- |
| 写入后通常可以直接命中缓存 | 写请求延迟较高               |
| 统一管理写入逻辑           | 每次写入通常需要操作两个系统 |
| 减少业务层缓存维护代码     | 可能缓存从未被读取的数据     |
| 不依赖延迟回写数据库       | 仍需处理双写失败             |

Read Through 和 Write Through 经常组合使用，使应用程序通过统一的数据访问层完成读写操作。

### **Write Back（异步回写）/ Write Behind（延迟写入）**

应用程序写入数据时，先更新缓存。

缓存写入成功后即可向应用返回成功，数据库的更新由后台任务异步完成。

> 第一，应用不需要等待数据库写入完成，缩短了写请求的响应路径。
>
> 第二，可以**合并多次写操作**，减少数据库写入次数。
>
> > 并不是所有写操作都可以合并。

| 优点             | 缺点                     |
| ---------------- | ------------------------ |
| 写入响应速度快   | 存在数据丢失风险         |
| 写入吞吐量高     | 数据库存在同步延迟       |
| 可以批量写入     | 故障恢复复杂             |
| 可以合并重复更新 | 需要处理顺序、幂等和重试 |

适合浏览量、点赞数、访问统计、部分实时排行榜等能够容忍一定同步延迟的业务。

- 对于支付、账户余额、订单交易等关键数据，不能直接使用缺少可靠性保障的 Write Back 方案。

### **Write Around（绕写策略）**

核心思想是写操作直接访问数据库，不主动将新数据加载到缓存中。对于已经存在的旧缓存，需要额外的失效机制。

+ 避免大量只写不读的数据污染缓存。



| 对比维度           | Cache Aside | Read Through | Write Through | Write Back   |
| ------------------ | ----------- | ------------ | ------------- | ------------ |
| 主要操作           | 读与写      | 读           | 写            | 写           |
| 管理者             | 应用程序    | 缓存层       | 缓存层        | 缓存层       |
| 缓存未命中         | 应用查库    | 缓存层查库   | 取决于读策略  | 取决于读策略 |
| 数据库写入         | 同步        | 不涉及       | 同步          | 异步         |
| 写入响应延迟       | 一般        | —            | 一般较高      | 通常较低     |
| 数据库同步延迟     | 通常较小    | —            | 通常较小      | 可能较大     |
| 未回写数据丢失风险 | 无此类风险  | —            | 无此类风险    | 较高         |
| 实现复杂度         | 较低        | 中等         | 中等          | 较高         |

- 普通的后端开发项目，可以优先考虑 Cache Aside

| 业务场景             | 推荐考虑的策略                |
| -------------------- | ----------------------------- |
| 电商商品详情         | Cache Aside                   |
| 用户基本信息         | Cache Aside                   |
| 新闻文章内容         | Cache Aside                   |
| 本地缓存自动加载     | Read Through                  |
| **统一数据访问框架** | Read Through + Write Through  |
| 文章浏览量           | Write Back  （可以批量写入）  |
| 点赞数统计           | Write Back   （可以批量写入） |
| 高频访问计数器       | Write Back   （可以批量写入） |
| 银行账户余额         | 以可靠数据库事务为核心        |
| 支付交易记录         | 以可靠数据库事务为核心        |



| 概念                   | 含义                                   |
| ---------------------- | -------------------------------------- |
| **Lazy Loading**       | 需要数据时才进行加载                   |
| Eager Loading          | 提前加载数据                           |
| Cache Invalidation     | 使缓存中的旧数据失效                   |
| **Dirty Data**         | **已修改但尚未同步到下层存储**的数据   |
| Dirty Flag             | 标记数据是否需要回写                   |
| Synchronous Write      | 等待写操作完成后返回                   |
| **Asynchronous** Write | 不等待全部写操作完成就返回             |
| Write Amplification    | 一次逻辑写入产生多次实际写入           |
| Write Coalescing       | 将多次写操作合并                       |
| Eventual Consistency   | 在满足相应条件时，数据副本最终趋于一致 |



## Redis

Redis（Remote Dictionary Server）是一种主要基于内存的键值数据存储系统（**Key-Value** Data Store）

核心特点：

- 数据主要**存储在内存**中。
- 支持丰富的数据类型。
- 采用客户端—服务端架构。
- 支持数据过期与内存淘汰。
- 支持 RDB、AOF 持久化。
- 支持主从复制、哨兵和集群。
- 普通命令主要由主线程串行执行。
- 支持事务、Lua 脚本和发布订阅。

| 用途           | 实际应用             |
| -------------- | -------------------- |
| **缓存**       | 商品详情、用户信息   |
| 计数器         | 浏览量、点赞数       |
| 会话存储       | Session、登录状态    |
| **分布式锁**   | 多实例**互斥访问**   |
| 排行榜         | 游戏积分排行榜       |
| **分布式限流** | API **请求频率限制** |
| 消息传递       | Pub/Sub、Stream      |
| 数据统计       | UV 统计、用户签到    |
| 内存数据库     | 低延迟键值数据存储   |

- Redis 和 MySQL 类似，都是可以独立运行的服务

- Redis 服务端负责存储数据、执行命令、管理内存等。

  Redis 客户端负责建立连接、发送命令、接收结果，并将结果转换成对应编程语言中的数据类型。

  Redis 默认 TCP 端口为 `6379`

```mermaid
flowchart TD
    A[C++ 后端应用] --> D[Redis Server]
    B[Go 后端应用] --> D
    C[Java 后端应用] --> D
    E[redis-cli] --> D
    D --> F[内存数据]
    D --> G[RDB / AOF 持久化文件]
```

> 任何需要通过网络通信的独立软件（包括数据库和中间件），内部都采用 Client-Server（C/S）架构。
>
> 这里的“客户端”和“服务端”是**相对于 Redis 自己而言的**，而不是相对于终端用户（浏览器/App）。
>
> | 角色                             | 对应的实际程序                                               | 职责                                                         |
> | -------------------------------- | :----------------------------------------------------------- | :----------------------------------------------------------- |
> | **Redis 服务端(`redis-server`)** | 独立运行在服务器上的 Redis 后台进程（默认监听 `6379` 端口）  | 真正管理内存数据、执行 `SET`/`SCAN` 命令、处理持久化。       |
> | Redis 客户端                     | 1.命令行工具 `redis-cli` <br />2.图形化工具<br />3. **后端代码里引入的 Redis 驱动库**（如 Java 的 Jedis/Lettuce，Python 的 `redis-py`） | 把命令打包成 Redis 认识的协议（RESP），通过网络发给 `redis-server`，再接收返回结果。 |
>
> - **对 Redis 而言**：后端程序（通过集成 Redis 客户端 SDK）变成了**客户端**，去向 `redis-server` 请求或写入数据。

```
Redis Server:
- 网络I/O与事件循环 :接收请求, 管理连接 
- 协议解析与命令分发 :解析 RESP, 查找对应命令 
- 命令执行 :GET/SET/DEL/INCR
```

当客户端发送一条命令时，Redis 大致经历以下过程：

1. 接收客户端发送的网络数据。
2. 解析 RESP 协议。
3. 识别命令和参数。
4. 执行对应命令。
5. 操作内存中的数据结构。
6. 将结果编码并返回客户端

```sh
Key                   Value
-----------------------------------
username              "Alice"
user:1001:name        "Bob"
product:2001:price    "199"
article:3001:views    "1024"
```

> **Key 的命名规范 ** （冒号`:`只是业务约定）
>
> 业务模块:实体类型:实体ID:属性
>
> - 同时应避免 Key 过长、在 Key 中直接存放敏感信息

- Value 不仅仅可以是字符串，还可以是具有特定操作语义的数据结构.

- | 数据类型 | 特点                    | 应用场景           |
  | :------- | ----------------------- | ------------------ |
  | String   | 二进制安全的字符串      | 缓存、计数器       |
  | Hash     | Field-Value 映射        | 用户对象、商品属性 |
  | List     | 有序、允许重复          | 队列、列表         |
  | Set      | 无序、元素唯一          | 去重、共同好友     |
  | ZSet     | 元素唯一、按 Score 排序 | 排行榜             |

- Redis 还支持 Bitmap、Bitfield、HyperLogLog、GEO、Stream 等数据结构.

Redis 的键空间在经典实现中基于字典（Dictionary）组织，核心是哈希表。

查找一个 Key 时，大致需要：

1. 计算 Key 的哈希值。
2. 定位对应的哈希桶。
3. 处理可能存在的哈希冲突。
4. 找到对应的 Value 对象。

因此，普通键查找的平均时间复杂度为：O(1)

| 对比维度       | 普通 HashMap | Redis            |
| -------------- | ------------ | ---------------- |
| 存储位置       | 应用进程     | Redis 进程       |
| **跨进程访问** | 不直接支持   | 支持             |
| **网络通信**   | 不需要       | 支持             |
| 数据类型       | 由语言定义   | Redis 定义       |
| **TTL**        | 通常不支持   | 支持             |
| **内存淘汰**   | 通常不支持   | 支持             |
| **持久化**     | 通常不支持   | 支持             |
| **主从复制**   | 不支持       | 支持             |
| **分布式部署** | 不支持       | 支持             |
| 原子命令       | 取决于实现   | 提供多种原子命令 |

**Redis 通用命令**   `COMMAND key [arguments ...]`

```sh
# 如果 Key 不存在，则创建。
# 如果 Key 已经存在，则覆盖其 Value  (普通 SET 还会清除原有的 TTL)
SET username Alice
# String 类型的读取 - 如果 Key 不存在: (nil)
GET username
# 删除
DEL username
DEL key1 key2 key3
# 判断 Key 是否存在
# 存在返回 1，不存在返回 0
EXISTS username
EXISTS key1 key2 key3  # 返回存在的 Key 数量
# 查看数据类型
TYPE username

# 批量读写  # 一次 MGET 可以减少网络往返次数
MSET name Alice age 22 city Paris
MGET name age city
# 修改 Key 名称  (如果目标 Key 已经存在，会覆盖目标 Key)
RENAME username user:name
RENAMENX username user:name   # 不希望覆盖
```

| 命令   | 作用                      | 时间复杂度                            |
| ------ | ------------------------- | ------------------------------------- |
| GET    | 获取字符串                | O(1)                                  |
| SET    | 设置字符串                | O(1)                                  |
| DEL    | 删除 Key                  | 与 Key 数量及对象释放成本有关         |
| UNLINK | 异步释放对象内存          | 每个 Key 的前台移除通常 O(1)          |
| EXISTS | 判断 Key 是否存在         | O(N)                                  |
| TYPE   | 查询数据类型              | O(1)                                  |
| MGET   | 批量读取字符串            | O(N)                                  |
| MSET   | 批量设置字符串            | O(N)                                  |
| RENAME | 重命名 Key                | 通常 O(1)，覆盖大对象可能产生额外开销 |
| DBSIZE | 当前逻辑数据库的 Key 数量 | O(1)                                  |

**TTL（Time To Live）：**

如果没有设置过期时间，那么这个 Key 不会仅仅因为时间流逝而自动失效。

这可能导致缓存长期保存旧数据、冷数据持续占用内存，以及缓存删除失败后旧数据长期存在。

```sh
# 缓存有效期为 600 秒
SET product:1001 "price=100" EX 600
===================
SET username Alice
EXPIRE username 60
TTL username
```

- **推荐 SET EX，而不是 SET + EXPIRE**。因为能够**使用单条原子命令**完成的操作，通常不要拆成多条独立命令。

| 命令                          | 作用                     |
| ----------------------------- | ------------------------ |
| EXPIRE key seconds            | 设置秒级过期时间         |
| PEXPIRE key milliseconds      | 设置毫秒级过期时间       |
| EXPIREAT key timestamp        | 设置绝对过期时间（秒）   |
| PEXPIREAT key timestamp       | 设置绝对过期时间（毫秒） |
| TTL key                       | 查看剩余有效秒数         |
| PTTL key                      | 查看剩余有效毫秒数       |
| PERSIST key                   | 移除过期时间             |
| SET key value EX seconds      | 写入并设置秒级 TTL       |
| SET key value PX milliseconds | 写入并设置毫秒级 TTL     |

| 返回值   | 含义                             |
| -------- | -------------------------------- |
| 非负整数 | 剩余有效时间                     |
| -1       | **Key 存在**，但**没有过期时间** |
| -2       | Key 不存在                       |

**Redis 条件写入命令**

```sh
# NX（Not Exists）: 仅当 Key 不存在时写入
SET username Alice NX  # 如果 Key 已存在，写入失败
```

典型应用：

- 分布式锁的加锁操作。
- 原子地判断并创建某个 Key。
- 某些幂等控制机制

```sh
# 仅当 Key 已存在时写入
SET username Bob XX
```

> **分布式锁的基础命令**
>
> ```sh
> SET lock:order:1001 unique_token NX PX 30000
> ```
>
> - 原子地完成条件写入和过期时间设置

**Redis 原子操作**

原子操作（Atomic Operation）是指在相应的并发语义下，一个操作不会被其他操作观察到中间执行状态。

- GET + SET 不安全. 会引发 并发编程中的 Lost Update（丢失更新）问题。

```sh
# INCR 原子增加 1 (如果 Key 不存在，计数命令通常以 0 为初始值进行计算)
INCR views
DECR counter  # 减 1
INCRBY counter 10  # 增加指定整数
DECRBY counter 5
INCRBYFLOAT price 1.5 # 	增加指定浮点数
```

- 当 Redis 中存在大量 Key 时，KEYS 可能长时间占用命令执行线程，导致其他客户端的请求无法及时处理
- 单次 SCAN 仍然占用命令执行线程，但通常可以缩短单次阻塞时间.

```sh
# 查询所有 Key
KEYS *
# 查询所有商品相关的 Key  (KEYS 需要遍历整个键空间)
KEYS product:*
====================
# 基于游标（Cursor）的增量迭代方式
SCAN 0 MATCH product:* COUNT 100
# 从数据库游标的起始位置（0）开始，分批增量查找所有以 product: 开头的Key，并建议 Redis 每次扫描大约 100 个槽位。
SCAN 128 MATCH product:* COUNT 100  # 直到返回游标为 0，才表示一次完整迭代结束
```

- `SCAN` 是生产环境中用来安全替代 `KEYS product:*` 的命令.
- `COUNT 100` 是工作量提示，不保证返回 100 个 Key.

| 对比维度       | KEYS                   | SCAN           |
| -------------- | ---------------------- | -------------- |
| 遍历方式       | 一次性                 | 增量式         |
| 完整遍历复杂度 | O(N)                   | O(N)           |
| 单次执行成本   | 随键空间增大           | 通常较小       |
| 阻塞风险       | 较高                   | 相对较低       |
| 重复返回元素   | 不会重复返回同一个 Key | 可能           |
| 快照语义       | 单次命令执行时的结果   | 不提供完整快照 |
| 生产环境       | 避免大规模使用         | 通常优先考虑   |

SCAN 的几个特性：

- 可能重复返回某个 Key，需要时由客户端去重。
- 可能返回空结果，但游标仍然不为 0。
- 遍历期间新增或删除的 Key 不保证一定被返回。
- 完整遍历仍然需要 O(N) 的总工作量

### **Redis 通信协议：RESP**

RESP（Redis Serialization Protocol）是 Redis 客户端与服务端通信使用的主要应用层协议。

TCP 提供的是可靠的字节流，而不是一条条独立的 Redis 命令。Reids 需要应用层协议进行消息编码和解析。

```
应用层     Redis 命令 / RESP
传输层     TCP
网络层     IP
链路层     Ethernet / Wi-Fi
```

- 主要特点是解析相对简单、支持长度前缀、二进制安全，并能够表示多种返回类型。
- **二进制安全（Binary Safe）**：Redis String 可以保存任意字节序列（JSON 数据、Protobuf 序列化数据），RESP 通过长度前缀确定数据边界，因此数据内部即使包含换行符或 `\0`，也可以被正确解析。而不仅仅是普通文本。

**RESP2 的基本数据类型**

| 前缀 | 类型          | 示例            |
| ---- | ------------- | --------------- |
| +    | Simple String | +OK\r\n         |
| -    | Error         | -ERR ...\r\n    |
| :    | Integer       | :100\r\n        |
| $    | Bulk String   | $5\r\nAlice\r\n |
| *    | Array         | *2\r\n...       |

- `\r\n` 表示 CRLF，即回车和换行。
- Redis 还支持 RESP3，它提供更丰富的协议数据类型。

**Redis 逻辑数据库**

单实例 Redis 支持多个逻辑数据库。 默认配置通常包含 16 个逻辑数据库，编号为 0 至 15。

- 不同逻辑数据库拥有**独立的键空间**，但共享同一个 Redis 服务的资源（进程、内存资源、命令执行线程和持久化机制）
- Redis Cluster 只支持 Database 0
- 实际项目中通常使用 Key 前缀划分业务，或者部署不同 Redis 实例进行资源和故障隔离，而不是过度依赖 SELECT

```sh
SELECT 0  # Database 0 中执行
SET username Alice
 
SELECT 1  # Database 1 中执行
SET username Bob
```

```cpp
#include <sw/redis++/redis++.h> // redis-plus-plus	基于 hiredis 的现代 C++ 封装
#include <chrono>
using namespace sw::redis;
using namespace std::chrono_literals;
int main() {
    Redis redis("tcp://127.0.0.1:6379");
    // 测试连接
    std::cout << redis.ping() << '\n';
    // 写入缓存，TTL 为 60 秒
    redis.set("user:1001:name", "Alice", 60s);
    // 读取缓存
    auto value = redis.get("user:1001:name");
    if (value) {
        std::cout << *value << '\n';
    } else {
        std::cout << "Cache miss\n";
    }
    // 原子增加
    auto count = redis.incr("article:1001:views");
    std::cout << count << '\n';
    // 条件写入
    bool success = redis.set(
        "lock:order:1001",
        "unique_token",
        30s,
        UpdateType::NOT_EXIST  // 对应 Redis 的 NX 参数
    );
    // 删除缓存
    redis.del("user:1001:name");
}
// Golang
import (
    "github.com/redis/go-redis/v9"
)
func main() {
    ctx := context.Background()

    rdb := redis.NewClient(&redis.Options{
        Addr: "127.0.0.1:6379",
        DB:   0,
    })
    defer rdb.Close()
    // 测试连接
    fmt.Println(rdb.Ping(ctx).Result())
    // 写入缓存，TTL 为 60 秒
    err := rdb.Set(
        ctx,
        "user:1001:name",
        "Alice",
        60*time.Second,
    ).Err()
    if err != nil {
        panic(err)
    }
    // 读取缓存
    value, err := rdb.Get(ctx, "user:1001:name").Result()
    if err == redis.Nil {  // 表示 Redis 返回了空结果，例如 Key 不存在，并不代表网络连接失败
        fmt.Println("Cache miss")
    } else if err != nil {
        panic(err)
    } else {
        fmt.Println(value)
    }
    // 原子增加
    count, err := rdb.Incr(
        ctx, "article:1001:views",
    ).Result()
    if err != nil {
        panic(err)
    }
    fmt.Println(count)
    // 条件写入
    success, err := rdb.SetNX(
        ctx,
        "lock:order:1001",
        "unique_token",
        30*time.Second,
    ).Result()
    if err != nil {
        panic(err)
    }
    fmt.Println(success)
    // 删除缓存
    if err := rdb.Del(ctx, "user:1001:name").Err(); err != nil {
        panic(err)
    }
}
// Java
// Redisson	提供分布式锁等高级对象 [采用面向对象的封装]
// [Redis + JUC (Java Util Concurrent), 把 Redis 当作跨JVM的分布式内存。因此把 Redis 包装成了标准 Java 接口]
@Component
public class RedissonDemo {
    @Autowired
    private RedissonClient redissonClient;
    public void run() {
        // 1. 测试连接 (对应 rdb.Ping)
        boolean pingSuccess = redissonClient.getRedisNodes(RedisNodes.SINGLE).pingAll();
        System.out.println(pingSuccess); // 输出 true
        // 2. 写入缓存，TTL 为 60 秒 (对应 rdb.Set)
        // 指定 StringCodec.INSTANCE 确保写入纯字符串，否则默认会带序列化前缀
        RBucket<String> nameBucket = redissonClient.getBucket("user:1001:name", StringCodec.INSTANCE);
        nameBucket.set("Alice", Duration.ofSeconds(60));
        // 3. 读取缓存 (对应 rdb.Get)
        String value = nameBucket.get();
        if (value == null) {
            System.out.println("Cache miss");
        } else {
            System.out.println(value);
        }
        // 4. 原子增加
        RAtomicLong viewsCounter = redissonClient.getAtomicLong("article:1001:views");
        long count = viewsCounter.incrementAndGet();
        System.out.println(count);
        // 5. 条件写入 (对应 rdb.SetNX)
        // 注意：Redisson 中 setIfAbsent 在新版中已替换为 trySet
        RBucket<String> lockBucket = redissonClient.getBucket("lock:order:1001", StringCodec.INSTANCE);
        boolean success = lockBucket.trySet("unique_token", Duration.ofSeconds(30));
        System.out.println(success);
        // 6. 删除缓存 (对应 rdb.Del)
        nameBucket.delete();
        // 或者通过通用 Keys 接口删除：redissonClient.getKeys().delete("user:1001:name");
    }
}
// Spring Data Redis : Spring 的 Redis 数据访问抽象  （默认底层是 Lettuce）
// [DAO层, 把底层原生的 Redis 命令直接映射成 Java 方法]
@Component
public class SpringDataRedisDemo {
    @Autowired
    private StringRedisTemplate stringRedisTemplate;
    @Autowired
    private RedisConnectionFactory connectionFactory;
    public void run() {
        // 1. 测试连接 (对应 rdb.Ping)
        String pong = connectionFactory.getConnection().ping();
        System.out.println(pong); // 输出 PONG

        // 2. 写入缓存，TTL 为 60 秒 (对应 rdb.Set)
        stringRedisTemplate.opsForValue().set(
                "user:1001:name",
                "Alice",
                Duration.ofSeconds(60)
        );
        // 3. 读取缓存 (对应 rdb.Get)
        // Key 不存在时直接返回 null
        String value = stringRedisTemplate.opsForValue().get("user:1001:name");
        if (value == null) {
            System.out.println("Cache miss");
        } else {
            System.out.println(value);
        }
        // 4. 原子增加 
        Long count = stringRedisTemplate.opsForValue().increment("article:1001:views");
        System.out.println(count);
        // 5. 条件写入 
        Boolean success = stringRedisTemplate.opsForValue().setIfAbsent(
                "lock:order:1001",
                "unique_token",
                Duration.ofSeconds(30)
        );
        System.out.println(Boolean.TRUE.equals(success));
        // 6. 删除缓存
        stringRedisTemplate.delete("user:1001:name");
    }
}    
```

> Redission **内置了大量经过生产验证的 Lua 脚本**（比如可重入锁、看门狗续期、信号量、布隆过滤器全是底层 Lua 保证原子性）.
>
> Spring Data Redis 要靠 开发者自己写代码拼装基础命令，或者手动写 Lua 脚本传入.

```mermaid
flowchart TD
    A[C++ API] --> D[RESP 命令编码]
    B[Go API] --> D
    C[Java API] --> D
    D --> E[TCP 连接]
    E --> F[Redis Server]
    F --> G[执行 Redis 命令]
```

**Redis 连接池**

连接池 (Connection Pool) 的主要作用是复用 TCP 连接、减少连接建立开销、限制客户端连接数量，并管理空闲连接。

- 多个连接可以提高并发请求能力，减少客户端侧的等待，并隔离部分阻塞操作。
- 不过连接池并不是越大越好。过多连接会增加服务端资源占用。
- 某些异步客户端还支持在同一个连接上进行请求复用或流水线处理，因此并非所有客户端都需要相同规模的连接池。

> 由于 Redis 本身处理内存命令的速度极快（通常在微秒级，单机轻松支撑 10 万 QPS），如果没有连接池，网络建连的耗时反而会成为整个系统的最大瓶颈

> “中间件”不是像 Jar 包或 Go 依赖库那样直接编译进后端程序内存里的，而是一个独立部署运行的外部进程（甚至部署在另一台独立的服务器上）。
>
> - 因为两个进程内存完全隔离，机器 A 的代码想读取机器 B 内存里的数据，**唯一的物理路径就是通过网线（TCP/IP 网络协议）发数据包**。
>
> 不仅连接 Redis 需要网络连接，**正常的 `Service -> Repository`（连接 MySQL / PostgreSQL）同样需要经过完整的网络连接，甚至同样需要数据库连接池（如 HikariCP、Druid）**。

```mermaid
flowchart LR
    subgraph App ["后端应用进程 (Java / Go)"]
        T1["业务线程 1"]
        T2["业务线程 2"]
        T3["业务线程 3"]
        T4["业务线程 4 (等待中...)"]

        subgraph Pool ["Redis 连接池 (MaxActive = 3)"]
            C1(("连接 1\n[使用中]"))
            C2(("连接 2\n[使用中]"))
            C3(("连接 3\n[使用中]"))
            C4(("连接 4\n[空闲 Idle]"))
        end
    end

    subgraph RedisServer ["Redis 服务端 (独立进程 :6379)"]
        IO["多线程网络 I/O\n(并行收发数据包)"]
        Core["单线程核心引擎\n(微秒级执行内存命令)"]
        IO --> Core
    end

    T1 -- "1. 借用连接" --> C1
    T2 -- "1. 借用连接" --> C2
    T3 -- "1. 借用连接" --> C3
    T4 -. "池满阻塞排队\n(MaxWait)" .-> Pool

    C1 <== "TCP 长连接 1" ==> IO
    C2 <== "TCP 长连接 2" ==> IO
    C3 <== "TCP 长连接 3" ==> IO
    C4 -. "保持心跳 / 随时待命" .-> IO
```

RTT（Round Trip Time）：一次网络请求往返所需要的时间。

Pipeline 允许客户端连续发送多条命令，而不必等待上一条命令返回。

- Pipeline 主要减少的是网络往返开销，而不是让 Redis 并行执行所有命令

| 对比维度      | Redis                | MySQL                      |
| ------------- | -------------------- | -------------------------- |
| 数据模型      | Key-Value 等数据结构 | 关系型数据模型             |
| 主要存储位置  | 内存                 | 持久化存储及内存缓冲池     |
| 查询方式      | Redis 命令           | SQL                        |
| 普通 Key 查询 | 哈希查找             | 通常基于索引               |
| 复杂查询      | 相对有限             | 支持 JOIN 等               |
| 事务能力      | Redis 事务机制       | 支持 ACID 事务             |
| 数据持久化    | RDB、AOF             | 数据文件、事务日志等       |
| TTL           | 原生支持             | 通常需要额外实现           |
| 内存淘汰      | 支持                 | 不以此作为业务数据管理方式 |
| 典型用途      | 缓存、低延迟数据操作 | 持久化业务数据             |

- Redis 快并不只是因为它使用内存，还因为数据模型相对简单、命令执行路径较短、使用高效的数据结构和网络事件处理机制。

- MySQL 也有内存缓冲池，而且 Redis 也有持久化机制。
