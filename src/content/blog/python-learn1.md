---
title: "Python语言学习"
description: ''
date: "2026-12-02"
updatedDate: "2026-12-02"
language: zh-CN
tags:
  - Python
  - 编程语言
categories:
  - Python
  - 编程语言
comments: false
---

# Python语言学习



## f-string（格式化字符串）

**f-string（Formatted String Literal，格式化字符串字面量）** 是 Python 中一种将变量、表达式直接嵌入字符串的语法，从 Python 3.6 开始引入。

它的核心作用是让字符串的拼接和格式化更加简单、直观。

使用 `{}` 包裹需要嵌入的变量或表达式:

```py
name = "Alice"
age = 25

message = f"My name is {name}, I am {age} years old."
print(message)

a = 10
b = 20

print(f"结果：{a + b}")

name = "alice"

print(f"Hello, {name.upper()}")
# Hello, ALICE

print(f"长度：{len(name)}")

age = 20

print(f"状态：{'成年' if age >= 18 else '未成年'}")
```

- 花括号中可以使用表达式，但不能直接放入 `for` 循环语句、`while` 语句、普通赋值语句等

- 输出普通的花括号，需要使用双花括号 `{{` 和 `}}`:

  ```py
  name = "Alice"
  
  print(f"{{name}}")
  # {name}
  
  print(f"{{{name}}}")
  # {Alice}
  ```

  

**格式化控制（Format Specifier）**:

```
f"{expression !conversion :spec}" 
```

```py
pi = 3.1415926535

print(f"{pi:.2f}")
# 3.14

print(f"{pi:.4f}")
# 3.1416


```

`.2f` 的含义：

- `:` 开始格式说明。
- `.2` 保留两位小数。
- `f` 使用定点小数格式。

**常见数字格式**

| 写法         | 原始值  | 输出        | 含义         |
| ------------ | ------- | ----------- | ------------ |
| `f"{x:.2f}"` | 3.14159 | `3.14`      | 保留两位小数 |
| `f"{x:.1%}"` | 0.856   | `85.6%`     | 百分比       |
| `f"{x:,}"`   | 1000000 | `1,000,000` | 千位分隔符   |
| `f"{x:05d}"` | 42      | `00042`     | 补零         |
| `f"{x:+d}"`  | 42      | `+42`       | 显示正负号   |
| `f"{x:b}"`   | 10      | `1010`      | 二进制       |
| `f"{x:x}"`   | 255     | `ff`        | 十六进制     |
| `f"{x:.2e}"` | 12345   | `1.23e+04`  | 科学计数法   |

```py
name = "Python"

print(f"|{name:<12}|")  # 左对齐
print(f"|{name:>12}|")  # 右对齐
print(f"|{name:^12}|")  # 居中对齐
print(f"|{name:*^12}|") # 使用 * 填充
```

| 转换方式 | 等价操作  | 作用                 |
| -------- | --------- | -------------------- |
| `!s`     | `str()`   | 面向用户的字符串表示 |
| `!r`     | `repr()`  | 面向开发者的对象表示 |
| `!a`     | `ascii()` | 将非 ASCII 字符转义  |

```py
name = "Alice"

print(f"{name}")
# Alice

print(f"{name!s}")
# Alice

print(f"{name!r}")
# 'Alice'
```

**调试语法** `=`:

```py
x = 10
y = 20

print(f"{x=}")
print(f"{y=}")
print(f"{x + y=}")
'''
x=10
y=20
x + y=30
'''
```

**底层原理**:

使用了 Python 的**格式化协议（Formatting Protocol）**

对 `x` 的格式化操作相当于：

```
result = format(x, ".2f")
```

而 `format()` 会通过对象类型的 `__format__()` 特殊方法完成格式化。

可以通过自定义 `__format__()` 方法，让自己的类支持特定的 f-string 格式:

```py
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def __format__(self, spec):
        if spec == "name":
            return self.name
        elif spec == "age":
            return str(self.age)
        return f"{self.name} ({self.age})"


person = Person("Alice", 25)

print(f"{person}")
# Alice (25)

print(f"{person:name}")
# Alice

print(f"{person:age}")
# 25
```











```py
name = "Alice"
age = 25

# 方式一：字符串拼接
"Name: " + name + ", Age: " + str(age)

# 方式二：% 格式化
"Name: %s, Age: %d" % (name, age)

# 方式三：str.format()
"Name: {}, Age: {}".format(name, age)

# 方式四：f-string
f"Name: {name}, Age: {age}"
```







## 函数

**嵌套函数（Nested Function）**，也叫内部函数（Inner Function）：在函数里面定义另一个函数。

**在 Python 中，函数本身也是一种对象，而** `def` **是一条可以在运行时执行的语句。** 所以，函数不仅可以被调用，还可以在另一个函数中被创建、传递和返回。

```py
def outer():
    print("我是外部函数")
    def inner():
        print("我是内部函数")
    inner()
#
outer()
```

- 限制函数的作用域；减少命名冲突

- 内部函数可以直接读取外部函数中的变量

   **LEGB 作用域查找规则**：变量查找顺序：Local → Enclosing → Global (全局作用域) → Built-in

- 实现闭包（Closure）。外部函数可以把内部函数作为返回值返回。

  ```py
  def outer(x):
      def inner(y):
          return x + y
      return inner
  add10 = outer(10)
  #
  print(add10(5))  # 15
  print(add10(8))  # 18
  ```

- 实现装饰器（Decorator）.

每次调用外部函数时，执行到内部的 `def` 语句，都会创建一个新的函数对象。





## Python 对象模型

核心的思想是：**一切皆对象，变量是名称，名称绑定对象，操作由对象的类型决定。**

**Everything is an Object**：不仅整数、字符串、列表是对象，函数、类、模块本身也是对象。

通过 `type()` 查看这些对象的类型：

| 表达式           | 类型       |
| ---------------- | ---------- |
| `type(a)`        | `int`      |
| `type(b)`        | `str`      |
| `type(c)`        | `list`     |
| `type(func)`     | `function` |
| `type(Person)`   | `type`     |
| `type(Person())` | `Person`   |
| `type(None)`     | `NoneType` |
| `type(type)`     | `type`     |

Python 中每个对象都有三个基本属性：

| 属性             | 含义             | 特点             |
| ---------------- | ---------------- | ---------------- |
| Identity（身份） | 对象是谁         | 生命周期内不变   |
| Type（类型）     | 对象是什么       | 决定支持哪些操作 |
| Value（值）      | 对象包含什么数据 | 可能改变         |

```py
a = [1, 2, 3]
print(id(a))    # 对象的唯一标识
print(type(a))  # <class 'list'>
print(a)        # [1, 2, 3]
```

**变量不是容器，而是对象的引用**：

```py
a = [1, 2, 3]
b = a  # 没有复制一个列表给 b，而是让两个名称绑定到同一个对象
```

需要区分两种操作：

- Mutation（修改对象）：改变对象本身的内容。
- Rebinding（重新绑定）：让名称指向另一个对象。

Python 中的 `=` 本质上是名称绑定，而不是对象复制；因此 Python 不需要提前声明变量类型。（**类型属于对象，而不是变量名称**）

**可变对象与不可变对象**：对象按照值能否被修改，可以分为两类

| **Mutable **可变对象 | **Immutable **不可变对象 |
| -------------------- | :----------------------- |
| `list` 列表          | `int` 整数               |
| `dict` 字典          | `float` 浮点数           |
| `set` 集合           | `str` 字符串             |
| bytearray            | `tuple` 元组             |
| 大多数自定义类实例   | `frozenset`、`bytes`     |

- 整数 int 对象 `10` 不会被修改成 `11`，而是 `a` 被重新绑定到了值为 `11` 的整数对象
- 但是列表可以原地修改。

`is` **和** `==` **的本质区别**：

| 运算符 | 比较内容                         |
| ------ | -------------------------------- |
| `is`   | 是否为同一个对象                 |
| `==`   | 对象是否相等，由类型定义比较规则 |

`is` 比较的是 Identity，而 `==` 通常通过对象的 `__eq__()` 方法实现

### **函数对象**：

```py
def hello():
    print("hello")

f = hello
f()
```

| 属性              | 含义               |
| ----------------- | ------------------ |
| `__name__`        | 函数名称           |
| `__code__`        | 编译后的代码对象   |
| `__globals__`     | 函数的全局命名空间 |
| `__defaults__`    | 位置参数的默认值   |
| `__closure__`     | 闭包捕获的变量单元 |
| `__annotations__` | 类型注解           |

### **类和实例的关系**

```py
class Person:
    species = "human"
    def __init__(self, name):
        self.name = name
    def say(self):
        print(self.name)

p = Person("Tom")  # instance object
```

- 类对象保存共享的属性和方法，实例对象保存自身的状态

- `self` 就是当前实例对象的引用，并不是 Python 的关键字。

  当通过实例访问普通方法时，Python 会自动将实例绑定到方法上。

**类本身也是对象：元类（Metaclass）**

实例由类创建，那么类由谁创建？通常由 `type` 创建。

```py
class Person:
    species = "human"
# 动态创建
Person = type(
    "Person",  # 类名
    (object,),  # 父类元组
    {"species": "human"}  # 类的命名空间
)
```

- `class` 语句不只是静态声明，它在运行时执行类体，并通过元类等机制创建类对象。

Python 对象模型中有两个非常基础的类：

- `object`：Python 类继承体系的根基类。
- `type`：默认的元类，用于创建类对象。

| 关系          | 含义       | 查看方式        |
| ------------- | ---------- | --------------- |
| Instance of   | 是谁的实例 | `type(obj)`     |
| Inherits from | 继承自谁   | `cls.__bases__` |

- `type` 是 `object` 的子类，而 `object` 又是 `type` 的实例

### 魔术方法（Dunder Methods）

Python 的语法和对象行为之间，通过特殊方法（Special Methods）建立联系，也就是 魔术方法（Dunder Methods）。

```py
class Number:
    def __init__(self, value):
        self.value = value
    def __add__(self, other):
        # 让自己定义的对象支持加法
        return Number(self.value + other.value)
    def __repr__(self):
        return f"Number({self.value})"

a = Number(10)
b = Number(20)
print(a + b)
==============
# 让普通类的实例像函数一样被调用
class Multiplier:
    def __init__(self, factor):
        self.factor = factor
    def __call__(self, x):
        return x * self.factor

double = Multiplier(2)
print(double(10))  # 20  # 一个实现了 __call__ 的实例对象
```

- 这种对象叫作 **Callable Object（可调用对象）**

| Python 语法  | 对应的特殊方法                    |
| ------------ | --------------------------------- |
| `a + b`      | `__add__`、`__radd__`             |
| `a == b`     | `__eq__`                          |
| `len(a)`     | `__len__`                         |
| `a[0]`       | `__getitem__`                     |
| `a[0] = 10`  | `__setitem__`                     |
| `a()`        | `__call__`                        |
| `str(a)`     | `__str__`                         |
| `for x in a` | `__iter__` 等迭代协议             |
| `with a`     | `__enter__`、`__exit__`           |
| `await a`    | `__await__` 等 awaitable 协议     |
| `a.name`     | `__getattribute__` 等属性访问机制 |



### **一等对象（First-class Object）**

**一等对象（First-class Object）**，也叫一等公民（First-class Citizen），是指在编程语言中，可以像普通数据一样被自由操作的对象。

**核心思想，是消除数据与行为在传递和存储方面的区别。**

它不是 Python 中某个具体的类，而是编程语言设计中的一个概念，描述的是对象在语言中享有的操作权限。

通常，一等对象具备以下几个特征：

| 特征                 | 普通整数对象 | 函数对象          |
| -------------------- | ------------ | ----------------- |
| 可以在运行时创建     | `a = 10`     | `def func(): ...` |
| 可以赋值给变量       | `b = a`      | `f = func`        |
| 可以作为参数传递     | `foo(10)`    | `foo(func)`       |
| 可以作为返回值       | `return 10`  | `return func`     |
| 可以存储在数据结构中 | `[1, 2, 3]`  | `[func1, func2]`  |

Python 中的函数满足这些条件，所以说 **Python 的函数是一等对象**。

### 闭包（Closure）

Python 中的**闭包（Closure）**，是指一个函数与它所引用的外层函数变量环境的组合。

**即使外层函数已经执行结束，内部函数仍然能够访问它所引用的外层变量。**









## 垃圾回收GC

`del a` 删除的是名称绑定，不一定会立即删除对象。

CPython 主要使用两种内存回收机制：

- **Reference Counting（引用计数）**：当对象的引用计数降为零时，通常会立即回收。
- **Garbage Collection（垃圾回收）**：处理引用计数无法单独解决的循环引用问题。



## 迭代器与生成器







## 装饰器









## GIL

**GIL（Global Interpreter Lock，全局解释器锁）**，是 CPython 解释器中的一种线程同步机制。

核心作用是：**在启用 GIL 的 CPython 解释器中，同一时刻只有一个线程能够执行 Python 字节码。**

即使有 8 个 CPU 核心，并且创建了 8 个 Python 线程，这些线程也不能同时并行执行普通的 Python 字节码。

| 解释器     | 实现方式 | GIL 情况                              |
| ---------- | -------- | ------------------------------------- |
| CPython    | C        | 默认启用 GIL，较新版本支持无 GIL 模式 |
| PyPy       | RPython  | 通常有 GIL                            |
| Jython     | Java     | 没有 CPython 式的 GIL                 |
| IronPython | .NET     | 没有 CPython 式的 GIL                 |

- Python 多线程并不是完全不能同时工作，而是执行 Python 字节码时受到 GIL 的限制。

**竞态条件（Race Condition）**。如果引用计数出现错误，可能导致内存泄漏、对象被提前释放，甚至解释器崩溃。GIL 通过全局锁简化了这类问题，同时也保护了许多解释器内部的共享状态。

- 当然，也可以采用原子操作、细粒度锁等其他机制实现线程安全。GIL 并不是唯一的解决方案，而是一种历史上的设计选择。

常见的释放或切换场景包括：

- 解释器周期性地尝试进行线程切换。
- 执行阻塞式网络请求。
- 执行阻塞式文件读写。
- 执行 `time.sleep()`。
- C 扩展主动释放 GIL。

两个线程需要不断竞争 GIL，因此通常无法通过多线程获得纯 Python 计算的多核加速，甚至可能因为线程切换而变慢。

**绕过 GIL**

1.**多进程（multiprocessing）**：每个进程拥有独立的解释器、内存空间和 GIL，因此可以利用多个 CPU 核心真正并行计算。

- 多线程: 共享一个GIL
- 缺点是进程创建、进程通信和内存占用的成本通常比线程更高

```py
from multiprocessing import Process
def calculate():
    total = 0
    for i in range(10_000_000):
        total += i * i
    return total

if __name__ == "__main__":
    p1 = Process(target=calculate)
    p2 = Process(target=calculate)

    p1.start()
    p2.start()

    p1.join()
    p2.join()
```

2.**使用 asyncio 异步编程**

- `asyncio` 并没有消除 GIL，而是通过协程和事件循环高效地利用等待时间，通常在一个线程内实现多个任务的并发执行
- 非常适合 I/O 密集型任务，但不能直接解决纯 Python 的 CPU 并行计算问题

```py
import asyncio
async def request():
    await asyncio.sleep(2)
async def main():
    await asyncio.gather(
        request(),
        request(),
        request()
    )
asyncio.run(main())
```

3.**使用能够释放 GIL 的 C/C++ 扩展**

- 例如 NumPy、SciPy、PyTorch 中的许多数值计算操作，可以在底层释放 GIL。
- 大量的计算工作由底层原生代码完成，而不是由 Python 解释器逐条执行字节码。因此，部分操作可以利用多个 CPU 核心。

4.**使用 Free-threaded Python**

- 从 Python 3.13 开始，CPython 引入了可选的无 GIL 构建版本。
- 无 GIL 模式允许多个线程真正并行执行 Python 代码，但需要更复杂的引用计数、对象同步和内存管理机制
- 注意，常规 CPython 并没有因此默认取消 GIL



**有 GIL 不意味着 线程安全**

- **GIL 保护解释器，不等于保护 业务逻辑**

```py
import threading
balance = 100
lock = threading.Lock()
def withdraw():
    global balance
    with lock:
        # 检查余额和扣除余额就被放在同一个临界区（Critical Section）
        if balance >= 100:
            balance -= 100
```

| 对比     | GIL            | threading.Lock           |
| -------- | -------------- | ------------------------ |
| 所属层级 | 解释器层       | 应用程序层               |
| 管理者   | CPython        | 开发者                   |
| 保护对象 | 解释器内部状态 | 指定的共享资源和业务逻辑 |
| 获取方式 | 解释器自动管理 | 程序显式获取             |
| 目的     | 解释器内部安全 | 应用程序线程安全         |



## 多线程与多进程





## asyncio



协程



Python Profiling

Python C Extension

pybind11





## 标准库 `time`

time.monotonic() 一个**单调时钟（Monotonic Clock）**函数，主要用于测量时间间隔、计算程序执行时间以及控制超时（Timeout）。

特性是：**返回的时间值永远不会倒退，也不会受到系统时钟调整的影响。**

- 返回值是一个以秒为单位的浮点数（`float`）, 本身并不代表某个具体的日期或时间。单调时钟的参考起点没有明确规定。
- **真正关心的是两次调用之间的差值，而不是返回值本身。**

```py
import time
start = time.monotonic()
time.sleep(2)
end = time.monotonic()
print(start)
print(end)
print(end - start)  # 

deadline = time.monotonic() + 5  # 当前时间 + 超时时间
while True:
    remaining = deadline - time.monotonic()  # 截止时间 - 当前时间
    if remaining <= 0:
        raise TimeoutError("任务超时")
    time.sleep(min(0.1, remaining))
```

> 单调时钟满足：只要第二次调用发生在第一次调用之后，第二次返回的值就不会小于第一次。

`time.time()` 返回的是 Unix 时间戳，也就是通常所说的现实世界时间（Wall Clock Time）.

- 系统时间可以被调整，而单调时钟不会因此倒退。
- 测量时间间隔时，更适合使用单调时钟。

| 函数                  | 含义                    | 主要用途         |
| --------------------- | ----------------------- | ---------------- |
| `time.time()`         | 系统现实时间            | 时间戳、日志记录 |
| `time.monotonic()`    | 单调时钟                | 超时、时间间隔   |
| `time.perf_counter()` | 高精度性能时钟          | 性能测试         |
| `time.process_time()` | 当前进程消耗的 CPU 时间 | CPU 性能分析     |
| `time.thread_time()`  | 当前线程消耗的 CPU 时间 | 线程性能分析     |
| `loop.time()`         | 事件循环的单调时钟      | 异步任务调度     |





## `numpy`

np.setdiff1d







## `pandas`







## `scikit-learn`







## PyTorch





