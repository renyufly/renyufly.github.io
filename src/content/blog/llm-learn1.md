---
title: "LLM&Agent岗位路线"
description: ''
date: "2026-10-17"
updatedDate: "2026-12-02"
language: zh-CN
tags:
  - LLM
  - AI agent
categories:
  - LLM
  - AI agent
comments: false
---

# LLM&Agent岗位路线

Input -> Tokenizer -> Token：模型读写文字时使用的基本单位 -> LLM 处理 -> 生成输出（自然语言回答 or 工具调用指令）

https://platform.openai.com/tokenizer

Token影响：

- 模型一次能读取多少内容
- 一次调用需要花多少钱
- 对话太长后，哪些内容需要被删除或压缩

Prompt (提示词)：主动交给模型的任务 和 要求。

Context：包含 system prompt、用户prompt、可调用tool、RAG资料、历史会话等更完整的内容。

Tool：让大模型调用外部能力的东西。（模型只能生成一个 `Tool call`来表达意图，由实际应用代码执行，再把结果返回给context）

MCP：提供**统一方式**，让 AI 可以发现并调用外部能力。（把tool call给抽象出来）通过 MCP 调用 Tool。

> - Tool是“查询订单”的具体能力 
>
> - MCP是不同应用发现和调用这个能力的一套标准方式

Agent Loop：不断判断、执行、拿到结果再继续判断的过程。

Skill：规定在特定场景下应遵循的流程和规则。

Model（模型）：负责思考、推理和生成内容。

Harness：一套让核心系统能够被有效调用、运行、测试和控制的外部框架。负责给模型提供工具、上下文、执行环境和运行规则。

Agent（智能体）：模型与 Harness 结合后，形成能够执行任务的系统。

- Agent Framework ：通常指开发 Agent 的框架，比如 LangGraph、AutoGen 等，提供工作流编排、状态管理和工具集成能力。

- Agent Harness 更强调让一个模型或 Agent 在具体环境中可靠运行的整套机制，包括工具执行、上下文注入、权限控制、反馈循环和评测。

  > 两者并没有严格统一的行业边界，一个 Agent Framework 也可能承担 Harness 的功能

Harness 具体负责：

| 组件           | 作用                             |
| -------------- | -------------------------------- |
| Prompt 管理    | 管理系统提示词、角色和行为规则   |
| Context 管理   | 控制模型能看到哪些信息           |
| Tool Calling   | 让模型调用搜索、终端、API 等工具 |
| Execution Loop | 让模型持续执行、观察结果、再执行 |
| Memory         | 保存任务状态与必要的历史信息     |
| Guardrails     | 管理权限、安全限制和错误处理     |
| Evaluation     | 测试任务完成质量与正确性         |

例如：Codex 和 Claude Code 本身就可以被视为 Harness，更准确地说，是包含 Harness 的完整 Coding Agent 系统。

 Harness Engineering 研究的核心问题：即使模型完全相同，工具设计、上下文策略和执行循环的差异，也可能显著影响最终效果。

> 个人开发一个 Harness，最好的方式是：先实现一个类似 Claude Code / Codex 的最小 Coding Agent，再逐步增加上下文管理、权限控制、任务恢复和评测能力。
>
> 企业级 Harness 解决的是：如何让模型在企业的权限、数据、业务流程和合规约束下，稳定、安全、可观测地完成任务。更关注Runtime、Context、Policy、Observability 和 Evaluation，而不是Agent Loop.



## Agent开发

**Transformer基础，LLM model**

**LLM推理与调用:** 通过API来使用大模型. 需要了解如何调用OpenAI, Anthropic (Claude)或国产大模型的 API, 并理解Token, 温度(Temperature), Top-p等核心参数的含义.

**RAG**：

- RAG 核心流程（外部文档->解析清洗->分块metadata->向量数据库topK相似度）
- 向量数据库 如 Milvus
- 向量索引 如 HNSW 、IVF_PQ
- 混合检测方案（让回答更准确）， 
- 检索质量优化， 
- Tool Calling，
-  MCP
- RAG的优化

**Agent工程工具：**

- LangChain：

  - 不同LLM之间的通用调用
  - Prompt
  - Chain串成流程
  - Memory记住上下文
  - Tools
  - Vector store

  >  Chain ：单次调用怎么标准化 。路径写死在代码里， 从头跑到尾, 一次结束
  >
  > Agent： 要不要多走几步, 要不要用工具 。模型自己决定下一步， 可以反复调工具再回答。

- LangGraph 生态：

  - State： 贯穿全程的共享数据。所有节点读写同一份， 字段自己定义， 决定了流程能记住什么
  - Node ：具体干活的函数。接收当前 State ，返回要更新的字段， 就是普通 Python 函数。
  - Edge ：定义Node之间怎么走。 普通边:固定下一步 ；条件边: 看 State 决定。 这是能分岔的关键
  - Graph： 把节点和边编排成整张图

- LangSmith： LangChain 官方的可观测性平台

> 换成LangGraph不会自动提高回答正确率 。多一层抽象, 就多一处可能出错, 也更难查。

- Agent loop框架
- Llamalndex：专注RAG。数据索引和检索能力极强, 尤其擅长处理复杂文 档(如 PDF, PPT), 与 LangChain 无缝集成.
- AutoGen (Microsoft)：多 Agent 协作框架。擅长通过定义不 同角色的 Agent 并 让它们对话来解决复 杂问题.

**多智能体, React, A2A, ToT, CoT等工程化：**

- ReAct (Reason + Act)：论文 - ReAct: Synergizing Reasoning and Acting in Language Models

- Tree of Thoughts：https://www.promptingguide.ai/techniques/tot

- 多智能体架构是什么,怎么实现。   论文 - CAMEL: Communicative Agents for Mind Exploration

  > AutoGen是目前最有代表性的多智能体框架.

  常见多 Agent 架构：Supervisor 模式、Debate 模式、**loop 模式**

- A2A的具体实现。

- 意图识别、

- Agentic RAG，

- 流程编排Workflow， 

- Human-in-the-loop，

- State持久化

**上下文工程的解决方案：**

> 处理 Agent的记忆与状态  （长期记忆与短期记忆）

- 论文 - MemGPT: Towards LLMs as Operating Systems

  > RAM + Disk + Page Swap

- mem0 (工程化实现)

- 向量数据库与记忆

- 高级的 Context Engineering 包括: 

  1. Prompt 编排 
  2. 动态裁剪 
  3. Memory 压缩 
  4. Summary 机制 
  5. 角色化上下文隔离
  6.  Token 预算调度

**评测, 安全, 监控与链路追踪：**

> "没有度量, 就没有优化."如何客观地评估Agent的表现, 是其能否上线的核心问题.

- Agent 安全问题处理， 
- Agent性能评测方案（建立测试集、RAG召回率）， 
- Agent 可观测性的问题（知道为什么失败）

评测维度：

- RAG质量: 上下文精度(Context Precision), 上下文召回率(Context Recall), 答案忠实度 (Faithfulness), 答案相关性(Answer Relevancy). 
- Agent质量: 任务完成率, 工具使用正确率, 鲁棒性等.

评测方法：

- 人工评估: 最可靠, 但成本高. 
- LLM-as-a-Judge:使用更强大的LLM 来评估Agent的输出, 是目前的主流方案.

| 工具                    |                                                              |      |
| ----------------------- | ------------------------------------------------------------ | ---- |
| LangSmith               | 可视化追踪Agent每一步的 思考和工具调用, 轻松调 试; 支持在线和离线评估, 自定义评估器. |      |
| TruLens                 | 专注于RAG的"三元组"评 估(答案, 上下文, 问题之 间的相关性), 提供细粒度 的可观测性. |      |
| Phoenix (Arize)         | 基于OpenTelemetry的开 源LLM可观测性工具, 支 持日志, 评估, 可视化, 与 各种框架集成良好. |      |
| DeepEval / OpenAl Evals | 更偏向于单元测试和基准测 试的评估框架, 让你像写 Pytest—样编写LLM的评 测用例. |      |

 **复杂任务与 Agent 产品 ：**

- Agent 在复杂任务下（多工具、computer use、代码执行）的应用，
- Sandbox
- Agent 全栈交互（\plan \goal、工具调用、SSE）， 
- Agent产品形态（聊天对话框、实时语音、多模态）

**进阶内容: **

- Lora微调, 
- RL强化学习, 
- BERT 模型, 
- Planner优化

- 模型策略：路由
- 私有化部署、
- 大模型推理优化

> 传统的前后端开发知识仍是必备。



项目实战：

推荐上手XingClaw,OpenClaw的Python精简版,代码逻辑清晰,适合理解Agent原理。

① docs/00_文件总览.md>理解全局架构 ② src/ai/统一LLM接口层,理解数据怎么流动 

③ src/agent_core/agent_loop.py3 → 核心中的核心,Agent Loop怎么跑 

④ src/coding_agent/builtin_tools.pyl → 内置工具怎么实现的 

⑤ src/im/ → 怎么对接飞书IM



- AI 基建：模型网关、用量统计、权限控制，让其他团队更低成本、更稳定地使用 AI。
- 内部 AI 工具：知识库问答、通用 workflow 平台、Skill hub、MCP 管理服务。
- 团队 AI 提效：了解业务，把团队经验沉淀成 Skill，并帮助它真正进入日常开发。



## LLM & AI算法工程师

**数学基础：**  1. 线性代数   2.概率论  3.随机过程   4.统计学原理  5.最优化理论   6.信息论  7.数值分析

> 知道名词的意思。

计算机基础：数据结构、GPU / TPU

**数据工程：**

- 数据类型：时间序列、表格型、图像音频
- 数据清洗：去重、去噪声、修正异常值、统一格式
- 数据标注
- 数据分布 ： 统计学相关

**论文阅读：** 论文的问题、方法、实验怎么做、方法中哪些模块真正有效

**AI 基础理论：**

- 学习范式：1.监督学习  2.半监督学习 （少量label） 3 .无监督学习 4.自监督  5.强化学习 （不断试错+奖励）

> 同一种模型架构如 Transformer可用于多种 学习范式

- 模型评估：指标metric、交叉验证、数据泄露、robustness、Benchmark
- 优化与 训练：loss函数、优化算法、梯度下降、正则化、学习率
- representation learning：特征表示、Embedding、对比学习、迁移学习

**模型方法：**

- 传统 ML model：1. 线性回归  2.逻辑回归 （分类）  3.决策树 （判断） 4.随机森林  （集成学习，有多个决策树） 5.SVM （分类边界，找到一条分界线把不同类别分开）   6. PCA. （找到主成分，更少维度保存更多信息。用于降维、去噪）  7.HMM 隐马尔可夫链 （NLP的基础，序列任务）

> 对于表格型 tabular数据，XGBoost 仍然流行

- 神经网络 NN 基础：MLP、前向传播、反向传播、激活函数 （提供非线性）、损失函数loss、自动求导
- DL 架构：1. CNN （CV领域基础：局部特征卷积、参数共享） 2.RNN （序列建模：长序列为什么梯度消失） 3.LSTM （RNN的改进：使用gating控制信息的保留与遗忘，记住长信息）  4. Attention （主动关注其他重要位置：QKV、为什么能长距离依赖） 5. Transformer （并行处理一整段信息、自注意力） 6.Autoencoder （压缩去噪、生成模型的基础：学到核心的representation） 7. Diffusion （图像视频生成：训练时加噪声，生成时去噪）

> 因为不同数据的结构不一样，就产生了不同的 架构。

**曾经的经典架构：**

- LeNet （早期CNN）、AlexNet（图像分类）、VGG、ResNet（残差连接，学习变化量）、Seq2Seq、Word2Vec（把词变成向量）、GAN（生成器+判别器，曾经的图像生成）、VAE（latent空间）

**AI 主流方向：**

1. NLP：预训练模型、LLM架构、微调、对齐、RAG、Agent
   - 深入 Transformer、Bert、GPT、Llama、RAG、InstructGPT、DPO
2. CV：SAM
3. 具身智能



LLM 方向：

- 做Benchmark、垂直领域的深度基准
- 评测防作弊、Agent评测
- 推理优化：Training-free   [ KVCache淘汰策略 ]  [ 投机解码 ]
- 轻量级后训练：避免reward hacking、小模型激发能力、高效蒸馏





## 大模型推理

大模型推理引擎开发（LLM Inference Engine）和大模型推理系统开发（LLM Serving）。

| 排名 | 实习岗位方向                        | 转型难度 | 后端知识复用程度 |
| ---- | ----------------------------------- | -------- | ---------------- |
| 1    | 大模型推理服务开发（LLM Serving）   | ★★★      | 极高             |
| 2    | 大模型评测工程                      | ★★★      | 高               |
| 3    | AI Infra / 大模型平台开发           | ★★★      | 高               |
| 4    | 大模型推理引擎开发                  | ★★★★     | 中高             |
| 5    | 大模型数据工程                      | ★★★      | 高               |
| 6    | 大模型量化与压缩                    | ★★★★     | 中低             |
| 7    | 大模型微调与后训练（Post-training） | ★★★★     | 低               |
| 8    | 分布式训练框架开发                  | ★★★★★    | 中高             |
| 9    | GPU 算子优化                        | ★★★★★    | 中               |
| 10   | AI 编译器开发                       | ★★★★★    | 中               |
| 11   | 强化学习算法研究                    | ★★★★★    | 低               |
| 12   | 大模型预训练算法研究                | ★★★★★    | 低               |
| 13   | 大模型架构研究                      | ★★★★★    | 低               |

> 面向 **AI Infra、大模型推理系统、推理优化、分布式推理与训练** 

```
AI Infra / MLSys
大模型基础设施与机器学习系统

集群与服务层
Kubernetes · Ray · 模型部署 · 资源调度

分布式系统层
分布式推理 · 分布式训练 · 训推协同

模型引擎层
vLLM · SGLang · Megatron · DeepSpeed

计算框架层
PyTorch · Runtime · Autograd

算子与编译器层
CUDA · Triton · CUTLASS · MLIR

硬件与通信层
GPU · HBM · PCIe · NVLink · RDMA

计算机基础层
C++ · 操作系统 · 网络 · 体系结构 · 并发
```



```
第一阶段：计算机系统基础
C++、Python、OS、网络、并发、体系结构
第二阶段：大模型基础
PyTorch、Transformer、Attention、KV Cache
第三阶段：GPU 与高性能计算
CUDA、GPU 架构、Roofline Model
第四阶段：单机推理优化
PagedAttention、FlashAttention、Batching
第五阶段：推理引擎源码
nano-vllm、vLLM、SGLang
第六阶段：分布式计算
NCCL、模型并行、Ray、PD 分离
第七阶段：分布式训练
DDP、FSDP、ZeRO、Megatron-LM
第八阶段：选择专项深入

AI Infra 集群调度
推理引擎优化
分布式训练优化
RL Infra 训推协同
GPU 算子与编译器
MLSys 系统研究
```

**计算机系统基础**

C++、Python、操作系统、网络、并发、计算机体系结构、分布式系统

> 能独立编写一个 C++ 多线程任务队列或线程池，能够阅读普通 C++ 工程源码，能够理解 CUDA C++ 代码
>
> 能够阅读 vLLM、nano-vllm 中的 Python 代码，并独立编写异步推理请求压测程序。
>
> 能回答常见面试八股，能将这些知识与 GPU 内存管理、推理请求调度和分布式通信联系起来。
>
> 例如理解为什么 PagedAttention 借鉴操作系统分页思想，以及为什么分布式推理需要考虑通信开销。

**深度学习与大模型基础**  ⭐

PyTorch、Transformer、模型推理

> 矩阵乘法 张量运算 梯度, 链式法则 前向传播 反向传播 SGD, AdamW Softmax FP32, FP16, BF16
>
> > 不需要系统学习完整的机器学习课程，也不需要优先学习 SVM、决策树、随机森林、CNN、GAN、扩散模型等与目标岗位关联较弱的内容
>
> 能使用 PyTorch 独立编写一个简单 Transformer 模型，并在 GPU 上完成前向推理。
>
> **Transformer 核心学习**：
>
> 给定一个模型的层数、Attention Head 数量、Hidden Size、序列长度和数据类型，你能够推导 Attention 的张量维度、计算复杂度、模型权重显存占用以及 KV Cache 显存占用。
>
> 能够解释为什么 Prefill 通常更偏向计算密集，而 Decode 在常见小批量场景下更偏向访存密集。

**GPU 与 CUDA 基础**

GPU 架构、CUDA 编程、性能分析

> > 不应聘 CUDA 算子开发工程师，那么不需要掌握极致的矩阵乘法优化。
>
> GPU：
>
> | 知识                    | 掌握程度           |
> | ----------------------- | ------------------ |
> | SM、Warp、Block、Grid   | 熟练解释           |
> | SIMT                    | 理解执行机制       |
> | Tensor Core             | 理解用途           |
> | Register、Shared Memory | 理解区别           |
> | Global Memory、HBM      | 理解带宽与延迟     |
> | GPU Cache               | 理解基本结构       |
> | PCIe、NVLink            | 理解通信差异       |
> | Warp Divergence         | 理解性能影响       |
> | Occupancy               | 理解影响因素       |
> | Roofline Model          | 能用于判断性能瓶颈 |
>
> | 知识                   | 掌握程度                        |
> | ---------------------- | ------------------------------- |
> | CUDA Kernel            | 能独立编写                      |
> | Thread Indexing        | 熟练掌握                        |
> | cudaMalloc、cudaMemcpy | 熟练使用                        |
> | Shared Memory          | 能在简单算子中使用              |
> | Thread Synchronization | 理解并正确使用                  |
> | CUDA Stream            | 理解异步执行                    |
> | CUDA Event             | 能进行计时                      |
> | CUDA Graph             | 理解减少 Launch Overhead 的原理 |
> | Memory Coalescing      | 能解释并进行简单优化            |
> | Bank Conflict          | 理解基本原理                    |
>
> 能使用 Nsight Systems 或 PyTorch Profiler 分析至少一次 GPU 执行过程即可。

> CUDA编程实践：
>
> - Vector Addition  理解 Kernel Launch、线程索引和 GPU 内存操作。
>
> - Parallel Reduction  理解 Shared Memory、线程同步与并行归约。
>
> - Matrix Multiplication  实现 Naive GEMM 和 Shared Memory Tiling GEMM，对比性能。
>
> - Softmax Kernel  理解数值稳定性、归约、访存开销和算子融合思想
>

**大模型推理系统** ⭐

KV Cache、Batching、Attention、vLLM

> | 知识                      | 需要达到的程度                             |
> | ------------------------- | ------------------------------------------ |
> | Prefill / Decode          | 能分析计算和访存瓶颈                       |
> | KV Cache                  | 能解释原理、计算显存                       |
> | PagedAttention            | 能解释并实现简化版本的分页缓存管理         |
> | Continuous Batching       | 能独立实现简化调度器                       |
> | Static / Dynamic Batching | 能比较优缺点                               |
> | Prefix Caching            | 能解释并实现基本缓存复用                   |
> | RadixAttention            | 理解 Radix Tree 如何管理共享前缀           |
> | Chunked Prefill           | 能解释如何减少调度干扰                     |
> | FlashAttention            | 理解分块计算、Online Softmax 和 IO 优化    |
> | CUDA Graph                | 理解为什么适合 Decode                      |
> | Speculative Decoding      | 理解 Draft、Target、验证与接受率           |
> | 模型量化                  | 理解 INT8、INT4、FP8、AWQ、GPTQ 的基本思想 |
> | PD 分离                   | 能画出系统架构并解释收益与代价             |
> | 推理性能指标              | 能独立进行 Benchmark                       |
>
> - 不需要通读 vLLM 或 SGLang 的全部源码。
>
>   优先阅读以下核心模块：
>
> ```
> API Server 请求接收与流式输出
> ↓
> Engine / Engine Core
> 推理主循环
> ↓
> Scheduler 、 KV Cache Manager
> 请求调度		显存与缓存管理
> ↓
> Model Runner / Worker
> 模型执行与 GPU 管理
> ↓
> Attention Backend / Sampler
> Attention 计算与 Token 采样
> ```
>
> 源码阅读验收标准： 给定一个用户推理请求，能够说明它如何进入系统、排队、分配 KV Cache、进行 Prefill、执行 Decode，最后生成并返回 Token。
>
> 能找到对应源码位置，并修改其中一个模块。

**分布式推理与训练 ** （先掌握原理）

NCCL、TP、PP、DP、FSDP、ZeRO

> 不要求你能够独立训练千亿参数模型，也不要求你有大型 GPU 集群的使用经验。
>
> 分布式通信：
>
> | 知识           | 掌握程度                 |
> | -------------- | ------------------------ |
> | AllReduce      | 能画图解释               |
> | AllGather      | 能画图解释               |
> | ReduceScatter  | 能画图解释               |
> | All-to-All     | 理解 MoE 通信场景        |
> | Broadcast      | 理解用途                 |
> | Ring AllReduce | 理解基本流程             |
> | NCCL           | 能运行简单通信程序       |
> | RDMA           | 理解为什么能降低通信开销 |
> | NVLink / PCIe  | 理解带宽差异             |
> | 通信计算重叠   | 理解基本思想             |
>
> 分布式推理与训练：
>
> | 知识                     | 掌握程度                       |
> | ------------------------ | ------------------------------ |
> | DP                       | 理解数据并行                   |
> | TP                       | 能解释矩阵如何切分             |
> | PP                       | 理解模型分层和 Pipeline Bubble |
> | EP                       | 理解 Expert 分布与通信         |
> | SP / CP                  | 知道解决什么问题               |
> | DDP                      | 理解梯度同步，能运行示例       |
> | ZeRO-1/2/3               | 能解释分别切分什么             |
> | FSDP                     | 理解参数分片和通信             |
> | Activation Checkpointing | 理解计算换显存                 |
> | PD 分离                  | 能解释系统设计                 |
> | Ray                      | 能使用 Task 和 Actor           |
> | Kubernetes               | 能部署基本容器服务             |
>
> **验收标准：** 能够回答以下问题。
>
> - 为什么一个模型需要多个 GPU？
> - TP、PP、DP 分别解决什么问题？
> - 为什么增加 GPU 数量不一定线性提高性能？
> - ZeRO 如何降低训练显存占用？
> - 为什么 MoE 需要 All-to-All？
> - 分布式推理为什么可能受网络带宽限制？
>
> > 如果有两张 GPU，可以实际运行 TP=2 推理和 DDP 训练实验。如果没有，也不必因此推迟。

**两个实战项目**

轻量推理引擎 + 真实推理系统优化

- 项目一：从零实现轻量级大模型推理引擎   —— 证明理解推理引擎

  > 参考仓库：nano-vllm。
  >
  > 目标不是简单复制 nano-vllm，而是参考其设计，理解并独立实现关键机制

  > 做到什么程度就可以结束？
  > - 能够在 GPU 上正常运行真实模型。
  > - 有清晰的系统架构图。
  > - 有核心模块的独立实现。
  > - 有可复现的性能测试。
  > - 能解释每个设计决策。
  > - 有完整的 GitHub README。

- （可选）项目二：基于 vLLM / SGLang 的推理系统优化   —— 解决真实工程问题

  > 优化方向	难度	推荐程度 
  > 请求调度策略优化	★★★	★★★★★
  > Prefix Cache 感知路由	★★★	★★★★★
  > KV Cache 淘汰策略优化	★★★★	★★★★★
  > Chunked Prefill 策略优化	★★★★	★★★★
  > PD 分离与通信优化	★★★★★	★★★★
  > Speculative Decoding 优化	★★★★	★★★★
  > 多模型 GPU 资源调度	★★★★	★★★★
  > CUDA 算子优化	★★★★★	★★★

  > 能在面试中完整回答：
  >
  > 1. 为什么选择这个优化问题？
  > 2. 如何证明它确实是性能瓶颈？
  > 3. 原始框架是如何实现的？
  > 4. 你修改了哪些代码？
  > 5. 为什么你的设计可能有效？
  > 6. 如何保证实验公平？
  > 7. 哪些场景有效，哪些场景无效？
  > 8. 引入了哪些新的问题？

- 如果选择分布式训练项目，可以使用同一个小型 Transformer 模型，对比 DDP、FSDP、ZeRO、Gradient Checkpointing 等技术的显存占用、训练吞吐量、通信时间和扩展效率。



**论文只需要优先阅读这几篇**

| 论文                      | 阅读要求                 |
| ------------------------- | ------------------------ |
| Attention Is All You Need | 理解 Transformer 架构    |
| FlashAttention            | 理解 IO 优化思想         |
| PagedAttention / vLLM     | 精读                     |
| Orca                      | 理解 Continuous Batching |
| SGLang                    | 理解 RadixAttention      |
| Sarathi-Serve             | 理解 Chunked Prefill     |
| DistServe                 | 理解 PD 分离             |
| ZeRO                      | 理解训练显存分片         |
| Megatron-LM               | 理解 Tensor Parallelism  |



**简历投递与面试**

持续进行

算法题、八股复习、项目复盘、针对性补充

- 开始投递：已掌握计算机基础、Transformer、CUDA 基础，Mini-vLLM 已经能够运行模型和实现基本 KV Cache。
- Mini-vLLM 完成，有 Benchmark，能够解释核心推理优化技术

```
C++ / Python / 计算机基础
           v
PyTorch / Transformer / KV Cache
           v
GPU 架构 / CUDA 基础
           v
PagedAttention / FlashAttention / Continuous Batching / 推理调度
           v
项目一：Mini-vLLM
           +--------> 开始投递实习
           |
           v
分布式通信 / 模型并行 / NCCL
           v
项目二：vLLM 调度策略优化
           v
大量投递 + 针对面试补充知识
```



> | 时不学                         | 原因                     |
> | ------------------------------ | ------------------------ |
> | C++ 高级模板元编程             | 投入产出比低             |
> | Linux 内核源码                 | 超出多数入门岗位要求     |
> | 完整机器学习理论               | 与推理系统关联较弱       |
> | 大模型预训练算法               | 不是当前求职主线         |
> | PPO、GRPO 数学推导             | 非 RL Infra 岗位暂不需要 |
> | CUDA 汇编与极致算子优化        | 属于专项岗位             |
> | LLVM、MLIR、TVM 源码           | 属于 AI 编译器专项       |
> | Kubernetes 全部组件源码        | 使用与基本调度原理优先   |
> | NCCL 全部源码                  | 先掌握集合通信           |
> | vLLM 全部源码                  | 只阅读核心执行链路       |
> | Megatron 全部源码              | 先理解分布式训练原理     |
> | Redis、MySQL 深层源码          | 对当前主攻方向优先级较低 |
> | RAG、Agent、Prompt Engineering | 与推理基础设施主线不同   |



### AI Infra整体岗位方向

AI Infra 实际上是一个广义概念，下面的很多岗位都可以归属于 AI Infra。

```mermaid
flowchart TD
    A["AI 应用层<br/>Agent、RAG、智能助手、业务系统"]
    B["AI Infra / 大模型平台<br/>GPU 集群、资源调度、部署、监控、容错"]

    C1["推理服务系统<br/>请求路由、负载均衡、弹性扩容"]
    C2["训练系统<br/>训练任务、数据加载、Checkpoint"]

    D1["推理引擎与优化<br/>vLLM、KV Cache、Batching"]
    D2["分布式训练框架<br/>Megatron、FSDP、ZeRO"]

    E["RL Infra / 训推一体化<br/>Rollout、权重同步、训推协同"]

    F["分布式通信与计算运行时<br/>NCCL、PyTorch、RDMA、CUDA Runtime"]

    G["GPU 算子优化 / AI 编译器<br/>CUDA、Triton、CUTLASS、MLIR"]

    H["硬件层<br/>GPU、Tensor Core、HBM、NVLink"]

    A --> B
    B --> C1
    B --> C2

    C1 --> D1
    C2 --> D2

    D1 <--> E
    D2 <--> E

    D1 --> F
    D2 --> F
    E --> F

    F --> G
    G --> H
```



1. AI Infra / 大模型基础设施开发：**让大量 GPU 资源得到高效、稳定、可靠的使用。**

   > 后端开发 + 云原生 + 分布式系统
   >
   > - 日常工作：GPU 集群管理、资源调度、模型部署、任务管理
   > - 解决的问题：GPU 利用率低、资源争抢、任务失败、服务不稳定
   > - 优化指标：GPU 利用率、任务等待时间、资源成本、可用性
   >
   > 典型工作任务：
   > - 开发 GPU 集群调度系统。
   > - 实现模型训练任务的自动恢复。
   > - 根据业务流量自动扩缩容推理实例。
   > - 实现 GPU 资源隔离和多租户管理。
   > - 优化模型加载速度与冷启动时间。
   > 适合项目： 基于 Kubernetes、Ray、vLLM 的 GPU 推理服务调度平台。

2. 大模型推理服务开发（LLM Serving）：**让大量用户能够低延迟、高吞吐地访问大模型**

   > 高并发后端 + 分布式系统 + 大模型推理
   >
   > - 日常工作：请求路由、负载均衡、模型服务部署  （多个推理实例之上的服务与调度系统）
   > - 解决的问题：高并发、排队延迟、实例负载不均衡
   > - 核心技术：vLLM、SGLang、Ray Serve、Kubernetes
   >   优化指标：TTFT、TPOT、P99、Goodput、服务成本
   >
   > 典型工作任务：
   >
   >   实现 Prefix Cache 感知路由，将具有相同前缀的请求尽量分配到已有缓存的推理实例，从而减少重复计算。
   >
   > 适合项目： 多实例大模型推理服务与缓存感知请求路由系统

3. 大模型推理引擎开发（Inference Engine）：**让模型在 GPU 上更加高效地执行推理**

   > 系统开发 + 内存管理 + 调度算法
   >
   > - 日常工作：推理框架开发、缓存管理、请求调度 （主要修改 vLLM、SGLang 等框架内部的实现）
   > - 解决的问题：显存浪费、吞吐量低、调度效率低
   >
   > 典型工作任务：
   >
   > - 实现新的 KV Cache 分配策略。
   > - 优化 Continuous Batching 调度器。
   > - 实现 Chunked Prefill。
   > - 支持新的模型架构。
   > - 优化 CUDA Graph 的使用。
   > - 降低 CPU 调度开销。
   >
   > **适合项目：** Mini-vLLM + vLLM 调度策略优化

4. 大模型推理优化（Inference Optimization）：**在保证模型质量满足要求的前提下，让推理更快、更省显存、更便宜**

   > 性能工程 + 高性能计算 + 模型算法
   >
   > - 推理优化并不是一个单独的技术层，而是横跨多个层次：
   > - 日常工作：Profiling、瓶颈分析、性能实验、源码优化
   > - 解决的问题	GPU 空闲、访存瓶颈、计算效率低
   > - 核心语言	C++、Python、CUDA、Triton
   >   核心技术	Nsight、vLLM、FlashAttention、量化
   >   优化指标	延迟、吞吐量、显存、带宽利用率
   >   CUDA 要求	视优化层次而定
   >
   > ```
   > 模型算法级优化（偏算法研究）
   > 量化、投机解码、蒸馏、稀疏化
   > |
   > 推理引擎级优化  -- 偏系统开发
   > KV Cache、Batching、调度策略
   > |
   > 分布式系统级优化
   > PD 分离、通信重叠、模型并行
   > 偏分布式系统
   > |
   > GPU 算子级优化
   > FlashAttention、GEMM、Kernel Fusion
   > 偏高性能计算
   > 
   > ```
   >
   > 适合项目： vLLM 调度优化、KV Cache 优化、Speculative Decoding 实验、量化性能分析。
   >
   > 与推理引擎开发相比，推理优化更加注重性能瓶颈分析、实验设计和优化效果

5. 分布式推理开发（Distributed Inference）：**让多张 GPU、多台服务器协同完成模型推理**

   > 分布式系统 + GPU 通信 + 模型并行
   >
   > - 日常工作	多卡推理、跨节点推理、模型切分
   >   解决的问题	单卡显存不足、跨卡通信开销、扩展效率低
   >   核心语言	Python、C++、CUDA
   >   核心技术	NCCL、RDMA、NVLink、vLLM、SGLang
   >   核心知识	TP、PP、DP、EP、PD 分离
   >
   > 典型工作任务：
   > - 优化 Tensor Parallelism 的通信开销。
   > - 实现跨服务器的 KV Cache 传输。
   > - 优化 MoE 模型的 Expert Parallelism。
   > - 实现 Prefill 和 Decode 分离部署。
   > - 优化多 GPU 的负载均衡。
   > 适合项目： 多卡模型并行实验、PD 分离推理系统、分布式 KV Cache 管理。
   >
   > 相比单机推理引擎，这个方向更重视网络通信、分布式调度和硬件拓扑

6. 分布式训练开发（Training Infra）：**让大量 GPU 高效、稳定地协同训练大模型**

   > 深度学习框架 + 分布式计算 + 高性能通信
   >
   > - 日常工作	分布式训练框架、显存优化、通信优化
   >   解决的问题	训练速度慢、显存不足、训练中断
   >   核心语言	Python、C++、CUDA
   >   核心技术	PyTorch、Megatron-LM、DeepSpeed、FSDP
   >   核心知识	DDP、ZeRO、模型并行、梯度同步
   >   优化指标	MFU、训练吞吐量、扩展效率、训练成本
   >
   > 典型工作任务：
   > - 优化梯度同步与计算的重叠。
   > - 减少训练显存占用。
   > - 优化 Pipeline Bubble。
   > - 实现分布式 Checkpoint。
   > - 提高千卡训练的稳定性。
   > - 优化 MoE 模型训练通信。
   >
   > 适合项目： DDP、FSDP、ZeRO 的训练性能与显存对比，以及通信瓶颈优化。
   >
   > > 分布式训练工程师 - 关注如何高效完成训练
   > >
   > > 大模型训练算法工程师 - 如何通过训练提升模型能力

7. RL Infra / 训推一体化开发：**让大模型强化学习与后训练过程高效运行**

   > 分布式训练 + 推理系统 + 强化学习
   >
   > - 日常工作	Rollout 调度、权重同步、训推协同
   >   解决的问题	生成速度慢、GPU 空闲、训推资源冲突
   >   核心语言	Python、C++
   >   核心技术	verl、Ray、vLLM、SGLang、FSDP
   >   核心知识	GRPO、PPO、Rollout、异步强化学习
   >
   > 典型工作任务是解决 Rollout 生成与模型训练之间的资源利用问题，例如避免训练 GPU 等待推理结果而长期空闲。
   >
   > 适合项目： 基于 verl 的强化学习训练性能分析与 Rollout 调度优化。

8. GPU 算子开发与优化：**让模型中的单个计算操作执行得更快**

   > C++ + CUDA + GPU 体系结构 + 高性能计算
   >
   > - 例如优化矩阵乘法、Attention、Softmax、RMSNorm 等计算
   > - 日常工作	编写 CUDA Kernel、Triton Kernel、性能调优
   >   解决的问题	访存效率低、计算效率低、Kernel Launch 开销
   >   核心语言	C++、CUDA、Triton
   >   核心技术	CUTLASS、CuTe、Nsight、cuBLAS
   >   核心知识	Tiling、Warp、Shared Memory、Tensor Core
   >   CUDA 要求	极高
   >
   > 适合项目： CUDA GEMM 优化、Triton FlashAttention 实现、Fused RMSNorm。
   >
   > 这个方向与传统后端的区别比较大。适合明确喜欢底层硬件与性能优化

9. AI 编译器开发：**自动将模型计算图转换成高效的硬件执行代码**

   > 编译原理 + C++ + GPU 计算
   >
   > - 日常工作	计算图优化、编译器 Pass、代码生成
   >   核心语言	C++、Python
   >   核心技术	LLVM、MLIR、TVM、Triton、TorchInductor
   >   核心知识	IR、SSA、Lowering、算子融合
   >
   > GPU 算子工程师通常是手动编写高性能计算代码，而 AI 编译器工程师更多是开发自动生成和优化这些代码的工具

10. MLSys 系统研究：**研究新的机器学习系统架构、调度算法和性能优化方法**

    > 计算机系统 + 算法设计 + 科研
    >
    > | 研究方向   | 典型研究问题                     |
    > | ---------- | -------------------------------- |
    > | 推理调度   | 如何降低高并发请求的尾延迟       |
    > | KV Cache   | 如何更高效地共享、压缩和传输缓存 |
    > | 分布式推理 | 如何减少跨节点通信成本           |
    > | 分布式训练 | 如何提高大规模 GPU 集群扩展效率  |
    > | RL Infra   | 如何减少训推过程中的 GPU 空闲    |
    > | GPU 计算   | 如何设计更高效的计算算子         |
    > | AI Infra   | 如何设计更优的资源调度算法       |
    >
    > 代表性学术会议包括 MLSys、OSDI、SOSP、NSDI、ASPLOS、EuroSys、SC



假设一家大模型公司拥有1000张 GPU，正在训练并部署一个大型 MoE 模型：

| 岗位         | 负责解决的问题                     |
| ------------ | ---------------------------------- |
| AI Infra     | 如何管理和分配这1000张 GPU         |
| LLM Serving  | 如何处理大量用户的推理请求         |
| 推理引擎     | 如何让每个推理实例更高效地执行请求 |
| 推理优化     | 如何降低推理延迟、显存和计算成本   |
| 分布式推理   | 如何让多张 GPU 协同执行模型推理    |
| 分布式训练   | 如何让大量 GPU 协同完成模型训练    |
| RL Infra     | 如何让强化学习的训练与推理高效协作 |
| GPU 算子     | 如何加速模型中的 Attention 和 GEMM |
| AI 编译器    | 如何自动生成高效的 GPU 计算代码    |
| MLSys 研究   | 如何提出比现有系统更优的新方法     |
| 模型算法研究 | 如何提升模型本身的智能与能力       |

### **面试侧重点**

| 岗位        | 面试重点                                           |                                |
| ----------- | -------------------------------------------------- | ------------------------------ |
| AI Infra    | **后端**八股、**分布式**系统、**K8s、资源调度**    | 与传统后端和分布式系统高度重合 |
| LLM Serving | **高并发**、网络、负载均衡、推理**调度**           | 转型成本较低                   |
| 推理引擎    | Transformer、**KV Cache**、**vLLM 源码**、内存管理 |                                |
| 推理优化    | GPU 架构、Roofline、Profiling、**优化实验**        | 适合性能工程与系统研究         |
| 分布式推理  | TP、PP、EP、**NCCL**、RDMA、PD 分离                | 适合深入分布式系统与通信       |
| 分布式训练  | **PyTorch**、DDP、FSDP、ZeRO、梯度同步             | 补充分布式深度学习知识         |
| RL Infra    | GRPO、Rollout、Ray、权重同步、训推协同             | 未来向后训练领域延伸           |
| GPU 算子    | C++、**CUDA**、GPU 架构、GEMM、**手写 Kernel**     | 需要专项 CUDA 与硬件知识       |
| AI 编译器   | C++、**编译原理、IR、计算图**、代码生成            |                                |
| MLSys 研究  | 论文、科研项目、系统设计、实验分析                 |                                |

> 只有理解一个系统是如何运行的，才能更有效地判断它为什么运行得慢，以及应该如何优化。
>
> **推理引擎开发是建立系统能力，推理优化是在系统能力之上建立性能工程能力**

| 如果你喜欢……                 | 推荐岗位    |
| ---------------------------- | ----------- |
| 后端架构、微服务、资源管理   | AI Infra    |
| 高并发、负载均衡、请求调度   | LLM Serving |
| 内存管理、缓存、数据结构     | 推理引擎    |
| 找性能瓶颈、做实验、优化代码 | 推理优化    |
| 网络通信、多机多卡协作       | 分布式推理  |
| 深度学习框架、大规模训练     | 分布式训练  |
| 强化学习、模型训练与系统结合 | RL Infra    |
| C++、硬件、并行计算          | GPU 算子    |
| 编译原理、程序分析、代码生成 | AI 编译器   |
| 阅读论文、设计新算法和系统   | MLSys       |

- 主攻大模型推理系统开发，兼顾 AI Infra 和分布式推理，以推理引擎及性能优化作为核心竞争力

```
第一梯队 · 主投岗位AI Infra、LLM Serving、推理引擎开发
- 重点学习 C++、Python、操作系统、分布式系统、Transformer、KV Cache、vLLM。

第二梯队 · 同时尝试推理优化、分布式推理、分布式训练、RL Infra
- 额外学习 CUDA、NCCL、模型并行、FSDP、ZeRO、Ray。
```

### 学习主线

```mermaid
flowchart TD
    A["C++ / Python / 计算机基础"]
    B["PyTorch / Transformer / KV Cache"]
    C["GPU 架构 / CUDA 基础"]
    D["大模型推理系统核心技术"]
    E["项目一：Mini-vLLM"]
    F["vLLM 核心源码阅读"]
    G["项目二：vLLM 调度策略优化"]
    H["分布式推理与训练"]
    I["开始投递实习"]
    J["根据面试反馈补充知识"]

    A --> B --> C --> D --> E
    E --> F --> G
    E --> I
    F --> H
    G --> J
    H --> J
    I --> J
```

| 知识模块    | 学习深度       | 停止条件                       |
| ----------- | -------------- | ------------------------------ |
| C++         | 够用           | 能阅读工程源码、编写多线程程序 |
| Python      | 熟练           | 能独立开发推理引擎             |
| 操作系统    | 面试水平       | 能解释内存管理、并发与调度     |
| 计算机网络  | 面试水平       | 理解 TCP、RPC、RDMA            |
| 数学        | 够用           | 能推导 Attention、计算量与显存 |
| 深度学习    | 够用           | 理解前向传播、反向传播         |
| PyTorch     | 熟练           | 能独立实现 Transformer         |
| Transformer | 深入           | 能手写 Attention 和 KV Cache   |
| GPU 架构    | 深入理解       | 能判断计算与访存瓶颈           |
| CUDA        | 基础实践       | 能编写基础 Kernel 并分析性能   |
| 推理系统    | 重点深入       | 能独立实现简化推理引擎         |
| vLLM 源码   | 专项深入       | 能追踪请求流程并修改核心模块   |
| 分布式推理  | 原理＋基础实践 | 理解模型并行与通信开销         |
| 分布式训练  | 原理优先       | 理解 DDP、FSDP、ZeRO           |
| Kubernetes  | 基础使用       | 能部署和管理推理服务           |

耗时：

两个实战项目  >> 大模型与推理系统理论 >> 计算机基础 == GPU, CUDA与性能分析 >> 分布式推理与训练

### **不要学完所有理论才开始项目**

学习与项目应该交叉进行。

| 学完的知识           | 立即进行的实践           |
| -------------------- | ------------------------ |
| PyTorch、Transformer | 手写简化 Transformer     |
| Prefill、Decode      | 实现自回归生成           |
| KV Cache             | 实现缓存管理             |
| PagedAttention       | 实现分页式缓存           |
| Continuous Batching  | 实现请求调度器           |
| CUDA                 | 编写算子并进行 Profiling |
| vLLM 源码            | 修改调度策略             |

这样学习完推理系统知识时，Mini-vLLM 项目也基本成型了。

### **2. 分布式训练暂时降低优先级**

如果你的主攻方向是推理引擎与推理优化，那么：

- **重点掌握：** TP、PP、DP、EP、NCCL、PD 分离。
- **基本掌握：** DDP、FSDP、ZeRO、Gradient Checkpointing。
- **暂时延后：** Megatron 源码、复杂训练并行策略、RL Infra、GRPO、训推协同。

除非你之后明确想主投分布式训练岗位，否则不需要在这部分投入太多时间。

### **3. 增加性能分析的比重**

推理优化岗位非常看重性能分析能力，因此两个项目都应该包含：

- Benchmark 基线建立
- PyTorch Profiler
- Nsight Systems
- Roofline Model
- 性能瓶颈定位
- 优化前后对比实验
- 不同负载下的性能分析

不需要再为此单独做第三个项目。







## 具身智能+机器人

算法侧：强化学习、LLM、运动控制

软件：底层软件、ROS开发

感知与环境：视觉、力控、触觉

硬件：关节、高速、传感器、整机集成

- 项目为王
- 精准学习

> 软件 / AI + 补充 机器人的建模、运动学基础 → 感知规划算法岗
>
> 后端 → 机器人通信/架构岗
>
> 汽车智能座舱 → 机器人视觉 感知

模型架构：

- Vision- Language- Action, VLA：结合视觉, 语言, 动作的大模型。 先理解图像和指令，泛化强, 适合通用机器人助手 （算力消耗大, 推理可能较慢）
- 世界动作模型 World Model：预测动作影响的下一时刻画面。 对动作语义理解更强； 数据来源更广, 网络视频可用
- 传统视觉算法：多个模块拼起来控制机器人-YOLO识别目标、 GraspNet 计算抓取姿态。 工业界常用, 稳定可靠。  （泛化较差, 开发成本高）

训练策略：

- 行为克隆 BC ：人示范一次, 机器人跟着学   （遇到新情况, 可能不会处理）
- 强化学习 RL：不断尝试+奖励反馈。适合奖励信号清晰的场景, 例如运动控制  （训练成本高, 常先仿真再sim2real）

2026年方向：

世界动作模型值得关注, 但落地仍看传统方法 。

世界动作模型: 很好的研究切入点 。机器人+视频生成都可用； 生态目前不如 VLA 成熟。 

机器人落地仍以传统方法为主。



具身大模型 ：面向机器人, 智能驾驶等实体系统； 不仅会说, 会看, 还要会做 。需要感知, 决策与执行。



机器人数据：通常是一条连续轨迹。每一时刻都记录观察, 指令, 状态与动作。  包含：

- 视觉数据 ：彩色图像、 深度图像、 第一人称视频
- 语言数据 ：任务指令 、文本描述
- 动作数据：关节角度、 夹爪状态 、底盘速度

> 视觉数据 十 语言数据 十 动作数据 共同构成一次  机器人轨迹(Trajectory)

五种常见采集方式：

- 示教  ：直接拖动机械臂   （长时间拖动较累 采集效率有限）
-  遥操  ：通过手柄, VR或主从机械臂远程控制机器人。 （设备要求较高 通信延迟敏感 依赖操作者熟练度）
- UMI便携采集 ： 手持夹爪在真实环境中直接完成操作  （不必一直占用真实机器人 降低采集成本 提高采集速度 适合大量人类操作数据）
- 仿真 ：在虚拟环境中自动生成大量机器人数据  （存在虚实差距 通常需要真实数据微调）
- 第一人称 Ego 数据：用头戴, 胸前或手腕相机记录人类操作过程   （通常没有准确机器人关节数据 需要动作估计, 轨迹重建或联合训练）



机器人移动：

- 视觉语言导航(VLN)：结合自然语言指令与视觉感知 直接理解并执行导航任务
- 传统模块化导航 ：基于SLAM建图, 定位与路径规划 实现自主避障与到达目标。 感知环境-定位-建图-路径规划



传统机器人手臂控制：手眼标定（相机坐标→机械臂坐标） → 视觉定位（目标检测+位姿估计）  → 抓取规划  → 逆运动学（位置换成关节角度）

工厂流水线常见。
