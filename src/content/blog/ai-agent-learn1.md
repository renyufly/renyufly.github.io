---
title: "AI Agent 学习"
description: ''
date: "2026-12-06"
updatedDate: "2026-12-06"
language: zh-CN
tags:
  - LLM
  - AI agent
  - RAG
categories:
  - LLM
  - AI agent
  - RAG
comments: false
---

# AI Agent 学习

区分 Agent 应用层、平台层和基础设施层：

- **业务产品层**：智能客服 · AI 搜索 · Coding Agent · 企业办公助手

- **Agent 应用开发层**：业务 Workflow · RAG · Prompt · Multi-Agent · 业务工具

  > - 开发售后退款 Agent。
  > - 接入订单、物流、支付等内部业务 API。
  > - 优化 RAG 检索效果。
  > - 设计意图识别和任务路由。
  > - 优化 Prompt、Context 和工具描述。
  > - 分析线上 Agent 失败案例。
  > - 建设业务评估集并进行回归测试。

- **Agent Platform / Harness 层**：Context · Memory · Skills · Tool Registry · Evaluation

  > 负责为不同业务团队提供通用 Agent 开发能力。将这些重复能力抽象成公共服务。
  >
  > | 模块                | 实际开发工作                           |
  > | ------------------- | -------------------------------------- |
  > | Model Gateway       | 统一模型接口、模型路由、限流、Fallback |
  > | Tool Platform       | 工具注册、发现、鉴权、版本管理         |
  > | Memory Service      | 长期记忆存储、检索、更新与隔离         |
  > | Context Manager     | 上下文组装、裁剪、压缩、Token 预算     |
  > | Skills Platform     | Skill 注册、动态加载、权限控制         |
  > | Evaluation Platform | 评估数据集、自动评估、版本对比         |
  > | Observability       | Trace、Span、调用轨迹、成本统计        |

- **Agent Runtime 层**：Agent Loop · Scheduler · State · Checkpoint · Sandbox

  > 业务开发者只需要配置 Agent，而你的团队负责实现背后的 `runtime.run()`。
  >
  > - **开发统一模型调用层（Model Gateway）**：设计统一的模型接口；增加模型路由、请求限流、指数退避、Fallback、Token 统计、Prompt Caching 和统一错误码
  >
  >   > 就是传统后端中的适配器模式、策略模式、API Gateway 和服务治理
  >
  > - **开发 Tool Registry 与 Tool Executor**：
  >
  > - Agent 平台接入了上千个工具，包括内部 HTTP API、RPC 服务、MCP Server、数据库查询和代码执行环境。你需要实现统一的工具注册和执行机制。
  >
  >   | 工程问题                 | 解决方案                              |
  >   | ------------------------ | ------------------------------------- |
  >   | 模型生成了不存在的工具名 | Registry 白名单                       |
  >   | 工具参数不合法           | JSON Schema / Pydantic 校验           |
  >   | 工具调用超时             | Timeout                               |
  >   | 工具并发量过大           | Semaphore / 限流                      |
  >   | 工具执行失败             | 分类错误处理、有限重试                |
  >   | 用户无权执行工具         | RBAC / ABAC                           |
  >   | 工具有业务副作用         | 幂等键、审批、业务状态校验            |
  >   | 工具输出包含恶意指令     | 不可信数据隔离、Prompt Injection 防护 |
  >   | 工具数量过多             | 动态工具发现与按需加载                |
  >
  > - **开发 Checkpoint 与 Durable Execution**：如果工具已经执行成功，而 Checkpoint 还没有保存，服务器就宕机了怎么办。
  >
  >   > 涉及传统分布式系统中的：
  >   >
  >   > - At-least-once Execution（至少一次执行）。
  >   > - Idempotency（幂等性）。
  >   > - Transactional Outbox。
  >   > - Saga 与补偿事务。
  >   > - 任务重试与状态一致性。
  >
  > - **开发 Context Manager**：实现一个上下文管理器。假设一个 Agent 执行了 50 轮工具调用，每次搜索工具返回大量网页内容，不能每轮都把完整历史传给模型。
  >
  >   考虑哪些信息应该保留、哪些应该摘要、哪些应该外部存储、什么时候重新检索，以及如何保证压缩后不会丢失关键任务约束。

- **AI 与分布式基础设施层**：Model Gateway · 推理服务 · 数据库 · 消息队列 · K8s



企业级 Agent 框架的代码组织和设计思想：

| 项目                                                         | 背景                         | 重点学习内容                       |
| ------------------------------------------------------------ | ---------------------------- | ---------------------------------- |
| [Eino](https://github.com/cloudwego/eino?utm_source=chatgpt.com) | CloudWeGo 生态，字节跳动开源 | Go Agent 框架、组件抽象、图编排    |
| [AgentScope](https://github.com/agentscope-ai/agentscope?utm_source=chatgpt.com) | 阿里相关开源 Agent 项目      | Agent Runtime、消息、工具、记忆    |
| [Spring AI Alibaba](https://github.com/alibaba/spring-ai-alibaba?utm_source=chatgpt.com) | 阿里相关 Java AI 应用生态    | Java Agent、企业应用集成、Graph    |
| [OpenAI Agents SDK](https://github.com/openai/openai-agents-python?utm_source=chatgpt.com) | OpenAI 开源                  | Runner、Tool、Handoff、Guardrails  |
| [Google ADK](https://github.com/google/adk-python?utm_source=chatgpt.com) | Google 开源                  | Runner、Session、Event、Agent 抽象 |
| [LangGraph](https://github.com/langchain-ai/langgraph?utm_source=chatgpt.com) | LangChain 开源               | Graph、Checkpoint、状态与调度      |
| [Temporal](https://github.com/temporalio/temporal?utm_source=chatgpt.com) | 持久化工作流基础设施         | Durable Execution、任务恢复        |

LLM API / Tool Calling

**Agent Loop（当前）**

ReAct / Planning / Reflection

State / Memory / Context Engineering

LangGraph / Agent Runtime

Multi-Agent / Harness Engineering



## RAG

RAG 的全称是 Retrieval-Augmented Generation，即检索增强生成。





### TF-IDF





## **意图识别（Intent Recognition）**

意图识别是指根据用户输入、对话历史以及当前业务状态，判断用户真正想完成什么任务，并将其转换为系统能够理解和处理的意图类别或结构化任务。

在 AI Agent 应用中，意图识别通常是连接**自然语言输入与后端业务执行逻辑**的桥梁。

- 一种**基于自然语言的动态请求路由（Semantic Routing）**

| 用户输入           | 意图（Intent）  | 后续处理         |
| ------------------ | --------------- | ---------------- |
| 我的快递到哪了？   | query_logistics | 调用物流查询工具 |
| 帮我取消昨天的订单 | cancel_order    | 进入订单取消流程 |
| 这件衣服能退吗？   | consult_refund  | RAG 检索退货政策 |

```
传统后端
HTTP Request: GET /orders/123
API Router - 确定性路由
Order Service

AI 应用
User Query:帮我查一下订单
Intent Router-语义理解与路由
Order Agent / Tool
```

- 传统 API 路由通常是确定性的，而基于模型的意图识别具有不确定性，需要额外设计校验、兜底和评估机制。

一个完整的任务理解过程通常包含以下几个部分：

| 概念                                | 作用                     | 示例         |
| ----------------------------------- | ------------------------ | ------------ |
| Intent（意图识别）                  | 判断用户想做什么         | 查询天气     |
| Entity（实体识别）                  | 提取涉及的对象           | 北京         |
| Slot Filling（槽位填充）            | 提取业务所需参数         | city=北京    |
| Context Understanding（上下文理解） | 理解指代、省略和历史信息 | 那明天呢？   |
| Task Routing（任务路由）            | 决定由谁处理任务         | Weather Tool |

- 意图识别、实体提取、槽位填充是不同的任务。但在现代 LLM 应用中，经常通过一次模型调用同时完成。

**意图识别的五种实现方式**

| 实现方式         | 核心原理                   | 优点                   | 缺点                   |
| ---------------- | -------------------------- | ---------------------- | ---------------------- |
| Rule-based       | 关键词、正则、规则匹配     | 快、成本低、可控       | 泛化能力差             |
| 传统分类模型     | BERT、FastText 等          | 延迟低、适合固定业务   | 需要标注训练数据       |
| Embedding        | 向量语义相似度             | 无需训练分类器、易扩展 | 相近意图容易混淆       |
| LLM + Prompt     | 利用大模型语义理解能力分类 | 泛化强、开发快         | 成本、延迟、不确定性   |
| Function Calling | 模型直接选择工具及参数     | 与 Agent 天然结合      | 依赖工具定义与模型能力 |

**基于规则（Rule-based）**:

最简单的实现方式，通过关键词、正则表达式或者业务规则判断用户意图

```py
def recognize_intent(query: str) -> str:
    if "退款" in query or "退钱" in query:
        return "refund"

    if "快递" in query or "物流" in query:
        return "query_logistics"

    if "天气" in query:
        return "query_weather"

    return "unknown"
```

- 缺点：规则无法很好地处理语义、否定、隐含意图和多意图。
- 在生产环境中，明确指令、固定命令、业务状态判断等场景依然适合使用规则，可以减少不必要的模型调用

**基于传统 NLP 分类模型**

本质上是一个**文本分类（Text Classification）任务**。例如使用 BERT 进行意图分类。

训练时准备大量带标签的数据：

```
我的快递到了吗       → query_logistics
包裹什么时候送到     → query_logistics
我想退货             → refund
```

通过监督学习，模型学习文本语义特征与意图类别之间的映射关系。

对于单标签多分类任务，通常使用 Softmax 和交叉熵损失函数；对于多标签分类任务，则可以使用 Sigmoid 和二元交叉熵损失。

- **适用场景：** 意图类别相对固定、拥有足够标注数据、请求量大、对延迟和成本敏感的业务，例如大型智能客服系统。

**基于 Embedding 的语义匹配**

 Semantic Router（语义路由器）的一种实现方式。

核心思想是：**语义相似的文本，在向量空间中的距离通常比较接近。**

首先，为每个意图准备一些代表性的描述或示例语句：

```py
intent_examples = {
    "refund": [
        "我想退款",
        "帮我申请退货",
        "把钱退给我"
    ],
    "query_logistics": [
        "我的快递到哪里了",
        "帮我查一下物流",
        "包裹什么时候送到"
    ],
    "general_chat": [
        "你好",
        "介绍一下你自己"
    ]
}
```

提前通过 Embedding 模型将这些示例转换为向量。当用户输入新的 Query 时，将 Query 也转换为向量，计算它与各个意图示例之间的相似度。

常用的相似度计算方式是余弦相似度（Cosine Similarity）

```python
query_vector = embedding_model.encode(query)

scores = {
    intent: max(
        cosine_similarity(query_vector, vector)
        for vector in vectors
    )
    for intent, vectors in intent_vectors.items()
}

best_intent = max(scores, key=scores.get)

if scores[best_intent] < threshold:
    return "unknown"

return best_intent
```

- **它和 RAG 的检索原理基本一致。** 只不过 RAG 检索的是知识文档，而 Semantic Router 检索的是意图类别对应的语义示例。

- 缺点：语义相近不代表意图一致。

  例如：

  - 我想申请退款。
  - 我想查询退款进度。
  - 我想取消退款申请。
  - 我想了解退款政策。

  这四句话的向量可能非常接近，但对应的业务行为完全不同

**基于 LLM + Prompt + Structured Output** ⭐

不需要自己训练分类模型，而是利用大模型已经具备的语言理解和上下文理解能力完成分类。

**第一步：定义意图类别**

不是简单地把类别名称告诉模型，而是明确每个类别的语义边界。

```py
query_logistics:
    用户想查询订单物流状态、配送进度。

consult_refund:
    用户想了解退款条件、退款政策，
    但没有明确要求执行退款。

apply_refund:
    用户明确要求发起退款操作。

general_chat:
    用户进行闲聊或一般性问答。

unknown:
    用户意图不明确，或者超出系统支持范围。
```

**第二步：设计 Prompt**

通常采用 Zero-shot 或 Few-shot 分类。

```
你是一个电商客服意图分类器。

根据用户当前输入、历史对话和业务状态，
判断用户的真实意图。

规则：
1. 只能从预定义意图中选择。
2. 区分咨询业务与执行业务。
3. 不要将否定表达识别为执行请求。
4. 无法判断时返回 unknown。
5. 不要编造缺失的业务参数。

示例：
"退款需要什么条件" → consult_refund
"帮我申请退款" → apply_refund
"我的快递到哪了" → query_logistics
"我想处理一下" → unknown
```

- Few-shot 示例尤其适合解决类别边界模糊的问题。

**第三步：通过 Structured Output 约束输出**

不要让模型自由生成文本，然后再用字符串匹配提取意图。

应该定义 JSON Schema 或 Pydantic Model，限制模型输出的结构和类别范围。OpenAI 的 Responses API 提供了基于 Schema 的结构化输出能力。

工程思想：**让 LLM 负责语义理解，让确定性的后端代码负责业务执行。**

- Structured Output 只能保证输出符合预定义结构，不能保证意图判断正确，也不能保证业务参数真实有效。因此，后端仍然需要进行参数校验、鉴权、订单归属检查和业务状态校验。

```py
import os
from typing import Literal

from openai import OpenAI
from pydantic import BaseModel

client = OpenAI()


class IntentResult(BaseModel):
    intent: Literal[
        "query_logistics",
        "consult_refund",
        "apply_refund",
        "general_chat",
        "unknown"
    ]
    order_id: str | None
    need_clarification: bool
    clarification_question: str | None


SYSTEM_PROMPT = """
你是电商客服意图分类器。

意图定义：
- query_logistics：查询物流状态
- consult_refund：咨询退款政策
- apply_refund：明确要求发起退款
- general_chat：闲聊或一般问答
- unknown：意图不明确或超出支持范围

规则：
1. 区分业务咨询与实际执行。
2. 结合对话上下文理解用户意图。
3. 不得编造订单号。
4. 查询物流和申请退款需要订单号，
   缺少时设置 need_clarification 为 true。
5. 意图不明确时返回 unknown 并提出澄清问题。
"""


def recognize_intent(
    query: str,
    history: list[dict] | None = None
) -> IntentResult:

    response = client.responses.parse(
        model=os.environ["LLM_MODEL"],
        instructions=SYSTEM_PROMPT,
        input=[
            *(history or []),
            {"role": "user", "content": query}
        ],
        text_format=IntentResult
    )

    result = response.output_parsed

    if result is None:
        raise ValueError("意图识别失败")

    return result
=====================
result = recognize_intent("帮我申请退款")
print(result.model_dump())
'''
{
  "intent": "apply_refund",
  "order_id": null,
  "need_clarification": true,
  "clarification_question": "请提供需要退款的订单号。"
}
'''
# 后端根据识别结果进行路由
def route(result: IntentResult):
    if result.need_clarification:
        return result.clarification_question

    match result.intent:
        case "query_logistics":
            return query_logistics(result.order_id)

        case "consult_refund":
            return rag_search("退款政策")

        case "apply_refund":
            return refund_workflow(result.order_id)

        case "general_chat":
            return chat()

        case _:
            return "请进一步描述您的需求。"
```

**基于 Function Calling 实现隐式意图识别**:

在 Agent 系统中，不一定需要单独设置一个意图识别模块。

- **Function Calling 可以看作将意图理解、参数提取与工具选择融合在一起的机制**，但它并不等同于意图识别。

直接向 LLM 注册工具；在用户输入后，LLM 直接进行 判断并生成 tool calling 参数，然后调用工具。

| 对比维度     | 显式意图识别                 | Function Calling           |
| ------------ | ---------------------------- | -------------------------- |
| 输出         | 意图标签、业务参数           | 工具名称、调用参数         |
| 路由控制权   | 主要在后端                   | 模型选择，后端约束         |
| 可观测性     | 方便单独统计意图             | 主要通过工具调用轨迹       |
| 灵活性       | 相对固定                     | 更灵活                     |
| 适用场景     | 客服、业务工作流、Agent 分发 | **通用 Agent**、多工具调用 |
| 额外模型调用 | 可能需要独立分类调用         | 可省去独立分类调用         |

实际项目中，可以采用**分层混合意图识别（Hybrid Intent Routing）**方案，而不是所有请求都交给大模型。

设计思想是 **Cascade（级联）**：优先使用成本低、延迟低的方法处理简单请求，将复杂请求交给能力更强的模型。

- 多层路由也会引入额外复杂度和串行延迟。对于请求量不大的 MVP，直接采用 LLM + Structured Output 通常更加合理

```mermaid
flowchart TD
    A["用户输入 + 对话状态"] --> B["规则匹配 / 固定命令"]

    B -->|命中| E
    B -->|未命中| C["Embedding 语义路由"]

    C -->|高相似度且无明显歧义| E
    C -->|低相似度 / 意图歧义| D["LLM 意图分类"]

    D --> E["结构化结果与业务校验"]

    E --> F{"是否满足执行条件？"}

    F -->|否| G["意图澄清 / 槽位补全 / 转人工"]
    F -->|是| H["业务路由分发"]

    H --> I["RAG 知识库问答"]
    H --> J["Workflow 业务工作流"]
    H --> K["Agent / Tool Calling"]
    H --> L["LLM 直接回复"]

    G -.->|用户补充信息| A

    subgraph Infrastructure["横向基础设施"]
        M["Tracing 链路追踪"]
        N["Evaluation 评估体系"]
        O["日志监控"]
        P["成本与延迟统计"]
        Q["权限与安全控制"]
    end

    classDef router fill:#e8f0fe,stroke:#4285f4,color:#1e40af
    classDef execution fill:#e6f4ea,stroke:#34a853,color:#166534
    classDef fallback fill:#fff4e5,stroke:#f59e0b,color:#92400e

    class B,C,D,E,H router
    class I,J,K,L execution
    class G fallback
```

**处理置信度和意图不明确**：

假设 Embedding 路由返回的两个相似度很近：

```
if top1_score < threshold:
    return "unknown"

if top1_score - top2_score < margin:
    return llm_classify(query)

return top1_intent
```

- **LLM 自己生成的 confidence=0.95 并不代表它真的有 95% 的正确率。**

  模型自报置信度、Embedding 相似度、分类模型的 Softmax 概率是不同的概念。即使是 Softmax 概率，也可能需要通过校准（Calibration）才能更可靠地反映真实正确率

**处理多轮对话**：

需要结合 Session State（会话状态）：

```py
state = {
    "current_intent": "apply_refund",
    "current_step": "awaiting_order_id",
    "slots": {
        "order_id": None
    }
}
```

实际输入给模型的内容应当包括当前 Query、相关历史对话、当前业务状态和已经收集的槽位信息。

如果用户正在填写某个参数，后端可以优先进行参数解析，不必每轮都重新执行完整的意图分类。

但也不能锁死当前意图。例如用户突然说“算了，不退了，帮我查一下快递”，系统需要**支持意图切换（Intent Switching）**。

**处理多意图**：

> 帮我查一下物流，再告诉我这件商品能不能退款。

这实际上包含两个意图。

单标签分类已经不能满足需求，可以改为多标签输出：

```
{
  "intents": [
    {
      "intent": "query_logistics",
      "order_id": "12345"
    },
    {
      "intent": "consult_refund",
      "order_id": "12345"
    }
  ]
}
```

- 如果两个任务相互独立，可以并行执行；如果存在依赖关系，则需要顺序执行
- **意图识别解决的是用户想做什么，Planning 解决的是如何完成用户的目标。**

**评估和优化意图识别**：

不能依靠人工随便测试几句话就判断效果好不好。

需要构建 Golden Dataset（黄金评估集），覆盖正常表达、口语表达、相似意图、否定表达、多轮指代、多意图、未知意图等场景。—— **Evaluation-driven Development（评估驱动开发）**

- 优化时应当针对这些错误样本，调整意图定义、增加边界 Few-shot 示例、优化分类模型或设置二次确认机制，再执行回归评估。

| 评估指标          | 作用                                   |
| ----------------- | -------------------------------------- |
| Accuracy          | 整体分类正确率                         |
| Precision         | 被识别为某意图的请求中，有多少是正确的 |
| Recall            | 某意图的真实请求中，有多少被正确识别   |
| Macro-F1          | 平等衡量各意图类别的分类效果           |
| Confusion Matrix  | 分析哪些意图最容易混淆                 |
| OOD Detection     | 评估未知、超范围意图的识别能力         |
| Slot Accuracy     | 业务参数提取准确率                     |
| Task Success Rate | 最终业务任务完成率                     |
| P95 Latency       | 意图识别的尾部延迟                     |
| Cost per Request  | 单次请求平均成本                       |



### LangGraph实现

 LangGraph 中实现意图识别，核心就是使用 **State + Router Node + Conditional Edges（条件边）**，将意图识别的结果转换为图中的动态执行路径。

| 组件              | 职责                                   | 类比传统后端    |
| ----------------- | -------------------------------------- | --------------- |
| State             | 保存用户输入、意图、执行结果等共享状态 | Request Context |
| Router Node       | 调用 LLM 识别意图，并更新 State        | 请求解析器      |
| Conditional Edges | 根据 State 中的意图决定下一个节点      | 动态路由表      |

- **Router Node 负责判断意图，Conditional Edges 负责根据判断结果选择执行路径**

```mermaid
flowchart TD
    START([START]) --> Router["Router Node<br/>LLM 意图识别"]
    Router --> Decision{"Conditional Edges<br/>读取 State.intent"}

    Decision -->|knowledge| RAG["RAG Node"]
    Decision -->|order| Order["Order Node"]
    Decision -->|chat| Chat["Chat Node"]
    Decision -->|unknown| Clarify["Clarify Node"]

    RAG --> END([END])
    Order --> END
    Chat --> END
    Clarify --> END

```



```py
import os
from typing import TypedDict, Literal
from pydantic import BaseModel
from langchain_openai import ChatOpenAI
from langgraph.graph import StateGraph, START, END

Intent = Literal[
    "knowledge",
    "order",
    "chat",
    "unknown"
]

# LangGraph 共享状态 (定义整个 Graph 的共享状态)
class AgentState(TypedDict, total=False):
    query: str
    intent: Intent
    answer: str

# LLM 结构化输出 (约束 LLM 意图识别的输出结构)
class IntentResult(BaseModel):
    intent: Intent

llm = ChatOpenAI(
    model=os.environ["LLM_MODEL"],
    temperature=0
)
# 约束 LLM 的输出结构 
intent_llm = llm.with_structured_output(
    IntentResult,
    method="json_schema"
)
=====================
ROUTER_PROMPT = """
你是一个智能客服意图分类器。
请根据用户输入，从以下意图中选择一个：
- knowledge：咨询产品知识、业务规则、使用说明
- order：查询订单、物流、配送状态
- chat：闲聊、问候、一般性对话
- unknown：意图不明确或超出系统能力范围
要求：
1. 只能选择预定义的意图。
2. 不要回答用户问题，只进行意图分类。
3. 无法判断时返回 unknown。
示例：
"你们的退货政策是什么？" -> knowledge
"我的快递到哪里了？" -> order
"你好，很高兴认识你" -> chat
"帮我处理一下" -> unknown
"""

def router_node(state: AgentState) -> dict:
    result = intent_llm.invoke([
        ("system", ROUTER_PROMPT),
        ("human", state["query"])
    ])
    return {
        "intent": result.intent
    }
    # 节点不需要返回完整的 State，只需要返回自己负责更新的字段
=============定义不同的业务节点==========
def rag_node(state: AgentState) -> dict:
    # 实际项目中调用 RAG 检索生成链路
    return {
        "answer": f"[RAG] 正在检索：{state['query']}"
    }


def order_node(state: AgentState) -> dict:
    # 实际项目中调用订单查询 API
    return {
        "answer": "[订单查询] 请提供您的订单号。"
    }


def chat_node(state: AgentState) -> dict:
    response = llm.invoke(state["query"])

    return {
        "answer": response.content
    }


def clarify_node(state: AgentState) -> dict:
    return {
        "answer": "请进一步描述您的具体需求。"
    }
=========# 定义条件路由函数（核心） ===========
def route_by_intent(state: AgentState) -> Intent:
    return state["intent"]
	# 条件路由函数只需要进行确定性的路径选择
=======# 构建 LangGraph 工作流 ===========
builder = StateGraph(AgentState)

# 1. 注册节点
builder.add_node("router", router_node)
builder.add_node("rag", rag_node)
builder.add_node("order", order_node)
builder.add_node("chat", chat_node)
builder.add_node("clarify", clarify_node)

# 2. 设置入口
builder.add_edge(START, "router")

# 3. 添加条件边
builder.add_conditional_edges(
    "router",		# 从哪个节点出发
    route_by_intent,	# 根据什么逻辑决定执行路径
    {
        "knowledge": "rag",
        "order": "order",
        "chat": "chat",
        "unknown": "clarify"
    }	# 路由表
)

# 4. 设置各个分支的结束节点
builder.add_edge("rag", END)
builder.add_edge("order", END)
builder.add_edge("chat", END)
builder.add_edge("clarify", END)

# 5. 编译工作流
graph = builder.compile()

print(graph.get_graph().draw_mermaid())
```

- 每个节点都可以理解为一个独立的业务处理器（Handler）。

  实际开发时，节点内部既可以是普通 Python 函数，也可以是 RAG Chain、Tool Calling Agent、子图（Subgraph）或者外部微服务调用









## 意图切换（Intent Switching）





## Tool/Func call

**Tool Calling（工具调用，也称 Function Calling）** 是连接 **LLM 的推理决策能力与传统软件系统的业务执行能力** 的桥梁。

















## Agent loop

**Agent Loop（智能体循环）**

LLM 是 Agent 的决策大脑， Agent Loop 就是驱动 Agent 持续决策、执行、获取反馈，直到完成任务的运行机制。

Agent Loop 是一种迭代式的任务执行机制：LLM 根据当前上下文决定下一步行动，应用程序执行行动，将执行结果反馈给 LLM，LLM 再根据新的上下文继续决策，直到任务完成或满足终止条件。

核心是一个 **Observation → Decision → Action → Feedback** 的闭环。

- **LLM 本身并不会持续运行，真正维持循环的是外部应用程序，也就是 Agent Runtime 中的控制逻辑**
- 每一轮通常都是一次新的模型调用

最基础的 Agent Loop 本质上就是一个 **while / for 循环 + LLM API + 工具执行器 + 状态管理 + 终止条件**。

```py
messages = [system_prompt, user_message]

while True:

    # 1. 调用 LLM，获取决策
    response = llm(messages)

    # 2. 保存模型响应
    messages.append(response)

    # 3. 判断是否结束
    if not response.tool_calls:
        return response.content

    # 4. 执行工具
    for tool_call in response.tool_calls:
        result = execute_tool(tool_call)

        # 5. 将执行结果加入上下文
        messages.append(result)

    # 6. 进入下一轮循环
```

| 组件          | 职责             | 对应传统后端概念       |
| ------------- | ---------------- | ---------------------- |
| LLM           | 决定下一步行动   | 动态决策引擎           |
| Agent Loop    | 驱动整个执行过程 | 控制循环、状态机       |
| Tools         | 提供实际执行能力 | API、Service           |
| Tool Executor | 校验并执行工具   | Dispatcher             |
| State         | 保存任务执行状态 | Session、状态对象      |
| Termination   | 控制何时停止     | 退出条件、任务调度约束 |

```mermaid
flowchart TD
    Start([用户任务]) --> A

    subgraph Runtime["Agent Runtime / Harness"]
        direction TB

        A["Budget & Termination<br/>轮数 / Token / 时间预算"]
        B{"是否允许继续执行？"}
        C["Context Manager<br/>上下文构建 / 裁剪 / 压缩"]
        D["LLM Decision<br/>模型决策 / 工具选择"]
        E{"是否调用工具？"}
        F["Guardrails & Validation<br/>参数校验 / 权限控制 / 人工审批"]
        G["Tool Executor<br/>并行执行 / 超时 / 重试 / 幂等"]
        H["State & Checkpoint<br/>结果反馈 / 状态持久化"]
        I["Result Verification<br/>任务完成验证"]
        J{"任务是否完成？"}

        A --> B
        B -->|是| C
        C --> D
        D --> E
        E -->|是| F
        F --> G
        G --> H
        H -->|进入下一轮 Loop| A
        E -->|否| I
        I --> J
        J -->|否，反馈失败原因| H

        K["Observability<br/>Tracing / Logging / Evaluation"]

        C -.- K
        D -.- K
        F -.- K
        G -.- K
        H -.- K
    end

    B -->|否| Fail([终止 / 返回部分结果或失败])
    J -->|是| End([返回最终结果])

    classDef control fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef llm fill:#e0e7ff,stroke:#6366f1,color:#3730a3
    classDef execution fill:#ccfbf1,stroke:#0d9488,color:#115e59
    classDef state fill:#f1f5f9,stroke:#64748b,color:#334155
    classDef success fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef failure fill:#fee2e2,stroke:#dc2626,color:#991b1b
    classDef observe fill:#f0fdfa,stroke:#0d9488,stroke-dasharray:5 5,color:#115e59

    class A,B,E,F,J control
    class D llm
    class G execution
    class C,H,I state
    class End success
    class Fail failure
    class K observe
```

使用 Python + OpenAI SDK 的 Chat Completions 接口实现一个最小 Agent：

```py
import json
from openai import OpenAI

client = OpenAI()


def get_weather(city: str) -> dict:
    # 模拟工具，实际项目中可以调用天气 API
    weather_data = {
        "北京": {"weather": "晴", "temperature": 12},
        "上海": {"weather": "小雨", "temperature": 15},
    }

    return weather_data.get(
        city, {"error": "未找到该城市"}
    )


# 工具注册表
'''
工具注册表相当于后端中的函数路由表，通过工具名称找到对应的函数
'''
TOOL_MAP = {
    "get_weather": get_weather
}
# 定义 Tool Schema
'''
告诉 LLM： 有哪些工具、每个工具的用途是什么，以及调用工具需要哪些参数
'''
tools = [
    {
        "type": "function",
        "function": {
            "name": "get_weather",
            "description": "查询指定城市的天气",
            "parameters": {
                "type": "object",
                "properties": {
                    "city": {
                        "type": "string",
                        "description": "城市名称"
                    }
                },
                "required": ["city"],
                "additionalProperties": False
            }
        }
    }
]

def run_agent(user_input: str, max_steps: int = 10):

    messages = [
        {
            "role": "system",
            "content": "你是一个助手，可以使用工具完成用户任务。"
        },
        {
            "role": "user",
            "content": user_input
        }
    ]

    for step in range(max_steps):

        # 1. LLM 决策
        response = client.chat.completions.create(
            model="gpt-4.1-mini",
            messages=messages,
            tools=tools,
            tool_choice="auto"
        )

        message = response.choices[0].message

        # 2. 保存模型响应
        messages.append(message.model_dump(exclude_none=True))

        # 3. 没有工具调用，结束循环
        if not message.tool_calls:
            return message.content

        # 4. 执行模型请求的工具
        for tool_call in message.tool_calls:

            name = tool_call.function.name

            try:
                args = json.loads(
                    tool_call.function.arguments
                )

                if name not in TOOL_MAP:
                    raise ValueError("未知工具")

                result = TOOL_MAP[name](**args)

            except Exception:
                result = {
                    "error": "工具执行失败"
                }

            # 5. 将工具结果反馈给模型
            messages.append({
                "role": "tool",
                "tool_call_id": tool_call.id,
                "content": json.dumps(
                    result, ensure_ascii=False
                )
            })

        # 6. 自动进入下一轮

    return "达到最大执行轮数，任务未完成。"

if __name__ == "__main__":
    result = run_agent(
        "查询北京和上海的天气，"
        "推荐一个适合户外运动的城市"
    )

    print(result)
```

Agent Loop 执行过程中，messages 并不是简单的用户和助手聊天记录，而是包含了整个任务的执行轨迹。

- 模型并不是天然记得之前执行过什么，而是通过应用程序提供的历史消息或服务端维护的会话状态获得这些信息
- Agent Loop 与 **Context Engineering、Memory、State Management** 密切相关



| 概念             | 定位                             |
| ---------------- | -------------------------------- |
| Agent Loop       | 驱动 Agent 持续执行的运行机制    |
| ReAct            | 推理与行动交替的决策范式         |
| Tool Calling     | 模型发出结构化工具调用请求的机制 |
| Plan-and-Execute | 先规划再执行的 Agent 模式        |
| Reflection       | 根据反馈反思和修正的策略         |

- **Agent Loop 是运行机制，ReAct 是可以运行在这个机制之上的一种决策范式**



**LangGraph 实现 Agent Loop**：

> LangGraph 本质上是把手写循环中的执行控制逻辑转换成了图结构

- LangGraph 并没有改变 Agent Loop 的核心原理，而是提供了更加标准化的状态管理、节点调度、条件路由，以及扩展持久化和人工审批的能力

```py
from langgraph.graph import (
    StateGraph, MessagesState, START
)
from langgraph.prebuilt import (
    ToolNode, tools_condition
)


def get_weather(city: str) -> str:
    """查询指定城市的天气（模拟数据）。"""
    return {
        "北京": "晴，12°C",
        "上海": "小雨，15°C"
    }.get(city, "未知")


tools = [get_weather]

llm = ChatOpenAI(
    model="gpt-4.1-mini"
).bind_tools(tools)


def agent_node(state: MessagesState):
    response = llm.invoke(state["messages"])
    return {"messages": [response]}


builder = StateGraph(MessagesState)

builder.add_node("agent", agent_node)
builder.add_node("tools", ToolNode(tools))

builder.add_edge(START, "agent")

# 有工具调用 -> tools
# 没有工具调用 -> END
builder.add_conditional_edges(
    "agent", tools_condition
)

# 工具执行完毕后，回到 Agent
builder.add_edge("tools", "agent")

graph = builder.compile()

result = graph.invoke(
    {
        "messages": [
            ("user", "查询北京和上海的天气")
        ]
    },
    config={"recursion_limit": 20}
)

print(result["messages"][-1].content)
```



**生产级 Agent Loop 设计**：

不会直接使用一个无限制的 `while True` 来运行 Agent。

因为 LLM 的决策具有不确定性，可能出现：

- 重复调用相同工具，陷入死循环。
- 工具执行失败，模型不断重试。
- 上下文越来越长，Token 成本不断上涨。
- 任务尚未完成，模型却提前结束。
- 服务重启后，任务执行进度丢失。
- 重复执行具有副作用的工具，例如发送邮件、创建订单。

因此，需要在基础 Agent Loop 之外增加工程控制机制（Harness）。





**核心工程优化**

| 机制                | 解决的问题          | 优先级 |
| ------------------- | ------------------- | ------ |
| Max Steps           | 防止无限循环        | P0     |
| Timeout             | 防止任务长时间阻塞  | P0     |
| Tool Validation     | 防止非法工具及参数  | P0     |
| Error Handling      | 工具异常与失败恢复  | P0     |
| Token Budget        | 控制上下文与成本    | P1     |
| Checkpoint          | 断点恢复            | P1     |
| Tracing             | 定位 Agent 执行问题 | P1     |
| Parallel Execution  | 降低工具调用延迟    | P1     |
| Human-in-the-loop   | 高风险操作人工审批  | P1     |
| Result Verification | 防止任务提前结束    | P1     |
| Durable Execution   | 长程任务可靠执行    | P1     |



**防止 Agent 陷入死循环**：

不能只依赖 Prompt 告诉模型不要重复调用工具，而应该通过程序进行确定性约束。

- 重复调用检测可以根据工具名称、标准化参数、执行结果和当前状态进行判断。
- 轮询、分页查询等业务可能需要合法的重复操作

```py
while not task_finished:

    if steps >= max_steps:
        break

    if used_tokens >= token_budget:
        break

    if elapsed_time >= timeout:
        break

    if repeated_action_detected:
        # 重新规划、停止或请求人工介入
        break

    # 执行下一轮 Agent Loop
```

**判断任务是否真正完成**：

基础 Agent 通常通过 `not message.tool_calls` 判断是否结束。

但是，**模型不再调用工具，不代表任务已经成功完成。**

- 增加独立的任务完成验证器
- 验证方式包括业务规则校验、数据库状态检查、结构化输出校验、测试用例、LLM-as-a-Judge 等

```mermaid
flowchart TD
    A[Agent Loop] --> B[模型给出最终回答]
    B --> C[Result Verifier]
    C --> D{是否满足任务目标}
    D -->|是| E[返回结果]
    D -->|否且预算充足| F[反馈未完成原因]
    F --> A
    D -->|否且预算耗尽| G[返回失败或部分结果]
```















## ReAct

ReAct（Reasoning + Acting）是一种将推理与行动交替结合的 Agent 执行范式，经典形式为：

```
Thought     → 分析当前情况
Action      → 执行行动
Observation → 获取行动结果

Thought     → 根据结果继续分析
Action      → 执行下一步行动
Observation → 获取新的结果

Final Answer
```







## Agent Runtime

- **Agent Harness**:工具环境、安全约束、上下文工程、反馈验证、评估体系
  - **Agent Runtime**:执行调度、状态管理、持久化、工具执行、生命周期
    - **Agent Loop**:决策 → 行动 → 反馈 → 再决策
      - **LLM**：推理与决策

> 企业自研 Agent Runtime，并不是重新发明 Agent Loop，而是围绕这个基础循环解决更加复杂的工程问题，例如**动态工具加载、上下文隔离、异步任务调度**、**长程任务恢复**、**多 Agent 协作**、**安全沙箱**和**可观测性**。









## Context







## LangChain







## LangGraph











## 手写对比



| AI Agent 开发             | 传统后端开发类比                                           |
| ------------------------- | ---------------------------------------------------------- |
| 使用 LangChain 开发 Agent | 使用 Spring Boot 开发业务                                  |
| 使用 LangGraph 编排 Agent | 使用状态机、工作流引擎编排业务                             |
| 手写 Agent Loop           | 自己实现核心请求处理与调度逻辑                             |
| 自研 Agent Runtime        | 开发内部框架、任务调度引擎、中间件                         |
| 开发 Agent Harness        | 构建包含运行时、工具环境、安全约束和反馈机制的完整执行系统 |



| 对比维度     | 手写 Agent             | LangChain        | LangGraph         |
| ------------ | ---------------------- | ---------------- | ----------------- |
| 抽象层级     | 低                     | 高               | 中低              |
| Agent Loop   | 自己实现               | 框架封装         | 自定义图结构      |
| 工具执行     | 自己实现               | 自动处理         | ToolNode 或自定义 |
| 状态管理     | 自己设计               | 高层抽象         | 显式 State        |
| 持久化恢复   | 自己实现               | 可接入持久化     | Checkpointer      |
| 控制流       | 完全自主               | 高层封装为主     | 高度可定制        |
| 开发效率     | 较低                   | 高               | 中高              |
| 调试难度     | 代码透明，但需自建工具 | 需要理解框架抽象 | 执行路径较清晰    |
| 原理学习价值 | 很高                   | 中等             | 很高              |
| 生产工程能力 | 取决于自身实现         | 取决于扩展设计   | 取决于扩展设计    |












## Pydantic

Agent 需要将自然语言转换为程序能够理解的结构化数据，再调用对应的工具。

主要解决以下问题：

| 问题                       | Pydantic 的作用        |
| -------------------------- | ---------------------- |
| LLM 输出格式不稳定         | **定义结构化数据模型** |
| 工具参数类型错误           | 数据**类型验证**       |
| 必填参数缺失               | 检查字段完整性         |
| 参数超出合理范围           | 设置字段约束           |
| LLM 不知道工具需要什么参数 | 生成 JSON Schema       |
| Agent 状态复杂             | 统一数据结构           |

`BaseModel` 是 Pydantic 提供的核心基类。

当我们继承它时，就可以获得数据验证、类型转换、序列化、JSON Schema 生成等能力。

> **声明式编程（Declarative Programming）** ：只需要声明数据应该是什么样子，Pydantic 就会负责处理大部分验证工作

```py
from pydantic import BaseModel
class AgentConfig(BaseModel):  # Pydantic 提供的模型基类

    name: str   # 定义字段及其数据类型  [必填字段（Required Field）- 没有默认值]

    model: str = "gpt-4o"  # 默认字段（Default Field） [没有提供这个参数，就使用默认值]
    temperature: float = 0.7
    max_steps: int = 10
    verbose: bool = False
    
config = AgentConfig(name="Research Agent")
print(config)
```

- Pydantic 默认会尝试将某些输入转换成目标类型

- **严格模式（Strict Mode）**：如果不希望 Pydantic 自动转换数据类型，可以启用严格模式。

  ```PY
  from pydantic import BaseModel, ConfigDict
  
  class ToolArgs(BaseModel):
      model_config = ConfigDict(strict=True)
      max_results: int
      
  ToolArgs(max_results="10")  # 报错  抛出 ValidationError   
  ```

  > 普通文本处理可以使用宽松模式，而对权限、资金、关键工具参数等敏感数据使用更严格的验证规则

```py
from pydantic import BaseModel, Field

class SearchTool(BaseModel):
    query: str = Field(min_length=1) # Field 为字段增加验证规则及描述信息
    max_results: int = Field(default=5, ge=1, le=100)
```

这些约束可以防止 Agent 收到不合理的配置，例如负数超时时间、过多的迭代次数等：

| 参数              | 含义                                                    |
| ----------------- | ------------------------------------------------------- |
| `default`         | 默认值  （定义类时计算一次）                            |
| `gt`              | 大于                                                    |
| `ge`              | 大于或等于                                              |
| `lt`              | 小于                                                    |
| `le`              | 小于或等于                                              |
| `min_length`      | 最小长度 （可以限制字符串，还可以限制列表中的元素数量） |
| `max_length`      | 最大长度                                                |
| `description`     | 字段描述                                                |
| `strict`          | 严格类型验证                                            |
| `default_factory` | 默认值生成函数  （创建实例时调用函数）                  |

```py
class SearchTool(BaseModel):
    query: str = Field(
        description="需要搜索的关键词",
        min_length=1
    )

    max_results: int = Field(
        default=5,
        ge=1,
        le=100,
        description="需要返回的搜索结果数量"
    )
    
    task_id: str = Field(
        pattern=r"^TASK-[0-9]{4}$"
    )
    
from typing import Annotated
from pydantic import BaseModel, Field

Step = Annotated[
    str,
    Field(min_length=1, max_length=200)
]  # 希望每个字符串也不能为空

class AgentPlan(BaseModel):

    steps: list[Step] = Field(
        min_length=1,
        max_length=5
    )
    
class AgentTask(BaseModel):

    task_id: str = Field(
        default_factory=lambda: str(uuid4())
    )

    created_at: datetime = Field(
        default_factory=lambda: datetime.now(timezone.utc)
    )

    query: str    
```

| 正则表达式 | 含义       |
| ---------- | ---------- |
| `^`        | 字符串开始 |
| `TASK-`    | 固定前缀   |
| `[0-9]`    | 数字       |
| `{4}`      | 重复四次   |
| `$`        | 字符串结束 |



**五个核心方法**

| 方法                    | 作用                 |
| ----------------------- | -------------------- |
| `model_validate()`      | 字典等输入 → 模型    |
| `model_validate_json()` | JSON 字符串 → 模型   |
| `model_dump()`          | 模型 → 字典          |
| `model_dump_json()`     | 模型 → JSON 字符串   |
| `model_json_schema()`   | 模型类 → JSON Schema |

```python
llm_output = '''
{
    "query": "What is AI Agent?",
    "max_results": 10
}
'''

# 验证 LLM 返回的数据
result = SearchTool.model_validate_json(llm_output)

# 转换成 Python 字典
print(result.model_dump())

# 生成工具的 JSON Schema
print(SearchTool.model_json_schema())
```

| 参数                  | 作用                   |
| --------------------- | ---------------------- |
| `alias`               | 验证和序列化使用的别名 |
| `validation_alias`    | 仅输入验证使用的别名   |
| `serialization_alias` | 仅输出序列化使用的别名 |

```py
from pydantic import BaseModel, Field

class SearchArgs(BaseModel):

    query: str

    max_results: int = Field(
        default=5,
        alias="maxResults"
    )
```



| 配置             | 额外字段处理方式 |
| ---------------- | ---------------- |
| `extra="ignore"` | 忽略（默认）     |
| `extra="forbid"` | 抛出异常         |
| `extra="allow"`  | 保留额外字段     |

在定义 Agent 工具参数时，通常建议使用 `extra="forbid"`，避免 LLM 生成未定义的参数而没有被发现。

- Pydantic 默认在模型创建时进行验证，普通属性赋值默认不会触发重新验证

**ConfigDict 常用配置**

| 配置                        | 作用                 | 重要程度 |
| --------------------------- | -------------------- | -------- |
| `strict=True`               | 严格类型验证         | 高       |
| `extra="forbid"`            | 禁止额外字段         | 高       |
| `validate_assignment=True`  | 属性赋值时验证       | 高       |
| `validate_default=True`     | 验证默认值           | 高       |
| `frozen=True`               | 禁止普通属性重新赋值 | 中       |
| `str_strip_whitespace=True` | 去除字符串首尾空白   | 中       |



```py
from typing import Annotated, Literal
from pydantic import BaseModel, Field

class SearchAction(BaseModel):

    action: Literal["search"]
    query: str


class WeatherAction(BaseModel):

    action: Literal["weather"]
    city: str


class FinishAction(BaseModel):

    action: Literal["finish"]
    answer: str

# Pydantic 会根据 action 字段选择正确的模型    
Action = Annotated[
    SearchAction | WeatherAction | FinishAction,
    Field(discriminator="action")
]

class AgentDecision(BaseModel):
    decision: Action    
#    
result = AgentDecision.model_validate({
    "decision": {
        "action": "weather",
        "city": "Paris"
    }
})

print(type(result.decision))
# WeatherAction    
```

**JSON Schema：连接 Pydantic 与 LLM**

```json
// JSON 实际数据
{
  "city": "Paris",
  "days": 3
}
// JSON Schema 描述数据的规则
{
  "city": string,
  "days": integer
}
```

- JSON 是数据本身，JSON Schema 是对数据结构、类型和约束的描述

**Pydantic 自动生成 JSON Schema**：



```py
from pydantic import BaseModel, Field, ConfigDict

class CalculatorArgs(BaseModel):
	# 定义工具参数
    model_config = ConfigDict(extra="forbid")

    a: float = Field(
        description="第一个数字"
    )

    b: float = Field(
        description="第二个数字"
    )
```

```python
from pydantic import BaseModel, ValidationError

class SearchArgs(BaseModel):
    query: str
    limit: int = 5


def search(query: str, limit: int) -> list[str]:
    return [
        f"{query} - Result {i + 1}"
        for i in range(limit)
    ]


TOOLS = {
    "add": {
        "function": add,
        "schema": CalculatorArgs
    },
    "search": {
        "function": search,
        "schema": SearchArgs
    }
}

def execute_tool(name: str, arguments: str):

    if name not in TOOLS:
        return {"error": "未知工具"}

    tool = TOOLS[name]

    try:
        args = tool["schema"].model_validate_json(
            arguments
        )

    except ValidationError as e:
        return {
            "error": "参数验证失败",
            "details": [
                {
                    "field": error["loc"],
                    "message": error["msg"]
                }
                for error in e.errors()
            ]
        }

    result = tool["function"](
        **args.model_dump()
    )

    return {"result": result}
```

**Structured Output：LLM 结构化输出**

```py
from openai import OpenAI
from pydantic import BaseModel, Field

client = OpenAI()

class ArticleAnalysis(BaseModel):
    title: str
    summary: str
    keywords: list[str]
    relevance: float = Field(ge=0, le=1)
    is_useful: bool


response = client.responses.parse(
    model="gpt-4o-mini",
    input=[
        {
            "role": "system",
            "content": "你是一个文章分析助手"
        },
        {
            "role": "user",
            "content": "Pydantic 是一个 Python 数据验证库，"
                       "常用于 AI Agent 工具参数验证。"
        }
    ],

    text_format=ArticleAnalysis # 根据 Pydantic 模型构造结构化输出所需的 Schema，并解析返回结果
)

result = response.output_parsed
```

| 场景               | 使用方式          |
| ------------------ | ----------------- |
| 查询天气           | Tool Calling      |
| 查询数据库         | Tool Calling      |
| 发送邮件           | Tool Calling      |
| 提取文章关键词     | Structured Output |
| 简历信息提取       | Structured Output |
| 生成任务计划       | Structured Output |
| 生成结构化研究报告 | Structured Output |

```python
# Mini-AI-Agent
from typing import Annotated, Literal
from pydantic import (
    BaseModel,
    Field,
    ConfigDict,
    ValidationError
)
# ==================================
# 1. 定义基础模型和可复用类型
# ==================================
class StrictModel(BaseModel):
    model_config = ConfigDict(
        extra="forbid",
        str_strip_whitespace=True
    )

NonEmptyStr = Annotated[
    str,
    Field(min_length=1)
]
# ==================================
# 2. 定义 Agent 可以执行的操作
# ==================================
class SearchAction(StrictModel):
	# 参数
    action: Literal["search"]
    query: NonEmptyStr
    limit: int = Field(
        default=3,
        ge=1,
        le=10
    )

class CalculatorAction(StrictModel):
    action: Literal["calculator"]

    a: float
    b: float

    operation: Literal[
        "add",
        "subtract",
        "multiply",
        "divide"
    ]

class FinishAction(StrictModel):
    action: Literal["finish"]
    answer: NonEmptyStr
# ==================================
# 3. 判别联合：根据 action 选择模型
# ==================================
Action = Annotated[
    SearchAction
    | CalculatorAction
    | FinishAction,

    Field(discriminator="action")
]

class Decision(StrictModel):
    action: Action

# ==================================
# 4. 定义 Agent 状态
# ==================================
class AgentState(StrictModel):

    query: NonEmptyStr

    status: Literal[
        "pending",
        "running",
        "success",
        "failed"
    ] = "pending"

    steps: int = 0

    max_steps: int = Field(
        default=5,
        ge=1,
        le=20
    )

    observations: list[str] = Field(
        default_factory=list
    )

    final_answer: str | None = None
    error: str | None = None
# ==================================
# 5. 定义工具
# ==================================
def search(
    query: str,
    limit: int
) -> list[str]:

    return [
        f"{query} - Result {i + 1}"
        for i in range(limit)
    ]

def calculate(
    a: float,
    b: float,
    operation: str
) -> float:
    if operation == "add":
        return a + b
    if operation == "subtract":
        return a - b
    if operation == "multiply":
        return a * b
    if operation == "divide":
        if b == 0:
            raise ValueError("除数不能为0")
        return a / b

    raise ValueError("未知运算")
# ==================================
# 6. 模拟 LLM 决策
# ==================================
def mock_llm(state: AgentState) -> dict:
    if not state.observations:
        return {
            "action": {
                "action": "calculator",
                "a": 10,
                "b": 20,
                "operation": "add"
            }
        }
        
    return {
        "action": {
            "action": "finish",
            "answer": (
                f"计算完成，结果为："
                f"{state.observations[-1]}"
            )
        }
    }
# ==================================
# 7. Agent 执行循环
# ==================================
def run_agent(query: str) -> AgentState:
    state = AgentState(query=query)
    state.status = "running"

    while state.steps < state.max_steps:

        state.steps += 1
        # 获取 LLM 决策
        raw_output = mock_llm(state)
        '''
         "action": {
                "action": "calculator",
                "a": 10,
                "b": 20,
                "operation": "add"
            } '''

        try:
            # 验证 LLM 输出
            decision = Decision.model_validate(
                raw_output
            )
            action = decision.action
            # 根据模型类型执行路由
            if isinstance(action, SearchAction):
                result = search(
                    query=action.query,
                    limit=action.limit
                )
                state.observations.append(
                    str(result)
                )
            elif isinstance(
                action,
                CalculatorAction
            ):
                # 执行
                result = calculate(
                    a=action.a,
                    b=action.b,
                    operation=action.operation
                )
                state.observations.append(
                    str(result)
                )
            elif isinstance(action, FinishAction):
                state.final_answer = action.answer
                state.status = "success"
                return state

        except ValidationError as e:
            state.observations.append(
                f"参数验证失败：{e}"
            )

        except ValueError as e:
            state.observations.append(
                f"工具执行失败：{e}"
            )

    state.status = "failed"
    state.error = "超过最大执行次数"
    return state
# ==================================
# 8. 运行 Agent
# ==================================
result = run_agent("计算10加20")
print(
    result.model_dump_json(indent=2)
)
###
{
  "query": "计算10加20",
  "status": "success",
  "steps": 2,
  "max_steps": 5,
  "observations": [
    "30.0"
  ],
  "final_answer": "计算完成，结果为：30.0",
  "error": null
}
```



| Pydantic V1（旧）        | Pydantic V2（新）                |
| ------------------------ | -------------------------------- |
| `.dict()`                | `.model_dump()`                  |
| `.json()`                | `.model_dump_json()`             |
| `.parse_obj()`           | `.model_validate()`              |
| `.parse_raw()` 解析 JSON | `.model_validate_json()`         |
| `.schema()`              | `.model_json_schema()`           |
| `.copy()`                | `.model_copy()`                  |
| `@validator`             | `@field_validator`               |
| `@root_validator`        | `@model_validator`               |
| `class Config`           | `model_config = ConfigDict(...)` |
| `regex=`                 | `pattern=`                       |
| `__fields__`             | `model_fields`                   |
| `pydantic.BaseSettings`  | `pydantic_settings.BaseSettings` |

**Pydantic 核心 API 速查表**

| API                        | 作用              |
| -------------------------- | ----------------- |
| `BaseModel`                | 定义数据模型      |
| `Field()`                  | 字段约束和描述    |
| `ConfigDict()`             | 模型行为配置      |
| `model_validate()`         | Python 数据转模型 |
| `model_validate_json()`    | JSON 转模型       |
| `model_dump()`             | 模型转字典        |
| `model_dump_json()`        | 模型转 JSON       |
| `model_json_schema()`      | 生成 JSON Schema  |
| `model_copy()`             | 复制模型          |
| `model_fields`             | 查看模型字段定义  |
| `field_validator`          | 自定义字段验证    |
| `model_validator`          | 跨字段验证        |
| `ValidationError`          | 捕获验证错误      |
| `Annotated`                | 复用类型约束      |
| `Literal`                  | 限制具体取值      |
| `Enum`                     | 枚举与状态分类    |
| `TypeAdapter`              | 独立类型验证      |
| `SecretStr`                | 遮蔽敏感字符串    |
| `BaseSettings`             | 环境变量配置管理  |
| `default_factory`          | 动态生成默认值    |
| `Field(discriminator=...)` | 判别联合          |



## MCP

Model Context Protocol  (Anthropic 发起)：







## ACP

Agent Client Protocol（智能体客户端协议）：一种开放的通信标准，专门用来规范代码编辑器/编排台（Client，如 Zed、Orca、T3、JetBrains 等）**与**编程智能体（Agent，如 Claude Code、Codex、Gemini CLI、OpenCode 等）之间的标准化连接与交互。

只要编辑器实现了 ACP 客户端接口，Agent 实现了 ACP 服务端接口，**任何支持 ACP 的编排工具或 IDE 都可以即插即用地接入任何支持 ACP 的 Coding Agent**，无需重复开发适配层。



ACP 底层通常基于 **JSON-RPC**（通过本地进程的标准输入输出 `stdio` 或网络传输进行通信），它为客户端和 Agent 之间定义了一套标准化的生命周期与交互语言：

- **会话与上下文管理（Session & Context）**：客户端如何向 Agent 初始化工作区、传递打开的文件、选中的代码块、图片或附件。
- **流式思考与工具调用展示（Streaming & Tool Calls）**：Agent 在执行任务时，如何实时向界面回传推理过程（Thinking）、文件读写请求、终端命令执行状态，而不需要客户端去解析终端里的 ANSI 乱码字符。
- **人类审批与权限控制（Permissions & HITL）**：当 Agent 想要修改敏感文件或执行高危终端命令时，通过标准协议弹出审批请求，允许用户点击“允许 / 拒绝”。
- **代码差异与应用（Diffs & Edits）**：Agent 生成代码修改后，以结构化的 Diff 格式回传给编辑器进行高亮预览和一键采纳，而不是在黑框终端里打印纯文本。



## A2A

Agent-to-Agent Protocol  (Google 等发起)：让不同系统、不同框架下的多个智能体能够互相发现、委派任务并协作（智能体之间的“社交与分工协议”）。



| **协议名称** | **全称**                                  | **连接对象**                       | **核心解决的问题（类比）**                                   |
| ------------ | ----------------------------------------- | ---------------------------------- | ------------------------------------------------------------ |
| **MCP**      | Model Context Protocol (Anthropic 发起)   | **Agent ↔ 工具 / 数据源**          | 让 AI 能连接数据库、GitHub、浏览器、本地文件等外部工具（给 Agent 装上“手和眼”）。 |
| **ACP**      | Agent Client Protocol (由 Zed 等社区推动) | **编辑器 / 编排台 ↔ Coding Agent** | 让 IDE、T3、Orca 这类前端界面能统一加载、控制并展示不同厂商的 Coding Agent（统一“驾驶舱与引擎”的接口）。 |
| **A2A**      | Agent-to-Agent Protocol (Google 等发起)   | **Agent ↔ Agent**                  | 让不同系统、不同框架下的多个智能体能够互相发现、委派任务并协作（智能体之间的“社交与分工协议”）。 |





## Agent编排工具

T3 code, Orca 和 Paseo 是  **AI 编程智能体编排工具（Agent Orchestration / Agent Development Environment, ADE）**

心作用不是取代你现有的 AI 编程工具（如 Claude Code、OpenAI Codex、Gemini CLI、OpenCode、Cursor CLI 等），而是作为它们的**统一管理控制台**。

通过利用 Git Worktree（工作树）隔离代码环境，它们可以让你在一台或多台机器上同时并行运行多个编程 Agent，避免代码冲突，并支持通过手机端远程监控、审批或接管任务。 

- T3 (T3 Code) — “对话流优先”的多模型协作中心：
  - 可以在同一个对话线程（Thread）中途切换不同的底层模型，或者让一个 Agent（例如 Claude）把执行任务直接移交给另一个 Agent（例如 Codex）。
  - 跨机器联动：支持将多台电脑的 T3 环境配对连接，可以直接在本地线程中向远程机器委派子任务（Subagent）
  - 工作流集成：内置一键创建 Pull Request（PR）等功能，整体上手门槛较低，适合习惯以对话方式指挥多个 AI 接力干活
- Orca — “全功能桌面工作台”型 ADE：
  - IDE 级的完整集成：每个任务都有独立的 Git Worktree、内置代码编辑器、Diff 差异对比器、终端，甚至内置了带 Design Mode 的浏览器预览标签页
  - 协调者机制（Coordinator）与自动化：内置主控 Agent 负责拆解任务并分发给多个 Worker Agent，只有在需要人类做关键决策时才会向你的手机发送通知。此外还支持定时任务以及对接 Slack、Linear 和 GitHub 的自动化机器人（Bots）
- Paseo — “隐私至上、原生全平台”的轻量编排器：偏重聊天与任务流
  - 极致的隐私与独立性：零遥测（No telemetry）、不强制注册账号。远程连接支持端到端加密中继（E2EE Relay），也可以直接走 Tailscale 或局域网直连
  - 高度可扩展的插件与技能体系
  - 对话与多端同步优先（原生移动端体验极佳）



## Coding Agent

**Coding Agent（AI 编程智能体）** 是指能够自主理解复杂的软件开发需求，并**端到端执行多步骤编程任务**的 AI 系统。

具备自主规划（Planning）、调用工具（Tool Use）、读写多个文件、执行终端命令（Terminal）、运行测试并根据报错自我修复（Self-debugging）的能力。

按使用形态主要分为**命令行终端（CLI）工具**、**AI 原生 IDE / 编辑器插件**以及**云端全自动/异步 Agent**三大类：

CLI：

- **Claude Code (Anthropic)**：目前行业标杆级的终端 Coding Agent。代码理解、跨文件重构和自主排错能力极强，支持 MCP（Model Context Protocol）扩展外部工具。

- **OpenAI Codex CLI**：OpenAI 推出的开源本地终端 Agent，可直接在本地环境中读写代码、运行命令并结合推理模型解决复杂问题。

- **Gemini CLI (Google)**：Google 推出的开源终端 Agent，依托 Gemini 系列的超长上下文窗口（百万级 Token）和免费/高额度调用优势，非常适合一次性吃透整个大型仓库。

- **OpenCode / Aider**：社区极具代表性的开源终端 Agent。支持自由接入几乎所有大模型 API，Aider 在 Git 自动化提交和代码 Diff 精确度上口碑极佳，OpenCode 则凭借现代化的 TUI（终端界面）和高度可扩展性成为开源热门。

- Qwen Code (阿里通义)：基于开源生态并针对 Qwen-Coder 系列模型深度优化的终端 Coding Agent，在代码生成和本地工程理解上表现出色。

  Kimi CLI / GLM 生态工具：月之暗面（Kimi）和智谱（GLM）等头部厂商均在推动自家代码模型与命令行 Agent（如通过 Anthropic/OpenAI 兼容协议接入 Claude Code 或自研 CLI）的深度整合。



- Grok / Cursor：目前最流行的 AI 原生代码编辑器（基于 VS Code）。其核心的 Composer / Agent 模式 可以自动检索整个代码库、同时创建或修改几十个文件，并在后台自动运行终端命令验证结果。

- Trae (字节跳动)：字节推出的免费 AI 原生 IDE（对标 Cursor），内置 Builder 模式（即 Coding Agent），支持从零到一通过自然语言对话构建完整项目，深度集成了国内主流模型（如豆包、DeepSeek 等）以及海外模型。

  通义灵码 (阿里云)：国内装机量最大的智能编程助手之一，目前已升级支持 AI 程序员（Agent 模式），支持多文件协同修改、工程级代码理解以及自主执行终端命令排查错误。

- Windsurf (Codeium)：Cursor 的主要竞争对手，主打名为 Cascade 的 Agent 引擎，能够深度感知开发者的实时操作流（编辑、终端输出、剪贴板等）并主动推进下一步开发。

- GitHub Copilot (Agent Mode & Workspace)：微软/GitHub 推出的官方体系，目前不仅支持 IDE 内的 Agent 模式，还能直接在 GitHub 网页端指派 Issue 给 Copilot Agent，由它在后台自动写代码并提交 Pull Request（PR）。

- Cline / Roo Code：VS Code 上最火的开源 Agent 插件，支持自定义接入各类模型，提供极高的自主权（可自动操作浏览器进行前端测试、执行终端命令等）。

云端异步 / 全自动软件：

- Devin (Cognition AI)：全球首个引发轰动的“AI 软件工程师”。拥有独立的云端沙盒环境（内置浏览器、终端和编辑器），支持通过 Slack 或网页下达任务，能够独立完成从调研、写代码、部署到修 Bug 的全流程。

- Jules (Google)：Google 推出的云端异步 Coding Agent，直接集成于 GitHub 仓库，可在后台静默完成依赖升级、Bug 修复和编写测试等任务并生成 PR。

- Factory / Sweep：专注于企业级研发工作流，直接对接 Jira、Linear、GitHub，自动将工单转化为可合并的代码 PR











## Harness 工具





## super agent

**Super Agent 是一种具备通用任务处理、多工具调用、自主规划、长程任务执行、记忆管理和动态能力扩展等能力的高级 AI Agent 系统。**

| 类型        | 核心能力                       | 示例             |
| ----------- | ------------------------------ | ---------------- |
| Chatbot     | 对话、文本生成                 | 回答技术问题     |
| RAG 应用    | 检索知识并回答                 | 企业知识库助手   |
| Workflow    | 按预定义流程执行任务           | 自动审核报销单   |
| AI Agent    | 自主决策、选择工具、执行任务   | 智能客服 Agent   |
| Multi-Agent | 多个 Agent 分工协作            | 多智能体研究系统 |
| Super Agent | 跨领域、长程执行、动态扩展能力 | 通用数字工作助手 |



核心组件及其职责：

| 组件                | 职责                         |
| ------------------- | ---------------------------- |
| Planner             | 任务分解、规划与重规划       |
| Agent Loop          | 持续决策、执行、获取反馈     |
| Tool Registry       | 工具注册、发现、动态选择     |
| Skills              | 封装领域知识和任务执行规范   |
| Sub-Agent           | 专项任务执行、上下文隔离     |
| Context Engineering | 管理模型每次调用的上下文     |
| Memory              | 跨任务、跨会话的信息复用     |
| Runtime             | 调度、状态持久化、异常恢复   |
| Sandbox             | 提供安全的代码和工具执行环境 |
| Evaluator           | 验证任务结果是否满足目标     |

> Super Agent 可以自主完成以下任务：
> 1. 任务规划（Planning）
>    将目标拆分为岗位搜索、数据分析、简历分析、报告生成。
> 2. 能力发现（Discovery）
>    查找可用的搜索工具、文件解析工具、数据分析 Skills。
> 3. 任务执行（Execution）
>     Research Agent：搜索招聘 JD
>     Data Agent：统计技能要求
>     Resume Agent：分析简历差距
> 4. 反馈与重规划（Replanning）
>    如果搜索结果不足、数据缺失或工具调用失败，调整策略并继续执行。
> 5. 结果验证（Verification）
>    检查岗位信息真实性、统计准确性、报告完整性。
> 6. 任务交付（Delivery）
>    生成岗位分析表、学习路线和 PDF 报告

| 对比维度     | Multi-Agent      | Super Agent            |
| ------------ | ---------------- | ---------------------- |
| 本质         | 一种系统架构     | 一种系统能力或产品定位 |
| 核心目标     | 多智能体分工协作 | 通用复杂任务执行       |
| Agent 数量   | 多个             | 一个或多个             |
| 跨领域能力   | 不一定具备       | 通常具备               |
| 长程任务执行 | 不一定支持       | 通常是重要目标         |
| 动态能力扩展 | 可选             | 通常是重要能力         |



