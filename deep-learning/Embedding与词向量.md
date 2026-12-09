---
category: deep-learning
type: guide
topic: embedding
frameworks:
  - pytorch
status: seedling
tags:
  - deep-learning/pytorch
  - deep-learning/embedding
  - deep-learning/nlp
---

# Embedding 与词向量

在 [[RNN概念与实战]] 的字符级入门例子（`hello -> ohlol`）中，我们用 One-hot 向量把离散字符编成神经网络能读懂的数值输入。但只要词表从 4 个字符扩大到几万个汉字或英文单词，One-hot 就会立刻失灵。**`nn.Embedding`** 把高维稀疏的离散索引映射为低维、稠密且**可学习的连续向量（词向量）**，是 RNN、Transformer 与大语言模型的标准输入层。本文是 [[RNN概念与实战]] 的输入表示专题；领域总入口见 [[深度学习首页]]。

## 一、为什么不能一直用 One-hot 编码？

假设词表大小为 $V$（`vocab_size`），One-hot 把第 $i$ 个 token 表示为长度 $V$、仅第 $i$ 位为 `1` 其余全为 `0` 的向量。在真实 NLP 任务中它有三个硬伤：

1. **维度灾难（高维）**：中文常用词表动辄 $V = 50{,}000$，每个 token 都要占 5 万维输入；接在后面的 RNN/线性层参数量会随 $V$ 暴涨。
2. **极度稀疏（算力浪费）**：5 万个元素里只有 1 个 `1`、其余 49,999 个全是 `0`，直接拿它做矩阵乘法绝大部分计算都在乘零。
3. **硬编码、无语义距离**：任意两个不同词的 One-hot 向量两两正交（点积恒为 `0`，欧氏距离恒为 $\sqrt{2}$）。模型无法在输入空间里体现“猫”和“狗”很接近、“猫”和“微波炉”很遥远。

| 维度 | One-hot 编码 | Embedding（词嵌入） |
| --- | --- | --- |
| 向量维度 | 等于词表大小 $V$（动辄上万） | 人为设定的超参数 $E$（如 `64 / 128 / 256 / 768`） |
| 数值分布 | 极度稀疏（仅 1 个 `1`，其余全 `0`） | 低维稠密浮点向量 |
| 是否可学习 | 静态硬编码，无法随训练更新 | 权重矩阵随反向传播自动优化 |
| 语义表达 | 任意两词两两正交，无相似度概念 | 语义相近的词在向量空间里距离更近 |

## 二、`nn.Embedding` 的本质：等价于线性降维的查表操作

从数学上看，把一个 One-hot 向量 $\mathbf{o}_i \in \mathbb{R}^{1 \times V}$ 乘以一个可学习权重矩阵 $W \in \mathbb{R}^{V \times E}$，结果恰好就是**直接取出矩阵 $W$ 的第 $i$ 行**：

$$\mathbf{o}_i W = W[i, :] \in \mathbb{R}^{1 \times E}$$

`nn.Embedding(num_embeddings, embedding_dim)` 正是把这件事写成**按整数索引直接查表（Lookup Table）**——既不需要先构造巨大的 One-hot 矩阵，也不浪费算力乘零，同时在反向传播时只更新本轮 batch 中实际被查到的那几行向量。

### 核心签名与张量形状变化解答

## 第 4 题

该文件系统采用的是**链接式多级索引块**结构：每个索引块记录 248248 个数据块的物理地址和 11 个指向下一个索引块的指

```python
nn.Embedding(
    num_embeddings,      # 词表大小 V（合法索引范围 0 ~ V-1）
    embedding_dim,       # 每个 token 映射后的稠密向量维度 E
    padding_idx=None,    # 指定填充符索引（如 0）：该行向量恒为全 0 且不参与梯度更新
)
```

张量形状变化规律非常直观——**在输入整数张量的末尾追加一维 `embedding_dim`**：

- 输入 `indices`：任意形状 `(*)` 的整型张量（**必须是 `torch.int64` / `torch.long`**），序列任务中通常为 `(B, L)`（若 `batch_first=True`）或 `(L, B)`；
- 输出 `embedded`：形状 `(*, E)` 的浮点张量，即 `(B, L, E)` 或 `(L, B, E)`。

> [!important] `padding_idx` 在变长序列中的作用
> 处理不同长度的句子或姓名时（见 [[PyTorch变长序列与NameClassifier实战]]），常把短序列末尾补 `0` 对齐长度。传入 `padding_idx=0` 后，查表矩阵第 0 行会被锁定为全 `0` 且不随反向传播更新，避免无意义的填充位置干扰词向量空间。

## 三、`Embedding + RNN` 的维度衔接与 `batch_first`

把 `nn.Embedding` 接到 `nn.RNN`（或 `nn.GRU` / `nn.LSTM`）前面时，最关键的一条对齐约束是：

> **`RNN` 的 `input_size` 必须严格等于 `Embedding` 的 `embedding_dim`（而不再是词表大小 `vocab_size`）**。

```mermaid
flowchart LR
    idx["整数索引 (B, L) int64"] --> emb["nn.Embedding(V, E)"]
    emb -->|"(B, L, E) float32"| rnn["nn.RNN(input_size=E, hidden_size=H, batch_first=True)"]
    rnn -->|"out: (B, L, H)"| fc["nn.Linear(H, num_classes)"]
    fc --> logits["raw logits (B, L, num_classes)"]
```

### 用 `Embedding + nn.RNN` 改写 `hello -> ohlol`

对照 [[RNN概念与实战]] 中的 One-hot 版本，接入 `nn.Embedding` 后不再需要手工构造独热矩阵，直接喂入字符索引张量即可；同时开启 `batch_first=True` 让输入输出保持更符合直觉的 `(B, L, ...)` 排布：

```python
import torch
import torch.nn as nn

torch.manual_seed(42)

# 1. 字符词表与样本：hello -> ohlol
idx2char = ["e", "h", "l", "o"]
char2idx = {ch: i for i, ch in enumerate(idx2char)}

x_data = torch.tensor([[char2idx[c] for c in "hello"]], dtype=torch.long)  # (B=1, L=5)
y_data = torch.tensor([[char2idx[c] for c in "ohlol"]], dtype=torch.long)  # (B=1, L=5)


# 2. Embedding -> RNN -> Linear（输出 raw logits，不做末层激活）
class CharRNNWithEmbedding(nn.Module):
    def __init__(
        self,
        vocab_size: int,
        embedding_dim: int,
        hidden_size: int,
        num_layers: int = 1,
    ) -> None:
        super().__init__()
        self.embedding = nn.Embedding(vocab_size, embedding_dim)
        self.rnn = nn.RNN(
            input_size=embedding_dim,  # 与 embedding_dim 严格对齐
            hidden_size=hidden_size,
            num_layers=num_layers,
            batch_first=True,          # 输入输出均为 (B, L, *)
        )
        self.fc = nn.Linear(hidden_size, vocab_size)

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        # x: (B, L) -> embedded: (B, L, E)
        embedded = self.embedding(x)
        # out: (B, L, H)；未显式传 h0 时 PyTorch 自动初始化为全 0 张量
        out, _ = self.rnn(embedded)
        # logits: (B, L, V)
        return self.fc(out)


model = CharRNNWithEmbedding(vocab_size=4, embedding_dim=10, hidden_size=8, num_layers=2)
criterion = nn.CrossEntropyLoss()
optimizer = torch.optim.Adam(model.parameters(), lr=0.05)

for epoch in range(1, 31):
    logits = model(x_data)  # (1, 5, 4)
    # CrossEntropyLoss 对序列每步分类时，把 (B, L, V) 展平为 (B*L, V)，标签展平为 (B*L,)
    loss = criterion(logits.reshape(-1, len(idx2char)), y_data.reshape(-1))

    optimizer.zero_grad(set_to_none=True)
    loss.backward()
    optimizer.step()

    if epoch % 10 == 0 or epoch == 1:
        pred_idx = logits.argmax(dim=-1).squeeze(0).tolist()
        pred_str = "".join(idx2char[i] for i in pred_idx)
        print(f"epoch={epoch:2d} | loss={loss.item():.4f} | pred={pred_str}")
```

> [!warning] `batch_first=True` 的两个常见坑
> 1. **只影响 `input` 和 `output`，不影响隐藏状态 `h_0` / `h_n`**：即使设置了 `batch_first=True`，PyTorch 要求/返回的隐藏状态形状依然固定是 `(num_layers * num_directions, B, H)`，而不是 `(B, num_layers * num_directions, H)`。
> 2. **序列送进 `nn.CrossEntropyLoss` 的维度**：多步分类的 `logits` 形状是 `(B, L, V)`，要么像上面那样展平为 `(B * L, V)` 配 `(B * L,)`，要么转置成 `(B, V, L)`（PyTorch 要求类别维 `C` 在第 1 维）配 `(B, L)`；直接把 `(B, L, V)` 塞进去会报维度不匹配。

## 相关链接

- [[深度学习首页]]
- [[RNN概念与实战]]：RNN 基础原理、`RNNCell` / `RNN` 签名与 One-hot 版 `hello -> ohlol` 对照
- [[LSTM与GRU]]：将本文中的 `nn.RNN` 无缝替换为门控循环单元
- [[PyTorch变长序列与NameClassifier实战]]：`nn.Embedding(..., padding_idx=0)` 与 `pack_padded_sequence` 配合实战
- [[多层线性网络与激活函数#3. 为什么模型 forward 最后一步通常不做激活？]]：为何 `self.fc(out)` 后直接返回 raw logits
- [[Softmax与多分类交叉熵]]：序列每步多分类为何配合 `nn.CrossEntropyLoss()`
