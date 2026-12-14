---
category: deep-learning
type: guide
topic: transformer
status: seedling
tags:
  - deep-learning/transformer
  - deep-learning/attention
  - deep-learning/nlp
---

# 直观理解 Transformer

> [!note] 参考来源与讨论范围
> 本文整理自 [3B1B Transformer 科普视频](https://www.bilibili.com/video/BV1qM4m1d7is)，以 GPT 等 **Decoder-only** 模型为主线，重点讲清**单头缩放点积自注意力（Scaled Dot-Product Self-Attention）**的几何与语义直觉。

前面介绍的 [[RNN概念与实战]] 与 [[LSTM与GRU]] 按时间步依次传递隐藏状态来记忆上下文，难以并行计算且长距离依赖容易衰减；Transformer 干脆抛弃循环递推，直接用**注意力机制（Attention Mechanism）** 让序列里的任意两个 token 一步建立联系。

本文作为 Transformer 系列的直觉总览与自注意力主线，三个专题如下 ：

| 专题方向 | 解决的核心问题 | 原子笔记 |
| --- | --- | --- |
| 自回归训练与掩码 | 训练期如何一条序列并行出多组样本、为什么用 $-\infty$ 做因果掩码，以及推理期解码采样 | [[自回归生成与因果掩码]] |
| 多头注意力与矩阵形状 | 克服单头共用一套 $W_Q, W_K, W_V$ 的表达瓶颈，详解多头公式、张量维度流与 PyTorch 实现 | [[多头注意力机制]] |
| 交叉注意力与架构对照 | 区分自注意力与交叉注意力，对照经典架构图看懂 Encoder-Decoder、Decoder-only 与 Encoder-only | [[交叉注意力与Transformer架构]] |

领域总入口见 [[深度学习首页]]。

## 一、从静态 Embedding 到上下文感知语义

原始文本进入模型前，先经过 Tokenizer 切分为若干 token（为简化讨论，下文暂时把一个英文单词当作一个 token），再经过 [[Embedding与词向量|Embedding]] 映射为语义空间中的高维向量 $\vec{E}_i$（同时叠加位置编码以保留词序信息）。

静态 Embedding 有一个绕不开的局限：自然语言中的同一个词在不同语境（context）下往往有完全不同的含义或修饰关系，但在经过 Attention 之前，这个词的所有潜在语义都被压缩在**同一个静态向量**里（相当于多个语义的叠加，或者只代表脱敏后的通用含义）。

**Attention 要做的事很纯粹**：利用上下文中其他 token 的信息，为每个 token 计算一个语义偏移量 $\Delta \vec{E}_i$，把原始静态向量更新为结合语境后更精准的向量：

$$
\vec{E}_i' = \vec{E}_i + \Delta \vec{E}_i
$$

在完整的 Transformer 模块中，这一步“原向量 + 注意力增量”直接对应架构图里的**残差连接（Residual Connection，`Add & Norm`）**。

## 二、缩放点积自注意力（Scaled Dot-Product Self-Attention）

在 Decoder-only 架构中，模型生成的每一个 token 都以之前的文本作为上下文基础。核心问题在于：**如何量化序列中不同 token 之间的相关性，并据此聚合上下文信息？**

经典的缩放点积注意力公式回答了这个问题：

$$
\mathrm{Attention}(Q, K, V) = \mathrm{softmax}\left(\frac{QK^\top}{\sqrt{d_k}}\right)V
$$

### 1. $Q, K, V$ 矩阵与“自”注意力的含义

公式中的 $Q, K, V$ 分别代表 **Query（查询）**、**Key（键）** 和 **Value（值）**。设输入序列的向量矩阵为 $X \in \mathbb{R}^{L \times d_{\text{model}}}$（$L$ 为序列长度，$d_{\text{model}}$ 为嵌入维度），则：

$$
Q = X W_Q,\qquad K = X W_K,\qquad V = X W_V
$$

> [!note] 可学习投影参数
> $W_Q, W_K \in \mathbb{R}^{d_{\text{model}} \times d_k}$ 与 $W_V \in \mathbb{R}^{d_{\text{model}} \times d_v}$ 都是模型在训练过程中学出来的参数矩阵。

可以直观地给三者分配职责：
- **Query（查询）**：当前 token 发出提问——“为了搞清楚我在这里的准确含义，我需要找什么样的上下文？”
- **Key（键）**：每个 token 对外亮出的标签——“我能提供什么线索来响应别人的查询？”
- **Value（值）**：匹配成功后实际传递的语义更新内容——“既然你关注我，我就把这段语义偏移量叠给你。”

注意上面三个式子中，$Q$、$K$、$V$ **全部由同一个输入序列 $X$ 线性投影而来**——这就是 Decoder-only 中**自注意力（Self-Attention）** 的含义：序列自己查询自己。相对地，如果 $Q$ 与 $K, V$ 来自不同序列或不同模态，则是 [[交叉注意力与Transformer架构|交叉注意力（Cross-Attention）]]。

### 2. $QK^\top$：计算两两 token 的相关性矩阵

假设输入一句话（8 个 token）：

$$
\text{a fluffy blue creature roamed the verdant forest}
$$

将 $Q$ 与 $K^\top$ 相乘，得到一个 $L \times L$ 的注意力打分矩阵：第 $(i, j)$ 个元素等于点积 $\mathbf{q}_i \cdot \mathbf{k}_j$，代表**第 $i$ 个 token 对第 $j$ 个 token 的关心程度**（或者说这两个 token 在当前关注维度上的相关性）。

![query-and-key](./assets/query-and-key.png)

> [!note] 行向量约定（公式 / PyTorch）vs 列向量约定（3B1B 图示）
> 对比上图的 3B1B 动画与标准论文公式时，注意一个高频混淆点：
> - **标准论文 / PyTorch（行向量约定）**：输入 $X$ 每行是一个 token，因此 $QK^\top$ 的**第 $i$ 行**对应 Query $\mathbf{q}_i$、**第 $j$ 列**对应 Key $\mathbf{k}_j$；后续 Softmax **按行归一化**，因果掩码遮挡**上三角**。
> - **3B1B 图示（列向量约定）**：上图把 $\vec{Q}_1 \dots \vec{Q}_8$ 排在顶部各**列**、把 $\vec{K}_1 \dots \vec{K}_8$ 排在左侧各**行**（相当于 $K^\top Q$ 的转置视角）；因此 3B1B 后续 Softmax **按列归一化**，因果掩码遮挡**下三角**。
>
> 两种排布只是矩阵转置约定不同，表达的 token 间依赖关系完全一致。

### 3. 为什么除以 $\sqrt{d_k}$ 与 Softmax 归一化

这里原本想暂时略过 $\sqrt{d_k}$ 和 $\mathrm{softmax}$——左右脑互搏了，还是略不过。

1. **为什么要除以 $\sqrt{d_k}$？**
   $d_k$ 是单个 Query / Key 向量的维度。假设 $\mathbf{q}_i$ 和 $\mathbf{k}_j$ 各分量近似独立、均值为 $0$、方差为 $1$，根据 [[概统知识梳理#2. 方差与标准差|方差的可加性]]，点积 $\mathbf{q}_i \cdot \mathbf{k}_j = \sum_{m=1}^{d_k} q_{i,m} k_{j,m}$ 的方差会随维度线性放大到 $d_k$（标准差为 $\sqrt{d_k}$）。
   当 $d_k$ 较大时，点积结果容易出现绝对值很大的正负数，直接送进 Softmax 会使分布过度尖锐（接近 one-hot），进入梯度几乎为 $0$ 的饱和区。**除以 $\sqrt{d_k}$ 正是为了把点积的方差大致拉回 $1$**，让 Softmax 输出与梯度保持稳定。

2. **Softmax 归一化做什么？**

   $$
   \mathrm{softmax}(z_i) = \frac{e^{z_i}}{\sum_{j=1}^{K} e^{z_j}}
   $$

   它的作用是将原始相关性得分压成非负且总和为 $1$ 的权重分布，使下一步与 $V$ 相乘成为合法的**加权平均**。关于 Softmax 的平移不变性、数值稳定性与温度系数 $T$，详见 [[Softmax与多分类交叉熵]]。

> [!tip] Decoder-only 中的关键一步：掩码发生在 Softmax 之前
> 在自回归文本生成训练中，为了防止当前 token 偷看后续尚未生成的 token，必须在 $\frac{QK^\top}{\sqrt{d_k}}$ 送进 Softmax **之前**填入 $-\infty$ 掩码，使未来位置在归一化后的权重严格变为 `0`。完整机制见 [[自回归生成与因果掩码]]。

### 4. 与值矩阵 $V$ 相乘：合成上下文语义偏移 $\Delta \vec{E}_i$

得到归一化后的注意力权重矩阵后，最后一步是将权重与值矩阵 $V$ 相乘：

![最后一步乘法](./assets/value-mutiply.png)

结合上图右侧 `creature`（$\vec{E}_4$）的例子能非常直观地看清物理含义：
- 经过 Query 与 Key 匹配，`creature` 这一列对前面的 `fluffy`（$\vec{V}_2$）分配了 `0.42` 的权重、对 `blue`（$\vec{V}_3$）分配了 `0.58` 的权重；
- 加权求和得到语义空间中的变化向量 $\Delta \vec{E}_4 = 0.42\vec{V}_2 + 0.58\vec{V}_3$；
- 将这个偏移叠加回原始词向量 $\vec{E}_4' = \vec{E}_4 + \Delta \vec{E}_4$，原本泛指的“生物”向量就被精准拉向了“毛茸茸的蓝色生物”的语境语义。

## 三、从单头注意力到完整 Decoder-only 生成链路

单头注意力只是 GPT 等 Decoder-only 模型里的一块核心积木。从输入文本到吐出下一个 token，完整前向链路可以概括为：

```mermaid
flowchart LR
    tok["Token IDs"] --> emb["Embedding + 位置编码"]
    emb --> attn["Masked 多头自注意力 + Add & Norm"]
    attn --> ffn["前馈网络 FFN + Add & Norm"]
    ffn -->|"重复 N 层"| unemb["线性投影至词表 logits"]
    unemb --> sample["Softmax + 解码采样 (Temperature / Top-k / Top-p)"]
    sample --> next["下一个 Token"]
```

1. **为什么单头不够？** 所有关注模式共用同一套 $W_Q, W_K, W_V$ 会限制模型同时捕捉语法、指代、修饰等多维度关系；实际工程中每层都会并行运行多个注意力头，详见 [[多头注意力机制]]。
2. **如何防止训练泄漏并完成生成？** 训练期靠因果掩码把整句并行拆成多组“前文预测下一词”样本；推理期在词表概率分布上配合 Temperature、Top-k、Top-p 等采样策略，在合理性与多样性之间取得平衡，详见 [[自回归生成与因果掩码]]。
3. **如果输入输出是两种语言或两种模态？** 当模型需要像翻译或语音转写那样连接源序列与目标序列时，就需要引入 Encoder-Decoder 与交叉注意力，详见 [[交叉注意力与Transformer架构]]。
4. **注意力之外，模型把事实知识存在哪？** 自注意力只负责横向聚合上下文线索，而随后的逐位置前馈网络（FFN / MLP）负责纵向非线性判断与事实知识检索，详见 [[Transformer中的MLP]]。

## 相关链接

- [[深度学习首页]]
- [[自回归生成与因果掩码]]：自回归并行训练、Softmax 前的 $-\infty$ 掩码与解码采样
- [[多头注意力机制]]：多头注意力公式、完整矩阵/张量形状推导与 PyTorch 实现
- [[交叉注意力与Transformer架构]]：自注意力 vs 交叉注意力、Encoder-Decoder 架构图拆解与三类架构对比
- [[Transformer中的MLP]]：Transformer 块中 MLP / FFN 的知识存储直觉、三步计算与叠加假说
- [[Embedding与词向量]]：离散 token 如何映射为初始语义空间向量
- [[Softmax与多分类交叉熵]]：Softmax 概率归一化、平移不变性与温度系数 $T$
- [[RNN概念与实战]]：对比 RNN 沿时间步递推与 Transformer 并行自注意力的序列建模差异
- [[概统知识梳理#2. 方差与标准差]]：独立随机变量求和方差可加性（$\sqrt{d_k}$ 缩放的数学依据）
