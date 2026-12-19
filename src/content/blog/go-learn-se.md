---
title: "Go语言-后端开发相关技术"
description: ''
date: "2026-09-22"
updatedDate: "2026-09-22"
language: zh-CN
tags:
  - Golang
  - 后端开发
categories:
  - Golang
  - 后端开发
comments: false
---

# Go语言-后端开发相关技术

## 测试

TDD（Test Driven Development）

Go语言中的测试依赖go test命令。编写测试代码和编写普通的Go代码过程是类似的。

go test命令是一个按照一定约定和组织的测试代码的驱动程序。在包目录内，所有以_test.go为后缀名的源代码文件都是go test测试的一部分，不会被go build编译到最终的可执行文件中。

在`*_test.go`文件中有三种类型的函数，单元测试函数、基准测试函数和示例函数。

| 类型     | 格式                  | 作用                           |
| -------- | --------------------- | ------------------------------ |
| 测试函数 | 函数名前缀为Test      | 测试程序的一些逻辑行为是否正确 |
| 基准函数 | 函数名前缀为Benchmark | 测试函数的性能                 |
| 示例函数 | 函数名前缀为Example   | 为文档提供示例文档             |

go test命令会遍历所有的`*_test.go`文件中符合上述命名规则的函数，然后生成一个临时的main包用于调用相应的测试函数，然后构建并运行、报告测试结果，最后清理测试中生成的临时文件。

### 单元测试

Golang单元测试对文件名和方法名，参数都有很严格的要求：

- 文件名必须以xx_test.go命名 
- 方法必须是Test[ ^ a-z]开头 
- 方法参数必须`t *testing.T` 
- 使用go test执行单元测试

go test是go语言自带的测试工具，其中包含的是两类，单元测试和性能测试

通过go help test可以看到go test的使用说明：

格式形如： go test [-c] [-i] [build flags] [packages] [flags for test binary]



每个测试函数必须导入testing包，测试函数的基本格式（签名）如下：

```go
func TestName(t *testing.T){
    // ...
}
```

测试函数的名字必须以Test开头，可选的后缀名必须以大写字母开头。其中参数t用于报告测试失败和附加的日志信息。

```go
func TestAdd(t *testing.T){ ... }
func TestSum(t *testing.T){ ... }
```

一个软件程序也是由很多单元组件构成的。单元组件可以是函数、结构体、方法和最终用户可能依赖的任意东西。

单元测试是一些利用各种方法测试单元组件的程序，它会将结果与预期输出进行比较。



测试覆盖率是你的代码被测试套件覆盖的百分比。通常我们使用的都是语句的覆盖率，也就是在测试中至少被运行一次的代码占总代码的比例。

Go提供内置功能来检查你的代码覆盖率。我们可以使用go test -cover来查看测试覆盖率。



### 基准压力测试

基准测试就是在一定的工作负载之下检测程序性能的一种方法。基准测试的基本格式如下：

```go
func BenchmarkName(b *testing.B){
    // ...
}
```

基准测试以Benchmark为前缀，需要一个`*testing.B`类型的参数b，基准测试必须要执行b.N次，这样的测试才有对照性，b.N的值是系统根据实际情况去调整的，从而保证测试的稳定性。



性能比较函数通常是一个带有参数的函数，被多个不同的Benchmark函数传入不同的值来调用。



`func (b *B) RunParallel(body func(*PB))`会以并行的方式执行给定的基准测试。

RunParallel会创建出多个goroutine，并将b.N分配给这些goroutine执行， 其中goroutine数量的默认值为GOMAXPROCS。用户如果想要增加非CPU受限（non-CPU-bound）基准测试的并行性， 那么可以在RunParallel之前调用SetParallelism 。RunParallel通常会与-cpu标志一同使用。



### 压力测试

Go语言中自带有一个轻量级的测试框架testing和自带的go test命令来实现单元测试和性能测试，testing框架和其他语言中的测试框架类似，你可以基于这个框架写针对相应函数的测试用例，也可以基于该框架写相应的压力测试用例。

注意：go test命令只能在一个相应的目录下执行所有文件



## Gin框架

- Gin是一个golang的微框架，封装比较优雅，API友好，源码注释比较明确，具有快速灵活，容错方便等特点
- 对于golang而言，web框架的依赖要远比Python，Java之类的要小。自身的`net/http`足够简单，性能也非常不错
- 借助框架开发，不仅可以省去很多常用的封装带来的时间，也有助于团队的编码风格和形成规范

```go
func main() {
    // 1.创建路由
   r := gin.Default()
   // 2.绑定路由规则，执行的函数
   // gin.Context，封装了request和response
   r.GET("/", func(c *gin.Context) {
      c.String(http.StatusOK, "hello World!")
   })
   
   r.POST("/xxxpost",getting)
   r.PUT("/xxxput")
   // 3.监听端口，默认在8080
   // Run("里面不指定端口号默认为8080") 
   r.Run(":8000")
}
```

Restful API (Representational State Transfer):URL定位资源，用HTTP描述操作

1.获取文章 /blog/getXxx Get blog/Xxx

2.添加 /blog/addXxx POST blog/Xxx

3.修改 /blog/updateXxx PUT blog/Xxx

4.删除 /blog/delXxxx DELETE blog/Xxx























































## 微服务

- 使用一套小服务来开发单个应用的方式，每个服务运行在独立的进程里，一般采用轻量级的通讯机制互联，并且它们可以通过自动化的方式部署

- 单一功能
- 微服务是设计思想，不是量的体现

特点：

- 单一职责
- 轻量级的通信，通信与平台和语言无关，http是轻量的，例如java的RMI属于重量的
- 隔离性，数据隔离
- 有自己的数据
- 技术多样性



使用技术栈：

1. 硬件层：用docker+k8s去解决

2. 通信层：

   1. 网络传输，用RPC（远程过程调用）

      - HTTP传输，GET POST PUT DELETE

      - 基于TCP，更靠底层，RPC基于TCP，Dubbo，gRPC，Thrift

   2. 知道调用谁，用服务注册和发现

   3. 分布式数据同步：etcd，consul，zk     
   
3. 应用平台层：云管理平台、监控平台、日志管理平台；服务管理平台，测试发布平台；服务治理平台
4. 微服务层：微服务框架实现业务逻辑

### RPC

- 远程过程调用（Remote Procedure Call，RPC）是一个计算机通信协议:允许运行于一台计算机的程序调用另一台计算机的子程序，而程序员无需额外地为这个交互作用编程

- golang写RPC程序，必须符合4个基本条件，不然RPC用不了
  - 结构体字段首字母要大写，可以别人调用
  - 函数名必须首字母大写
  - 函数第一参数是接收参数，第二个参数是返回给客户端的参数，必须是指针类型
  - 函数还必须有一个返回值error

微服务架构下数据交互一般是对内 RPC，对外 REST
将业务按功能模块拆分到各个微服务，具有提高项目协作效率、降低模块耦合度、提高系统可用性等优点，但是开发门槛比较高，比如 RPC 框架的使用、后期的服务监控等工作
一般情况下，我们会将功能代码在本地直接调用，微服务架构下，我们需要将这个函数作为单独的服务运行，客户端通过网络调用



### Raft

Raft是consoul和etcd的核心算法. 提供了一种在计算系统集群中分布状态机的通用方法，确保集群中的每个节点都同意一系列相同的状态转换。 有许多开源参考实现。

- 一个Raft集群包含若干个服务器节点，通常是5个，这允许整个系统容忍2个节点的失效，每个节点处于以下三种状态之一
  - follower（跟随者） ：所有节点都以 follower 的状态开始。如果没收到 leader消息则会变成 candidate状态
  - candidate（候选人）：会向其他节点“拉选票”，如果得到大部分的票则成为leader，这个过程就叫做Leader选举(Leader Election)
  - leader（领导者）：所有对系统的修改都会先经过leader

Raft一致性算法：通过选出一个leader来简化日志副本的管理，例如，日志项(log entry)只允许从leader流向follower。

- 基于leader的方法，Raft算法可以分解成三个子问题
  - Leader election (领导选举)：原来的leader挂掉后，必须选出一个新的leader
  - Log replication (日志复制)：leader从客户端接收日志，并复制到整个集群中
  - Safety (安全性)：如果有任意的server将日志项回放到状态机中了，那么其他的server只会回放相同的日志项

Leader election (领导选举)：

使用一种心跳机制来触发领导人选举。

- 当服务器程序启动时，节点都是 follower(跟随者) 身份
- 如果一个跟随者在一段时间里没有接收到任何消息，也就是选举超时，然后他就会认为系统中没有可用的领导者然后开始进行选举以选出新的领导者
- 要开始一次选举过程，follower 会给当前term加1并且转换成candidate状态，然后它会并行的向集群中的其他服务器节点发送请求投票的 RPCs 来给自己投票。
- 候选人的状态维持直到发生以下任何一个条件发生的时候
  - 他自己赢得了这次的选举
  - 其他的服务器成为领导者
  - 一段时间之后没有任何一个获胜的人

Log replication (日志复制)：

- 当选出 leader 后，它会开始接收客户端请求，每个请求会带有一个指令，可以被回放到状态机中
- leader 把指令追加成一个log entry，然后通过AppendEntries RPC并行地发送给其他的server，当该entry被多数server复制后，leader 会把该entry回放到状态机中，然后把结果返回给客户端
- 当 follower 宕机或者运行较慢时，leader 会无限地重发AppendEntries给这些follower，直到所有的follower都复制了该log entry
- raft的log replication要保证如果两个log entry有相同的index和term，那么它们存储相同的指令
- leader在一个特定的term和index下，只会创建一个log entry



### gRPC

gRPC由google开发，是一款语言中立、平台中立、开源的远程过程调用系统。gRPC客户端和服务端可以在多种环境中运行和交互，例如用java写一个服务端，可以用go语言写客户端调用。

- 微服务架构中，由于每个服务对应的代码库是独立运行的，无法直接调用，彼此间的通信就是个大问题
- gRPC可以实现微服务，将大的项目拆分为多个小且独立的业务模块，也就是服务，**各服务间使用高效的protobuf协议**进行RPC调用，gRPC默认使用protocol buffers，这是google开源的一套成熟的结构数据序列化机制（当然也可以使用其他数据格式如JSON）
- 可以用proto files创建gRPC服务，用message类型来定义方法参数和返回类型



### protobuf协议

文件以.proto做为文件后缀，除结构定义外的语句以分号结尾
结构定义可以包含：message、service、enum
rpc方法定义结尾的分号可有可无
Message命名采用驼峰命名方式，字段命名采用小写字母加下划线分隔方式

```
message SongServerRequest {
      required string song_name = 1;
  }
```

Enums类型名采用驼峰命名方式，字段命名采用大写字母加下划线分隔方式‘

```
enum Foo {
      FIRST_VALUE = 1;
      SECOND_VALUE = 2;
  }
```

Service与rpc方法名统一采用驼峰式命名



```go
grpc-demo/
├── go.mod
├── proto/
│   └── hello.proto        # 1. 接口定义文件（约定双方通信协议）
├── server/
│   └── main.go            # 2. 服务端代码
└── client/
    └── main.go            # 3. 客户端代码
```

```go
syntax = "proto3";

package hello;

// 指定生成的 Go 代码所在的包路径
option go_package = "./proto;hello";

// 1. 定义微服务接口
service Greeter {
  // 定义一个远程调用方法：接收 HelloRequest，返回 HelloReply
  rpc SayHello (HelloRequest) returns (HelloReply);
}

// 2. 定义请求参数结构
message HelloRequest {
  string name = 1; // 1 是字段编号（二进制序列化时的唯一标识，不是默认值）
}

// 3. 定义响应数据结构
message HelloReply {
  string message = 1;
}
```

```sh
# 编译生成 Go 胶水代码
# 执行后会在 proto/ 目录下自动生成 hello.pb.go（数据结构）和 hello_grpc.pb.go（客户端/服务端接口代码）
protoc --go_out=. --go-grpc_out=. proto/hello.proto
```

```go
// 服务端 (server/main.go
package main
import (
	"net"
	pb "grpc-demo/proto" // 引入自动生成的 proto 包
	"google.golang.org/grpc"
)

// 1. 定义服务端结构体，嵌入 UnimplementedGreeterServer 以保证向前兼容
type greeterServer struct {
	pb.UnimplementedGreeterServer
}

// 2. 实现 proto 中定义的 SayHello 方法（真正的业务逻辑在这里）
func (s *greeterServer) SayHello(ctx context.Context, req *pb.HelloRequest) (*pb.HelloReply, error) {
	log.Printf("收到客户端请求，Name: %s", req.GetName())
	return &pb.HelloReply{
		Message: "Hello, " + req.GetName() + "!",
	}, nil
}

func main() {
	// 3. 监听本地 TCP 50051 端口
	lis, err := net.Listen("tcp", ":50051")
	if err != nil {
		log.Fatalf("监听端口失败: %v", err)
	}
	// 4. 创建 gRPC 服务器实例
	s := grpc.NewServer()

	// 5. 将业务实现注册到 gRPC 服务器上
	pb.RegisterGreeterServer(s, &greeterServer{})

	fmt.Println("gRPC 服务端已启动，监听端口 :50051 ...")
	// 6. 阻塞运行，等待客户端连接
	if err := s.Serve(lis); err != nil {
		log.Fatalf("启动服务失败: %v", err)
	}
}
```

```go
// 编写客户端 (client/main.go
package main
import (
	pb "grpc-demo/proto"
	"google.golang.org/grpc"
	"google.golang.org/grpc/credentials/insecure"
)
func main() {
	// 1. 建立到服务端的连接（本地演示禁用 TLS 加密传输）
	conn, err := grpc.NewClient("127.0.0.1:50051", grpc.WithTransportCredentials(insecure.NewCredentials()))
	
    if err != nil {
		log.Fatalf("连接服务端失败: %v", err)
	}
	defer conn.Close() // 程序退出时关闭连接

	// 2. 基于连接创建 gRPC 客户端存根（Stub）
	client := pb.NewGreeterClient(conn)

	// 3. 设置 3 秒超时控制（生产环境必备，防止网络卡死）
	ctx, cancel := context.WithTimeout(context.Background(), 3*time.Second)
	defer cancel()

	// 4. 像调用本地 Go 函数一样，直接调用远程的 SayHello 方法
	resp, err := client.SayHello(ctx, &pb.HelloRequest{Name: "Alice"})
	if err != nil {
		log.Fatalf("RPC 调用失败: %v", err)
	}
	// 5. 打印服务端返回的结果
	fmt.Println("服务端响应:", resp.GetMessage()) // 输出: 服务端响应: Hello, Alice!
}
```







## 项目结构

一个典型的 Go 服务：

```
user-service/
├── cmd/
│   └── server/
│       └── main.go
├── internal/
│   ├── handler/
│   ├── service/
│   ├── repository/
│   ├── model/
│   └── config/
├── go.mod
├── go.sum
└── Dockerfile
```

`cmd` 是 command 的缩写，用于存放可执行程序的入口。一个 Go 项目可以编译出多个独立的可执行程序：

```
cmd/
├── server/
│   └── main.go
├── worker/
│   └── main.go
├── migrate/
│   └── main.go
└── cli/
    └── main.go
```

它们可以共享同一套业务代码，但是承担不同的运行职责。

通常 `main.go` 只负责加载配置、初始化依赖、启动服务和优雅退出，不应该包含大量业务逻辑。



`internal/`**：内部实现**

> 只要一个目录被命名为 `internal`，Go 编译器就会强制执行一条规则：**该目录下的代码，只能被它的直接父目录及其子目录下的代码导入（import）**。
>
> - 找到 `internal` 所在的上一级文件夹，给这个文件夹画一个圈。圈里的所有文件，都能调用这个 `internal` 里的内容；圈外的所有文件，一律不准调用。
>
> ```
> my-app/
> └── internal/
>     ├── ╭───────────── 【作用域圈】 ─────────────╮
>     │   │ order/  <-- 目标 internal 的上一级     │
>     │   │ ├── create.go    (在圈内 ✅ 可以调用)   │
>     │   │ ├── cancel.go    (在圈内 ✅ 可以调用)   │
>     │   │ └── internal/    <-- 目标 internal     │
>     │   │     └── calc.go                        │
>     │   ╰────────────────────────────────────────╯
>     │
>     └── user/              (在圈外 ❌ 禁止调用)
>         └── profile.go
> ```
>
> **编译器的检查算法极其简单：** 当代码 A 想要 `import` 代码 B（且 B 的路径里包含 `internal`）时，Go 编译器会截取 B 路径中 `internal` **前面的那一段前缀**，要求 A 的路径**必须以这段前缀开头**。
>
> - **B 的路径（被导入）**：`my-app/internal/order`
>   - 截取 `internal` 前面的前缀：`my-app/`
> - **允许导入的 A（合法）**：
>   - `my-app/main.go`（前缀是 `my-app/` -> **匹配，允许**）
>   - `my-app/cmd/main.go`（前缀是 `my-app/` -> **匹配，允许**）
>   - `my-app/internal/user/service.go`（前缀是 `my-app/` -> **匹配，允许**）
> - **禁止导入的 A（报错）**：
>   - `other-project/main.go`（前缀不是 `my-app/` -> **不匹配，编译报错！**）

- 防止外部项目依赖你的内部实现（保护 API 边界）：

  > 所有的包（Package）只要首字母大写就是公开（Public）的，任何人在 GitHub 上只要 go get 你的仓库，就能直接引用里面的任何包。

- 限制项目内部模块之间的“乱引用”（架构解耦）

- 明确区分“可执行入口”与“核心实现”：

  **`cmd/`**：只放程序的入口（`main.go`），负责解析命令行参数、加载配置、初始化依赖并启动服务，代码越薄越好。

  **`internal/`**：存放所有的核心业务逻辑、数据访问层（DAO/Repository）、领域模型等。



| 目录           | 职责                     | Go 强制约束 |
| -------------- | ------------------------ | ----------- |
| `cmd/`         | 可执行程序入口           | 否          |
| `internal/`    | 私有实现代码             | 是          |
| `pkg/`         | 通常用于可对外复用的代码 | 否          |
| `api/`         | API 接口协议             | 否          |
| `configs/`     | 配置文件                 | 否          |
| `deployments/` | 部署资源                 | 否          |



真正的分布式微服务项目组织：

```
ecommerce/
├── services/
│   ├── user/
│   │   ├── cmd/
│   │   ├── internal/
│   │   ├── migrations/
│   │   └── Dockerfile
│   │
│   ├── order/
│   │   ├── cmd/
│   │   ├── internal/
│   │   ├── migrations/
│   │   └── Dockerfile
│   │
│   ├── payment/
│   │   ├── cmd/
│   │   ├── internal/
│   │   └── Dockerfile
│   │
│   └── inventory/
│       ├── cmd/
│       ├── internal/
│       └── Dockerfile
│
├── gateway/
│   ├── cmd/
│   └── internal/
│
├── api/
│   ├── proto/
│   │   ├── user/v1/
│   │   ├── order/v1/
│   │   └── payment/v1/
│   └── openapi/
│
├── gen/
│   └── go/
│
├── pkg/
│   ├── logger/
│   ├── tracing/
│   ├── middleware/
│   ├── messaging/
│   └── errors/
│
├── deployments/
│   ├── docker/
│   ├── kubernetes/
│   └── helm/
│
├── infrastructure/
│   └── terraform/
│
├── tests/
│   ├── integration/
│   └── e2e/
│
├── scripts/
├── docs/
├── .github/workflows/
├── go.mod
├── go.sum
├── Makefile
└── README.md
```

- 整个系统的运行架构 不等于 文件夹结构。



**每个微服务内部应该怎么划分**

- `internal/` 只是一个容器，里面如何组织才决定你的代码架构。

**方案 A：传统分层架构（Layered Architecture）**

- 优点是简单、直观、开发速度快。缺点是随着业务复杂度上升，`service/` 容易变得臃肿，业务逻辑和基础设施也容易耦合。
- 适合 CRUD 服务、小型微服务和早期项目。

```
order/
├── cmd/
│   └── server/
│       └── main.go
└── internal/
    ├── handler/
    │   └── order.go
    ├── service/
    │   └── order.go
    ├── repository/
    │   └── order.go
    ├── model/
    │   └── order.go
    └── config/
```

**方案 B：DDD + Clean Architecture**

- 业务复杂的微服务

| 层级           | 职责                                 |
| -------------- | ------------------------------------ |
| Domain         | 核心业务规则、实体、领域事件         |
| Application    | 用例、事务管理、业务流程编排         |
| Infrastructure | 数据库、缓存、消息队列、外部服务实现 |
| Transport      | HTTP、gRPC、消息消费者               |
| Bootstrap      | 依赖注入、配置、生命周期管理         |

- 订单领域不需要知道数据库使用的是 MySQL、PostgreSQL 还是 MongoDB。只定义自己需要的接口。

  然后由 `infrastructure/persistence/postgres/` 提供具体实现。

```
order/
├── cmd/
│   ├── server/
│   │   └── main.go
│   └── worker/
│       └── main.go
│
├── internal/
│   ├── domain/
│   │   └── order/
│   │       ├── entity.go
│   │       ├── value_object.go
│   │       ├── repository.go
│   │       ├── event.go
│   │       └── errors.go
│   │
│   ├── application/
│   │   ├── command/
│   │   │   ├── create_order.go
│   │   │   └── cancel_order.go
│   │   ├── query/
│   │   │   └── get_order.go
│   │   └── port/
│   │       ├── payment.go
│   │       └── publisher.go
│   │
│   ├── infrastructure/
│   │   ├── persistence/
│   │   │   └── postgres/
│   │   ├── cache/
│   │   │   └── redis/
│   │   ├── messaging/
│   │   │   └── kafka/
│   │   └── client/
│   │       ├── payment/
│   │       └── inventory/
│   │
│   ├── transport/
│   │   ├── grpc/
│   │   ├── http/
│   │   └── consumer/
│   │
│   └── bootstrap/
│       ├── config.go
│       └── app.go
│
├── migrations/
├── Dockerfile
└── README.md
```



**多个微服务 各自拥有** `cmd/`

```
project/
└── services/
    ├── user/
    │   ├── cmd/
    │   └── internal/
    ├── order/
    │   ├── cmd/
    │   └── internal/
    └── payment/
        ├── cmd/
        └── internal/
```

- 服务边界更明确，适合独立构建、部署和长期维护。

-  Go 的 `internal` 机制可以帮助隔离微服务：

  ```
  services/order/internal/domain/
  services/user/internal/domain/
  ```

  如果所有服务都放在根目录的 `internal/` 中，它们通常可以相互导入。



## **微服务目录设计中最容易犯的错误**

- **过度共享** `pkg/`：日志、链路追踪等通用技术能力可以共享，但不要把所有服务的业务实体、业务逻辑和 Repository 都放进去。
- **直接调用其他微服务的内部代码**：服务之间应该通过明确的 API 或事件协议通信。
- **多个服务直接操作同一套业务表**：可以共享数据库实例，但应明确数据所有权。
- **为了架构而架构**：一个只有几个 CRUD 接口的服务，没有必要强行引入 DDD、CQRS、事件溯源。
- **把文件夹拆分当成微服务拆分**：目录独立不代表运行时独立。



## Java微服务结构

- Java 和 Go 在业务架构上其实没有本质区别，区别主要在于工程组织方式。



```
order-service/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/example/order/
│   │   │       ├── OrderApplication.java
│   │   │       ├── controller/
│   │   │       ├── service/
│   │   │       ├── repository/
│   │   │       ├── entity/
│   │   │       ├── dto/
│   │   │       ├── config/
│   │   │       └── exception/
│   │   └── resources/
│   │       ├── application.yml
│   │       └── db/migration/
│   └── test/
│       └── java/
├── pom.xml
├── Dockerfile
└── README.md
```

采用 DDD + Clean Architecture：

```
order-service/
├── src/main/java/com/example/order/
│   ├── OrderApplication.java
│   ├── domain/
│   ├── application/
│   ├── infrastructure/
│   └── interfaces/
├── src/main/resources/
├── src/test/
├── pom.xml
└── Dockerfile
```



| 语言       | 常见源码目录        | 封装机制                      |
| ---------- | ------------------- | ----------------------------- |
| Go         | `internal/`、`cmd/` | 大小写、特殊导入路径          |
| Java       | `src/main/java/`    | 访问修饰符、JPMS              |
| C#         | `src/` 或项目根目录 | `private`、`internal`、程序集 |
| Rust       | `src/`              | `pub`、`pub(crate)`、模块     |
| TypeScript | `src/`              | `export`、package exports     |
| Python     | `src/` 或包名目录   | 下划线命名约定                |
| C++        | `src/`、`include/`  | 访问修饰符、头文件、模块      |



**跨语言通用的微服务目录结构**：

```sh
distributed-system/
├── services/
│   ├── gateway/             # Go
│   │   ├── cmd/
│   │   ├── internal/
│   │   └── go.mod
│   │
│   ├── order/               # Java
│   │   ├── src/
│   │   └── pom.xml
│   │
│   ├── recommendation/      # Python
│   │   ├── src/
│   │   └── pyproject.toml
│   │
│   └── matching-engine/     # Rust
│       ├── src/
│       └── Cargo.toml
│
├── contracts/
│   ├── proto/
│   ├── openapi/
│   └── events/
│
├── infrastructure/
│   └── terraform/
├── deployments/
│   ├── kubernetes/
│   └── helm/
├── tests/
├── scripts/
├── docs/
└── README.md
```

