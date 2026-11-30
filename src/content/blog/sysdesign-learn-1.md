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

常用的分配策略包括：

- **轮询**：依次分给每台服务器。
- **加权轮询**：性能更强的服务器接收更多请求。
- **最少连接**：分给当前连接数最少的服务器。
- **随机分配**：随机选择服务器。
- **哈希分配**：根据用户 IP、请求参数等固定选择服务器，常用于保持会话。

API 网关收到请求后，通过负载均衡从同一微服务的多个实例中选择一个。网关不需要固定调用某一个实例，而是选择当前合适的实例。

常见实现有 Nginx、HAProxy、LVS，以及云平台提供的负载均衡服务；在微服务系统中，也可以结合 Kubernetes Service 或服务注册与发现机制实现。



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

