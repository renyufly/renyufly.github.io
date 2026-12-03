---
title: "C++语言学习"
description: ''
date: "2026-11-30"
updatedDate: "2026-11-30"
language: zh-CN
tags:
  - C++
  - 编程语言
categories:
  - C++
  - 编程语言
comments: false
---

# C++语言学习



- 指针与引用

- 内存布局

- 栈与堆

  

- 智能指针

  

- 移动语义

- 完美转发

- 模板编程

- STL 容器

- STL 内存分配器

- 虚函数与多态

- 对象生命周期

- Lambda 表达式

- C++11/14/17/20

- 多线程编程

- 原子操作

- C++ Memory Model

- CMake

- GDB

- AddressSanitizer

- Undefined Behavior





## .h 与 .cpp

在一个 `.cpp` 文件中写下 `#include "xxx.h"` 时，预处理器在编译前会做一件非常纯粹且粗暴的事情：**把 `.h` 文件里的全部文本原封不动地复制粘贴到 `.cpp` 文件里**。

从逻辑和工程规范上讲，`.cpp` 文件可以使用 `.h` 文件里声明或定义的**所有合法的 C++ 实体**。

- **`.h` 文件（类的声明/定义）**：负责向编译器完整描述这个类的**内存布局**和**访问权限边界**（哪些成员归 `public`，哪些归 `private`）。

  **给别人看（`.h`）**：调用你的类的人（比如同事或外部模块）只需要 `#include "Order.h"`。他只需要在 `.h` 里一眼看清哪些 `public` 函数可以调用、哪些 `private` 数据不准碰，根本不需要看你的 `.cpp` 源码。

- **`.cpp` 文件（成员函数的实现）**：开头一定会写 `#include "Order.h"`。编译器在读取 `.cpp` 里的函数实现之前，**就已经通过头文件完整知道了这个类的所有成员以及它们的访问权限**。

  **方便自己改（`.cpp`）**：假如某天决定把某个辅助函数从 `private` 改成 `public`，**只需要修改 `.h` 文件里的那一行标签位置，`.cpp` 里的函数实现代码一个字都不用动**，避免了重复维护和两边权限不一致的错误。

> `public:`、`private:`、`protected:` 是 **类定义大括号 `class { ... };` 内部的专属语法标签**，离开类的大括号就没有任何语法意义。



## `()`与 `<>`

C++ 中使用尖括号 `<>` 主要是为了实现**泛型编程**，核心语法机制叫做**模板（Template）**。

**圆括号 `()` 用来传递“值”，而尖括号 `<>` 用来传递“类型”或“编译期常量”。**

函数或类的操作需要两类完全不同性质的参数：

- **值参数（圆括号 `()`）**：程序**运行时**处理的具体数据，比如 `add(3, 5)` 中的 `3` 和 `5`。
- **类型参数（尖括号 `<>`）**：程序**编译时**决定的“蓝图”或规则，比如 `std::vector<int>` 中的 `int`。

> 编译器在生成机器码之前，必须知道内存里要放多大字节的数据、调用哪个类型的构造函数。使用尖括号能告诉编译器：“尖括号里的东西，请在编译阶段就替换并生成对应的专属代码。”

```cpp
template <typename T>
class Vector {
    T* data; // T 是占位符，用的时候再决定
};
// ---
Vector<int> a;     // 编译器自动生成处理 int 的版本
Vector<double> b;  // 编译器自动生成处理 double 的版本
Vector<Student> c; // 编译器自动生成处理 Student 的版本
```

> 后来的 **Java、C#、Rust、TypeScript** 等现代语言全都沿用了 C++ 的这个设计——用 `<>` 来表示泛型参数。



## for循环

**传统 for 循环**：

```cpp
std::vector<int> nums = {10, 20, 30};

for (int i = 0; i < nums.size(); ++i)
{
    std::cout << nums[i];
}
```

- 需要使用下标、控制步长或者倒序遍历的场景

**范围 for 循环**（C++11）Range-based for loop：

```cpp
std::vector<int> nums = {10, 20, 30};

for (int num : nums)
{
    std::cout << num;
}
```

- 实际开发中通常会搭配 `auto` 使用：

  ```c++
  //1. value copy  每次循环都会拷贝一个元素，修改 num 不会影响原容器
  for (auto num : nums)
  {
      num += 10;
  } 
  //2. reference  不进行拷贝，直接操作原容器中的元素，可以修改原数据
  for (auto& num : nums)
  {
      num += 10;
  }
  //3. 不进行拷贝，也不能通过该引用修改原元素。对于只读遍历复杂对象
  for (const auto& num : nums)
  {
      std::cout << num;
  }
  //4. 转发引用   适应不同的元素引用类型，主要用于泛型编程
  for (auto&& num : nums)
  {
      std::cout << num;
  }
  ```

**迭代器 for 循环（Iterator）**

```cpp
std::vector<int> nums = {10, 20, 30};

for (auto it = nums.begin(); it != nums.end(); ++it)
{
    std::cout << *it;
}
```

- `begin()`：指向第一个元素的迭代器。
- `end()`：指向最后一个元素之后的位置的迭代器。
- `++it`：移动到下一个元素。
- `*it`：获取当前元素。

> 需要精细控制遍历过程，例如遍历过程中删除元素。 本质上仍然属于传统 for 循环。

**结构化绑定 for 循环（C++17）**

常用于遍历 `std::map` 等键值对容器。

```cpp
std::map<std::string, int> scores = {
    {"Player1", 100},
    {"Player2", 80}
};

for (const auto& [key, value] : scores)
{
    std::cout << key << ": " << value;
}
```

- `[key, value]` 是结构化绑定（Structured Binding），可以直接将键值对拆分为两个变量

- 不使用结构化绑定，则需要写成：

  ```cpp
  for (const auto& pair : scores)
  {
      std::cout << pair.first << ": " << pair.second;
  }
  ```

**无限 for 循环**

```cpp
for (;;)
{
    // 持续执行
}
==
while (true)
{
    // 持续执行
}
```

**std::for_each**

> 不是 for 循环语法，而是 C++ 标准库提供的算法函数，通常搭配 Lambda 表达式使用。

```cpp
#include <algorithm>

std::for_each(nums.begin(), nums.end(), [](int num)
{
    std::cout << num;
});
```



## 反射









## **访问控制说明符**

`public`、`private`、`protected` 是 C++ 中的**访问控制说明符（Access Specifiers）**，用于控制类中的成员变量和成员函数可以被谁访问。

是面向对象编程中**封装（Encapsulation）**的重要机制。

| 访问权限    | 类自身 | 子类 | 外部调用者 | 友元类 |
| ----------- | ------ | ---- | ---------- | ------ |
| `public`    | ✅      | ✅    | ✅          | ✅      |
| `protected` | ✅      | ✅    | ❌          | ✅      |
| `private`   | ✅      | ❌    | ❌          | ✅      |

public：公开成员
任何具有访问该对象权限的代码都可以调用。

通常用于定义类对外提供的功能接口。



protected：受保护成员
只有类自身、子类及其友元 (friend) 等可以在符合访问规则的情况下访问，普通外部调用者不能访问。

通常用于父类希望提供给子类使用的属性和辅助函数。



private：私有成员
普通情况下，只有定义该成员的类自身可以直接访问，子类也不能直接访问。

通常用于保护内部数据和实现细节。



封装：隐藏内部数据和实现细节，通过公开接口控制外部访问。

- 将数据设置为 `private`，通过公开函数控制访问

```c++
class Weapon
{
private:
    int Ammo = 30;

public:
    int GetAmmo() const
    {
        return Ammo;
    }

    void Fire()
    {
        if (Ammo > 0)
        {
            Ammo--;
        }
    }
};
//------
weapon.Fire();
weapon.GetAmmo();

weapon.Ammo = -100;  // 编译报错
```

基本设计原则：尽可能缩小访问权限，只有确实需要对外开放的成员才设置为 public。

- public      对外提供什么功能    ( 对外提供的 API)
- protected   为子类提供什么能力   ( 为子类提供的 API)
- private     自己如何实现这些功能  ( 类内部使用的辅助函数)

| 成员用途               | 推荐权限                |
| ---------------------- | ----------------------- |
| 对外提供的业务接口     | `public`                |
| Getter / Setter        | `public`                |
| 希望子类访问的公共属性 | `protected`             |
| 希望子类扩展的虚函数   | `protected` 或 `public` |
| 内部辅助函数           | `private`               |
| 内部状态数据           | `private`               |
| 内部组件引用           | 优先 `private`          |

## 友元`friend`

**友元（Friend）**是 C++ 中的一种特殊访问授权机制，通过 `friend` 关键字，允许指定的外部函数或类访问当前类的 `private` 和 `protected` 成员。

在封装机制中为特定的函数或类提供访问权限。



三种常见用法:

友元类（Friend Class）
授权整个类访问自己的私有成员

```C++
class Weapon
{
    friend class CombatComponent; // CombatComponent 的所有成员函数都可以访问 Weapon 的私有成员

private:
    int Ammo = 30;
};
```



友元函数（Friend Function）
只授权某个外部函数访问自己的私有成员。

```C++
class Weapon
{
private:
    int Ammo = 30;

    friend void PrintAmmo(const Weapon& weapon);
};
// PrintAmmo() 不是 Weapon 的成员函数，只是获得了特殊访问权限
void PrintAmmo(const Weapon& weapon)
{
    std::cout << weapon.Ammo;
}
```

友元成员函数（Friend Member Function）
只授权另一个类中的某个特定成员函数。

```C++
friend void CombatComponent::Reload(Weapon& weapon);
```



注意：

- **友元关系是单向的**
- **友元关系不能传递。**
- **友元关系不能继承。**
- `friend` 声明放在 `public`、`protected` 或 `private` 区域中，效果都是一样的

| 对比             | friend class | Getter / Setter            |
| ---------------- | ------------ | -------------------------- |
| 访问范围         | 指定的友元类 | 所有能够调用公开接口的代码 |
| 私有成员直接访问 | 可以         | 不可以                     |
| 封装程度         | 较弱         | 较强                       |
| 类之间的耦合     | 通常较高     | 通常较低                   |
| 访问行为控制     | 较弱         | 可以添加校验逻辑           |

一般情况下，优先使用合理的公开接口。当两个类确实需要紧密协作时，再考虑使用 `friend`。（它会让两个类产生较强的耦合，因为友元类可以直接依赖另一个类的内部实现）



### 与Java对比

Java 没有 `friend` 关键字。

Java 的 Package-private（包级访问权限）在一定程度上可以实现类似的访问授权，但它是针对整个包，而不是某个指定的类或函数。

C++ 希望开发者能够精确控制访问权限，而 Java 更倾向于提供统一、相对简单的访问控制机制。

Java 的语言设计提供了其他机制来满足类似的需求：

- **Package-private**：允许同一个包中的类相互访问包级成员。
- **Getter / Setter**：通过公开方法控制数据访问。
- **内部类（Inner Class）**：允许紧密关联的类访问彼此的私有成员。
- **成员方法**：Java 不支持 C++ 式的独立非成员函数，也不支持用户自定义运算符重载。



## 左值,右值

左值和右值描述的是**表达式的值类别（Value Category）**，而不是变量的数据类型。

左值理解为：能够标识一个具有明确身份的对象的表达式，通常可以取地址，并且可以反复访问。

- 左值不一定可以被修改
- 对应引用 `T&`

```
int A = 10;
int Arr[3] = {1, 2, 3};
int* Ptr = &A;

A;          // 左值
Arr[0];     // 左值
*Ptr;       // 左值
++A;        // 左值
```

右值（Rvalue）：临时计算结果，或者允许其资源被重新利用的表达式。

- 对应引用 `T&&`

```
10;
A + B;
A * 2;
A++;
std::string("Hello");
std::move(A);
```

注意：在现代 C++ 中，不能单纯通过等号左右的位置判断。

```c++
int A = 10;
int B = 20;
A = B; // B 在等号右边，但它仍然是左值
```

**左值引用（Lvalue Reference）**：`&` 用于声明左值引用。

> 引用可以理解为已有对象的别名。

- 普通左值引用不能绑定右值

```c++
int A = 10;

int& Ref1 = A;       // 合法  // Ref 和 A 指代的是同一个对象
int& Ref2 = 10;      // 编译报错
int& Ref3 = A + 20;  // 编译报错
```

**const 左值引用** ：`const T&` 比较特殊，既可以绑定左值，也可以绑定右值。

- 但是不能通过这些引用修改对象

```c++
int A = 10;

const int& Ref1 = A;       // 合法
const int& Ref2 = 10;      // 合法
const int& Ref3 = A + 20;  // 合法
```

**右值引用（Rvalue Reference）**：C++11 引入了右值引用，使用 `&&` 表示 。右值引用可以绑定右值：

- 允许修改非 const 的临时对象
- 普通左值不能直接绑定到右值引用，但可以通过 `std::move()` 将左值表达式转换为右值表达式

```c++
int A = 10;

int&& Ref1 = 20;       // 合法
int&& Ref2 = A + 20;   // 合法
int&& Ref3 = A;        // 编译报错

int&& Ref = 10;
Ref = 50;   // 合法

int A = 10;
int&& Ref = std::move(A);  // 合法
Ref = 50;   // A 的值也变成了 50
```

右值引用最重要的用途是实现**移动语义（Move Semantics）**，避免不必要的资源复制。 编译器可以根据参数是左值还是右值，选择不同的函数重载。

```c++
int&& Ref1 = 10;  // Ref 的声明类型是 int&&，但是表达式 Ref 是左值
int&& Ref2 = Ref1;             // 编译报错
int&& Ref3 = std::move(Ref1);  // 合法
```





## Namespace

**Namespace（命名空间）**是 C++ 中用于组织代码、划分作用域、防止命名冲突的一种机制。 （代码层面的文件夹）

- 编译器会报错，因为在同一个作用域中重复定义了相同签名的函数

```c++
namespace Combat
{
    void Update()
    {
        // 更新战斗状态
    }
}

namespace Movement
{
    void Update()
    {
        // 更新移动状态
    }
}
// ---------
Combat::Update();
Movement::Update();
```

一个 Namespace 可以包含类、函数、变量、枚举以及其他 Namespace。

```c++
Global Namespace（全局命名空间）
|
+-- Combat
|   |
|   +-- Weapon (Class)
|   +-- Update() (Function)
|   +-- Damage (Variable)
|
+-- Movement
|   |
|   +-- Update() (Function)
|   +-- Speed (Variable)
|
+-- std
    |
    +-- string
    +-- vector
    +-- cout
```

Namespace 可以嵌套：

```c++
namespace FPS
{
    namespace Combat
    {
        void Fire()
        {
        }
    }
}
// 调用：
FPS::Combat::Fire();
```

`using namespace std`：允许你在名称查找时直接使用 `std` 中的成员，不需要每次都写 `std::`

```c++
#include <iostream>
using namespace std;  //
int main()
{
    cout << "Hello World";
}
// ---
	std::cout << "Hello World";
```

注意：在大型 C++ 项目中，通常推荐**显式指定命名空间**，尤其**不要在头文件中使用全局**的 `using namespace std;`，否则可能重新引入命名冲突。

- **Namespace 是组织代码的机制，Class 是定义对象类型的机制。**

### 与Java对比

C++ 的 Namespace 在用途上最接近 Java 的 Package。

| C++                       | Java                            |
| ------------------------- | ------------------------------- |
| `namespace`               | `package`                       |
| `using namespace Combat;` | `import combat.*;`（近似）      |
| `using Combat::Weapon;`   | `import combat.Weapon;`（近似） |
| `Combat::Weapon`          | `combat.Weapon`                 |

- 但 C++ Namespace 不要求与文件夹结构对应，也不具备 Java Package 的包级访问控制机制



## std

`std` 是 Standard（标准）的缩写，是 **C++ 标准库（Standard Library）使用的命名空间（Namespace）**

C++ 标准库提供了大量已经实现好的数据结构、算法、工具函数。

```sh
std (标准库命名空间)
|
+-- string          字符串
+-- vector          动态数组
+-- map             有序键值对容器
+-- unordered_map   哈希表
+-- set             集合
+-- cout            标准输出流
+-- sort()          排序算法
+-- move()          移动语义工具函数
+-- unique_ptr      独占智能指针
+-- shared_ptr      共享智能指针
+-- thread          线程
+-- mutex           互斥锁
```

```c++
#include <iostream>
#include <vector>
#include <string>
std::string Name = "Player";
std::vector<int> Scores = {10, 20, 30};
std::cout << Name << std::endl;
```



### **std::move**

`std::move()` 是 C++11 引入的标准库工具函数，定义在 `<utility>` 头文件中，用于支持**移动语义（Move Semantics）**。

- 普通复制（Copy）：复制 A 中的数据，为 B 创建独立的存储空间。
- 移动（Move）：B 可以直接接管 A 原本拥有的内存资源，而不需要逐个复制元素。

> | 对比                  | Copy       | Move                 |
> | --------------------- | ---------- | -------------------- |
> | 数据处理              | 复制数据   | 可以转移资源         |
> | 内存分配              | 通常需要   | 通常不需要           |
> | 原对象                | 保留原数据 | 有效，但状态可能改变 |
> | vector 示例时间复杂度 | O(n)       | O(1)                 |

std::move() 本身并不会移动任何数据。它只是将对象转换为右值引用类型，使编译器可以选择调用移动构造函数或移动赋值运算符。（做了一次 类型转换）

```c++
int A = 10;    // 普通类型
int& B = A;             // T& 左值引用
int&& C = 20;           // T&& 右值引用
int&& D = std::move(A); // 将 A 转换为右值引用
```

注意： `std::move(A)` 并没有改变 A 的值。告诉编译器：“允许你将这个对象视为可以被移动的对象，可以接管它的内部资源”

**移动构造函数（Move Constructor）**：

```c++
class Weapon
{
private:
    std::vector<int> Data;

public:
    Weapon() = default;

    // 拷贝构造函数 : 接收 const 左值引用
    Weapon(const Weapon& Other) : Data(Other.Data)
    {
    }
    // 移动构造函数 : 接收右值引用
    Weapon(Weapon&& Other) noexcept : Data(std::move(Other.Data))
    {
    }
};
//
Weapon A;
Weapon B = A;             // 调用拷贝构造函数 : A,B 两份独立资源
Weapon C = std::move(A);  // 调用移动构造函数 : C 去 接管原有资源
// 真正执行资源转移的是移动构造函数，而不是 std::move()
```



对于标准库中通常的可移动类型，移动后的对象处于 **Valid but Unspecified State（有效但未指定的状态）**。

```
std::string A = "Hello World";
std::string B = std::move(A);

A = "New String";  // 合法
A.clear();         // 合法
A.size();          // 合法
```

> 不能假设 A 仍然保存原来的字符串，也不能假设它一定为空。





### 与Java对比

C++ 的标准库类似于 Java 自带的标准类库，但 Namespace 和 Package 并不完全等价。

| 功能     | C++                  | Java                 |
| -------- | -------------------- | -------------------- |
| 字符串   | `std::string`        | `String`             |
| 动态数组 | `std::vector`        | `ArrayList`          |
| 哈希表   | `std::unordered_map` | `HashMap`            |
| 有序 Map | `std::map`           | `TreeMap`            |
| 输出     | `std::cout`          | `System.out.println` |
| 线程     | `std::thread`        | `Thread`             |

 **Java 没有 std::move**

Java 的普通对象变量保存的是对象引用，赋值通常只是复制引用，并不会复制整个对象。

而 C++ 支持值语义（Value Semantics），对象赋值或拷贝构造可能涉及整个对象及其内部资源的复制，因此需要移动语义来减少不必要的开销。







## `::` 作用域解析运算符

`::` 是 C++ 的**作用域解析运算符（Scope Resolution Operator）**，用于指定某个变量、函数或类型属于哪个作用域（Scope）。

`A::B` 表示 **A 作用域中的 B**。

**1. 在类外定义成员函数**

在 `.h` 文件中声明：

```C++
class AShooterCharacter : public ACharacter
{
public:
    void Fire();
};
```

在 `.cpp` 文件中实现：

```C++
void AShooterCharacter::Fire()
{
    // 射击逻辑
}
```

`AShooterCharacter::Fire()` 告诉编译器，这个 `Fire()` 函数属于 `AShooterCharacter` 类。

**2. 调用父类的函数**

```c++
void AShooterCharacter::BeginPlay()
{
    Super::BeginPlay();
    // 自定义初始化逻辑
}
```

`Super` 是 UE 提供的父类类型别名。

`Super::BeginPlay()` 表示显式调用父类的 `BeginPlay()` 实现。

类似于 Java 中的：

**3. 访问命名空间（Namespace）**

```
std::cout << "Hello";
std::string Name;
std::vector<int> Numbers;
```

这里的 `std` 是 C++ 标准库的命名空间。

```
std
+-- cout
+-- string
+-- vector
```

`std::string` 表示使用 `std` 命名空间中的 `string` 类型。

**4. 访问类的静态成员**

例如 UE5 中：

```
AShooterCharacter::StaticClass();
```

`StaticClass()` 是一个静态成员函数，不需要创建角色实例就可以调用，用于获取该类对应的 `UClass` 信息。

类似于 Java 中的：

```
Math.abs(-10);
```

**5. 访问枚举成员**

```
ETriggerEvent::Started
ETriggerEvent::Completed
ETriggerEvent::Triggered
```

表示访问 `ETriggerEvent` 枚举作用域中的成员.



| 运算符 | 名称               | 用途                     | 示例                     |
| ------ | ------------------ | ------------------------ | ------------------------ |
| `::`   | 作用域解析运算符   | 指定类、命名空间等作用域 | `AWeapon::StaticClass()` |
| `.`    | 成员访问运算符     | **通过对象访问成员**     | `Weapon.Fire()`          |
| `->`   | 指针成员访问运算符 | 通过**指针访问**对象成员 | `WeaponPtr->Fire()`      |













## 继承



三种继承方式：

```
class Rifle : public Weapon {};
class Rifle : protected Weapon {};
class Rifle : private Weapon {};
```

不同继承方式会影响父类成员在子类中的访问权限：

| 父类成员权限 | public 继承  | protected 继承 | private 继承 |
| ------------ | ------------ | -------------- | ------------ |
| `public`     | public       | protected      | private      |
| `protected`  | protected    | protected      | private      |
| `private`    | 不可直接访问 | 不可直接访问   | 不可直接访问 |









## 接口

**接口（Interface）**是一种用于定义行为规范的抽象类型，它规定一个类必须提供哪些功能，但不规定这些功能具体如何实现。

- **C++ 没有专门的** `interface` **关键字，而是通过抽象类（Abstract Class）和纯虚函数（Pure Virtual Function）实现接口。**
- 由于包含纯虚函数，`IAttackable` 是一个抽象类，不能直接实例化。
- **设计上通常不应该拥有非静态成员变量**  （接口的职责是**定义行为规范，而不是管理对象状态**）

```c++
class IAttackable
{
public:
    virtual void Attack() = 0; // 声明纯虚函数，支持运行时多态
	virtual int GetDamage() const = 0;
    virtual ~IAttackable() = default;  // 虚析构函数，保证通过接口指针删除对象时正确析构
};
```

**实现接口：**

C++ 通过 `public` 继承来实现接口。

声明和实现的 函数名称、函数形参 必须一致。然后子类直接override。

```c++
class Player : public IAttackable  //
{
public:
    void Attack() override  //
    {
        std::cout << "Player shoots";
    }
};

class Enemy : public IAttackable
{
public:
    void Attack() override
    {
        std::cout << "Enemy attacks";
    }
};
```

**调用接口：**

不需要知道传入的是玩家还是敌人，只需要知道该对象实现了 IAttackable 接口 —— **面向接口编程（Programming to an Interface）**

```c++
void PerformAttack(IAttackable* Target)
{
    Target->Attack();
}
// ----
Player player;
Enemy enemy;

PerformAttack(&player);
PerformAttack(&enemy);
```

注意：

- **继承强调对象是什么（Is-a）**
- **接口强调对象具有什么能力（Can-do）。**

例如：

- Player 是一个 Character。
- Turret 是一个 Actor。
- Player 和 Turret 都具有 Attack 能力。

在 C++ 中，接口本质上是遵循特定设计惯例的抽象类，并不是一种独立的语言类型。

| 对比           | 接口类       | 一般抽象类       |
| -------------- | ------------ | ---------------- |
| 主要目的       | 定义行为规范 | 提供公共基础功能 |
| 纯虚函数       | 通常有       | 至少有一个       |
| 普通成员函数   | 通常很少     | 可以有           |
| 成员变量       | 通常没有     | 可以有           |
| 默认业务实现   | 通常没有     | 可以有           |
| 能否直接实例化 | 否           | 否               |

### 与Java对比

```java
interface Attackable
{
    void attack();
}

class Player implements Attackable
{
    @Override
    public void attack()
    {
    }
}
```

| C++                         | Java                    |
| --------------------------- | ----------------------- |
| `class IAttackable`         | `interface Attackable`  |
| `virtual void Attack() = 0` | `void attack()`         |
| `: public IAttackable`      | `implements Attackable` |
| `override`                  | `@Override`             |
| `IAttackable* Target`       | `Attackable target`     |





## 虚函数

**虚函数（Virtual Function）**：指在父类中使用 `virtual` 关键字声明、允许子类重写，并且能够在运行时根据对象的实际类型决定执行哪个版本的函数。

> 注意：C++ 需要通过 virtual 显式声明虚函数，而 Java 中普通的、可重写的实例方法默认就具有虚函数的特性。 （运行时多态（Runtime Polymorphism））

- **动态绑定（Dynamic Binding）**

- `virtual`：声明虚函数 .  在父类中使用，表示这个函数支持动态绑定，可以被子类重写。

- `override`：重写父类虚函数.  在子类中使用，明确告诉编译器，这个函数正在重写父类的虚函数。

  > 即使不写 `override`，只要函数符合重写条件，它仍然是虚函数。但是推荐写上，因为编译器可以帮助你检查错误。   重写时，对应的函数形参也要一致。

- `final`：禁止继续重写.     `void Fire() override final;`

```C++
class Weapon
{
public:
    virtual void Fire()
    {
        std::cout << "Weapon Fire" << std::endl;
    }
};

class Rifle : public Weapon
{
public:
    void Fire() override  // 重写父类虚函数
    {
        std::cout << "Rifle Fire" << std::endl;
    }
};
// -----------
Rifle rifle;
Weapon* weapon = &rifle;
weapon->Fire();  // Rifle Fire   // 程序会根据Weapon指针实际指向的对象类型，决定调用哪个函数
```

**纯虚函数（Pure Virtual Function）**：在虚函数声明后面添加 `= 0`。

**包含纯虚函数**的类叫作**抽象类（Abstract Class）**，不能直接实例化。

子类必须实现所有尚未实现的纯虚函数，才能成为可以实例化的具体类。

```c++
class Weapon
{
public:
    virtual void Fire() = 0;
    virtual void Reload() = 0;
};
// -------
Weapon weapon;  // 编译报错
```

| 类型                   |     普通函数     |        虚函数         |         纯虚函数          |
| ---------------------- | :--------------: | :-------------------: | :-----------------------: |
| 声明                   |  `void Fire()`   | `virtual void Fire()` | `virtual void Fire() = 0` |
| 父类通常提供实现       |        是        |          是           |            否             |
| 子类可以重写           | 不属于虚函数重写 |          是           |            是             |
| 具体**子类必须实现**   |        否        |          否           |  若尚无实现，则**必须**   |
| 是否支持**运行时多态** |        否        |        **是**         |            是             |

### 抽象类

**抽象类（Abstract Class）**是指不能直接实例化、主要用于作为其他类的父类，并为子类提供公共属性、公共逻辑和行为规范的类。

在 C++ 中，没有像 Java 一样的 `abstract` 关键字。**只要一个类存在尚未被实现为非纯虚函数的纯虚函数，它就是抽象类。**

不能直接创建 `Weapon` 对象，但是可以声明抽象类类型的指针或引用：

```c++
Weapon* weapon;  // 合法
```

抽象类主要解决三个问题：

- **代码复用**：将公共属性和逻辑放在父类中，例如弹药数量、换弹逻辑。
- **行为约束**：通过纯虚函数**要求具体子类提供必要的行为**，例如射击逻辑。
- **运行时多态**：调用者通过统一的父类类型操作不同子类对象。

| 对比         | 普通具体类         | 抽象类                               | 接口类             |
| ------------ | ------------------ | ------------------------------------ | ------------------ |
| 能否实例化   | 可以               | 不可以                               | 不可以             |
| 成员变量     | 可以有             | 可以有                               | 通常没有           |
| 普通成员函数 | 可以有             | 可以有                               | 通常很少           |
| 虚函数       | 可以有             | 可以有                               | 可以有             |
| 纯虚函数     | 无未实现的纯虚函数 | 至少一个未被非纯虚函数覆盖的纯虚函数 | 通常以纯虚函数为主 |
| 主要目的     | 创建对象           | 复用代码、约束行为                   | 定义行为规范       |

> C++ 的接口类本质上也是一种抽象类，两者的区别主要在于设计目的，而不是语法。
>
> **接口强调行为规范，抽象类强调公共功能复用与行为约束，具体类负责最终实现。**



### 与Java对比

| C++               | Java                 |
| ----------------- | -------------------- |
| `virtual`         | 默认支持，无需关键字 |
| `override`        | `@Override`          |
| 纯虚函数 `= 0`    | `abstract` 方法      |
| 抽象类            | `abstract class`     |
| `final`           | `final`              |
| `Super::Fire()`   | `super.fire()`       |
| `: public Weapon` | `extends Weapon`     |

```java
abstract class Weapon
{
    protected int ammo = 30;

    public abstract void fire();

    public void reload()
    {
        ammo = 30;
    }
}
```



### 底层

主流 C++ 编译器通常通过以下两个机制实现虚函数：
- vtable（Virtual Table）：虚函数表，存储虚函数对应的函数地址。
- vptr（Virtual Pointer）：虚表指针，存储在具有虚函数的对象中，指向对应的虚函数表。





## STL





## **RAII**

RAII 全称 **Resource Acquisition Is Initialization（资源获取即初始化）**，是 C++ 中一种非常核心的资源管理机制和编程惯例。

核心思想是：**将资源的生命周期与对象的生命周期绑定，通过构造函数获取资源，通过析构函数释放资源。**

- 这里的资源（Resource）不仅仅指内存，还包括文件句柄、网络连接、数据库连接、互斥锁、GPU 资源等
- RAII 不是 C++ 的关键字，也不是某个标准库函数，而是一种利用 C++ 对象生命周期实现资源管理的**设计思想**

```
对象创建
    |
    v
Constructor（构造函数）
    |
    +-- 获取资源
    |
    v
对象存活期间
    |
    +-- 使用资源
    |
    v
Destructor（析构函数）
    |
    +-- 自动释放资源
    |
    v
对象销毁
```

**不使用 RAII：** 开发者需要手动负责申请和释放内存。 如果中间出现提前返回，就会产生内存泄漏（Memory Leak）。

**使用 RAII：自动管理资源**

```c++
#include <memory>

void Test()
{   // 智能指针对象 : Data 的析构函数都会被调用，从而自动释放它所管理的内存
    auto Data = std::make_unique<int[]>(1000);

    if (SomethingWrong)
    {
        return;
    }
}
```

```
进入 Test()
    |
    +-- 创建 unique_ptr
    +-- 申请内存
    |
    +-- 使用内存
    |
    +-- return
    |
    v
离开作用域（Scope）
    |
    +-- 自动调用 unique_ptr 的析构函数
    +-- 自动释放内存
```

### 底层原理

RAII 依赖于 C++ 的构造函数（Constructor）、析构函数（Destructor）和确定性的对象生命周期。

- 实际开发中，通常直接使用 `std::vector` 或智能指针，而不是自己编写这种内存管理类。



C++ 标准库中大量使用了 RAII：平时使用 `std::vector` 和 `std::string` 时，就已经在使用 RAII 了

| RAII 类型         | 管理的资源     | 析构时的行为                         |
| ----------------- | -------------- | ------------------------------------ |
| `std::unique_ptr` | 独占对象资源   | 释放所拥有的对象                     |
| `std::shared_ptr` | 共享对象资源   | 减少引用计数，最后一个所有者负责释放 |
| `std::vector`     | 动态数组内存   | 销毁元素并释放内存                   |
| `std::string`     | 字符串存储资源 | 释放所拥有的资源                     |
| `std::lock_guard` | 互斥锁         | 自动解锁                             |
| `std::fstream`    | 文件资源       | 自动关闭文件                         |



### 与Java对比

Java 使用 GC（Garbage Collection，垃圾回收）管理普通对象的内存，而 C++ 广泛使用 RAII 管理资源。

| 对比               | C++ RAII           | Java GC                    |
| ------------------ | ------------------ | -------------------------- |
| 管理对象           | 内存及其他资源     | 主要是堆内存               |
| 释放时机           | 随资源所有者析构   | 由垃圾回收机制决定         |
| 是否具有确定性     | 通常具有           | 不保证具体回收时间         |
| 是否依赖垃圾回收器 | 不依赖             | 依赖                       |
| 文件、锁、网络连接 | 可以通过 RAII 管理 | 通常需要显式关闭或其他机制 |

Java 中与 RAII 思想最接近的是 `try-with-resources`。



## 模板template









### SFINAE

SFINAE 全称 **Substitution Failure Is Not An Error（替换失败不是错误）**，是 C++ 模板编程中的一种编译期机制。

它的核心思想是：

**当编译器将具体类型代入模板时，如果在规定的替换范围内产生无效的类型或表达式，编译器不会立即报错，而是将该模板从候选集合中移除，继续寻找其他可用的模板或函数。**

- SFINAE 不是 C++ 的关键字，而是 C++ 模板系统的一条语言规则

SFINAE 可以让编译器根据模板参数的类型，决定哪些函数有资格参与重载匹配。这种选择发生在**编译期（Compile Time）**，而不是运行时（Runtime）。

- C++ 标准库提供了 `std::enable_if`，用于根据编译期条件控制模板是否有效。
