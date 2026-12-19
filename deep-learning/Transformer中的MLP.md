---
category: deep-learning
type: guide
topic: transformer-mlp
status: seedling
tags:
  - deep-learning/transformer
  - deep-learning/mlp
  - deep-learning/interpretability
---

# Transformer 中的 MLP（前馈网络 FFN）

> [!note] 参考来源与讨论范围
> 本文整理自 [3B1B Transformer 系列第 7 集：大语言模型如何存储事实](https://www.bilibili.com/video/BV1aTxMehEjK)，聚焦 **Transformer 块内的逐位置前馈网络（MLP / Feed-Forward Network，FFN）** 在事实知识存储与调取中的作用；通用多层全连接网络与激活函数基础见 [[多层线性网络与激活函数]]，领域总入口见 [[深度学习首页]]。

在 [[直观理解Transformer]] 中，我们重点拆解了自注意力（Attention）如何让序列中的不同 token 交换上下文信息。但如果把整个 Transformer 块拆成两步走，**Attention 负责“从上下文里收集线索”，MLP 负责“把线索转化成模型自己背下来的事实知识”**。

## 一、Attention vs Transformer 中的 MLP

| 对比维度 | Attention（自注意力层，第 6 集） | Transformer 中的 MLP（第 7 集 / FFN） |
| --- | --- | --- |
| **信息流动方向** | **横向（跨 Token）**：句子里不同词元的向量互相传递信息 | **纵向（单 Token 内部）**：每个词元向量独立过网络，**词与词之间完全不交流** |
| **结构形态** | $Q, K, V$ 投影、算点积权重、加权平均 | 固定的两层“**先升维（通常 4 倍）再降维**”，最后用**残差相加**写回原向量 |
| **核心隐喻** | 动态查阅上下文的“信息路由器” | 存储世界知识的“高维键值记忆库” |

> [!important] 为什么单靠 Attention 不够？——以 “Michael Jordan plays the sport of ___” 为例
> 1. **Attention 的能力上限**：在注意力层里，“Jordan” 这个词元向前查询，吸收了 “Michael” 的信息，于是它自己的向量同时编码了 `名=Michael` 和 `姓=Jordan`。但整句话里压根没出现 `basketball` 这个词——Attention 本质上只是对上下文里的 $V$ 向量做**加权线性平均**，它能把句子里已有的词关联起来，却无法凭空变出上下文里没有的事实知识。
> 2. **MLP 迈出的关键一步（非线性触发 + 知识调取）**：当携带着 “Michael + Jordan” 线索的向量进入 MLP，MLP 会先做一个**非线性逻辑判断**（确认这两个条件同时满足），再从自己的海量参数里检索出 `basketball` 对应的语义方向，直接加进这个向量里，供后续层和最终预测词表使用。

在经典 Transformer 块中，**MLP 占据了大约 $2/3$ 的参数量**（以特征维 $d$ 估算：多头注意力的 $W_Q, W_K, W_V, W_O$ 合计约 $4d^2$ 参数，而 4 倍升维再降维的 MLP 两个矩阵 $W_{\uparrow}, W_{\downarrow}$ 合计约 $8d^2$ 参数，占比 $8 / (4 + 8) = 2/3$）。

## 二、MLP 三步曲：升维提问、非线性门控与知识写入

![MLP单元](./assets/MLP-unit.png)

以单个词元向量 $\vec{E}_i \in \mathbb{R}^{d}$ 为例（沿用 3B1B 的列向量约定），MLP 的一次前向计算可以拆成三步：

### 1. 升维矩阵乘（$W_{\uparrow}$）+ 偏置——并行提问

$$
\vec{z}_i = W_{\uparrow}\vec{E}_i + \vec{b}_{\uparrow}
$$

- 升维矩阵 $W_{\uparrow}$ 的形状为 $(4d,\, d)$（即 `(4 * embed_dim, embed_dim)`），把原始向量映射到 4 倍宽度的中间层，每一行都可以看作对当前词元提出的一个“特征问题”（例如：“这个向量是否同时包含 Michael 和 Jordan？”）。
- 偏置项 $\vec{b}_{\uparrow}$ 起到**阈值调节**的作用：例如把偏置设为 $-1$，只有当特征匹配足够强（内积结果超过阈值，如 $\approx 2$ 减去偏置后仍为正）时才保留正值，其余只满足一半条件或完全无关的结果都会被压到负区间截掉。

### 2. 非线性激活（ReLU / GELU）——逻辑“与”门控

$$
\vec{a}_i = \phi(\vec{z}_i)
$$

- ReLU 将负值直接置零、正值原样通过，配合上一步的负偏置就实现了类似“同时满足条件 A 且满足条件 B 才点亮神经元”的非线性逻辑判断。
- 实际大模型中常使用 **GELU** 等更平滑的激活函数替代 ReLU，在 $0$ 附近过渡更柔和，有利于深层梯度传播。

### 3. 降维矩阵乘（$W_{\downarrow}$）+ 残差相加——检索并写入知识

$$
\Delta \vec{E}_i^{\text{MLP}} = W_{\downarrow}\vec{a}_i + \vec{b}_{\downarrow}, \qquad \vec{E}_i' = \vec{E}_i + \Delta \vec{E}_i^{\text{MLP}}
$$

- 降维矩阵 $W_{\downarrow}$ 的形状为 $(d,\, 4d)$。可以把它的**每一列**看作对应中间层神经元要写入的知识向量（例如某神经元对应的那一列就是 `basketball` 的语义方向）。
- 只要上一步对应神经元被点亮，这一列就会按激活强度加权累加回原来的词元向量 $\vec{E}_i$ 里，完成一次“如果看到 $X$，就联想到 $Y$”的事实提取。

### 完整公式汇总

将三步合并，Transformer 中单个 token 的 MLP（FFN）变换与残差更新可写为：

$$
\mathrm{MLP}(\vec{E}_i) = W_{\downarrow}\,\phi\!\left(W_{\uparrow}\vec{E}_i + \vec{b}_{\uparrow}\right) + \vec{b}_{\downarrow}
$$

$$
\vec{E}_i' = \vec{E}_i + \mathrm{MLP}(\vec{E}_i)
$$

> [!note] 列向量（3B1B）与行向量（PyTorch）记法对照
> 上式按 3B1B 的列向量约定写成 $W_{\uparrow}\vec{E}_i$；在 PyTorch 的 `nn.Linear(d, 4*d)` 实现中，输入张量形状为 `(B, T, d)`（每行一个 token），框架内部执行 $X W_{\uparrow}^\top + b_{\uparrow}$，权重 `weight` 依然存储为 `(4*d, d)`，与上述分析完全等价。

## 三、高维几何彩蛋：叠加假说（Superposition）

讲完“一个神经元存一条事实”的玩具模型后，3B1B 顺势推翻了这个过于理想的假设：就算 GPT-3 有几百万个 MLP 神经元，现实世界的独立概念和事实也远远超出这个数量，模型怎么装得下？

这里引入了高维几何中的 **Johnson-Lindenstrauss 引理**：

- 在 $n$ 维空间里，**严格两两垂直（正交）** 的向量最多只能塞 $n$ 个；
- 但如果放宽一点，只要求向量之间 **“近似垂直”**（夹角落在 $89^\circ \sim 91^\circ$ 之间，容忍极微小的串扰），能塞进来的方向数量会随维度 $n$ 呈**指数级爆炸**。

这就是大模型可解释性研究中的**叠加假说（Superposition）**：模型把远超维度和神经元数量的特征压缩叠加在同一个高维空间里。这既解释了为什么模型扩大维度后能力涌现得如此惊人，也解释了为什么人类很难盯着单个神经元说清它到底代表什么意思。

## 相关链接

- [[深度学习首页]]
- [[直观理解Transformer]]：单头缩放点积自注意力与残差语义偏移 $\Delta \vec{E}_i$ 的直觉
- [[交叉注意力与Transformer架构]]：经典架构图中 `Feed Forward` 与 `Add & Norm` 的位置
- [[多头注意力机制]]：与 MLP 并列构成 Transformer 块的两大核心子层
- [[MoE架构]]：将单个稠密 MLP / FFN 替换为“路由 + 多专家”的稀疏激活演进
- [[多层线性网络与激活函数]]：通用全连接网络（MLP）与 ReLU / Sigmoid 等激活函数基础
- [[文本生成采样]]：MLP 写回后的末位词元向量经 LM Head 投影为 logits，进入解码采样
