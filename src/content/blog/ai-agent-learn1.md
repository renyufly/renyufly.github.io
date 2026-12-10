---
title: "AI Agent 学习"
description: ''
date: "2026-12-06"
updatedDate: "2026-12-06"
language: zh-CN
tags:
  - LLM
  - AI agent
categories:
  - LLM
  - AI agent
comments: false
---

# AI Agent 学习


## LangChain


## LangGraph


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

