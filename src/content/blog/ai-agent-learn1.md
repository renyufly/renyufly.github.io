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
