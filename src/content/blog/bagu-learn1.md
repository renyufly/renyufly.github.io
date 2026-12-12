---
title: "计算机面试八股-知识大纲"
description: ''
date: "2026-11-27"
updatedDate: "2026-11-27"
language: zh-CN
tags:
  - 面试经验
  - 面试八股
categories:
  - 面试经验
  - 面试八股
comments: false
---

# 计算机面试八股-知识大纲

> 不记录具体答案，只记录方向。



## 项目选择

- 一个业务项目 + 一个 底层/runtime 项目

如 Go/Java后端：

- 业务项目 （CRUD + 分布式 + 中间件）
- Go 云原生 k8s 调度、虚拟化

Agent：

- 生产级 Agent应用项目：选择一个真实业务场景，做出完整闭环，并挑选两三个有深度的工程问题进行优化。

```mermaid
flowchart TD
    A["用户请求"] --> B["FastAPI / SSE"]
    B --> C["混合意图识别"]

    C --> D["RAG Agent"]
    C --> E["业务 Tool Agent"]
    C --> F["复杂任务 Workflow"]

    D --> G["Hybrid Search / Rerank"]
    E --> H["MCP / Internal Tools"]
    F --> I["Planning / Task Execution"]

    G --> J["结果生成"]
    H --> J
    I --> J

    K["Context / Memory"] <--> D
    K <--> E
    K <--> F

    L["Checkpoint / HITL"] <--> F
    M["Tracing / Evaluation"] -.-> C
    M -.-> J
```

- 轻量级 Agent Runtime（理解 底层运行机制），包括 Agent Loop、工具注册与执行、消息管理、终止条件和异常处理
- Harness

AI infra：

- 推理侧 Model gateway；推理优化
- 手写 mini 推理引擎 / 推理引擎开发优化

- (可选) 算子开发：优化算子

- (可选) 并行计算技术 - 优化 科学计算应用

- AI 编译器

  







## 操作系统

> 四个问题：如何管理 CPU、内存、存储设备以及多个程序之间的资源竞争

- 操作系统的作用	资源管理、硬件抽象
- 内核 Kernel	内核的职责
- 用户态与内核态	权限隔离、状态切换
- 系统调用 System Call	应用程序如何请求内核服务
- 中断 Interrupt	硬件中断、软件中断
- 异常 Exception	缺页异常、非法指令
- 上下文切换	保存和恢复执行状态
- 内核架构	宏内核、微内核
- CPU 特权级	Ring 0、Ring 3



- 进程、线程 Thread、协程 Coroutine

- PCB 进程控制块、TCB 线程控制块
- 进程地址空间	代码段、数据段、堆、栈
- 进程状态	就绪、运行、阻塞、终止
- 线程共享资源	地址空间、堆、文件描述符
- 线程私有资源	栈、寄存器、线程局部存储
- 上下文切换	进程、线程、协程切换
- 进程创建 ：fork、exec、wait
- 僵尸进程 Zombie Process、孤儿进程Orphan Process、守护进程Daemon Process
- 写时复制	Copy-on-Write

**CPU调度：**

- 抢占式调度 (操作系统可以抢占 CPU)、非抢占式调度 (任务主动释放 CPU)
- FCFS 先来先服务、SJF 最短作业优先、SRTF 最短剩余时间优先
- Round Robin	时间片轮转
- Priority Scheduling	优先级调度
- MLFQ	多级反馈队列
- CFS / EEVDF	Linux 公平调度相关机制
- CPU Affinity	CPU 亲和性
- 饥饿 Starvation	长时间无法获得资源
- 优先级反转	高优先级任务等待低优先级任务

**进程间通信 IPC**

- Pipe 匿名管道、Named Pipe 命名管道
- Message Queue	消息队列
- Shared Memory	共享内存，减少数据复制
- Semaphore	信号量，用于同步与资源控制
- Signal	信号，用于事件通知
- Unix Domain Socket	本机进程通信
- Network Socket	本机或跨机器网络通信
- mmap	内存映射，可用于共享数据

**内存管理**

- 物理内存	Physical Memory
- 地址空间	Address Space、物理地址	Physical Address、虚拟地址	Virtual Address
- 内存分段	Segmentation、内存分页	Paging
- 页表	Page Table、多级页表	减少页表空间开销
- MMU	内存管理单元、TLB	地址转换缓存
- 内存碎片	内部碎片、外部碎片
- 堆 Heap	动态内存分配
- 栈 Stack	函数调用、局部变量
- malloc/free	用户空间内存分配、mmap	内存映射
- 内存泄漏	Memory Leak、内存溢出	Out of Memory

**虚拟内存：**

- Virtual Memory	虚拟内存机制
- Demand Paging	请求分页
- Page Fault	缺页异常
- Swap	内存与磁盘交换
- 页面置换	内存不足时选择淘汰页面
- FIFO	先进先出、LRU	最近最少使用、LFU	最不经常使用、Clock	时钟置换算法、OPT	理想页面置换算法
- Thrashing	内存抖动
- Locality	时间局部性、空间局部性
- Copy-on-Write	写时复制
- OOM Killer	Linux 内存不足时的处理机制

 **文件系统**

- 文件描述符 FD：进程访问文件和 I/O 对象的句柄
- inode：文件元数据、dentry：目录项
- VFS	虚拟文件系统
- 文件权限	rwx、用户、用户组
- 硬链接	指向同一 inode、软链接	指向目标路径
- Page Cache	文件数据的内存缓存
- Buffer	数据缓冲
- Journaling	日志文件系统
- fsync	请求持久化文件数据
- 文件锁	flock、fcntl
- 文件系统类型	ext4、XFS、NTFS

**I/O 模型**

- Blocking I/O	阻塞 I/O
- Non-blocking I/O	非阻塞 I/O
- I/O Multiplexing	I/O 多路复用
- Signal-driven I/O	信号驱动 I/O
- Asynchronous I/O	异步 I/O
- DMA	直接内存访问
- Zero Copy	零拷贝
- sendfile	减少用户态数据复制
- mmap	内存映射
- io_uring	Linux 异步 I/O 接口

```sh
阻塞 I/O： # 调用过程中是否需要等待
Thread ---- read() ---- 等待数据 ---- 返回结果

非阻塞 I/O：
Thread ---- read() ---- 暂无数据，立即返回
       ---- read() ---- 暂无数据，立即返回
       ---- read() ---- 返回数据

异步 I/O：
Thread ---- 提交 I/O 请求 ---- 继续其他任务
                                     |
                              收到完成通知
```

**I/O 多路复用**

- select	文件描述符集合、遍历检查
- poll	使用数组管理文件描述符
- epoll	注册事件、就绪队列
- kqueue	BSD/macOS 事件通知机制
- LT	Level Triggered，水平触发
- ET	Edge Triggered，边缘触发
- Reactor	事件就绪后执行处理
- Proactor	异步操作完成后执行处理
- Event Loop	事件循环

```sh
| Socket 1 | ---+
+----------+    |
+----------+    |    +-------------+
| Socket 2 | ---+--> |    epoll    | -> Ready Events -> Event Handler
+----------+    |    +-------------+           
+----------+    |           
| Socket 3 | ---+     
```

 **死锁**

- 死锁预防	破坏必要条件
- 死锁避免	银行家算法
- 死锁检测	资源分配图、等待图
- 死锁恢复	释放资源、终止任务
- 活锁 Livelock	不断执行但无法推进
- 饥饿 Starvation	长时间得不到资源
- 锁顺序	统一资源获取顺序



**Linux 系统与性能排查**

- CPU 使用率	top、htop、mpstat
- 进程状态	ps、pstree
- 内存使用	free、vmstat
- 磁盘 I/O	iostat、iotop
- 磁盘空间	df、du
- 网络连接	ss、netstat
- 端口占用	lsof、ss
- 网络抓包	tcpdump、Wireshark
- 系统调用	strace
- 性能分析	perf、Flame Graph
- 进程资源	/proc
- 系统日志	journalctl、dmesg
- 资源限制	ulimit
- 容器基础	Namespace、Cgroups



## 计算机网络

> 解决不同计算机之间如何寻址、连接、传输数据，以及如何保证通信的可靠性和安全性

- OSI 七层模型	每层的职责
- TCP/IP 四层模型	实际互联网协议体系
- 数据封装	Encapsulation
- 数据解封装	Decapsulation
- MTU	最大传输单元
- MSS	TCP 最大报文段数据长度
- MAC 地址	数据链路层地址
- IP 地址	网络层地址
- Port	传输层端口

```sh
Application Data
       v
[TCP Header][Data]                   Segment
       v
[IP Header][TCP Header][Data]        Packet
       v
[Ethernet Header][Packet][Trailer]   Frame
       v
Bits                                 Physical
```



- Ethernet	以太网
- MAC Address	网卡地址
- ARP	IPv4 地址到链路层地址的解析
- IPv4 / IPv6	IP 地址协议
- Subnet Mask	子网掩码
- CIDR	无类别域间路由
- Gateway	默认网关
- Routing	路由选择
- NAT	网络地址转换
- ICMP	网络控制与错误通知
- DHCP	自动分配网络配置
- IP Fragmentation	IP 分片
- TTL	限制数据包转发次数
- VLAN	虚拟局域网
- BGP / OSPF	路由协议

**TCP/UDP**

- 三次握手 (建立连接) 、四次挥手 (双向关闭连接)
- Sequence Number	序列号、ACK	确认号
- Retransmission	超时重传、快速重传
- Sliding Window	滑动窗口
- Flow Control	流量控制
- Congestion Control	拥塞控制
- Slow Start	慢启动
- Congestion Avoidance	拥塞避免
- Fast Recovery	快速恢复
- SACK	选择性确认
- Nagle	小数据发送优化
- Delayed ACK	延迟确认
- TCP Keepalive	连接存活检测
- TIME_WAIT	连接关闭后的等待状态
- CLOSE_WAIT	等待本地应用关闭连接
- SYN Flood	半连接资源耗尽攻击
- 粘包与拆包	字节流的消息边界问题

```sh
Client                         Server
   |                              |
   |-------- SYN, seq=x --------->|
   |                              |
   |<--- SYN+ACK, seq=y, ack=x+1 --|
   |                              |
   |-------- ACK, ack=y+1 ------->|
   |                              |
   |     Connection Established   |
```

```
Client                         Server
   |                              |
   |------------ FIN ------------>|
   |<----------- ACK -------------|
   |                              |
   |<----------- FIN -------------|
   |------------ ACK ------------>|
   |                              |
 TIME_WAIT                      CLOSED
   |
 CLOSED
```

**HTTP 协议**

- HTTP 请求结构	请求行、请求头、请求体
- HTTP 响应结构	状态行、响应头、响应体
- HTTP Method	GET、POST、PUT、PATCH、DELETE
- Status Code	2xx、3xx、4xx、5xx
- HTTP Stateless	无状态特性、Keep-Alive	HTTP 连接复用
- HTTP 缓存	Cache-Control、Expires、协商缓存	ETag、Last-Modified
- Content-Type	数据格式、Content-Encoding	内容编码与压缩、Content-Length	内容长度
- Cookie	客户端状态管理、Session	会话状态管理
- CORS	跨域资源共享
- RESTful API	资源导向接口设计
- Idempotency	幂等性
- HTTP/1.1	持久连接等、HTTP/2	多路复用、头部压缩、HTTP/3	基于 QUIC

**HTTPS 与网络安全**

- HTTPS	HTTP over TLS
- TLS / SSL	安全通信协议
- 对称加密	AES、非对称加密	RSA、ECC
- 密钥交换	Diffie-Hellman、ECDHE
- Hash	SHA-256
- HMAC	基于密钥的消息认证码
- 数字签名	验证真实性与完整性、数字证书	绑定身份与公钥、CA	证书颁发机构
- 证书链	信任链验证
- TLS Handshake	TLS 握手
- Forward Secrecy	前向保密
- MITM	中间人攻击
- mTLS	双向 TLS 认证

```sh
# HTTPS 通信（简化）
Client                         Server
   |                              |
   |-------- ClientHello -------->|
   |                              |
   |<------- ServerHello ---------|
   |<------- Certificate ---------|
   |                              |
   |     验证服务器证书           |
   |     协商会话密钥             |
   |                              |
   |<==== 加密的 HTTP 数据 ======>|
```

**DNS**

- Domain Name	域名、DNS Resolution	域名解析
- Recursive Query	递归查询、Iterative Query	迭代查询
- Root DNS	根域名服务器、TLD DNS	顶级域名服务器、Authoritative DNS	权威域名服务器
- DNS Cache	DNS 缓存、TTL	缓存有效期
- A / AAAA	IPv4 / IPv6 地址记录
- CNAME	域名别名
- MX	邮件服务器记录
- DNS over HTTPS	DoH、DNS over TLS	DoT
- DNS Load Balancing	DNS 负载均衡

**Socket 网络编程**

- Socket	网络通信接口
- bind	绑定本地地址、listen	监听连接、accept	接收连接、connect	建立连接、send / recv	发送和接收数据
- TCP Server	TCP 服务端、TCP Client	TCP 客户端
- Blocking Socket	阻塞 Socket、Non-blocking Socket	非阻塞 Socket
- Connection Pool	连接池、Backlog	监听连接队列
- Heartbeat	应用层心跳
- Reactor	事件驱动网络模型

```sh
Server                         Client
  |                              |
socket()                      socket()
  |                              |
bind()                           |
  |                              |
listen()                         |
  |                              |
accept() <------------------ connect()
  |                              |
recv()   <-------------------- send()
  |                              |
send()   --------------------> recv()
  |                              |
close()                       close()
```

**应用层通信协议**

- HTTP	Web 请求响应
- WebSocket	双向实时通信
- SSE	服务端向客户端持续推送
- Long Polling	长轮询
- gRPC	远程过程调用、RPC	跨进程或跨机器函数调用
- MQTT	物联网消息通信
- AMQP	消息通信
- SMTP	邮件发送
- FTP / SFTP	文件传输
- SSH	安全远程连接
- QUIC	基于 UDP 的安全多路复用传输

**网络架构与基础设施**

- Forward Proxy	正向代理
- Reverse Proxy	反向代理
- Load Balancer	负载均衡器
- L4 Load Balancing	四层负载均衡、L7 Load Balancing	七层负载均衡
  - Round Robin	轮询
  - Weighted Round Robin	加权轮询
  - Least Connections	最少连接
  - Consistent Hashing	一致性哈希
- CDN	内容分发网络
- API Gateway	API 网关
- Firewall	防火墙
- WAF	Web 应用防火墙
- VPN	虚拟专用网络
- Service Mesh	服务间通信基础设施

```
Client ->  DNS -> CDN -> Load Balancer / Reverse Proxy -> Server A -> Database
													   -> Server B        
```



## 并发编程

> 解决多个任务如何同时推进、如何安全地共享资源，以及如何充分利用 CPU 和 I/O 资源。

- 线程池、互斥锁、原子操作、CAS

- Concurrency	并发、Parallelism	并行
- Multithreading	多线程、Multiprocessing	多进程
- Coroutine	协程
- Asynchronous	异步
- CPU-bound	CPU 密集型任务、I/O-bound	I/O 密集型任务
- Context Switch	上下文切换
- Race Condition	竞态条件
- Data Race	数据竞争
- Critical Section	临界区
- Thread Safety	线程安全
- Reentrancy	可重入性

三大核心问题：

- 原子性	Atomicity	操作不会被观察为部分完成
- 可见性	Visibility	一个线程的修改能否被其他线程正确观察
- 有序性	Ordering	操作之间的执行与观察顺序

**CPU 缓存与内存模型**

- CPU Cache	CPU 高速缓存
- L1 / L2 / L3	多级缓存
- Cache Line	缓存行
- Cache Coherence	缓存一致性
- MESI	缓存一致性协议
- Store Buffer	写缓冲
- Instruction Reordering	指令重排序
- Memory Barrier	内存屏障
- Happens-Before	内存模型中的顺序关系
- Memory Model	内存模型
- False Sharing	伪共享
- volatile	语言相关的内存语义
- Atomic	原子操作

**锁与线程同步机制**

- Mutex	互斥锁
- Spinlock	自旋锁
- Semaphore	信号量
- Monitor	管程
- Condition Variable	条件变量
- Read-Write Lock	读写锁
- Reentrant Lock	可重入锁
- Fair Lock	公平锁
- Unfair Lock	非公平锁
- Optimistic Lock	乐观并发控制
- Pessimistic Lock	悲观并发控制
- Barrier	同步屏障
- CountDownLatch	倒计时同步器
- Thread Local	线程局部存储
- Futex	Linux 用户态与内核态同步机制

**CAS 与无锁编程**

- CAS	Compare-And-Swap
- Atomic Operations	原子操作
- ABA Problem	值变化后恢复原值
- Version Stamp	版本标记
- Lock-Free	系统整体持续推进
- Wait-Free	每个操作在有限步骤内完成
- Obstruction-Free	无竞争时能够推进
- Memory Ordering	内存顺序
- Acquire / Release	获取与释放语义
- Sequential Consistency	顺序一致性

**并发容器与数据结构**

- Concurrent Hash Map	并发哈希表
- Blocking Queue	阻塞队列
- Concurrent Queue	并发队列
- Lock-free Queue	无锁队列
- Ring Buffer	环形缓冲区
- Copy-on-Write	写时复制容器
- Producer-Consumer	生产者消费者模型
- Thread-safe Collection	线程安全集合
- Lock Striping	分段锁
- Sharding	数据结构分片

**线程池**

- Worker Thread	工作线程
- Task Queue	任务队列
- Core Pool Size	核心线程数
- Maximum Pool Size	最大线程数
- Keep Alive Time	空闲线程存活时间
- Rejection Policy	拒绝策略
- Bounded Queue	有界队列
- Unbounded Queue	无界队列
- Thread Factory	线程工厂
- Graceful Shutdown	优雅关闭
- Thread Pool Isolation	线程池隔离
- Work Stealing	工作窃取
- Fork/Join	任务拆分与合并

**异步编程与协程**

- Callback	回调函数
- Future	未来结果
- Promise	异步结果管理
- async / await	异步编程语法
- Coroutine	协程
- Event Loop	事件循环
- Task Scheduling	任务调度
- Cancellation	任务取消
- Timeout	超时
- Backpressure	背压
- Structured Concurrency	结构化并发
- Reactive Programming	响应式编程
- Actor Model	Actor 并发模型
- CSP	通信顺序进程模型
- Channel	通道通信

```
Event Loop
    +--> Task A ---- 等待网络 IO
    +--> Task B ---- 等待数据库
    +--> Task C ---- 执行计算
    |
    +--> Task A ---- IO 完成，恢复执行
    +--> Task B ---- 数据返回，恢复执行
```

**并发设计模式**

- Producer-Consumer	生产者消费者
- Thread Pool	线程复用
- Reactor	事件驱动
- Proactor	异步完成通知
- Future-Promise	异步结果
- Actor	通过消息管理状态
- Worker Pool	多工作线程处理任务
- Pipeline	流水线处理
- Fan-out / Fan-in	任务分发与结果汇总
- Double-Checked Locking	双重检查锁
- Thread Confinement	线程封闭
- Immutable Object	不可变对象
- Read-Copy-Update	读复制更新

**并发性能优化**

- Lock Contention	锁竞争
- Lock Granularity	锁粒度
- Lock Striping	锁分段
- Lock Elision	锁消除
- False Sharing	伪共享
- Cache Locality	缓存局部性
- Context Switch	上下文切换成本
- Amdahl's Law	并行加速上限
- Work Stealing	工作窃取
- Batching	批量处理
- Backpressure	背压
- NUMA	非一致性内存访问
- Benchmark	基准测试

> ## **Java 并发编程**
>
> | 模块     | 知识点                                    |
> | -------- | ----------------------------------------- |
> | 线程基础 | Thread、Runnable、Callable                |
> | 内存模型 | JMM、Happens-Before                       |
> | 关键字   | synchronized、volatile                    |
> | 锁机制   | ReentrantLock、ReadWriteLock、StampedLock |
> | 同步框架 | AQS、LockSupport                          |
> | 原子类   | AtomicInteger、AtomicReference、LongAdder |
> | 并发容器 | ConcurrentHashMap、BlockingQueue          |
> | 同步工具 | CountDownLatch、CyclicBarrier、Semaphore  |
> | 线程池   | ThreadPoolExecutor、Executors             |
> | 异步编程 | Future、CompletableFuture                 |
> | 并行计算 | ForkJoinPool、Parallel Stream             |
> | 线程隔离 | ThreadLocal                               |
> | 现代并发 | Virtual Thread、结构化并发                |
>
> ## **C++ 并发编程**
>
> | 模块     | 知识点                               |
> | -------- | ------------------------------------ |
> | 线程     | std::thread、std::jthread            |
> | 互斥锁   | std::mutex、recursive_mutex          |
> | RAII 锁  | lock_guard、unique_lock、scoped_lock |
> | 读写锁   | shared_mutex                         |
> | 条件变量 | condition_variable                   |
> | 原子操作 | std::atomic                          |
> | 内存模型 | memory_order                         |
> | 内存顺序 | relaxed、acquire、release、seq_cst   |
> | 异步编程 | std::async、future、promise          |
> | 协程     | C++20 Coroutine                      |
> | 同步工具 | semaphore、latch、barrier            |
> | 无锁编程 | CAS、Hazard Pointer、内存回收        |
>
> ## **Go 并发编程**
>
> | 模块           | 知识点                 |
> | -------------- | ---------------------- |
> | Goroutine      | 轻量级并发执行单元     |
> | Channel        | 通道通信               |
> | select         | 多通道操作             |
> | GMP            | Go 调度模型            |
> | Mutex          | sync.Mutex             |
> | RWMutex        | 读写锁                 |
> | WaitGroup      | 等待任务完成           |
> | Once           | 单次初始化             |
> | Cond           | 条件变量               |
> | Atomic         | sync/atomic            |
> | Context        | 超时、取消、上下文传递 |
> | Race Detector  | 数据竞争检测           |
> | Worker Pool    | 工作池                 |
> | Goroutine Leak | 协程泄漏               |
>
> ## **Python 并发编程**
>
> | 模块                | 知识点               |
> | ------------------- | -------------------- |
> | GIL                 | CPython 全局解释器锁 |
> | Free-threading      | 可选的无 GIL 构建    |
> | threading           | 多线程               |
> | multiprocessing     | 多进程               |
> | asyncio             | 异步编程             |
> | async / await       | 协程                 |
> | Event Loop          | 事件循环             |
> | concurrent.futures  | 并发任务框架         |
> | ThreadPoolExecutor  | 线程池               |
> | ProcessPoolExecutor | 进程池               |
> | asyncio.Queue       | 异步队列             |
> | Lock / Semaphore    | 同步机制             |
> | TaskGroup           | 结构化并发           |









## 微服务

- 如何拆分成 微服务架构
- 什么是 “下游服务”（Downstream Service）   (发请求的一方 = 上游，我找 下游干活)



- 单体架构	Monolithic Architecture
- 模块化单体	Modular Monolith
- 微服务	Microservices
- 服务拆分	业务边界、领域边界
- API Gateway	统一入口、认证、路由
- 注册中心	服务注册、服务发现
- 配置中心	动态配置、环境隔离
- 服务治理	超时、重试、限流、熔断
- DDD	领域驱动设计
- CQRS	命令与查询职责分离
- Event Sourcing	事件溯源
- Service Mesh	服务间通信基础设施
- API 兼容性	独立发布、接口版本演进

常见技术：Spring Cloud、Nacos、Consul、Istio、Envoy

```mermaid
flowchart TD
    A[客户端] --> B[API Gateway]
    B --> C[用户服务]
    B --> D[商品服务]
    B --> E[订单服务]
    B --> F[支付服务]
    C --> G[(用户DB)]
    D --> H[(商品DB)]
    E --> I[(订单DB)]
    F --> J[(支付DB)]
    E --> K[消息队列]
    K --> L[通知服务]
```







## 分布式系统

- 为什么需要分布式。 架构演进过程中引入的中间件技术

**分布式理论：**

- CAP 定理、 BASE 理论、 一致性模型 （线性一致性、 因果一致性）
- 网络分区 、部分故障 
- 共识算法 (Raft、Paxos)、 Quorum 机制 、分布式时钟 (时钟漂移、NTP、逻辑时钟) 
- 脑裂问题 (多个节点同时认为自己是主节点) 、FLP 不可能性

**分布式通信与 RPC**

- RPC、gRPC、序列化 (JSON、Protobuf)
- 服务注册 (注册服务实例及地址)、 服务发现 (查找可用服务实例)
- 负载均衡 、连接池、 超时机制、 重试机制 (失败重试、指数退避、随机抖动)
- 幂等性 (重复调用不产生额外业务副作用)

```mermaid
sequenceDiagram
    participant A as 服务A
    participant R as 注册中心
    participant B as 服务B

    B->>R: 注册服务地址
    A->>R: 查询服务B
    R-->>A: 返回可用实例
    Note over A: 负载均衡选择实例
    A->>B: RPC远程调用
    B-->>A: 返回结果
```

**分布式缓存 Redis**

- 集群：Redis Cluster、哈希槽
- 分布式锁 (SET NX PX、Lua、锁续期)
- 性能问题：Big Key、Hot Key、Pipeline

**分布式数据库**

- 数据复制	同步复制、异步复制、半同步复制
- 主从架构	主从延迟、故障切换
- 读写分离	读请求与写请求分离
- 分库分表	水平拆分、垂直拆分
- 分片策略	Hash、Range、路由键
- 分布式查询	跨分片 Join、聚合、分页
- 数据迁移	扩容、数据重平衡
- 分布式数据库	NewSQL、TiDB、CockroachDB

**分布式事务**

- 2PC	两阶段提交
- 3PC	三阶段提交
- XA	分布式事务规范
- TCC	Try、Confirm、Cancel
- Saga	本地事务与补偿操作
- 本地消息表	本地事务中记录待发送消息
- Transactional Outbox	可靠发布业务事件
- 事务消息	协调消息与本地事务
- 最终一致性	允许短时间不一致
- 对账与补偿	检测异常并恢复业务状态

常见技术：Seata、RocketMQ 事务消息、Debezium

**分布式锁、ID 与任务调度**

- 分布式锁	Redis 锁、ZooKeeper 锁、etcd 锁
- 锁的特性	互斥性、可重入性、过期时间
- 锁的可靠性	原子释放、自动续期、Fencing Token
- 分布式 ID	UUID、Snowflake、数据库号段
- ID 设计	全局唯一、趋势递增、时钟回拨
- 分布式任务	定时任务、延迟任务
- 任务协调	防止重复执行、故障转移
- 任务分片	多节点并行处理

常见技术：Redisson、ZooKeeper、etcd、Snowflake、XXL-JOB

**分布式一致性与协调算法**

- Raft	Leader 选举、日志复制、安全性
- Paxos	分布式共识
- ZAB	ZooKeeper 原子广播协议
- Gossip	去中心化信息传播
- Quorum	多副本协调
- 一致性哈希	节点变化时减少数据迁移
- Leader Election	主节点选举
- Failure Detector	故障检测
- Lease	租约机制
- Lamport Clock	逻辑时钟
- Vector Clock	事件因果关系
- CRDT	无冲突复制数据类型
- MVCC	多版本并发控制

**分布式存储与大数据**

- 分布式文件系统	HDFS、Ceph
- 对象存储	S3、MinIO
- 分布式 KV 存储	etcd、Cassandra
- 搜索引擎	Elasticsearch、倒排索引
- 存储引擎	LSM Tree、SSTable、Compaction
- 批处理	MapReduce、Spark
- 流处理	Flink、Kafka Streams
- 数据同步	CDC、Debezium、Canal
- 数据湖	Iceberg、Delta Lake
- 数据仓库	OLAP、OLTP、ClickHouse









## 身份认证、授权与安全

- Cookie	浏览器数据存储与传输
- Session	会话状态管理
- JWT	标准化 Token 格式
- Access Token	访问凭证
- Refresh Token	刷新访问凭证
- SSO	单点登录
- OAuth 2.0	委托授权框架
- OIDC	基于 OAuth 2.0 的身份认证协议
- RBAC	基于角色的权限控制
- ABAC	基于属性的权限控制
- API Key	API 调用凭证
- HTTPS/TLS	通信加密
- mTLS	双向身份认证
- XSS	跨站脚本攻击
- CSRF	跨站请求伪造
- Zero Trust	零信任安全架构





## 高并发、高可用与容错

- 水平扩展	增加服务器数量
- 垂直扩展	增加单机资源
- 负载均衡	分散请求压力
- 限流	令牌桶、漏桶、滑动窗口
- 熔断	防止故障持续传播
- 降级	关闭非核心功能
- 隔离	线程池隔离、资源隔离
- 背压	控制上游生产速度
- 幂等	防止重复操作
- 超时控制	请求截止时间、超时预算
- 容灾	同城双活、异地多活
- 故障转移	Failover
- 健康检查	Liveness、Readiness
- 容量规划	峰值 QPS、资源估算
- SLA/SLO/SLI	服务可靠性指标
- RTO/RPO	恢复时间、可接受数据损失



## **可观测性**

- Logging：集中式日志	ELK、Loki
- Metrics：指标监控	Prometheus
- Tracing：分布式链路追踪	Jaeger、SkyWalking
- 可观测性标准：Trace、Span、Context	OpenTelemetry
- 可视化：监控仪表盘	Grafana
- 告警：阈值、异常检测	Alertmanager
- 性能分析：CPU、内存、火焰图	Profiling
- 压力测试：并发、吞吐量、延迟	JMeter、k6





## 数据库

- 数据库基础：SQL、索引、B+ 树、执行计划
- 事务：ACID、隔离级别
- 并发控制：MVCC、乐观锁、悲观锁
- 日志：Redo Log、Undo Log、Binlog、WAL
- NoSQL：MongoDB、Cassandra





## 缓存中间件—Redis

- 数据结构 ：String, Hash, List, Set, ZSet, Stream 
- 底层原理 ：SDS, 跳表, 哈希表, Listpack 
- 缓存策略 ：Cache Aside, Read Through, Write Through, Write Behind 
- 缓存穿透 ：空值缓存, 布隆过滤器 
- 缓存击穿 ：热点 Key, 互斥锁 
- 缓存雪崩 ：随机过期时间, 多级缓存 
- 缓存一致性 ：数据库与缓存的数据同步 
- 内存管理 ：过期机制, 淘汰策略, LRU, LFU 
- 持久化 ：RDB, AOF 
- 高可用： 主从复制, Sentinel



## 消息队列MQ

- 消息模型	Producer、Broker、Consumer
- 发布订阅	Topic、Queue
- 消费者组	Consumer Group
- 消息可靠性	生产确认、持久化、消费确认
- 消息丢失	生产端、Broker、消费端
- 重复消费	幂等处理、去重
- 消息顺序	全局顺序、分区顺序
- 消息积压	消费扩容、背压
- 死信队列	Dead Letter Queue
- 延迟消息	定时任务、订单超时
- 消费语义	At-most-once、At-least-once、Exactly-once
- 事务消息	本地事务与消息发送协调
- 事件驱动架构	Event-driven Architecture

常见技术：Kafka、RabbitMQ、RocketMQ、Pulsar





## 系统设计

```SH
明确业务需求 -> 确定功能与非功能需求 -> 估算用户量、QPS、存储容量 
-> 设计 API 和数据模型 -> 设计整体架构 -> 识别性能瓶颈 
-> 设计缓存与数据库扩展 -> 设计一致性与容错机制 -> 安全与监控 
-> 分析架构权衡
```

- 数据结构：哈希表、B+ 树、跳表、布隆过滤器
- 性能指标：QPS、TPS、RT、吞吐量、P99
- 对外提供一个api服务，客户说请求接口超时了，怎么排查



```mermaid
flowchart TD
    U[Web App 移动端] --> CDN[CDN]
    CDN --> LB[Nginx 负载均衡]
    LB --> GW[API Gateway]

    GW --> AUTH[认证服务]
    GW --> US[用户服务]
    GW --> PS[商品服务]
    GW --> OS[订单服务]
    GW --> PAY[支付服务]

    AUTH --> TOKEN[JWT Session]
    AUTH --> REDIS[(Redis)]
    PS --> REDIS
    OS --> REDIS

    US --> DB1[(用户数据库)]
    PS --> DB2[(商品数据库)]
    OS --> DB3[(订单数据库)]
    PAY --> DB4[(支付数据库)]

    PS --> ES[(Elasticsearch)]
    OS --> MQ[Kafka RabbitMQ]
    PAY --> MQ
    MQ --> INV[库存服务]
    MQ --> NS[通知服务]
    MQ --> LOG[物流服务]

    REG[注册中心 配置中心] -.-> GW
    REG -.-> US
    REG -.-> PS
    REG -.-> OS
    REG -.-> PAY

    MON[Prometheus Grafana] -.-> OS
    TRACE[OpenTelemetry] -.-> GW
    TRACE -.-> PAY
```

## **设计模式与软件架构**

**1设计模式**

- 单例模式
- 工厂模式、抽象工厂模式
- 建造者模式
- 原型模式、观察者模式
- 发布订阅模式
- 策略模式
- 状态模式
- 命令模式
- 责任链模式
- 装饰器模式
- 代理模式
- 适配器模式
- 外观模式
- 享元模式
- 组合模式
- 模板方法模式
- 中介者模式
- 访问者模式
- 对象池模式
- Service Locator

**2. 软件架构**

- SOLID 原则
- 高内聚与低耦合
- 依赖注入（DI）、控制反转（IoC）
- 面向对象设计（OOP）、面向数据设计（DOD
- 组件化设计
- 数据驱动设计、配置驱动设计、事件驱动架构
- 分层架构、模块化架构、插件化架构
- ECS 架构
- 逻辑与表现分离
- 消息总线
- 生命周期管理



## **DevOps**

- Linux	命令、进程、网络、性能排查
- Docker	镜像、容器、Volume、Network
- Kubernetes	Pod、Deployment、Service
- K8s 网络	Ingress、DNS、CNI
- K8s 存储	PV、PVC、StorageClass
- K8s 配置	ConfigMap、Secret
- 自动扩容	HPA、Cluster Autoscaler
- CI/CD	自动构建、测试、部署
- 发布策略	滚动发布、蓝绿发布、金丝雀发布
- IaC	Terraform、Ansible
- GitOps	Argo CD
- 云计算	IaaS、PaaS、SaaS

常见技术：Docker、Kubernetes、Jenkins、GitHub Actions、Terraform、AWS、Azure、GCP



## AI应用开发

- Transformer 架构
  - Encoder / Decoder
  - Self-Attention
  - Multi-Head Attention
  - Cross-Attention
  - Positional Encoding
  - RoPE
  - KV Cache
  - MHA / MQA / GQA
- Tokenization
  - BPE
  - WordPiece
  - SentencePiece
- Embedding
- Context Window
- 模型训练阶段
  - Pre-training
  - SFT
  - RLHF
  - DPO
  - GRPO
- 模型生成机制
  - Autoregressive Generation
  - Temperature
  - Top-K
  - Top-P
  - Beam Search
  - Stop Sequence
- Scaling Law
- Hallucination（幻觉）
- Mixture of Experts（MoE）
- Reasoning Model
- 多模态模型（Multimodal LLM）

**Prompt：**

- System Prompt / User Prompt / Assistant Message
- Zero-shot Prompting
- One-shot Prompting
- Few-shot Prompting
- Chain of Thought（CoT）
- Tree of Thoughts（ToT）
- Self-Consistency
- Prompt Chaining
- Prompt Template
- Structured Output
- JSON Schema
- Constrained Decoding
- Prompt Injection
- Prompt Optimization
- Prompt Versioning
- Prompt Caching
- Context Engineering

## **RAG（检索增强生成）**

- RAG 基本架构
- 数据摄入（Data Ingestion）
- 文档解析（Document Parsing）
- 文本清洗
- Chunking
  - Fixed-size Chunking
  - Recursive Chunking
  - Semantic Chunking
  - Sliding Window
  - Parent-Child Chunking
- Embedding Model
- 向量数据库
  - FAISS
  - Milvus
  - Pinecone
  - Qdrant
  - Chroma
  - pgvector
- 向量相似度计算
  - Cosine Similarity
  - Euclidean Distance
  - Dot Product
- 向量索引
  - ANN
  - HNSW
  - IVF
  - PQ
- 检索机制
  - Dense Retrieval
  - Sparse Retrieval
  - BM25
  - Hybrid Search
  - Metadata Filtering
- Query Optimization
  - Query Rewriting
  - Query Expansion
  - Query Decomposition
  - Multi-Query Retrieval
  - HyDE
- Reranking
  - Cross-Encoder
  - Bi-Encoder
  - Reciprocal Rank Fusion（RRF）
- Context Compression
- Lost in the Middle
- Advanced RAG
  - GraphRAG
  - Self-RAG
  - Corrective RAG
  - Adaptive RAG
  - Agentic RAG
  - Multimodal RAG
- RAG 数据更新与索引维护
- RAG 权限控制
- RAG 评估

## **AI Agent** 

- Agent 定义与架构
- Agent vs Workflow
- Agent vs Chatbot
- Agent vs RAG
- Agent 核心组成
  - Perception
  - Reasoning
  - Planning
  - Memory
  - Action
  - Observation
- Agent Loop
- Agent State
- Agent 生命周期
- Agent 自主性
- Agent 决策机制
- Agent 终止条件
- Agent 执行模式
  - ReAct
  - Plan-and-Execute
  - Reflection
  - Reflexion
  - Self-Correction
  - LLM Compiler
  - Router Agent
  - Orchestrator-Worker
- Human-in-the-Loop（HITL）
- Deterministic Workflow
- Agentic Workflow

**Tool Calling 与外部工具集成**

- Function Calling
- Tool Calling
- Tool Definition
- Tool Schema
- Tool Selection
- Tool Routing
- Tool Execution
- Parallel Tool Calling
- Sequential Tool Calling
- Dynamic Tool Discovery
- Tool Result Processing
- Tool Error Handling
- Tool Retry
- Tool Timeout
- Tool Idempotency
- Tool Permission
- Tool Sandbox
- Computer Use
- Browser Use
- Code Execution
- API Integration
- MCP（Model Context Protocol）
  - MCP Host
  - MCP Client
  - MCP Server
  - Tools
  - Resources
  - Prompts
  - Sampling
  - Transport
  - stdio
  - Streamable HTTP
  - MCP Authentication
  - MCP Security

**Memory 与 Context Engineering**

- Short-term Memory
- Long-term Memory
- Working Memory
- Episodic Memory
- Semantic Memory
- Procedural Memory
- Conversation History
- Session Management
- Memory Retrieval
- Memory Extraction
- Memory Consolidation
- Memory Update
- Memory Forgetting
- Memory Persistence
- Context Window Management
- Context Compression
- Context Summarization
- Context Pruning
- Context Isolation
- Context Selection
- Context Budget
- Context Offloading
- Context Poisoning
- Persistent State
- Checkpointing

**Agent Planning 与任务调度** 

- Task Decomposition
- Task Planning
- Dynamic Planning
- Replanning
- Task Scheduling
- Task Dependency
- Directed Acyclic Graph（DAG）
- State Machine
- Conditional Branching
- Sequential Execution
- Parallel Execution
- Recursive Execution
- Routing
- Reflection
- Feedback Loop
- Error Recovery
- Checkpoint & Resume
- Budget Control
- Maximum Iterations
- Infinite Loop Prevention

**Multi-Agent 多智能体系统**

- Single-Agent vs Multi-Agent
- Agent Collaboration
- Agent Communication
- Agent Delegation
- Agent Handoff
- Agent Supervisor
- Hierarchical Agent
- Manager-Worker
- Peer-to-Peer Agent
- Swarm Architecture
- Blackboard Architecture
- Shared Memory
- Independent Memory
- Role-Based Agent
- Debate Mechanism
- Consensus Mechanism
- Multi-Agent Coordination
- Multi-Agent Conflict Resolution
- Multi-Agent Deadlock
- Multi-Agent Evaluation
- A2A（Agent-to-Agent Protocol）

**AI Agent 开发框架**

- LangChain
  - LCEL
  - Runnable
  - Chain
  - Retriever
  - Tool
  - Callback
- LangGraph
  - StateGraph
  - Node
  - Edge
  - Conditional Edge
  - Reducer
  - Checkpointer
  - Interrupt
  - Subgraph
  - Persistence
  - Streaming
- LlamaIndex
- OpenAI Agents SDK
- Google ADK
- AutoGen
- Microsoft Agent Framework
- CrewAI
- PydanticAI
- Semantic Kernel
- Haystack
- DSPy
- Dify
- n8n
- 原生 SDK 实现 Agent
- Agent 框架选型与架构权衡

**LLM API 与应用开发**

- LLM API 调用
- Model Provider Abstraction
- Chat Completion
- Responses API
- Structured Output
- JSON Mode
- Pydantic
- Streaming Response
- Server-Sent Events（SSE）
- WebSocket
- Async / Await
- Batch Request
- Rate Limit
- Token Counting
- Token Budget
- API Retry
- Exponential Backoff
- Timeout
- Fallback
- Model Routing
- Model Gateway
- API Key Management
- Conversation Management
- Multi-turn Conversation
- Multimodal Input / Output

**AI Evaluation**

- Offline Evaluation
- Online Evaluation
- Human Evaluation
- Automated Evaluation
- Golden Dataset
- Benchmark
- LLM-as-a-Judge
- Pairwise Comparison
- Evaluation Bias
- Regression Testing
- A/B Testing
- RAG 评估指标
  - Recall@K
  - Precision@K
  - MRR
  - NDCG
  - Faithfulness
  - Answer Relevance
  - Context Precision
  - Context Recall
  - Answer Correctness
- Agent 评估指标
  - Task Success Rate
  - Tool Selection Accuracy
  - Tool Execution Success Rate
  - Trajectory Evaluation
  - Planning Accuracy
  - Step Efficiency
  - Cost per Task
  - Latency
- 评估框架
  - RAGAS
  - DeepEval
  - Promptfoo
  - LangSmith
  - OpenAI Evals
- Agent Benchmark
  - GAIA
  - SWE-bench
  - AgentBench
  - WebArena
  - τ-bench

## AI infra

**模型微调与模型适配**

- Prompt Engineering vs RAG vs Fine-tuning
- Transfer Learning
- Full Fine-tuning
- Parameter-Efficient Fine-tuning（PEFT）
- LoRA
- QLoRA
- Adapter
- Prefix Tuning
- Instruction Tuning
- Supervised Fine-tuning（SFT）
- RLHF
- DPO
- GRPO
- Reward Model
- Knowledge Distillation
- Synthetic Data
- Training Dataset Construction
- Data Quality
- Catastrophic Forgetting
- Overfitting
- Hugging Face Transformers
- Hugging Face PEFT
- Hugging Face TRL

**LLM 推理与性能优化**

- Prefill / Decode
- KV Cache
- Prefix Caching
- Prompt Caching
- Semantic Caching
- Continuous Batching
- Dynamic Batching
- PagedAttention
- FlashAttention
- Speculative Decoding
- Quantization
  - FP32
  - FP16
  - BF16
  - FP8
  - INT8
  - INT4
  - GPTQ
  - AWQ
  - GGUF
- Model Pruning
- Model Parallelism
- Tensor Parallelism
- Pipeline Parallelism
- Expert Parallelism
- GPU 显存管理
- 推理性能指标
  - TTFT
  - TPOT
  - Tokens per Second
  - Throughput
  - End-to-End Latency
  - P95 / P99 Latency
- 推理框架
  - vLLM
  - SGLang
  - TensorRT-LLM
  - llama.cpp
  - Ollama

**AI Engineering 后端工程基础**

- Python
  - Type Hint
  - Pydantic
  - Decorator
  - Generator
  - Iterator
  - GIL
  - Threading
  - Multiprocessing
  - Asyncio
- FastAPI
- RESTful API
- HTTP / HTTPS
- SSE / WebSocket
- Authentication / Authorization
- JWT / OAuth 2.0
- SQL / PostgreSQL
- Redis
- Vector Database
- Object Storage
- Message Queue
  - Kafka
  - RabbitMQ
  - Celery
- Background Task
- Connection Pool
- Thread Pool
- Dependency Injection
- Design Pattern
- Unit Testing
- Integration Testing
- End-to-End Testing
- Mocking

**LLMOps 与 AI 系统部署** 

- MLOps vs LLMOps
- Docker
- Kubernetes
- CI/CD
- Infrastructure as Code
- Cloud Deployment
- GPU Deployment
- Model Serving
- Model Registry
- Model Versioning
- Prompt Registry
- Prompt Versioning
- Dataset Versioning
- Feature Flag
- Canary Deployment
- Blue-Green Deployment
- Model Rollback
- Auto Scaling
- Load Balancing
- API Gateway
- Model Gateway
- Distributed Task Queue
- Workflow Orchestration
- Secret Management
- Multi-Tenant Architecture

**AI Observability 与可观测性**

- Logging
- Metrics
- Distributed Tracing
- Agent Execution Trace
- Tool Call Trace
- Prompt Trace
- Token Usage Monitoring
- Cost Monitoring
- Latency Monitoring
- Error Rate Monitoring
- Hallucination Monitoring
- Model Drift
- Data Drift
- User Feedback
- Alerting
- Root Cause Analysis
- OpenTelemetry
- Prometheus
- Grafana
- LangSmith
- Langfuse
- Arize Phoenix

**AI 安全与可靠性**

- AI Guardrails
- Input Validation
- Output Validation
- Content Moderation
- Prompt Injection
  - Direct Prompt Injection
  - Indirect Prompt Injection
- Jailbreak
- Data Leakage
- Prompt Leakage
- PII Detection
- Data Masking
- Data Poisoning
- RAG Poisoning
- Memory Poisoning
- Tool Abuse
- Excessive Agency
- Insecure Output Handling
- Least Privilege
- RBAC / ABAC
- Tool Access Control
- Sandbox Execution
- Human Approval
- Audit Log
- AI Red Teaming
- OWASP Top 10 for LLM Applications
- OWASP Agentic AI Security
- GDPR
- Fault Tolerance
- Circuit Breaker
- Graceful Degradation
- Disaster Recovery

**AI 成本与性能优化**

- Token Cost
- Token Budget
- Cost per Request
- Cost per Task
- Model Selection
- Model Routing
- Model Cascading
- Small Model / Large Model Routing
- Prompt Compression
- Context Compression
- Response Caching
- Semantic Caching
- Embedding Caching
- Parallel Tool Execution
- Asynchronous Execution
- Batch Processing
- Request Deduplication
- Rate Limiting
- Agent Step Optimization
- Retrieval Optimization
- Quality-Latency-Cost Trade-off

**Multimodal AI 多模态应用**

- Vision Language Model（VLM）
- Multimodal Embedding
- Image Understanding
- OCR
- Document Understanding
- Image Retrieval
- Multimodal RAG
- Speech-to-Text（STT）
- Text-to-Speech（TTS）
- Voice Agent
- Real-time Streaming
- Voice Activity Detection（VAD）
- Audio Processing
- Multimodal Tool Calling

**AI System Design 系统设计**

- 需求分析
- 功能与非功能需求
- QPS 与容量估算
- API Design
- Data Model Design
- AI Architecture Design
- Model Selection
- RAG Architecture Design
- Agent Architecture Design
- Multi-Agent Architecture Design
- Memory Architecture Design
- Tool Integration Design
- Context Management Design
- Evaluation Pipeline Design
- Distributed Agent Execution
- Stateful / Stateless Architecture
- High Availability
- Horizontal Scaling
- Event-Driven Architecture
- Fault Tolerance
- Data Consistency
- Security Architecture
- Cost Estimation
- Performance Bottleneck
- Architecture Trade-off



**AI System Design 高频面试场景**

- 企业知识库问答系统
- 企业级 RAG 系统
- 多租户 RAG 系统
- AI 智能客服系统
- AI Coding Agent
- AI Research Agent
- Deep Research 系统
- AI Personal Assistant
- AI Browser Agent
- AI Data Analysis Agent
- Text-to-SQL 系统
- AI Document Processing 系统
- AI Workflow Automation 系统
- Multi-Agent 协作系统
- AI 长期记忆系统
- AI 搜索引擎
- LLM Gateway 系统
- LLM Evaluation Platform
- 高并发 LLM 推理服务
- 实时语音 Agent 系统

## **游戏客户端开发**

> 游戏客户端通用知识、Unity、Unreal Engine 三个方向
>
> | 优先级      | 知识模块                                                     |
> | ----------- | ------------------------------------------------------------ |
> | P0 必须掌握 | C++ 或 C#、数据结构与算法、操作系统、计算机网络              |
> | P0 必须掌握 | 游戏数学 + 游戏引擎基础 (生命周期、Game Loop)                |
> | P0 必须掌握 | 计算机图形学基础（渲染管线、MVP、光照、纹理、Shader）        |
> | P0 必须掌握 | Unity 或 UE 专项 (引擎 API、UI、动画、物理、资源管理)        |
> | P0 必须掌握 | 游戏业务系统 (战斗、技能、背包、UI 框架)、性能优化、项目经历 |
> | P1 高频考点 | 游戏网络同步、游戏物理-碰撞检测、游戏AI、                    |
> | P2 进阶知识 | 高级图形学、移动端优化、调试工具                             |
> | P2 进阶知识 | ECS、DOD、Job System、GPU Driven                             |
> | P3 专项知识 | 底层图形 API、引擎源码、跨平台开发、反作弊、工程化           |
>
> | 岗位方向         | 重点知识                                        |
> | ---------------- | ----------------------------------------------- |
> | Unity 游戏客户端 | C#、Unity、UGUI、资源管理、热更新、业务系统     |
> | UE 游戏客户端    | C++、UObject、Gameplay Framework、GAS、网络复制 |
> | Gameplay 开发    | 战斗系统、技能系统、动画、物理、游戏 AI         |
> | 游戏引擎开发     | C++、操作系统、并发、内存管理、引擎架构         |
> | 游戏渲染开发     | 图形学、游戏数学、Shader、GPU、图形 API         |
> | 游戏网络开发     | TCP/UDP、帧同步、状态同步、预测与回滚           |
> | 游戏性能优化     | CPU、GPU、内存、渲染优化、性能分析工具          |
> | 游戏工具链开发   | 编辑器扩展、资源管线、自动化构建、工程化        |

**C++**

- 指针与引用
- const、static、extern、inline
- 左值、右值、右值引用
- 移动语义与完美转发
- 内存布局、栈内存与堆内存、内存对齐、内存泄漏与野指针
- RAII
- 智能指针（unique_ptr、shared_ptr、weak_ptr）
- 面向对象编程、封装、继承、多态
- 虚函数与虚函数表、虚继承与菱形继承
- 构造函数与析构函数
- 拷贝构造与移动构造、深拷贝与浅拷贝
- 运算符重载、函数重载与函数重写
- 模板编程、模板特化、Lambda 表达式
- STL 容器、STL 迭代器与迭代器失效、STL 内存分配器
- C++11/14/17/20
- 编译与链接、静态库与动态库
- RTTI
- 异常处理

**C#**

- 值类型与引用类型
- 装箱与拆箱
- struct 与 class
- abstract 与 interface
- 泛型
- 委托与事件
- Lambda 表达式
- LINQ
- 反射、特性（Attribute）
- 扩展方法
- 集合与迭代器
- IEnumerable 与 IEnumerator
- 协程
- async/await
- Task
- CLR
- 托管内存与非托管内存
- GC 垃圾回收
- IDisposable
- Mono 与 IL2CPP
- JIT 与 AOT

**Lua 与脚本语言**

- Lua 基础语法
- Table、Metatable、Metamethod
- 闭包
- 协程
- Lua GC、Lua 虚拟机
- Lua 与 C/C++ 交互、Lua 与 C# 交互
- xLua
- tolua
- Lua 热更新

**数据结构与算法**

- 数组、链表、栈与队列、双端队列
- 哈希表
- 二叉树、二叉搜索树、AVL 树、红黑树
- 堆与优先队列
- 字典树（Trie）
- 并查集
- 图
- 四叉树（Quadtree）、八叉树（Octree）、KD-Tree
- BVH、空间哈希



- 时间复杂度与空间复杂度
- 排序算法、二分查找
- 双指针
- 滑动窗口
- 前缀和
- 递归与回溯
- 分治算法
- 贪心算法
- 动态规划
- DFS 与 BFS
- 拓扑排序
- Dijkstra 算法
- Floyd 算法
- A* 寻路算法
- 位运算
- 随机数算法
- 蓄水池抽样
- 权重随机算法

**操作系统**

**并发编程**

**计算机网络**

**游戏数学：**

**线性代数**

- 标量与向量、向量加减法
- 向量点乘、向量叉乘
- 向量模长、向量归一化、向量投影
- 矩阵运算、转置矩阵、逆矩阵
- 正交矩阵、齐次坐标、仿射变换
- 平移、旋转、缩放
- TRS 矩阵
- 矩阵分解
- 欧拉角
- 万向节死锁
- 四元数
- 四元数插值

**空间几何**

- 左手坐标系与右手坐标系、局部坐标系、世界坐标系、观察坐标系
- 裁剪空间
- NDC 标准设备坐标
- 屏幕坐标系、坐标空间转换
- 射线与平面、射线与三角形求交
- 点到直线距离、点到平面距离
- 重心坐标
- AABB、OBB
- 包围球
- 视锥体

**插值与曲线**

- Lerp、Slerp、Nlerp、SmoothStep
- 贝塞尔曲线
- Hermite 曲线、Catmull-Rom 曲线
- 样条曲线
- 缓动函数（Easing Function）
- Perlin Noise
- Simplex Noise

**数值计算**

- 浮点数表示、IEEE 754、浮点数精度
- 定点数、数值稳定性
- 确定性计算
- 欧拉积分、半隐式欧拉积分、Runge-Kutta 积分

### **计算机图形学**

**渲染管线**

- CPU 与 GPU
- GPU 并行计算架构
- 固定管线与可编程管线
- 应用阶段
- 几何阶段
- 光栅化阶段
- 顶点着色器、曲面细分着色器、几何着色器、片元着色器、计算着色器
- MVP 矩阵
- 透视投影、正交投影
- 齐次裁剪
- 透视除法
- 背面剔除
- 深度测试、模板测试
- Alpha Test、Alpha Blending
- Z-Buffer、Z-Fighting
- Early-Z
- Framebuffer
- Render Target
- Draw Call

**2. 光照与材质**

- Lambert 光照模型、Half-Lambert、Phong 光照模型、Blinn-Phong 光照模型
- 环境光、漫反射、镜面反射
- BRDF、PBR
- Cook-Torrance 模型
- 微表面模型
- Fresnel 效应
- GGX
- Metallic/Roughness 工作流、Specular/Glossiness 工作流
- IBL
- HDR
- Gamma 校正
- Linear Color Space
- Tone Mapping

**3. 纹理技术**

- UV 坐标
- 纹理采样、纹理过滤、双线性过滤、三线性过滤、各向异性过滤
- Mipmap
- Texture Atlas、Texture Array
- Cubemap
- Normal Map、Height Map、Lightmap、Parallax Mapping
- 纹理压缩
- ASTC、ETC、BC、PVRTC
- 虚拟纹理

**4. 阴影与全局光照**

- Shadow Mapping、Shadow Bias、Shadow Acne
- Peter Panning
- PCF、PCSS
- CSM
- Contact Shadow
- AO、SSAO、HBAO
- 全局光照（GI）
- 光照烘焙
- Light Probe
- Reflection Probe
- 球谐函数（SH）
- 光线追踪、路径追踪

**5. 渲染架构**

- Forward Rendering
- Deferred Rendering
- Forward+
- Clustered Rendering
- G-Buffer
- Tile-Based Rendering
- Render Pass、Render Graph
- Command Buffer
- GPU Driven Rendering
- Indirect Rendering
- Bindless Rendering

**6. 后处理与抗锯齿**

- Bloom
- Motion Blur
- Depth of Field
- Color Grading
- Fog
- Volumetric Fog
- SSR、FXAA、MSAA、SSAA、TAA、SMAA
- DLSS
- FSR
- 动态分辨率

**7. 图形 API 与 Shader**

- OpenGL、OpenGL ES、DirectX 11/12、Vulkan
- Metal
- HLSL、GLSL
- ShaderLab、Shader Variant、Shader Keyword、Shader Graph、Compute Shader
- Uniform Buffer、Vertex Buffer、Index Buffer
- GPU Instancing

### **游戏引擎核心原理**

**1. 引擎架构**

- Game Loop
- Tick System
- Delta Time
- 固定时间步长、可变时间步长
- 游戏逻辑帧与渲染帧
- 帧率控制、垂直同步（VSync）
- 双缓冲与三缓冲
- 主线程与渲染线程、逻辑线程与物理线程
- 场景管理、Scene Graph
- 对象生命周期
- 组件化架构
- GameObject-Component
- ECS
- Data-Oriented Design（DOD）
- AoS 与 SoA
- 引擎模块化、反射系统、序列化系统
- 事件系统
- 内存管理系统

**2. 资源管理**

- 资源加载与卸载、同步加载与异步加载
- 资源依赖管理
- 资源生命周期、资源引用计数
- 资源缓存、LRU 缓存
- 资源预加载
- 资源池、对象池
- 资源打包、资源分包、资源去重
- 资源流式加载、场景流式加载
- 资源版本管理
- 增量更新、热更新
- CDN
- Asset Pipeline
- GUID 与资源索引

### **游戏物理**

**1. 基础物理**

- 牛顿运动定律、速度与加速度
- 力与冲量、动量与角动量、力矩
- 转动惯量、摩擦力、重力
- 刚体动力学、运动学刚体、静态刚体

**2. 碰撞检测**

- Collider
- Trigger
- Broad Phase
- Narrow Phase
- Sweep and Prune
- Spatial Partitioning
- AABB 碰撞检测、OBB 碰撞检测
- SAT 分离轴定理
- GJK 算法、EPA 算法
- Raycast
- SphereCast
- BoxCast
- 离散碰撞检测（DCD）、连续碰撞检测（CCD）
- 碰撞穿透、碰撞响应、碰撞层与碰撞掩码

**3. 物理模拟**

- 约束求解
- 关节系统
- 布料模拟
- 软体模拟
- 流体模拟
- Ragdoll
- Character Controller
- PhysX、Havok、Chaos Physics、Box2D

### **游戏动画**

- 骨骼动画、顶点动画、蒙皮动画
- Skinning
- Linear Blend Skinning
- Dual Quaternion Skinning
- 关键帧动画
- 动画插值
- 动画状态机
- 动画混合
- Blend Tree、Blend Space
- 动画分层、动画遮罩
- Additive Animation
- Root Motion
- In-Place Animation
- FK 正向运动学、IK 逆向运动学、FABRIK、CCD IK
- 动画重定向（Retargeting）
- 动画事件、动画压缩、动画同步
- Motion Matching
- GPU Skinning
- 程序化动画

### **游戏 AI**

**1. 决策系统**

- FSM 有限状态机、HFSM 分层状态机、行为树（Behavior Tree）、Blackboard
- GOAP
- Utility AI
- 决策树
- 感知系统
- 仇恨系统
- AI 状态管理

**2. 寻路与移动**

- A* 算法、Dijkstra 算法
- JPS、HPA*、D* 算法
- NavMesh、Navigation Graph
- Funnel Algorithm
- 路径平滑
- Steering Behaviors
- Boids
- 群体寻路
- RVO、ORCA
- 动态避障
- 局部寻路、全局寻路

### **游戏网络同步**

**1. 网络架构**

- Client-Server 架构、P2P 架构
- Dedicated Server、Listen Server
- 权威服务器、客户端权威
- 网络 Tick
- 网络消息分发
- 网络对象生命周期
- 网络序列化
- Delta Compression
- 网络带宽控制
- AOI 兴趣区域管理

**2. 游戏同步机制**

- 帧同步（Lockstep）、状态同步（State Synchronization）、快照同步（Snapshot Synchronization）
- 确定性模拟、确定性随机数
- 固定逻辑帧
- 输入同步
- 状态复制（Replication）
- 客户端预测
- 服务器校正
- Server Reconciliation
- 实体插值
- 实体外推、延迟补偿
- 时间同步
- Rollback 回滚
- Re-simulation
- 追帧机制
- 断线重连
- 中途加入
- 战斗录像与回放
- 网络抖动
- 丢包模拟
- 弱网优化

### **游戏业务系统开发**

**1. 战斗系统**

- 角色属性系统、技能系统
- Buff/Debuff 系统、伤害计算系统
- 战斗状态机
- 技能时间轴
- 技能配置系统、技能冷却
- 技能前摇与后摇
- 技能打断、连招系
- Hitbox 与 Hurtbox
- 命中检测、投射物系统
- 战斗事件系统
- 战斗表现与逻辑分离
- 战斗数值系统
- Gameplay Ability System

**2. 通用业务系统**

- 背包系统、道具系统
- 装备系统、任务系统
- 成就系统、商城系统
- 邮件系统、好友系统
- 聊天系统、排行榜系统
- 红点系统、新手引导系统
- 配置表系统、存档系统
- 场景切换系统、相机系统
- 输入系统、音频系统、特效系统、本地化系统

**3. UI 系统**

- UI 层级管理、UI 生命周期
- UI 路由、UI 事件分发、UI 事件穿透
- UI 适配、分辨率适配
- 安全区域（Safe Area）
- 锚点与布局
- UI 动画、UI 合批
- UI Overdraw
- 虚拟列表、循环列表、数据绑定
- MVC、MVP、MVVM

### **游戏性能优化**

**1. CPU 优化**

- CPU Profiling
- 主线程瓶颈、多线程优化
- Job System
- SIMD
- CPU Cache 优化
- 数据局部性
- 函数调用开销、虚函数调用开销
- 高频 Update 优化
- 分帧处理、时间切片
- 异步任务调度

**2. GPU 与渲染优化**

- GPU Profiling
- Draw Call 优化
- SetPass Call 优化
- 静态合批、动态合批
- SRP Batcher
- GPU Instancing
- Frustum Culling、Occlusion Culling、Distance Culling
- LOD、HLOD
- Impostor
- Overdraw 优化、Fill Rate、Shader 优化、Shader Variant 裁剪
- 纹理带宽优化、顶点数量优化、面片数量优化
- 光照烘焙
- 阴影优化
- GPU Stall
- CPU-GPU 同步

**3. 内存优化**

- 内存分配与释放
- 内存池
- 对象池
- 内存碎片
- 内存泄漏
- 内存峰值
- GC Alloc
- GC Spike
- Incremental GC
- 资源引用泄漏
- 纹理内存
- Mesh 内存
- 音频内存
- 显存管理
- OOM
- Memory Profiling

**4. 加载与移动端优化**

- 启动速度优化
- 首屏加载优化
- 场景加载优化
- 异步资源加载
- Shader 预热
- I/O 优化
- 包体大小优化
- 资源压缩
- 增量下载
- 移动端 GPU 架构
- TBDR
- 功耗优化
- 发热与降频
- 设备分级
- 动态画质调整
- 帧率稳定性
- Frame Pacing
- Frame Time
- 1% Low FPS

### **Unity 专项**

### **1. Unity 基础**

- GameObject
- Component
- Transform
- MonoBehaviour
- ScriptableObject
- Prefab
- Prefab Variant
- Scene
- Unity 生命周期
- Awake、OnEnable、Start
- Update、FixedUpdate、LateUpdate
- OnDisable、OnDestroy
- Unity PlayerLoop
- Unity Coroutine
- Time 系统
- Unity 序列化
- Unity 反射
- Unity Event
- Instantiate 与 Destroy
- UnityEngine.Object
- Unity 对象空值判断

### **2. Unity 渲染**

- Built-in Render Pipeline
- URP
- HDRP
- SRP
- ScriptableRendererFeature
- ScriptableRenderPass
- CommandBuffer
- Material
- MaterialPropertyBlock
- ShaderLab
- Shader Graph
- RenderTexture
- Mesh
- MeshRenderer
- SkinnedMeshRenderer
- Camera Stacking
- SRP Batcher

### **3. Unity UI**

- UGUI
- UI Toolkit
- Canvas
- CanvasScaler
- CanvasRenderer
- RectTransform
- GraphicRaycaster
- EventSystem
- LayoutGroup
- ContentSizeFitter
- ScrollRect
- Canvas Rebuild
- Layout Rebuild
- UI Batch
- Sprite Atlas
- TextMeshPro
- FairyGUI

### **4. Unity 资源管理与热更新**

- Resources
- AssetBundle
- Addressables
- YooAsset
- AssetDatabase
- StreamingAssets
- PersistentDataPath
- AssetBundle 依赖关系
- AssetBundle Manifest
- 资源引用计数
- Resources.UnloadUnusedAssets
- LZ4 与 LZMA
- Mono
- IL2CPP
- HybridCLR
- xLua
- 代码裁剪
- Link.xml
- AOT 泛型补充
- 热更新资源版本控制

### **5. Unity 动画与物理**

- Animator
- Animator Controller
- Animation Clip
- Animator Override Controller
- Avatar
- Mecanim
- Blend Tree
- Animation Rigging
- Playables API
- Timeline
- Cinemachine
- Rigidbody
- Collider
- CharacterController
- Physics.Raycast
- LayerMask
- NavMeshAgent

### **6. Unity 高级技术**

- DOTS
- Unity ECS
- Entity
- ComponentData
- System
- Archetype
- Chunk
- EntityCommandBuffer
- Job System
- Burst Compiler
- NativeArray
- NativeContainer
- Unity Mathematics
- UniTask
- UniRx
- Input System

### **7. Unity 编辑器开发与调试**

- EditorWindow
- CustomEditor
- PropertyDrawer
- SerializedObject
- SerializedProperty
- Gizmos
- Handles
- AssetPostprocessor
- BuildPipeline
- Assembly Definition
- Unity Profiler
- Frame Debugger
- Memory Profiler
- Profile Analyzer
- Unity Test Framework

### **Unreal Engine 专项**

### **1. UE 基础架构**

- UObject
- Actor
- Pawn
- Character
- Component
- ActorComponent
- SceneComponent
- UWorld
- ULevel
- GameMode
- GameState
- PlayerController
- PlayerState
- GameInstance
- Subsystem
- Actor 生命周期
- Tick System
- Tick Group
- CDO
- UObject Outer
- Unreal Gameplay Framework

### **2. UE C++ 与底层机制**

- UCLASS
- USTRUCT
- UPROPERTY
- UFUNCTION
- GENERATED_BODY
- Unreal Header Tool（UHT）
- Unreal Build Tool（UBT）
- UE 反射系统
- UE GC
- UE 序列化
- TArray
- TMap
- TSet
- FString
- FName
- FText
- TSharedPtr
- TWeakPtr
- TWeakObjectPtr
- TSoftObjectPtr
- TObjectPtr
- Delegate
- Multicast Delegate
- Dynamic Delegate
- Task Graph
- Unreal Tasks
- FRunnable
- AsyncTask

### **3. UE 蓝图**

- Blueprint
- Blueprint VM
- Blueprint Function Library
- Blueprint Interface
- Event Dispatcher
- Blueprint Macro
- Construction Script
- Blueprint 与 C++ 交互
- Blueprint 性能优化

### **4. UE 渲染**

- RHI
- Render Thread
- RHI Thread
- RDG
- Mesh Draw Pipeline
- Material System
- Material Instance
- Nanite
- Lumen
- Virtual Shadow Maps
- Virtual Texture
- Niagara
- TSR
- Post Process Volume
- World Partition
- HLOD
- GPU Scene

### **5. UE Gameplay**

- Gameplay Ability System（GAS）
- Ability System Component
- Gameplay Ability
- Gameplay Effect
- Gameplay Attribute
- Gameplay Tag
- Gameplay Cue
- Ability Task
- Enhanced Input
- Gameplay Message System
- Mass Entity
- StateTree
- Smart Objects
- Gameplay Tasks

### **6. UE 动画与 AI**

- Animation Blueprint
- Animation Montage
- Animation Notify
- Blend Space
- Animation State Machine
- Control Rig
- IK Rig
- IK Retargeter
- Motion Matching
- Behavior Tree
- Blackboard
- AI Controller
- AI Perception
- EQS
- Recast NavMesh
- Chaos Physics

### **7. UE 网络**

- Actor Replication
- Property Replication
- RepNotify
- Server RPC
- Client RPC
- NetMulticast RPC
- NetDriver
- NetConnection
- Actor Channel
- Network Role
- Authority
- Autonomous Proxy
- Simulated Proxy
- Network Relevancy
- Network Dormancy
- Replication Graph
- Iris Replication System
- Character Movement Replication
- Network Prediction
- Dedicated Server

### **8. UE UI 与资源管理**

- UMG
- Slate
- Widget Blueprint
- CommonUI
- Invalidation Panel
- Retainer Box
- Asset Manager
- Primary Asset
- Streamable Manager
- Soft Reference
- Hard Reference
- Pak
- IoStore
- Cook
- Packaging
- Chunk
- DLC
- Asset Registry
- Derived Data Cache

### **9. UE 性能分析与工具**

- Unreal Insights
- Stat Commands
- ProfileGPU
- GPU Visualizer
- Memory Insights
- Low Level Memory Tracker
- Unreal Automation Tool（UAT）
- BuildGraph
- Automation Test Framework
- Gameplay Debugger

### **游戏音频与特效**

### **1. 音频系统**

- Audio Source
- Audio Listener
- Audio Mixer
- 2D 音效
- 3D 空间音效
- 音频衰减
- 多普勒效应
- 混响
- 音频流式加载
- 音频压缩
- 音频声部管理
- FMOD
- Wwise
- MetaSounds

### **2. 特效系统**

- 粒子系统
- CPU Particle
- GPU Particle
- Billboard
- Trail
- Ribbon
- Flipbook Animation
- 粒子发射器
- 粒子生命周期
- 粒子碰撞
- 溶解特效
- 扭曲特效
- 屏幕空间特效
- VFX Graph
- Niagara

### **游戏安全与反作弊**

- 客户端数据篡改
- 内存修改
- 网络协议篡改
- 代码注入
- Hook
- 代码混淆
- 资源加密
- 数据完整性校验
- 数值合法性校验
- 服务器权威校验
- 防重放机制
- 客户端行为检测
- 战斗数据校验
- 反作弊系统
- Root 与越狱检测
- 设备指纹
- 安全存储

### **跨平台开发**

- Windows、Android、iOS、macOS、Linux
- WebGL
- 主机平台
- 平台抽象层
- 条件编译
- ABI、ARM 与 x86
- Android JNI、Android NDK、Android Activity 生命周期
- iOS Objective-C/Swift 交互
- Native Plugin
- P/Invoke
- SDK 接入、登录 SDK、支付 SDK、广告 SDK
- 平台权限管理
- 应用生命周期
- 前后台切换
- 移动端内存限制
- 平台兼容性

### **工程化与开发工具**

- Perforce
- Git LFS
- CMake
- MSBuild
- 配置表生成工具
- Excel/CSV/JSON/Protobuf
- Luban
- 资源检查工具
- 编辑器扩展
- 日志系统
- 埋点系统
- Crash 收集
- Crash Dump
- 符号表
- 堆栈分析
- ANR
- GDB
- LLDB
- AddressSanitizer
- Valgrind
- RenderDoc
- NVIDIA Nsight
- PIX
- Xcode Instruments
- Android GPU Inspector

### **游戏客户端系统设计与项目面试**

- 游戏客户端整体架构设计
- 游戏启动流程设计
- 游戏框架设计
- 资源管理框架设计
- 热更新框架设计
- UI 框架设计
- 网络通信框架设计
- 事件框架设计
- 战斗框架设计
- 技能系统设计
- Buff 系统设计
- 背包系统设计
- 红点系统设计
- 配置表系统设计
- 对象池设计
- 任务调度系统设计
- 大世界场景管理设计
- 多人在线同步设计
- 游戏回放系统设计
- 断线重连系统设计
- 性能监控系统设计
- 客户端容错设计
- 模块依赖管理
- 技术选型与架构权衡
- 性能瓶颈定位
- 内存泄漏排查
- 游戏卡顿排查
- 游戏崩溃排查
