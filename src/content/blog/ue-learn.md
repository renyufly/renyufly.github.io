---
title: "游戏客户端开发入门"
description: ''
date: "2026-09-24"
updatedDate: "2026-12-02"
language: zh-CN
tags:
  - UE
  - Game
categories:
  - UE
  - Game
comments: false
---

# 游戏客户端开发入门

> 基于ue5官方的First Person模板，实现一个游戏demo。
>
> 1. 实现会移动和攻击玩家的敌人功能，玩家可以击败敌人；
> 2. 实现基础的得分和游戏胜利机制，具体玩法可以自由发挥；
> 3. 实现多人网络对战；
>
> 如有余力，可自行学习游戏开发其他内容继续添加功能，如渲染、游戏AI等。





## FPS 游戏

FPS: First-person shooter

玩家的视野与角色视野相同，角色的两只手及所操作的枪械。

精准操作与射击反馈：玩家与角色视角重合，武器所带来的后坐力和操作反馈影响视角的变化

战术与信息差：视野的限制，玩家无法拉动相机直接观察周围，只能通过转向,探头等 主动寻找目标信息

FPS必备元素：

- 武器系统
- 角色：1P，3P
- 玩法：PVP，团队竞技，PVE

FPS框架：

```mermaid
flowchart TB
    subgraph GS["Game System"]
        direction TB
        subgraph TOP[" "]
            direction LR
            Weapon["Weapon"]
            C3["3C"]
            Gameplay["Gameplay"]
        end
    end

    subgraph MID[" "]
        direction LR
        Core["Game Core"]
        Library["Third Party Library"]
    end

    Engine["Game Engine"]
    OS["Operating System"]

    GS --> MID
    MID --> Engine
    Engine --> OS
```

- gameplay层
- 游戏系统层
- 游戏层
- 游戏引擎层
- 操作系统层



Weapon system：

- 按种类分: 步枪、狙击枪、手枪、手雷等 
- 按装备位分 主武器、副武器、近战武器、投掷武器
- 按程序逻辑分： InstantHit（即时命中检测）、Projectile（具有抛物线运动轨迹）等



常见物理引擎：

- PhysX
- Havok
- bullet
- UE5自带

物理引擎的使用：

- 角色和场景做静态碰撞检测
- 武器开火命中检测
- 衣服裙摆、死亡的布娃娃系统

枪械弹道：T 字形，逐渐上抬然后左右横扫

- 主视角角度 
- 后坐力  （影响弹道最大）
- 连发数 
- 精准度 
- 散发度

主弹道子弹射出方向 = 主视角角度+后坐力+精准度+散发度

InstantHit Weapon开火流程：武器调用武器对应的开火组件，执行开火逻辑，根据上述弹道计算当前开火朝向，以相机为起点，进行射线检测是否命中物体；若命中，则判断该物体的layer是否为静态场景。若可穿透则以当前命中点为起点，再次做射线检测，直至最大的穿透值结束。

```mermaid
flowchart TD
    A{射程内是否击中<br/>物体}

    A -- 是 --> B[根据距离衰减和穿透衰减<br/>计算并产生伤害]
    A -- 否 --> E[根据连发数计算新<br/>的后座力角度]

    B --> C{是否穿透该物体}

    C -- 是 --> D[穿透数+1]
    C -- 否 --> E

    D --> A

    E --> F[进入下一次射击]
```

3C system：

> 最早由Ubisoft提出

- Character:角色,具有一定的能力或行为,玩家可以进行扮演或观察 
- Camera:相机,玩家通过它观察游戏世界,获得体验感和沉浸感 
- Control:控制,为玩家提供不同方式、不同体验的交互

好的3C系统就是 对 控制硬件输入响应零延迟感，对角色操作灵活，逻辑与玩家预期一致性，角色动作与相机的反馈高度协同，让玩家操作随心所欲,指哪打哪。

Character：FPS里的角色通常分 1P、3P。1P一般只加载两只手的模型，相机模拟角色的眼睛。 3P则显示整个3D模型。

一个完整的3P角色由 模型、贴图、材质组成 ，（动画 + 物理 + 特效 + 音效）

> 可以在设计时让角色本身没有固定的动画资源，让所有动画资源来自所持有的武器，武器把动画带进角色。

角色上的碰撞有三层：1.carry controller：控制角色移动、跳跃等碰撞检测

2.中间层-胶囊体：武器开火时的第一层命中检测

3.各骨骼绑定的Capsule：武器开火的详细部位命中判断检测 （击中手、脚）

逻辑上的角色状态：有走、跑、跳等，依靠动画状态机。

> 优化点：角色移动的“滑步”，可用rudomotion替换locomotion



Camera 要注意的技术要点：

-  渲染顺序 
- FOV 
- 碰撞、位置控制 
- 屏幕效果



- Gameplay 程序：把玩法需求翻译成引擎里的逻辑。
- 引擎程序：负责底层模块、线程与渲染管线的改造；
- 渲染程序：画面质量与性能的平衡
- 网络程序：处理多人同步；
- 工具链程序：做编辑器扩展与构建发布



UE 初始化流程：



运行时 有 三条线程：

1. 游戏线程(Game Thread)： 跑逻辑与Tick。 是总调度，每帧先跑。
2. 渲染线程(Render Thread)：接收游戏线程提交的场景与渲染指令, 生成底层渲染命令;
3. RHI线程：把渲染命令翻译成具体图形API调用

通过命令队列衔接——游戏线程生产、渲染线程消费、RHI 线程落地。



## 与后端对比

| 后端开发             | UE5 Gameplay 开发              |
| -------------------- | ------------------------------ |
| HTTP Request         | 玩家输入、碰撞、游戏事件       |
| Router               | Enhanced Input 输入绑定        |
| Handler / Controller | PlayerController / Character   |
| Service              | ActorComponent / Subsystem     |
| Interface            | UInterface                     |
| Model / Entity       | UObject / UStruct / Actor 状态 |
| 配置文件             | DataAsset / DataTable          |
| Event Bus            | Delegate                       |
| Middleware           | 部分公共逻辑、条件检查         |
| Response             | UI、动画、音效、场景变化       |
| Application Context  | GameInstance / World           |
| Scheduler            | TimerManager / Tick            |



| 后端开发            | 当前 UE Gameplay 开发                  |
| ------------------- | -------------------------------------- |
| HTTP 请求、消息事件 | 输入、生命周期事件、网络回调           |
| Handler             | Character 的**事件入口**               |
| Service             | Combat**Component** 的**业务组织逻辑** |
| Domain Object       | Weapon、Character 等**游戏对象**       |
| Interface           | PlayerInterface                        |
| 业务状态更新        | Actor、Component 属性更新              |
| 消息通知            | Delegate、RepNotify 等                 |
| 返回响应            | 游戏画面、动画、音效、UI 更新          |
| 分布式状态同步      | Server Authority、Replication          |



| 后端与前端开发     | UE 多人游戏开发     |
| ------------------ | ------------------- |
| 后端服务器         | Game Server         |
| 浏览器或 App       | Game Client         |
| 后端业务对象       | 服务器 Actor        |
| 前端状态对象       | 客户端 Actor 副本   |
| WebSocket 状态推送 | Replication         |
| 消息接收回调       | OnRep               |
| 更新页面 UI        | 更新 Mesh、动画、UI |





| 模块     | 常用 API / 知识点                              |
| -------- | ---------------------------------------------- |
| 生命周期 | Constructor、BeginPlay、Tick、EndPlay          |
| 对象创建 | SpawnActor、NewObject、CreateDefaultSubobject  |
| 对象销毁 | Destroy、IsValid、GC                           |
| 对象获取 | GetWorld、GetOwner、GetController              |
| 组件     | FindComponentByClass、SetupAttachment          |
| 类型转换 | Cast、IsA                                      |
| 输入系统 | BindAction、AddMappingContext                  |
| 碰撞检测 | LineTraceSingleByChannel、SweepSingleByChannel |
| 碰撞事件 | OnComponentBeginOverlap、OnComponentHit        |
| 定时器   | SetTimer、ClearTimer                           |
| 事件通信 | AddDynamic、AddUObject、Broadcast              |
| UI       | CreateWidget、AddToViewport                    |
| 反射     | UCLASS、UPROPERTY、UFUNCTION、GENERATED_BODY   |
| 数据容器 | TArray、TMap、TSet                             |
| 对象引用 | TObjectPtr、TWeakObjectPtr、TSoftObjectPtr     |
| 网络同步 | Replicated、RepNotify、RPC、HasAuthority       |
| 数据驱动 | UDataAsset、UDataTable                         |

## Pawn，Actor，Character

`AActor`、`APawn`、`ACharacter` 是三个具有继承关系的类。它们的核心区别在于：**是否能够被 Controller 控制，以及是否内置了角色移动等功能。**

```mermaid
classDiagram
    UObject <|-- AActor
    AActor <|-- APawn
    APawn <|-- ACharacter
    ACharacter <|-- AShooterCharacter

    class AActor {
        世界中的游戏对象
        生命周期
        组件管理
        网络复制能力
    }

    class APawn {
        可被Controller控制
        Possess
        GetController
        IsLocallyControlled
    }

    class ACharacter {
        CapsuleComponent
        SkeletalMeshComponent
        CharacterMovementComponent
        Jump
        Crouch
    }

    class AShooterCharacter {
        Mesh1P
        FirstPersonCamera
        CombatComponent
    }
```

- `AActor` 是能够被放置或生成在游戏世界中的对象的基础类。 (比如 宝箱 、武器 、火把、门)

  > 提供的基础能力包括：
  >
  > - Transform：通过根组件管理位置、旋转、缩放。
  > - Lifecycle：`BeginPlay()`、`Tick()`、`EndPlay()`。
  > - Component：拥有和管理组件。
  > - Replication：支持网络复制。
  > - Spawn / Destroy：运行时生成和销毁。

  > UE 将游戏世界想象成一个舞台（World），其中各种参与游戏运行的对象都可以称为 Actor（演员、行动者）。Pawn 是国际象棋中的兵，引申为被他人操控的棋子；强调的是**被控制的属性**。

-  Pawn 为 **玩家或者 AI 在游戏世界中控制的实体**。 （**可以被控制的 Actor**）（比如 坦克、 飞船、 无人机）

  > 在 Actor 的基础上增加了被 Controller 接管（Possess）的能力。、
  >
  > 一个 Pawn 同一时刻通常由一个 Controller 接管。
  >
  > - 基础 Pawn 并没有提供完整的角色移动实现，通常需自己添加 MovementComponent 或实现移动逻辑。
  >
  > | API                     | 作用                       |
  > | ----------------------- | -------------------------- |
  > | `GetController()`       | 获取控制自己的 Controller  |
  > | `PossessedBy()`         | 被 Controller 接管时的回调 |
  > | `IsLocallyControlled()` | 判断是否由本机控制         |
  > | `AddMovementInput()`    | 添加移动输入               |
  > | `GetControlRotation()`  | 获取控制方向               |

- `ACharacter` 是 UE 专门为具有典型角色移动需求的 Pawn 提供的高级封装。（开发 FPS 角色时通常直接继承 `ACharacter`，不需要从零实现角色移动系统） （比如 FPS 玩家角色、NPC、敌人士兵）

  > **默认提供三个核心组件：**
  >
  > - `CapsuleComponent`：胶囊体碰撞。
  > - `SkeletalMeshComponent`：角色骨骼模型。
  > - `CharacterMovementComponent`：角色移动系统。
  >
  > ```
  > ACharacter
  > ├── CapsuleComponent（根组件）
  > │   └── SkeletalMeshComponent
  > │
  > └── CharacterMovementComponent
  > ```
  >
  > CharacterMovementComponent 已经实现了大量常用功能，包括行走、跳跃、下落、重力、游泳、飞行，以及多人游戏中的移动预测和服务器校正。

**Actor的生命周期：**

```mermaid
flowchart TD
    A["Constructor()<br/>构造对象，设置默认属性"]
    B["BeginPlay()<br/>进入游戏，初始化 Gameplay 逻辑"]
    C["Tick()<br/>游戏运行期间，可每帧执行"]
    D["EndPlay()<br/>离开游戏世界，清理 Gameplay 资源"]
    E["BeginDestroy()<br/>进入 UObject 销毁流程"]
    F["FinishDestroy()<br/>完成对象销毁阶段"]

    A --> B
    B --> C
    C --> C
    C --> D
    D --> E
    E --> F
```







## BP类与C++类

UE5 中，**C++ 类和蓝图类（Blueprint Class，简称 BP 类）并不是两套独立的类体系，而是可以相互继承的。**

在 C++ 中定义 `AWeapon`，然后在 Editor 中创建 `BP_Weapon`，本质上是在创建一个继承自 `AWeapon` 的子类。

- 目的：将**底层功能逻辑与具体游戏内容分离**。

实际上 BP 类由 UE 蓝图系统生成，并不需要你编写对应的 C++ 源文件。

- C++ 类主要负责定义武器的通用属性、行为和功能逻辑。

  定义了：

  - 武器有哪些属性：伤害、弹匣容量、开火间隔。
  - 武器有哪些行为：开火、换弹、挂接。
  - 武器有哪些组件：Mesh 等。
  - 武器如何进行网络同步、命中检测和伤害计算。

  这些功能通常是不同武器所共有的，因此没有必要为每一把武器重新编写。

-  Editor 中，可以基于 `AWeapon` 创建多个蓝图子类，然后分别配置不同的属性和资源。

  ```
  - BP_Rifle  							- BP_Pistol
  - Parent Class: AWeapon    				- Parent Class: AWeapon
  - Damage = 30	    					- Damage = 20
  - MagazineCapacity = 30					- MagazineCapacity = 12
  - FireRate = 0.1						- FireRate = 0.3
  - Mesh = 步枪模型						 - Mesh = 手枪模型
  ```

> 以上几个 BP 类都继承了 `AWeapon` 的 `Fire()`、`Reload()` 等 C++ 功能，但拥有不同的默认属性和资源。
>
> 蓝图还可以配置动画、音效、粒子特效，也可以通过 Event Graph 编写额外的游戏逻辑。
>
> 因此，**BP 不仅仅是一个配置文件，而是一个真正的类。**

| 对比             | C++ 类                     | BP 类                                    |
| ---------------- | -------------------------- | ---------------------------------------- |
| 创建位置         | Rider / Visual Studio      | UE Editor                                |
| 编写方式         | C++ 源代码                 | 可视化节点、属性面板                     |
| 文件格式         | `.h`、`.cpp`               | `.uasset`                                |
| 能否定义属性     | 可以                       | 可以                                     |
| 能否定义函数     | 可以                       | 可以                                     |
| 能否实现游戏逻辑 | 可以                       | 可以                                     |
| 能否继承 C++ 类  | 可以                       | 可以                                     |
| **配置美术资源** | 可以，但相对繁琐           | 非常**方便**                             |
| 执行方式         | 原生机器代码               | 蓝图逻辑通常**由蓝图虚拟机执行**         |
| 常见职责         | **核心系统**、**通用逻辑** | **具体玩法**、**资源配置**、**参数调整** |

C++ 中定义的属性在 BP 中修改，依靠 UE 反射系统。

| 修饰符              | 作用                                         |
| ------------------- | -------------------------------------------- |
| `UPROPERTY`         | 将属性纳入 UE 反射系统                       |
| `EditDefaultsOnly`  | 允许在类的默认属性中编辑                     |
| `BlueprintReadOnly` | 允许蓝图逻辑读取，但不能直接通过蓝图节点赋值 |

注意：在 Content Browser 中创建的 `BP_Rifle` **蓝图资产，定义的是一个类**，而不是游戏世界中的武器实例。

- 同一个 BP 类可以生成多个对象，每个对象拥有独立的运行时状态.
-  **CDO（Class Default Object，类默认对象）**。每个 `UClass` 都有对应的 CDO，用于保存类的默认属性等信息。创建实例时，UE 会利用类的默认数据进行初始化。



```mermaid
flowchart TD
    A["AWeapon<br/>C++ 父类"] -->|继承| B["BP_Rifle<br/>蓝图子类"]
    A -->|继承| C["BP_Pistol<br/>蓝图子类"]
    B -->|SpawnActor| D["Rifle 实例 1"]
    B -->|SpawnActor| E["Rifle 实例 2"]
    C -->|SpawnActor| F["Pistol 实例 1"]
    D --> G["Ammo = 30"]
    E --> H["Ammo = 15"]
    F --> I["Ammo = 12"]
```

| 操作                                  | 是否生成游戏 Actor 实例 |
| ------------------------------------- | ----------------------- |
| 在 Content Browser 创建 BP 类         | 否                      |
| 编译蓝图                              | 否                      |
| 修改 Class Defaults                   | 否                      |
| 将 **BP 拖入关卡**                    | **是**                  |
| 调用 `SpawnActor()`                   | 成功时是                |
| GameMode **自动生成 Default Pawn**    | 是                      |
| 服务器**向客户端复制 Actor**          | **满足复制条件时是**    |
| 将 BP 类添加到 `DefaultWeaponClasses` | 否                      |

| Java 后端开发             | UE5 Gameplay 开发            |
| ------------------------- | ---------------------------- |
| 通用业务基类              | C++ 父类                     |
| 具体业务子类              | BP 子类                      |
| application.yml 配置      | BP Class Defaults 的配置部分 |
| Spring 容器创建 Bean      | UE 创建 UObject 或生成 Actor |
| Java 反射系统             | UE 反射系统                  |
| `Class<? extends Weapon>` | `TSubclassOf<AWeapon>`       |



## 指针选择

`AWeapon*` 和 `TObjectPtr<AWeapon>` 都可以指向一个武器对象，但它们属于不同的指针类型，适用于不同的场景。

**通常，局部变量和函数参数使用原生指针** `AWeapon*`

**长期存储的 UObject 成员变量使用** `TObjectPtr<AWeapon>`**。** （需要在 `CombatComponent` 的生命周期内持续保存武器引用，而不是在某个函数执行结束后就消失）

- `AWeapon*`：C++ 原生指针。  不属于 UE 特有的语法，普通 C++ 就支持。

- `TObjectPtr` 是 UE5 提供的模板类型，专门用于引用 `UObject` 及其子类的对象。它对原生指针进行了封装，使其能够更好地与 UE 的垃圾回收、对象访问追踪等机制配合。使用方式和原生指针基本一致：

  ```cpp
  AWeapon* Weapon = GetWorld()->SpawnActor<AWeapon>(WeaponClass);
  Weapon->Fire();
  
  TObjectPtr<AWeapon> Weapon;
  Weapon->Fire();
  Weapon->Reload();
  // 两者指向的是同一个对象
  ```

两者也可以相互转换：

```cpp
// 原生指针 → TObjectPtr
TObjectPtr<AWeapon> Ptr = RawWeapon;
// TObjectPtr → 原生指针
AWeapon* Weapon = Ptr.Get();
```

- 主要涉及 UE 的垃圾回收机制（Garbage Collection，GC）。UE 中的 `UObject` 对象由引擎管理生命周期。

  注意：**带有** `UPROPERTY()` **的原生指针同样可以被 UE 垃圾回收系统识别**，并不是只有 `TObjectPtr` 才支持 GC。

  优势：

  - 更好地支持 UE5 的增量可达性分析（Incremental Reachability Analysis）。
  - 支持引擎的对象访问追踪机制。
  - 支持部分编辑器环境下的延迟解析机制。
  - 更明确地表达这是一个由 UE 管理的对象引用。

  > `TObjectPtr` 不是 `std::shared_ptr`，不使用引用计数来管理对象生命周期。而且通常需要配合 `UPROPERTY()`，才能作为 GC 可追踪的强引用。

| 指针类型                  | 含义               | 常见使用场景               |
| ------------------------- | ------------------ | -------------------------- |
| `AWeapon*`                | 原生指针           | 局部变量、函数参数、返回值 |
| `TObjectPtr<AWeapon>`     | UE 对象指针        | 持久化**成员变量**         |
| `TWeakObjectPtr<AWeapon>` | 弱对象指针         | 引用对象，但不阻止 GC      |
| `TSoftObjectPtr<AWeapon>` | 软对象引用         | 按需加载资产或对象         |
| `TUniquePtr<T>`           | 独占智能指针       | 非 UObject 对象            |
| `TSharedPtr<T>`           | 共享智能指针       | 非 UObject 对象            |
| `TSubclassOf<AWeapon>`    | 带类型约束的类引用 | 存储武器类，而非武器实例   |

示例：

```cpp
UCLASS()
class FPS_API UCombatComponent : public UActorComponent
{
    GENERATED_BODY()
public:
    // 函数参数：原生指针
    void EquipWeapon(AWeapon* Weapon);

    // 函数返回值：原生指针
    AWeapon* GetEquippedWeapon() const;
private:
    // 成员变量：TObjectPtr
    UPROPERTY()
    TObjectPtr<AWeapon> EquippedWeapon;
    // 成员容器：TObjectPtr
    UPROPERTY()
    TArray<TObjectPtr<AWeapon>> Inventory;
    
    // 类引用：TSubclassOf
    UPROPERTY(EditDefaultsOnly)
    TArray<TSubclassOf<AWeapon>> DefaultWeaponClasses;
};
```



## **有效性检查函数**

- **IsValid()**  ：判断一个 `UObject` 对象是否有效，即对象不为空，并且**没有被标记**为垃圾回收等**无效**状态。

  > UE 有自己的对象生命周期和垃圾回收（Garbage Collection）机制。指针不为空 `nullptr`，不代表对应的 UE 对象仍然处于有效状态。

- **IsA()** : 判断一个对象是否属于指定类或其子类。

  ```CPP
  if (Weapon->IsA<ARifle>())
  {
      // 这是一把步枪
  }
  // --- JAVA
  if (weapon instanceof Rifle) {
  }
  ```

- **check()、ensure()：断言宏机制**

  ```cpp
  check(Weapon != nullptr);
  ```

  > 宏可以利用预处理器获取：
  >
  > | 宏相关信息    | 作用                         |
  > | ------------- | ---------------------------- |
  > | `__FILE__`    | 当前源代码文件               |
  > | `__LINE__`    | 当前代码行号                 |
  > | `#Expression` | 将表达式转换成字符串         |
  > | `#if`         | 根据构建配置控制代码是否编译 |

- **HasAuthority()：网络角色检查机制**

  > 背后并没有进行一次网络请求，也没有向服务器询问权限。
  >
  > 本质上只是读取当前 Actor 的网络状态，并进行枚举值比较。

- **IsValidIndex()：容器边界检查机制**

  

## **回调函数（Callback Function）**

**回调函数就是提前定义好一个函数，将它交给其他代码或框架，在特定事件发生时，由对方调用这个函数。**

- 框架设计思想：**Inversion of Control（控制反转）**

```mermaid
flowchart LR
    A[业务代码] -->|注册或重写| B[框架]
    B -->|事件触发时回调| A
```

普通函数是你主动调用别人，回调函数是你提前告诉别人什么时候需要调用你提供的函数。

- 没有立即执行 `SayHello()`，而是将函数注册到某个系统中，等到特定条件满足时，由系统调用。

> 回调函数并不是一种特殊的函数类型，而是函数的一种使用方式。

回调函数的主要价值在于：

- **解耦（Decoupling）：** 事件系统不需要了解具体业务逻辑。
- **事件驱动（Event-driven）：** 特定事件发生时执行相应逻辑。
- **扩展性（Extensibility）：** 可以注册不同的函数来实现不同的行为。
- **控制反转（Inversion of Control）：** 将函数的调用时机交给其他代码或框架控制。

注意，回调函数不一定是异步的，也不一定涉及多线程。它完全可以同步执行。



| 回调机制           | 注册或定义方式    | 谁负责调用     | 触发时机       |
| ------------------ | ----------------- | -------------- | -------------- |
| Input Callback     | `BindAction()`    | Enhanced Input | 玩家输入       |
| RepNotify          | `ReplicatedUsing` | 网络复制系统   | 属性复制更新   |
| Lifecycle Hook     | `override`        | UE Engine      | 生命周期事件   |
| Delegate           | `Bind` / `Add`    | 委托触发方     | 自定义事件     |
| Timer Callback     | `SetTimer()`      | TimerManager   | 定时器到期     |
| Collision Callback | `AddDynamic()` 等 | 碰撞事件系统   | 碰撞或重叠事件 |

虽然底层实现方式不同，但设计思想是相似的：你提供业务逻辑，其他系统负责在合适的时候调用。



## **Delegate：委托机制**

UE 还提供了一套专门用于回调和事件通知的机制，叫作 Delegate（委托）。

例如，角色死亡时通知其他系统：

```
DECLARE_MULTICAST_DELEGATE(FOnPlayerDeath);
```

定义委托成员：

```
FOnPlayerDeath OnPlayerDeath;
```

注册回调：

```
OnPlayerDeath.AddUObject(
    this,
    &ThisClass::HandlePlayerDeath
);
```

触发事件：

```
OnPlayerDeath.Broadcast();
```

此时，所有绑定到这个多播委托上的有效回调都可以被调用。







## 服务器，客户端

**服务器维护一份权威的游戏世界，每个客户端维护一份属于自己的游戏世界副本。**

- 服务器与客户端运行着相同的游戏代码，但拥有各自独立的游戏对象和运行状态。
- 服务器负责权威游戏逻辑，网络复制负责同步状态，客户端根据同步状态构建自己的游戏表现。

玩家 A 和玩家 B 正在进行多人 FPS 游戏，服务器给玩家 A 生成了一把步枪：

- 从游戏业务角度看，只有一把武器。
- 从程序运行和内存角度看，却存在三个独立的 `AWeapon` 对象实例

> 它们拥有相同的类定义，但存在于不同的游戏世界和内存空间中

**服务器同步的是数据，客户端根据数据执行自己的逻辑**

服务器可以决定玩家 A 拥有什么武器，但每个客户端需要根据自己的视角决定如何显示这把武器。

- **Server RPC**：客户端告诉服务器，我想做什么。 （比如按下 fire）
- **Replication**：服务器告诉客户端，权威状态是什么。
- **OnRep**：客户端收到复制状态后，决定如何处理这些状态  （比如 update HUD弹药）

| 功能                   | 服务器                     | 客户端           |
| ---------------------- | -------------------------- | ---------------- |
| 生成武器               | 权威生成                   | 接收复制         |
| 玩家拥有什么武器       | 权威决定                   | 接收状态         |
| 剩余弹药数量           | 权威管理                   | 显示、可进行预测 |
| 是否命中敌人           | 权威判定                   | 可进行本地预测   |
| 敌人扣多少血           | 权威计算                   | 接收结果         |
| 第一人称或第三人称显示 | 不统一决定所有客户端的表现 | 根据本地情况决定 |
| 摄像机                 | 通常不负责玩家画面         | 本地控制         |
| HUD                    | 提供权威业务数据           | 本地渲染         |
| 动画、音效、特效       | 提供必要的状态或事件       | 本地播放         |

**UE 多人游戏中的 Actor 复制，本质上是在不同机器上维护同一个逻辑 Actor 的多个本地实例，并由服务器同步需要复制的状态。指针只是各自机器访问本地实例的方式。**

```mermaid
flowchart LR
    subgraph Server["Server（独立内存空间）"]
        direction TB
        SI["Inventory<br/>AWeapon* 指针<br/>0x1000"]
        SW["Rifle Actor 实例<br/>地址：0x1000<br/>Ammo = 30<br/>权威实例"]
        SI -->|指向| SW
    end

    subgraph Client["Client（独立内存空间）"]
        direction TB
        CI["Inventory<br/>AWeapon* 指针<br/>0x8000"]
        CW["Rifle Actor 实例<br/>地址：0x8000<br/>Ammo = 30<br/>复制实例"]
        CI -->|指向| CW
    end

    SW -.->|Actor Replication| CW
    SI -.->|属性复制：网络对象标识| CI
```

- 两端的 `Inventory` 都存储指针，分别指向各自内存中的武器实例。
- 网络复制传输的是对象标识和需要同步的属性，而不是内存地址。
- 两个武器实例在物理上是不同的对象，但在游戏逻辑上代表同一把武器。



服务器**本身也是在运行一个 UE 游戏程序**，只不过 Dedicated Server（专用服务器）通常**不负责画面渲染**。

它同样拥有自己的：

- UWorld（游戏世界）
- Character（角色）
- CombatComponent（战斗组件）
- Weapon Actor（武器实例）
- 碰撞检测、物理系统、游戏逻辑
- 网络复制系统

服务器和客户端分别拥有独立的运行时内存。

- Dedicated Server 运行游戏逻辑, 不渲染画面。 （ **在内存中持续运行游戏世界的实时后端服务**）

  ```sh
  客户端输入
      ↓
  网络通信 / RPC
      ↓
  服务器 Gameplay 逻辑
      ↓
  修改内存中的 Actor 状态
      ↓
  Replication
      ↓
  客户端更新游戏世界
  ```

  服务器还会持续运行游戏循环，而不是只有收到请求时才执行逻辑。

- Client 运行游戏逻辑并渲染画面

服务器上的武器对象保存在**服务器进程的 RAM（运行内存）中**，而不是数据库或者硬盘中。

客户端上的武器对象则保存在客户端进程的内存中。

两者是同一个游戏实体对应的不同本地实例。



**游戏对象的存在（Object）和游戏对象的画面渲染（Rendering）是两回事。**

一把武器不仅包含用于展示的 Mesh，还包含大量 Gameplay 数据和逻辑。

- 服务器虽然不需要将武器绘制到屏幕上，但仍然需要使用武器对象中的数据和逻辑。



在 UE5 多人游戏中，**服务器本身就拥有每个玩家对应的 Character Actor，并在自己的游戏世界中维护这些角色的位置、旋转、速度等状态。 **  （游戏服务器通常不需要每次移动都将玩家坐标写入数据库，而是直接更新服务器内存中的角色状态。）

服务器不需要通过画面识别玩家的位置。位置本身就是 Actor 的属性数据。

```mermaid
flowchart TD
    A[玩家按下 W 键]
    B[Enhanced Input]
    C[输入回调函数]
    D["AddMovementInput()"]
    E[CharacterMovementComponent]
    F[客户端预测移动]
    G[发送移动数据给服务器]
    H[服务器模拟并验证移动]
    I[更新服务器角色位置]
    J[同步给其他客户端]
    K[其他客户端更新角色位置]

    A --> B --> C --> D --> E
    E --> F
    E --> G --> H --> I --> J --> K
```

-  **如果客户端和服务器计算的位置不一致呢,** 就涉及 **Server Correction（服务器校正）**

> 对于普通的 `ACharacter` 移动，**绝大部分基础网络移动机制 UE 已经帮你实现了**.
>
> 多人游戏中实现基本的网络移动，不需要自己编写 Socket 通信、坐标同步、客户端预测等底层代码。



## **角色网络角色（Network Role）**

**Authority（权威实例）**
服务器维护的角色，负责最终的游戏状态判定。

**AutonomousProxy（自主代理）**
客户端自己控制的角色，可以接收输入、预测移动，并向服务器发送移动请求。

**SimulatedProxy（模拟代理）**
客户端看到的其他玩家，主要根据服务器同步的数据更新状态。





## Gameplay Framework

Gameplay 指的是游戏的玩法以及玩法相关的运行逻辑，例如角色移动、武器装备、战斗、死亡重生、胜负判定等。

```mermaid
flowchart TD
    UE["Unreal Engine"]
    UE --> A["Rendering 渲染系统"]
    UE --> B["Physics 物理系统"]
    UE --> C["Audio 音频系统"]
    UE --> D["Networking 网络系统"]
    UE --> E["Gameplay 游戏玩法"]
    E --> F["Gameplay Framework"]
    E --> G["Gameplay Ability System"]
    E --> H["项目自定义玩法逻辑"]
```

Gameplay Framework 就是 UE 为游戏玩法开发提供的一套基础框架。

它主要解决以下问题：

- 游戏世界中的对象如何组织？
- 玩家如何控制角色？
- 游戏规则由谁管理？
- 玩家状态和全局游戏状态存储在哪里？
- 游戏对象如何创建、销毁和同步？

好处：

- 框架和普通工具库最大的区别之一是**控制反转（Inversion of Control，IoC）**：不需要主动调用 `BeginPlay()`，UE 会在合适的生命周期阶段自动调用它。

- 不需要自己从零实现游戏对象管理、玩家控制、角色生命周期等基础机制，而是在框架提供的类中编写具体的玩法逻辑。

| 后端开发             | UE Gameplay Framework    | 职责                    |
| -------------------- | ------------------------ | ----------------------- |
| Application Context  | GameInstance（粗略类比） | 应用级生命周期与状态    |
| 业务运行上下文       | World                    | 当前游戏世界            |
| 全局业务规则         | GameMode                 | 游戏规则与流程管理      |
| 全局业务状态         | GameState                | 比赛时间、比分等        |
| 用户会话状态         | PlayerState              | 玩家分数、队伍等        |
| Controller / Handler | PlayerController         | 玩家控制与交互入口      |
| 运行时业务对象       | Actor                    | 游戏世界中的对象        |
| 可控制的业务实体     | Pawn                     | 玩家或 AI 控制的实体    |
| 封装后的领域对象     | Character                | 具有角色移动能力的 Pawn |
| 可复用业务模块       | ActorComponent           | 战斗、背包等功能        |



| 后端开发           | 游戏开发                       |
| ------------------ | ------------------------------ |
| 请求驱动           | 输入、事件、帧更新驱动         |
| HTTP Request       | **Input** / Gameplay **Event** |
| 数据库持久化状态   | 内存中的游戏**世界状态**       |
| 请求与响应         | 持续运行的**游戏循环**         |
| HTTP / WebSocket   | RPC / Replication              |
| 返回 JSON          | **更新游戏状态与表现**         |
| 通常不涉及实时渲染 | 实时渲染与交互                 |











## GAS

GAS（Gameplay Ability System，游戏技能系统）是 UE 提供的一套用于开发**技能、属性、伤害、Buff、Debuff、冷却时间、资源消耗以及多人网络同步**的 Gameplay 框架。

- 它不仅仅用于 RPG 游戏中的技能释放，也适用于 FPS、MOBA、动作游戏等。

核心价值：**将原本分散在各个 Gameplay 类中的战斗逻辑，抽象成一套标准化、可复用、支持网络同步的开发体系。**

六大核心模块：

| 模块                     | 常见简称 | C++ 类                    | 职责                         |
| ------------------------ | -------- | ------------------------- | ---------------------------- |
| Ability System Component | ASC      | `UAbilitySystemComponent` | 管理整个技能系统             |
| Gameplay Ability         | GA       | `UGameplayAbility`        | 定义能够执行什么行为         |
| Gameplay Effect          | GE       | `UGameplayEffect`         | 定义行为产生什么效果         |
| Attribute Set            | AS       | `UAttributeSet`           | 存储角色的数值属性           |
| Gameplay Tag             | Tag      | `FGameplayTag`            | 描述类型、状态和限制条件     |
| Gameplay Cue             | GC       | ``                        | 管理音效、粒子等视觉听觉表现 |

ASC 负责： （一个技能业务的统一管理入口）

- 授予、移除、激活和取消技能。
- 应用和移除 Gameplay Effect。
- 管理 Gameplay Tag 和属性变化通知。
- 处理技能相关的网络复制与预测。

> ASC 初始化时需要传入两个 Actor：
>
> ```
> AbilitySystemComponent->InitAbilityActorInfo(
>     OwnerActor,
>     AvatarActor
> );
> ```
>
> | 概念        | 含义                               |
> | ----------- | ---------------------------------- |
> | OwnerActor  | 技能系统的逻辑宿主                 |
> | AvatarActor | 技能实际作用和执行所依赖的物理实体 |
>
> 通常有两种架构:
>
> | 对比         | ASC 放在 Character                            | ASC 放在 PlayerState                               |
> | ------------ | --------------------------------------------- | -------------------------------------------------- |
> | OwnerActor   | Character                                     | PlayerState                                        |
> | AvatarActor  | Character                                     | Character                                          |
> | ASC 生命周期 | 跟随角色                                      | 跟随 PlayerState                                   |
> | 角色销毁后   | ASC 随之销毁                                  | ASC 可以继续存在                                   |
> | 角色重生     | 重新创建 ASC                                  | 重新绑定 AvatarActor                               |
> | 适用场景     | 入门项目、AI 和不需要跨重生保留技能状态的角色 | 角色死亡重生后仍然保留部分技能和玩家状态的多人游戏 |



Gameplay Ability 表示一个可以被激活、执行和结束的游戏行为。（一个封装了完整业务操作的 Use Case）

每个 Ability 都具有自己的生命周期： （比如 GA_Fire、GA_Reload）

```mermaid
flowchart TD
    A["玩家按下技能键"] --> B["ASC::TryActivateAbility"]
    B --> C{"CanActivateAbility"}
    C -->|不满足条件| D["拒绝激活"]
    C -->|满足条件| E["ActivateAbility"]
    E --> F{"CommitAbility"}
    F -->|失败| G["EndAbility"]
    F -->|成功| H["执行技能逻辑"]
    H --> I["等待动画、事件或任务"]
    I --> J["EndAbility"]
```

Gameplay Effect 用于描述技能对游戏状态产生的影响。

```
GA_Fire
    ├── 执行开火逻辑
    ├── 检测命中目标
    └── 应用 GE_Damage
            └── 目标 Health - 25
```

- GE 主要描述数值和状态变化，通常以数据配置为主
- GA 包含执行流程，通常包含业务逻辑。

持续时间：

- **Instant：瞬时效果**
- **Has Duration：有限持续时间**  （持续五秒的移速加成、技能冷却）
- **Infinite：无限持续时间**  （装备提供的持续属性加成）
-  Period（周期），例如每秒扣除 5 点生命值，持续 10 秒

AS 用于定义和管理游戏中的数值属性。

`FGameplayAttributeData`类型包含：

- `BaseValue`：基础属性值。
- `CurrentValue`：考虑当前生效的属性修改后的数值

Gameplay Tag：

- 传统开发中可能需要定义很多布尔变量：`bool bIsDead;`

- 使用 GAS 后，可以通过标签表达状态，并通过技能配置声明限制条件。 （**声明式（Declarative）设计**：开发者声明技能之间的限制关系，而不是在每个函数中重复编写大量 `if` 判断）

  当角色拥有 `State.Reloading` 标签时，GAS 就可以阻止开火技能的激活。

> Gameplay Tag 本身并不依赖 GAS，但 GAS 大量使用它来管理技能和状态

Gameplay Cue 主要用于处理技能的表现层

- 负责播放粒子特效、音效、受击表现等，并支持 GAS 的网络表现机制。
- 设计思想是将 **Gameplay Logic（游戏逻辑）与 Cosmetic Presentation（视觉听觉表现）分离**。

```mermaid
classDiagram
    direction TB

    class AShooterCharacter {
        +GetAbilitySystemComponent()
        +PossessedBy()
        +OnRep_PlayerState()
    }

    class UAbilitySystemComponent {
        +InitAbilityActorInfo()
        +GiveAbility()
        +TryActivateAbility()
        +ApplyGameplayEffectSpecToTarget()
    }

    class UGameplayAbility {
        +CanActivateAbility()
        +ActivateAbility()
        +CommitAbility()
        +EndAbility()
    }

    class UGameplayEffect {
        DurationPolicy
        Modifiers
        Period
    }

    class UAttributeSet {
        Health
        MaxHealth
        Stamina
        Armor
    }

    class FGameplayTag {
        TagName
    }

    class GameplayCue {
        播放音效
        播放特效
    }

    class IAbilitySystemInterface {
        <<interface>>
        +GetAbilitySystemComponent()
    }

    AShooterCharacter ..|> IAbilitySystemInterface
    AShooterCharacter --> UAbilitySystemComponent : 获取或持有
    UAbilitySystemComponent --> UGameplayAbility : 管理技能
    UAbilitySystemComponent --> UAttributeSet : 管理属性
    UAbilitySystemComponent --> UGameplayEffect : 应用效果
    UGameplayAbility ..> UGameplayEffect : 创建并应用
    UGameplayAbility ..> FGameplayTag : 激活条件
    UGameplayEffect ..> UAttributeSet : 修改属性
    UGameplayEffect ..> FGameplayTag : 状态标签
    UGameplayEffect ..> GameplayCue : 触发表现
```

从零开发流程：

```mermaid
flowchart TD
    A["1. 启用 GAS 插件"] --> B["2. 配置 Build.cs 模块依赖"]
    B --> C["3. 创建 ASC"]
    C --> D["4. 实现 IAbilitySystemInterface"]
    D --> E["5. 创建 AttributeSet"]
    E --> F["6. 初始化 OwnerActor 和 AvatarActor"]
    F --> G["7. 定义 Gameplay Tags"]
    G --> H["8. 创建 Gameplay Ability"]
    H --> I["9. 创建 Gameplay Effect"]
    I --> J["10. 服务器授予技能"]
    J --> K["11. Enhanced Input 绑定技能"]
    K --> L["12. 添加 Gameplay Cue 和 UI"]
    L --> M["13. 多人网络测试"]
```

```sh
Source/FPS/
├── FPS.Build.cs
├── Public/
│   ├── Characters/
│   │   └── ShooterCharacter.h
│   ├── AbilitySystem/
│   │   ├── ShooterAbilitySystemComponent.h
│   │   ├── ShooterAttributeSet.h
│   │   ├── ShooterGameplayTags.h
│   │   └── Abilities/
│   │       ├── GA_Fire.h
│   │       ├── GA_Reload.h
│   │       └── GA_Sprint.h
│   ├── Components/
│   │   └── CombatComponent.h
│   └── Weapons/
│       └── Weapon.h
└── Private/
    └── 对应的 cpp 文件
```

**传统 Gameplay 开发**

Enhanced Input

Character Callback

CombatComponent

Weapon::Fire()

**GAS Gameplay 开发**

Enhanced Input

Character Callback

ASC

GA_Fire

Combat / Weapon

GAS 并不意味着需要删除原来的 CombatComponent 和 Weapon。

| 对比项         | 普通 Gameplay C++ | GAS                  |
| -------------- | ----------------- | -------------------- |
| 学习成本       | 较低              | 较高                 |
| 简单功能开发   | 直接              | 初始化工作较多       |
| 大量技能开发   | 需要自行抽象      | 具有标准框架         |
| Buff 与 Debuff | 自己实现          | 内置效果管理         |
| 技能互斥       | 自己实现          | Gameplay Tag         |
| 冷却与消耗     | 自己实现          | Gameplay Effect      |
| 网络预测       | 自己实现          | 提供技能预测框架     |
| 扩展复杂玩法   | 取决于架构设计    | 更适合技能驱动型玩法 |



## ECS

ECS（Entity Component System，实体组件系统）是一种游戏开发中的**软件架构模式**，主要用于组织游戏对象、数据和行为。

- ECS 不是某个特定游戏引擎，也不是 UE 独有的技术。
- 核心思想：**数据与行为分离，通过组件组合定义实体，通过 System 批量处理实体。**

| 名称      | 中文 | 职责               |
| --------- | ---- | ------------------ |
| Entity    | 实体 | 唯一标识           |
| Component | 组件 | 存储数据           |
| System    | 系统 | 处理数据、执行逻辑 |

- Entity 本身不需要包含移动、攻击、生命值等业务逻辑。（类似数据库中的主键）

- Component 通常只负责存储数据。

  不同 Entity 可以拥有不同的 Component 组合。

- System 负责处理拥有特定组件组合的 Entity。 （例如 MovementSystem 只处理同时具有 Position 和 Velocity 的实体。）

  System 不需要关心 Entity 究竟是玩家、敌人还是子弹；只要拥有它需要的组件，就可以处理。


ECS 可以将需要一起处理的组件数据集中存储，从而提高 CPU Cache 命中率，也更容易进行批量处理和并行计算。

> UE 的传统 Gameplay Framework 采用的是面向对象与组件化相结合的架构。
>
> - 对于普通 FPS 中少量但逻辑复杂的玩家角色，传统 Actor-Component 架构通常更加方便。
>
> UE5 提供了 Mass Entity 框架，用于面向数据的大规模实体处理。（**真正类似 ECS 的框架**）
>
> | ECS          | UE Mass Entity    |
> | ------------ | ----------------- |
> | Entity       | Mass Entity       |
> | Component    | Fragment          |
> | System       | Processor         |
> | Entity Query | Mass Entity Query |
> | 组件组合类型 | Archetype         |
>
> - Mass Entity 适合大规模人群、交通、AI 实体以及大量单位的模拟等场景。 （两种架构可在同一个项目中共存）
