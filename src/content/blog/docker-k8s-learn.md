---
title: "docker&k8s云原生开发"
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

# docker&k8s云原生开发



1.熟练使用与排障

只要服务跑在生产集群上，就必须具备基础操作与故障排查能力：   

- **核心对象配置：** 熟练编写 `Deployment`、`StatefulSet`、`Job`、`Service`、`ConfigMap`、`Secret` 以及持久化存储 `PV/PVC`（挂载模型权重盘和数据集盘）。   
- **GPU 资源申请与拓扑感知：** 懂得如何在 YAML 中声明 `[nvidia.com/gpu](https://nvidia.com/gpu)` 资源限制、配置节点亲和性（NodeAffinity）与污点容忍（Tolerations），把训练任务精准调度到带 NVLink 或特定型号（如 H100/H800）的机器上。
- **高频排障能力：** 看到容器报 `OOMKilled`（显存/内存溢出）、`CrashLoopBackOff`、`ImagePullBackOff` 或 Pod 卡在 `Pending` 状态时，能迅速通过 `kubectl describe`、`kubectl logs` 定位是镜像太大拉取超时、共享内存 `/dev/shm` 不足（PyTorch DataLoader 常见崩溃原因），还是 RDMA 网卡未挂载成功。   



当你要搭建或维护企业级 AI 训练/推理平台时，原生 K8s 调度器无法直接满足大模型需求，必须掌握以下核心生态组件：   

- **GPU 硬件抽象与切分：** 理解 **NVIDIA GPU Operator** 的工作原理，以及 GPU 虚拟化/切分方案（如 MIG 物理切分、Time-Slicing 时间片共享、HAMi / Volcano vGPU 显存算力隔离），解决小模型推理或开发机“占着整张卡却只用 10% 显存”的浪费问题。
- **批量调度与组调度（Gang Scheduling）：** 原生 K8s 是逐个创建 Pod 的，而分布式训练需要 64 个 Pod **同时就绪才能启动**（如果只起 63 个就会死锁空等）。必须掌握 **Volcano** 或 **Kueue** 调度器，实现队列管理、抢占式调度和全有或全无的 Gang Scheduling。
- **高性能网络与存储插件：** 理解 **Multus CNI**（多网卡绑定，让业务流量走普通以太网，训练梯度同步走高速 InfiniBand/RoCE 网卡）与 **GPUDirect RDMA** 在容器内的透传配置；掌握 **JuiceFS / Lustre CSI** 存储插件挂载。
- **AI 专用编排框架：** 熟悉 **KubeRay**（在 K8s 上管理 Ray 集群）、**Kubeflow Training Operator**（管理 `PyTorchJob`、`MPIJob`）以及 **KServe / LeaderWorkerSet (LWS)**（管理跨多机多卡的大模型推理实例）。  



3 层：二次开发与自定义控制器（AI 平台/调度方向高级要求）

能够针对业务痛点扩展 K8s API、定制调度算法或开发自动化运维组件——这就直接进入了“Go 云原生 K8s 开发”的领域。



Go 云原生 K8s 开发：因为 Kubernetes 及其整个云原生生态（Docker、etcd、Prometheus、Istio、Volcano 等）几乎全部是用 **Go 语言**编写的，所以行业里常把围绕 K8s 生态的底层基础设施研发统称为“Go 云原生开发”。

**把 K8s 当作分布式操作系统，去扩展它的内核能力**。核心包含三大开发方向：

> 不是用 Go 写普通的增删改查（CRUD）Web 接口。

1. **CRD + Operator 开发（最核心、最常见）：**   
   - **原理：** K8s 原生只认识 `Pod`、`Deployment` 这种通用概念。如果你想让 K8s 原生认识什么是“一个分布式大模型训练任务”或“一个 PD 分离的推理集群”，就需要通过 **CRD（自定义资源定义）** 定义新的 YAML 规范，再用 Go 语言基于 **Kubebuilder** 或 **Operator-SDK** 编写 **Controller（控制器）**。   
   - **工作机制（调谐循环 Reconcile Loop）：** 控制器通过 `Informer` 机制监听集群状态变化，不断对比“用户期望的状态（Spec）”和“当前实际状态（Status）”，一旦发现偏离（例如某个推理节点挂了），就自动调用 K8s API 拉起新节点、重新注册路由，实现全自动自愈。   
2. **自定义调度器（Scheduler Framework / Plugin）：**
   - 利用 Go 语言实现 K8s 调度框架的扩展接口（如 Filter 过滤、Score 打分），根据自定义指标（例如机柜电力拓扑、NVLink 互联带宽、或各节点的 KV Cache 剩余显存）来决定把 Pod 调度到哪台物理机上。
3. **准入控制与设备插件（Admission Webhook & Device Plugin）：**
   - **Webhook：** 在用户提交 Pod 创建请求拦截修改（例如自动往每个训练 Pod 里注入 NCCL 环境变量和监控 Sidecar）。
   - **Device Plugin：** 用 Go 实现 gRPC 接口，向 Kubelet 上报自定义加速卡（如国产 NPU、GPU 切分后的虚拟设备）的库存与健康状态。





大模型涉及的K8S开发：

**大模型训练任务容错与自愈 Operator（高频需求）：**   

- **业务痛点：** 千卡训练跑了 3 天，突然某台机器发生 GPU 硬件报错（Xid Error）或 IB 网卡掉线。如果靠人工半夜起来重启，极其浪费昂贵的算力。
- **K8s 开发实战：** 用 Go 写一个训练守护 Operator，实时监听底层硬件监控事件；一旦捕获到某张卡硬件故障，控制器自动给该节点打上污点（Taint）隔离，同时优雅终止当前训练任务、从隔离池拉起备用机器，并自动加载最近一次的 Checkpoint 恢复训练。

**大规模推理引擎编排（如 LeaderWorkerSet / AIBrix / dynamo）：**

- **业务痛点：** 部署像 DeepSeek-R1 或 Llama-405B 这样单机装不下的超大模型，或者实现 **PD 分离（Prefill-Decode 分离）** 时，一个推理实例往往跨越 2~4 台机器，且内部有严格的主从（Leader-Worker）启动顺序和点对点通信需求，原生 `Deployment` 完全无法管理这种“成组异构实例”。
- **K8s 开发实战：** 业界开源的 **LWS（LeaderWorkerSet）**、字节跳动的 **AIBrix** 以及各大厂内部推理平台，全都是用 Go 编写的 K8s Operator，专门用来管理跨节点推理组、实现基于请求队列和显存占用的自定义 HPA 自动扩缩容。

**多租户算力池化与潮汐调度开发：**

- **业务痛点：** 白天在线推理流量高，需要占满 70% 的 GPU；半夜推理流量低谷，这批空闲 GPU 需要自动回收给离线训练或批量推理任务使用；第二天早上高峰期来临前再自动抢占回来。
- **K8s 开发实战：** 基于 **Kueue** 或 **Volcano** 用 Go 开发定制化的算力配额管理（Quota）与抢占策略控制器。

**AI Gateway（大模型智能网关）控制面开发：**

- 像 **Higress**、**Envoy AI Gateway** 等云原生 AI 网关，其控制面（Control Plane）也是用 Go 开发的，负责监听 K8s 中推理 Pod 的实时状态与自定义注解，动态下发基于 Token 速率限制和前缀缓存感知的路由规则。





## AI 平台开发 / 算力调度 / 云原生 AI Infra

`Go 语言并发编程` -> `K8s 核心架构与 client-go 源码机制（Informer/Workqueue）` -> `使用 Kubebuilder 实战开发一个简化版的训练任务或模型推理 Operator`

**1.云原生 AI Infra（Cloud-Native AI Infrastructure）**：用云计算与容器化技术（以 Kubernetes、Docker、分布式存储与高速网络为核心），重构和管理底层 AI 硬件集群（GPU / NPU 服务器），支撑大模型训练与推理的基础设施体系。

> 早期的 AI 集群更像传统超算（用 Slurm 排队，直接在裸金属服务器上配环境），存在资源利用率低、环境隔离差、推理与训练集群割裂等问题。现代企业普遍选择把 GPU 算力池化进 **Kubernetes（K8s）**，实现“训练”和“推理”共用底座、弹性扩缩容和标准化交付。

> **懂原理：** 必须清楚 Kubelet 如何通过 Device Plugin 发现 GPU、CNI 网络插件如何配置多网卡（Multus + RDMA）、CSI 存储插件如何挂载分布式文件系统（JuiceFS/Lustre），以及容器运行时（containerd）如何透传显卡设备。
>
> **做开发：** 需要用 Go 语言基于 `client-go` 和 `Kubebuilder` 开发自定义 **Operator**。例如：写一个专门监控 GPU 硬件报错（Xid Error）的控制器，一旦检测到显卡故障，自动给节点打污点、驱逐异常 Pod 并触发训练任务断点续训。

**核心技术栈：**

- **硬件抽象层：** 管理数千张 GPU 卡及 NVLink、InfiniBand / RoCE 高速网络在容器内的透传与通信（NCCL）。
- **分布式存储加速层：** 解决海量语料与 Checkpoint 读写瓶颈（如 JuiceFS、Lustre、S3 缓存加速）。
- **运行时与编排层：** 在 K8s 上运行 KubeRay、vLLM、DeepSpeed 等框架，管理容器生命周期与故障自愈。



**2.算力调度（Compute Scheduling）**：在成百上千台异构服务器（包含不同型号的 GPU，如 H100、L40以及 CPU）构成的集群中，决定“谁的什么任务，在什么时候，占用哪几张卡”的核心算法与系统工程。

核心目标只有：**降本增效（提高 GPU 利用率 MFU，同时保障高优先级任务不卡顿）**。

>  K8s 自定义调度器、Volcano、Kueue、HAMi

> 不需要精通 K8s 的网络或存储细节，但必须把 **K8s Scheduler（调度器）** 吃透。
>
> - **懂原理：** 深入理解 Pod 从 `Pending` 到 `Running` 的全生命周期、调度器的预选（Filter）和优选（Score）阶段、资源配额（ResourceQuota）与抢占（Preemption）机制。
> - **做开发：** 基于 **Volcano**、**Kueue** 或原生 K8s Scheduler Framework，用 Go 语言编写调度插件（Plugin）。例如：实现“拓扑感知调度”（优先把同一个分布式训练任务的 8 个 Pod 塞进同一台拥有 NVLink 的物理机里），或者实现多租户的算力借用与潮汐回收算法。

- **组调度（Gang Scheduling）：** 分布式训练需要 64 个节点同时启动，如果集群只剩 63 张卡，调度器必须把资源留住或等齐了再一起分配，防止占着茅坑却无法开始训练的“资源死锁”。
- **拓扑感知调度（Topology-Aware Scheduling）：** 同样是申请 8 张卡，把它们分在同一台机器内部（走 900GB/s 的 NVLink），比分散在 8 台不同机器上（走跨机网络）训练速度快几倍。调度器必须懂物理机柜与交换机的拓扑结构。
- **GPU 切分与共享（vGPU / MIG / Time-Slicing）：** 算法工程师写代码调试或跑小模型推理时，往往只需要 10GB 显存，如果直接给一张 80GB 的卡，另外 70GB 就浪费了。算力调度系统负责把一张物理大卡虚拟切分成多个小算力单元，让多个任务安全隔离地共享同一张卡。
- **潮汐混部与抢占调度：** 白天线上推理流量大，优先保推理；半夜推理空闲，自动把空闲 GPU 借给离线训练或批量推理任务；早上高峰期一到，自动优雅抢占并保存训练进度（Checkpoint），把卡还给在线推理



**3.AI 平台开发（AI Platform Engineering / MLOps & LLMOps）**：把底层复杂的分布式命令、K8s YAML 配置、显卡驱动和训练脚本，封装成**算法工程师和业务开发者“开箱即用”的 Web 控制台、SDK 或 API 服务**。

如果只有算力调度和云原生底座，算法工程师每次训练还要自己写几十行复杂的分布式启动脚本、手动挂载存储、自己盯着日志看机器有没有挂。**AI 平台开发就是消除这些工程摩擦力**。

> 主要是“调用 K8s”。更接近**传统的全栈 / 后端业务开发**，只是业务对象变成了“AI 任务、模型和数据集”。
>
> - **懂使用（重点在调 API 和排障）：**
>   - 算法工程师在网页上点“启动训练”，你的后端代码（Go 或 Python）只需要调用 K8s SDK（如 Python `kubernetes` 库或 Go `client-go`），动态拼装好 YAML 参数，向 K8s 提交一个 `PyTorchJob` 或 `RayJob` 即可。
>   - 当任务报错时，你的平台需要通过 K8s API 拉取 Pod 事件（Events）和容器日志（Logs），翻译成算法工程师能看懂的提示展示在网页上。
> - **开发重心在哪里：** 90% 的代码是**业务系统逻辑**——比如用户权限认证（RBAC）、多租户算力账单与计费统计、数据集版本管理、模型仓库（Model Registry）、推理服务的 API 网关转发、Token 限流统计等，这些通常存储在 MySQL / Redis 里，和 K8s 底层内核开发关系不大。

- **一站式训练平台：** 提供可视化界面或命令行工具，算法工程师只需选好镜像、数据集路径和显卡数量，点一下“提交”，平台后台自动生成 K8s `PyTorchJob` 或 `RayJob`、配置环境变量、实时采集 Loss 曲线和 GPU 显存监控，遇到硬件故障自动重启续训。
- **模型仓库与一键部署推理平台：** 算法训完模型后，一键注册到模型中心；平台自动将其封装为带弹性扩缩容（Auto-scaling）、灰度发布、Token 计费限流和 API 网关路由的高可用在线推理服务（MaaS，Model-as-a-Service）。
- **开发机（Notebook / DevPod）管理：** 为研发人员提供带 GPU 的云端交互式开发环境（类似云端 VS Code / JupyterLab），支持环境快照保存、闲置自动回收算力。
- **数据与评测流水线（Pipeline）：** 串联数据清洗、微调训练、自动化基准测试（Eval）与上线发布的端到端工作流。

| **维度**         | **AI 平台开发**                                        | **算力调度**                                                 | **云原生 AI Infra**                                   |
| ---------------- | ------------------------------------------------------ | ------------------------------------------------------------ | ----------------------------------------------------- |
| **服务对象**     | 算法工程师、内部业务研发团队                           | 集群内的所有计算任务（训练/推理/开发机）                     | 整个 AI 研发与在线服务的底层运行时                    |
| **核心关注点**   | **研发体验、工程效率、全链路自动化、多租户计费**       | **资源利用率、排队公平性、通信拓扑最优、抢占策略**           | **集群稳定性、硬件故障自愈、高吞吐网络与存储 I/O**    |
| **主要开发语言** | **Go + Python**（加少量前端 React/Vue）                | **Go**（深度绑定 K8s 调度框架）                              | **Go + Python + Shell/C++**                           |
| **典型产出物**   | 训练/推理控制台、CLI 工具、MaaS API 网关、监控告警大盘 | 自定义 K8s Scheduler 插件、Volcano/Kueue 队列策略、vGPU 隔离插件 | 训练自愈 Operator、多网卡 RDMA 配置、JuiceFS 缓存集群 |

- 不需要“全都做 K8s 源码级开发”，但都需要“了解 K8s 的使用与核心原理”

- 把 K8s 想象成一台“超级计算机的操作系统（Linux）”，这三个方向分别对应：**写系统内核驱动的人**、**写资源管理调度器的人**、以及**在系统上开发业务软件的人**。

| **方向**               | **是否需要懂 K8s 原理与使用？**  | **是否需要做 K8s 二次开发（Go 写 Operator / 调度器）？** | **核心原因**                                                 |
| ---------------------- | -------------------------------- | -------------------------------------------------------- | ------------------------------------------------------------ |
| **1. 云原生 AI Infra** | **必须精通**（重度依赖）         | **高度需要（核心职责）**                                 | 工作就是**改造 K8s 底座**，让它能高效管理成千上万张 GPU、高速网络和存储。 |
| **2. 算力调度**        | **必须精通**（尤其是调度器模块） | **高度需要（核心职责）**                                 | 你需要**修改或扩展 K8s 调度器插件**（如 Volcano / Kueue），编写自定义抢占与拓扑分配逻辑。 |
| **3. AI 平台开发**     | **需要熟练使用与排障**（调用层） | **一般不需要**（少数核心平台组才需要）                   | 你的**核心是写业务逻辑**、控制面 API 和前端界面，底层 K8s 对你而言主要是一个“通过 API 调用的资源池”。 |





## **虚拟化开发**

虚拟化(Virtualization) 广泛应用于云计算、数据中心、服务器、操作系统和现代通信网络。

虚拟化技术允许多个相互隔离的计算环境共享底层物理硬件。

- 可以更灵活地分配CPU、内存、存储和网络资源

| 对比         | Virtual Machine   | Container          |
| ------------ | ----------------- | ------------------ |
| 代表技术     | VMware、KVM、QEMU | Docker、containerd |
| 操作系统内核 | 独立              | 通常共享           |
| 资源开销     | 相对较大          | 相对较小           |
| 启动速度     | 通常较慢          | 通常较快           |
| 隔离机制     | 虚拟硬件          | 操作系统级隔离     |
| 常见通信部署 | VNF               | CNF                |

> **VNF（Virtualized Network Function）** 是虚拟化网络功能。
>
> **CNF（Cloud-native Network Function）** 是云原生网络功能，通常采用容器化部署，并结合云原生架构设计。

虚拟化开发可以分为不同层次：

| 岗位方向                        | 实际工作                      | 技术栈                     |
| ------------------------------- | ----------------------------- | -------------------------- |
| Hypervisor Developer            | 开发CPU、内存、设备虚拟化功能 | C、Linux Kernel、KVM、QEMU |
| Container Runtime Developer     | 开发容器运行和隔离机制        | Go、C、Namespace、Cgroups  |
| Cloud Platform Developer        | 开发云平台和资源管理系统      | Go、Python、Kubernetes     |
| Network Virtualization Engineer | 开发虚拟网络、虚拟交换机      | C/C++、OVS、DPDK、SDN      |
| Cloud Native Telecom Developer  | 开发云原生通信网络功能        | Go、C++、Kubernetes、3GPP  |
| DevOps / SRE Engineer           | 自动化部署、监控和故障处理    | Python、CI/CD、Prometheus  |







## CICD

> 项目：**Cloud-Native AI Inference Service with GitOps CI/CD**

| 概念 | 英文全称               | 核心目的                               |
| ---- | ---------------------- | -------------------------------------- |
| CI   | Continuous Integration | 持续集成，尽早发现代码问题             |
| CD   | Continuous Delivery    | 持续交付，保证软件随时可以发布         |
| CD   | Continuous Deployment  | 持续部署，通过检查后自动发布到生产环境 |

**核心价值是将人工操作转变为可重复、可追踪、可验证的工程流程。**

> 假设开发了一个 FastAPI 后端服务，修改了一个 API 接口：
>
> 没有 CI/CD 时，你需要手动测试、构建镜像、登录服务器、更新服务、检查日志。
>
> 有 CI/CD 时，你只需要提交代码，剩下的流程就可以由 Pipeline 自动完成，并按照预先定义的发布策略上线

- **CI 主要解决代码如何变成经过验证的、可交付的制品；**
- **CD 主要解决如何将这个制品可靠地运行在目标环境中。**

> 容器化项目中，**Container Registry（镜像仓库）就是 CI 和 CD 之间非常直观的交接点**：
>
> CI 的输入是源代码，输出是经过验证的 Docker Image。
>
> CD 的输入是 Docker Image 和部署配置，输出是正在目标环境中运行、经过验证的服务。
>
> | CI           | CD                      |                               |
> | ------------ | ----------------------- | ----------------------------- |
> | 面向对象     | Source Code             | Artifact & Environment        |
> | 输入         | Git Commit              | Docker Image、部署配置        |
> | 输出         | 可交付制品              | 正常运行的服务                |
> | 核心问题     | 代码是否正确？          | 服务能否安全上线？            |
> | 失败表现     | 测试失败、编译失败      | Pod 启动失败、服务异常        |
> | 常见工具     | GitHub Actions、Jenkins | Argo CD、Helm、GitHub Actions |
> | 主要工作环境 | CI Runner               | Kubernetes / 服务器           |



**CI：持续集成**

| 术语                | 含义                             |
| ------------------- | -------------------------------- |
| Pipeline / Workflow | 完整的自动化工作流               |
| Trigger             | 触发条件，例如 push、PR、tag     |
| Stage               | 一个逻辑阶段，例如测试、构建     |
| Job                 | 一组需要执行的任务               |
| Step                | Job 内的具体操作                 |
| Runner / Agent      | 实际执行任务的计算资源           |
| Artifact            | 构建产生的制品，例如二进制、镜像 |
| Cache               | 用于加速后续任务的缓存           |

```
Git Push / Pull Request
↓
Lint代码规范 ; Test单元测试  ; Scan安全检查
↓
Integration Test: 数据库、Redis、API 等集成测试
↓
Docker Build
↓
Push to Registry: 生成可部署的版本化镜像
```

- 一些独立的 Job 可以并行执行，以缩短 Pipeline 的运行时间

```sh
# 项目结构
app/   #业务代码
tests/  #自动化测试
Dockerfile  #定义如何构建镜像
.dockerignore  # 控制构建上下文
.github/workflows/ci.yml  #定义 CI 自动化流程  # CI Pipeline
```

- CI 系统会自动执行：`pytest tests/`
- Dockerfile 定义如何将源代码、依赖和运行环境打包成一个可交付的镜像。



**GitHub Actions**:

> GitHub Actions 并不是直接在你的本地电脑上运行这些命令，而是在 Runner 上运行。
>
> Runner 可以是 GitHub 提供的虚拟机、公司自己的服务器、Kubernetes 中的临时 Pod，甚至是带有 NVIDIA GPU 的计算节点。

- CI 和 CD 可以写在同一个 GitHub Actions Workflow 中，也可以完全由不同系统负责。
- **CI/CD 是职责划分，不是工具划分。**

```yaml
name: Backend CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Install dependencies
        run: pip install -r requirements.txt

      - name: Run tests
        run: pytest tests/

  build:
    needs: test
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Build Docker image
        run: docker build -t backend:${{ github.sha }} .
```

- `on`：定义什么时候触发 Pipeline。
- `runs-on`：定义在哪种 Runner 上执行。
- `needs: test`：测试成功后才允许执行构建。
- `github.sha`：使用 Git Commit SHA 标识镜像版本。
- `pytest`：如果测试返回非零退出码，Job 就会失败。

**CI 如何提高效率**:

| 优化方式             | 原理                               |
| -------------------- | ---------------------------------- |
| Dependency Cache     | 缓存 pip、npm、Maven 等依赖        |
| Docker Layer Cache   | 重用未发生变化的镜像层             |
| Parallel Jobs        | 并行执行独立任务                   |
| Path Filtering       | Monorepo 中只构建发生变化的服务    |
| Fail Fast            | 尽早执行耗时短、容易发现问题的检查 |
| Cancel Outdated Runs | 取消同一分支上过时的 CI 任务       |
| Self-hosted Runner   | 使用自定义计算资源，例如 GPU 节点  |



**Artifact：连接 CI 和 CD 的关键**

- **Build Once, Deploy Many**：不同环境使用相同镜像，环境配置在运行时注入

- **Docker 镜像版本管理**：

  ```
  backend:v1.2.3
  backend:a8f92c1
  backend@sha256:...
  ```

Artifact 是需要保存、交付、追踪的构建产物。

Cache 是为了加快构建速度而保存的中间数据，即使 Cache 丢失，Pipeline 也应该能够正常运行。



**CD：将应用部署到 Kubernetes**

```sh
# 项目结构
deployment.yaml # 运行什么镜像、多少副本、资源需求
service.yaml  # 如何访问 Pod
ingress.yaml  # 如何接入外部流量
configmap.yaml  # 运行时配置
values-staging.yaml  # 测试环境参数
values-prod.yaml  # 生产环境参数
application.yaml  # Argo CD 应用配置
```

Deployment 定义的是：**这个应用如何被运行**

```yaml
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
spec:
  replicas: 3
  selector:
    matchLabels:
      app: backend
  template:
    metadata:
      labels:
        app: backend
    spec:
      containers:
        - name: backend
          image: registry.example.com/backend:a8f92c1
          ports:
            - containerPort: 8000
          readinessProbe:
            httpGet:
              path: /ready
              port: 8000
          livenessProbe:
            httpGet:
              path: /health
              port: 8000
```

```sh
kubectl apply -f deployment.yaml
# 查看部署状态
kubectl rollout status deployment/backend
# 回滚
kubectl rollout undo deployment/backend
```

- **kubectl apply 成功，不代表应用已经成功上线。**

  它只说明 Kubernetes API 接受了资源配置。你还需要检查 Pod 是否启动、镜像是否成功拉取、Readiness Probe 是否通过，以及实际业务请求是否正常

**Kubernetes 三种健康检查**：

| Probe           | 检查目的         | 失败后的行为                    |
| --------------- | ---------------- | ------------------------------- |
| Startup Probe   | 应用是否完成启动 | 连续失败达到阈值后重启容器      |
| Readiness Probe | 是否可以接收流量 | 从 Service 的就绪流量端点中移除 |
| Liveness Probe  | 应用是否需要重启 | 连续失败达到阈值后重启容器      |



**部署策略**：

- **Rolling Update（滚动更新）**：逐步替换旧版本 Pod，新旧版本在更新期间同时运行。Kubernetes Deployment 原生支持。
- **Blue-Green Deployment（蓝绿部署）**：同时维护两套环境，验证新环境后切换全部流量。回滚较快，但需要额外资源。
- **Canary Deployment（金丝雀 / 灰度 部署）**：先将少量真实流量分配给新版本，观察指标，确认稳定后逐步扩大流量。

| 特性       | Rolling        | Blue-Green       | Canary               |
| ---------- | -------------- | ---------------- | -------------------- |
| 额外资源   | 较少           | 较多             | 取决于规模           |
| 发布方式   | 逐步替换       | 整体切换         | 逐步放量             |
| 风险控制   | 中等           | 中等             | 较强                 |
| 回滚方式   | 重新滚动更新   | 切回旧环境       | 流量切回旧版本       |
| 实现复杂度 | 低             | 中               | 高                   |
| 常见工具   | K8s Deployment | Service / Router | Argo Rollouts、Istio |



**GitOps：现代 Kubernetes CD 的核心**

> GitOps 并不是 CI/CD 之外的一个独立阶段，而是**一种以 Git 为期望状态来源、通过自动化协调机制管理系统部署和运行配置的工程方法。**
>
> 主要改变的是 CD 的实现方式。

- 传统 Push-based CD：CI 系统直接连接 Kubernetes 集群并执行部署命令

- ```
  Git Repo → CI/CD Runner → K8s Cluster
  ```

  方式简单直接，但 CI 系统需要持有集群访问权限，而且如果有人手动修改集群状态，普通 Pipeline 不一定能够自动发现和修复

- **Pull-based GitOps**：将 Git 仓库作为期望状态的来源，由集群侧的 Controller 持续进行状态协调。

**Desired State（期望状态）**：Git 中声明应该运行什么版本、多少个副本、需要哪些资源。

**Actual State（实际状态）**：Kubernetes 集群当前实际运行的状态。

Reconciliation Loop（协调循环）：Argo CD 持续比较这两种状态，如果发现不一致，会标记为 OutOfSync；启用相应自动同步及自愈配置后，可以自动将集群恢复到 Git 声明的状态。

| 特性            | 工程价值                             |
| --------------- | ------------------------------------ |
| Declarative     | 声明期望结果，而非手动执行一系列操作 |
| Version Control | 所有部署配置都有版本记录             |
| Auditability    | 可以追踪谁在什么时候修改了什么       |
| Drift Detection | 发现实际状态与期望状态的偏差         |
| Self-healing    | 自动修复受管理资源的配置偏差         |
| Rollback        | 通过 Git Revert 恢复期望版本         |



### 生产级 CI/CD 问题注意

**1. Secrets Management**

不能将以下信息直接提交到 Git：

- 数据库密码、API Key。
- Kubernetes 访问凭证。
- 云平台 Access Key。
- Container Registry 密码。
- 模型仓库访问 Token。

常见解决方案包括 GitHub Actions Secrets、HashiCorp Vault、External Secrets Operator、云平台 Secret Manager。

更进一步，可以通过 OIDC 和 Workload Identity 获取短期凭证，避免在 CI 系统中保存长期云访问密钥。

- Kubernetes Secret 中的 Base64 编码并不等于加密。

**2. Supply Chain Security（软件供应链安全）**

CI/CD 本身也是一个攻击面。

| 工具或概念        | 作用                         |
| ----------------- | ---------------------------- |
| Trivy             | 镜像、依赖及配置漏洞扫描     |
| SBOM              | 软件物料清单                 |
| Cosign            | 制品签名与验证               |
| SLSA              | 软件供应链安全框架           |
| RBAC              | 最小权限访问控制             |
| Branch Protection | 防止未审核代码直接进入主分支 |

**3. Observability（可观测性）**

部署成功不能仅通过 Pod Running 判断。

还需要监控：

- Latency：P95 / P99  （请求尾部延迟）
- Errors：5xx Rate   （服务错误率）
- Traffic：RPS / QPS   （请求吞吐量）
- Saturation：CPU / GPU  （资源饱和程度）

这四类指标对应常见的 Four Golden Signals。

常见技术栈是 Prometheus + Grafana + OpenTelemetry。

**4. 自动回滚**

当错误率持续超过设定阈值，发布控制器可以停止放量，并将流量切回稳定版本。

- Kubernetes Deployment 默认不会因为业务错误率升高而自动回滚。你需要 Argo Rollouts 等发布控制器或额外的监控与自动化机制实现。

**5. 数据库迁移与回滚**

假设新版本删除了数据库中的某个字段，而旧版本仍然依赖该字段。

即使你成功回滚了 Docker 镜像，旧版本也可能无法正常运行。

因此数据库变更应该尽可能使用 **Expand-Contract Pattern**：

1. 增加新字段，**保留旧字段**。
2. 部署兼容新旧 Schema 的应用。
3. 迁移历史数据。
4. 将读写逻辑切换到新字段。
5. **确认旧版本不再需要后，再删除旧字段**。



### **AI Infra**-CICD

| 维度     | 普通后端             | AI Infra                        |
| -------- | -------------------- | ------------------------------- |
| 交付对象 | 应用镜像             | 镜像、模型权重、Tokenizer、配置 |
| 运行资源 | CPU、Memory          | GPU、VRAM、CPU、Memory          |
| 测试内容 | 功能正确性           | 功能、模型质量、性能            |
| 启动过程 | 通常较短             | 模型加载可能较慢                |
| 版本管理 | 代码与镜像           | 代码、镜像、模型、数据等        |
| 发布指标 | QPS、Latency、Errors | TTFT、TPOT、Tokens/s、显存等    |
| 回滚对象 | 应用版本             | 应用及兼容的模型版本            |

对于大型模型，推荐将模型权重和 Serving Image 分开管理。

- Serving Image 负责 Python、CUDA 相关用户态库、推理框架和业务逻辑。
- 模型权重可以存放在 Hugging Face Hub、S3、Model Registry 或共享存储中。

避免每次修改业务代码时都重新构建、上传几十 GB 的模型镜像。

但需要处理模型下载、缓存、版本一致性和冷启动问题。

**GPU CI  设计**

分层测试策略；避免每次 Pull Request 都运行完整的大模型推理测试。

| 触发条件      | 执行测试                     | 计算资源     |
| ------------- | ---------------------------- | ------------ |
| 每次 PR       | Lint、Unit Test、Mock Test   | CPU          |
| 合并到 main   | 小模型推理、GPU 兼容性测试   | 少量 GPU     |
| Nightly Build | 完整模型评估、性能基准       | GPU 集群     |
| Release       | 完整回归、压力测试、发布验证 | 生产相似环境 |

**AI 推理服务的发布指标**

| 指标            | 含义                                                 |
| --------------- | ---------------------------------------------------- |
| TTFT            | Time to First Token，首 Token 延迟                   |
| TPOT            | Time per Output Token，输出 Token 的平均生成时间间隔 |
| E2E Latency     | 完整请求端到端延迟                                   |
| Throughput      | 单位时间处理的请求或 Token 数量                      |
| GPU Utilization | GPU 利用率                                           |
| GPU Memory      | GPU 显存使用量                                       |
| KV Cache Usage  | KV Cache 使用情况                                    |
| Model Quality   | 模型输出质量                                         |



### **常见 CI/CD 工具**

GitHub Actions：CI/CD Workflow，与 GitHub 仓库集成。

Jenkins：高度可定制的自动化服务器，传统企业环境常见。

GitLab CI/CD：集成代码管理、Pipeline 和制品管理。

Argo CD：Kubernetes 声明式 GitOps 持续交付。

Helm：Kubernetes 应用打包、模板化配置和版本管理。

Tekton：Kubernetes 原生 Pipeline 框架。



## MLOps

MLOps（Machine Learning Operations）：**将 DevOps 的工程思想扩展到机器学习系统的完整生命周期。**

- 普通软件系统主要管理代码、依赖、制品和运行环境。
- 机器学习系统除此之外，还要管理数据、训练过程、模型权重、模型评估以及上线后的模型表现。

MLOps 是一整套工程实践。

| 管理对象   | 典型工具                                |
| ---------- | --------------------------------------- |
| 源代码版本 | Git                                     |
| 数据版本   | DVC、对象存储版本管理                   |
| 实验记录   | MLflow、Weights & Biases                |
| 训练任务   | Kubeflow、Ray、Kubernetes Jobs          |
| 工作流编排 | Airflow、Argo Workflows                 |
| 模型版本   | MLflow Model Registry、Hugging Face Hub |
| 推理部署   | KServe、vLLM、Triton                    |
| 持续交付   | Argo CD、GitHub Actions                 |
| 运行监控   | Prometheus、Grafana                     |
| 模型评估   | 自定义 Evaluation Pipeline              |

MLOps 比传统 DevOps 多了一个常见概念：CT（Continuous Training）：自动触发模型训练、模型评估、模型注册，生成新的候选模型版本。

- 如果公司只部署第三方预训练模型，没有自己的训练流程，那么主要关注 CI、CD 和模型推理基础设施即可











## **Dockerfile**

**Dockerfile 是一个描述如何构建 Docker Image（镜像）的文本文件。**

| 概念          | 本质                         |
| ------------- | ---------------------------- |
| Dockerfile    | 如何构建镜像                 |
| Image         | 静态的、分层的应用及运行环境 |
| Container     | 镜像的运行实例               |
| Registry      | 存储和分发镜像的仓库         |
| Docker Engine | 构建和运行容器的引擎         |

- 一个 Dockerfile 可以构建出一个镜像，一个镜像可以启动多个容器

```dockerfile
FROM python:3.12-slim  # 选择基础镜像

WORKDIR /app  # 设置工作目录 (后续 RUN、CMD 等指令执行位置)

COPY requirements.txt .  # 复制到镜像的 /app 目录

RUN pip install --no-cache-dir -r requirements.txt
 
COPY app/ ./app/  # 本地应用代码复制到镜像的 /app/app/ 目录

EXPOSE 8000  # 声明服务端口
# 当容器启动时，默认执行 uvicorn，启动 FastAPI 服务
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```



```sh
docker build -t my-backend:v1 .
```

- `docker build`：构建镜像。
- `-t`：指定镜像名称和 Tag。
- `my-backend:v1`：镜像名称为 my-backend，版本为 v1。
- `.`：指定当前目录为 Build Context（构建上下文）

```
docker images

docker run -d \
  --name backend \
  -p 8080:8000 \
  my-backend:v1
  
  curl http://localhost:8080
```

- -p 8080:8000 表示宿主机端口 8080 映射到容器端口 8000



**常见指令：**

| 指令          | 作用                   | 执行时机        |
| ------------- | ---------------------- | --------------- |
| `FROM`        | 指定基础镜像           | Build           |
| `WORKDIR`     | 设置工作目录           | Build / Runtime |
| `COPY`        | 复制文件               | Build           |
| `ADD`         | 复制文件，支持额外功能 | Build           |
| `RUN`         | 执行构建命令           | Build           |
| `ENV`         | 设置环境变量           | Build / Runtime |
| `ARG`         | 定义构建参数           | Build           |
| `EXPOSE`      | 声明容器端口           | 镜像元数据      |
| `CMD`         | 定义默认启动命令或参数 | Runtime         |
| `ENTRYPOINT`  | 定义容器入口程序       | Runtime         |
| `USER`        | 指定执行用户           | Build / Runtime |
| `VOLUME`      | 声明数据卷挂载点       | Runtime         |
| `HEALTHCHECK` | 定义容器健康检查       | Runtime         |

RUN
在构建镜像时执行。（操作发生在 `docker build` 阶段，其文件系统修改会被保存到镜像中）

CMD
定义容器启动时默认执行的命令

- CMD 可以被 `docker run` 后面的命令覆盖

ENTRYPOINT
定义容器的主要入口程序



**Docker Image Layer（镜像分层机制）**

Docker 镜像不是一个简单的大文件，而是由多个只读文件系统层和镜像配置组成。

容器启动后，Docker 会在只读镜像层之上添加一个可写层。

当容器修改底层文件时，常见的 OverlayFS 存储机制会将需要修改的文件复制到上层，再进行修改。这就是 **Copy-on-Write（写时复制）** 的典型应用。

因此：

- 多个容器可以共享相同的只读镜像层。
- 每个容器拥有独立的可写层。
- 修改容器内的文件不会直接修改原始镜像。
- 删除容器后，其可写层通常也会被删除。

如果需要持久化数据，应当使用 Volume、Bind Mount，或者 Kubernetes 中的 PersistentVolume。

Docker Image 中通常没有独立的 Linux Kernel。Linux 容器共享宿主机（或承载容器的虚拟机）的内核，这也是容器比传统虚拟机轻量的重要原因。



**Docker Build Cache（构建缓存）**

 Dockerfile 要先复制 requirements.txt，再复制业务代码

- 只要 requirements.txt 没有发生变化，就可以复用之前安装依赖的构建结果

核心原则：

**将不经常变化、构建耗时较长的指令放在前面，将经常变化的业务代码放在后面。**



**Multi-stage Build（多阶段构建）**

编译 Go 程序需要 Go Compiler，但运行编译好的二进制文件并不一定需要 Compiler。

如果将所有编译工具都保留在最终镜像中，就会浪费空间，也会扩大安全攻击面。

- 普通构建：最终镜像包含 Go 编译器、源代码、构建依赖和二进制程序。

- **多阶段构建**：

  ```
  # Stage 1: Build
  FROM golang:1.24 AS builder
  
  WORKDIR /src
  
  COPY go.mod go.sum ./
  RUN go mod download
  
  COPY . .
  
  RUN CGO_ENABLED=0 go build -o /server .
  
  # Stage 2: Runtime
  FROM alpine:3.22
  
  WORKDIR /app
  
  COPY --from=builder /server ./server
  
  CMD ["./server"]
  ```

  - 两个 FROM，分别代表两个构建阶段
  - 只将运行所需的制品从 Builder Stage 复制到 Runtime Stage

多阶段构建的好处是减少镜像大小、减少不必要的运行依赖、加快镜像传输，并降低安全攻击面。



一个基于 CUDA 的示意 Dockerfile：

```
FROM nvidia/cuda:12.4.1-runtime-ubuntu22.04

WORKDIR /app

RUN apt-get update && \
    apt-get install -y --no-install-recommends \
    python3 python3-pip && \
    rm -rf /var/lib/apt/lists/*

COPY requirements.txt .

RUN pip3 install --no-cache-dir \
    -r requirements.txt

COPY app/ ./app/

CMD ["python3", "app/main.py"]
```



**GPU 容器是如何访问 GPU**

宿主机通常负责安装 NVIDIA Driver 和 NVIDIA Container Toolkit；镜像负责提供应用、CUDA 相关用户态运行库及推理框架。容器运行时将所需的 GPU 设备和驱动相关组件暴露给容器。

- **Dockerfile 本身并不会给容器分配 GPU**

- GPU 分配属于运行时资源配置。

  Docker 中通过 `--gpus`，Kubernetes 中通常通过 NVIDIA Device Plugin 等机制暴露 GPU 资源，再在 Pod 中声明：

  ```
  resources:
    limits:
      nvidia.com/gpu: 1
  ```

对于大型模型，通常倾向于将模型权重与镜像分开管理。但也需要解决模型版本一致性、下载速度、冷启动和缓存问题。
