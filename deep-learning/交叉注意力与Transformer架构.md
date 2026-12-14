---
category: deep-learning
type: guide
topic: cross-attention-architecture
status: seedling
tags:
  - deep-learning/transformer
  - deep-learning/attention
  - deep-learning/architecture
---

# 交叉注意力与 Transformer 架构

[[直观理解Transformer]] 以 GPT 等 Decoder-only 模型为例，讨论了序列“自己查询自己”的自注意力机制。但在机器翻译、语音转文字、图文理解等任务中，**输入与输出分属不同的语言或不同的模态**，模型需要让生成侧去检索输入侧的语义信息——这就是 **Encoder-Decoder 架构**中的**交叉注意力（Cross-Attention）**。本文承接 [[直观理解Transformer]]，对比自注意力与交叉注意力，对照经典架构图梳理各模块职责以及三大 Transformer 架构家族；领域总入口见 [[深度学习首页]]。

## 一、自注意力 vs 交叉注意力：核心差别在 $Q, K, V$ 的来源

两种注意力共用完全相同的缩放点积与多头计算公式（见 [[多头注意力机制]]），唯一本质区别在于 **$Q$ 与 $K, V$ 是否来自同一段序列**：

| 对比维度 | 自注意力（Self-Attention） | 交叉注意力（Cross-Attention） |
| --- | --- | --- |
| **Query ($Q$) 来源** | 当前序列自身 $X$ | **Decoder（输出侧 / 目标序列）**当前隐藏表示 $X_{\text{dec}}$ |
| **Key ($K$) / Value ($V$) 来源** | 同一个序列 $X$ | **Encoder（输入侧 / 源序列）**编码后的输出 $H_{\text{enc}}$ |
| **打分矩阵形状** | $(L, L)$（方阵） | $(L_{\text{tgt}}, L_{\text{src}})$（源与目标长度可不等） |
| **是否需要因果掩码** | Encoder 双向不需要；Decoder 自回归必须加（见 [[自回归生成与因果掩码]]） | **不需要因果掩码**（源序列已经完整给出，目标任意位置都可以看全部源信息；批处理时仅需 Padding Mask） |
| **直观问题** | “同一句话里，哪些词与我相关？” | “我要生成当前目标词，应该从源语言/另一模态的哪部分提取信息？” |

典型应用场景：
- **传统对照翻译任务**：Encoder 的 `Inputs` 放源语言（例如英文），Decoder 的 `Outputs` 放目标语言（例如中文）。Decoder 每生成一个中文词，就用自己的 Query 去和 Encoder 输出的英文 Keys/Values 做交叉注意力对齐。
- **跨模态生成任务**：Encoder 的 `Inputs` 放另一种模态的特征（如音频频谱、图像块或视频帧），Decoder 的 `Outputs` 放文本 token，交叉注意力充当跨模态信息桥梁（如语音识别 Whisper、图文描述模型）。

## 二、对照经典架构图拆解 Encoder-Decoder

下图是原始论文 *Attention Is All You Need* 给出的经典 Encoder-Decoder Transformer 架构：

![attention-architecture](./assets/attention-architecture.png)

自底向上拆解左右两塔的关键组件：

1. **输入层：`Embedding + Positional Encoding`**
   - 离散 token 经 [[Embedding与词向量|Embedding]] 映射为稠密向量；
   - 由于纯注意力计算本身只看点积、不区分词的先后位置，必须在入口叠加[[Transformer位置编码|位置编码（Positional Encoding）]] 注入语序信息。
1. **左侧 Encoder（堆叠 $N$ 层）**
   - `Multi-Head Attention`：无因果掩码的**双向自注意力**，每个源 token 都能同时看到源序列的上下文；
   - `Feed Forward`：逐位置（position-wise）前馈网络，对每个 token 向量做非线性变换，进一步加工语义特征与检索事实知识（详见 [[Transformer中的MLP]]）；
   - 顶层输出整段源序列的上下文特征矩阵 $H_{\text{enc}}$，送给右侧 Decoder 充当交叉注意力的 $K, V$。
3. **右侧 Decoder（堆叠 $N$ 层）**
   - 入口 `Outputs (shifted right)`：训练时目标序列整体右移一位（补起始符），对应 [[自回归生成与因果掩码]] 中“用前文预测下一词”的对齐方式；
   - 第一层 `Masked Multi-Head Attention`：**带因果掩码的目标端自注意力**，只能看已生成的目标前文；
   - 第二层 `Multi-Head Attention`（**交叉注意力**）：对照图中的三条输入箭头可以一目了然——**左侧两条箭头来自 Encoder 顶层输出（提供 $K$ 与 $V$），右侧一条箭头来自 Decoder 下层输出（提供 $Q$）**；
   - 第三层 `Feed Forward` 后，经顶部的 `Linear` + `Softmax` 输出词表概率分布（见 [[Softmax与多分类交叉熵]]）。
4. **贯穿每一子层的 `Add & Norm`**
   - **`Add`（残差连接）**：把子层输出加回输入本身（$\vec{E}_i' = \vec{E}_i + \Delta \vec{E}_i$），既呼应 [[直观理解Transformer]] 中“注意力产出语义偏移量 $\Delta \vec{E}_i$”的直觉，又为深层网络提供梯度直通路径；
   - **`Norm`（LayerNorm）**：沿单个 token 的特征维做归一化，稳定深层堆叠时的数值分布。

## 三、三大主流 Transformer 架构家族

现代模型通常会根据任务形态，从上面的完整框架中裁剪出最合适的部分：

| 架构家族 | 保留模块 | 注意力类型 | 代表模型 | 典型适用场景 |
| --- | --- | --- | --- | --- |
| **Encoder-Decoder** | 左塔 + 右塔完整保留 | 双向自注意力 + 因果自注意力 + 交叉注意力 | 原始 Transformer、T5、Whisper | 机器翻译、摘要、语音转写、输入输出异构的条件生成 |
| **Decoder-only** | 仅保留右侧 Decoder（去掉交叉注意力层） | 因果自注意力（Masked Self-Attention） | GPT 系列、LLaMA 等现代 LLM | 通用对话、代码与文本续写、统一生成式大模型 |
| **Encoder-only** | 仅保留左侧 Encoder | 双向自注意力（无因果掩码） | BERT、RoBERTa | 文本分类、命名实体识别、语义检索向量（Embedding） |

> [!note] 为什么如今通用大语言模型普遍选 Decoder-only？
> Decoder-only 只用“预测下一个 token”这一种统一目标，就能把问答、翻译、摘要、代码生成全部纳入自回归框架，结构更简洁且在参数与数据规模放大时扩展性极强；而需要强双向编码或跨模态对齐时，Encoder 与交叉注意力依然是重要基石。

## 相关链接

- [[深度学习首页]]
- [[直观理解Transformer]]：Decoder-only 自注意力直觉与缩放点积公式
- [[自回归生成与因果掩码]]：架构图中 `Outputs (shifted right)` 与 `Masked Multi-Head Attention` 的原理
- [[多头注意力机制]]：架构图中 `Multi-Head Attention` 的公式与张量维度流
- [[Transformer位置编码]]：绝对位置编码与 RoPE / ALiBi 等相对位置编码原理与 PyTorch 实现
- [[Transformer中的MLP]]：架构图中 `Feed Forward` 层的升维提问、非线性门控与事实知识存储直觉
- [[Embedding与词向量]]：架构图底部的 `Input / Output Embedding`
- [[Softmax与多分类交叉熵]]：架构图顶部的 `Linear -> Softmax` 与训练期多分类交叉熵
