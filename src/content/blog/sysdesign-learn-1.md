---
title: "互联网架构概念-系统设计面试"
description: ''
date: "2026-09-19"
updatedDate: "2026-09-19"
language: zh-CN
tags:
  - system design
categories:
  - system design
comments: false
---

# 互联网架构概念-系统设计面试

```
用户 -> 负载均衡 -> 反向代理 -> 应用服务器集群 -> 数据库中间件 -> 主从数据库服务器+分库分表
└> CDN								└> 分布式缓存Redis
```

单机架构(Single-Node / Monolithic)： 一台服务器同时运行应用和数据库

技术栈示例：LAMP（Linux+Apache+Mysql+PHP）

↓  (问题:应用和数据库争抢资源)

**应用与数据库分离**：应用服务器-专门处理请求、业务逻辑 + 数据库服务器-存数据、IO操作

↓ （高并发来了，比如单机只能100，现在来500个请求，就分散在5台机器）

应用**集群(cluster)**：多台机器，部署**完全一样的代码**。

**负载均衡(Load Balancing)**：让流量合理分配到每台服务器

水平扩展(Horizontal Scaling)：增加 机器 的数量

- 高可用(HA, High Availability)：如果其中一台机器挂掉，可自动调整流量

> 目前只调整了应用层服务器，还没调整数据库服务器

↓ （大量请求仍然直接穿透到数据库, ,数据库成为瓶颈）

> 应用查询数据库的流程：应用 --(查询请求)-> 数据库内存缓冲区 --> 磁盘

使用**缓存(cache)**技术：把原有的内存缓冲区单独拿出来作为中间件，同时放上常被访问的热数据。

三层缓存层架构：

- 浏览器缓存 
- 应用服务器本地缓存 
- 分布式缓存：Redis，单独中间件，独立于应用服务器和数据库服务器

用户每次请求先来浏览器缓存找，再本地缓存，再分布式缓存，最后才到数据库。（绝大数请求在缓存层就被拦住）

缓存放在内存中，查询速度从毫秒级提升到微秒级。就算数据库down了，缓存也能暂时顶住，提高HA。

> 注意：
>
> **数据库缓冲区**：只存原始表数据
>
> **三级缓存结构**：缓存数据多样，只要快、常用即可。还可包括页面接口结果、静态资源等

|（缓存-解决“热点读(Hotspot read)”，但“写请求(write requests)”与“非热点读”还是要访问数据库）

↓ （数据库写慢，写要锁行锁表）

**读写分离(Read-Write Splitting)**：主数据库(Primary/Master)-只负责写，从数据库(Secondary/Slave) - 只负责读。

注意：通过数据同步来保证主从数据一致

> 互联网常为读多写少场景，可以 一主多从，每个从节点各自保存一份完整的数据副本

↓ 数据量剧增，数据库的单库单表 无法保持

**分库分表 (Database Sharding / Partitioning)**：

- 垂直分库(Vertical Database Partitioning) : 按业务拆分 (用户库、商品库、订单库)
- 水平分表(Horizontal Table Partitioning) : 按规则 将一张大表拆成多张小表 (如按UID哈希)

分库分表后，使用 [ 数据库中间件 ]，来保证对应用透明 (应用不需要知道数据库层面的拆分)。

此时数据库从 单点 变成 分布式。存储和并发能力可无限扩展

↓ （全球各地用户访问速度不同、应用服务器暴露在公网危险）

**CDN(Content Delivery Network)**：全球各地部署节点，存放静态资源(html、js、css)。用户每次访问通过域名解析获取到最近的节点IP去取数据。

**反向代理(Reverse Proxy)**：位于用户和应用服务器之间，拦截公网请求，再转发给内网应用服务器。 隐藏真实服务器,做流量清洗和权限校验

↓ （传统数据库难以应对 模糊查询 、全文搜索 、多维统计）（SQL 里的 like 太慢）

**搜索引擎** (如 ElasticSearch)：利用倒排索引实现秒级搜索响应。

**NoSQL数据库** ：存储非结构化/半结构化数据,支持高并发和易扩展

> 当前系统可支持 复杂检索与分析

↓ （单体应用(Monolithic Architecture) 导致：代码耦合严重,修改全量发布、多开发冲突、无法按服务独立扩容）

采用 **分布式架构**：按业务边界拆分为独立系统（如用户系统 商品系统 订单系统），每个系统单独部署、单独发布、单独扩容。

不同系统之间需要通信，使用**RPC (Remote Procedure Call) 远程过程调用**：跨机器服务调用像调本地代码一样简单。

随着服务越多，调用链路越复杂，需要快速找到调用的目标，使用 **服务注册与发现中心 (Service Registry & Discovery)** :管理所有服务地址，新增的服务都要来注册，要如何调用直接来这里查找。

↓ （服务之间相互等待，一旦堵住整条卡死，导致雪崩效应）

**消息队列 (Message queue)**：服务间不直接等待，将消息放入队列。生产者消费者，异步处理。

- 削峰填谷 (Peak Shaving and Valley Filling)：流量突增时暂存请求,按系统能力处理
- 可靠性 ：服务故障时消息不丢失
- 服务解耦

|（分布式架构拆的不够细，比如用户系统里既有登录，又有会员、地址模块等，且不同模块使用的语言可能不一↓  样，如果其中一个模块要修改，又要导致整个系统扩容）

按照一个服务只干一件事，使用 **微服务架构 (Microservices)** ，比如登录服务、支付服务。每个服务都能 独立开发、独立发布、独立扩容，使用各自技术栈。

为了便于定位问题，要升级成 微服务体系，包含：

- 全链路追踪 (Distributed Tracing)：快速定位问题 ，定位慢服务
- 限流、熔断、降级 (Rate Limiting, Circuit Breaking & Fallback)：自动保护系统 
- 服务治理 (Service Governance)：统一监控、日志、权限

优势：极致弹性,独立扩容,故障隔离,开发效率高。可抗住千万级亿级流量

↓ （微服务数量多，从原始一两个应用变成几百个微服务，部署运维复杂）

**容器化和云原生 (Containerization & Cloud Native）**：

- Docker容器 ：把每个服务的代码、依赖配置环境全打包成一个镜像，一次打包到处运行。
- Kubernetes(K8S): 管理几百上千个容器，能进行容器编排，容器自动扩缩容、容器自动重启等 
- 云平台：不用自己搭建机房建服务器，直接租云服务器。按需付费的资源池

成为现代 弹性、自动化、高可用、能无限扩展的架构



> 没有最好的架构，只有**最适合业务**的架构
>
> 架构设计的本质:用**空间换时间**，用**复杂度换性能**
>
> 永远围绕五大目标：高性能、高可用、可伸缩、 可扩展、够安全



## 项目文件夹结构

```sh
-domain/   # 定义模型
-application/  # 编排业务
-adapter/   # 对接系统外部的东西 (如MySQL, SQlite, Web请求, )
main.py  # 组装root: 启动服务，组装整体
```

```py
# main.py  整个系统唯一知道所有具体类的地方
model_client = AnthropicClient(base_url, api_key)  # 可直接换成 OpenAIClient
session_store = JsonlSessionStore(root) 
service = AgentService(model_client, session_store, ....) 
WebApi(service).run()
```

domain设计：

> 以 Agent对话的session为例

```sh
Session
id: str 
messages: list[Message] 
# ---- 方法 ---
append(message: Message): None

UserMessage(Message)
text: str

AssistantMessage(Message) 
text: str 
tool_calls: tuple[ToolCall]

ToolCall 
id: str 
tool_name: str 
arguments: dict[str, Any]

ToolResult 
tool_call_id: str 
content: str

Tool 
name: str 
description: str 
parameters: dict[str, Any] 
# ---- 方法 ---
execute(arguments: dict[str, Any]): str

Context 
instruction: str 
tools:list[Tool] 
messages:list[Message] 
output_type:type[0]
```

application设计：需要哪些方法. (interface-依赖倒置,不局限于底层实现, 方便业务编排)

> 进行业务逻辑的编写，不用考虑底层是连接 MySQL还是 SQlite等各种中间件。

```sh
SessionStore  # 对话存储 接口 
list(): list[Session] 
save(session: Session): None 
load(session_id: str): Session

ModelClient # 模型调用 接口 
generate(context:Context[0], model_settings: ModelSettings): 0

ModelSettings 
model_id: str 
effort: Effort

AgentService 
model_client: Modelclient 
session_store:SessionStore 
assistant: Assistant 
reviewer: ToolCallReviewer 
assistant_model_settings:ModelSettings 
reviewer_model_settings: ModelSettings 
max_iterations: int 
# ---- 供前端调用的 所有方法 --- (前端的不同类型由adapter实现)
new_session(): Session 
list_session(): list[Session] 
chat(session_id: str, user_message: str): list[Message]
```

adapter：根据不同的技术中间件实现对应的接口方法。  如用 JsonL 实现对应接口

> 将具体的外部复杂 翻译成内部 应用可直接调用的 抽象业务。

```sh
JsonlSessionStore(SessionStore) 
- root: Path
list():list[Session] 
save(session: Session): None 
load(session_id: str): Session

BashTool(Tool) 
name = "bash" 
description = "执行一条 bash 命令, 返回它的输出" 
parameters = {"command":"要执行的命令"} 
execute(arguments: dict[str, Any]): str

OpenAIClient(ModelClient) 
base_url: str
api_key: str

AnthropicClient(ModelClient) 
base_url: str
api_key: str

GoogleClient(ModelClient) 
base_url: str
api_key: str

WebApi  # 网页前端: 将请求转成对 AgentService 的调用
- service: AgentService 
@post("/sessions") 
post_session() 
@get("/sessions") 
get_sessions() 
@post("/sessions/{session_id}/messages") 
post_message(session_id: str, text: str)

CliApp  # 命令行前端
- service: AgentService 
run()
```







## 微服务架构概览

API网关、服务发现、容器化：

所有请求先经过 API网关，自动分配到对应的模块。

服务发现机制 实时定位哪些服务还活着。

容器化 使用 Docker和K8S 把模块打包。

```mermaid
flowchart LR
    Client["客户端"]
    Identity["身份提供"]
    Gateway["API 网关"]
    Remote["远程服务"]

    subgraph Microservices["微服务"]
        direction TB

        S1{{"🔴"}} --- Service1["服务"]
        S2{{"🟡"}} --- Service2["服务"]
        S3{{"🟢"}} --- Service3["服务"]
        S4{{"🔵"}} --- Service4["服务"]
    end

    Client --> Identity
    Identity --> Gateway
    Client --> Gateway

    Gateway --> S1
    Gateway --> S2
    Gateway --> S3
    Gateway --> S4

    Service2 --> Remote

    classDef client fill:#ffffff,stroke:#8cb7c8,stroke-width:4px,color:#111111;
    classDef gateway fill:#349fe3,stroke:#349fe3,color:#ffffff;
    classDef service fill:#0784a5,stroke:#0784a5,color:#ffffff;
    classDef icon fill:#ffffff,stroke:#dddddd,color:#ffffff;

    class Client client;
    class Identity,Gateway,Remote gateway;
    class Service1,Service2,Service3,Service4 service;
    class S1,S2,S3,S4 icon;

    style Microservices fill:#ffffff,stroke:#1685b2,stroke-width:3px,stroke-dasharray:8 6,color:#1685b2;
```

适合微服务的场景：

1. 高并发：比如抢票秒杀，可单独扩容下单模块
2. 多团队协作
3. 快速试错，新功能快速上线



## 大数据场景 (数据仓库)

数据库把表里的每行数据紧挨着存放进磁盘里，属于**行式存储**，适合对单条数据的增删改查。

在业务中，有两种需求，这两种需求如果在同一个数据库里执行会严重阻塞：

- 交易 ：快、准、稳，每次只动几条数据
- 数据分析 ：扫描海量数据做聚合。

**数据仓库** 就是专门做 数据分析 的系统：将同类数据存放在磁盘的一起，比如订单表，按金额、下单时间不同列，各自紧挨着存储。属于 **列式存储**。方便读取某一块磁盘，即知道当天所有下单金额。

**ETL (Extract Transform Load - 抽取-转换-加载)**：把数据从数据库 转移到 数据仓库。 常见ETL工具有 Apache Spark / PySpark、Apache Flink。

- Extract：通过数据库的标准查询接口，拉取数据
- Transform：把脏数据洗干净，比如数据统一成日期格式、去重、补全
- Load：数据仓库按照 分析主题 分层存储，面向日常分析时，会加工底层的各个表格为主题宽表。比如 销售主题宽表 (将订单表 + 支付 + 商品 + 物流表 拼成一张大表)。 这样不用跨好几个表关联查询。

数仓要求 先建模再存储。无法确定用途的原始数据只能丢弃。

**数据湖**：先存储后处理 。 底层用低成本存储介质 (HDD硬盘、对象存储、磁带归档)，结构化、半结构化、非结构化数据全部原样存，不用提前定义表结构。 什么时候需要分析,什么时候再写SQL解析

> 避免 **数据沼泽**

**湖仓一体**：数据仓库查询快、数据准，但贵、装不下非结构化数据。数据湖便宜，能装，但乱,文件无管理、查得慢。 湖仓一体 就是 打通二者，让数据与元数据 无缝互通、按需流动。

所有原始数据先统一入湖，清洗转换后再做 冷热分层 （冷数据、热数据-高频访问），热数据放进数仓，保证查询速度。冷数据转移到成本更低的数据库归档。 数仓可以直接读取湖里的冷数据，冷热数据能联合计算。

**大数据**：针对海量数据的一整套完整技术体系，并非单一工具或架构。目标是 从海量数据里挖出商业价值。

要解决：

- 分布式存储：热数据存储在业务数据库 (如MySQL)，离线分析数据存储在数据仓库，原始数据存储中数据湖

  > HDFS(Hadoop Distributed File System)就是 数据湖 早期经典的底层存储介质

- 分布式计算：把全量数据拆成一个个小分片，分给多台服务器并行计算，最后聚合结果。使用 map()-计算本地分片, reduce()-汇总。 这套框架就是 `MapReduce` ，但计算过程中的中间结果也会存入磁盘，磁盘IO会拖慢速度，只适合对时效性要求不高的离线任务。

  `Spark`把中间结果放在内存里计算，提升速度，成为离线批量计算的绝对主流。

  > `MapReduce` 与 `Spark` 都是批处理，攒一批处理一批。

  `Flink`：天生的流计算框架，数据来一条就处理一条。成为主流的实时数据分析。

- 管理：

  任务调度：定时触发，工具有`Airflow`

  数据治理：保证数据的质量和安全，比如统一口径 监控异常 管控权限

- 应用：

  - 基础应用： BI报表 、数据大屏 （看日常业务数据）

  - 高级应用 ：推荐系统  、风控系统 （算法推动业务增长）

**数据中台**：并非技术，而是管理体系！核心是数据资产化和服务化。 把企业最常用的用户标签、商品指标等 加工成 标准化的数据资产，封装成API接口，让数据变成可以直接被调用的服务。

比如 市场部要做精准营销，不用自己拉数据清洗算标签，直接调用中台的用户标签API，拿到 “近30天浏览过运动鞋的男性用户列表”



## 什么是前后端

前端：用户看见的页面，如网页端、手机移动端、桌面程序

后端：给看得见的页面提供数据，与服务器打交道。（如 处理业务逻辑、处理文件、操作数据库等等，把处理好的结果数据返回给前端）

静态页面：页面数据写死。不用和后端交互。

前端根据设计稿开发页面，实现交互，对接后端。后端通过**接口**提供给前端数据。

> 1. 产品经理提供需求文档，UI 设计师提供 Figma 设计稿。前端需要了解页面有哪些功能、交互行为和接口需求。（看清楚页面的布局、尺寸、颜色、字体、间距等；切图：把设计稿中需要的图片、图标等素材导出）
>
> 2. 确定使用 React、Vue 等技术，规划路由、组件结构、状态管理和 API 接口。
> 3. 拆分组件并还原 UI：**设计稿拆成**导航栏、侧边栏、表格、弹窗等可复用组件。（哪些是公共组件、哪些是独立页面）
> 4. **实现静态页面**：编写 React/Vue 组件和 CSS，还原设计稿，暂时使用 Mock（模拟）数据。
> 5. 实现**交互和对接后端接口**：在完成一个组件后立即实现对应功能。例如完成登录表单的布局后，直接加入表单验证。把原来的模拟数据替换成真实后端接口返回的数据。
> 6. 测试与优化：检查页面还原度、响应式布局、功能正确性、性能和浏览器兼容性

一般情况，前后端代码都放在服务器 (不同的位置)

- 前端代码运行在客户端 (如你的手机app，浏览器等) 

- 后端代码运行在服务器 (如远程服务器，阿里云)


后端负责把产品背后的功能做出来，负责处理请求、管理数据，并保证系统正确、安全地运行。

> 1. 看需求：搞清楚系统需要实现什么功能，以及需要保存哪些数据。
> 2. 设计数据库：决定数据怎么存储，例如用户信息、商品价格、订单记录等。
> 3. 写**业务逻辑**：编写代码处理登录、下单、支付、库存检查等功能。
> 4. 写接口（API）：**提供接口给前端**，让前端能够获取数据、提交数据和调用功能。
> 5. 保证系统安全、稳定和高性能
> 6. 测试、部署和维护

- API 负责接收请求和返回结果，业务逻辑负责真正处理事情。
- Controller（接口层）负责接收请求，Service（业务层）负责实现业务逻辑。

DevOps：负责让开发出来的软件能够快速、自动化地部署上线。

SRE：负责让上线后的系统稳定运行，出现故障时能够快速恢复。

> 1. 搭建开发和部署环境：配置服务器、Docker、Kubernetes 等。
> 2. 建立 **CI/CD 流水线**：开发人员提交代码后，自动构建、测试和部署。
> 3. 管理基础设施：使用 Terraform 等工具**自动创建和管理**云服务器、网络等资源。
> 4. 管理不同环境：维护开发、测试和生产环境的配置。
> 5. 优化交付流程：让开发人员能够更快、更安全地发布软件。

> 1. **监控系统**：监控服务器、API 响应时间、错误率等指标。
> 2. 处理故障：服务器宕机、接口超时或数据库异常时，**快速定位问题并恢复服务**。
> 3. 提高系统可靠性：设计**自动故障恢复、容灾和高可用**方案。
> 4. 容量规划和性能优化：确保系统能够承受大量用户访问。
> 5. 制定可靠性目标：通过 SLI、SLO 等指标衡量系统是否达到可靠性要求

Java：Spring Boot

C#：ASP dot Net Core

JavaScript：Nest.js

Python：FastAPI、Django

## 前端发起一次请求的流程

发起一次 “下单” 请求： 

→ REVERSE PROXY：如 Nginx。接收用户发来的请求, 再按请求类型转给相应后端服务

→ Authentication：验证这个请求确实来自已经登录的用户.  Session-based、 JWT、 OAuth、OpenID Connect。

→ 如果是查询操作，后端会先查看缓存：

→ 操作数据库：成功把订单保存到数据库

> 一次下单, 通常还会触发好几项后续任务：
>
> 库存需要更新、仓库需要开始准备包裹、创建发货请求、发送确认邮件、让数据分析系统记录这次购买

后端会立即响应： 订单已经成功提交.

→ 剩余任务交给 Message queue：如 Kafka、RabbitMQ

> 其他服务再依次取出这些任务, 在后台完成处理.

→ 这些软件都需要一个运行环境：Docker

→ Kubernetes：自动管理分布在多台服务器上的容器

→ 使用 Cloud 厂商的存储、服务器

→CI/CD pipelines： CI- 每次改动代码, 都会自动build和测试.  CD- 自动部署到测试环境或生产环境.

如 GitHub Actions、 GitLab Cl、 Azure DevOps、 Jenkins

→ 持续监控：如 Prometheus-收集应用和基础设施的指标、 Grafana-通过仪表盘把这些指标展示









## 灰度、蓝绿、滚动发布

核心目标都是**减少停机时间**并**降低线上故障风险**

灰度发布 / 金丝雀发布 (Canary Deployment)：先让小部分真实流量或特定受众访问新版本，观察系统指标与用户反馈，确认稳定后再逐步扩大流量比例。

- 基于比例: 如先切1%流量到新版本,无异常增至10%,再到50%,最后 100%。 
- 基于特征: 通过 HTTP Header、Cookie、用户ID、地域等进行定向路由(如 先面向特定城市白名单放量)。

蓝绿发布 (Blue-Green Deployment)：准备两套完全对等的生产环境，一套对外提供服务，另一套部署新版本，验证无误后一次性全量切换。当前运行版本在**蓝色环境**，新版本部署在闲置的**绿色环境**。在绿色环境完成自动化或人工验证后，通过负载均衡器/路由网关直接将 **100% 流量从蓝切到绿**。若上线后出现严重问题，路由立即切回蓝色环境，实现**秒级回滚**。

滚动发布 (Rolling Update)：在现有集群内部逐批替换旧节点，直到所有实例全部升级为新版本。新节点启动并通过健康检测后接入流量，再继续下一批，直至 10 个节点全部升级完成（如 Kubernetes 的默认升级策略）。发布期间**新旧版本长期共存**，业务逻辑与 API 必须严格保证前后向兼容。故障回滚同样需要逐批替换，回滚耗时相对较长。



## 负载均衡

**负载均衡（Load Balancing）** 是一种将网络访问流量或计算任务分摊到多个操作单元（如服务器集群、网络节点）的技术。

| 设计维度   | 核心问题                   | 常见方案                             |
| ---------- | -------------------------- | ------------------------------------ |
| 部署位置   | 在哪里进行负载均衡？       | DNS、服务端、客户端                  |
| 网络层级   | 根据什么信息转发？         | L4、L7                               |
| 调度算法   | 如何选择目标服务器？       | Round Robin、Least Connections、Hash |
| 高可用架构 | 负载均衡器自身宕机怎么办？ | Active-Passive、Active-Active        |

常用的分配策略包括：

- **轮询**：依次分给每台服务器。
- **加权轮询**：性能更强的服务器接收更多请求。
- **最少连接**：分给当前连接数最少的服务器。
- **随机分配**：随机选择服务器。
- **哈希分配**：根据用户 IP、请求参数等固定选择服务器，常用于保持会话。

API 网关收到请求后，通过负载均衡从同一微服务的多个实例中选择一个。网关不需要固定调用某一个实例，而是选择当前合适的实例。

常见实现有 Nginx、HAProxy、LVS，以及云平台提供的负载均衡服务；在微服务系统中，也可以结合 Kubernetes Service 或服务注册与发现机制实现。



 **服务端负载均衡（Server-side Load Balancing）**：客户端不需要知道后端有多少台服务器，只需要向统一入口发送请求，由负载均衡器决定将请求转发给哪台服务器。

```
Client → Load Balancer → Server 2
```

- 优点：客户端简单、集中管理、支持健康检查、方便扩容。
- 缺点：增加一层网络转发，负载均衡器自身也需要保证高可用。
- 常见技术：Nginx、HAProxy、Envoy、AWS ALB/NLB。
- 适用场景：Web 应用、SaaS、REST API、微服务入口。



**客户端负载均衡（Client-side Load Balancing）**：客户端自己维护或获取服务实例列表，并在本地执行负载均衡算法，不需要经过独立的负载均衡代理。

```
Service A
    ↓
从服务注册中心获取实例列表
    ↓
[B1, B2, B3]
    ↓
本地负载均衡算法选择 B2
    ↓
直接请求 B2
```

- 优点：减少中间网络跳转，避免集中式转发瓶颈。
- 缺点：客户端复杂度增加，需要处理实例发现、健康状态、列表更新等问题。
- 常见技术：Spring Cloud LoadBalancer、gRPC Client-side Load Balancing、Dubbo。
- 适用场景：微服务之间的内部 RPC 调用。

**DNS 负载均衡（DNS Load Balancing）**：同一个域名可以对应多个 IP 地址，DNS 根据轮询、权重、地理位置、延迟等策略返回相应的地址。

- 优点：适合全球流量分配，不需要代理实际业务请求。
- 缺点：DNS 存在 TTL 和缓存机制，故障切换不一定即时生效，无法精确控制每次 HTTP 请求。
- 常见技术：AWS Route 53、Cloudflare DNS。
- 适用场景：跨地域部署、全球流量调度、多数据中心容灾。



| 对比维度       | L4                                                           | L7                                                           |
| -------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| 网络层级       | 传输层                                                       | 应用层                                                       |
| 调度粒度       | 通常是连接或流                                               | 可按 HTTP 请求                                               |
| 转发依据       | IP、Port、协议                                               | URL、Header、Cookie                                          |
| 理解 HTTP 内容 | 否                                                           | 是                                                           |
| 转发开销       | 通常较低                                                     | 通常较高                                                     |
| 路由灵活性     | 较低                                                         | 较高                                                         |
| WebSocket      | 支持 TCP 透传                                                | 支持协议升级转发                                             |
| 典型场景       | 数据库、TCP 服务                                             | Web、API、微服务                                             |
| 特点           | 不关心请求是 `/api/users` 还是 `/api/orders`，主要负责将网络连接或数据流分配给后端实例 | 除了选择不同服务，还可以在每个服务的实例之间继续进行负载均衡 |
| 常见技术       | LVS、AWS NLB、HAProxy TCP Mode                               | Nginx、AWS ALB、Envoy、HAProxy HTTP Mode                     |

- 对于普通 Web 应用、全栈项目、AI SaaS 系统，通常优先考虑 L7 负载均衡。



### **调度算法（Load Balancing Algorithm）：**

**1. Round Robin（轮询）**：按照顺序循环分配请求。

- 适合服务器配置相近、请求处理成本相近的场景

```
Request 1 → Server A
Request 2 → Server B
Request 3 → Server C
Request 4 → Server A
Request 5 → Server B
Request 6 → Server C
```

**2. Weighted Round Robin（加权轮询）**：根据服务器处理能力设置不同权重。

- 适合不同 CPU、内存、处理能力的服务器混合部署

```
假设服务器权重为 5 : 3 : 2，共分配 100 个请求Server A
权重 5
50%

Server B
权重 3
30%

Server C
权重 2
20%
```

**3. Least Connections（最少连接数）**：优先将新请求或连接分配给当前活跃连接数最少的服务器。

- 适合长连接、WebSocket、SSE、请求处理时间差异较大的系统。

  但连接数少不一定代表 CPU、内存或 GPU 负载低

**4.IP Hash（IP 哈希）**：根据客户端 IP 计算目标服务器

```
hash(Client IP) % ServerCount
    ↓
Server B
```

- 在服务器列表不变的情况下，同一个 IP 通常会被分配到同一台服务器。
- 缺点： NAT 环境下可能有大量用户共享一个 IP，造成负载不均；普通取模算法在扩缩容时也会产生大量重新映射。

**5. Consistent Hashing（一致性哈希）**：通过哈希环将请求和服务器映射到同一个哈希空间。

- 一致性哈希能够减少扩缩容时的数据重新映射。实际生产中通常还需要虚拟节点（Virtual Nodes）改善分布均匀性
- 适合分布式缓存、分片存储、需要请求亲和性的服务。

**6. Least Response Time（最短响应时间）**：根据后端服务器观测到的响应延迟进行动态分配，具体实现也可能结合活跃连接数等指标。

- 适合服务器性能动态变化、不同实例响应速度差异较大的场景。

**7. Random / Power of Two Choices（随机选择）**：随机选择一台服务器，或者随机选择两台服务器，再从中选择负载较低的一台。

后者被称为 P2C，能够以较低的调度成本获得不错的负载分布效果。



| 算法                 | 适用场景               |
| -------------------- | ---------------------- |
| Round Robin          | 普通无状态 Web API     |
| Weighted Round Robin | 不同性能的服务器       |
| Least Connections    | 长连接、SSE、WebSocket |
| IP Hash              | 简单会话亲和性         |
| Consistent Hashing   | 分布式缓存、存储       |
| Least Response Time  | 动态性能调度           |
| P2C                  | 大规模服务调度         |



**SPOF（Single Point of Failure，单点故障）**

假设我们部署了三台后端服务器，但是只有一台负载均衡器。如果负载均衡器宕机，即使三台后端服务器全部正常，用户也无法访问系统。

**1. Active-Passive（主备模式）**

正常情况下，只有主负载均衡器处理流量；主节点故障后，备用节点接管虚拟 IP（VIP）。

常见方案：Nginx + Keepalived + VRRP（需要网络环境支持）。

优点是架构相对简单，缺点是备用节点资源利用率低，故障切换期间可能发生连接中断。

```mermaid
flowchart TD
    C[Client] --> VIP["Virtual IP (VIP)"]

    VIP --> LB1["LB 1 · Active<br/>处理流量"]
    VIP -.-> LB2["LB 2 · Standby<br/>等待接管"]

    LB1 <-. Heartbeat .-> LB2

    LB1 --> S1[Server 1]
    LB1 --> S2[Server 2]
    LB1 --> S3[Server 3]

    classDef active fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef standby fill:#f1f5f9,stroke:#94a3b8,color:#64748b
    classDef vip fill:#dbeafe,stroke:#3b82f6,color:#1e40af

    class LB1 active
    class LB2 standby
    class VIP vip
```

**2. Active-Active（双活或多活模式）**

多个负载均衡器同时处理流量。当其中一个节点故障时，由流量调度机制将流量转移到其他健康节点。

优点是资源利用率高，可以横向扩展；缺点是流量调度、故障检测和运维更加复杂，还需要预留故障后的承载容量。

```mermaid

flowchart TD
    C[Clients] --> TD["Traffic Distribution<br/>DNS / ECMP / Anycast"]

    TD --> LB1["LB 1 · Active"]
    TD --> LB2["LB 2 · Active"]

    LB1 --> S1[Server 1]
    LB1 --> S2[Server 2]
    LB1 --> S3[Server 3]

    LB2 --> S1
    LB2 --> S2
    LB2 --> S3

    classDef active fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef distribution fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef server fill:#dbeafe,stroke:#3b82f6,color:#1e40af

    class LB1,LB2 active
    class TD distribution
    class S1,S2,S3 server
```



**单机 Session 方案在分布式环境下失效**：

假设用户第一次登录时，请求被分配到 Server A，第二次请求却被分配到 Server B，认证就失败。

有三种解决方案：

| 解决方案       | 原理                       | 局限                     |
| -------------- | -------------------------- | ------------------------ |
| Sticky Session | 同一用户尽量分配到同一实例 | 实例宕机可能丢失会话     |
| Redis Session  | 所有实例共享 Session 存储  | 增加 Redis 依赖          |
| JWT            | 所有实例均可独立验证 Token | 即时撤销和权限更新更复杂 |

现代系统通常希望实现 **Stateless Server（无状态服务器）**，让任何一台后端服务器都能够处理用户请求。

Redis Session 和 JWT 都可以帮助应用服务器实现无状态化，并不是必须使用 JWT 才能实现负载均衡。





### 实际应用

| 实现方式               | 是否需要自己编写算法          | 典型场景                                     |
| ---------------------- | ----------------------------- | -------------------------------------------- |
| 使用 Nginx、HAProxy    | 不需要，编写配置即可          | Web 后端、SaaS                               |
| 使用云厂商 ALB、NLB    | 不需要，通过控制台或 IaC 配置 | 云原生生产环境                               |
| 自己编写 Load Balancer | 需要                          | 自定义网关、RPC 框架、AI Model Gateway、面试 |

- **绝大多数业务系统不需要自己实现负载均衡器**

```mermaid
flowchart TD
    C[Client Request] --> LB[Load Balancer]
    LB --> A[获取后端实例列表]
    A --> B[过滤不健康的实例]
    B --> D{是否有可用实例}
    D -->|否| E[返回 503]
    D -->|是| F[执行负载均衡算法]
    F --> G[选择目标服务器]
    G --> H[转发请求]
    H --> I[接收服务器响应]
    I --> J[返回给客户端]
```



### Nginx

Nginx 是一个高性能、事件驱动（Event-driven）的网络服务器和反向代理软件。

> **实际项目中，使用 Nginx，主要就是编写配置文件，而不是编写 Nginx 的功能代码。**
>
> 反向代理、负载均衡、限流、缓存、连接管理等功能，Nginx 已在底层实现好了。需要做的是根据业务架构进行配置、部署、测试和维护。
>
> 真正考验的是知道**为什么这样配置、什么时候需要配置，以及出现故障后如何处理**。

它可以同时承担多种基础设施角色。

```
Web Server
静态资源

Reverse Proxy
反向代理

Load Balancer
负载均衡

TLS Termination
HTTPS 终止

HTTP Cache
响应缓存

Rate Limiter
流量限制
```

- **Nginx 将通用的网络通信能力从业务应用中抽离出来。**

| Nginx 负责 | Backend 负责   |
| ---------- | -------------- |
| HTTPS      | 用户注册登录   |
| 请求转发   | JWT 验证       |
| 负载均衡   | 业务权限校验   |
| 静态文件   | 订单与支付逻辑 |
| 基础限流   | 数据库事务     |
| 连接管理   | AI Agent 执行  |
| HTTP 缓存  | 业务数据处理   |

- **Forward Proxy（正向代理）**：代理客户端，帮助客户端访问目标服务器。目标服务器通常直接看到的是代理发起的连接。

- **Reverse Proxy（反向代理）**：代理服务器，客户端通过统一入口访问后端。客户端不需要知道后端服务器的真实地址。

- **Load Balancer（负载均衡器）**：反向代理可以进一步在多个后端实例之间分配流量。

- **API Gateway（API 网关）**：在请求代理和路由的基础上，提供更多 API 管理能力。

  ```mermaid
  flowchart TD
      C[Client] --> G[API Gateway]
      G --> A[Authentication]
      A --> R[Rate Limiting]
      R --> RT[Routing]
      RT --> S1[User Service]
      RT --> S2[Order Service]
      RT --> S3[Payment Service]
  ```

> Nginx 可以实现反向代理、负载均衡以及部分 API Gateway 功能。

**Nginx 底层工作原理**

**Master-Worker 多进程架构**：不是为每个请求创建一个线程，而是使用多个 Worker Process 配合事件循环处理大量连接。

- Master Process 负责加载配置、启动 Worker、管理进程和配置热更新。
- Worker Process 负责接收网络连接、执行 HTTP 路由、转发请求、返回响应和管理事件循环。

 **Nginx 能处理大量并发连接**：使用 Non-blocking I/O + I/O Multiplexing（非阻塞 I/O + I/O 多路复用）。

- Worker 不需要阻塞等待每个 Socket 的数据，而是可以处理其他已经就绪的网络事件。
- Linux 中通常使用 `epoll`

> 传统的 Thread-per-Connection 模型可能为每个连接分配一个线程。当连接数量增加时，线程内存和上下文切换开销也会增加。



| 命令                      | 作用               |
| ------------------------- | ------------------ |
| `nginx -v`                | 查看版本           |
| `nginx -V`                | 查看编译参数       |
| `nginx -t`                | 检查配置语法       |
| `nginx -T`                | 检查并输出完整配置 |
| `nginx -s reload`         | 重新加载配置       |
| `nginx -s quit`           | 优雅停止           |
| `nginx -s stop`           | 快速停止           |
| `systemctl status nginx`  | 查看服务状态       |
| `systemctl restart nginx` | 重启服务           |
| `systemctl reload nginx`  | 重新加载配置       |

常见目录：

| 路径                          | 用途             |
| ----------------------------- | ---------------- |
| `/etc/nginx/nginx.conf`       | 主配置文件       |
| `/etc/nginx/conf.d/`          | 子配置文件       |
| `/etc/nginx/sites-available/` | 可用站点配置     |
| `/etc/nginx/sites-enabled/`   | 已启用站点配置   |
| `/var/log/nginx/access.log`   | 访问日志         |
| `/var/log/nginx/error.log`    | 错误日志         |
| `/var/www/html/`              | 常见静态文件目录 |

```nginx
# nginx.conf
# Main Context
worker_processes auto;

events {
    worker_connections 1024;
}

http {
    include mime.types;

    upstream backend {
        server 127.0.0.1:8001;
        server 127.0.0.1:8002;
    }

    server {
        listen 80;
        server_name example.com;

        location / {
            root /var/www/html;
            index index.html;
        }

        location /api/ {
            proxy_pass http://backend;
        }
    }
}
```

```mermaid
flowchart TD
    M[Main Context] --> E[events]
    M --> H[http]
    M --> S[stream - 可选]

    H --> U[upstream]
    H --> V1[server 1]
    H --> V2[server 2]

    V1 --> L1["location /"]
    V1 --> L2["location /api/"]
    V2 --> L3["location /"]
```

| 配置块     | 作用                           |
| ---------- | ------------------------------ |
| Main       | 全局进程配置                   |
| `events`   | 网络连接与事件模型             |
| `http`     | HTTP/HTTPS 全局配置            |
| `stream`   | TCP/UDP 代理配置，需要相应模块 |
| `upstream` | 定义后端服务器集群             |
| `server`   | 定义虚拟服务器                 |
| `location` | 定义 URI 匹配及处理规则        |

**常见配置语法**

- 普通指令以分号 `;` 结束
- 变量使用 `$`：

常见内置变量：

| 变量                      | 含义                         | 示例            |
| ------------------------- | ---------------------------- | --------------- |
| `$host`                   | 请求主机名                   | example.com     |
| `$remote_addr`            | 直接连接对端 IP              | 192.0.2.10      |
| `$request_uri`            | 原始 URI，包含查询参数       | /api/users?id=1 |
| `$uri`                    | 当前规范化 URI，不含查询参数 | /api/users      |
| `$scheme`                 | 请求协议                     | https           |
| `$request_method`         | HTTP 方法                    | GET             |
| `$status`                 | 响应状态码                   | 200             |
| `$request_time`           | 请求总处理时间               | 0.125           |
| `$upstream_response_time` | 上游响应时间                 | 0.110           |
| `$upstream_addr`          | 上游服务器地址               | 127.0.0.1:8001  |



**部署静态网站：**

```nginx
server {
    listen 80;
    server_name example.com;

    root /var/www/myapp;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

| 用户请求           | Nginx 读取的文件                 |
| ------------------ | -------------------------------- |
| `/`                | `/var/www/myapp/index.html`      |
| `/style.css`       | `/var/www/myapp/style.css`       |
| `/app.js`          | `/var/www/myapp/app.js`          |
| `/images/logo.png` | `/var/www/myapp/images/logo.png` |



**使用 Nginx 实现反向代理**：

用户通过地址`http://example.com/api/users`访问，后端位于`http://127.0.0.1:8000`

```nginx
server {
    listen 80;
    server_name example.com;

    location /api/ {
        proxy_pass http://127.0.0.1:8000;
    }
}
```

```mermaid
sequenceDiagram
    participant C as Client
    participant N as Nginx :80
    participant B as FastAPI :8000

    C->>N: GET /api/users
    N->>B: GET /api/users
    B-->>N: 200 OK + JSON
    N-->>C: 200 OK + JSON
```

- Nginx 在这里接收客户端请求，再向后端建立或复用连接。

  从网络角度看，客户端与 Nginx、Nginx 与 Backend 是两段独立的通信。



**proxy_pass 的斜杠问题**：

两种写法：

```
location /api/ {
    proxy_pass http://backend;
}
location /api/ {
    proxy_pass http://backend/;
}
```

| 客户端请求     | 不带斜杠       | 带斜杠     |
| -------------- | -------------- | ---------- |
| `/api/users`   | `/api/users`   | `/users`   |
| `/api/orders`  | `/api/orders`  | `/orders`  |
| `/api/v1/chat` | `/api/v1/chat` | `/v1/chat` |

**转发 HTTP Headers**

```nginx
location /api/ {
    proxy_pass http://127.0.0.1:8000;

    proxy_http_version 1.1;

    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;

    proxy_set_header X-Forwarded-For
        $proxy_add_x_forwarded_for;

    proxy_set_header X-Forwarded-Proto $scheme;
}
```

后端从 TCP 连接直接看到的对端可能是 Nginx，而不是真实用户。

| Header              | 用途                       |
| ------------------- | -------------------------- |
| `Host`              | 保留请求域名               |
| `X-Real-IP`         | 传递 Nginx 识别的客户端 IP |
| `X-Forwarded-For`   | 传递代理链 IP 信息         |
| `X-Forwarded-Proto` | 传递原始请求协议           |



**Location 路由匹配机制**：Nginx 根据 `location` 判断如何处理不同的请求

```nginx
# 精确匹配
location = /health {
    return 200 "OK";
}

# 普通前缀匹配
location /api/ {
    proxy_pass http://backend;
}

# 优先前缀匹配
location ^~ /assets/ {
    root /var/www/frontend;
}

# 区分大小写的正则匹配
location ~ \.php$ {
    # PHP handling
}

# 不区分大小写的正则匹配
location ~* \.(jpg|png|gif)$ {
    expires 7d;
}
```

| 匹配符号 | 含义                         |
| -------- | ---------------------------- |
| `=`      | Exact Match                  |
| 无符号   | Prefix Match                 |
| `^~`     | 优先前缀匹配                 |
| `~`      | Case-sensitive Regex         |
| `~*`     | Case-insensitive Regex       |
| `@`      | Named Location，内部跳转使用 |

```mermaid
flowchart TD
    A[收到 HTTP 请求] --> B{精确匹配 = ?}
    B -->|是| C[使用精确匹配]
    B -->|否| D[寻找最长前缀]
    D --> E{最长前缀使用 ^~ ?}
    E -->|是| F[使用该前缀]
    E -->|否| G[按配置顺序检查正则]
    G --> H{存在匹配正则?}
    H -->|是| I[使用第一个匹配正则]
    H -->|否| J[使用之前找到的最长前缀]
```



Nginx **默认使用加权轮询**，当所有服务器权重相同时，相当于普通轮询。

```nginx
upstream backend_cluster {
    server 127.0.0.1:8001 weight=5;
    server 127.0.0.1:8002 weight=3;
    server 127.0.0.1:8003 weight=2;
}

# 轮询:
upstream backend_cluster {
    server 127.0.0.1:8001;
    server 127.0.0.1:8002;
    server 127.0.0.1:8003;
}

server {
    listen 80;

    location / {
        proxy_pass http://backend_cluster;
    }
}
```

**Least Connections**：

```nginx
upstream backend_cluster {
    least_conn;

    server 127.0.0.1:8001;
    server 127.0.0.1:8002;
    server 127.0.0.1:8003;
}

# IP Hash
upstream backend_cluster {
    ip_hash;

    server 127.0.0.1:8001;
    server 127.0.0.1:8002;
    server 127.0.0.1:8003;
}
```

- IP Hash 同一个客户端 IP 尽量访问同一个后端实例
- 不建议为了保存登录状态而过度依赖 IP Hash。使用共享 Redis Session 或 JWT 通常更有利于后端水平扩容

**Consistent Hashing**

```nginx
upstream backend_cluster {
    hash $request_uri consistent;

    server 127.0.0.1:8001;
    server 127.0.0.1:8002;
    server 127.0.0.1:8003;
}
```



**Backend 的主备机制**

```nginx
upstream backend_cluster {
    server 127.0.0.1:8001;
    server 127.0.0.1:8002;

    server 127.0.0.1:8003 backup;
}
```

- 当主要服务器均不可用时，备用服务器可以接管流量

**Health Check**

```nginx
upstream backend_cluster {
    zone backend_cluster 64k;

    server 127.0.0.1:8001
        max_fails=3 fail_timeout=10s;

    server 127.0.0.1:8002
        max_fails=3 fail_timeout=10s;

    server 127.0.0.1:8003
        max_fails=3 fail_timeout=10s;
}
```

- 假设 Server 2 在 10 秒内出现了达到配置阈值的通信失败，Nginx 可以暂时认为该服务器不可用

| 类型                 | 工作方式                       |
| -------------------- | ------------------------------ |
| Passive Health Check | 根据真实业务请求的失败情况判断 |
| Active Health Check  | 定时主动请求后端 `/health`     |

上面的 `max_fails` 和 `fail_timeout` 是被动健康检查。



**Retry 与 Failover**

```nginx
location /api/ {
    proxy_pass http://backend_cluster;

    proxy_connect_timeout 3s;
    proxy_send_timeout 30s;
    proxy_read_timeout 30s;

    proxy_next_upstream
        error timeout http_502 http_504;

    proxy_next_upstream_tries 2;
    proxy_next_upstream_timeout 5s;
}
```

- 假设 Server 1 无法建立连接，Nginx 可以尝试其他实例
- Nginx 默认对已经发送的非幂等请求有重试限制 (如果支付请求已经被 Server 1 执行，只是响应在网络中丢失，再向 Server 2 重试就可能产生重复支付)



**Nginx 支持 WebSocket**

```nginx
# 放在 http context 中
map $http_upgrade $connection_upgrade {
    default upgrade;
    '' close;
}

server {
    listen 80;

    location /ws/ {
        proxy_pass http://backend_cluster;

        proxy_http_version 1.1;

        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;

        proxy_read_timeout 3600s;
        proxy_send_timeout 3600s;
    }
}
```

**SSE（Server-Sent Events）**

```nginx
location /api/chat/stream {
    proxy_pass http://backend_cluster;

    proxy_http_version 1.1;
    proxy_set_header Connection "";

    proxy_buffering off;
    proxy_cache off;

    proxy_read_timeout 300s;
    proxy_send_timeout 300s;

    gzip off;
}
```

- `roxy_buffering off` 控制响应缓冲。
- `proxy_request_buffering off` 控制客户端请求体缓冲，两者不是一回事。
- `proxy_read_timeout` 是相邻读取操作之间的超时，不是整个 Agent 任务的最大执行时间。



**Rate Limiting（请求限流）**

限制每个 IP 平均每秒最多 10 个请求。

```nginx
http {
    limit_req_zone $binary_remote_addr
        zone=api_limit:10m
        rate=10r/s;

    server {
        listen 80;

        location /api/ {
            limit_req zone=api_limit
                burst=20 nodelay;

            limit_req_status 429;

            proxy_pass http://backend_cluster;
        }
    }
}
```

| 参数                   | 含义                       |
| ---------------------- | -------------------------- |
| `$binary_remote_addr`  | 使用客户端 IP 作为限流 Key |
| `zone=api_limit:10m`   | 分配共享内存区域           |
| `rate=10r/s`           | 平均处理速率               |
| `burst=20`             | 允许一定数量的超额突发请求 |
| `nodelay`              | 突发额度内不额外延迟       |
| `limit_req_status 429` | 超出限制时返回 429         |

- `limit_req` 使用 Leaky Bucket（漏桶）方法进行请求速率控制

**Connection Limiting（并发连接限制）**

```nginx
limit_conn_zone $binary_remote_addr
    zone=conn_limit:10m;

server {
    listen 80;

    location /api/ {
        limit_conn conn_limit 20;

        limit_conn_status 429;

        proxy_pass http://backend_cluster;
    }
}
```

| 限制类型         | 限制对象                 |
| ---------------- | ------------------------ |
| Rate Limit       | 单位时间内的请求数量     |
| Connection Limit | 同时处理的连接或请求数量 |
| Token Limit      | LLM Token 使用量         |
| Quota            | 用户或租户的累计使用额度 |

- Nginx 的 IP 限流不能完全替代 AI SaaS 的用户级、租户级、Token 级限流



**静态资源缓存**

```nginx
location /assets/ {
    root /var/www/frontend;

    expires 365d;

    add_header Cache-Control "public, immutable";
}
```

**Reverse Proxy Cache**

```nginx
http {
    proxy_cache_path /var/cache/nginx
        levels=1:2
        keys_zone=api_cache:10m
        max_size=1g
        inactive=60m
        use_temp_path=off;

    server {
        listen 80;

        location /api/public/ {
            proxy_pass http://backend_cluster;

            proxy_cache api_cache;
            proxy_cache_valid 200 60s;

            proxy_cache_bypass
                $http_authorization $http_cookie;

            proxy_no_cache
                $http_authorization $http_cookie;

            proxy_cache_lock on;

            add_header X-Cache-Status
                $upstream_cache_status;
        }
    }
}
```

**Upstream Keepalive**

```nginx
upstream backend_cluster {
    server 127.0.0.1:8001;
    server 127.0.0.1:8002;

    keepalive 32;
}

server {
    listen 80;

    location /api/ {
        proxy_pass http://backend_cluster;

        proxy_http_version 1.1;
        proxy_set_header Connection "";
    }
}
```

- 连接复用可以避免每次请求都重新建立 TCP 连接。
- `keepalive 32` 指每个 Worker 缓存的空闲上游连接数量



**Nginx 常见错误与生产排障**

| 状态码 | 常见原因                           |
| ------ | ---------------------------------- |
| 400    | 请求格式错误                       |
| 403    | 文件权限或访问规则                 |
| 404    | 路由错误或文件不存在               |
| 413    | 请求体超过限制                     |
| 429    | 触发限流                           |
| 499    | 客户端提前关闭连接，Nginx 日志状态 |
| 500    | 内部错误                           |
| 502    | 上游连接失败或响应无效             |
| 503    | 服务不可用、过载或相关配置         |
| 504    | 等待上游响应超时                   |

- 例如，FastAPI 根本没有启动，Nginx 连接 `127.0.0.1:8000` 失败，通常会返回 502。
- 如果 FastAPI 已经收到请求，但数据库查询或 LLM 调用长时间没有响应，则可能返回 504。

**生产排障：**

```mermaid
flowchart TD
    A[用户报告 API 不可用] --> B[检查 Nginx 日志]
    B --> C[检查 Nginx 配置 nginx -t]
    C --> D[检查 Backend 是否运行]
    D --> E[从 Nginx 所在环境 curl Backend]
    E --> F{Backend 可访问?}
    F -->|否| G[检查端口 DNS 网络 防火墙]
    F -->|是| H[检查路径 Header Timeout]
    H --> I[检查 Backend Logs]
    I --> J[检查 DB Redis LLM 等依赖]
```













## Cookie、Session 与 JWT

**Cookie**：网站通过浏览器**保存在用户设备（如 浏览器）上**的一小段数据，用来记住用户的身份、状态、偏好等信息。

```sh
# 以键值对（Key-Value）的形式
session_id=abc123xyz
language=zh-CN  # 语言偏好
theme=dark   # 深色模式设置
```

- 浏览器以后发送的每一个请求都会自动附上这个Cookie

```mermaid
sequenceDiagram
    participant B as 你的浏览器
    participant S as 网站服务器

    B->>S: ① 输入账号密码，登录网站
    S-->>B: ② 登录成功，返回 Cookie
    Note over B: 浏览器保存 Cookie
    B->>S: ③ 再次访问，自动携带 Cookie
    Note over S: 验证 Cookie，识别用户身份
    S-->>B: ④ 返回网页，无需重新登录
```

> HTTP 协议本身是**无状态的（Stateless）**，服务器默认不会记住上一次请求是谁发出的。
>
> 服务器如何知道这四次请求来自同一个已登录的用户？一种常见解决方案就是 Cookie + Session
>
> | 用途         | 实际例子                           |
> | ------------ | ---------------------------------- |
> | 保持登录状态 | 关闭网页后重新打开，不需要再次登录 |
> | 保存购物车   | 下次访问时还能看到之前添加的商品   |
> | 保存个人偏好 | 语言、字体、深色模式               |
> | 网站数据统计 | 统计访问次数、浏览行为             |
> | 广告追踪     | 根据浏览记录推荐相关广告           |
>
> - **必要 Cookie**：登录、安全、购物车等基本功能。
> - **功能 Cookie**：记住语言、界面等个人偏好。
> - **分析 Cookie**：统计网站访问和使用情况。
> - **广告 Cookie**：追踪浏览行为，用于个性化广告

**Session (会话)**：**服务器保存**和管理用户在一段时间内的访问状态。

> Session可以存在 服务器内存、文件系统、MySQL、Redis等中。 （占用服务器存储）
>
> 如果是分布式场景，通常使用 Redis 共享 Session，让所有服务器都从 Redis 中查询 Session。但会增加网络查询、共享存储资源以及基础设施依赖。

```sh
# 服务器 Session 存储  (通过不同的 Session ID 区分不同的用户会话)
session_id=abc123:
user_id: 1001   # 后端知道了当前请求来自用户 1001，可以执行数据库查询
username: Alice
logged_in: true
cart: 手机

session_id=xyz456:
user_id: 1002
username: Bob
logged_in: true
cart: 电脑
```

- 整个过程中，浏览器只需要保存 Session ID，具体的用户会话信息则保存在服务器端。
- 发起请求携带的cookie中会有session_id

```mermaid
sequenceDiagram
    participant B as 浏览器
    participant S as 服务器
    participant D as Session存储

    B->>S: 输入账号和密码
    Note over S: 验证账号密码
    S->>D: 创建Session，保存用户信息
    D-->>S: Session ID = abc123
    S-->>B: Set-Cookie: session_id=abc123
    Note over B: 保存Cookie
    B->>S: 访问购物车，携带Cookie
    S->>D: 根据abc123查找Session
    D-->>S: 返回用户信息
    S-->>B: 返回该用户的购物车
```

> **Session 失效：**
>
> - 用户主动退出登录。
> - 超过服务器设定的会话有效期。
> - 服务器主动销毁 Session。
>
> 如果浏览器删除了 Cookie，通常就无法再找到对应的 Session，但服务器中的 Session 不一定立即被删除。

类比：

| 酒店中的事物           | 互联网中的概念 |
| ---------------------- | -------------- |
| 客人                   | 用户           |
| 酒店                   | 服务器         |
| 房卡                   | Cookie         |
| 房卡上的唯一编号       | Session ID     |
| 酒店保存的入住登记信息 | Session        |
| 退房                   | 销毁 Session   |
| 房卡过期               | 登录凭证失效   |

**JWT（JSON Web Token）：** 常用于用户身份认证和授权。

客户端 (浏览器) 保存 Token。

> JWT 的出现主要是为了满足分布式系统、微服务架构和跨系统认证等场景的需求。
>
> - JWT 可以实现 无状态认证（Stateless Authentication）：在多台服务器的本地验证JWT。
> - JWT 的 Payload 可以包含用户信息，即用户的 ID、用户名、角色、有效期等数据，而不是仅保存在服务器上。 （普通签名 JWT 的内容是可读的，签名不等于加密）

```mermaid
sequenceDiagram
    participant B as 客户端
    participant S as 服务器

    B->>S: 输入账号和密码
    Note over S: 验证账号密码
    Note over S: 生成并签名JWT
    S-->>B: 返回JWT
    Note over B: 保存JWT
    B->>S: 再次访问，携带JWT
    Note over S: 验证签名和有效期
    Note over S: 获取用户身份信息
    S-->>B: 返回请求的数据
```

- 服务器可以直接验证 JWT，而不必每次都查询 Session 存储。
- 客户端通常通过 HTTP 请求头携带 JWT： `Authorization: Bearer eyJhbGciOiJIUzI1NiIs...`

常见的签名 JWT 由三个部分组成：

- Header（头部）：描述 Token 类型和签名算法。

- Payload（载荷）：保存需要传递的用户信息和声明（Claims）

  ```sh
  {
      "sub": "1001",   # 主体标识，例如用户 ID
      "username": "Alice",   # 用户名，自定义字段
      "role": "admin",       # 用户角色.  后端根据role来看请求是否被允许执行
      "iat": 1796000000,    # Token 签发时间
      "exp": 1796003600     # Token 过期时间
  }
  ```

  > Header 和 Payload 使用 Base64URL 编码。

- Signature（签名）：验证 JWT 是否被篡改

认证对比：

```mermaid
flowchart LR
    subgraph Session认证
        A[客户端] -->|Session ID| B[服务器]
        B -->|查询会话| C[(Redis或数据库)]
        C -->|用户信息| B
    end
    subgraph JWT认证
        D[客户端] -->|JWT| E[服务器]
        E --> F[验证签名和声明]
        F --> G[获取用户信息]
    end
```

常见认证技术方式：

```mermaid
flowchart TD
    A[Web身份认证] --> B[Session认证]
    A --> C[JWT认证]
    B --> D[Cookie存储Session ID]
    C --> E[Cookie存储JWT]
    C --> F[Authorization请求头携带JWT]
```

| 应用场景                   | 推荐方案                          |
| -------------------------- | --------------------------------- |
| 普通网站                   | Cookie + Session                  |
| 多服务器 Web 应用          | Redis + Session 或 JWT            |
| 前后端分离项目             | Session 或 JWT                    |
| 微服务架构                 | JWT 常较方便                      |
| 跨系统身份认证             | OAuth 2.0 / OIDC，常配合 JWT      |
| 需要立即撤销登录权限的系统 | Session 或带状态检查的 Token 方案 |



## 容灾

RTO：关注系统可用性，“多久能恢复”

RPO：关注数据完整性，“丢了多久的数据”

同城容灾：

- 同城冷备
- 同城热备

同城双活

两地三中心

容灾演练

异地双活





## 中间件Middleware

中间件的价值，就是将复杂、通用的技术问题封装成可复用的基础设施能力。

| 中间件        | 底层能力已经实现     | 你需要做什么               |
| ------------- | -------------------- | -------------------------- |
| Nginx         | 代理、负载均衡       | 配置                       |
| Redis         | 内存存储、数据结构   | 配置 + SDK                 |
| Kafka         | 消息存储、分区、副本 | 配置 + Producer / Consumer |
| RabbitMQ      | 消息路由、投递       | 配置 + SDK                 |
| PostgreSQL    | 存储引擎、事务、索引 | SQL + ORM                  |
| Elasticsearch | 倒排索引、搜索       | Mapping + Query            |
| Kubernetes    | 容器调度、服务编排   | YAML + API                 |
| Prometheus    | 指标采集、时序存储   | 配置 + Metrics             |
| Grafana       | 数据可视化           | Dashboard 配置             |
| Temporal      | Durable Execution    | Workflow + Activity 代码   |
| Kong          | API 网关             | 配置 + 插件                |



## API Gateway

路由、鉴权、限流、熔断、控制平面与数据平面









## **可观测性（Observability）**

上线之后，用户突然反馈系统变慢了。如果没有可观测性，你只能登录服务器、查看日志、猜测问题、尝试重启服务。而成熟的工程师会根据数据缩小故障范围，再定位根因。

**可观测性的三大支柱**

- **Metrics（指标）**：系统现在的运行状态如何？

  QPS、CPU、内存、错误率、P99 延迟、队列长度

  常用工具：Prometheus

- **Logs（日志）**：具体发生了什么错误？

  异常堆栈、SQL 执行失败、业务错误、请求日志

  常用工具：Loki、ELK

- **Traces（链路追踪）**：一个请求经过了哪些服务，时间消耗在哪里？

  API → Auth → Order Service → Database

  常用工具：OpenTelemetry、Jaeger、Tempo

Grafana 则作为统一的可视化与分析平台，将这三类数据整合起来。

排障思路：**Metrics 发现问题 → Traces 定位问题范围 → Logs 分析具体原因 → Metrics 验证修复效果。**



 **Prometheus：负责采集、存储和查询监控指标**

Prometheus 是一个开源监控系统和时序数据库（Time Series Database）。

它提供一种专门的查询语言：**PromQL（Prometheus Query Language）**。

```sql
# 根据最近五分钟的计数器变化，计算每秒请求速率
rate(http_requests_total[5m])
```

Prometheus 通常采用主动拉取模式 (Pull Model)。

```mermaid
sequenceDiagram
    participant P as Prometheus
    participant A as Backend API
    participant G as Grafana

    loop Every 15 seconds
        P->>A: GET /metrics
        A-->>P: Current Metrics
        Note over P: Store time series data
    end

    G->>P: PromQL Query
    P-->>G: Time series results
    Note over G: Render Dashboard
```

例如每隔 15 秒采集一次。这个过程叫作 **Scraping**。



**Grafana：负责展示、分析和告警**

Grafana 可以连接 Prometheus 等数据源，将指标转换成可视化 Dashboard。



| 对比         | Prometheus           | Grafana                  |
| ------------ | -------------------- | ------------------------ |
| 核心定位     | 指标监控系统         | 可视化与分析平台         |
| 采集 Metrics | 支持                 | 通常由外部组件负责       |
| 存储 Metrics | 支持                 | 通常依赖数据源           |
| 查询语言     | PromQL               | 取决于数据源             |
| Dashboard    | 基础查询界面         | 核心功能                 |
| 告警         | Rules + Alertmanager | Grafana Alerting         |
| 数据来源     | 应用、Exporter 等    | Prometheus、Loki、SQL 等 |



不是所有基础设施都原生提供 Prometheus 格式的指标。

因此，使用 Exporter （指标导出器）获取指标并转换为 Prometheus 可以采集的格式:

| 监控对象       | 常用组件                      |
| -------------- | ----------------------------- |
| Linux 服务器   | Node Exporter                 |
| Docker 容器    | cAdvisor                      |
| PostgreSQL     | Postgres Exporter             |
| MySQL          | MySQL Exporter                |
| Redis          | Redis Exporter                |
| Nginx          | Nginx Prometheus Exporter     |
| Kafka          | Kafka Exporter / JMX Exporter |
| Kubernetes     | kube-state-metrics、kubelet   |
| 网站可用性     | Blackbox Exporter             |
| 自己开发的 API | Prometheus Client SDK         |

- 不需要自己开发这些 Exporter，大部分情况下直接部署并配置即可。



**应该监控什么:**

- **RED 用于监控服务，USE 用于监控资源，Four Golden Signals 用于整体系统健康评估。**

**Google SRE 的四大黄金指标（Four Golden Signals）**

| 指标       | 含义             | 典型监控项            |
| ---------- | ---------------- | --------------------- |
| Latency    | 请求处理延迟     | P50、P95、P99         |
| Traffic    | 系统流量         | QPS、RPS              |
| Errors     | 系统错误         | 5xx、Timeout、失败率  |
| Saturation | 系统资源饱和程度 | CPU、连接池、队列积压 |

**RED Method：监控业务服务**

- 适合 API、微服务、RPC 服务。

| 指标     | 含义         |
| -------- | ------------ |
| Rate     | 每秒请求数量 |
| Errors   | 请求失败率   |
| Duration | 请求处理耗时 |

**USE Method：监控基础设施**

- 适合服务器、数据库、磁盘、网络等资源。

| 指标        | 含义         |
| ----------- | ------------ |
| Utilization | 资源使用率   |
| Saturation  | 资源饱和程度 |
| Errors      | 资源错误数量 |

例如数据库连接池：

- Utilization：当前使用了多少连接。
- Saturation：有多少请求正在等待连接。
- Errors：有多少请求因为获取连接超时而失败。



大型分布式系统中，一个请求可能需要调用多个下游服务，尾部延迟（Tail Latency）的问题还可能被进一步放大。因此在系统设计中，通常使用 P95、P99 定义延迟目标，而不是只使用 Average Latency。



**四种指标类型：**

| 类型      | 特点                         | 应用场景                      |
| --------- | ---------------------------- | ----------------------------- |
| Counter   | 累计增加，进程重启时可能重置 | 请求总数、错误总数            |
| Gauge     | 可以增加或减少               | CPU、内存、在线用户、队列长度 |
| Histogram | 按区间统计观测值             | 请求延迟、任务执行时间        |
| Summary   | 客户端计算分位数等统计值     | 特定实例的延迟统计            |



**场景一：流量上涨，API 响应越来越慢**

排查步骤：

1. 查看 QPS 是否突然上涨。
2. 查看 P95、P99 和错误率。
3. 查看各个 Backend 实例的 CPU、内存和并发请求数。
4. 查看数据库、Redis、下游服务是否也出现饱和。
5. 使用 Profiling 或 Tracing 判断具体 CPU 热点和耗时位置。
6. 确认瓶颈后进行扩容、限流或代码优化。

如果确认是 Backend CPU 饱和，且下游还有足够容量，可以通过 Horizontal Scaling 增加实例。

但如果瓶颈在数据库，增加 Backend 实例反而可能让数据库更加不堪重负。



**场景二：CPU 很低，但是 API 很慢**

考虑：

- 数据库连接池耗尽。
- 慢 SQL 导致连接长时间无法释放。
- 数据库事务持有锁。
- 连接泄漏。
- 下游 I/O 阻塞。

进一步使用 PostgreSQL 的 `pg_stat_activity`、`pg_stat_statements`、`EXPLAIN ANALYZE` 等工具分析。

优化方式可能包括增加索引、缩短事务、消除 N+1 查询、优化连接池、引入缓存等。

Prometheus 帮助你发现**瓶颈所在的资源**，但具体 SQL 为什么慢，还需要数据库诊断工具。



**场景三：Redis 缓存失效导致数据库压力暴涨**

典型的分布式级联故障（Cascading Failure）。

监控指标之间的变化关系能够帮助你识别这类问题。

解决方式包括 TTL Jitter、Singleflight、缓存预热、限流、Retry Backoff 等，但需要根据实际根因选择。



**场景四：消息队列积压**

API 响应速度可能完全正常，但异步任务已经出现严重积压。

需要监控：

- Queue Depth / Consumer Lag。
- Producer Throughput。
- Consumer Throughput。
- Oldest Message Age。
- Task Failure Rate。
- Retry / DLQ Count。



## 自动告警 Alertmanager

Grafana Dashboard 是给工程师主动查看的。

但是工程师不可能 24 小时盯着 Dashboard，因此还需要自动告警。

Prometheus 负责判断是否满足告警条件，Alertmanager 负责告警分组、去重、抑制、静默以及通知路由。

也可以使用 Grafana Alerting 作为告警方案。

当 API P99 延迟持续五分钟超过 500ms 时触发告警：

```
groups:
  - name: backend-alerts
    rules:
      - alert: HighAPILatency

        expr: |
          histogram_quantile(
            0.99,
            sum by (le) (
              rate(http_request_duration_seconds_bucket[5m])
            )
          ) > 0.5

        for: 5m

        labels:
          severity: warning

        annotations:
          summary: "High API P99 latency"
          description: "P99 exceeds 500ms for 5 minutes."
```

- 短暂的延迟波动不触发该规则，持续异常才触发告警，减少 Alert Fatigue（告警疲劳）

常见的告警条件示例：

| 指标           | 示例阈值         | 级别     |
| -------------- | ---------------- | -------- |
| API Error Rate | 持续超过 1%      | Warning  |
| API Error Rate | 持续超过 5%      | Critical |
| P99 Latency    | 持续超过 500ms   | Warning  |
| CPU            | 持续超过 85%     | Warning  |
| Disk Usage     | 超过 90%         | Critical |
| DB Pool        | 持续接近耗尽     | Warning  |
| Queue Lag      | 超过业务容忍范围 | Warning  |
| Service Down   | 持续采集失败     | Critical |



| 概念 | 含义             | 示例                       |
| ---- | ---------------- | -------------------------- |
| SLI  | 实际衡量指标     | 请求成功率                 |
| SLO  | 内部服务质量目标 | 每月请求成功率 ≥ 99.9%     |
| SLA  | 对客户的服务承诺 | 未达到约定可用性时给予补偿 |

先定义非功能需求：

- Availability SLO：99.9%。
- Latency SLO：99% 的正常请求在 500ms 内完成。
- Durability：根据业务数据要求制定。

然后在 Observability 部分说明，如何通过 Prometheus 采集 SLI，使用 Grafana 观察是否满足 SLO，并配置告警。



 AI 特有的监控。

| 监控指标               | 目的                   |
| ---------------------- | ---------------------- |
| LLM Request Rate       | 模型调用量             |
| TTFT                   | 首个 Token 响应时间    |
| Tokens per Second      | 生成速度               |
| Input / Output Tokens  | Token 消耗             |
| LLM API Error Rate     | 模型供应商稳定性       |
| LLM Cost               | 模型调用成本           |
| Agent Task Duration    | Agent 任务执行时间     |
| Agent Success Rate     | 任务成功率             |
| Tool Call Failure Rate | 工具执行可靠性         |
| Agent Step Count       | 发现异常循环或过度调用 |
| RAG Retrieval Latency  | 检索性能               |
| Queue Waiting Time     | 异步任务等待时间       |
| Fallback Rate          | 模型降级频率           |

开发了一个 Multi-Agent 系统，发现成本突然增加了五倍。

通过指标发现：

Token 消耗上涨 → Agent Step Count 上涨 → Tool Call Failure Rate 上涨。

再通过 Trace 和日志确认，可能是某个工具持续执行失败，导致 Agent 反复重试。

解决方案可能是限制 Max Steps、Token Budget、Retry Budget、执行超时，以及增加工具调用的幂等控制。





## Bitter lesson

**“The Bitter Lesson”（苦涩的教训）** 是强化学习之父 **Rich Sutton** 在 2019 年发表的一篇极其著名的短文，如今几乎成了整个大模型与 AI 行业的“第一性原理”。

> 精准预言了后来的 **Scaling Laws（缩放定律）** 和 **推理模型（如 o1、DeepSeek-R1）** 的爆发。

概括：**在 AI 过去 70 年的发展史中，能够充分利用算力的通用方法（搜索与学习），最终总会以压倒性优势战胜依赖人类领域知识的精巧设计。**

**核心结论：**

1. 放弃把“我们人类怎么想”塞进 AI，而是应该只构建能够“发现规律的方法”——也就是 **搜索（Search）** 和 **学习（Learning）** 这两个能够随算力无限扩展的通用元方法。
2. 承认智能和世界的复杂性远超人类的直觉，不要试图用几条简单的规则去框住它。



反思 Agent 架构：

- **过度设计的 Workflow 正在被淘汰：** 以前大家喜欢写极其复杂的 Multi-Agent 状态机、写几千字极其死板的 Prompt 规则去“教”模型怎么做任务；但每当基座模型变强一代（或者经过强化学习训练了原生的工具调用和长程规划能力），那些精巧的手工编排往往就过时了。
- **Agent Infra 的正确发力点：** 既然模型能力会不断泛化，Infra 层就不应该去“替模型做决策”，而应该给模型提供**更通用、更可靠的运行环境**（比如高并发沙箱、标准的工具协议、持久化状态恢复、以及用于强化学习的自动评测环境），把“怎么解决任务”交给模型自己的搜索和学习能力。

**长期看，Bitter Lesson 一定会兑现。** 那些把人类思维拆得很细的“重编排”（比如强行划分 5 个角色互相开会、写几千字极其死板的 CoT 引导词、用硬编码状态机替模型做每一步决策），本质上都是在向系统注入“人类先验知识”。一旦基座模型通过强化学习（RL）具备了更强的原生规划和长程工具调用能力，这些精巧的手工规则不仅多余，反而会限制模型的上限。

**短期看，Workflow 是工程落地的必要妥协。** 生产环境有严格的确定性、延迟、成本和合规要求（SLA）。在当前模型还存在幻觉和长程注意力衰减的阶段，Workflow 充当的是“脚手架（Scaffolding）”——用来兜底当前模型能力的不足。

做‘薄编排、厚环境’（Thin Orchestration, Thick Environment）的架构——把决策的自由度逐步还给模型，把确定性、安全性和可观测性牢牢掌握在 Infra 层。

**看任务的“确定性”与“容错率”：**

- **确定性高、合规要求严的链路（如金融审批、标准客服 SOP）：** 用 **Workflow**。把确定性的业务逻辑留在代码层，只在需要语义理解、信息提取的节点调用 LLM。
- **开放式、长程探索型任务（如 Coding Agent、Deep Research、复杂故障排查）：** 用 **Autonomous Agent**。因为路径无法穷举，强行画 DAG 图反而会导致系统极其脆弱，不如把规划权交给模型，让它在循环（Loop）里自主试错。

**“可拆卸”的脚手架思维：** 在写代码时，把业务逻辑和引导模型的“补丁代码”解耦。每当新模型发布，应该主动去**删减**那些为了弥补旧模型缺陷而写的复杂 Prompt 和路由规则，而不是不断往上叠床架屋。



> “既然模型越来越聪明，我们不应该在‘替模型思考’上做重度投入，而应该把重心放在‘为模型提供高确定性的执行环境和反馈闭环’上。”

具体可以落到三个顺应 Bitter Lesson 的 Infra 建设点：

1. **更强的运行时与容错（Runtime & Durable Execution）：** 模型越自主，运行的步数就越长（可能连续执行几十分钟、调用几十次工具）。这反而对底层的**状态持久化（Checkpoint）、断点续传、超时控制和成本熔断**提出了更高要求。
2. **安全、低延迟的执行环境（Sandbox & Protocol）：** 自主 Agent 需要通过真实环境反馈来修正自己（比如写完代码跑单测看报错）。提供毫秒级启动的隔离沙箱、标准化的工具协议（如 MCP），就是给模型提供“搜索与试错”的物理世界接口。
3. **可验证的评测与数据闭环（Eval & Environment for RL）：** Bitter Lesson 的核心是“搜索 + 学习”。未来的 Agent Infra 不仅是运行环境，也是**强化学习的训练环境**。谁能构建出高保真、可自动验证结果（Verifiable Rewards）的评测集和沙箱环境，谁就能反哺模型变强。
