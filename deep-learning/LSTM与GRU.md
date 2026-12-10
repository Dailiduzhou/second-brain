---
category: deep-learning
type: guide
topic: lstm-and-gru
frameworks:
  - pytorch
status: seedling
tags:
  - deep-learning/pytorch
  - deep-learning/rnn
  - deep-learning/lstm
  - deep-learning/gru
---

# LSTM 与 GRU

基础 [[RNN概念与实战]] 在理论上有“记忆历史”的能力，但一旦序列稍长，反向传播沿时间步反复连乘权重矩阵会导致严重的**梯度消失或梯度爆炸**，模型只能记住最近几步的局部上下文。**LSTM（长短期记忆网络）** 与  **GRU（门控循环单元）** 通过引入可学习的“门控开关”动态控制信息的保留与遗忘，成为实际工程中最常用的循环层替代方案。本文重点解释二者的核心作用、选型权衡与 PyTorch API 差异；端到端实战见 [[PyTorch变长序列与NameClassifier实战]]，领域总入口见 [[深度学习首页]]。

## 一、为什么基础 RNN 记不住长依赖？

在基础 RNN 中，隐藏状态按 $h_t = \tanh(W_{ih} x_t + W_{hh} h_{t-1} + b)$ 递推。按时间展开做反向传播（BPTT）时，第 $T$ 步的损失要传回很早的第 $1$ 步，链式法则必须连续乘上 $(T - 1)$ 次隐状态权重 $W_{hh}$ 与 $\tanh$ 导数（$\tanh'(z) \in (0, 1]$）：

- **梯度消失（Vanishing Gradient）**：当连乘因子小于 $1$ 时，梯度随时间跨度指数级衰减至接近 $0$，靠前时间步的参数几乎得不到更新——模型“读到句尾就忘了句首主语”；
- **梯度爆炸（Exploding Gradient）**：当权重特征值大于 $1$ 时，连乘会导致梯度急剧放大甚至溢出为 `NaN`（工程中通常配合梯度裁剪 `torch.nn.utils.clip_grad_norm_` 兜底）。

为了解决**梯度消失与长程记忆丢失**，需要一条能让重要历史信息尽量“无损直通”的加法路径，而不是每一步都硬做一次矩阵乘加和非线性挤压——这就是 LSTM 与 GRU 引入**门控机制（Gating）**的动机。

## 二、LSTM：双状态 + 三道门

**LSTM（Long Short-Term Memory）** 在普通隐藏状态 $h_t$（短期工作记忆）之外，专门增加了一条贯穿整个时间轴的**细胞状态 $c_t$（Cell State，长期记忆传送带）**。相邻时间步之间，$c_t$ 主要通过**逐元素乘法与加法**更新，梯度可以沿这条近乎线性的通路顺畅回传到很早的时间步。

LSTM 用三个取值落在 $(0, 1)$ 区间（经 Sigmoid 生成）的门控向量精细控制信息进出：

1. **遗忘门（Forget Gate）**：决定旧细胞状态 $c_{t-1}$ 里哪些历史信息该丢弃（接近 `0`）、哪些该保留（接近 `1`）。例如读到新主语时，忘掉上一个主语的单复数信息。
2. **输入门（Input Gate）**：决定当前时间步的新输入 $x_t$ 中，有哪些值得写入长期细胞状态 $c_t$。
3. **输出门（Output Gate）**：决定把更新后的细胞状态 $c_t$ 过滤出多少作为本步对外可见的隐藏状态 $h_t$（传递给下一层或分类头）。

> [!important] `nn.LSTM` 最大的接口差异：状态是二元组 `(h_n, c_n)`
> 与 `nn.RNN` / `nn.GRU` 只返回单个 `h_n` 不同，`nn.LSTM` 的输入初始状态与返回最终状态都是一个包含**两个张量的元组 `(h, c)`**，其中 `h` 与 `c` 的形状完全相同，均为 `(num_layers * num_directions, B, H)`。把 `nn.RNN` 改成 `nn.LSTM` 时，如果漏掉解包 `(h_n, c_n)`，后续直接把元组送进 `torch.cat` 或 `nn.Linear` 会立刻报 `TypeError`。

## 三、GRU：合并状态 + 两道门

**GRU（Gated Recurrent Unit）** 可以看作 LSTM 的轻量化演进版本：它**不再区分 $c_t$ 与 $h_t$**，只维护单一隐藏状态 $h_t$，并将三道门精简为两道门：

1. **重置门（Reset Gate）**：控制计算当前候选状态时要忽略多少过去的历史 $h_{t-1}$——用来捕捉短距离依赖（当重置门接近 `0` 时，相当于把历史清零、重新开始读当前输入）。
2. **更新门（Update Gate）**：把 LSTM 的“遗忘门 + 输入门”合二为一，直接用互补权重在旧记忆与新候选状态之间做插值：
   $$h_t = (1 - z_t) \odot h_{t-1} + z_t \odot \tilde{h}_t$$
   当更新门 $z_t \approx 0$ 时，旧信息几乎原封不动地直通到下一步，从而保留长距离依赖。

GRU 的直接工程收益：
- 参数量约为同维度 LSTM 的 **3/4**（3 组门控线性变换 vs LSTM 的 4 组），训练与推理更快；
- 返回格式 `(output, h_n)` 与 `nn.RNN` **完全一致**，几乎可以零改造替换；
- 在中小规模数据集（例如 [[PyTorch变长序列与NameClassifier实战]] 的姓名分类）上往往收敛更快且不易过拟合。

## 四、RNN vs LSTM vs GRU 选型与接口对比

| 维度 | `nn.RNN` | `nn.LSTM` | `nn.GRU` |
| --- | --- | --- | --- |
| 内部状态 | 仅 `h_t` | `h_t`（隐状态）+ `c_t`（细胞状态） | 仅 `h_t`（融合长短期记忆） |
| 门控数量 | 无（仅线性 + `tanh`） | 3 个门（遗忘 / 输入 / 输出） | 2 个门（重置 / 更新） |
| 单层参数量级（相对基准） | $1\times$ | 约 $4\times$ | 约 $3\times$ |
| `forward` 返回值 | `(output, h_n)` | `(output, (h_n, c_n))` | `(output, h_n)` |
| 适用场景 | 教学演示、极短序列基线 | 序列很长、数据量充足、需要强长程记忆 | 绝大多数中短序列任务的默认首选，兼顾效果与效率 |

### 简短 PyTorch 维度与接口对照示例

下面用完全相同的输入张量 `(B=4, L=6, E=16)` 对比 `nn.RNN`、`nn.GRU` 与 `nn.LSTM` 的调用方式、输出形状和参数量差异：

```python
import torch
import torch.nn as nn

batch_size, seq_len, input_size, hidden_size, num_layers = 4, 6, 16, 32, 2
x = torch.randn(batch_size, seq_len, input_size)  # batch_first=True -> (B, L, E)

rnn = nn.RNN(input_size, hidden_size, num_layers=num_layers, batch_first=True)
gru = nn.GRU(input_size, hidden_size, num_layers=num_layers, batch_first=True)
lstm = nn.LSTM(input_size, hidden_size, num_layers=num_layers, batch_first=True)

# 1. RNN 与 GRU 接口完全一致：返回 (output, h_n)
out_rnn, hn_rnn = rnn(x)
out_gru, hn_gru = gru(x)

# 2. LSTM 返回 (output, (h_n, c_n))，务必解包二元组
out_lstm, (hn_lstm, cn_lstm) = lstm(x)

# 无论 batch_first 是否为 True：
#   output 形状均为 (B, L, H) = (4, 6, 32)
#   h_n / c_n 形状均为 (num_layers * num_directions, B, H) = (2, 4, 32)
for name, mod, out, hn in [
    ("RNN ", rnn, out_rnn, hn_rnn),
    ("GRU ", gru, out_gru, hn_gru),
    ("LSTM", lstm, out_lstm, hn_lstm),
]:
    n_params = sum(p.numel() for p in mod.parameters())
    print(f"{name} | out={tuple(out.shape)} | hn={tuple(hn.shape)} | params={n_params}")
```

> [!tip] 工程小习惯：训练循环里顺手加梯度裁剪
> 即便换用了 LSTM 或 GRU，面对较长序列时梯度爆炸仍可能发生。在 `loss.backward()` 之后、`optimizer.step()` 之前加上一行 `torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)`，几乎无额外成本，却能有效防止 `loss` 突然变 `NaN`。

## 相关链接

- [[深度学习首页]]
- [[RNN概念与实战]]：基础 RNN 递推公式、`RNNCell` / `RNN` 签名与 `hello -> ohlol` 入门示例
- [[Embedding与词向量]]：将离散词索引映射为稠密向量再送入 LSTM / GRU
- [[PyTorch变长序列与NameClassifier实战]]：使用双向 GRU（`nn.GRU(..., bidirectional=True)`）完成姓名国籍分类端到端实战
