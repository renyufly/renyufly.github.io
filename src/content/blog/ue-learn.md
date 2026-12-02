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
