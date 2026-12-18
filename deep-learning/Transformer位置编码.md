---
category: deep-learning
type: guide
topic: positional-encoding
frameworks:
  - pytorch
status: seedling
tags:
  - deep-learning/transformer
  - deep-learning/attention
  - deep-learning/pytorch
---

# Transformer 位置编码

在 [[直观理解Transformer]] 中我们看到，纯注意力计算本身只看向量之间的点积相关性，对序列中 token 的先后顺序**完全不敏感**（具有排列等变性）。如果直接把词嵌入送入注意力层，模型就无法区分“狗咬人”和“人咬狗”，也难以理解长文本中的前后铺垫与伏笔。因此在 Transformer 架构中，必须引入**位置编码（Positional Encoding）** 为模型注入位置信息；领域总入口见 [[深度学习首页]]。

![positional encoding](./assets/attention-architecture.png)

位置编码主要分为两大路线：**绝对位置编码（Absolute PE）** 与 **相对位置编码（Relative PE）**。

## 一、绝对位置编码（Absolute PE）

绝对位置编码的思路非常直接：在输入序列进入第一层 Transformer 之前，直接在词嵌入 $x_{pos}$ 上**叠加**一个对应位置 $pos$ 的位置向量 $p_{pos}$：

$$
x'_{pos} = x_{pos} + p_{pos}
$$

主要有两种实现方式：

### 1. 正余弦固定位置编码（Sinusoidal PE，原版 Transformer）

用不同频率的正弦和余弦波分别填充偶数维和奇数维：

$$
PE_{(pos,\, 2i)} = \sin\left(\frac{pos}{10000^{2i / d}}\right), \qquad PE_{(pos,\, 2i+1)} = \cos\left(\frac{pos}{10000^{2i / d}}\right)
$$

- **多尺度频率直觉**：$i \in \{0, 1, \dots, d/2 - 1\}$ 控制波长——低维频率高（像时钟的秒针，用来分辨相邻词），高维频率低（像时针，用来分辨长距离位置）。同时需要注意控制波长周期，避免上下文窗口超出最大分辨范围。
- **隐含相对位置**：利用三角函数的和角公式，$PE_{pos+k}$ 可以表示为 $PE_{pos}$ 的线性变换，因此模型在一定程度上能从中学习到相对位置关系。

### 2. 可学习绝对位置编码（Learned Absolute PE，BERT / GPT-2）

不写死三角函数，直接维护一张可训练的查找表 $E_{\text{pos}} \in \mathbb{R}^{L_{\max} \times d}$：

$$
p_{pos} = E_{\text{pos}}[pos]
$$

在预设最大长度 $L_{\max}$ 内效果与正弦编码相当；但一旦推理长度超过 $L_{\max}$，查找表就没有对应行可查，**完全无法长度外推**。

## 二、相对位置编码（Relative PE）

语言关系本质上取决于两个词**相距多远（$m - n$）**，而非各自站在第几个绝对位置。因此，相对位置编码的介入时机不再是修改入口输入 $X$，而是**直接作用于每层注意力的打分阶段 $q_m^\top k_n$**。

### 1. 旋转位置编码（RoPE，Llama / Qwen / DeepSeek 等现代 LLM 标配）

把 $Q$ 和 $K$ 的每个注意力头向量（维度 $d_h$）两两分组，对第 $i$ 组二维分量按位置索引 $m$ 乘以一个二维旋转矩阵 $R_{\Theta, m}^{(i)}$：

$$
\tilde{q}_m^{(i)} = \begin{pmatrix} \cos(m\theta_i) & -\sin(m\theta_i) \\ \sin(m\theta_i) & \cos(m\theta_i) \end{pmatrix} \begin{pmatrix} q_{m,\, 2i} \\ q_{m,\, 2i+1} \end{pmatrix}, \qquad \theta_i = 10000^{-2i / d_h}
$$

- **几何直觉**：这个 $2 \times 2$ 矩阵的本质就是将二维向量逆时针旋转 $m\theta_i$ 角度。而 token 之间的相关性表示为点积 $q_m^\top k_n$，其大小只取决于两个因素：**向量长度**与**两向量间的夹角**。RoPE 分别将 $q_m$ 旋转 $m\theta_i$、将 $k_n$ 旋转 $n\theta_i$ 后，两者夹角自然只取决于角度差 $(m - n)\theta_i$，从而通过绝对位置的旋转形式巧妙地编码了相对位置关系。

![RoPE](./assets/RoPE.jpeg)

### 2. 线性偏置注意力（ALiBi，BLOOM / MPT）

不修改 $X$ 也不修改 $Q, K$，直接在缩放点积分数上减去一个与相对距离成正比的固定线性惩罚：

$$
\text{Score}_{m, n} = \frac{q_m^\top k_n}{\sqrt{d_h}} - \lambda_h \cdot |m - n|
$$

其中 $\lambda_h > 0$ 是给第 $h$ 个注意力头预设的固定斜率——不同注意力头的衰减快慢不同，有的专盯局部上下文，有的兼顾远端依赖。

### 3. 可学习相对偏置（Relative Position Bias，T5 / Swin）

与 ALiBi 在同一位置注入，只是把固定斜率换成可学习的相对距离偏置标量 $B$：

$$
\text{Score}_{m, n} = \frac{q_m^\top k_n}{\sqrt{d_h}} + B_{\text{bucket}(m - n)}
$$

通过分桶（bucketing）策略，距离近的位置给精细桶，距离远的归入同一个粗桶，从而在保留相对位置表达力的同时限制参数量。

## 三、主流位置编码方案对比

| 方案 | 类别 | 注入位置 | 可学习参数 | 长度外推性 | 典型模型 |
| --- | --- | --- | --- | --- | --- |
| **Sinusoidal** | 绝对 | 词嵌入出口（全局一次） | 无 | 弱 | 原版 Transformer |
| **Learned PE** | 绝对 | 词嵌入出口（全局一次） | 有（$L_{\max} \times d$） | 无（受限于 $L_{\max}$） | BERT、GPT-2 |
| **RoPE** | 相对（绝对形式） | **每层**注意力的 $Q, K$ 投影后 | 无 | 较好（配合频基缩放可达百万上下文） | Llama、Qwen、DeepSeek |
| **ALiBi** | 相对 | **每层**注意力的 `softmax` 前 | 无 | 极强 | BLOOM、MPT |
| **T5 Bias** | 相对 | **每层**注意力的 `softmax` 前 | 有（极少标量） | 中等 | T5 |

## 四、PyTorch 实现

### 1. 绝对位置编码（Learned vs. Sinusoidal）

> [!tip] 关键工程细节
> - 固定不变的正弦表必须用 `self.register_buffer()` 注册——它不是可训练参数（优化器不更新），但会随 `model.to(device)` 自动搬移到 GPU，并随模型权重一起保存。
> - 计算 $10000^{-2i/d}$ 时，写成指数对数形式 $\exp\left(2i \cdot \frac{-\ln 10000}{d}\right)$ 比直接幂运算在数值上更稳定。

```python
import math
import torch
import torch.nn as nn

# ---------- 方式 A：可学习绝对位置编码（GPT-2 / BERT） ----------
class LearnedPositionalEncoding(nn.Module):
    def __init__(self, max_len: int, d_model: int):
        super().__init__()
        self.pos_emb = nn.Embedding(max_len, d_model)

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        # x: (B, T, D)
        B, T, D = x.shape
        pos = torch.arange(T, device=x.device)          # (T,)
        # pos_emb(pos): (T, D) -> 自动广播为 (B, T, D)
        return x + self.pos_emb(pos)

# ---------- 方式 B：正弦/余弦固定位置编码（原版 Transformer） ----------
class SinusoidalPositionalEncoding(nn.Module):
    def __init__(self, max_len: int, d_model: int):
        super().__init__()
        pe = torch.zeros(max_len, d_model)               # (max_len, D)
        pos = torch.arange(max_len).unsqueeze(1).float() # (max_len, 1)
        div_term = torch.exp(
            torch.arange(0, d_model, 2).float() * (-math.log(10000.0) / d_model)
        )                                                # (D // 2,)

        pe[:, 0::2] = torch.sin(pos * div_term)          # 偶数维
        pe[:, 1::2] = torch.cos(pos * div_term)          # 奇数维
        self.register_buffer("pe", pe.unsqueeze(0))      # (1, max_len, D)

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        # x: (B, T, D)，按当前序列长度 T 切片并广播相加
        T = x.size(1)
        return x + self.pe[:, :T, :]
```

### 2. 相对位置编码（RoPE 与 ALiBi）

#### (1) RoPE 的高效实现（不构造旋转矩阵）

如果按公式构造 $(d_h, d_h)$ 的分块对角旋转矩阵去乘 $Q, K$，绝大部分元素都是 $0$，计算量会白白膨胀到 $O(d_h^2)$。实际工程中把二维旋转展开成**逐元素乘加（$O(d_h)$）**：

$$
\begin{pmatrix} x_1 \cos\alpha - x_2 \sin\alpha \\ x_2 \cos\alpha + x_1 \sin\alpha \end{pmatrix} = \begin{pmatrix} x_1 \\ x_2 \end{pmatrix} \odot \begin{pmatrix} \cos\alpha \\ \cos\alpha \end{pmatrix} + \begin{pmatrix} -x_2 \\ x_1 \end{pmatrix} \odot \begin{pmatrix} \sin\alpha \\ \sin\alpha \end{pmatrix}
$$

Llama / HuggingFace 等主流实现采用**前后半切分（Half-Split）** 配对（第 $i$ 维和第 $i + d_h/2$ 维配对，数学上与相邻 $(2i, 2i+1)$ 配对完全等价，只是维度重排，但切片速度更快）：

```python
class RotaryEmbedding(nn.Module):
    def __init__(self, d_h: int, max_len: int = 4096, base: float = 10000.0):
        super().__init__()
        assert d_h % 2 == 0
        # 1. 计算各维频率 theta_i: (d_h // 2,)
        inv_freq = 1.0 / (base ** (torch.arange(0, d_h, 2).float() / d_h))
        # 2. 外积算出所有 (位置 m, 频率 i) 的旋转角度 m * theta_i: (max_len, d_h // 2)
        t = torch.arange(max_len).float()
        freqs = torch.outer(t, inv_freq)
        # 3. 拼成 (max_len, d_h)，使前半维和后半维共享同一组角度
        emb = torch.cat([freqs, freqs], dim=-1)
        # 4. 扩维到 (1, 1, max_len, d_h)，方便直接对 (B, H, T, d_h) 广播
        self.register_buffer("cos_cached", emb.cos()[None, None, :, :])
        self.register_buffer("sin_cached", emb.sin()[None, None, :, :])

    @staticmethod
    def rotate_half(x: torch.Tensor) -> torch.Tensor:
        # 把 [x1, x2] 变成 [-x2, x1]
        half = x.shape[-1] // 2
        return torch.cat([-x[..., half:], x[..., :half]], dim=-1)

    def forward(self, q: torch.Tensor, k: torch.Tensor):
        # q, k: (B, H, T, d_h)
        T = q.size(2)
        cos = self.cos_cached[:, :, :T, :]              # (1, 1, T, d_h)
        sin = self.sin_cached[:, :, :T, :]              # (1, 1, T, d_h)

        q_rot = (q * cos) + (self.rotate_half(q) * sin) # (B, H, T, d_h)
        k_rot = (k * cos) + (self.rotate_half(k) * sin) # (B, H, T, d_h)
        return q_rot, k_rot
```

> [!warning] 接入 [[多头注意力机制]] 时的两个高频坑点
> 1. **只旋转 $Q$ 和 $K$，绝对不旋转 $V$**：位置信息只需要改变“谁该关注谁”的权重分布，不应扭曲 $V$ 携带的语义内容。
> 2. **必须放在拆头（`view + transpose`）之后、点积（`Q @ K.T`）之前**：因为旋转频率是按单个头的维度 $d_h$ 定义的，不是按总维度 $D$。

#### (2) ALiBi 的极简实现

ALiBi 直接在 `scores = (Q @ K.transpose(-2, -1)) / math.sqrt(d_h)` 之后、`masked_fill` 和 `softmax` 之前加上一个 `(1, H, T, T)` 的偏置矩阵：

```python
def build_alibi_bias(num_heads: int, seq_len: int, device: torch.device) -> torch.Tensor:
    # 1. 原论文斜率公式（当 H 为 2 的幂时）：2^(-8/H), 2^(-16/H), ..., 2^(-8)
    slopes = torch.pow(2.0, -8.0 * torch.arange(1, num_heads + 1, device=device) / num_heads)
    # slopes: (H, 1, 1)
    slopes = slopes.view(num_heads, 1, 1)

    # 2. 相对距离矩阵 |m - n|: (T, T)
    pos = torch.arange(seq_len, device=device)
    rel_dist = (pos.unsqueeze(1) - pos.unsqueeze(0)).abs()  # (T, T)

    # 3. 广播相乘得到 (1, H, T, T)，直接加在 scores 上
    return (-slopes * rel_dist.unsqueeze(0)).unsqueeze(0)
```

## 相关链接

- [[深度学习首页]]
- [[直观理解Transformer]]：单头缩放点积自注意力与语义偏移直觉
- [[多头注意力机制]]：拆头后的张量形状流与 RoPE 接入位置
- [[交叉注意力与Transformer架构]]：经典架构图入口处的 `Positional Encoding` 模块
- [[KV Cache概念与细节]]：推理 Decode 阶段维护位置编码偏移指针（绝对位置编码与 RoPE 切片适配）
- [[Embedding与词向量]]：词嵌入与绝对位置编码相加的输入表示
