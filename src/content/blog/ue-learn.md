---
title: "游戏客户端入门"
description: ''
date: "2026-09-24"
updatedDate: "2026-09-24"
language: zh-CN
tags:
  - UE
  - Game
categories:
  - UE
  - Game
comments: false
---

# 游戏客户端入门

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
