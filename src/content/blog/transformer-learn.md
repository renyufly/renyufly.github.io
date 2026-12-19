---
title: "Transformer&LLM基础"
description: ''
date: "2026-12-02"
updatedDate: "2026-12-02"
language: zh-CN
tags:
  - LLM
categories:
  - LLM
comments: false
---

# Transformer&LLM基础

Transformer 是一种以 Attention（注意力机制）为核心的神经网络架构

核心任务是：**根据已有的 Token 序列，预测下一个 Token 的概率分布**

可以表示为： $P(x_{t+1}\mid x_1,x_2,\ldots,x_t)$

其中 $x_1,\ldots,x_t$ 是已经存在的 Token，$x_{t+1}$ 是下一个待预测的 Token

| 架构            | 注意力方式             | 主要用途       |                      |
| --------------- | ---------------------- | -------------- | -------------------- |
| Encoder-only    | 双向注意力             | 文本理解       | BERT                 |
| Encoder-Decoder | 双向、因果及交叉注意力 | 翻译等序列转换 | T5、原始 Transformer |
| Decoder-only ⭐  | 因果注意力             | 自回归文本生成 | GPT、Llama、Qwen     |

| 模块           | 核心作用                          |
| -------------- | --------------------------------- |
| Tokenizer      | 将文本转换为整数 ID               |
| Embedding      | 将整数 ID 转换为向量              |
| Self-Attention | 让不同 Token 之间交换信息         |
| RoPE           | 将位置信息引入 Attention          |
| RMSNorm        | 控制特征数值尺度                  |
| FFN            | 对每个 Token 的特征进行非线性变换 |
| Residual       | 保留原始特征并叠加模块输出        |
| LM Head        | 将隐藏向量映射到词表上的 Logits   |
| Sampling       | 根据 Logits 选择下一个 Token      |

- **Attention 和 FFN 是 Transformer 中最主要的计算模块**



Embedding 输出的张量依次经过 8 个 Decoder Layer：每一层的输入和输出形状都保持一致；

虽然张量形状不变，但内部的数值和特征表示发生了变化。

每个 Decoder Layer 都主要完成两件事情：

- **Self-Attention：在 Token 之间交换信息。 **（一个 Token 可以利用自身及历史 Token 的信息）
- **FFN：对每个 Token 自身的特征进行变换。 **（每个 Token 独立进行特征变换，共享 FFN 权重）





**Attention 就是根据当前 Token 与其他 Token 的匹配程度，对其他 Token 的向量进行加权求和，从而得到一个融合了上下文信息的新向量。**

整个过程只有三步：

1. **QK 内积**：计算当前 Token 与其他 Token 的匹配分数。
2. **Softmax**：将匹配分数转换为权重。
3. **加权求和**：根据权重对各个 Token 的 V 向量求和。

例如，“我喜欢编程”中的“编程”，原本的向量主要表示自身信息，经过 Attention 后，就可以融合“我”和“喜欢”的信息。

**从数学角度看，Attention 是动态加权求和；从计算机系统角度看，Attention 是不同 Token 之间的信息交换。**

而 FFN 则负责对交换信息后的向量进行进一步的非线性变换。



最终目标是预测下一个 Token：需要将 512 维的隐藏向量映射到 32,000 维的词表空间

在普通自回归生成时，我们只需要最后一个位置的 Logits 来预测下一个 Token。

> 推理优化方向：在普通 Prefill 生成场景中，可以只对需要采样的位置执行 LM Head，而不必为所有输入 Token 计算完整词表 Logits

将 Logits 转换为概率，根据采样策略选择下一个 Token。 最简单的策略是 Greedy Decoding，即选择分数最高的 Token。



Transformer 的一次前向计算通常只能为每条序列产生一个待生成的下一个 Token 的预测结果。

如果需要生成多个 Token，就需要不断重复前向计算。

> | Forward 次数 | 输入序列        | 处理 Token 数 |
> | ------------ | --------------- | ------------- |
> | 第 1 次      | A B C D E       | 5             |
> | 第 2 次      | A B C D E F     | 6             |
> | 第 3 次      | A B C D E F G   | 7             |
> | 第 4 次      | A B C D E F G H | 8             |
> | 合计         |                 | 26            |
>
> 为了生成 4 个 Token，模型累计处理了 26 个 Token 位置，其中存在大量重复计算。使用 KV Cache 后可大幅减少。
>
> | Forward 次数       | 新输入序列 | 新处理 Token 数 |
> | ------------------ | ---------- | --------------- |
> | 第 1 次（Prefill） | A B C D E  | 5               |
> | 第 2 次（Decode）  | F          | 1               |
> | 第 3 次（Decode）  | G          | 1               |
> | 第 4 次（Decode）  | H          | 1               |
> | 合计               |            | 8               |











## Tokenizer

Tokenizer（分词器）**本质上是一个文本编码与解码工具，负责在字符串和整数序列之间进行转换。**

神经网络无法直接对字符串执行矩阵乘法，因此首先需要将字符串转换成整数序列。

Token 是模型处理文本的基本单位，但不一定是一个完整的单词或汉字。

- Token 可以是字符、单词、子词（Subword）、字节序列或特殊符号

> 词表（Vocabulary）：
>
> | Token | Token ID |
> | ----- | -------- |
> | 我    | 0        |
> | 你    | 1        |
> | 喜欢  | 2        |
>
> ```py
> text = "我喜欢你"
> token_ids = [0, 2, 1]
> ```



| 切分方式 | 优点                   | 缺点                     |
| -------- | ---------------------- | ------------------------ |
| 按字符   | 词表较小               | 序列通常较长             |
| 按单词   | 常见文本序列较短       | 词表庞大，难以处理生僻词 |
| 按字节   | 可以表示任意文本字节   | 序列可能很长             |
| 按子词   | 平衡词表大小与序列长度 | 需要额外的切分算法       |

现代大模型通常采用基于子词或字节的分词方案，例如 BPE。

**BPE（Byte Pair Encoding）**：**不断将训练语料中频繁相邻出现的符号合并成新的 Token。**

Tokenizer 本身通常在 CPU 上执行，但它的输出直接影响后续 GPU 推理。

| Tokenizer 相关数据 | 对推理系统的影响              |
| ------------------ | ----------------------------- |
| 输入 Token 数量    | Prefill 计算量                |
| 输出 Token 数量    | 自回归生成轮数                |
| Token 总数量       | KV Cache 显存占用             |
| Vocabulary Size    | Embedding 和 LM Head 的参数量 |
| EOS Token          | 请求结束判断                  |
| 相同 Token 前缀    | Prefix Caching                |
| Chat Template      | 对话请求的实际输入格式        |



## 词嵌入 embedding

Tokenizer 已经将文本转换成了整数，但是这些整数只是编号，本身没有数学上的语义。

需要将每个 Token ID 转换成一个可以参与神经网络计算的浮点数向量。

**Embedding 本质上就是一个可训练的二维数组，通过 Token ID 作为下标，查询对应的向量。**

**Embedding Matrix（嵌入矩阵）**：

假设词表大小为 7，每个 Token 使用 4 维向量表示。

那么 Embedding Matrix 的形状为： $E\in\mathbb R^{7\times4}$

- 即三个 Token ID 转换成三个 4 维向量

Embedding Matrix 与 QKV Projection 的权重矩阵一样，都是模型的可训练参数。

- 经过大量训练后，Embedding Matrix 中的数值逐渐变成有利于模型完成语言预测任务的向量表示

> **Transformer 中的 Embedding Matrix 并不需要单独的训练数据，也通常不需要单独训练，而是和 Attention、FFN 等模块一起，通过预测下一个 Token 的任务进行训练。**

```mermaid
flowchart TD
    A["随机初始化 Embedding Matrix"] --> B["根据 Token ID 查询向量"]
    B --> C["Transformer 前向计算"]
    C --> D["预测下一个 Token"]
    D --> E["与正确 Token 比较，计算 Loss"]
    E --> F["反向传播"]
    F --> G["更新 Embedding Matrix 和其他权重"]
    G --> B
```

注意：

- 向量的每个维度通常没有人为规定的含义。
- 语义相关的 Token 可能具有相近的向量表示，但并不是绝对的。
- 推理阶段通常直接加载已经训练好的 Embedding Matrix，不再更新

**同一个 Token 在不同句子中的 Embedding 一样吗？**

- **初始 Token Embedding 是一样的，但经过 Transformer Block 后的隐藏向量通常不同。**

| 对比项                        | Tokenizer            | Embedding                   |
| ----------------------------- | -------------------- | --------------------------- |
| 训练数据                      | 大量文本             | 大量文本转换成的 Token 序列 |
| 训练目标                      | 构建词表与切分规则   | 降低语言模型预测损失        |
| 训练方法                      | BPE 等统计或分词算法 | 反向传播、梯度下降          |
| 训练产物                      | 词表、切分规则       | 浮点数权重矩阵              |
| 是否参与 Transformer 反向传播 | 否                   | 是                          |
| 是否与 Transformer 联合训练   | 通常否               | 通常是                      |









## 位置编码（Positional Encoding）

Transformer 中用于引入序列位置信息的机制。

- “狗 咬 人”；“人 咬 狗”  经过 Tokenizer 和 Embedding 后：

- 两个句子使用了完全相同的 Embedding 向量，只是排列顺序不同。
- Attention 本身无法充分利用序列顺序来改变信息聚合方式

**位置编码就是将序列元素的下标信息引入模型的计算过程。**

- Embedding 负责表达 Token 的内容，位置编码负责表达 Token 在序列中的位置。

解决两个问题：

- **绝对位置（Absolute Position）**：当前 Token 位于序列中的第几个位置？
- **相对位置（Relative Position）**：两个 Token 之间相隔多远，方向是什么？

```mermaid
flowchart TD
    A[位置编码机制]
    A --> B[绝对位置编码]
    A --> C[相对位置相关机制]
    B --> B1[Sinusoidal Encoding]
    B --> B2[Learned Position Embedding]
    C --> C1[Relative Position Bias]
    C --> C2[RoPE 旋转位置编码]
    C --> C3[ALiBi]
    B1 --> D[修改输入 Embedding]
    B2 --> D
    C1 --> E[修改 Attention Score]
    C3 --> E
    C2 --> F[旋转 Query 和 Key]
```

- RoPE 使用绝对位置执行旋转，但使 Q、K 的内积显式依赖相对位置

**Sinusoidal Position Encoding（正弦位置编码）**

> 原始 Transformer 论文采用的方法

为每个位置生成一个与 Embedding 维度相同的向量，然后将两个向量相加。

$X_{pos}=E_{token}+PE_{pos}$

假设 Embedding 维度为 4： $E_{\text{狗}}=[0.2,0.5,0.8,0.1]$

> 这里的token ID 是通过 Embedding 查表 得到

位置 0 的编码为： $PE_0=[0,1,0,1]$

> 这里的 位置编码 通过 位置编码函数得到。

那么位置 0 的“狗”的输入向量就是： $X_0=[0.2,1.5,0.8,1.1]$

- 同一个 Token，出现在不同位置时，输入 Transformer 的向量也会不同

正弦位置编码的优点是无需训练额外参数、数值有界，并且具有便于表达相对位置关系的数学性质。



**Learned Position Embedding（可学习位置编码）**

> GPT-2、BERT 等模型采用过这种方法

- 既然 Token Embedding 可以通过查表获得，那么位置也可以通过查表获得
- 位置向量具体是什么数值，由模型训练过程决定。
- 这种方式的主要局限是位置表大小固定。例如只训练了 4096 个位置，那么位置 4096 及之后就没有对应的已训练向量，需要额外扩展处理

**RoPE（Rotary Position Embedding，旋转位置编码）**

> LLaMA、Qwen 等现代大模型广泛使用 RoPE 或其变体

传统位置编码是在进入 Transformer Block 之前，将位置向量加到 Embedding 上。

RoPE 则是在每层 Attention 内部，对 Query 和 Key 进行位置相关的旋转变换。

- 标准 RoPE 不旋转 Value，只旋转 Query 和 Key

- 因为 Attention 中决定 Token 之间匹配程度的操作是： $QK^T$

  只要让 Q 和 K 的内积包含位置信息，就能够使 Attention 的权重感知位置

 **RoPE 最重要的数学性质：位置相关的旋转使 Attention 内积能够显式体现相对位置。**

RoPE 不改变张量形状，也不改变被旋转向量的数学范数，只改变向量方向。

> 线性代数中的二维旋转矩阵：
>
> 假设有一个二维向量：  $x= \begin{bmatrix} x_1\\x_2 \end{bmatrix}$
>
> 将它逆时针旋转角度 $\theta$：  $R_\theta= \begin{bmatrix} \cos\theta&-\sin\theta\\ \sin\theta&\cos\theta \end{bmatrix}$
>
> 旋转后的向量为：  $x'=R_\theta x$
>
> 展开就是：
>
> $x'_1=x_1\cos\theta-x_2\sin\theta$
>
> $x'_2=x_1\sin\theta+x_2\cos\theta$
>
> - 例如向量 $[1,0]$ 旋转 90° 后变为 $[0,1]$。

**高维向量如何旋转**：

例如一个 Attention Head 的维度为 128。RoPE 的基本思想是将高维向量拆分成多个二维向量对，然后分别进行旋转。

- 不同的二维向量对使用不同的旋转频率：  $\theta_i=10000^{-2i/d_h}$

```mermaid
flowchart TD
    A["8 维 Query 向量"]
    A --> B["q0, q1"]
    A --> C["q2, q3"]
    A --> D["q4, q5"]
    A --> E["q6, q7"]
    B --> F["旋转 pos × θ0"]
    C --> G["旋转 pos × θ1"]
    D --> H["旋转 pos × θ2"]
    E --> I["旋转 pos × θ3"]
    F --> J[合并向量]
    G --> J
    H --> J
    I --> J
    J --> K["旋转后的 8 维 Query"]
```

```py
def apply_rope(x, position_ids, base=10000.0):
    """
    x: [B, H, S, D]
    position_ids: [S]
    """
    D = x.shape[-1]
    assert D % 2 == 0
    # 1. 计算不同维度对的旋转频率
    inv_freq = 1.0 / (
        base ** (
            torch.arange(
                0, D, 2,
                device=x.device,
                dtype=torch.float32
            ) / D
        )
    )
    # inv_freq: [D/2]

    # 2. 计算每个位置对应的旋转角度
    angles = torch.outer(
        position_ids.float(),
        inv_freq
    )
    # angles: [S, D/2]

    cos = angles.cos().to(x.dtype)
    sin = angles.sin().to(x.dtype)
    # 3. 拆分奇数、偶数维度
    x_even = x[..., 0::2]
    x_odd = x[..., 1::2]
    # 4. 二维旋转
    out_even = x_even * cos - x_odd * sin
    out_odd = x_even * sin + x_odd * cos
    # 5. 恢复原始形状
    return torch.stack(
        [out_even, out_odd],
        dim=-1
    ).flatten(-2)
===========================
q = torch.randn(2, 8, 16, 64)
k = torch.randn(2, 8, 16, 64)

position_ids = torch.arange(16)

q = apply_rope(q, position_ids)
k = apply_rope(k, position_ids)

scores = q @ k.transpose(-2, -1)
```











## Attention

> Attention 是 Transformer 最核心的计算机制，也是大模型推理系统中大量优化技术的基础，包括 FlashAttention、PagedAttention、KV Cache、GQA 等

Attention 要解决的问题：**如何让一个 Token 根据上下文中的其他 Token 更新自己的向量**

**根据输入内容动态计算权重，再对多个向量进行加权求和的机制**。Attention 是**对不同信息来源分配不同的计算权重**。

从数学角度来看，它主要包含三个操作：

1. 向量内积：计算信息之间的匹配程度。
2. Softmax：将匹配分数转换为归一化权重。
3. 加权求和：根据权重聚合信息。

一个 $x_i$ 向量经过 Attention 后，会变成一个**融合了其他 Token 信息的新向量** $o_i$。这种包含上下文信息的向量通常称为 **Contextual Representation（上下文表征）**。（新向量不是简单地对原来的 $x_i$ 进行数值变换，而是对多个 Token 的 Value 向量进行加权求和得到的结果）

- 在 Transformer 中，Attention 的输出并不会直接替换原来的 $x$，而是通过**残差连接（Residual Connection）**与原来的向量相加。
- **Attention 并没有生成新的 Token，而是在更新已有 Token 的向量，使每个 Token 的向量能够携带上下文信息。**

- 对于 Decoder-only 模型，注意信息聚合只能使用当前位置及之前的 Token



Transformer 使用的标准 Attention 称为 **Scaled Dot-Product Attention（缩放点积注意力）**：
$$
\boxed{ \operatorname{Attention}(Q,K,V) = \operatorname{softmax} \left( \frac{QK^T}{\sqrt{d_k}}+M \right)V }
$$

- 其中 $M$ 是 Attention Mask ，$d_k$ 是 Key 向量的维度
- Q：Query 查询矩阵； K： Key 匹配矩阵 ；  V：Value 内容矩阵
- Softmax 将匹配分数转换为归一化权重

两个核心矩阵乘法：$QK^T$ —— 计算匹配关系。   $AV$ —— 聚合信息

> 中间的缩放、Mask 和 Softmax 都是为了构造合理的权重矩阵 $A$

```mermaid
flowchart TD
    X[输入隐藏状态 X]
    X --> Q["Q = XWq"]
    X --> K["K = XWk"]
    X --> V["V = XWv"]

    Q --> S["MatMul: QK 转置"]
    K --> S
    S --> D["Scale: 除以 sqrt(dk)"]
    D --> M["Mask: 屏蔽不可访问的位置"]
    M --> SM[Softmax]
    SM --> A[Attention Weight Matrix]
    A --> O["MatMul: A × V"]
    V --> O
    O --> Y[Attention Output]
```

- $QK^T$ ：**Attention Score Matrix（注意力分数矩阵）**

  第 i 行第 j 列表示：第 i 个 Token 对第 j 个 Token 的**匹配分数 （Matching Score）**

  匹配分数越高 → Softmax 权重越大 → 对应 Value 在加权求和中的系数越大

  > 一个 Token 的 Query 与另一个 Token 的 Key 在模型学习到的特征空间中的匹配程度。即当前 Token 在寻找信息时，另一个 Token 提供的信息是否符合它的查询需求。
  >
  > > “吃了”的匹配分数最高，并不是因为“苹果”和“吃了”在语义上最相似，而是因为在当前 Attention Head 学到的匹配规则下，“吃了”可能提供了更有用的上下文信息。
  >
  > > “相似度” 通常衡量两个对象有多相像，而 Attention 的 “匹配分数” 可以衡量不同类型的关系。这些词不一定相似，但可能**存在对预测任务有用的联系**。
  >
  > **向量内积可以表示匹配程度**。

- $\sqrt(d_k)$ 缩放(scale)，目的是避免高维向量内积的数值波动过大，导致 Softmax 过度饱和。

- Causal Mask：由于是 Decoder-only Transformer，当前位置不能访问未来位置；因此需要屏蔽矩阵右上角 为 $- \infin$  。这样 经过 Softmax 后，被屏蔽位置的权重就会变成 0 ($e^{-\infin} = 0$)

  ```sh
  [[0.707,    -inf ,  -inf]
   [0    ,   0.707 ,  -inf]
   [0.707 ,  1.414 ,  2.121]]
  ```

- 对矩阵的每一行分别执行 Softmax：
  $$
  \large A_{ij}=\frac{e^{S''_{ij}}}{\sum_k e^{S''_{ik}}}
  $$

|          | 匹配分数                     | 注意力权重          |
| -------- | ---------------------------- | ------------------- |
| 英文     | Attention Score              | Attention Weight    |
| 计算方式 | Q 与 K 的内积（通常再缩放）  | Mask 后执行 Softmax |
| 取值范围 | 任意实数（屏蔽后可为负无穷） | 0 到 1              |
| 每行之和 | 不固定                       | 1                   |
| 作用     | 衡量匹配程度                 | 决定信息聚合比例    |



训练过程中，模型通过反向传播学习 $W_Q,W_K,W_V$。

推理过程中，根据不同的输入计算出不同的 QKV，再生成不同的 Attention 权重。

```mermaid
flowchart TD
    subgraph Training["训练阶段"]
        T1[训练数据] --> T2[前向计算]
        T2 --> T3[Loss]
        T3 --> T4[反向传播]
        T4 --> T5[更新 Wq Wk Wv]
    end

    T5 --> P[训练完成的固定参数]

    subgraph Inference["推理阶段"]
        I1[输入序列 A] --> I2[QKV A]
        I3[输入序列 B] --> I4[QKV B]
        I2 --> I5[Attention 权重 A]
        I4 --> I6[Attention 权重 B]
    end

    P --> I2
    P --> I4
```

Attention 的关键特点是**动态信息聚合**。模型是学习了一组能够根据输入计算匹配关系的参数。

```py
# 假设已经完成 QKV Projection
def attention(q, k, v, causal=True):
    # q, k, v: [B, H, S, D]
    # 此处假设 Q、K 的序列长度相同

    d = q.shape[-1]
    s = q.shape[-2]

    # 1. 计算匹配分数
    scores = q @ k.transpose(-2, -1)

    # 2. Scale
    scores = scores / math.sqrt(d)

    # 3. Causal Mask
    if causal:
        mask = torch.triu(
            torch.ones(
                s, s,
                device=q.device,
                dtype=torch.bool
            ),
            diagonal=1
        )

        scores = scores.masked_fill(
            mask, float("-inf")
        )

    # 4. Softmax
    weights = torch.softmax(scores, dim=-1)

    # 5. 聚合 Value
    output = weights @ v

    return output
=================================
q = torch.randn(2, 8, 16, 64)
k = torch.randn(2, 8, 16, 64)
v = torch.randn(2, 8, 16, 64)

output = attention(q, k, v)
print(output.shape)  # 预期：torch.Size([2, 8, 16, 64])
```

```py
import torch.nn.functional as F
output = F.scaled_dot_product_attention(
    q,
    k,
    v,
    is_causal=True
) # SDPA（Scaled Dot-Product Attention）是 PyTorch 提供的 Attention 计算接口
```



### 本质

Attention 本质上**就是一种向量变换**，但它与普通线性变换最大的区别是：它**利用其他 Token 的信息**来**改变当前 Token 的向量**。

真正重要的不是向量的数值发生了变化，而是**变化后的向量包含了原本没有的上下文信息**。

```mermaid
flowchart LR
    subgraph A["普通 Linear"]
        X1["x1"] --> Y1["y1"]
        X2["x2"] --> Y2["y2"]
        X3["x3"] --> Y3["y3"]
    end

    subgraph B["Attention"]
        A1["x1"] -->|0.2| B1["新的 y1"]
        A2["x2"] -->|0.7| B1
        A3["x3"] -->|0.1| B1
    end
```

**为什么要融合其他向量的信息**：

因为一个 Token 本身所包含的信息是有限的。同一个token在不同语境中的含义并不相同。

```mermaid
flowchart TD
    E["苹果的初始向量 [0.5, 0.3, 0.8]"]

    E --> A1[Attention]
    E --> A2[Attention]

    C1["上下文：我 吃了 一个"] --> A1
    C2["上下文：我 买了 一部"] --> A2

    A1 --> O1["新的向量 [0.9, 0.2, 0.1]"]
    A2 --> O2["新的向量 [0.1, 0.8, 0.6]"]

    O1 --> R1[包含水果相关的上下文信息]
    O2 --> R2[包含品牌相关的上下文信息]
```

- 这个过程就是深度学习中所谓的 **Contextual Representation（上下文表征）**：

  **将原本只表示自身的向量，转换为同时包含自身和上下文信息的向量**

> **直接对所有向量取平均值**也可以融合上下文信息；Attention 的创新之处在于，它不是使用固定的平均权重，而是根据当前输入动态计算权重。
>
> Attention 并不是发明了一种全新的基础数学运算，而是将线性变换、向量内积、Softmax 和加权求和组合起来，实现了**可学习的动态信息聚合机制**。
>
> - 可学习指的是**计算聚合权重的规则不是程序员手动编写的，而是模型通过训练得到**
>
> - 动态指的是**聚合时使用的权重不是固定的，而是根据当前输入实时计算**
>
> - **Attention 中信息聚合，指的就是对多个 Value 向量进行加权求和。**

**新的向量有什么用**：

帮助模型完成预测任务。

- 向量变换不是最终目的，而是为最终预测提供更加有用的信息。

例如输入：“小明打开冰箱，拿出一个苹果，然后开始” 。模型需要预测下一个 Token。

如果最后一个 Token“开始”的向量只包含“开始”这个词本身的信息，那么模型很难判断接下来应该是什么。

它可能是：

- 吃
- 跑步
- 学习

但经过 Attention 后，“开始”的隐藏状态可以融合前面“小明”“冰箱”“拿出”“苹果”等信息。

经过多层 Transformer 的进一步处理，模型就可能提高“吃”这个 Token 的预测概率。

```mermaid
flowchart TD
    A["小明 打开 冰箱 拿出 一个 苹果 然后 开始"]
    A --> B[Embedding]
    B --> C[初始 Token 向量]
    C --> D[Attention：融合上下文信息]
    D --> E[FFN：进一步变换特征]
    E --> F[多层 Transformer Block]
    F --> G["最后一个 Token 的隐藏状态"]
    G --> H[LM Head]
    H --> I[词表概率分布]
    I --> J["预测下一个 Token：吃"]
```







常见分类:

```mermaid
flowchart TD
    A[Attention]
    A --> B[按照 QKV 来源分类]
    A --> C[按照可访问范围分类]
    A --> D[按照 Head 组织方式分类]
    A --> E[按照计算实现分类]

    B --> B1[Self-Attention]
    B --> B2[Cross-Attention]

    C --> C1[Bidirectional Attention]
    C --> C2[Causal Attention]
    C --> C3[Sliding Window Attention]

    D --> D1[MHA]
    D --> D2[GQA]
    D --> D3[MQA]

    E --> E1[Standard Attention]
    E --> E2[FlashAttention]
    E --> E3[PagedAttention]
```

### **Self-Attention（自注意力）**

Q、K、V 都来自同一个输入序列。 $Q=XW_Q,\quad K=XW_K,\quad V=XW_V$

作用：让同一个序列内部的 Token 进行信息交互。

> GPT、LLaMA、Qwen 的核心 Attention。

```mermaid
flowchart TD
    X[输入序列 X]
    X --> Q[Query]
    X --> K[Key]
    X --> V[Value]
    Q --> A[Attention]
    K --> A
    V --> A
    A --> O[输出]
```

### **Cross-Attention（交叉注意力）**

Q 来自一个序列，而 K、V 来自另一个序列。

$Q=XW_Q$

$K=YW_K,\quad V=YW_V$

```mermaid
flowchart TD
    X[序列 X] --> Q[Query]
    Y[序列 Y] --> K[Key]
    Y --> V[Value]
    Q --> A[Cross-Attention]
    K --> A
    V --> A
    A --> O[融合另一序列信息的输出]
```

### **Multi-Head Attention（多头注意力）**

单头 Attention 只有一组 QKV 投影和一组 Attention 权重。

Multi-Head Attention 使用多个独立的 Attention Head，让模型能够同时学习不同的信息匹配和聚合方式

```mermaid
flowchart TD
    X[输入隐藏状态 X]
    X --> H1[Attention Head 1]
    X --> H2[Attention Head 2]
    X --> H3[Attention Head 3]
    X --> H4[Attention Head 4]
    H1 --> C[Concat]
    H2 --> C
    H3 --> C
    H4 --> C
    C --> W[Output Projection]
    W --> O[最终输出]
```

变体：MHA、GQA、MQA

FlashAttention （**优化的是计算执行方式，并没有改变标准 Attention 的数学定义，也没有消除其平方级计算复杂度**）



标准 MHA：

| 计算步骤                 | 张量 Shape            |
| ------------------------ | --------------------- |
| 输入 X                   | [2, 1024, 4096]       |
| QKV Projection           | 各 [2, 1024, 4096]    |
| Reshape + Transpose      | 各 [2, 32, 1024, 128] |
| RoPE                     | Q、K 形状不变         |
| K Transpose              | [2, 32, 128, 1024]    |
| **QK 矩阵乘法**          | [2, 32, 1024, 1024]   |
| Scale + Mask + Softmax   | [2, 32, 1024, 1024]   |
| **Attention Weight × V** | [2, 32, 1024, 128]    |
| 合并 Head                | [2, 1024, 4096]       |
| Output Projection        | [2, 1024, 4096]       |

- Attention 最终输出的张量维度与输入一致
- 它改变的是每个 Token 向量所包含的信息，而不是序列长度



假设：

- $S$：序列长度。
- $d$：隐藏维度。
- $H$：Attention Head 数量。
- $D_h$：Head Dimension。
- $d=H D_h$。

忽略 Batch 维度。

| 操作                 | 时间复杂度  |
| -------------------- | ----------- |
| QKV Projection       | $O(Sd^2)$ |
| QK 矩阵乘法          | $O(S^2d)$ |
| Scale                | $O(HS^2)$ |
| Mask                 | $O(HS^2)$ |
| Softmax              | $O(HS^2)$ |
| Attention Weight × V | $O(S^2d)$ |
| Output Projection    | $O(Sd^2)$ |

因此标准 MHA 整体的时间复杂度为：

$O(Sd^2+S^2d)$

如果只讨论核心 Attention 计算，不包含输入输出线性投影，则为：

$\boxed{O(S^2d)}$



### Attention优化技术

```mermaid
flowchart TD
    A[Attention 计算]
    A --> B[QKV Projection]
    A --> C[Attention Score 与 Softmax]
    A --> D[历史 KV 数据]
    A --> E[Attention Head]
    A --> F[长序列计算]

    B --> B1[Fused QKV Projection]

    C --> C1[FlashAttention]
    C --> C2[Online Softmax]

    D --> D1[KV Cache]
    D1 --> D2[PagedAttention]
    D1 --> D3[Prefix Caching]
    D1 --> D4[KV Cache Quantization]

    E --> E1[MHA]
    E --> E2[GQA]
    E --> E3[MQA]

    F --> F1[Sliding Window Attention]
    F --> F2[Sparse Attention]
```

| 技术                     | 主要解决的问题                        |
| ------------------------ | ------------------------------------- |
| Fused QKV                | 多次矩阵乘法启动和重复访存开销        |
| FlashAttention           | Attention 中间矩阵的显存与访存开销    |
| KV Cache                 | 自回归生成中的历史重复计算            |
| PagedAttention           | KV Cache 的动态分配、非连续存储与访问 |
| Prefix Caching           | 不同请求之间相同前缀的重复计算        |
| GQA / MQA                | KV Cache 数据量过大                   |
| KV Cache Quantization    | KV Cache 显存占用与访存开销           |
| Sliding Window Attention | 长序列的全量 Attention 计算开销       |

需要区分：

- FlashAttention 主要是计算执行层面的优化。
- PagedAttention 主要涉及 KV Cache 的存储组织与 Attention 访问方式。
- GQA、MQA 则改变了模型的 Attention Head 组织结构。





## MHA, MQA, GQA

MHA、MQA、GQA 都是 Attention 的不同实现结构，**它们的核心区别在于有多少组 Q、K、V，以及不同的 Q 是否共享 K 和 V。**

- **从 MHA 到 GQA 再到 MQA，Query Head 数量不变，变化的只是 KV 的共享程度。**

> **现代主流大语言模型通常不使用单头 Attention，而是使用 MHA、GQA 或 MQA**。
>
> 单头 Attention 仍然是多头 Attention 的基本计算单元。多头并没有发明新的 Attention 算法，只是将其执行多次并合并结果。



**一个 Attention Head 就是一套独立的 QKV 投影和 Attention 计算。**

单头 Attention：

$Q=XW_Q,\quad K=XW_K,\quad V=XW_V$

$O=\operatorname{Softmax} \left(\frac{QK^T}{\sqrt{d_k}}+M\right)V$

多头 Attention 就是使用多组不同的投影矩阵，分别执行上述计算，再将结果合并：

```mermaid
flowchart TD
    X["输入 X"] --> H1["Head 1：QKV + Attention"]
    X --> H2["Head 2：QKV + Attention"]
    X --> H3["Head 3：QKV + Attention"]
    X --> H4["Head 4：QKV + Attention"]
    H1 --> C[Concat 拼接]
    H2 --> C
    H3 --> C
    H4 --> C
    C --> P[Output Projection]
    P --> Y["输出 Y"]
```

> 假设输入矩阵 $X$ 的形状是 $2 \times 8$（2 个词，每个词 8 维）：
>
> $$X = \begin{bmatrix} \text{词1 (猫):} & 1 & 0 & 2 & 0 & 1 & 1 & 0 & 2 \\ \text{词2 (吃):} & 0 & 1 & 0 & 2 & 2 & 0 & 1 & 0 \end{bmatrix}$$
>
> 每个 Head 都有自己独立的 $8 \times 2$ 矩阵 $W^Q, W^K, W^V$。(降维 $8 \rightarrow 2$).
>
> - 如果使用**单头注意力（Single-Head Attention）**，为了保持维度不变，Q、K、V 的投影矩阵就是 **$8 \times 8$**，算出来的 Q、K、V 向量也都是完整的 **8 维**。
>
> 假设 Head 1 的权重矩阵如下（形状 $8 \times 2$）：
>
> $$W_1^Q = \begin{bmatrix} 1 & 0 \\ 0 & 1 \\ 0 & 0 \\ 0 & 0 \\ 0 & 0 \\ 0 & 0 \\ 0 & 0 \\ 0 & 0 \end{bmatrix}, \quad W_1^K = \begin{bmatrix} 0 & 1 \\ 1 & 0 \\ 0 & 0 \\ 0 & 0 \\ 0 & 0 \\ 0 & 0 \\ 0 & 0 \\ 0 & 0 \end{bmatrix}, \quad W_1^V = \begin{bmatrix} 1 & 0 \\ 0 & 0 \\ 0 & 1 \\ 0 & 0 \\ 0 & 0 \\ 0 & 0 \\ 0 & 0 \\ 0 & 0 \end{bmatrix}$$
>
> 用完整输入 $X$ ($2 \times 8$) 分别乘以这三个矩阵，得到 **2 维的 $Q_1, K_1, V_1$** ($2 \times 2$).
>
> **$Q_1 = X \cdot W_1^Q$** （提取了第 1、2 列）： $$Q_1 = \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix}$$
>
> **$K_1 = X \cdot W_1^K$** （提取了第 2、1 列）： $$K_1 = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$$
>
> **$V_1 = X \cdot W_1^V$** （提取了第 1、3 列）： $$V_1 = \begin{bmatrix} 1 & 2 \\ 0 & 0 \end{bmatrix}$$
>
> ###### Head 1 独立执行 Attention：
>
> 1. **计算相似度分数 ($Q_1 \cdot K_1^T$)：**
>
>    $$Q_1 K_1^T = \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix} \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix} = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$$
>
> 2. **缩放 ($\div \sqrt{d_k}$)：** 因为单个头维度 $d_k = 2$，所以除以 $\sqrt{2} \approx 1.414$：
>
>    $$\frac{Q_1 K_1^T}{\sqrt{2}} \approx \begin{bmatrix} 0 & 0.71 \\ 0.71 & 0 \end{bmatrix}$$
>
> 3. **Softmax 归一化（按行变成概率权重）：**
>
>    - 第一行：$e^0 = 1$，$e^{0.71} \approx 2.03$。归一化后约为 $[0.33, 0.67]$。
>
>    - 第二行：同理，约为 $[0.67, 0.33]$。
>
>      $$\text{权重矩阵} = \begin{bmatrix} 0.33 & 0.67 \\ 0.67 & 0.33 \end{bmatrix}$$
>
> 4. **加权求和 ($\text{权重} \times V_1$) 得到 Head 1 的 2 维输出 ($Z_1$)：**
>
>    $$Z_1 = \begin{bmatrix} 0.33 & 0.67 \\ 0.67 & 0.33 \end{bmatrix} \begin{bmatrix} 1 & 2 \\ 0 & 0 \end{bmatrix} = \begin{bmatrix} \mathbf{0.33} & \mathbf{0.66} \\ \mathbf{0.67} & \mathbf{1.34} \end{bmatrix}$$
>
> > 至此，Head 1 完成了它的任务，输出了一个 $2 \times 2$ 的矩阵（每个词对应一个 **2 维向量**）
>
> ###### 其他 3 个 Head 并行计算
>
> 与此同时，**Head 2、Head 3、Head 4** 也在用各自不同的 $8 \times 2$ 矩阵去乘同一个 8 维输入 $X$，并各自算出 2 维输出：
>
> - **Head 2 输出 ($Z_2$, $2 \times 2$)：** $Z_2 = \begin{bmatrix} \mathbf{0.50} & \mathbf{0.50} \\ \mathbf{0.20} & \mathbf{0.80} \end{bmatrix}$
> - **Head 3 输出 ($Z_3$, $2 \times 2$)：** $Z_3 = \begin{bmatrix} \mathbf{1.10} & \mathbf{0.40} \\ \mathbf{0.90} & \mathbf{0.10} \end{bmatrix}$
> - **Head 4 输出 ($Z_4$, $2 \times 2$)：** $Z_4 = \begin{bmatrix} \mathbf{0.80} & \mathbf{1.20} \\ \mathbf{0.30} & \mathbf{0.70} \end{bmatrix}$
>
> 现在有 4 个 $2 \times 2$ 的小矩阵，把它们在维度方向上**横向拼接**起来，重新变回 $2 \times 8$：
>
> $$Z_{\text{concat}} = \text{Concat}(Z_1, Z_2, Z_3, Z_4) = \begin{bmatrix} \text{词1:} & \underbrace{0.33, 0.66}_{\text{Head 1}} & \underbrace{0.50, 0.50}_{\text{Head 2}} & \underbrace{1.10, 0.40}_{\text{Head 3}} & \underbrace{0.80, 1.20}_{\text{Head 4}} \\ \text{词2:} & 0.67, 1.34 & 0.20, 0.80 & 0.90, 0.10 & 0.30, 0.70 \end{bmatrix}$$
>
> 最后，再将这个 $2 \times 8$ 的矩阵乘以一个 $8 \times 8$ 的输出融合矩阵 $W^O$（让 4 个头的信息互相交流融合），得到最终的 $2 \times 8$ 输出矩阵，完美保持和最初输入 $X$ 一样的尺寸。
>
> **输出融合矩阵** $W^O$（$O$ 代表 Output），本质上是一个**可学习的全连接线性层（Linear Layer）的权重矩阵**
>
> 让它乘以一个 $8 \times 8$ 的矩阵 $W^O$（里面有 $8 \times 8 = 64$ 个训练学出来的权重数字 $w_{ij}$）：
>
> $$\text{最终输出向量第 } j \text{ 维} = (z_1 w_{1j} + z_2 w_{2j}) + (z_3 w_{3j} + z_4 w_{4j}) + (z_5 w_{5j} + z_6 w_{6j}) + (z_7 w_{7j} + z_8 w_{8j})$$
>
> - 最终输出的**每一个维度**，都是把 **Head 1、Head 2、Head 3、Head 4 的所有输出值按不同权重加权求和**的结果
>
> ###### 三大核心作用
>
> ① 打破“信息孤岛”，实现跨头交叉融合
>
> - **没有 $W^O$ 时：** 第 1、2 维永远只包含 Head 1 的语法信息，第 3、4 维永远只包含 Head 2 的指代信息。
> - **有了 $W^O$ 后：** 模型可以把 Head 1 发现的“主谓关系”和 Head 2 发现的“代词指代”组合在一起，综合判断出新的高阶语义特征。
>
> ② 重新校准特征的“重要程度”（加权分配）
>
> 在多头注意力中，4 个头可能有的学得很好，有的提取了噪声。$W^O$ 就像一个调音台：
>
> - 对于当前任务很有用的 Head（比如 Head 1），$W^O$ 对应的权重就会学得比较**大**，放大它的声音；
> - 对于当前任务没用的冗余 Head（比如 Head 4），$W^O$ 对应的权重就会趋近于 **0**，把它过滤掉。
>
> ③ 对齐维度，无缝接入后续网络（残差连接）
>
> - 输入 $X$ 的维度是 $2 \times 8$。
> - 不管前面拆了多少个 Head，经过 $W^O$ 映射后，输出严格变回 $2 \times 8$，保证维度严丝合缝，让信息能顺畅地流向下一层的 FFN（前馈神经网络）



**为什么变成 4 个头后，投影矩阵缩小为 $8 \times 2$，输出变成 2 维**：

1. 维持总计算量和参数量不变（“成本控制”）：假设直接把单头的 $8 \times 8$ 矩阵复制 4 份，让 4 个头都在 8 维空间里算，那么参数量和计算量都会暴增到原来的 4 倍，大模型根本训练不动。

   通过设置 $d_{head} = d_{model} ÷ h$（即 $8 ÷ 4 = 2$），模型在获得“4 倍视角”的同时，**几乎没有增加额外的计算开销**

2. “把 8 维压成 2 维，信息岂不是丢失了？”  这正是多头注意力的精妙之处——**它利用“信息瓶颈（Bottleneck）”效应，强迫每个头必须有侧重点，不能贪大求全。**

   > - 如果给一个头完整的 8 维，它容易“偷懒”，把所有特征混在一起算，最后所有词之间的注意力权重趋于平庸（平均主义）。
   > - 现在只给它 **2 个维度的容量**，它被迫只能挑选最关心的 1~2 种关系去编码：
   >   - **Head 1（2 维）：** 可能专门用来提取“主谓宾语法结构”（谁对谁做了什么）；
   >   - **Head 2（2 维）：** 可能专门用来提取“代词指代关系”（“它”指的是哪只猫）；
   >   - **Head 3（2 维）：** 可能专门用来提取“局部相邻词关系”（紧挨着的形容词和名词）；
   >   - **Head 4（2 维）：** 可能专门用来提取“情感/时态特征”。
   >
   > 每个头的 2 维，相当于原始 8 维语义空间里的一个**独立子空间（Subspace）**

3. | **维度**           | **单头 (1×8 维)**                                            | **4 头 (4×2 维)**                                            |
   | ------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
   | **投影矩阵尺寸**   | $8 \times 8$                                                 | 4 个 $8 \times 2$                                            |
   | **注意力权重数量** | 每对词之间只有 **1 个** 综合相似度分数                       | 每对词之间有 **4 个** 不同维度的相似度分数                   |
   | **表达能力瓶颈**   | 在一个句子里，一个词只能重点关注极少数词，不同维度的相关性会互相干扰 | 词 A 可以在 Head 1 里高度关注词 B（语法），同时在 Head 2 里高度关注词 C（语义） |
   | **类比**           | 1 个全科医生看 8 项指标，给出一个综合诊断                    | 4 个专科医生（心内、呼吸、神经、消化）各自提取最核心的 2 项指标诊断，最后联合会诊 |

> 实际的大语言模型如 Llama 或 GPT 中，单个头的维度 $d_{head}$ 通常是 **64** 或 **128**，比如总维度 $d_{model} = 4096$ 时，会拆成 $32$ 个头，每个头 $128$ 维，既保证了每个子空间有足够的表达容量，又保留了多视角的优势









**为什么需要多个 Head**:

同一个 Token 与其他 Token 之间可能存在多种不同的关系。

例如：

> 小明昨天买了一个苹果，因为他饿了。

假设不同 Attention Head 学习到了不同的匹配规则：

| Head   | 可能关注的关系             |
| ------ | -------------------------- |
| Head 1 | 他与小明之间的指代关系     |
| Head 2 | 买与苹果之间的动作对象关系 |
| Head 3 | 昨天与买之间的时间关系     |
| Head 4 | 饿与苹果之间的上下文关系   |

- **多头的本质就是使用多套匹配规则，从不同的特征空间处理同一份输入数据。**



**MHA（Multi-Head Attention）多头注意力**

> MHA 即多头注意力，是原始 Transformer 采用的结构

每个 Head 都有自己对应的 Q、K、V。

计算过程为：

$O_1=\operatorname{Attention}(Q_1,K_1,V_1)$

$O_2=\operatorname{Attention}(Q_2,K_2,V_2)$

$O_3=\operatorname{Attention}(Q_3,K_3,V_3)$

$O_4=\operatorname{Attention}(Q_4,K_4,V_4)$

最后将四组输出拼接，再进行一次线性变换：

$Y=\operatorname{Concat}(O_1,O_2,O_3,O_4)W_O$

QKV 投影后，将最后一个维度拆成多个 Head：

```mermaid
flowchart TD
    X["X: [2, 128, 4096]"]
    X --> Q["Q: [2, 128, 4096]"]
    X --> K["K: [2, 128, 4096]"]
    X --> V["V: [2, 128, 4096]"]
    Q --> QH["Q: [2, 32, 128, 128]"]
    K --> KH["K: [2, 32, 128, 128]"]
    V --> VH["V: [2, 32, 128, 128]"]
    QH --> A[Multi-Head Attention]
    KH --> A
    VH --> A
    A --> O["O: [2, 32, 128, 128]"]
    O --> C["合并: [2, 128, 4096]"]
    C --> P[Output Projection]
    P --> Y["Y: [2, 128, 4096]"]
```

- 32 个 Head 并不是每个 Head 都使用 4096 维的 QKV，而是每个 Head 使用投影得到的 128 维 QKV
- 不需要启动 32 个独立的 Python 函数，通常通过一次大规模矩阵乘法和批量张量计算完成。



**MQA（Multi-Query Attention）多查询注意力**:

**保留多个 Q Head，但是所有 Q Head 共享同一组 K 和 V。**

- 虽然 K 和 V 相同，但是 Q 不同，所以计算出来的匹配分数、注意力权重和输出仍然可以不同。

| 结构 | 类比                                         |
| ---- | -------------------------------------------- |
| MHA  | 多个查询者，各自拥有独立的数据索引和数据内容 |
| MQA  | 多个查询者，共享同一份数据索引和数据内容     |

**为什么要共享 KV**:

在大模型自回归推理过程中，历史 Token 的 K 和 V 需要存储在 KV Cache 中。

如果有 32 个 Q Head：

- MHA 需要缓存 32 组 KV。
- MQA 只需要缓存 1 组 KV。

在其他条件相同的情况下，MQA 的 KV Cache 大小只有 MHA 的 1/32。

但**共享程度过高**也可能**限制模型的表达能力**，影响模型效果。

因此出现了 GQA。



**GQA（Grouped-Query Attention）分组查询注意力**

> 是 MHA 和 MQA 之间的一种折中方案。
>
> 许多现代 LLaMA、Qwen 系列模型采用 GQA 结构

**将多个 Q Head 分成若干组，每组共享一套 K 和 V**

计算过程：

$O_1=\operatorname{Attention}(Q_1,K_1,V_1)$

$O_2=\operatorname{Attention}(Q_2,K_1,V_1)$

$O_3=\operatorname{Attention}(Q_3,K_2,V_2)$

$O_4=\operatorname{Attention}(Q_4,K_2,V_2)$

- **主要的系统价值是减少 KV Cache 和显存带宽压力，而不是降低 Attention 核心的时间复杂度**

| 计算或存储         | GQA 相比 MHA       |
| ------------------ | ------------------ |
| Q Projection       | 不变               |
| K Projection       | 减少               |
| V Projection       | 减少               |
| Output Projection  | 不变               |
| QK 匹配计算        | 理论计算量基本不变 |
| Attention 加权求和 | 理论计算量基本不变 |
| KV Cache 大小      | 显著减少           |
| KV Cache 显存读取  | 高效实现下可以减少 |

KV Cache 的理论大小为：

$\boxed{ M_{\text{KV}}= 2\times L\times B\times S \times H_{kv}\times d_h\times P }$

其中：

| 符号       | 含义                  |
| ---------- | --------------------- |
| 2          | Key 和 Value 两份数据 |
| $L$      | Transformer 层数      |
| $B$      | Batch Size            |
| $S$      | 缓存序列长度          |
| $H_{kv}$ | KV Head 数量          |
| $d_h$    | Head Dimension        |
| $P$      | 每个元素占用的字节数  |

```py
import torch
import torch.nn as nn
import torch.nn.functional as F


class GroupedQueryAttention(nn.Module):

    def __init__(
        self,
        hidden_size=512,
        num_heads=8,
        num_kv_heads=2
    ):
        super().__init__()

        assert hidden_size % num_heads == 0
        assert num_heads % num_kv_heads == 0

        self.num_heads = num_heads
        self.num_kv_heads = num_kv_heads
        self.head_dim = hidden_size // num_heads

        self.group_size = num_heads // num_kv_heads

        self.q_proj = nn.Linear(
            hidden_size,
            num_heads * self.head_dim,
            bias=False
        )

        self.k_proj = nn.Linear(
            hidden_size,
            num_kv_heads * self.head_dim,
            bias=False
        )

        self.v_proj = nn.Linear(
            hidden_size,
            num_kv_heads * self.head_dim,
            bias=False
        )

        self.o_proj = nn.Linear(
            hidden_size,
            hidden_size,
            bias=False
        )

    def forward(self, x):
        B, S, D = x.shape

        q = self.q_proj(x)
        k = self.k_proj(x)
        v = self.v_proj(x)

        q = q.view(
            B, S, self.num_heads, self.head_dim
        ).transpose(1, 2)

        k = k.view(
            B, S, self.num_kv_heads, self.head_dim
        ).transpose(1, 2)

        v = v.view(
            B, S, self.num_kv_heads, self.head_dim
        ).transpose(1, 2)

        # 教学实现：显式扩展 KV Heads
        k = k.repeat_interleave(
            self.group_size, dim=1
        )

        v = v.repeat_interleave(
            self.group_size, dim=1
        )

        out = F.scaled_dot_product_attention(
            q, k, v,
            is_causal=True
        )

        out = out.transpose(1, 2)
        out = out.contiguous().view(B, S, D)

        return self.o_proj(out)
    
# MHA
mha = GroupedQueryAttention(512, 8, 8)

# GQA
gqa = GroupedQueryAttention(512, 8, 2)

# MQA
mqa = GroupedQueryAttention(512, 8, 1)

x = torch.randn(2, 128, 512)

print(mha(x).shape)
print(gqa(x).shape)
print(mqa(x).shape)

# 预期输出均为 [2, 128, 512]    
```



| 对比项             | MHA                  | GQA                     | MQA                   |
| ------------------ | -------------------- | ----------------------- | --------------------- |
| 英文全称           | Multi-Head Attention | Grouped-Query Attention | Multi-Query Attention |
| Q Head 数量        | 多个                 | 多个                    | 多个                  |
| KV Head 数量       | 与 Q 相同            | 少于 Q                  | 1                     |
| KV 共享方式        | 不共享               | 分组共享                | 全部共享              |
| KV Cache 占用      | 最大                 | 较小                    | 最小                  |
| KV 表达自由度      | 高                   | 折中                    | 较受限制              |
| Attention 核心算法 | 相同                 | 相同                    | 相同                  |







## QKV矩阵

Q、K、V 是 Transformer 中 Self-Attention 的三个核心组成部分

例如：

> 小明把苹果放进冰箱，因为它需要冷藏。

当模型处理 “它” 时，需要从前面的 Token 中获取信息，判断“它”指代的是什么。

这个过程可拆成三个问题：

- 当前 Token 需要什么信息？
- 其他 Token 是否具有当前 Token 需要的信息？
- 如果匹配成功，应该从其他 Token 中获取什么信息？

这三个问题分别对应 Q、K、V。

| 名称 | 全称  | 中文     | 作用                                       |
| ---- | ----- | -------- | ------------------------------------------ |
| Q    | Query | 查询向量 | 表示当前 Token 用什么特征寻找信息          |
| K    | Key   | 键向量   | 表示当前 Token 用什么特征被其他 Token 匹配 |
| V    | Value | 值向量   | 表示当前 Token 实际向其他 Token 提供的信息 |

> 实际上 Q、K、V 都是浮点数向量，具体表达什么特征由模型训练决定

- 每个 Token，都存在自己的 Q、K、V
- 一个 Token 既可以作为查询者，也可以作为被查询者，同时还可以提供信息
- **QKV 的设计本质上是将信息查询、信息匹配和信息传递三个功能解耦**
- Q、K、V 不是三个独立的输入，而是 Self-Attention 中**同一个输入隐藏状态经过三个不同的线性变换得到**的结果。
- 现代大模型通常会在计算 QKV 之后，**对 Q 和 K 执行 RoPE**  （Q 和 K 负责计算匹配程度。RoPE 的目标是让匹配程度能够感知 Token 之间的相对位置，而 V 负责提供被聚合的信息）

训练阶段，通过反向传播更新 $W_Q,W_K,W_V$。

在推理阶段，这些权重矩阵通常保持不变，但不同的输入会产生不同的 Q、K、V。

```mermaid
flowchart TD
    X["输入隐藏状态 X"]

    X --> QP["线性变换 X × Wq"]
    X --> KP["线性变换 X × Wk"]
    X --> VP["线性变换 X × Wv"]

    QP --> Q[Query 矩阵]
    KP --> K[Key 矩阵]
    VP --> V[Value 矩阵]

    Q --> A[计算匹配分数]
    K --> A
    A --> B[Softmax]
    B --> C[加权求和]
    V --> C
    C --> O[新的隐藏状态信息]
```

| QKV 是什么？                       | 同一输入经过三个不同的线性投影得到的查询、匹配和内容向量   |
| ---------------------------------- | ---------------------------------------------------------- |
| QKV 是模型参数吗？                 | 不是，**Wq、Wk、Wv 才是模型参数**，QKV 是中间计算结果      |
| 为什么 Q 和 K 不直接使用相同向量？ | 独立投影能够学习不同的查询与匹配特征，并表达非对称匹配关系 |
| 为什么 K 和 V 要分离？             | 用于匹配的特征与实际传递的信息不一定相同                   |
| 为什么使用 QK 转置？               | 批量计算所有 Query 与 Key 的两两内积                       |
| 为什么除以根号 dk？                | 控制内积分数的方差，避免 Softmax 过度饱和                  |
| 为什么 Softmax 沿最后一维计算？    | 使每个 Query 对所有有效 Key 的权重归一化                   |
| 为什么只缓存 KV？                  | 历史 Q 不再使用，而历史 K、V 会被后续 Token 重复访问       |
| 为什么 RoPE 只作用于 QK？          | QK 决定匹配分数，**通过旋转即可引入相对位置关系**          |
| Fused QKV 有什么收益？             | 减少 Kernel Launch 和重复访存，改善计算效率                |

```py
# 单头 Causal Self-Attention
class SelfAttention(nn.Module):
    def __init__(self, hidden_size):
        super().__init__()
        self.wq = nn.Linear(
            hidden_size, hidden_size, bias=False
        )
        self.wk = nn.Linear(
            hidden_size, hidden_size, bias=False
        )
        self.wv = nn.Linear(
            hidden_size, hidden_size, bias=False
        )

    def forward(self, x):
        B, S, D = x.shape
        # 1. 生成 QKV
        q = self.wq(x)  # [B, S, D]
        k = self.wk(x)  # [B, S, D]
        v = self.wv(x)  # [B, S, D]
        # 2. 计算匹配分数
        scores = q @ k.transpose(-2, -1)
        # [B, S, S]
        # 3. 缩放
        scores = scores / math.sqrt(D)
        # 4. Causal Mask
        mask = torch.triu(
            torch.ones(
                S, S,
                dtype=torch.bool,
                device=x.device
            ),
            diagonal=1
        )
        scores = scores.masked_fill(
            mask, float("-inf")
        )
        # 5. Softmax
        weights = torch.softmax(scores, dim=-1)
        # 6. 对 Value 加权求和
        output = weights @ v

        return output

x = torch.randn(2, 16, 512)
attention = SelfAttention(512)
output = attention(x)
print(output.shape)  # 预期：torch.Size([2, 16, 512])
```



Transformer 中，Projection 本质上就是**使用一个可训练的权重矩阵，对输入向量进行线性变换**。

$y=xW$

**QKV Projection ：**

使用三组不同的权重矩阵，将同一个输入向量转换成三种不同用途的向量。

$Q=XW_Q$

$K=XW_K$

$V=XW_V$

- **用于计算匹配分数的特征，与用于传递信息的特征，不一定需要相同**。

  通过不同的权重矩阵，模型可以分别学习这三种用途所需要的向量表示





## 残差连接

**残差连接（Residual Connection）就是将一个模块的输入向量与该模块的输出向量直接相加，作为新的输出。**

核心思想是：**不要求神经网络每次都重新构造一个完整的向量，而是让神经网络在原有向量的基础上计算一个更新量。**

- **残差连接在计算上就是一次逐元素加法，没有任何额外的复杂操作**

> 专门起一个名字，是因为它描述的不是加法这种数学运算，而是**神经网络的一种连接结构及其设计思想**:
>
> - **加法**：描述执行了什么数学运算。
> - **跳跃连接（Skip Connection）**：描述原始输入绕过中间模块的传递路径。
> - **残差连接（Residual Connection）**：描述**通过加法**将模块输出与原始输入结合的网络结构。
> - **残差学习（Residual Learning）**：描述让网络学习相对于输入的修改量，而不是直接学习完整输出的设计思想
>
> 性能优化：可以与 RMSNorm 进行算子融合

```mermaid
flowchart LR
    subgraph A["普通网络"]
        X1["输入 x"] --> F1["F(x)"]
        F1 --> Y1["输出 y"]
    end
    subgraph B["残差连接"]
        X2["输入 x"] --> F2["F(x)"]
        F2 --> ADD((Add))
        X2 -->|直接传递| ADD
        ADD --> Y2["输出 x + F(x)"]
    end
```

```py
# 普通网络
x = layer(x)

# 残差连接
x = x + layer(x)
```

- 其中绕过神经网络模块、直接传递输入的路径，也称为 **Skip Connection（跳跃连接）**



残差这个词来自数学中两个量之间的差值：

| 对象                             | 数值             |
| -------------------------------- | ---------------- |
| 原始输入 $x$                   | [1, 2, 3]        |
| 期望输出 $H(x)$                | [1.2, 1.5, 3.8]  |
| 需要学习的残差 $F(x) = H(x) - x$ | [0.2, -0.5, 0.8] |

- 在原有状态上应用更新量

残差连接主要解决三个问题：

1. **为原始信息提供直接传递路径**：整个网络可以理解为不断对隐藏状态进行增量更新。

   **Residual Stream（残差流）**：贯穿多个 Transformer Block、不断被 Attention 和 FFN 更新的隐藏状态。

2. **让网络更容易学习恒等映射**：残差结构使恒等映射和增量修改更加容易表达，通常有利于深层网络的优化。

   | 期望行为           | 普通网络需要学习    | 残差网络需要学习  |
   | ------------------ | ------------------- | ----------------- |
   | 保持输入不变       | $F(x)=x$          | $F(x)=0$        |
   | 对输入进行少量修改 | $F(x)=x+\Delta x$ | $F(x)=\Delta x$ |
   | 对输入进行大量修改 | $F(x)=H(x)$       | $F(x)=H(x)-x$   |

3. **缓解梯度消失问题**：即使 $F'(x)=0$，仍然有：$\frac{dy}{dx}=1$ ，梯度依然可以沿着残差路径向前面的网络层传播。



现代 Decoder-only Transformer，例如 LLaMA、Qwen 等模型，通常采用 Pre-Norm 结构。

> 残差连接通常与归一化模块一起使用。原始 Transformer 采用 Post-Norm，而许多现代大模型采用 Pre-Norm

一个 Transformer Block 中通常有两次残差连接：

- **第一次残差连接：Attention**： $H=X+\operatorname{Attention}(\operatorname{RMSNorm}(X))$
- **第二次残差连接：FFN：**  $Y=H+\operatorname{FFN}(\operatorname{RMSNorm}(H))$



```mermaid
flowchart TD
    X["输入隐藏状态 X"] --> N1[RMSNorm]
    N1 --> A[Self-Attention]
    A --> ADD1((Add))
    X -->|残差连接 1| ADD1

    ADD1 --> H["中间隐藏状态 H"]
    H --> N2[RMSNorm]
    N2 --> F["FFN / SwiGLU"]
    F --> ADD2((Add))
    H -->|残差连接 2| ADD2

    ADD2 --> Y["输出隐藏状态 Y"]
    Y --> NEXT[下一层 Transformer Block]
```

```py
# 一个现代 Transformer Block
import torch.nn as nn
class TransformerBlock(nn.Module):
    def __init__(self, hidden_size, attention, ffn):
        super().__init__()

        self.norm1 = nn.RMSNorm(hidden_size)
        self.norm2 = nn.RMSNorm(hidden_size)

        self.attention = attention
        self.ffn = ffn

    def forward(self, x):
        # Attention + Residual
        x = x + self.attention(self.norm1(x))

        # FFN + Residual
        x = x + self.ffn(self.norm2(x))

        return x
```









## Norm归一化

**LayerNorm 和 RMSNorm 本质上都是对向量进行数值尺度调整的数学函数，目的是让神经网络中的数值和训练过程更加稳定。**

> **归一化不是增加特征、删除特征或者提取特征，而是重新调整已有特征的数值**

- 没有引入新的信息，也不负责 Token 之间的信息交换，只是按照一定的数学规则重新调整向量中的数值。

**需要归一化（Normalization）**：

Transformer 中的向量会反复经过以下计算：

- Attention：矩阵乘法、加权求和。
- FFN：矩阵乘法、非线性变换。
- Residual：向量加法。

经过多层计算，向量的数值尺度可能发生较大变化。

| Token   | 隐藏向量           |
| ------- | ------------------ |
| Token 1 | [1, 2, 3]          |
| Token 2 | [100, 200, 300]    |
| Token 3 | [0.01, 0.02, 0.03] |

虽然这三个向量的方向相同，但是数值尺度相差很大。如果直接将这些向量交给后续模块计算，可能导致激活值和梯度的尺度不稳定，影响模型训练。

- 归一化就是为了**调整这种数值尺度**。

 

**LayerNorm（层归一化）**：

本质上就是统计学中的 **Z-score 标准化，再加上可学习的缩放和平移参数**。

LayerNorm 的完整公式为：
$$
\boxed{ y_i=\gamma_i \frac{x_i-\mu}{\sqrt{\sigma^2+\epsilon}} +\beta_i }
$$


```mermaid
flowchart LR
    X["输入向量 x"] --> M["减去均值"]
    M --> S["除以标准差"]
    S --> G["乘以 gamma"]
    G --> B["加上 beta"]
    B --> Y["输出向量 y"]
```

计算过程分为四步:

1.计算均值：  假设输入向量为： x=[1,2,3,4,5] ， $\mu=\frac{1+2+3+4+5}{5}=3$

2.计算方差：$\sigma^2=\frac{1}{d}\sum_{i=1}^{d}(x_i-\mu)^2$

3.减去均值，再除以标准差： 
$$
\hat{x}_i=\frac{x_i-\mu}{\sqrt{\sigma^2+\epsilon}}
$$

- 其中 $\epsilon$ 是一个很小的正数，用于避免除零和改善数值稳定性

4.可学习的缩放和平移： $y_i=\gamma_i\hat{x}_i+\beta_i$

其中：

| 参数         | 作用                 | 是否通过训练学习 |
| ------------ | -------------------- | ---------------- |
| $\mu$      | 当前向量的均值       | 否，实时计算     |
| $\sigma^2$ | 当前向量的方差       | 否，实时计算     |
| $\gamma$   | 调整各分量的缩放比例 | 是               |
| $\beta$    | 调整各分量的偏移量   | 是               |
| $\epsilon$ | 数值稳定项           | 否               |



**RMSNorm（Root Mean Square 均方根归一化）**

核心就是：**将向量的每个分量除以整个向量的均方根，再乘以可学习的缩放参数。**

完整公式为：
$$
\boxed{ y_i=\gamma_i \frac{x_i}{\sqrt{\frac{1}{d}\sum_{j=1}^{d}x_j^2+\epsilon}} }
$$


1.计算 RMS-均方根：
$$
\operatorname{RMS}(x)= \sqrt{\frac{1}{d}\sum_{i=1}^{d}x_i^2}
$$
2.每个分量除以均方根：$\hat{x}=\frac{x}{RMS(x)}$

3.乘以可学习的缩放参数：$y_i=\gamma_i\hat{x}_i$

```mermaid
flowchart LR
    X["输入向量 x"] --> R["除以均方根 RMS"]
    R --> G["乘以 gamma"]
    G --> Y["输出向量 y"]
```

- RMSNorm 相比 LayerNorm，省去了减均值的操作，标准实现通常也不包含偏移参数 $\beta$

| 对比项           | LayerNorm                       | RMSNorm                        |
| ---------------- | ------------------------------- | ------------------------------ |
| 原始向量         | [1, 2, 3, 4, 5]                 | [1, 2, 3, 4, 5]                |
| 归一化后的向量   | [-1.41, -0.71, 0,  0.71, 1.41 ] | [ 0.3, 0.6, 0.91, 1.21, 1.51 ] |
| 减去均值         | 是                              | 否                             |
| 除以什么         | 标准差                          | 均方根                         |
| 归一化后的均值   | 约为 0                          | 不一定为 0                     |
| 归一化后的方差   | 约为 1                          | 不一定为 1                     |
| 归一化后的均方根 | 约为 1                          | 约为 1                         |
| 可学习参数       | $\gamma,\beta$                | 通常只有 $\gamma$            |
| 计算开销         | 相对较大                        | 相对较小                       |
| 典型应用         | 原始 Transformer、BERT          | LLaMA、Qwen 等                 |

- **LayerNorm：先平移向量，再缩放向量。**
- **RMSNorm：只缩放向量，不改变向量方向。**

LayerNorm 和 RMSNorm 都沿着最后一个维度（Hidden Dimension）进行归一化。

6 个 Token 各自计算自己的均值、方差或均方根，但共享同一套可学习参数:

```py
# 沿最后一个维度计算均值
mean = x.mean(dim=-1, keepdim=True)

# x.shape    = [2, 3, 4]
# mean.shape = [2, 3, 1]
```

- LayerNorm 和 RMSNorm 不需要知道其他 Token 的内容，也不需要 KV Cache



**现代大模型更喜欢 RMSNorm**:

RMSNorm 的设计思想是：**如果主要目的是控制向量的数值尺度，那么不一定需要将均值调整到零。**

优势主要是：

- 计算过程更简单。
- 减少部分统计量计算和逐元素操作。
- 通常具有更少的可学习参数。
- 在许多大模型架构中能够提供足够好的训练稳定性

```py
import torch

def layer_norm(x, gamma, beta, eps=1e-5):
    mean = x.mean(dim=-1, keepdim=True)

    var = ((x - mean) ** 2).mean(
        dim=-1, keepdim=True
    )

    x = (x - mean) / torch.sqrt(var + eps)

    return gamma * x + beta

def rms_norm(x, gamma, eps=1e-6):
    mean_square = (x ** 2).mean(
        dim=-1, keepdim=True
    )

    x = x * torch.rsqrt(mean_square + eps)  # rsqrt: 1/√x

    return gamma * x
=======================
layer_norm = nn.LayerNorm(4096)
rms_norm = nn.RMSNorm(4096, eps=1e-6)

x = torch.randn(2, 128, 4096)

y1 = layer_norm(x)
y2 = rms_norm(x)

print(y1.shape)  # [2, 128, 4096]
print(y2.shape)  # [2, 128, 4096]
```



## FFN

**FFN（Feed-Forward Network，前馈神经网络）是 Transformer 中负责对每个 Token 的向量进行独立的非线性变换的模块。**

- Attention 负责让不同 Token 之间交换信息，那么 FFN 就负责进一步处理这些信息

FNN所处位置：

```sh
x = x + self.attention(self.norm1(x))
x = x + self.ffn(self.norm2(x))
```

> FFN 不像 Attention 那样具有复杂的 KV Cache 管理问题，但它是大模型中非常重要的计算和显存开销来源.
>
> FFN 主要涉及大规模矩阵乘法（GEMM）和逐元素计算。
>
> 在推理系统中，常见的优化方向包括矩阵乘法优化、Gate 与 Up Projection 合并、激活函数与逐元素乘法的 Kernel Fusion、权重量化和 Tensor Parallelism。

注意力机制负责在词与词之间“搬运和融合上下文信息”，而 FFN 负责对每个词独立进行“深度的非线性特征加工与知识存储”

1. 从特征映射的角度看，注意力机制主要是对不同位置 Value 向量的**线性组合**。

   - 如果没有 FFN，多层 Transformer 堆叠起来在很大程度上仍接近于复杂的线性加权，表达能力会严重受限

2. 高维特征空间展开与提取（“先升维、再降维”）:

   - 高维空间中，原本纠缠在一起的特征更容易被解耦和分离。
   - **激活函数过滤：** 筛选出当前语义下最关键的特征信号，抑制无关噪声

3. 充当大模型的“键值记忆库”（知识存储）:

   - **注意力层**更擅长捕捉动态的句法结构和局部上下文关联（“看周围发生了什么”）。

   - **FFN 层的参数矩阵（$W_1$ 和 $W_2$）** 实际上存储了模型在预训练中学到的大量**事实性知识、常识和固定模式**。其中 $W_1$ 充当“键（Key）”，用于检测输入中是否出现了特定概念或语义模式；$W_2$ 充当“值（Value）”，一旦被激活，就会向当前词的表示中注入对应的知识信息。

4. 逐位置独立并行处理（Position-wise）:

   - 它对序列中的**每一个 Token（词元）独立且相同地应用同一个前馈网络**（参数在所有位置上共享，但不同位置之间互不通信）
   -  FFN 阶段，每个 Token 已经吸收了全局上下文，此时 FFN 专注于把每个 Token 自身的特征“消化、提炼、升级”，并且所有 Token 可以完全并行计算，极度契合 GPU 的矩阵运算优势。



假设输入序列为：

> 我 喜欢 编程

经过 Attention 后，“编程”的向量已经融合了“我”和“喜欢”的相关信息。

接下来，FFN 对这个融合后的向量进行**进一步的数学变换**，**构造对后续预测更有用的特征**。



原始 Transformer 中的 FFN 由两个线性层和一个非线性激活函数组成：
$$
 \boxed{\operatorname{FFN}(x)= \operatorname{ReLU}(xW_1+b_1)W_2+b_2} 
$$

- 第一个线性层：将向量映射到更高维的空间。

  > **中间维度越大，表达能力通常越强**。参数量、计算量和显存开销也越大。

- 激活函数：进行非线性变换。

- 第二个线性层：将向量映射回原来的维度

```mermaid
flowchart LR
    A["4096 维"] -->|Linear| B["16384 维"]
    B -->|ReLU| C["16384 维"]
    C -->|Linear| D["4096 维"]
```

> 原始 Transformer 通常采用 $d_{\text{ff}}=4d_{\text{model}}$

假设输入向量为：$x=[1,2]$

1.线性变换（升维）：

假设权重矩阵为： $W_1= \begin{bmatrix} 1&-1&2&0\\ 2&1&-1&-2 \end{bmatrix}$

那么： $z=xW_1=[5,1,0,-4]$

- 向量从 2 维变成了 4 维。

2.非线性激活

使用 ReLU 激活函数： $\operatorname{ReLU}(z)=\max(0,z)$

因此： $a=[5,1,0,0]$

- 负数被置为零，正数保持不变

3.线性变换（降维）

假设第二个权重矩阵为： $W_2= \begin{bmatrix} 1&2\\ -1&1\\ 2&0\\ 1&3 \end{bmatrix}$

那么： $y=aW_2=[4,11]$



**为什么升维**：

**利用原来的特征构造更多中间特征，为非线性计算提供更大的空间**

- 升维本身并不会凭空增加原始数据的信息量。它的作用是**提供更多可学习的中间特征**，使网络能够表达更加复杂的函数。
- 最后降维是为了保持 Transformer 各层的接口一致，并能够进行残差相加。

**激活函数提供非线性表达能力**



```mermaid
flowchart LR
    subgraph A["Attention：Token 之间交互"]
        X1[x1] --> O1[o1]
        X1 --> O2[o2]
        X1 --> O3[o3]
        X2[x2] --> O2
        X2 --> O3
        X3[x3] --> O3
    end

    subgraph B["FFN：Token 独立计算"]
        Y1[x1] --> F1[FFN] --> Z1[y1]
        Y2[x2] --> F2[FFN] --> Z2[y2]
        Y3[x3] --> F3[FFN] --> Z3[y3]
    end
```

| 对比项                   | Attention                   | FFN            |
| ------------------------ | --------------------------- | -------------- |
| 主要作用                 | 融合上下文信息              | 进一步处理特征 |
| Token 之间交互           | 有                          | 无             |
| 计算方式                 | 动态加权求和                | 非线性向量变换 |
| 参数是否共享给不同 Token | 是                          | 是             |
| 输入输出形状             | 通常一致                    | 一致           |
| 序列长度相关计算量       | 标准 Attention 核心为平方级 | 线性级         |

FFN 也被称为 **Position-wise Feed-Forward Network（逐位置前馈网络）**，意思就是对每个 Token 位置独立执行相同的函数。

```PY
class FFN(nn.Module):
    def __init__(self, hidden_size, intermediate_size):
        super().__init__()

        self.up_proj = nn.Linear(
            hidden_size, intermediate_size
        )
        self.down_proj = nn.Linear(
            intermediate_size, hidden_size
        )

    def forward(self, x):
        x = self.up_proj(x)
        x = torch.relu(x)
        x = self.down_proj(x)
        return x
```





### **SwiGLU**

> 原始 Transformer 使用 ReLU，但 LLaMA、Qwen 等许多现代大模型采用 SwiGLU 结构

SwiGLU FFN 则通常有三个权重矩阵：
$$
\boxed{ y= \left[ \operatorname{SiLU}(xW_{\text{gate}}) \odot(xW_{\text{up}}) \right]W_{\text{down}} }
$$

- 其中 $\odot$ 表示逐元素乘法（Element-wise Multiplication）

```mermaid
flowchart TD
    X["输入 x"] --> G["Gate Projection"]
    X --> U["Up Projection"]
    G --> S["SiLU 激活"]
    S --> M["逐元素乘法"]
    U --> M
    M --> D["Down Projection"]
    D --> Y["输出 y"]
```

三个线性层分别称为：

| 模块        | 作用                     |
| ----------- | ------------------------ |
| `gate_proj` | 生成用于调节特征的向量   |
| `up_proj`   | 生成待处理的中间特征     |
| `down_proj` | 将中间特征映射回隐藏维度 |

**Gate（门控）**：本质上就是通过逐元素乘法来调节另一组数值。 （不同特征被不同程度地调节）

SiLU 的计算公式为：
$$
 \operatorname{SiLU}(x)=x\cdot\sigma(x) =\frac{x}{1+e^{-x}} 
$$

```PY
import torch.nn.functional as F
class SwiGLUFFN(nn.Module):
    def __init__(self, hidden_size, intermediate_size):
        super().__init__()

        self.gate_proj = nn.Linear(
            hidden_size, intermediate_size, bias=False
        )
        self.up_proj = nn.Linear(
            hidden_size, intermediate_size, bias=False
        )
        self.down_proj = nn.Linear(
            intermediate_size, hidden_size, bias=False
        )

    def forward(self, x):
        gate = F.silu(self.gate_proj(x))
        up = self.up_proj(x)

        return self.down_proj(gate * up)
==============
ffn = SwiGLUFFN(
    hidden_size=512,
    intermediate_size=1536
)

x = torch.randn(2, 16, 512)
y = ffn(x)

print(y.shape)
# 预期：torch.Size([2, 16, 512])
```



## 完整Transformer Block

**Transformer Block 是 Transformer 模型中反复堆叠的基本计算模块。** 

一个 Transformer Block 接收一组 Token 向量，经过一系列数学运算，输出一组形状相同、但包含了更多上下文信息和经过进一步特征变换的向量。

> 以 LLaMA、Qwen 等现代 Decoder-only 大模型常见的 **Pre-Norm + GQA + RoPE + SwiGLU** 结构为例

```mermaid
flowchart TD
    X["输入 X：B × S × D"] --> N1[RMSNorm]
    N1 --> Q[Q Projection]
    N1 --> K[K Projection]
    N1 --> V[V Projection]

    Q --> RQ[RoPE]
    K --> RK[RoPE]

    RQ --> A["GQA / MHA"]
    RK --> A
    V --> A
    M[Causal Mask] --> A

    A --> C[Concat Heads]
    C --> O[Output Projection]
    O --> ADD1((Add))
    X --> ADD1

    ADD1 --> H[中间隐藏状态 H]
    H --> N2[RMSNorm]

    N2 --> G[Gate Projection]
    N2 --> U[Up Projection]
    G --> SI[SiLU]
    SI --> MUL((Multiply))
    U --> MUL
    MUL --> DOWN[Down Projection]

    DOWN --> ADD2((Add))
    H --> ADD2

    ADD2 --> Y["输出 Y：B × S × D"]
```

整个 Transformer Block 实际上可以简化为两行代码：

```
x = x + attention(norm1(x))
x = x + ffn(norm2(x))
```

两个子模块：

- **Attention 子模块：** 不同 Token 之间进行信息交换。

  其中 Attention 内部包含 QKV 投影、RoPE、多头注意力计算以及输出投影.

- **FFN 子模块：** 对每个 Token 的向量独立进行非线性变换。

  > **Attention 虽然是 Transformer 的核心机制，但 FFN 往往占据模型的大部分参数**

两个子模块都使用归一化和残差连接。



| 模块              | 数学本质                         | 作用                             |
| ----------------- | -------------------------------- | -------------------------------- |
| RMSNorm           | 向量**放缩**                     | 控制数值尺度                     |
| QKV Projection    | 矩阵乘法                         | 将输入转换成查询、匹配和内容向量 |
| RoPE              | 二维向量旋转                     | **引入位置信息**                 |
| QK MatMul         | 向量内积                         | 计算 **Token 之间的匹配分数**    |
| Causal Mask       | 屏蔽指定矩阵元素                 | **禁止访问未来** Token           |
| Softmax           | 指数运算与归一化                 | 将**匹配分数转换为权重**         |
| Attention × V     | 加权求和                         | 融合其他 Token 的信息            |
| Concat            | 张量拼接                         | **合并多个 Attention Head**      |
| Output Projection | 矩阵乘法                         | 进一步**组合多头输出**           |
| Residual          | 向量加法                         | 在**原始向量上进行增量更新**     |
| SwiGLU FFN        | 矩阵乘法、非线性函数、逐元素乘法 | 对**向量进行非线性变换**         |

```py
import torch.nn.functional as F
class RMSNorm(nn.Module):
    """
    均方根归一化： [不改变向量维度，只调整数值尺度]
    y = x / sqrt(mean(x^2) + eps) * weight
    输入：[B, S, D]
    输出：[B, S, D]
    """
    def __init__(self, hidden_size, eps=1e-6):
        super().__init__()
        # 可学习的缩放参数：[D]
        self.weight = nn.Parameter(
            torch.ones(hidden_size)
        )
        self.eps = eps

    def forward(self, x):
        # 保存原始数据精度
        dtype = x.dtype
        x = x.float()  # [B, S, D]
        # 对每个 Token 的隐藏向量求平方均值
        mean_square = x.pow(2).mean(
            dim=-1, keepdim=True
        )  # [B, S, 1]
        # 计算均方根的倒数
        inv_rms = torch.rsqrt(
            mean_square + self.eps
        )  # [B, S, 1]
        # 广播乘法：调整每个 Token 的数值尺度
        x = x * inv_rms  # [B, S, D]
        x = x * self.weight  # [B, S, D]

        return x.to(dtype)
====================================    
def apply_rope(x, position_ids, base=10000.0):
    """
    对 Q 或 K 向量应用旋转位置编码 RoPE。
    x:            [B, H, S, Dh]
    position_ids: [S]
    返回：[B, H, S, Dh]
    """
    head_dim = x.shape[-1]
    # 为每一对向量元素计算旋转频率
    # [Dh / 2]
    inv_freq = 1.0 / (
        base ** (
            torch.arange(
                0, head_dim, 2,
                device=x.device,
                dtype=torch.float32
            ) / head_dim
        )
    )
    position_ids = position_ids.to(
        device=x.device,
        dtype=torch.float32
    )
    # 每个位置与每组频率相乘，得到旋转角度
    # [S] 外积 [Dh/2] -> [S, Dh/2]
    angles = torch.outer(position_ids, inv_freq)
    # 计算旋转所需的 sin 和 cos
    cos = angles.cos().to(x.dtype)
    sin = angles.sin().to(x.dtype)
    # [S, Dh/2] -> [1, 1, S, Dh/2]
    cos = cos.unsqueeze(0).unsqueeze(0)
    sin = sin.unsqueeze(0).unsqueeze(0)
    # 将相邻元素组成二维向量
    x_even = x[..., 0::2]  # [B, H, S, Dh/2]
    x_odd = x[..., 1::2]   # [B, H, S, Dh/2]
    # 二维旋转公式
    rotated_even = x_even * cos - x_odd * sin
    rotated_odd = x_even * sin + x_odd * cos
    # 将旋转后的元素重新交错排列
    out = torch.stack(
        [rotated_even, rotated_odd],
        dim=-1
    )  # [B, H, S, Dh/2, 2]

    return out.flatten(-2)  # [B, H, S, Dh] 
===========================
class Attention(nn.Module):
    """
    支持 MHA、GQA、MQA 的统一 Attention 模块。
    输入：[B, S, D]
    输出：[B, S, D]
    """
    def __init__(
        self,
        hidden_size,
        num_heads,
        num_kv_heads
    ):
        super().__init__()
        self.num_heads = num_heads
        self.num_kv_heads = num_kv_heads
        # 每个 Head 的向量维度
        self.head_dim = hidden_size // num_heads
        # 每组 KV 对应多少个 Q Head
        self.group_size = num_heads // num_kv_heads

        # Q 投影：512 -> 8 * 64 = 512
        self.q_proj = nn.Linear(
            hidden_size,
            num_heads * self.head_dim,
            bias=False
        )
        # K 投影：512 -> 2 * 64 = 128
        self.k_proj = nn.Linear(
            hidden_size,
            num_kv_heads * self.head_dim,
            bias=False
        )
        # V 投影：512 -> 2 * 64 = 128
        self.v_proj = nn.Linear(
            hidden_size,
            num_kv_heads * self.head_dim,
            bias=False
        )
        # 输出投影：512 -> 512
        self.o_proj = nn.Linear(
            hidden_size,
            hidden_size,
            bias=False
        )

    def forward(self, x, position_ids):
        B, S, D = x.shape
        
        # 1. QKV 投影：三次线性变换
        q = self.q_proj(x)
        # [B, S, Hq * Dh] = [2, 16, 512]
        k = self.k_proj(x)
        # [B, S, Hkv * Dh] = [2, 16, 128]
        v = self.v_proj(x)
        # [B, S, Hkv * Dh] = [2, 16, 128]

        # 2. 拆分 Attention Head
        q = q.reshape(
            B, S, self.num_heads, self.head_dim
        )
        # [2, 16, 8, 64]
        k = k.reshape(
            B, S, self.num_kv_heads, self.head_dim
        )
        # [2, 16, 2, 64]
        v = v.reshape(
            B, S, self.num_kv_heads, self.head_dim
        )
        # [2, 16, 2, 64]

        # 调整维度顺序，方便批量矩阵乘法
        q = q.transpose(1, 2)  # [2, 8, 16, 64]
        k = k.transpose(1, 2)  # [2, 2, 16, 64]
        v = v.transpose(1, 2)  # [2, 2, 16, 64]

        # 3. 对 Q、K 应用 RoPE
        q = apply_rope(q, position_ids)
        k = apply_rope(k, position_ids)

        # q: [2, 8, 16, 64]
        # k: [2, 2, 16, 64]
        # v: [2, 2, 16, 64]

        # 4. GQA：让多个 Q Head 共享 KV
        # 教学实现：显式复制 KV Head
        # 每组 KV 对应 4 个 Q Head
        k = k.repeat_interleave(
            self.group_size, dim=1
        )
        v = v.repeat_interleave(
            self.group_size, dim=1
        )

        # q: [2, 8, 16, 64]
        # k: [2, 8, 16, 64]
        # v: [2, 8, 16, 64]

        # 5. QK 内积：计算匹配分数
        scores = torch.matmul(
            q, k.transpose(-2, -1)
        )

        # Q:   [2, 8, 16, 64]
        # K^T: [2, 8, 64, 16]
        #
        # scores: [2, 8, 16, 16]

        # 缩放匹配分数，控制数值尺度
        scores = scores / math.sqrt(self.head_dim)

        # 6. Causal Mask：屏蔽未来 Token
        mask = torch.triu(
            torch.ones(
                S, S,
                device=x.device,
                dtype=torch.bool
            ),
            diagonal=1
        )  # [16, 16]

        # 将未来 Token 对应的分数设置为负无穷
        # mask 自动广播到 [B, Hq, S, S]
        scores = scores.masked_fill(
            mask, float("-inf")
        )

        # 7. Softmax：分数转换为权重
        attn_weights = F.softmax(
            scores,
            dim=-1,
            dtype=torch.float32
        ).to(q.dtype)

        # [2, 8, 16, 16]
        # 每个 Query 对允许访问的 Key 的权重和为 1

        # 8. 对 Value 进行加权求和
        out = torch.matmul(attn_weights, v)

        # weights: [2, 8, 16, 16]
        # V:       [2, 8, 16, 64]
        #
        # out:     [2, 8, 16, 64]

        # 9. 合并多个 Attention Head
        out = out.transpose(1, 2)
        # [2, 16, 8, 64]

        out = out.contiguous().view(B, S, D)
        # [2, 16, 512]

        # 10. 输出投影
        out = self.o_proj(out)
        # [2, 16, 512]

        return out
=====================
class FFN(nn.Module):
    """
    SwiGLU 前馈神经网络。
    输入：[B, S, D]
    输出：[B, S, D]
    """
    def __init__(self, hidden_size, intermediate_size):
        super().__init__()
        # Gate 投影：512 -> 1536
        self.gate_proj = nn.Linear(
            hidden_size,
            intermediate_size,
            bias=False
        )
        # Up 投影：512 -> 1536
        self.up_proj = nn.Linear(
            hidden_size,
            intermediate_size,
            bias=False
        )
        # Down 投影：1536 -> 512
        self.down_proj = nn.Linear(
            intermediate_size,
            hidden_size,
            bias=False
        )

    def forward(self, x):
        # 两组独立的线性变换（升维）
        gate = self.gate_proj(x)
        # [2, 16, 1536]
        up = self.up_proj(x)
        # [2, 16, 1536]
        # SiLU 非线性激活函数
        gate = F.silu(gate)
        # [2, 16, 1536]
        # 逐元素乘法
        h = gate * up
        # [2, 16, 1536]
        # 线性变换（降维）
        out = self.down_proj(h)
        # [2, 16, 512]

        return out
===========================
class TransformerBlock(nn.Module):
    """
    现代 Decoder-only Transformer Block。
    输入：[B, S, D]
    输出：[B, S, D]
    """
    def __init__(
        self,
        hidden_size=512,
        num_heads=8,
        num_kv_heads=2,
        intermediate_size=1536
    ):
        super().__init__()
        # Attention 之前的归一化
        self.norm1 = RMSNorm(hidden_size)
        # Attention 子模块
        self.attention = Attention(
            hidden_size,
            num_heads,
            num_kv_heads
        )
        # FFN 之前的归一化
        self.norm2 = RMSNorm(hidden_size)
        # FFN 子模块
        self.ffn = FFN(
            hidden_size,
            intermediate_size
        )
    
    def forward(self, x, position_ids):
        # Attention 子模块
        residual = x             # [2, 16, 512]
        x = self.norm1(x)        # [2, 16, 512]
        x = self.attention(
            x, position_ids
        )                        # [2, 16, 512]
        x = residual + x         # [2, 16, 512]

        # FFN 子模块
        residual = x             # [2, 16, 512]
        x = self.norm2(x)        # [2, 16, 512]
        x = self.ffn(x)          # [2, 16, 512]
        x = residual + x         # [2, 16, 512]

        return x
========================
class Transformer(nn.Module):

    def __init__(
        self,
        num_layers=6,
        hidden_size=512,
        num_heads=8,
        num_kv_heads=2,
        intermediate_size=1536
    ):
        super().__init__()

        # 创建多个结构相同、参数独立的 Block
        self.layers = nn.ModuleList([
            TransformerBlock(
                hidden_size,
                num_heads,
                num_kv_heads,
                intermediate_size
            )
            for _ in range(num_layers)
        ])

        self.norm = RMSNorm(hidden_size)

    def forward(self, x, position_ids):

        # 依次执行每一个 Transformer Block
        for layer in self.layers:
            x = layer(x, position_ids)
            # 始终保持 [B, S, D]

        return self.norm(x)
```



一个完整的 Decoder-only Transformer 模型结构如下：

```mermaid
flowchart TD
    T[输入文本] --> TK[Tokenizer]
    TK --> ID[Token IDs]
    ID --> E[Embedding]

    subgraph MODEL["Transformer 主体"]
        B1[Transformer Block 1]
        B2[Transformer Block 2]
        B3[Transformer Block 3]
        BN["..."]
        BL[Transformer Block L]

        B1 --> B2 --> B3 --> BN --> BL
    end

    E --> B1
    BL --> N[Final RMSNorm]
    N --> H[LM Head]
    H --> LOG[Logits]
    LOG --> S[Token Sampling]
    S --> OUT[下一个 Token]
```

| 模块                 | GPU 计算类型             | 常见优化                       |
| -------------------- | ------------------------ | ------------------------------ |
| QKV Projection       | GEMM                     | Fused QKV、量化、Tensor Core   |
| RoPE                 | Element-wise             | Kernel Fusion                  |
| Attention            | 矩阵乘法、Softmax、归约  | FlashAttention、PagedAttention |
| Output Projection    | GEMM                     | 量化、Tensor Parallelism       |
| RMSNorm              | Reduction + Element-wise | Fused RMSNorm                  |
| Residual             | Element-wise Add         | Fused Add RMSNorm              |
| Gate / Up Projection | GEMM                     | Fused Gate-Up Projection       |
| SwiGLU               | Element-wise             | Fused SiLU and Multiply        |
| Down Projection      | GEMM                     | 量化、Tensor Parallelism       |

其中，Attention 是 Block 内需要访问历史 Token KV Cache 的模块，而 FFN、RMSNorm、残差连接都是针对当前处理的 Token 进行计算的。







## 自回归生成

**自回归生成（Autoregressive Generation）就是模型每次预测一个新的 Token，将这个 Token 追加到原来的输入序列中，再继续预测下一个 Token，直到生成结束。**



> 输入：中国的首都是

本质上就是一个循环：不断调用 Transformer 进行前向计算，并将上一次的输出作为下一次的部分输入。

| 轮次 | 模型输入           | 预测的下一个 Token |
| ---- | ------------------ | ------------------ |
| 1    | 中国的首都是       | 北                 |
| 2    | 中国的首都是北     | 京                 |
| 3    | 中国的首都是北京   | 。                 |
| 4    | 中国的首都是北京。 | EOS                |

- EOS（End of Sequence）是表示序列结束的特殊 Token
- 使用大语言模型时，回答通常是逐渐输出的，而不是一次性生成完整的文章

- **自（Auto）**：使用自身之前产生的结果。
- **回归（Regressive）**：根据之前的数据预测后续数据。



假设已有 Token 序列： $x_1,x_2,x_3,\ldots,x_t$

模型计算下一个 Token 的条件概率分布： $P(x_{t+1}\mid x_1,x_2,\ldots,x_t)$

选出下一个 Token 后，将其追加到序列中，再计算： $P(x_{t+2}\mid x_1,x_2,\ldots,x_{t+1})$

整个序列的概率可以分解为：

$P(x_1,\ldots,x_n) =\prod_{t=1}^{n}P(x_t\mid x_{<t})$

- 其中 $x_{<t}$ 表示第 $t$ 个 Token 之前的所有 Token

> **Attention 的本质是“回头看”：**
>
> 新词（位置 $t$）要决定自己该输出什么语义，必须拿着自己的查询向量 **$Q_t$**，去和前面每一个历史词的键向量 **$K_1, K_2, \dots, K_{t-1}$** 做点积 算相关性（“我该重点关注‘天气’还是‘今天’？”），然后再按权重去提取历史词的值向量 **$V_1, V_2, \dots, V_{t-1}$**。
>
> **新词的生成必须用全量历史的 K 和 V：**
>
> 如果丢掉前面词的 $K$ 和 $V$，新词就变成“失忆”状态，不知道上文讲了什么，也就无法做注意力加权求和了。

> 工程上：其实只算“新词的 QKV”，历史词只读不算：
>
> > **历史词的 $K$ 和 $V$ 是固定不变。**
> >
> > 当第 5 个词加入进来时，第 1 个词“今”的 $K_1, V_1$ 不会因为第 5 个词的出现而发生任何改变。
>
> 因此，现代大模型推理引擎（如 vLLM、TensorRT-LLM）都会开启 **KV Cache**



> Attention、FFN、RMSNorm、残差连接，都是为了不断变换 Token 对应的向量。
>
> 但是 Transformer Block 最终输出的仍然是一个隐藏向量，而不是文字：
>
> 例如： $h=[0.2,0.7,-0.3,\ldots]$
>
> 假设 Hidden Size 为 4096，那么这个向量就有 4096 个元素。

接下来需要通过 **LM Head（Language Model Head）** 将这个向量转换为词表中每个 Token 的预测分数。



```mermaid
flowchart TD
    A["输入文本"] --> B[Tokenizer]
    B --> C["Token IDs"]
    C --> D[Embedding]
    D --> E["Token 向量"]
    E --> F["多层 Transformer Block"]
    F --> G["最后一个位置的隐藏向量"]
    G --> H["LM Head：线性变换"]
    H --> I["Logits：词表中每个 Token 的分数"]
    I --> J[Softmax]
    J --> K["Token 概率分布"]
    K --> L[Token Selection / Sampling]
    L --> M["下一个 Token"]
    M --> N["追加到输入序列"]
    N --> C
```

**LM Head **本质上就是一次**矩阵乘法**：

假设：

- Hidden Size = 4096
- Vocabulary Size（词表大小）= 150000

那么：

$W_{\text{lm}}\in\mathbb R^{4096\times150000}$

$\text{logits}=hW_{\text{lm}}$

维度变化：

$[1,4096]\times[4096,150000] \rightarrow[1,150000]$

得到 150000 个数值，每个数值对应词表中的一个 Token。

这些数值称为 **Logits（未经概率归一化的预测分数）**



**从预测分数中选择 Token**：

| 方法            | 本质                                   |
| --------------- | -------------------------------------- |
| Greedy Decoding | 直接选**择分数最高**的 Token           |
| Random Sampling | 根据概率分布随机抽样                   |
| Temperature     | **调整概率分布**的**集中程度**         |
| Top-K           | 只允许从概率最高的 K 个 Token 中采样   |
| Top-P           | 从累计概率达到指定阈值的候选集合中采样 |

这些方法统称为 Token Selection / Sampling 策略。

-  Greedy Decoding 可以直接对 Logits 执行 `argmax`，不需要实际计算 Softmax

```py
import torch

@torch.inference_mode()
def generate(model, input_ids, max_new_tokens, eos_id):

    for _ in range(max_new_tokens):

        # 1. Transformer 前向计算
        logits = model(input_ids).logits

        # 2. 取最后一个位置的预测分数
        next_logits = logits[:, -1, :]

        # 3. 选择分数最高的 Token
        next_token = next_logits.argmax(
            dim=-1, keepdim=True
        )

        # 4. 追加到输入序列
        input_ids = torch.cat(
            [input_ids, next_token], dim=-1
        )

        # 5. 判断是否结束
        if next_token.item() == eos_id:
            break

    return input_ids
```

**训练可以并行，而生成必须串行**:

- **训练阶段** ：假设训练数据为：“我 喜欢 学习 编程”

训练时，完整的正确序列已经知道了。

| 输入位置 | 预测目标 |
| -------- | -------- |
| 我       | 喜欢     |
| 喜欢     | 学习     |
| 学习     | 编程     |

因此，可以在一次 Transformer 前向计算中同时计算多个位置的预测结果，再计算 Loss。

Causal Mask 保证每个位置只能访问自身和之前的 Token，不能提前看到预测目标。

- **推理阶段**：模型事先不知道下一个 Token 是什么，存在严格的数据依赖关系。



**自回归生成存在的性能问题**：

每生成一个新 Token，都重新计算之前已经处理过的 Token，造成大量重复计算。

由于 Decoder-only Transformer 使用 Causal Attention，追加新 Token 不会改变之前 Token 的隐藏状态（在模型和位置规则不变的情况下）。

因此，可以将历史 Token 的 K 和 V 保存下来，供后续计算使用。

这就是 **KV Cache**。

| 对比项                   | Prefill               | Decode                    |
| ------------------------ | --------------------- | ------------------------- |
| 作用                     | 处理用户输入          | 持续生成新 Token          |
| 单请求每轮新处理的 Token | 通常多个              | 通常一个                  |
| KV Cache                 | 建立                  | 读取并追加                |
| 执行方式                 | 大量并行计算          | 迭代计算                  |
| 典型性能瓶颈             | 计算能力              | 显存带宽                  |
| 主要延迟指标             | TTFT（首 Token 延迟） | TPOT（每输出 Token 耗时） |

```mermaid
flowchart TD
    A["用户输入 Prompt"] --> B["Prefill：并行处理输入 Token"]
    B --> C["建立 KV Cache"]
    C --> D["生成第一个新 Token"]
    D --> E["Decode：处理最新 Token"]
    E --> F["读取历史 KV Cache"]
    F --> G["追加新的 KV"]
    G --> H["预测下一个 Token"]
    H --> I{"是否结束？"}
    I -->|否| E
    I -->|是| J[返回结果]
```

| 技术                 | 解决的问题                            |
| -------------------- | ------------------------------------- |
| KV Cache             | 避免历史 Token 的重复计算             |
| PagedAttention       | 高效管理不断增长的 KV Cache           |
| Continuous Batching  | 让多个请求共享 GPU 计算资源           |
| Prefix Caching       | 避免相同输入前缀的重复计算            |
| Chunked Prefill      | 避免长输入计算长时间阻塞 Decode       |
| CUDA Graph           | 减少重复迭代的 Kernel Launch 开销     |
| Speculative Decoding | 减少串行生成轮数                      |
| PD 分离              | 分别优化 Prefill 和 Decode 的资源使用 |



## 大模型参数













## 训练流程

**Transformer 只是一个参数化的计算结构，本身并不具备任何知识。大模型训练的本质，就是通过不同的数据、损失函数和训练策略，不断调整这个结构中的参数，使其具备我们期望的能力。**

> **Transformer 决定模型如何计算，预训练决定模型获得怎样的基础能力，后训练进一步塑造模型的能力与输出行为，而推理引擎决定如何高效地执行训练好的模型**

```
Transformer 网络结构
初始化参数：Embedding、Attention、FFN 等

预训练（Pre-training）

海量文本 + Next Token Prediction
学习语言规律、知识、代码及基础推理能力

Base Model（基座模型）


后训练（Post-training）
监督微调（SFT）
学习如何理解指令、回答问题

偏好优化 / 强化学习
RLHF、DPO、RLVR 等提高回答质量、推理能力、安全性等


Instruct / Chat / Reasoning Model
面向用户或具体任务的模型

模型部署与推理（Inference）
vLLM、SGLang、TensorRT-LLM 等
```

- **后训练本质上就是在预训练得到的模型参数基础上，继续进行训练和参数更新。**

- 后训练不一定会修改全部参数：

  | 训练方式            | 参数更新方式                         |
  | ------------------- | ------------------------------------ |
  | Full Fine-tuning    | 更新全部可训练参数                   |
  | Partial Fine-tuning | 冻结部分层，只更新指定参数           |
  | LoRA                | 冻结原始权重，训练额外的低秩矩阵     |
  | QLoRA               | 冻结量化后的原始权重，训练 LoRA 参数 |

- **灾难性遗忘（Catastrophic Forgetting）**：后训练 有可能把预训练 学到的知识 破坏。

  为了减少这种问题，通常会采用较小的学习率、控制训练步数、混入通用训练数据、冻结部分参数，或者在优化目标中引入参考模型约束。

> **预训练、SFT、DPO、RL 都是在优化同一个参数化函数，只是训练数据和优化目标不同**



**预训练（Pre-training）**：

核心任务非常简单：**给定前面的 Token，预测下一个 Token。**

模型最初的参数是随机初始化的，因此预测结果基本不准确。

通过计算预测误差、反向传播、更新参数，模型逐渐学会如何预测下一个 Token。

这个过程在海量文本上不断重复。

```
原始训练文本

Tokenizer
文本转换为 Token ID

Embedding

↓

Transformer Block × N

↓

LM Head
预测下一个 Token 的概率

Cross Entropy Loss
计算预测结果与真实答案的误差

Backward + Optimizer
反向传播计算梯度，更新模型参数，重复训练
```

所有可训练参数，都可以在这个过程中被联合更新，包括：

- Embedding 矩阵。
- Q、K、V 投影矩阵。
- Attention 输出投影矩阵。
- FFN 中的权重矩阵。
- RMSNorm 中的可学习参数。
- LM Head 输出矩阵。

**损失函数**：

通常使用交叉熵损失（Cross Entropy Loss）：
$$
\mathcal L=-\frac{1}{T}\sum_{t=1}^{T}
\log P_\theta(x_t\mid x_{<t})
$$
其中：

- $T$：参与损失计算的 Token 数量。
- $\theta$：模型的全部可训练参数。
- $x_t$：当前位置的真实 Token。
- $P_\theta$：模型预测真实 Token 的概率

正确答案的预测概率越高，损失越小。训练就是通过优化参数，使训练数据上的平均损失不断降低。



想要准确预测下一个词，模型就必须从数据中学习各种规律。

| 训练文本                             | 有助于预测的知识或规律 |
| ------------------------------------ | ---------------------- |
| 法国的首都是巴黎                     | 地理知识               |
| 1 + 1 = 2                            | 数学规律               |
| `for i in range(10):`                | Python 语法            |
| 水在标准大气压下达到100℃时沸腾       | 物理知识               |
| 小明把苹果放进冰箱，苹果现在位于……   | 上下文关系             |
| 所有人都会死亡，苏格拉底是人，因此…… | 逻辑推理模式           |

为了降低预测误差，模型逐渐将这些规律编码到网络参数中。

**预训练的本质是利用海量数据进行自监督学习（Self-supervised Learning）。** 不需要人工逐条标注答案，因为原始文本本身就可以提供训练标签。



## 后训练

**还需要后训练**：

预训练的目标和用户使用模型的目标并不完全一致。

例如 预训练只要求模型：

> 根据已有文本，预测接下来最可能出现的文本。

但用户希望模型：

> 理解我的指令，并给出准确、有帮助、符合要求的答案。

这两个目标存在差异

> 预训练模型也可能正确回答问题，但它没有被专门训练成稳定遵循用户指令的助手。
>
> 因此，需要通过后训练进一步调整模型参数和输出行为



**后训练第一阶段：监督微调（SFT, Supervised Fine-Tuning）**

本质还是普通的神经网络训练：**网络结构基本不变，通常仍然使用交叉熵损失，主要区别在于训练数据和参与损失计算的位置。**

预训练数据通常是普通文本；SFT 数据通常是组织好的指令与回答：

```
{
    "instruction": "解释什么是操作系统",
    "response": "操作系统是管理计算机硬件和软件资源的系统软件。"
}
```

经过 Chat Template 处理之后，可能变成：

```
<user>
解释什么是操作系统
<assistant>
操作系统是管理计算机硬件和软件资源的系统软件。
<end>
```

然后仍然使用 Next Token Prediction 进行训练。

不过，在典型的指令微调中，通常只对 Assistant 回答部分计算 Loss。

- SFT 让模型学习如何**遵循指令**、进行多轮对话、按照**指定格式输出**，以及完成特定任务。
- SFT 也可以让模型获得新的领域知识和能力，并不只是调整回答格式。



**后训练第二阶段：偏好优化与强化学习**：

SFT 仍然存在一个问题：它主要是在模仿已有的标准答案。

但是，对于很多问题，并不存在唯一的标准答案。

模型可能给出多个不同的回答：

| 回答 | 内容                                             | 评价         |
| ---- | ------------------------------------------------ | ------------ |
| A    | 因为 KV Cache 可以加速推理。                     | 正确但不充分 |
| B    | 缓存历史 Token 的 K、V，避免 Decode 时重复计算。 | 准确且清晰   |
| C    | KV Cache 用于缓存模型权重。                      | 错误         |

我们希望模型更倾向于生成 B，而不是 A 或 C。

这就是偏好优化和强化学习可以解决的问题。

1.**RLHF（基于人类反馈的强化学习, Reinforcement Learning from Human Feedback）**

```mermaid
flowchart TD
    A[输入 Prompt] --> B[模型生成多个回答]
    B --> C[人类对回答进行偏好排序]
    C --> D[训练 Reward Model]
    D --> E[对模型新生成的回答进行评分]
    E --> F[强化学习算法更新模型参数]
    F --> G[模型更倾向于生成高奖励回答]
```

典型的 RLHF 流程先训练一个奖励模型（Reward Model），然后通过强化学习算法，例如 PPO，调整语言模型的参数。

2.**DPO（直接偏好优化 , Direct Preference Optimization）**

DPO 使用类似这样的偏好数据：

```json
{
    "prompt": "解释KV Cache",
    "chosen": "缓存历史Token的K和V，避免重复计算。",
    "rejected": "KV Cache用于缓存模型权重。"
}
```

通过专门设计的损失函数，**直接优化模型**对优选回答和劣选回答的**相对偏好**。

与典型 RLHF 相比，DPO 不需要单独训练奖励模型，也不需要执行传统的在线强化学习循环。

3.**RLVR（基于可验证奖励的强化学习, Reinforcement Learning with Verifiable Rewards）**

对于数学、代码等任务，可以通过程序自动判断答案是否正确，而不需要人工评价每个回答。

这类方法可以用于提升模型的数学、代码和复杂推理能力，也是训练 Reasoning Model 的重要方法之一。

```
输入：求解 3x + 5 = 20

x = 5
验证答案+1
Reward

PPO / GRPO 等强化学习算法
更新模型参数，提高获得高奖励的输出概率
```



| 比项             | 预训练             | SFT              | DPO          | 强化学习               |
| ---------------- | ------------------ | ---------------- | ------------ | ---------------------- |
| 主要目的         | 学习通用知识和能力 | 学习指令遵循     | 优化输出偏好 | 优化任务表现           |
| 训练数据         | 海量原始文本       | 指令与回答       | 优劣回答对   | Prompt、生成结果与奖励 |
| 优化目标         | 下一个 Token       | 目标回答的 Token | 相对偏好     | 期望奖励               |
| 损失函数         | 交叉熵             | 通常为交叉熵     | 偏好损失     | RL 优化目标            |
| 更新模型参数     | 是                 | 是               | 是           | 是                     |
| 必须在线生成回答 | 否                 | 否               | 否           | 典型在线 RL 需要       |
| 典型产物         | Base Model         | Instruct Model   | 偏好对齐模型 | 对齐或推理增强模型     |



```py
# 简化 预训练
import torch
import torch.nn.functional as F

# 已经实现好的 Decoder-only Transformer
model = Transformer(config).cuda()

optimizer = torch.optim.AdamW(
    model.parameters(),
    lr=3e-4
)

model.train()

for tokens in dataloader:

    tokens = tokens.cuda()  # [B, T+1]

    # 输入和标签错开一个位置
    x = tokens[:, :-1]     # [B, T]
    y = tokens[:, 1:]      # [B, T]

    # Transformer 前向计算
    logits = model(x)      # [B, T, vocab_size]

    # 计算所有有效 Token 位置的预测误差
    loss = F.cross_entropy(
        logits.reshape(-1, logits.size(-1)),
        y.reshape(-1)
    )

    # 清空梯度
    optimizer.zero_grad()

    # 反向传播，计算参数梯度
    loss.backward()

    # 更新模型参数
    optimizer.step()
```

后训练并不需要重新实现 Transformer，而是**加载预训练好的模型权重，更换训练数据和损失函数，继续进行梯度计算与参数更新**。

```py
import torch
import torch.nn.functional as F

# 网络结构与预训练阶段一致
model = Transformer(config).cuda()

# 加载预训练得到的参数，而不是从零开始训练
model.load_state_dict(
    torch.load("pretrained_model.pt")
)

optimizer = torch.optim.AdamW(
    model.parameters(),
    lr=1e-5
)

model.train()
```

- 后训练的学习率通常比预训练更小，避免参数更新幅度过大，破坏已有能力

```py
def sft_step(prompt, response):
    # 简化处理，假设角色标记已注册到 tokenizer
    prompt_ids = tokenizer.encode(
        f"<user>{prompt}<assistant>",
        add_special_tokens=False
    )

    response_ids = tokenizer.encode(
        response,
        add_special_tokens=False
    ) + [tokenizer.eos_token_id]

    # 拼接完整序列
    tokens = torch.tensor(
        prompt_ids + response_ids,
        device="cuda"
    ).unsqueeze(0)  # [1, T]

    # 构造训练标签
    labels = tokens.clone()  # [1, T]

    # Prompt 部分不计算 Loss
    labels[:, :len(prompt_ids)] = -100

    # 输入和标签错开一个位置
    x = tokens[:, :-1]  # [1, T-1]
    y = labels[:, 1:]   # [1, T-1]

    # Transformer 前向计算
    logits = model(x)   # [1, T-1, vocab_size]

    # 交叉熵损失
    loss = F.cross_entropy(
        logits.reshape(-1, logits.size(-1)),
        y.reshape(-1),
        ignore_index=-100
    )

    # 反向传播与参数更新
    optimizer.zero_grad()
    loss.backward()
    optimizer.step()

    return loss.item()


# 训练循环
for epoch in range(3):
    for sample in dataset:
        loss = sft_step(
            sample["prompt"],
            sample["response"]
        )
```

| 对比          | 预训练           | SFT                |
| ------------- | ---------------- | ------------------ |
| 初始参数      | 通常随机初始化   | 预训练模型参数     |
| 输入数据      | 原始文本         | Prompt + Response  |
| Loss 计算范围 | 所有有效预测位置 | 通常只计算回答部分 |
| 损失函数      | Cross Entropy    | Cross Entropy      |
| Forward       | 相同             | 相同               |
| Backward      | 相同             | 相同               |
| Optimizer     | 通常 AdamW       | 通常 AdamW         |

> **SFT 本质上还是 Next Token Prediction，只是使用了更有针对性的训练数据和 Loss Mask。**
>
> 注意，Prompt 虽然不直接计算 Loss，但仍然参与 Attention 计算，也会通过回答部分的损失间接参与梯度传播。

SFT 是告诉模型正确答案是什么，而 DPO 是告诉模型哪个答案更好。

DPO 需要两个模型：

1. Policy Model：正在训练的模型（参数持续更新）
2. **Reference Model**：参考模型，通常为 SFT 模型（参数保持冻结）

```py
def sequence_log_prob(model, prompt_ids, response_ids):
	'''
	公共函数，用于计算给定 Prompt 时，模型生成整个 Response 的对数概率
	'''
    tokens = torch.tensor(
        prompt_ids + response_ids,
        device="cuda"
    ).unsqueeze(0)  # [1, T]

    x = tokens[:, :-1]  # [1, T-1]
    y = tokens[:, 1:]   # [1, T-1]

    logits = model(x)   # [1, T-1, V]

    # 将 logits 转换为对数概率
    log_probs = F.log_softmax(
        logits, dim=-1
    )  # [1, T-1, V]

    # 取出实际目标 Token 对应的对数概率
    token_log_probs = log_probs.gather(
        dim=-1,
        index=y.unsqueeze(-1)
    ).squeeze(-1)  # [1, T-1]

    # 只保留 Response 部分
    response_log_probs = token_log_probs[
        :, len(prompt_ids) - 1:
    ]

    # 整个回答的对数概率
    return response_log_probs.sum()
```

```py
# DPO 核心训练代码
import copy

# 假设 model 已经完成 SFT
policy_model = model

# 复制一个参考模型，并冻结参数
reference_model = copy.deepcopy(model)
reference_model.requires_grad_(False)
reference_model.eval()

optimizer = torch.optim.AdamW(
    policy_model.parameters(),
    lr=1e-6
)

beta = 0.1


def dpo_step(prompt_ids, chosen_ids, rejected_ids):

    # 当前模型对两个回答的对数概率
    policy_chosen = sequence_log_prob(
        policy_model, prompt_ids, chosen_ids
    )

    policy_rejected = sequence_log_prob(
        policy_model, prompt_ids, rejected_ids
    )

    # 参考模型不需要计算梯度
    with torch.no_grad():
        ref_chosen = sequence_log_prob(
            reference_model, prompt_ids, chosen_ids
        )

        ref_rejected = sequence_log_prob(
            reference_model, prompt_ids, rejected_ids
        )

    # 当前模型对两个回答的偏好程度
    policy_ratio = policy_chosen - policy_rejected

    # 参考模型对两个回答的偏好程度
    ref_ratio = ref_chosen - ref_rejected

    # DPO Loss
    loss = -F.logsigmoid(
        beta * (policy_ratio - ref_ratio)
    )

    # 更新当前模型
    optimizer.zero_grad()
    loss.backward()
    optimizer.step()

    return loss.item()
```

- **DPO 仍然是普通的 Forward、Loss、Backward、Optimizer，只是将交叉熵损失换成了偏好优化损失。**

RLVR（基于可验证奖励的强化学习）：与前两种方法最大的区别是：**训练过程中需要让模型自己进行自回归生成。**

- 不直接要求模型模仿标准答案，而是让模型尝试生成多个答案，再通过程序判断答案是否正确。

```py
# 实现自回归生成
@torch.no_grad()
def generate(model, prompt_ids, max_new_tokens=32):
    tokens = torch.tensor(
        prompt_ids,
        device="cuda"
    ).unsqueeze(0)  # [1, T]

    response_ids = []

    for _ in range(max_new_tokens):
		'''
		最原始的大模型推理引擎
		'''
        # 完整序列前向计算
        logits = model(tokens)  # [1, T, V]

        # 只取最后一个位置
        next_logits = logits[:, -1, :]  # [1, V]

        probs = F.softmax(next_logits, dim=-1)

        # 按概率随机采样下一个 Token
        next_token = torch.multinomial(
            probs, num_samples=1
        )  # [1, 1]

        token_id = next_token.item()
        response_ids.append(token_id)

        # 将新 Token 拼接到输入序列
        tokens = torch.cat(
            [tokens, next_token], dim=1
        )

        if token_id == tokenizer.eos_token_id:
            break

    return response_ids

# 奖励函数
def reward_function(response, correct_answer):

    if response.strip() == correct_answer.strip():
        return 1.0

    return 0.0
```

- 实际项目中，奖励函数也可以是代码单元测试、数学答案验证器或者其他任务评价程序。

```py
def rl_step(prompt, correct_answer, group_size=8):

    # 简化：关闭 Dropout，使生成和概率计算一致
    # eval() 不会关闭梯度计算
    model.eval()

    prompt_ids = tokenizer.encode(prompt)

    responses = []
    rewards = []

    # 第一阶段：Rollout，执行模型推理
    for _ in range(group_size):

        response_ids = generate(model, prompt_ids)

        response = tokenizer.decode(
            response_ids,
            skip_special_tokens=True
        )

        # 计算奖励
        reward = reward_function(
            response, correct_answer
        )

        responses.append(response_ids)
        rewards.append(reward)

    rewards = torch.tensor(
        rewards,
        dtype=torch.float32,
        device="cuda"
    )

    # 使用其他样本的平均奖励作为基线
    # group_size 必须大于 1
    baseline = (
        rewards.sum() - rewards
    ) / (group_size - 1)

    advantages = rewards - baseline

    # 第二阶段：重新 Forward，计算梯度
    losses = []

    for response_ids, advantage in zip(
        responses, advantages
    ):

        # 复用 DPO 部分实现的函数
        log_prob = sequence_log_prob(
            model,
            prompt_ids,
            response_ids
        )

        # Policy Gradient Loss
        loss = -advantage * log_prob

        losses.append(loss)

    loss = torch.stack(losses).mean()

    # 第三阶段：更新模型参数
    optimizer.zero_grad()
    loss.backward()
    optimizer.step()

    return {
        "loss": loss.item(),
        "mean_reward": rewards.mean().item()
    }
```



将所有细节去掉之后，你会发现三种训练方式的代码结构非常相似。

### **SFT**

```
logits = model(tokens)
loss = cross_entropy(logits, labels)
loss.backward()
optimizer.step()
```

学习标准答案。

### **DPO**

```
chosen_prob = model_log_prob(chosen)
rejected_prob = model_log_prob(rejected)
loss = preference_loss( 
	chosen_prob, rejected_prob, ref_probs)
loss.backward()
optimizer.step()
```

学习回答之间的相对偏好。

### **RL**

```py
# model.generate() 工业级强化学习系统中，可能就是一个独立的、多 GPU 的分布式推理服务
responses = model.generate(prompts) 

rewards = verify(responses)
log_probs = model_log_prob(responses)
loss = policy_gradient_loss(
	log_probs, rewards)

# loss 与 optimizer 可能由另一个分布式训练系统负责
loss.backward()
optimizer.step()
```

根据自己生成的回答及其奖励进行学习

| 对比项           | SFT            | DPO                | 上述在线 RL          |
| ---------------- | -------------- | ------------------ | -------------------- |
| Transformer 结构 | 不变           | 不变               | 不变                 |
| 训练数据         | 预先准备       | 预先准备           | 动态生成回答         |
| 反向传播         | 需要           | 需要               | 需要                 |
| 参考模型         | 不需要         | 需要               | 简化版不需要         |
| 奖励函数         | 不需要         | 不需要显式奖励函数 | 需要                 |
| 自回归生成       | 不需要         | 不需要             | 需要                 |
| KV Cache         | 通常不需要     | 通常不需要         | Rollout 阶段非常有用 |
| 推理引擎         | 不需要独立引擎 | 不需要独立引擎     | 工业级系统通常使用   |



**强化学习后训练需要 RL Infra**：

强化学习代码中，实际上存在两个不同的计算任务：

- 独立的、多 GPU 的分布式推理服务 `responses = model.generate(prompts)`
- 另一个分布式训练系统负责 `loss.backward()   optimizer.step()`

如何高效地组织这两个系统，减少 GPU 空闲时间、降低权重同步开销、提高 Rollout 吞吐量，就是 RL Infra 的核心工程问题之一

```mermaid
flowchart TD
    A[Prompt Dataset] --> B[Rollout Engine]
    B --> C[生成大量 Response]
    C --> D[Reward Function]
    D --> E[Training Engine]
    E --> F[Forward + Backward + Optimizer]
    F --> G[更新后的模型权重]
    G -->|Weight Synchronization| B
```



| 模块                   | 工业级实现示例    | 核心系统问题                   |
| ---------------------- | ----------------- | ------------------------------ |
| Rollout Engine         | vLLM、SGLang      | 推理吞吐量、KV Cache、Batching |
| Reward                 | 验证器、奖励模型  | 并行执行、任务调度             |
| Training Engine        | FSDP、Megatron-LM | 显存管理、分布式通信           |
| Weight Synchronization | NCCL 等通信机制   | 权重传输、数据布局转换         |
| 整体调度               | Ray 等            | GPU 资源分配、训推协同         |



### **PPO**、**GRPO** 和 **DPO**

后训练（LLM Post-Training）阶段用来对齐人类偏好或增强推理能力的三大核心优化算法：

- **PPO（Proximal Policy Optimization，近端策略优化）**：经典的在线强化学习（Online RL）算法。需要同时维护 Actor、Critic（价值网络）、Reward Model（奖励模型）和 Reference Model（参考模型）共 4 个模型，通过限制策略更新幅度来保证训练稳定，但显存占用极高、工程链路复杂。
- **GRPO（Group Relative Policy Optimization，组相对策略优化）**：由 DeepSeek 提出、专为推理训练优化的在线 RL 算法（DeepSeek-R1 核心算法）。它**砍掉了庞大的 Critic 网络**，通过对同一个 Prompt 采样一组（Group）输出并计算组内相对奖励来估计优势（Advantage），大幅降低了显存开销并提升了复杂推理任务的训练效率。
- **DPO（Direct Preference Optimization，直接偏好优化）**：无需在线采样的**离线（Offline）\**偏好对齐算法。它通过数学变换将奖励函数隐式地表示为策略概率与参考策略概率之比，从而\**既不需要 Reward Model，也不需要 Critic 和在线 Rollout**，直接用成对的偏好数据（Chosen vs. Rejected）做类似监督微调（SFT）的交叉熵优化。



在预训练和监督微调（SFT）之后，LLM 已经学会了“如何续写”和“如何遵循指令”，但仍面临两个核心痛点：

1. **对齐（Alignment）**：如何让模型输出更符合人类价值观（安全、有用、诚实）？
2. **推理增强（Reasoning）**：如何让模型通过长思维链（Chain-of-Thought）自主探索出数学、代码等复杂问题的正确答案？

本质上是一个**带约束的期望奖励最大化问题**：我们希望优化策略模型 $\pi_\theta(y\vert{}x)$，使其生成的回答 $y$ 获得尽可能高的奖励 $r(x, y)$，同时不要偏离初始的 SFT 参考模型 $\pi_{\text{ref}}(y\vert{}x)$ 太远（防止语言能力退化或发生 Reward Hacking）：
$$
\large \max_{\pi_\theta} \mathbb{E}_{x \sim \mathcal{D}, y \sim \pi_\theta(y\vert{}x)} \left[ r(x, y) \right] - \beta \, \mathbb{D}_{\text{KL}}\left( \pi_\theta(y\vert{}x) \,\Vert{}\, \pi_{\text{ref}}(y\vert{}x) \right)
$$
其中 $\beta$ 是控制 KL 散度（KL Divergence）惩罚强度的超参数。**PPO、GRPO 和 DPO 的核心区别，就在于如何求解上述优化目标。**



#### ① PPO：配备“随行裁判”的在线试错

- **机制**：模型（Actor）现场回答问题（Rollout），打分器（Reward Model）给出总分；同时，一个与 Actor 同样大小的评估员（Critic）负责预测每个 Token 位置的预期得分（Value），用来计算当前动作比平均水平好多少（Advantage）。为了防止步子迈太大扯着蛋，PPO 引入了“裁剪（Clipping）”机制，强行把新旧策略的概率比值限制在 $[1-\epsilon, 1+\epsilon]$ 区间内。
- **痛点**：在 LLM 场景下，Critic 网络通常需要和 Actor 同样大小（例如都是 70B 参数），且只能在整条序列生成完后才能获得稀疏奖励（Sparse Reward），导致 Critic 很难训练准，且显存和计算资源极其吃紧。

#### ② GRPO：用“小组内部排名”替代 Critic

- **机制**：既然训练一个千亿参数的 Critic 既贵又不准，GRPO 干脆去掉了 Critic。面对同一个问题 $x$，让 Actor 一口气生成 $G$ 个不同的回答 $\{y_1, y_2, \dots, y_G\}$，用奖励函数（或规则验证器，如数学答案对错）分别打出 $G$ 个分数 $\{r_1, r_2, \dots, r_G\}$。然后计算**组内均值和标准差**，把每个回答的得分做归一化，直接当作该回答的优势值（Advantage）——比组内平均分高的回答就奖励，低的就惩罚。
- **优势**：直接省掉整个 Critic 模型的显存和反向传播计算量，且天然契合数学、代码等具有可验证奖励（RLVR）的任务。

#### ③ DPO：绕过强化学习的“静态对比学习”

- **机制**：DPO 作者发现，上述 KL 约束奖励最大化问题存在解析解（Closed-form Solution）：最优策略 $\pi^*$ 与奖励函数 $r(x, y)$ 之间有一一对应的数学映射。将这个映射代入经典的 Bradley-Terry 人类偏好模型后，未知的奖励函数 $r(x, y)$ 被完美消去了！
- **优势**：训练时不需要模型现场生成文本（无 Rollout），也不需要 Reward Model 和 Critic。只需要准备好离线数据集 $(x, y_w, y_l)$（$y_w$ 是人类偏好的回答，$y_l$ 是被拒绝的回答），直接通过梯度下降提高 $y_w$ 相对于参考模型的概率、压低 $y_l$ 的概率即可。



| **对比维度**                      | **PPO**                                                      | **GRPO**                                                     | **DPO**                                                      |
| --------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| **学习范式**                      | Online RL（在线策略优化）                                    | Online RL（在线策略优化）                                    | Offline Preference Learning（离线偏好优化）                  |
| **常驻显存模型数量**              | **4 个**（Actor, Critic, RM, Ref）                           | **2 ~ 3 个**（Actor, Ref；若用规则验证则无需 RM）            | **2 个**（Actor, Ref；甚至可提前离线算好 Ref 的 LogProb 降至 **1 个**） |
| **核心系统瓶颈**                  | **自回归 Rollout 生成**（Memory-bandwidth bound）与多模型协同调度、权重同步开销 | **长序列 Rollout 生成**（尤其是 Reasoning 场景下输出长达数万 Token 导致的长尾延迟） | **纯前向/反向传播计算**（Compute bound），无推理引擎耦合，工程极其简单 |
| **Credit Assignment（信用分配）** | Token 级（依赖 Critic 逐 Token 预测价值）                    | Outcome / Sequence 级（同组内同一条序列的所有 Token 共享同一个归一化优势 $\hat{A}_i$） | Sequence 级（对整条回答的对数概率求和）                      |
| **常见工程痛点**                  | Critic 冷启动困难、训练不稳定、集群资源调度复杂              | 组内所有回答全对或全错时梯度消失（$\text{std}=0$）；超长思维链导致 GPU 空转 | 容易过拟合离线分布（Out-of-distribution 泛化差）；容易出现 Chosen 和 Rejected 概率同时下降的退化现象 |







## **训练与推理**

训练目标是预测下一个 Token，但**预训练时不需要真的逐个生成 Token**。

因为训练文本已经完整存在，可以利用 Causal Mask 同时计算所有位置的预测结果。

- 真实序列已知，一次 Forward 就能计算多个位置的 Loss，这种方式称为 Teacher Forcing

**训练：多个位置并行计算**

**推理：自回归逐步生成**

- 训练和推理虽然使用相同的 Transformer 结构，却具有不同的性能特点

| 阶段           | 主要系统问题                    | 对应技术                      |
| -------------- | ------------------------------- | ----------------------------- |
| 预训练         | 海量计算、显存不足、多 GPU 通信 | DP、TP、PP、FSDP、ZeRO        |
| SFT            | 训练显存、数据组织、低成本微调  | LoRA、Packing、混合精度       |
| 强化学习后训练 | 大规模生成、训练与推理协同      | RL Infra、Rollout、训推一体化 |
| 推理部署       | 延迟、吞吐量、显存管理、调度    | vLLM、SGLang、KV Cache        |

- 强化学习训练过程中，需要反复调用推理引擎生成大量回答，再根据奖励更新模型参数，然后将新的参数同步给推理引擎。

  因此 **RL Infra 同时涉及分布式训练、分布式推理、资源调度和权重同步**





## 微调









## Reasoning Model

**Reasoning（推理、逻辑推理）**，Reasoning Model 就是通常所说的**推理模型或深度思考模型**。

| 术语      | 含义                                         |
| --------- | -------------------------------------------- |
| Inference | 执行已经训练好的模型，进行前向计算并生成结果 |
| Reasoning | 模型进行逻辑分析、数学推导、问题求解的能力   |

Reasoning Model 的区别在于它通常经过专门训练，更擅长复杂问题求解、分步分析和检查答案。

- 可能生成更多中间推理 Token，再给出最终答案

```
普通模型的生成过程
Prompt  -> Answer Tokens


典型 Reasoning Model 的生成过程
Prompt ->  Reasoning Tokens  ->Answer Tokens
```

例如：

```
<think>
先计算涨价后的价格：
100 * 1.2 = 120
再计算降价后的价格：
120 * 0.8 = 96
</think>

最终价格是96元。
```

- `<think>` 本身并没有特殊的数学计算能力，它只是用于区分推理过程与最终回答的标记

 **Chain of Thought（CoT，思维链）**：这种利用中间生成步骤辅助问题求解的方法。



**Reasoning 能力是怎么训练出来**：

以下训练方式获得或增强：

| 训练方式             | 作用                                     |
| -------------------- | ---------------------------------------- |
| Pre-training         | 从数学、代码、逻辑等文本中学习基础能力   |
| SFT                  | 模仿包含详细解题过程的训练数据           |
| RLVR                 | 通过验证答案是否正确，强化有效的求解行为 |
| Distillation（蒸馏） | 学习其他强模型生成的推理数据             |

- 依然是在修改 Transformer 的参数



Reasoning Model 通常会带来：

- 更长的 Decode 时间。
- 更大的 KV Cache 显存占用。
- 更高的推理计算成本。
- 更复杂的长短请求混合调度问题。
- 更高的推理引擎吞吐量优化需求。

这种通过增加推理阶段的计算量来提高模型求解能力的思路，称为 **Test-time Scaling（推理时扩展计算）**。它也可以通过多次采样、搜索和验证等方式实现，不仅仅是生成更长的思维链。



| 模型类型        | 主要目标                   |
| --------------- | -------------------------- |
| Base Model      | 学习通用知识和文本预测     |
| Instruct Model  | 遵循用户指令，完成指定任务 |
| Reasoning Model | 增强复杂问题分析与求解能力 |

- Reasoning Model 通常也具备指令遵循能力







## 蒸馏

**蒸馏（Knowledge Distillation，知识蒸馏）的本质，就是使用一个已经训练好的模型的输出作为训练数据或监督信号，去训练另一个模型。**

通常将能力较强的大模型称为 Teacher Model（教师模型），将需要训练的模型称为 Student Model（学生模型）。

常见目的是：**让一个参数量更小、计算成本更低的模型，尽可能获得大模型的能力。**

```
输入训练问题（Prompt）

Teacher Model（教师模型）
70B
能力较强，参数冻结

生成训练信号

回答、解题过程、Token 概率分布等


Student Model（学生模型）
7B
计算 Loss、反向传播、更新参数

蒸馏后的 7B 模型
尝试以更少的参数获得教师模型的部分能力
```

- **利用大模型的输出，重新优化小模型的参数**。

  教师模型和学生模型甚至可以采用不同的网络结构

教师模型的概率分布（**知识蒸馏：Soft Label（软标签）**）实际上还告诉了学生模型：

- 猫和老虎比较相似。
- 猫和狗存在一定相似性。
- 猫和汽车几乎没有关系。

这些信息是普通的正确答案标签无法直接提供的。



**常见的两种蒸馏方式**

1.**输出文本蒸馏（Response Distillation）**

假设教师模型是一个能力很强的 Reasoning Model。

```
<prompt> 求解方程 3x + 5 = 20。
<Teacher>
首先将等式两边减去5：
3x = 15

然后两边除以3：
x = 5

因此答案为5。
```

将这个回答作为学生模型的训练数据,然后直接使用之前学过的 SFT 进行训练。

```mermaid
flowchart LR
    A[大量训练问题] --> B[教师模型生成回答]
    B --> C[过滤与验证回答]
    C --> D[构造 SFT 数据集]
    D --> E[训练学生模型]
```

```py
dataset = []

# 第一阶段：教师模型生成训练数据
for prompt in prompts:
    response = teacher.generate(prompt)

    dataset.append({
        "prompt": prompt,
        "response": response
    })

# 第二阶段：学生模型进行 SFT
for sample in dataset:
    loss = sft_step(
        student,
        sample["prompt"],
        sample["response"]
    )
```

- **用大模型自动生产高质量的 SFT 训练数据，再用这些数据训练小模型。**

2.**Logits 蒸馏（Logits Distillation）**

不只是让学生模仿教师最终生成的文本，而是直接让学生模仿教师预测下一个 Token 时的概率分布.

- 让学生模型的概率分布逐渐接近教师模型的概率分布

通常可以使用 KL 散度（KL Divergence）作为损失函数，衡量两个概率分布之间的差异。
$$
\mathcal L_{\mathrm{KD}}
=D_{\mathrm{KL}}(P_{\mathrm{teacher}}\parallel P_{\mathrm{student}})
$$

```py
import torch
import torch.nn.functional as F

teacher.eval()
teacher.requires_grad_(False)

temperature = 2.0

for tokens in dataloader:

    # 教师模型：只进行前向计算
    with torch.no_grad():
        teacher_logits = teacher(tokens)  # [B, T, V]

    # 学生模型：需要计算梯度
    student_logits = student(tokens)      # [B, T, V]

    # 教师模型的概率分布
    teacher_probs = F.softmax(
        teacher_logits / temperature,
        dim=-1
    )

    # 学生模型的对数概率分布
    student_log_probs = F.log_softmax(
        student_logits / temperature,
        dim=-1
    )

    # 衡量两个概率分布的差异
    loss = F.kl_div(
        student_log_probs,
        teacher_probs,
        reduction="none"
    ).sum(dim=-1).mean() * temperature**2

    # 只更新学生模型参数
    optimizer.zero_grad()
    loss.backward()
    optimizer.step()
```

- 其中 `temperature` 用于调整概率分布的平滑程度，使低概率 Token 所携带的信息更容易被学生学习。



| 对比项               | SFT          | 蒸馏           | 强化学习         |
| -------------------- | ------------ | -------------- | ---------------- |
| 核心思想             | 模仿标准答案 | 模仿教师模型   | 根据奖励优化行为 |
| 监督信号             | 标准回答     | 教师模型的输出 | Reward           |
| 是否更新参数         | 是           | 是             | 是               |
| 是否需要教师模型     | 不一定       | 是             | 不一定           |
| 是否可以缩小模型规模 | 不是主要目标 | 可以           | 不是主要目标     |

- 蒸馏描述的是知识从哪里来、如何传递；SFT 描述的是一种具体的训练方法。

  完全可以通过 SFT 实现蒸馏。



| 模型压缩技术： | 蒸馏（Distillation）                     | 量化（Quantization）                     | **剪枝（Pruning）**                              |
| -------------- | ---------------------------------------- | ---------------------------------------- | ------------------------------------------------ |
|                | 通过训练，将大模型的部分能力迁移到小模型 | 参数数量通常不变，降低每个参数的存储精度 | 去除不重要的权重、Attention Head、通道或网络层等 |
|                |                                          |                                          |                                                  |
|                |                                          |                                          |                                                  |

- 三种技术也可以结合使用，例如先蒸馏出一个 7B 模型，再对这个 7B 模型进行 INT4 量化







## 模型量化

**模型量化（Quantization）的本质，就是使用更低精度的数值类型来表示模型中的权重或其他张量，从而减少存储空间、显存占用和计算成本。**

是一种**有损的数值表示转换**，例如将原来使用 16 bit 浮点数表示的权重，转换成 8 bit 或 4 bit 整数，并保存必要的转换信息。

**量化的本质就是将连续或高精度的数值映射到数量有限的离散数值上。**

假设 Transformer 中有一个权重矩阵：

- 量化之后，可以使用 INT8 存储这些参数对应的整数编码

大模型的参数量非常大，模型权重本身就需要占用大量 GPU 显存。

权重显存的理论计算公式：

$M=N\times\frac{b}{8}$

其中：

- $N$：模型参数数量。
- $b$：每个参数占用的 bit 数。
- $M$：权重占用的字节数。



量化主要解决三个问题：

- **显存容量不足**：让原本无法装入 GPU 的模型能够部署。
- **显存带宽不足**：每次读取模型权重时，需要传输的数据更少。
- **计算成本过高**：在硬件和算子支持的情况下，低精度计算可以获得更高吞吐量。



**不能直接将浮点数转换为整数**：直接转换，大量模型权重就会变成 0，模型基本无法正常工作。

因此需要先进行放缩，再进行整数转换。

假设有一组浮点数：

```
weights = [-1.0, -0.5, 0.0, 0.3, 0.8, 1.0]
```

我们希望将它们映射到 INT8 的对称整数范围：

$[-127,127]$

首先计算缩放系数：

$s=\frac{\max(|W|)}{127} =\frac{1}{127}\approx0.007874$

然后进行量化（Quantize）：

$q=\operatorname{round}\left(\frac{x}{s}\right)$

需要恢复浮点数时，进行反量化（Dequantize）：

$\hat{x}=q\times s$



**量化误差（Quantization Error）**：反量化后的数值与原始数值非常接近，但并不完全相等。

**精度越低，误差通常越大**：可以表示的离散数值越来越少。



非对称量化。

其通用公式为：

$q=\operatorname{round}\left(\frac{x}{s}\right)+z$

$\hat{x}=s(q-z)$

其中：

- $s$：Scale，负责放缩。
- $z$：Zero Point，负责平移。
- $q$：量化后的整数。

本质上就是**放缩 + 平移 + 取整**



```py
import torch

def quantize(weight, bits=8):
    # 对称量化的整数表示范围
    qmax = 2 ** (bits - 1) - 1
    qmin = -qmax

    # 计算缩放系数，避免除零
    scale = weight.abs().max().clamp(min=1e-8) / qmax

    # 放缩、取整、限制范围
    qweight = torch.round(weight / scale)
    qweight = torch.clamp(qweight, qmin, qmax)

    # 转换成整数类型
    qweight = qweight.to(torch.int8)

    return qweight, scale


def dequantize(qweight, scale):
    return qweight.float() * scale


weight = torch.tensor([
    [0.1234, -0.5678],
    [0.8912, -0.3456]
])

# 量化
qweight, scale = quantize(weight)

# 反量化
restored = dequantize(qweight, scale)

print("原始权重:", weight)
print("量化权重:", qweight)
print("缩放系数:", scale)
print("恢复权重:", restored)
print("量化误差:", (weight - restored).abs())
```



| 量化对象     | 英文名称                | 主要作用                         |
| ------------ | ----------------------- | -------------------------------- |
| 模型权重     | Weight Quantization     | 减少权重显存和访存开销           |
| 中间计算结果 | Activation Quantization | 降低中间张量开销，支持低精度计算 |
| KV Cache     | KV Cache Quantization   | 降低长序列和高并发请求的缓存占用 |

| 名称  | 含义                      |
| ----- | ------------------------- |
| W8A8  | 8 bit 权重，8 bit 激活值  |
| W4A16 | 4 bit 权重，16 bit 激活值 |
| W8A16 | 8 bit 权重，16 bit 激活值 |
| W4A8  | 4 bit 权重，8 bit 激活值  |

其中 W 是 Weight，A 是 Activation。



**量化粒度（Quantization Granularity）**：**不要让所有参数共享同一个缩放系数，而是分组进行量化。**

| 量化粒度    | 精度保持能力 | 额外存储开销 | 实现复杂度 |
| ----------- | ------------ | ------------ | ---------- |
| Per-Tensor  | 通常较低     | 低           | 低         |
| Per-Channel | 通常较高     | 中           | 中         |
| Per-Group   | 通常较高     | 较高         | 较高       |

粒度越细，通常越容易保留原始数值的精度，但需要存储更多的 Scale，也可能增加算子的实现复杂度。



| 对比             | PTQ                        | QAT                         |
| ---------------- | -------------------------- | --------------------------- |
|                  | Post-Training Quantization | Quantization-Aware Training |
| 是否需要梯度训练 | 通常不需要                 | 需要                        |
| 处理成本         | 较低                       | 较高                        |
| 精度保持         | 取决于量化算法             | 通常更好                    |
| 工程复杂度       | 较低                       | 较高                        |



常见的量化方法和格式包括：

| 技术        | 核心思想                                                 |
| ----------- | -------------------------------------------------------- |
| GPTQ        | 利用近似二阶信息降低权重量化误差                         |
| AWQ         | 根据激活值信息保护重要权重                               |
| SmoothQuant | 通过等价缩放，将部分激活值量化难度转移到权重             |
| FP8         | 使用 8 bit 浮点格式进行低精度存储和计算                  |
| GGUF        | **模型文件格式**，支持多种量化权重表示，并非单一量化算法 |



## MoE









### 存在的问题

Lost in Middle：

Reward Hacking：



**灾难性遗忘（Catastrophic Forgetting）**：

神经网络在学习新任务、新知识或新技能时，因为不断覆盖调整原有的网络权重参数，导致它急剧甚至彻底忘记过去已经学会的旧知识和旧能力的现象。

根本原因在于分布式参数共享（Distributed Representation）

典型表现：

- **专业微调变“偏科生”**：给通用大模型喂了大量医疗问诊数据微调后，它看病变专业了，但突然不会写 Python 代码、也不懂基本的日常礼貌寒暄了。
- **对齐税（Alignment Tax）**：在做安全对齐或格式训练时，如果力度过猛，模型变得极其听话、绝不违规，但逻辑推理智商却明显下降（比如开始拒绝回答正常的编程或历史问题）。

主要从**数据混合、参数保护、架构隔离、模型合并**四个方向来对抗灾难性遗忘：

1. 数据回放 / 经验重演（Data Replay / Experience Replay）：训练新任务时，**不纯喂新数据，而是按一定比例混入旧任务的代表性数据**（例如 80% 新领域数据 + 20% 通用高质量指令数据）一起训练。

   > **（生成式回放 Generative Replay）**：如果旧训练数据因为隐私或版权拿不到了，就先让微调前的原模型自己生成一批高质量问答，作为“伪旧数据”混进新训练集里。
   >
   > 目前工业界大模型微调中最常用、通常最稳妥的标配手段。

2. 参数高效微调（PEFT，如 LoRA / Adapter）：把原本庞大的预训练模型权重**完全冻结（一个字都不改）**，只在旁边外挂一个体积很小的旁路矩阵（例如 **LoRA** 低秩适配器，参数量往往不到原模型的 1%），训练时只更新这个小外挂。

   > 原始主干网络纹丝不动，原本的通用知识被完整保留。
   >
   > 可以针对不同任务训练多个 LoRA 插件，用哪个加载哪个

3.  弹性权重巩固（EWC，Elastic Weight Consolidation）：先通过数学工具（费雪信息矩阵 Fisher Information Matrix）评估出哪些权重参数对旧任务**最关键**，然后给这些关键参数加上不同力度的“阻力系数”。

4. 动态架构扩展（Dynamic Architecture / MoE）：干脆不改旧参数，而是在模型里新增神经元、新网络层或新的专家模块（如混合专家模型 MoE）来专门吸收新知识，推理时通过路由器决定调用旧模块还是新模块。

5. 模型合并与权重平均（Model Merging / WiSE-FT）：先放开手脚在新任务上微调出一个新模型 $\theta_{\text{new}}$（哪怕它有点遗忘旧知识），然后直接把**原始模型权重 $\theta_{\text{old}}$** 和**微调后模型权重 $\theta_{\text{new}}$** 按比例做线性加权平均（例如 $0.5 \times \theta_{\text{old}} + 0.5 \times \theta_{\text{new}}$），或者使用 TIES-Merging、DARE 等进阶合并算法。

6. KL 散度惩罚：限制新旧模型输出概率的差距

   > 适用于 强化学习对齐（RLHF / GRPO）





**对齐税（Alignment Tax）**：

大语言模型在经过安全对齐（Alignment，如 RLHF、SFT、DPO）以变得“更有帮助、更诚实、更无害（HHH）”之后，其原本在通用任务（如逻辑推理、代码生成、数学计算、知识问答或创造力）上的基础能力出现可观测下降的代价。

- 为了教模型守规矩，不得不牺牲掉它的一部分聪明劲

模型在对齐后变笨，通常不是因为知识真的丢光了，而是由以下四个机制共同导致：

1. **过度拒绝（Over-Refusal / 假阳性安全警报）** 这是最常见、体感最明显的“变笨”。当安全训练过度惩罚违规输出时，模型会变得草木皆兵。只要看到敏感词汇，模型就会不加分辨地触发拒绝模板，导致正常的技术问答或创意写作直接瘫痪。
2. **输出分布坍缩（多样性丧失 / Mode Collapse）** 预训练模型就像一个见多识广、思维发散的博学者；而对齐阶段（尤其是 RLHF）会把模型的概率分布强行压缩到少数几种“安全、礼貌、讨好人类标注员”的标准套路上。一旦输出空间的熵（多样性）急剧缩小，模型在需要发散思维、多路径探索的复杂推理或创意写作上就会变得刻板、平庸。
3. **训练目标冲突（Helpful vs. Harmless 的拉扯）** “绝对无害”往往倾向于少说少错、保守回避；而“极致有用”要求模型积极调用推理链条、给出深入且有锋芒的见解。当安全奖励的权重压倒能力奖励时，模型会选择用“打太极”或“模棱两可的正确废话”来规避扣分风险。
4. **参数覆写与格式固化**： 在少量高质量指令数据上进行反复微调，容易引发一定程度的灾难性遗忘；同时，为了迎合人类标注员喜欢的“分点罗列、长篇大论”格式，模型有时会强行套用固定模板，反而干扰了原本连贯的逻辑推理链路（Chain-of-Thought）。





















## 世界模型

世界模型是一类试图学习环境状态及其变化规律的模型，使机器能够预测世界接下来可能发生什么，并在某些场景下进行规划和决策。

例如，一个机器人看到桌子上有一个球。

它需要理解或预测：
- 球在哪里？
- 球正在向哪个方向运动？
- 如果推动球，会发生什么？
- 如果球滚到桌子边缘，会不会掉下去？
- 如果机械臂执行某个动作，环境会如何变化？
世界模型希望让机器能够在内部模拟这些变化，而不是每次都必须在真实环境中进行尝试。



### 数据表征研究

假设我们希望模型预测一个球的运动。假设摄像头的分辨率为 1920 × 1080，RGB 三通道。

一帧图像包含：
$1920\times1080\times3=6,220,800$

个像素通道数值。

但是，如果我们只是想预测球的运动，真正重要的信息可能只有球的位置、速度、半径、桌子的边界以及摩擦力等。 至于墙壁颜色、桌子纹理、背景装饰等信息，可能对当前任务并不重要。

因此，可以考虑两种预测方式：

- 方案一：直接预测像素

  输入当前图像或历史视频帧，直接预测下一帧图像。

$\hat x_{t+1}=f_\theta(x_{\leq t})$

这种方式可能需要同时学习大量视觉细节，包括与运动预测无关的信息。

- 方案二：先提取表征，再预测状态

  先将图像转换为某种内部状态。

例如，假设我们人工定义状态：
$z_t=[x,y,v_x,v_y,r]$

分别表示球的位置、速度和半径。

那么预测未来位置就可以简化为：
$x_{t+1}=x_t+v_x\Delta t$

显然，在这个简化场景中，直接预测物体状态比预测几百万个像素更容易。

但现实世界中有大量物体、复杂交互和未知物理规律，人类很难为所有场景手动设计这样的状态变量。

于是，研究人员希望神经网络能够自动学习出适合描述世界、预测未来的内部表征。

研究：**什么样的内部数据表示，能够让机器更有效地理解、预测和操作世界？**

| 研究方向                          | 通俗理解                                   |
| --------------------------------- | ------------------------------------------ |
| Latent Representation             | 如何用内部向量表示复杂环境                 |
| Object-centric Representation     | 能否分别表示世界中的不同物体               |
| Temporal Representation           | 如何表示运动和时间变化                     |
| Spatial Representation            | 如何表示空间位置与物体关系                 |
| Disentangled Representation       | 能否将位置、颜色、形状等因素相对独立地表示 |
| Predictive Representation         | 如何保留有利于预测未来的信息               |
| Action-conditioned Representation | 如何表示动作对环境的影响                   |
| Multimodal Representation         | 如何统一表示图像、语言、声音等信息         |



| 对比       | 大语言模型               | 典型世界模型                   |
| ---------- | ------------------------ | ------------------------------ |
| 输入       | Token 序列               | 图像、视频、传感器、动作等     |
| 内部表征   | Token 隐藏状态           | 环境潜在状态                   |
| 学习目标   | 通常是预测下一个 Token   | 通常是预测环境状态或观测的变化 |
| 学习的规律 | 语言、知识、上下文关系等 | 物体、空间、运动、环境交互等   |
| 主要用途   | 文本理解与生成           | 环境预测、模拟、规划与决策     |



### JEPA

JEPA（Joint Embedding Predictive Architecture，联合嵌入预测架构）是由 Yann LeCun 等研究者提出的一类自监督学习架构，也是其世界模型（World Model）研究路线中的重要组成部分。

**核心思想是：不直接预测原始数据，而是预测原始数据经过神经网络编码后的特征向量。**

> 给模型一段视频，让它预测接下来会发生什么：
>
> - 传统生成式模型：预测下一帧图像的具体像素。
> - JEPA：预测下一帧或未来视频片段的抽象特征向量，不要求还原每一个像素。

JEPA 并没有引入特别陌生的数学运算，其基本组成仍然是熟悉的神经网络、向量映射、损失函数和梯度下降。

| 术语                 | 实际含义                               |
| -------------------- | -------------------------------------- |
| Joint（联合）        | 输入和预测目标被映射到可比较的特征空间 |
| Embedding（嵌入）    | 使用神经网络将原始数据转换为特征向量   |
| Predictive（预测）   | 根据已知数据的特征计算未知数据的特征   |
| Architecture（架构） | 组织编码器、预测器以及训练目标的方式   |

从数学角度来看，JEPA 就是在学习一个**特征空间中的预测函数**。









## Physical AI







## RSI
