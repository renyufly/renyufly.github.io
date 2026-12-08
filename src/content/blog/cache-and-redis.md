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

## Redis数据类型与应用

```
Redis 数据类型
│
├── 五种经典数据类型
│   ├── String       字符串
│   ├── Hash         哈希
│   ├── List         列表
│   ├── Set          无序集合
│   └── Sorted Set   有序集合（ZSet）
│
├── 特殊数据结构与功能
│   ├── Bitmap       位图
│   ├── Bitfield     位域
│   ├── HyperLogLog  基数统计
│   └── GEO          地理位置
│
└── 消息相关
    ├── Stream       消息流
    └── Pub/Sub      发布订阅机制
```

> Bitmap、Bitfield 和 HyperLogLog 基于 String 实现，GEO 基于 Sorted Set 实现，Pub/Sub 则是一种消息通信机制，而不是独立的数据类型

- Hash 是 Redis 提供给用户的逻辑数据类型，但其内部不一定使用哈希表，也可能使用 Listpack。

String 是 Redis 最基本、使用最广泛的数据类型。一个 Key 对应一个二进制安全的字节序列。

- String 可以存储普通文本、整数、浮点数、JSON、Protobuf、图片二进制数据等。

  单个 String 的大小上限默认通常为 512 MB，但实际项目中应该避免存储如此大的 Value。

```sh
SET product:1001 '{"id":1001,"name":"iPhone","price":5999,"stock":100}' EX 600
GET product:1001
================
SET article:1001:views 0
INCR article:1001:views
INCRBY article:1001:views 10
===== 分布式锁 =========
SET lock:order:1001 unique_token NX PX 30000
```

| 命令        | 作用         | 时间复杂度     |
| ----------- | ------------ | -------------- |
| SET         | 设置值       | O(1)           |
| GET         | 获取值       | O(1)           |
| MSET        | 批量设置     | O(N)           |
| MGET        | 批量获取     | O(N)           |
| INCR        | 整数加一     | O(1)           |
| DECR        | 整数减一     | O(1)           |
| INCRBY      | 增加指定整数 | O(1)           |
| INCRBYFLOAT | 增加浮点数   | O(1)           |
| APPEND      | 追加字符串   | 摊销 O(1)      |
| STRLEN      | 获取字节长度 | O(1)           |
| GETRANGE    | 获取指定范围 | O(N)           |
| SETRANGE    | 修改指定范围 | 与写入长度有关 |
| SETNX       | 不存在时写入 | O(1)           |

String 主要有三种内部编码。

| 编码   | 适用情况                                                |
| ------ | ------------------------------------------------------- |
| int    | 可以用有符号 64 位整数表示的特定字符串                  |
| embstr | 较短的字符串  （连续内存分配）                          |
| raw    | 较长的字符串或需要修改的字符串  （对象与 SDS 分开分配） |

- 其中 embstr 和 raw 都涉及 SDS（Simple Dynamic String，简单动态字符串）

**Hash（哈希）**

Hash 是一个 Key 对应多个 Field-Value 键值对。  (嵌套 Map)

```sh
HSET user:1001 name Alice age 22 city Paris
HGET user:1001 name   # Alice
HGETALL user:1001
HINCRBY user:1001 age 1   # 23
HDEL user:1001 city
```

| 命令    | 作用             | 时间复杂度    |
| ------- | ---------------- | ------------- |
| HSET    | 设置字段         | 每个字段 O(1) |
| HGET    | 获取字段         | O(1)          |
| HMGET   | 获取多个字段     | O(N)          |
| HGETALL | 获取全部字段和值 | O(N)          |
| HDEL    | 删除字段         | O(N)          |
| HEXISTS | 判断字段是否存在 | O(1)          |
| HLEN    | 获取字段数量     | O(1)          |
| HKEYS   | 获取所有字段     | O(N)          |
| HVALS   | 获取所有字段值   | O(N)          |
| HINCRBY | 原子增加字段值   | O(1)          |
| HSCAN   | 增量遍历字段     | 完整遍历 O(N) |

Hash 在 Redis 7.x 中主要有两种编码。

| 编码                   | 适用情况                                                     |
| ---------------------- | ------------------------------------------------------------ |
| Listpack               | 字段较少、字段和值较短   (**紧凑连续内存**，但查找通常需要遍历) |
| Hashtable (**哈希表**) | 字段较多或字段、值较大                                       |

- 字段数量不超过 512，且字段名和值长度满足限制时，可以使用 Listpack

| 对比维度     | String + JSON        | Hash                 |
| ------------ | -------------------- | -------------------- |
| 读取整个对象 | GET                  | HGETALL              |
| 读取单个字段 | 通常需要反序列化     | HGET                 |
| 修改单个字段 | 通常需要重写对象     | HSET                 |
| 字段原子计数 | 普通 JSON 不直接支持 | HINCRBY              |
| 嵌套对象     | JSON 原生支持        | 需要额外序列化       |
| 内存占用     | 取决于数据和编码     | 小型 Hash 可能很紧凑 |
| 编程灵活性   | 较高                 | 适合扁平对象         |

- 如果对象通常整体读取、整体更新，优先考虑 String + JSON。
- 如果对象经常进行字段级读取、修改和计数，可以优先考虑 Hash。

例如商品详情缓存适合 String，购物车通常更适合 Hash。

**List（列表）**

List 是一个有序、允许重复元素的字符串序列。  （不是按照元素大小自动排序）

- List 支持从两端插入和删除元素，因此可以实现队列、栈和双端队列

| 命令   | 作用                                                     | 时间复杂度         |
| ------ | -------------------------------------------------------- | ------------------ |
| LPUSH  | 左侧插入                                                 | 每个元素 O(1)      |
| RPUSH  | 右侧插入                                                 | 每个元素 O(1)      |
| LPOP   | 左侧弹出                                                 | 单个元素 O(1)      |
| RPOP   | 右侧弹出                                                 | 单个元素 O(1)      |
| LLEN   | 获取长度                                                 | O(1)               |
| LINDEX | 按下标查询                                               | O(N)               |
| LRANGE | 获取指定范围                                             | O(S+N)             |
| LREM   | 删除指定元素                                             | O(N+M)             |
| LTRIM  | 保留指定范围                                             | 与删除元素数量有关 |
| BLPOP  | 阻塞式左侧弹出  （如果队列为空，BLPOP 会等待新元素到达） | O(K)               |
| BRPOP  | 阻塞式右侧弹出                                           | O(K)               |
| LMOVE  | 原子地移动元素                                           | O(1)               |

```sh
RPUSH tasks A B C
LRANGE tasks 0 -1
# A B C
LPOP tasks
# A
RPOP tasks
# C
=== 保存用户最近 100 条浏览记录 =====
LPUSH history:1001 product:2001
LTRIM history:1001 0 99
# 查询最近 10 条：
LRANGE history:1001 0 9
```

Redis 7.x 的 List 主要使用 Quicklist （双向链表与紧凑列表的结合）

**Set（无序集合）**

Set 是一个无序、元素唯一的字符串集合。

```sh
==== 点赞与去重 =====
SADD article:1001:likes user:1
SADD article:1001:likes user:2
SADD article:1001:likes user:1
SCARD article:1001:likes
# 2
```

| 命令        | 作用             | 时间复杂度    |
| ----------- | ---------------- | ------------- |
| SADD        | 添加元素         | 每个元素 O(1) |
| SREM        | 删除元素         | O(N)          |
| SISMEMBER   | 判断元素是否存在 | O(1)          |
| SCARD       | 获取元素数量     | O(1)          |
| SMEMBERS    | 获取全部元素     | O(N)          |
| SPOP        | 随机弹出元素     | 单个元素 O(1) |
| SRANDMEMBER | 随机获取元素     | 单个元素 O(1) |
| SINTER      | 交集             | 最坏 O(N×M)   |
| SUNION      | 并集             | O(N)          |
| SDIFF       | 差集             | O(N)          |
| SSCAN       | 增量遍历         | 完整遍历 O(N) |

Set 可以使用以下编码：

| 编码      | 适用情况                               |
| --------- | -------------------------------------- |
| Intset    | 元素较少且全部为可编码整数             |
| Listpack  | 满足条件的小型集合  （Redis 7.2 引入） |
| Hashtable | 较大的普通集合                         |

**Sorted Set（有序集合 / ZSet）**

Sorted Set 在 Set 的基础上，为每个元素增加一个 Score（分数）。Redis 根据 Score 自动维护元素顺序。

(Member 唯一，Score 可以重复)

- Score 使用双精度浮点数表示。
- Score 相同时，按 Member 的字节字典序排列。
- 默认排序方向是 Score 从小到大

```sh
ZADD leaderboard 100 Alice 80 Bob 60 Tom
ZRANGE leaderboard 0 -1 WITHSCORES
# Tom     60
# Bob     80
# Alice   100  
ZRANGE leaderboard 0 9 REV WITHSCORES  # 获取降序排行榜
==== 滑动窗口限流 ====
ZREMRANGEBYSCORE rate_limit:user:1001 -inf window_start
ZCARD rate_limit:user:1001
ZADD rate_limit:user:1001 current_timestamp request_id
```



| 命令             | 作用               | 时间复杂度        |
| ---------------- | ------------------ | ----------------- |
| ZADD             | 添加或更新元素     | 每个元素 O(log N) |
| ZREM             | 删除元素           | O(M log N)        |
| ZSCORE           | 获取元素分数       | O(1)              |
| ZINCRBY          | 增加元素分数       | O(log N)          |
| ZRANK            | 获取升序排名       | O(log N)          |
| ZREVRANK         | 获取降序排名       | O(log N)          |
| ZRANGE           | 按范围查询         | O(log N+M)        |
| ZCARD            | 获取元素数量       | O(1)              |
| ZCOUNT           | 统计分数区间内元素 | O(log N)          |
| ZRANGEBYSCORE    | 按分数范围查询     | O(log N+M)        |
| ZREMRANGEBYSCORE | 按分数范围删除     | O(log N+M)        |
| ZPOPMIN          | 弹出最低分元素     | O(M log N)        |
| ZPOPMAX          | 弹出最高分元素     | O(M log N)        |

ZSet 主要有两种编码。

| 编码                            | 适用情况       |
| ------------------------------- | -------------- |
| Listpack                        | 元素较少且较短 |
| **Skiplist (跳表)** + Hashtable | 较大的有序集合 |

 ZSet 同时需要解决两类问题：

- 根据 Member 快速查找 Score。 —— HashTable
- 根据 Score 快速查询排名和范围。—— Skiplist  根据 Score 维护顺序

| 特性         | String   | Hash        | List     | Set      | ZSet         |
| ------------ | -------- | ----------- | -------- | -------- | ------------ |
| 存储结构     | 单个值   | Field-Value | 元素序列 | 元素集合 | Member-Score |
| 是否有序     | —        | 否          | 按位置   | 否       | 按分数       |
| 元素是否重复 | —        | Field 唯一  | 允许     | 不允许   | Member 唯一  |
| 按成员查找   | O(1)     | O(1)        | O(N)     | O(1)     | O(1) 查分数  |
| 范围查询     | 字节范围 | 不擅长      | 位置范围 | 不擅长   | 擅长         |
| 集合运算     | 否       | 否          | 否       | 支持     | 支持         |
| 典型用途     | 缓存     | 对象        | 队列     | 去重     | 排行榜       |

**Bitmap（位图）**

每个用户 ID 对应一个二进制位。

- 本质上是 Redis String 提供的位操作能力，不是独立的 Redis 对象类型

```sh
==== 用户签到 =====
SETBIT sign:1001:202612 0 1
SETBIT sign:1001:202612 1 1
SETBIT sign:1001:202612 4 1

BITCOUNT sign:1001:202612   # 3
==== 活跃用户统计 =====
SETBIT active:day1 1001 1
SETBIT active:day2 1001 1
BITCOUNT active:day1  # 当天活跃用户数量
# 两天内至少活跃过一次的用户
BITOP OR active:result active:day1 active:day2
BITCOUNT active:result
```

| 命令     | 作用                   | 时间复杂度 |
| -------- | ---------------------- | ---------- |
| SETBIT   | 设置指定 bit           | O(1)       |
| GETBIT   | 获取指定 bit           | O(1)       |
| BITCOUNT | 统计值为 1 的 bit 数量 | O(N)       |
| BITOP    | 位运算                 | O(N)       |
| BITPOS   | 查找指定 bit 的位置    | O(N)       |

- Bitmap 最大的局限是需要能够将用户映射到合理的整数 offset。
- 如果只有两个用户，ID 分别为 1 和 10 亿，那么直接使用 ID 作为 offset，仍可能占用大量内存。
- 所以 Bitmap 特别适合状态为二值、ID 空间相对紧凑的场景

**HyperLogLog（基数统计）**

基数（Cardinality）指一个集合中不同元素的数量。实际项目中的 UV（Unique Visitor，独立访客数）就是典型的基数统计问题。

- 如果业务只需要知道大致有多少独立访客，而不关心具体是哪些用户，就可以使用 HyperLogLog
- Redis 的 HyperLogLog 使用最多约 12 KB 的核心数据空间，就可以进行大规模近似基数统计。其标准相对误差约为 0.81%。 (不会随访客数量线性增长)

HyperLogLog 的核心思想是利用哈希值中的随机性估计不同元素的数量。观察到很长的前导零序列，通常意味着参与统计的不同元素可能很多。

```sh
PFADD uv:day1 user1 user2 user1 user3
PFCOUNT uv:day1
# 合并多个日期的 UV
PFMERGE uv:week uv:day1 uv:day2 uv:day3
PFCOUNT uv:week
```

| 命令    | 作用                 | 时间复杂度         |
| ------- | -------------------- | ------------------ |
| PFADD   | 添加元素             | 每个元素 O(1)      |
| PFCOUNT | 估算基数             | 单个 Key O(1)      |
| PFMERGE | 合并多个 HyperLogLog | O(N)，常数成本较高 |

| 特性                 | Set            | Bitmap             | HyperLogLog |
| -------------------- | -------------- | ------------------ | ----------- |
| 精确统计             | 是             | 是                 | 否          |
| 判断指定用户是否存在 | 支持           | 支持               | 不支持      |
| 获取全部用户         | 支持           | 可扫描并映射       | 不支持      |
| 内存开销             | 随元素数量增长 | 随最大 offset 增长 | 有固定上界  |
| 用户 ID 要求         | 任意字符串     | 整数映射           | 任意字符串  |
| 删除单个成员         | 支持           | 支持               | 不支持      |
| 典型场景             | 点赞、好友     | 签到、活跃状态     | 海量 UV     |

**GEO（地理位置）**

GEO 提供了基于经纬度的空间查询能力。

```sh
GEOADD shops 116.397 39.908 shop1
GEOADD shops 116.410 39.915 shop2
GEOPOS shops shop1
GEODIST shops shop1 shop2 km
# 查询某个坐标附近 3 公里的商家
GEOSEARCH shops
    FROMLONLAT 116.397 39.908
    BYRADIUS 3 km
    ASC
    COUNT 10
    WITHDIST
```

| 命令           | 作用                     |
| -------------- | ------------------------ |
| GEOADD         | 添加经纬度               |
| GEOPOS         | 查询经纬度               |
| GEODIST        | 计算距离                 |
| GEOSEARCH      | 查询指定范围内的位置     |
| GEOHASH        | 获取 Geohash 表示        |
| GEOSEARCHSTORE | 将查询结果保存到其他 Key |

GEOADD 的单个元素操作复杂度为 O(log N)，GEOPOS 和 GEODIST 的单个位置查询通常为 O(1)，GEOSEARCH 的成本与候选区域和匹配元素数量有关。

- GEO 本质上使用 ZSet：Member = 地理位置对应的对象 ID ；Score  = 经纬度经过空间编码后的数值
- 它使用类似 Geohash 的空间编码思想，将二维经纬度转换为一维数值，再利用 ZSet 的范围查询能力筛选候选位置，最后计算实际距离。

> GEO 查询的是地理距离，而不是实际驾车距离或道路导航距离

**Stream（消息流）**

Stream 是 Redis 5.0 引入的数据类型，主要用于消息流和消息队列场景。相比 List，它提供了更完整的消息消费机制。（一个追加式消息日志）

每条消息拥有：

- 唯一的消息 ID。  `毫秒时间部分 - 序列号部分`  （区分同一时间部分下的多条消息）
- 一个或多个 Field-Value。
- 在 Stream 中的顺序位置。

```sh
XADD orders * order_id 1001 status created  # 使用 * 可以自动生成 ID
# 生产者
XADD orders * order_id 1001
XADD orders * order_id 1002
# 消费者
XREAD COUNT 10 STREAMS orders 0-0
# 阻塞等待新消息
XREAD BLOCK 5000 STREAMS orders $
```

| 命令          | 作用                   |
| ------------- | ---------------------- |
| XADD          | 添加消息               |
| XLEN          | 获取消息数量           |
| XRANGE        | 按 ID 范围查询         |
| XREVRANGE     | 反向范围查询           |
| XREAD         | 读取消息               |
| XGROUP CREATE | 创建消费者组           |
| XREADGROUP    | 消费者组读取消息       |
| XACK          | 确认消息处理完成       |
| XPENDING      | 查看待确认消息         |
| XCLAIM        | 转移待确认消息的归属   |
| XAUTOCLAIM    | 自动扫描并转移超时消息 |
| XTRIM         | 裁剪历史消息           |
| XDEL          | 删除指定消息           |

消费者组（Consumer Group）：允许多个消费者共同处理一个 Stream 中的消息。

- 同一消费者组内，新消息通常分配给其中一个消费者。不同消费者组可以分别消费同一条消息。

```sh
# 创建消费者组
XGROUP CREATE orders workers 0 MKSTREAM
# 消费者 A 获取消息
XREADGROUP GROUP workers consumerA
    COUNT 1 BLOCK 5000
    STREAMS orders >
```

PEL（Pending Entries List，待确认消息列表）：消费者获取消息后，如果没有使用 NOACK，Redis 会记录该消息已经分配给某个消费者，但尚未确认处理完成。业务处理成功后：

```
XACK orders workers 1800000000000-0
```

Redis 会从消费者组的 PEL 中移除对应记录。 **XACK 不会直接删除 Stream 中的原始消息。**

Stream 主要使用 Radix Tree（基数树）和 Listpack。

- Radix Tree 负责组织和索引消息块，Listpack 用于紧凑存储消息内容。

**Pub/Sub（发布订阅）**

> 不是独立的数据类型。

**核心原理**：生产者向 Channel（频道）发布消息，所有当前订阅该频道的客户端都会收到消息。

```sh
# 订阅
SUBSCRIBE cache:invalidate
# 发布
PUBLISH cache:invalidate "product:1001"
```

Pub/Sub 不保存历史消息，也没有 ACK 和 PEL。如果订阅者断线期间有消息发布，那么该订阅者通常无法在重新连接后补收这些消息。它提供的是至多一次（At-most-once）的消息传递语义。

- 适合实时通知、非关键事件广播、允许丢失的缓存失效通知等场景。

- 不适合直接作为要求可靠消费的订单、支付消息队列。

| 对比维度           | List           | Pub/Sub  | Stream          |
| ------------------ | -------------- | -------- | --------------- |
| 保存消息           | 是             | 否       | 是              |
| 离线后读取历史消息 | 未被弹出时可以 | 不可以   | 保留期间可以    |
| 广播               | 不直接支持     | 支持     | 多消费者组支持  |
| 消费者组           | 不支持         | 不支持   | 支持            |
| ACK                | 需要自行实现   | 不支持   | 支持            |
| 消息重试           | 需要自行实现   | 不支持   | 可基于 PEL 实现 |
| 消息 ID            | 无原生机制     | 无       | 有              |
| 典型场景           | 简单任务队列   | 实时广播 | 可靠消息消费    |

注意：Redis 可以通过 List、Pub/Sub 和 Stream 实现不同形式的消息通信。其中 Stream 提供消费者组、消息 ID、ACK 和 PEL，更适合需要可靠消费的场景。但对于复杂消息路由、长期消息存储、高吞吐事件日志等需求，还需要根据业务考虑 Kafka、RabbitMQ 等专业消息中间件。

**Bitfield（位域）**

Bitfield 是 Bitmap 的扩展。Bitfield 可以将多个 bit 组合成一个整数。

```sh
BITFIELD counters SET u8 0 100

BITFIELD counters GET u8 0

BITFIELD counters INCRBY u8 0 1
```

- 用于紧凑计数器、状态编码、游戏属性等需要节省空间的场景。

| 业务需求         | 推荐数据类型  | 核心命令           |
| ---------------- | ------------- | ------------------ |
| 商品详情缓存     | String        | SET、GET           |
| 登录 Session     | String / Hash | SET、HSET          |
| 文章浏览量       | String        | INCR               |
| 分布式锁         | String        | SET NX PX          |
| 用户属性         | Hash          | HSET、HGET         |
| 购物车           | Hash          | HINCRBY            |
| 简单任务队列     | List          | RPUSH、BLPOP       |
| 最近浏览记录     | List          | LPUSH、LTRIM       |
| 点赞用户记录     | Set           | SADD、SISMEMBER    |
| 共同好友         | Set           | SINTER             |
| 随机抽奖         | Set           | SPOP               |
| 游戏排行榜       | ZSet          | ZADD、ZREVRANK     |
| 延迟任务         | ZSet          | ZRANGEBYSCORE      |
| 滑动窗口限流     | ZSet          | ZADD、ZCARD        |
| 固定窗口限流     | String        | INCR               |
| 用户签到         | Bitmap        | SETBIT、BITCOUNT   |
| 精确活跃用户统计 | Bitmap / Set  | BITCOUNT、SCARD    |
| 海量 UV 统计     | HyperLogLog   | PFADD、PFCOUNT     |
| 附近商家         | GEO           | GEOSEARCH          |
| 可靠消息消费     | Stream        | XREADGROUP、XACK   |
| 实时消息广播     | Pub/Sub       | PUBLISH、SUBSCRIBE |

```mermaid
flowchart LR
    A[分析业务数据] --> B{主要需求}
    B -->|单值或整体对象| C[String]
    B -->|字段级读写| D[Hash]
    B -->|维护位置顺序| E[List]
    B -->|元素唯一与集合运算| F[Set]
    B -->|分数与排名| G[ZSet]
    B -->|二值状态| H[Bitmap]
    B -->|近似基数统计| I[HyperLogLog]
    B -->|空间范围查询| J[GEO]
    B -->|可靠消息消费| K[Stream]
    B -->|实时广播| L[Pub/Sub]
```

