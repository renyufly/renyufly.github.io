---
title: "强化学习RL-<RL导论>笔记"
description: ''
date: "2026-11-12"
updatedDate: "2026-11-13"
language: zh-CN
tags:
  - Reinforcement Learning
  - 读书笔记
categories:
  - Reinforcement Learning
  - 读书笔记
comments: false
---

# Reinforcement Learning: An Introduction 读书笔记

原著公开于：http://incompleteideas.net/book/the-book-2nd.html

Reinforcement Learning: An Introduction  (Richard S. Sutton, Andrew G. Barto)
Second Edition - MIT Press,  2018

```
RL Fundamentals
MDP、Bellman Equation、Value Function

Classical RL
DP、MC、TD、SARSA、Q-Learning

Deep RL
PyTorch、DQN、Function Approximation

Policy Optimization
Policy Gradient、Actor-Critic、GAE、PPO

LLM Reinforcement Learning
RLHF、GRPO、RLVR、Rollout

RL Infrastructure
verl、vLLM、分布式训练、GPU 性能优化
```

```
第一层：RL Algorithm

能够独立推导强化学习公式，从零实现 DQN、Actor-Critic、PPO、GAE、GRPO，理解算法成立的条件及局限性。




第二层：LLM Post-Training

理解 SFT、Reward Model、RLHF、RLVR、DPO，以及从 Rollout 到参数更新的完整数据流和梯度流。




第三层：AI Infra / ML Systems

能够设计分布式 RL 训练系统，分析显存、通信、吞吐、调度、GPU 利用率和 Policy Staleness，并通过 Profiling 定位性能瓶颈
```





## 第一章.强化学习介绍

强化学习（RL）是一种机器学习方法：让智能体（Agent）通过不断尝试动作、观察结果、获得奖励，并从经验中学习如何做出更好的决策。 

在时间步 \(t\)，智能体观察状态 \(S_t\)，选择动作 \(A_t\)，环境返回奖励 \(R_{t+1}\) 和下一个状态 \(S_{t+1}\)。

不断重复这一过程，就产生了经验数据： \[ S_0,A_0,R_1,S_1,A_1,R_2,S_2,\ldots \]

这样的交互序列称为**轨迹（Trajectory）**。

> 没有告诉机器人每个关节在每一时刻应该旋转多少度，而是制定奖励规则：向前移动获得奖励，摔倒受到惩罚，保持平衡获得奖励。
>
> 机器人通过不断尝试，逐渐发现什么样的行为能够带来更好的结果。

强化学习最重要的思想之一：**强化学习不是最大化每一步的即时奖励，而是最大化长期累计奖励的期望。**

- **试错搜索（Trial-and-Error Search）**：智能体需要尝试不同的行为，根据反馈发现哪些行为更好。
- **延迟奖励（Delayed Reward）**：一个动作不仅可能影响当前奖励，还可能影响未来的状态和奖励

| 维度             | 监督学习 SL      | 无监督学习 UL        | 强化学习 RL        |
| ---------------- | ---------------- | -------------------- | ------------------ |
| 学习信号         | 正确标签         | 数据内部结构         | 奖励               |
| 学习目标         | 预测正确答案     | 发现隐藏结构         | 最大化期望回报     |
| 数据来源         | 通常为已有数据集 | 无标签数据           | 交互经验或已有经验 |
| 是否存在延迟反馈 | 通常没有         | 通常没有             | 可以存在           |
| 探索与利用       | 非核心问题       | 非核心问题           | 核心问题           |
| LLM 应用         | SFT              | 自监督预训练相关思想 | 在线 PPO、GRPO     |

> 强化学习不是无监督学习的一种，强化学习的目标是最大化奖励，而无监督学习主要是发现数据结构。

| Exploration（探索）    | Exploitation（利用）                                         |
| ---------------------- | ------------------------------------------------------------ |
| **尝试不熟悉**的动作   | 选择**当前estimated value最好**的动作 - **贪心动作（greedy actions）** |
| 目的是**获得更多信息** | 目的是获得较高奖励                                           |
| 可能暂时损失奖励       | 可能错过真正更好的动作                                       |

> Temperature、随机采样、熵正则化等机制都与探索行为有关

- Agent 与 Environment 持续交互
- Actions 会影响未来的 State
- Agent 必须考虑 Delayed Consequences（延迟后果）：正确决策有时需要 Foresight（预见）或 Planning（规划）
- 环境存在 Uncertainty（不确定性），Agent 需要持续监测环境，并根据实际情况调整行为



强化学习的主要组成要素：

- Agent (智能体)

  > 不要求必须是一个物理实体。一个神经网络、一个软件模块，甚至一个分布式系统的调度器，都可以被抽象成 Agent。

- Environment

- **Policy（策略）**$\pi$ ：定义了智能体的行为方式，即在**某种状态下应该采取什么动作**。分为两种：

  - 确定性策略（Deterministic Policy）：$a=\pi(s)$  给定状态，直接输出一个动作.

  - 随机策略（Stochastic Policy）：给定状态，输出动作的条件概率分布.
  
  > 策略不一定是神经网络，也可以是查找表、数学函数或搜索算法
  
- **Reward** Signal（奖励信号）：环境提供的标量反馈，用于定义强化学习任务的目标。

  > 智能体在时刻 \(t\) 执行动作 \(A_t\)，随后获得奖励 $R_{t+1}$
  >
  > - 如果奖励设计不合理，智能体可能学习到不符合设计者预期的行为

- **Value Function**（价值函数）：从长期来看什么是好的。

   Value：从当前状态出发，**未来预计能够累计获得多少奖励**。

  > 奖励表示即时的好坏，而价值表示长期的好坏。
  >
  > - 价值不仅依赖于状态，还依赖于策略。
  > - 价值函数需要根据大量经验进行估计。

  > 所有强化学习算法中，最重要的组成部分之一，就是如何高效地估计 value。
  >
  > 但解决强化学习问题并不一定必须估计 Value Function；例如：Genetic Algorithms（遗传算法）、Genetic Programming（遗传编程）、Simulated Annealing（模拟退火）可以直接寻找表现较好的策略，而不必计算每个状态或动作的 Value。 [直接搜索 Policy：测试多个完整策略，保留表现较好的策略，并产生新的策略继续搜索]
  >

- **Model** of the Environment（环境模型）：一种模拟环境行为的机制，使 Agent 能够推断环境将如何变化。 给定当前状态和动作，预测下一状态和奖励。

  > 是否使用环境模型进行决策和学习，可以区分两大类方法：
  >
  > 1. **Model-based RL**：预测未来情况，利用模型进行规划（Planning）
  > 2. **Model-free RL**：不依赖环境预测模型，直接利用采集的经验学习
  >
  > > PPO 使用神经网络，仍然属于 Model-free RL；因为 Model-free 中的 Model 特指环境模型

- state（状态）：Agent 当前掌握的环境信息，告诉 Agent 当前情况如何。 state 是策略（Policy）和价值函数（Value Function）的输入，同时也是环境模型（Model）的输入和输出。



| 概念         | 符号           | 本质                                                         |
| ------------ | -------------- | ------------------------------------------------------------ |
| Reward       | \(R_{t+1}\)    | 单步奖励                                                     |
| Return       | \(G_t\)        | 一条轨迹上的累计折扣奖励                                     |
| State Value  | \(v_\pi(s)\)   | 给定状态后的期望回报 （现在处于状态 s ，如果按照策略 $\pi$ 行动，未来预计总共能获得多少奖励） |
| Action Value | \(q_\pi(s,a)\) | 给定状态和动作后的期望回报 （现在处于状态 s ，如果先指定执行动作 $a$，然后按照策略 $\pi$ 行动，未来预计总共能获得多少奖励） |

> State 与 Action Value 区别在于： 有没有指定当前第一步的动作



| RL 概念               | LLM 强化学习中的对应关系            |
| --------------------- | ----------------------------------- |
| Agent                 | LLM Actor                           |
| Environment           | 文本生成与任务反馈机制              |
| State \(s_t\)         | Prompt + 已生成的 Tokens            |
| Action \(a_t\)        | 下一个 Token                        |
| Policy \(\pi_\theta\) | LLM 的 Token 概率分布               |
| Reward                | Reward Model 或 Verifier 提供的反馈 |
| Trajectory            | 一次完整生成过程                    |
| Rollout               | 使用当前或采样策略生成经验          |
| Value Function        | 对当前文本前缀未来回报的估计        |
| Policy Optimization   | PPO、GRPO 等算法                    |
| Episode               | 一次完整的回答生成任务              |





强化学习区别于其他学习的最重要特征：它使用的训练信息是对已经采取的动作进行**评价（evaluative feedback）**，而不是通过给出正确动作来进行**指导（instructive feedback）**。使得强化学习需要主动探索（active exploration），即明确地寻找好的行为方式。

> 评价性反馈只能告诉我们已经采取的动作有多好，不能告诉这个动作是否是 最好 或 最差的。

不涉及情境关联的环境被称为**非关联性环境（nonassociative setting）**：智能体 Agent 不需要学习如何在多种不同的情境下采取行动。

非关联任务（nonassociative tasks）：不需要将不同的动作与不同的情境联系起来。在这些任务中，如果问题是平稳的，学习者就尝试找到一个最优动作；如果问题是非平稳的，学习者就尝试跟踪随时间变化的最优动作。



## 第二章.Multi-armed Bandits 多臂赌博机

> 名字来源于赌场里的老虎机（Slot Machine）: 传统老虎机有一个操作手柄（Arm），玩家拉动手柄后，机器会随机给出奖励。 它被称为 One-Armed Bandit（独臂强盗）— 因为老虎机通常让赌场赚钱、玩家输钱。
>
> Multi-Armed Bandit 可以想象为有多个手柄的老虎机，每个手柄对应不同的奖励概率或奖励分布。玩家不知道哪个手柄最好，只能通过不断尝试来学习。

Reinforcement Learning（强化学习）中，Multi-Armed Bandit 是一种简化的序贯决策问题。

假设有 $k$ 个动作：$A=\{1,2,\ldots,k\}$ ，每个动作都有一个未知的真实价值：$q_*(a)=\mathbb E[R_t\mid A_t=a]$

其中：

- $A_t$：在时间 $t$ 选择的动作。

- $R_t$：选择动作后获得的奖励。

- $q_*(a)$：动作 $a$ 的真实期望奖励。

  > $q_*(a)$ 不是某一次选择动作 $a$ 得到的奖励，而是**多次选择这个动作时，奖励的理论平均值**。 每次的奖励可能不同，但长期平均值趋向一个值。

- $Q_t(a)$ ：根据目前的信息得到的估计。目的是 $Q_t(a)\longrightarrow q_*(a)$

智能体（Agent）的目标是：

反复地从 $k$ 个不同的选项（Action）中做出选择，在某段时间内，使获得的**期望总奖励最大化**。

> 只选择当前估计看起来最好的动作，不一定能获得最大的长期总奖励。为了发现真正更好的动作，智能体必须在探索与利用之间进行权衡。

> 经典 Multi-Armed Bandit 不考虑状态转移。动作只影响当前获得的奖励，不会改变下一步所处的环境状态。
>
> 假设每个动作的奖励来自一个平稳 （stationary）概率分布：同一个动作的奖励分布不会随着时间变化。

必要元素：

- Arm（臂）原指老虎机上的操作手柄，在强化学习 中则表示 一个可以选择的动作（Action）
- Action：选择某个 Arm 的行为
- Reward：选择后获得的奖励
- Action Value（动作价值）：选择某个action后，预期能够获得多少奖励 value

| True Action Value | Estimated Action Value     |
| ----------------- | -------------------------- |
| $q_*(a)$          | $Q_t(a)$                   |
| 真正的期望奖励    | 根据过去观察估计的平均奖励 |
| 通常未知          | 可以通过数据计算           |

**动作价值方法（action-value methods）**：如何估计Action的价值 $Q_t(a)$，以及如何利用这些估计值来决定选择哪个Action。

估计action value的方法：

**样本平均法（sample-average method）**：每个估计值都是相关奖励样本的平均值
$$
Q_t(a)= \frac{\text{在时间 }t\text{ 之前选择 }a\text{ 所获得的奖励总和}} {\text{在时间 }t\text{ 之前选择 }a\text{ 的次数}} = \frac{\displaystyle\sum_{i=1}^{t-1}R_i\cdot\mathbb{1}_{A_i=a}} {\displaystyle\sum_{i=1}^{t-1}\mathbb{1}_{A_i=a}}
$$
其中，指示函数 $\mathbb{1}_{A_i=a}$ 表示：如果条件 $A_i=a$ 为真，其值为 1；否则为 0。

如果分母为零，那么将 $Q_t(a)$ 定义为某个默认值，例如 0。

注意：只使用时间步 t **之前**的数据，不包含第 t 步尚未获得的奖励。

> 适用于**平稳赌博机问题（stationary bandit problems）**，奖励的概率分布不会随着时间变化的问题

增量式实现来优化  $Q_t(a)$ 的计算过程：用 $R_i$ 表示第 $i$ 次选择这个动作后获得的奖励，用 $Q_n$ 表示该动作已经被选择 $n-1$ 次之后的价值估计：   ($Q_n$ 是在处理第 $n$ 个奖励**之前**的估计)
$$
Q_n=\frac{R_1+R_2+\cdots+R_{n-1}}{n-1} =\frac{1}{n-1}\sum_{i=1}^{n-1}R_i \\
=> Q_{n+1}=Q_n+\frac{1}{n}[R_n-Q_n]
$$
即使 $n=1$，这个公式也成立。都有： $Q_2=R_1$ 。 $\frac{1}{n}$ 是 步长参数（step-size parameter），一般 用 $\alpha_t(a)$ 表示。

更一般的更新形式： $\text{Target}-\text{OldEstimate}$ 为估计误差
$$
\text{NewEstimate} = \text{OldEstimate} + \alpha \left[ \text{ Target}-\text{OldEstimate} \right]
$$


几种Action Selection 规则：

- **Greedy** 选择： $A_t=\arg\max_a Q_t(a)$。 其中，$\arg\max_a$ 表示使后面表达式取得最大值的动作 $a$。如果出现相同值，则可任选一个。  选择具有最高估计价值的动作。

  > 始终利用当前已有的知识，以最大化即时奖励。它完全不会花时间尝试那些看起来较差的动作，去判断它们实际上是否可能更好

- **ε-greedy** methods：大多数时候采取贪心行为，但偶尔进行随机探索。以一个很小的概率 $\varepsilon$，不根据动作价值估计，而是从所有动作中以相同的概率随机选择一个动作。

  > 选择最优动作的概率最终会收敛到一个大于 $1-\varepsilon$ 的值，也就是，接近于确定地选择最优动作。但只是**渐近保证（asymptotic guarantees）**。
  >
  > ε 是进入随机探索分支的概率，不一定是最终选择非贪心动作的概率。因为在随机探索时，所有动作都有可能被选中，包括贪心动作本身。

  > ε-贪心动作选择会强制尝试非贪心动作，但这种尝试是**不加区分的**
  >
  > 更好的做法是，根据非贪心动作实际上成为最优动作的潜力来选择它们。

- **UCB: Upper-Confidence-Bound Action Selection**（置信上界动作选择）：公式中的平方根项可以看作对动作 $a$ 的价值估计的不确定性或方差的一种度量。因此，实际上是在最大化一个可以理解为动作 $a$ 的真实价值可能达到的**上界**的量，其中参数 $c$ 控制置信水平。每当动作 $a$ 被选择一次，我们就认为它的不确定性有所降低。  UCB 不会盲目探索，而是更倾向于探索那些**可能成为最优动作、但目前证据还不充分**的动作。

  同时考虑：

  - 当前价值高不高 $Q_t(a)$
  - 对这个价值有多不确定：$c\sqrt{\ln t/N_t(a)}$

  最终所有动作都会被选择；不过 估计价值较低或已被频繁选择的动作，其被选择的频率会随时间推移而降低。
  $$
  A_t=\arg\max_a\left[ Q_t(a)+c\sqrt{\frac{\ln t}{N_t(a)}}  \right]
  $$

其中：

- $\ln t$ 表示 $t$ 的自然对数。  一个长期没有被尝试的动作，会逐渐重新获得探索吸引力。
- $N_t(a)$ 表示在时间步 $t$ 之前，动作 $a$ 已经被选择的次数。
- $c>0$ 是一个控制探索程度的参数。 $c$ 较大：更重视不确定性，探索更多； $c$ 较小：更重视当前价值估计，利用更多。

如果 $N_t(a)=0$，那么我们将动作 $a$ 视为一个使表达式取得最大值的动作。

> UBC 存在的问题：难以处理非平稳问题；难以处理大规模状态空间。

- **Gradient Bandit Algorithms**（梯度赌博机算法）：不再先估计动作价值 $Q_t(a)$，**而是直接学习每个动作被选择的概率。**

  考虑为每个动作 $a$ 学习一个 偏好分数（preference）：$ H_t(a)\in\mathbb R $ ， 偏好值 H 越大，该动作被选择的频率就越高。但并不表示预期奖励。 **算法学习的是动作之间的相对偏好**。

  动作选择概率由 **softmax 分布**（也称 Gibbs 分布或 Boltzmann 分布）决定：
  $$
  \large \Pr\{A_t=a\} = \frac{e^{H_t(a)}}{\sum_{b=1}^{k}e^{H_t(b)}} =\pi_t(a)
  $$

其中，

- $ \pi_t(a) $表示在时间步 $t$ 选择动作 $a$ 的概率。
- 初始时，所有动作的偏好值都相同 $ H_1(a)=0,\qquad \forall a $ ，因此，所有动作最初被选择的概率也相同。

  每个时间步，选择动作 $A_t$ 并获得奖励 $R_t$ 后：

  - 对于**本次选择的动作**：$H_{t+1}(A_t) = H_t(A_t) + \alpha(R_t-\bar R_t) [1-\pi_t(A_t)]$
  - 对于**其他未选择的动作**：$H_{t+1}(a) = H_t(a) - \alpha(R_t-\bar R_t)\pi_t(a), \quad a\ne A_t$
  

其中：
- $\alpha>0$ 是步长参数；
- $\bar R_t\in\mathbb R$ 是时间步 $t$ 之前获得的奖励的平均值；如果当前奖励高于基线$\bar R_t$ ，则未来选择 $A_t$ 的概率就会增加。

> 梯度赌博机算法 可被视为梯度上升的随机近似。因此，该算法属于随机梯度上升。



一个简单的赌博机算法（A simple bandit algorithm）：使用增量式计算的样本平均值来估计动作价值，并使用 $\varepsilon$-贪心方法选择动作

```sh
# 初始化，对每个动作 a = 1, ..., k：
    Q(a) ← 0
    N(a) ← 0

# 不断重复：
    以概率 1 - ε：
        A ← argmax_a Q(a)（并列时随机选择）
    以概率 ε：
        A ← 从所有动作中随机选择

    R ← bandit(A)
    N(A) ← N(A) + 1
    Q(A) ← Q(A) + [R - Q(A)] / N(A)
```

> 这一步只选择了动作 $A$，因此也只观察到了动作 $A$的奖励。对于没有被选择的其他动作，我们没有获得新的奖励信息，所以它们的样本平均估计保持不变。

针对 非平稳的（nonstationary）强化学习问题，让最近获得的奖励比很久以前的奖励拥有更大的权重：

**固定步长法** — 估计action value：使用一个固定的步长参数（constant step-size parameter）
$$
Q_{n+1}=Q_n+\alpha[R_n-Q_n]
\\ => Q_{n+1} =(1-\alpha)^nQ_1+ \sum_{i=1}^{n}\alpha(1-\alpha)^{n-i}R_i
$$
其中，步长参数 $\alpha\in(0,1]$ 是一个常数。

使用固定步长后，$Q_{n+1}$ 实际上是过去奖励和初始估计值 $Q_1$ 的一个**加权平均值**。

这种方法有时称为**指数近因加权平均（exponential recency-weighted average）**：由于 $1-\alpha$ 小于 1，随着中间间隔的奖励数量增加，分配给 $R_i$ 的权重会逐渐减小。事实上，权重会随着指数 $n-i$ 的增加而**指数衰减**。

如果 $1-\alpha=0$，那么所有权重都会分配给最新奖励 $R_n$，这里采用 $0^0=1$ 的约定。

> 令 $\alpha_n(a)$ 表示在第 $n$ 次选择动作 $a$ 后，处理相应奖励时使用的步长参数。
>
> 如果选择：$\alpha_n(a)=\frac1n$ ，就得到了样本平均法
>
> 如果 $\alpha_n(a)= \alpha$ ， 就是 固定步长法

- $\alpha$ 较大 ：对新奖励反应快，但容易受到随机噪声干扰，估计波动更大
- $\alpha$ 较小 ：估计较平滑，但对真实价值变化的反应较慢



初始化方法 (Initialization)：

Optimistic Initial Values（乐观初始值）：即使始终使用 Greedy 动作选择，也可以通过设置较高的初始action value $Q_1(a)$，让 Agent 主动探索。 

因为 无论最初选择哪个动作，获得的奖励通常都会低于其初始估计值。agent 对得到的奖励感到“失望”，于是转而选择其他动作。结果就是，在价值估计收敛之前，所有动作都会被尝试多次。

> 是一种简单的技巧，在平稳问题中可能相当有效，但它远远算不上是一种普遍适用的探索方法。
>
> 任何特别强调初始条件的方法，都不太可能适用于一般的非平稳问题。**时间的起点只有一次，因此我们不应该过分关注它。**



**Associative Search (Contextual Bandits)（关联搜索 / 上下文赌博机）**

之前的多臂赌博机研究：面对同一组动作，应该选择哪个动作才能获得更高的奖励。

现在，如果不同情境下的最优动作不同，Agent 应该如何根据当前情境选择动作。

在一般的强化学习任务中，存在不止一种情境，而学习目标是学到一个策略（policy）：它是一个从情境到相应最优动作的映射。

关联搜索任务（associative search task）通常被称为 **Contextual Bandits（上下文赌博机）**，处于普通 $k$ 臂赌博机问题和完整强化学习问题之间。

既需要学习一个策略，又每次动作只影响即时奖励（immediate reward）。

> 如果 当前动作 影响 未来的状态和奖励，就得到了完整的强化学习问题。

在 Contextual Bandit 中，**同一个动作在不同情境下可能有不同的价值**。

> 同一组动作，不同情境下有不同的最优选择。
>
> 根据情境选择动作，动作只影响当前奖励。

因此，需要考虑：
$$
Q(s,a)
$$
其中：

- $s$：当前情境（context）；
- $a$：可选择的动作；
- $Q(s,a)$：在情境 $s$ 下选择动作 $a$ 的预期奖励。

策略变成：$\pi(a\mid s)$   。它表示在情境 $s$ 下选择动作 $a$ 的概率。



## 第三章.**有限马尔可夫决策过程（Finite Markov Decision Processes）**

> **将强化学习问题严格地数学化，以及如何定义一个最优决策**

马尔可夫决策过程（Markov Decision Process, MDP）：用来严格描述这种序列决策问题的数学框架。

> 机器人需要知道自己在哪里、可以向哪里移动、移动后会发生什么、能获得多少奖励，以及什么时候结束任务。这些问题共同构成了强化学习的环境描述。

MDP 表示为五元组：
$$
\boxed{\mathcal M=(\mathcal S,\mathcal A,P,R,\gamma)}
$$

| 符号           | 英文                | 含义         |
| -------------- | ------------------- | ------------ |
| \(\mathcal S\) | State Space         | 状态空间     |
| \(\mathcal A\) | Action Space        | 动作空间     |
| \(P\)          | Transition Dynamics | 状态转移规律 |
| \(R\)          | Reward Function     | 奖励机制     |
| \(\gamma\)     | Discount Factor     | 折扣因子     |

- Finite MDP 中的 Finite，指状态、动作和奖励的**取值集合都是有限**的



**Markov Property：马尔可夫性质**

如果当前状态已经包含了预测未来所需要的信息，那么就不需要额外知道过去的完整历史。

> **历史中与未来有关的信息已经被当前状态充分表示。**

如果定义历史： $H_t=(S_0,A_0,R_1,\ldots,S_t)$， 那么：
$$
\begin{aligned}
&P(S_{t+1}=s',R_{t+1}=r\mid H_t,A_t=a)\\
&=P(S_{t+1}=s',R_{t+1}=r\mid S_t=s,A_t=a)
\end{aligned}
$$

- 给定当前状态与动作, 不再需要额外的历史信息

如果智能体无法直接观察完整状态，就可能形成 部分可观测马尔可夫决策过程（Partially Observable MDP, POMDP）

> 例如 机器人只有摄像头图像，没有速度信息；单帧图像可能不足以构成 Markov State。因此 DQN 使用连续多帧图像作为输入



描述环境的动力学（Dynamics）：
$$
\boxed{ p(s',r\mid s,a) =P(S_{t+1}=s',R_{t+1}=r\mid S_t=s,A_t=a) }
$$

- 如果我们只关心下一状态，不关心奖励，就对奖励求和，即边缘化（Marginalization）：
  $$
   \boxed{ p(s'\mid s,a)=\sum_r p(s',r\mid s,a) } \tag{3.4} 
  $$
  

- 如果我们关心当前动作的期望即时奖励：
  $$
  \boxed{ r(s,a)=\sum_{s',r}r\,p(s',r\mid s,a) } \tag{3.5}
  $$

给定下一状态时的条件期望奖励：
$$
 r(s,a,s')= \frac{\sum_r r\,p(s',r\mid s,a)} {p(s'\mid s,a)} 
$$

- \(p(s',r\mid s,a)\)：环境决定结果的概率。 
- \(\pi(a\mid s)\)：智能体选择动作的概率。   （RL的优化对象）



奖励假设（Reward Hypothesis）：智能体的目标可以通过**最大化累计标量奖励的期望**来表达。

> **Cumulative：** 优化的是累计奖励，而非单步奖励

 **Reward 应描述目标，而不是指定实现方法**

> 例如 训练下棋，就直接规定 reward为 胜利 + 1，失败 -1.  而不是规定 吃子会怎样、进攻会怎样。
>
> 合理的奖励塑形（Reward Shaping）可以加速学习，但不合理的奖励塑形可能改变原始优化目标.

- 奖励函数是我们定义的优化目标，但它不一定完整代表人类真正想要的目标



| 类型             | Episodic Task            | Continuing Task            |
| ---------------- | ------------------------ | -------------------------- |
| 中文             | 回合式任务               | 持续式任务                 |
| 是否存在自然终点 | 有                       | 不一定有                   |
| 示例             | 下棋、迷宫、LLM 单次回答 | 持续机器人控制、服务器调度 |
| 时间范围         | 有限回合                 | **持续运行**               |

- 一次完整的交互过程称为回合（Episode）：

  $S_0,A_0,R_1,\ldots,S_T$ ，  其中 \(S_T\) 是终止状态（Terminal State）



对于有限回合任务，可以直接定义累计奖励：
$$
G_t=R_{t+1}+R_{t+2}+\cdots+R_T \tag{3.7}
$$


对于持续式任务：
$$
G_t=\sum_{k=0}^{\infty}\gamma^kR_{t+k+1}  = R_{t+1}+\gamma R_{t+2} +\gamma^2R_{t+3}+\cdots \\

=R_{t+1}+\gamma G_{t+1}
$$

- 折扣因子：\[ 0\leq\gamma\leq1 \]

  当 \(\gamma=0\) 时，智能体只关心下一次即时奖励。

  当 \(\gamma\) 接近 1 时，较远的未来奖励也具有较高权重

- 对于持续式任务，若奖励有界且 \(\gamma<1\)，无限折扣回报一定是有限的。

- 反向递归计算累计奖励。

假设任务已经结束，我们可以让终止状态之后的所有状态仍然是终止状态，并且后续奖励永远为 0：

有限回合的回报也可以使用无限求和形式表示：\[ G_t=\sum_{k=0}^{\infty}\gamma^kR_{t+k+1} \]

统一写为：
$$
G_t=\sum_{k=t+1}^{T}\gamma^{k-t-1}R_k
$$

- 其中 \(T\) 可以是有限值或无穷大，具体取决于任务。



价值函数：

1. 评价一个策略的好坏

   > **Policy：策略** \[ \boxed{\pi(a\mid s)=P(A_t=a\mid S_t=s)} \]
   >
   > - 强化学习的学习过程，本质上就是通过经验改善策略

2. 判断某个状态下哪个动作更好

**State-value Function：状态价值函数**：
$$
\boxed{ v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s] }  = \mathbb E_\pi\left[ \sum_{k=0}^{\infty}\gamma^kR_{t+k+1} \mid S_t=s \right]
$$

- 从状态 \(s\) 出发，之后始终按照策略 \(\pi\) 行动，平均能够获得多少累计折扣奖励.
- 期望来自两个方面：  (即使状态相同，实际产生的回报也可能不同)
  - 策略可能是随机的，智能体会选择不同动作。
  - 环境可能是随机的，相同动作也可能产生不同结果
- 价值 v 是所有可能回报的期望，不是某一次采样的回报.

\[ G_t\neq v_\pi(S_t) \]  一般情况下，两者并不相等。前者是随机回报，后者是给定状态与策略后的期望

**Action-value Function：动作价值函数**：
$$
\boxed{ q_\pi(s,a)= \mathbb E_\pi[G_t\mid S_t=s,A_t=a] }
$$

- 不仅固定当前状态，还固定第一个动作
- 从状态 \(s\) 出发，第一步执行动作 \(a\)，之后按照策略 \(\pi\) 行动，预期能获得多少回报


$$
\boxed{ v_\pi(s)=\sum_a\pi(a\mid s)q_\pi(s,a) } = \mathbb E_{a\sim\pi(\cdot\mid s)}[q_\pi(s,a)] 
$$


优势函数（Advantage Function）：
$$
\boxed{ A_\pi(s,a)=q_\pi(s,a)-v_\pi(s) }
$$

- 表示某个动作相比当前策略的平均表现好多少



**Bellman Expectation Equation：贝尔曼期望方程**

状态价值函数的贝尔曼期望方程（Bellman Expectation Equation）：
$$
\boxed{
\begin{aligned}
v_\pi(s)=
\sum_a\pi(a\mid s)
\sum_{s',r}p(s',r\mid s,a)
[r+\gamma v_\pi(s')]
\end{aligned}
}
\tag{3.14}
$$
\(\pi(a|s)\)

**策略**

智能体选择动作 a 的概率

\(p(s',r|s,a)\)

**环境动力学**

环境产生下一状态与奖励的概率

\(r\)

**即时奖励**

当前动作带来的直接反馈

\(\gamma v_\pi(s')\)

**未来价值**

从下一状态开始的折扣期望回报

> 推导过程：
> $$
> v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s]
> =
> \mathbb E_\pi[
> R_{t+1}+\gamma G_{t+1}\mid S_t=s]
> \\
> 
> 
> =\sum_a\pi(a\mid s)
> \mathbb E_\pi[
> R_{t+1}+\gamma G_{t+1}
> \mid S_t=s,A_t=a]
> \\
> 
> \begin{aligned}
> =&\sum_a\pi(a\mid s)
> \sum_{s',r}p(s',r\mid s,a)
> \cdot\mathbb E_\pi[
> r+\gamma G_{t+1}
> \mid s,a,s',r]
> \end{aligned}
> \\
> 
> \begin{aligned}
> =&\sum_a\pi(a\mid s)
> \sum_{s',r}p(s',r\mid s,a)
> \cdot[r+\gamma\mathbb E_\pi[
> G_{t+1}\mid s,a,s',r]]
> \end{aligned}
> \\
> 
> \begin{aligned}
> \mathbb E_\pi[G_{t+1}\mid s,a,s',r]
> &=\mathbb E_\pi[G_{t+1}\mid S_{t+1}=s']
> =v_\pi(s')
> \end{aligned}
> 
> 
> $$
> 

Bellman 方程本质上是一个递归一致性条件（Recursive Consistency Condition）。

如果某个价值函数是真实的 \(v_\pi\)，那么它必须满足这个方程。

但 Bellman 方程本身不是具体的学习算法。如何求解它，才是后面 DP、TD 等算法需要解决的问题。



**如何定义策略的好坏？**

策略之间的偏序关系：

\[ \pi\geq\pi' \iff v_\pi(s)\geq v_{\pi'}(s),\quad\forall s\in\mathcal S \]

如果策略 \(\pi\) 在所有状态下都不比策略 \(\pi'\) 差，就认为 \(\pi\) 至少和 \(\pi'\) 一样好

- 对于有限折扣 MDP，存在至少一个最优策略 \(\pi_*\)。

最优状态价值函数（Optimal State-value Function）：
$$
\boxed{v_*(s)=\max_\pi v_\pi(s)}
$$
最优动作价值函数（Optimal Action-value Function）：
$$
\boxed{q_*(s,a)=\max_\pi q_\pi(s,a)}
$$

- \[ q_*(s,a) \]  并不表示第一步必须选择最优动作，而是第一步固定执行 \(a\)，之后按照最优策略行动所能获得的期望回报。

**最优 V 与最优 Q 的关系**:
$$
\boxed{v_*(s)=\max_a q_*(s,a)}
$$

| 普通价值函数      | 最优价值函数     |
| ----------------- | ---------------- |
| 按照给定策略行动  | 按照最优策略行动 |
| 对动作求加权平均  | 对动作取最大值   |
| Expectation       | Maximization     |
| Policy Evaluation | Optimal Control  |



 **Bellman Optimality Equation：贝尔曼最优方程**

V 函数的 Bellman 最优方程：
$$
\boxed{
v_*(s)=\max_a\sum_{s',r}
p(s',r\mid s,a)[r+\gamma v_*(s')]
}
$$
Q函数：
$$
\boxed{
\begin{aligned}
q_*(s,a)=\sum_{s',r}p(s',r\mid s,a)
[r+\gamma\max_{a'}q_*(s',a')]
\end{aligned}
}
$$


**已知 V* 或 Q*，如何获得最优策略**

已经知道 \(q_*(s,a)\)，直接贪心选择：

\[ \boxed{ \pi_*(s)\in\arg\max_a q_*(s,a) } \]

如果有多个动作并列最优，选择其中任何一个都可以。

如果只知道 \(v_*(s)\)，则通常需要环境模型进行一步前瞻：

\[ \pi_*(s)\in\arg\max_a \sum_{s',r}p(s',r\mid s,a) [r+\gamma v_*(s')] \]

因此：

| 已知信息     | 如何选择最优动作             |
| ------------ | ---------------------------- |
| \(v_*(s)\)   | 通常需要环境模型进行一步前瞻 |
| \(q_*(s,a)\) | 直接对动作价值取 argmax      |



Bellman 方程（贝尔曼方程）最核心的作用，就是**把一个复杂的长期决策问题，拆解成一个个简单的短期决策问题。**

\[ \boxed{\text{当前价值}=\text{即时奖励}+\text{未来价值}} \]

- 不需要每次都从头预测整个未来，而是可以利用下一状态的价值，判断当前状态和动作的价值
- **Bellman 方程为智能体提供了评价长期收益的数学依据**
- Bellman 方程不是一个学习算法，而是价值函数应该满足的数学关系。
  - 方程定义了正确答案应该满足什么条件，而求解方程的方法可以有很多种.
  - 不同算法使用不同的方法估计和逼近这些价值函数。

> 反向递归（Recursion）的思想：
>
> 起点A的价值, 传统思维是计算完整路径上的所有奖励: V(A) = −1 − 1 + 99 = 97
>
> 但假设你已经知道 B 的价值是 98，那么根本不需要重新计算 B 之后的所有路径：
>
> V(D) = 0  （ $V(s)$ 算的是“未来还能拿多少分”，而终点后一局游戏（Episode）已经彻底结束，不会再有任何未来的时间步）
>
> V(C) = 99 + V(D) = 99
>
> V(B) = −1 + V(C) = 98 
>
> V(A) = −1 + V(B) = 97 

假设一个机器人距离终点有 1000 步。

如果没有利用递归关系，每次评价一个位置，都可能需要重新计算大量未来路径。

而利用 Bellman 方程，只需要知道：

- 当前执行动作能够获得多少奖励。
- 执行动作后到达什么状态。
- 下一状态的价值是多少。

就可以更新当前状态的价值估计。

当然，最开始我们也不知道下一状态的价值是多少：

**先初始化价值，再通过不断迭代，让奖励信息逐渐反向传播（从终点往回）。**



- Bellman Expectation Equation（贝尔曼期望方程）：按照现在的策略行动，我未来能获得多少收益？

  > 假设你有 60% 的概率选择 A（$Q(s,A)=28$），40% 的概率选择 B （$Q(s,B)=85$）。
  >
  > 那么当前策略的价值就是：
  >
  > \[ v_\pi(s)=0.6\times28+0.4\times85=50.8 \]
  >
  > 它的作用是评价策略（Policy Evaluation）

- Bellman Optimality Equation（贝尔曼最优方程）：如果我以后始终做出最优决策，能够获得多少收益？

  > 如果前面计算出的 28 和 85 已经是最优动作价值，那么：
  >
  > \[ v_*(s)=\max(28,85)=85 \]
  >
  > 它的作用是刻画最优价值，为寻找最优策略提供依据

| 对比       | Bellman 期望方程  | Bellman 最优方程                 |
| ---------- | ----------------- | -------------------------------- |
| 目的       | 评价策略          | 寻找最优价值                     |
| 关心的问题 | 当前策略有多好？  | 最好的策略能有多好？             |
| 动作处理   | 加权平均          | 取最大值                         |
| 后续应用   | TD、SARSA、Critic | Value Iteration、Q-Learning、DQN |







## PPO





## GRPO

GRPO（Group Relative Policy Optimization，组相对策略优化）**不需要像传统 PPO 那样额外训练一个庞大的 Critic（价值模型），而是针对同一个问题让模型采样生成一组回答（例如 `num_generations=8`），通过你定义的**奖励函数（Reward Functions）给每个回答打分，再计算组内相对优势（组内均值与标准差归一化）来直接更新策略模型，从而大幅节省显存并激发出模型的长链思维（CoT）推理能力。
