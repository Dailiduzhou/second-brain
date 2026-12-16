---
category: deep-learning
type: practice
topic: rnn
frameworks:
  - pytorch
status: seedling
tags:
  - deep-learning/pytorch
  - deep-learning/rnn
  - deep-learning/nlp
---

# RNN 概念与实战

前面介绍的 [[多层线性网络与激活函数]] 处理定长特征向量，[[CNN概念介绍]] 处理二维空间网格图像；而当面对**文本、语音、股票走势、传感器读数**这类按时间或语序展开的一维**串行序列数据（Sequential Data）** 时，前后元素之间存在强烈的顺序依赖，且序列长度不固定。**RNN（Recurrent Neural Network，循环神经网络）** 通过维护一个跨时间步传递的**隐藏状态（Hidden State）**，把历史上下文持续带入当前步的计算中。

本文作为 RNN 系列的总览与入门主线，讲清 RNN 原理、`RNNCell` / `RNN` 签名与多层维度流、One-hot 字符转换入门示例（`hello -> ohlol`）以及 NLP 任务范式延伸；三个高复用进阶专题已拆分为独立原子笔记：

| 专题方向 | 解决的核心问题 | 原子笔记 |
| --- | --- | --- |
| 输入表示升级 | 克服 One-hot 高维稀疏与硬编码痛点，`nn.Embedding` 查表与 `batch_first` 对齐 | [[Embedding与词向量]] |
| 长程记忆与门控 | 缓解普通 RNN 梯度消失，对比 LSTM 与 GRU 门控职责及返回格式差异 | [[LSTM与GRU]] |
| 变长序列与端到端实战 | 双向 GRU 拼接、`padding` / `pack_padded_sequence` 与 Name Classifier 完整代码 | [[PyTorch变长序列与NameClassifier实战]] |

领域总入口见 [[深度学习首页]]。

## 一、什么是 RNN？隐藏状态与时间轴参数共享

对于一条长度为 $T$ 的输入序列 $(x_1, x_2, \dots, x_T)$，普通前馈网络会孤立地处理每个 $x_t$；而 RNN 在每个时间步 $t$ 同时接收两份输入：

1. **当前步输入** $x_t$；
2. **上一步传来的隐藏状态** $h_{t-1}$（浓缩了 $x_1 \dots x_{t-1}$ 的历史记忆）。

经过同一个循环单元计算后，更新出新的隐藏状态 $h_t$，既可以送往输出层产生预测，又会作为下一步 $t+1$ 的历史输入继续向后传递——这种“把自身输出再喂回下一步”的闭环结构就是所谓的 **Recurrent（循环）**。

![rnn](./assets/rnn.webp)

将循环结构沿时间轴展开（Unfold）后如上图所示，核心递推公式为：

$$h_t = \tanh(W_{ih} x_t + b_{ih} + W_{hh} h_{t-1} + b_{hh})$$

> [!note] 对照图示理解参数共享
> 图中不同时间步上的输入权重 $u$（对应公式中的 $W_{ih}$）、隐状态递推权重 $v$（对应 $W_{hh}$）与输出权重 $w$ 在整个时间轴上是**完全共享同一套参数**的（类似 [[CNN概念介绍]] 在二维空间上共享卷积核）。这使 RNN 能够处理任意长度的序列，而参数量不随序列长度增加。

## 二、`RNNCell` 内部构造与维度要求

初学者常困惑：**`input_size` 和 `hidden_size` 必须相等吗？答案是不需要。**

拆开最基本的单步单元 `RNNCell(input_size, hidden_size)`，其内部就是两路线性变换相加再过 $\tanh$：

- 当前步输入 $x_t$ 形状为 `(B, input_size)`，乘以 $W_{ih}^\top \in \mathbb{R}^{\text{input\_size} \times \text{hidden\_size}}$ 后投影到 **`(B, hidden_size)`**；
- 上一步隐藏态 $h_{t-1}$ 形状为 `(B, hidden_size)`，乘以 $W_{hh}^\top \in \mathbb{R}^{\text{hidden\_size} \times \text{hidden\_size}}$ 后保持为 **`(B, hidden_size)`**；
- 两路同为 `(B, hidden_size)` 的向量相加并经过 $\tanh$（将数值压在 $(-1, 1)$ 内以抑制逐step发散），得到新的 $h_t$，形状仍为 `(B, hidden_size)`。

因此维度要求非常明确：**`input_size` 由外部特征维决定，`hidden_size` 是内部记忆向量维，二者各自独立；唯一必须处处对齐的是相邻时间步之间传递的 `hidden_size`。**

## 三、PyTorch 中的 `nn.RNNCell` 与 `nn.RNN`

PyTorch 提供了两个层次的循环接口：`nn.RNNCell` 只算**单个时间步**（需要自己写 `for` 循环遍历序列），`nn.RNN` 直接封装了**整条序列循环 + 多层堆叠 + 双向扫描**。

### 1. 构造签名

```python
# 单步循环单元：仅执行 1 个时间步
nn.RNNCell(
    input_size,
    hidden_size,
    bias=True,
    nonlinearity="tanh",   # 可选 "tanh" 或 "relu"
)

# 整序列循环层：内部自动沿时间步展开，并支持多层与双向
nn.RNN(
    input_size,
    hidden_size,
    num_layers=1,          # 纵向堆叠的循环层数
    nonlinearity="tanh",
    bias=True,
    batch_first=False,     # 默认 False -> (L, B, E)；设为 True -> (B, L, E)
    dropout=0.0,           # 层间 dropout（仅 num_layers > 1 时生效）
    bidirectional=False,   # 是否启用双向 RNN
)
```

### 2. 张量形状速查（`batch_first` 关键区别）

记批大小为 $B$、序列长度为 $L$、输入维为 $E$（`input_size`）、隐藏维为 $H$（`hidden_size`）、层数为 $N$（`num_layers`）、方向数为 $D$（单向 $1$、双向 $2$）：

| 接口 / 配置 | 输入 `x` 形状 | 初始/最终隐藏态 `h_0` / `h_n` | 输出 `out` 形状 |
| --- | --- | --- | --- |
| `nn.RNNCell`（单步） | `(B, E)` | 输入 `h_{t-1}`: `(B, H)` | 返回 `h_t`: `(B, H)` |
| `nn.RNN(..., batch_first=False)`（默认） | `(L, B, E)` | `(D * N, B, H)` | `(L, B, D * H)` |
| `nn.RNN(..., batch_first=True)`（工程常用） | `(B, L, E)` | `(D * N, B, H)` | `(B, L, D * H)` |

> [!important] 牢记 `batch_first=True` 的“例外”
> `batch_first=True` 只交换**输入 `x`** 和**输出 `out`** 的前两维（从 `(L, B, *)` 变成 `(B, L, *)`）；**隐藏状态 `h_0` 与 `h_n` 的形状永远是 `(D * N, B, H)`**，batch 维始终在第 1 维。若省略 `h_0`，PyTorch 默认初始化为同设备的全零张量。

### 3. 对照图解理解多层 RNN 的两个返回值

![RNN with multi-layers](./assets/rnn_multi-layers.png)

结合上图中的具体数值（`batch_size=64, seq_len=28, input_size=28, hidden_size=100, num_layers=2, batch_first=True`）可以一次分清 `out, hn = rnn(x, h0)` 的两个返回值：

- **`out`（图中顶部 Depth-wise output，`[64, 28, 100]`）**：**最顶层（第 2 层）在所有 28 个时间步**的输出序列，适合每个时间步都要做预测的任务（序列标注、语言模型）；
- **`hn`（图中右侧 Time-wise output，`[2, 64, 100]`）**：**最后一个时间步（$t_{28}$）上，第 1 层与第 2 层各自的最终隐藏态**（`hs1` 与 `hs2`），适合把整条序列浓缩成定长向量再分类的任务（如 [[PyTorch变长序列与NameClassifier实战]]）。

## 四、入门实战：One-hot 字符序列转换（`hello -> ohlol`）

构造一个极简的字符级多步分类任务：输入 5 个字符 `"hello"`，要求模型在每个时间步依次输出对应位置的目标字符 `"ohlol"`（词表仅 4 个字符 `['e', 'h', 'l', 'o']`，此时可以直接把每个字符编成 4 维 One-hot 向量，且令 `hidden_size = 4` 直接充当 4 类得分 logits）。

### 1. 用 `nn.RNNCell` 手动展开时间步（理解 `init_hidden` 与 `loss += criterion(...)`）

```python
import torch
import torch.nn as nn

torch.manual_seed(42)

idx2char = ["e", "h", "l", "o"]
char2idx = {ch: i for i, ch in enumerate(idx2char)}

x_idx = [char2idx[c] for c in "hello"]  # [1, 0, 2, 2, 3]
y_idx = [char2idx[c] for c in "ohlol"]  # [3, 1, 2, 3, 2]

# 构造 One-hot 查找表：eye(4) 的第 i 行即第 i 个字符的 4 维 One-hot 向量
one_hot_lookup = torch.eye(len(idx2char), dtype=torch.float32)
# 形状 (L=5, B=1, E=4)
inputs = one_hot_lookup[x_idx].unsqueeze(1)
# 形状 (L=5, B=1)
labels = torch.tensor(y_idx, dtype=torch.long).unsqueeze(1)


class CharRNNCellModel(nn.Module):
    def __init__(self, input_size: int, hidden_size: int, batch_size: int) -> None:
        super().__init__()
        self.batch_size = batch_size
        self.hidden_size = hidden_size
        self.rnncell = nn.RNNCell(input_size=input_size, hidden_size=hidden_size)

    def init_hidden(self) -> torch.Tensor:
        # 在每个序列开始前生成全零初始隐藏态 h_0，形状 (B, H)
        return torch.zeros(self.batch_size, self.hidden_size)

    def forward(self, x_t: torch.Tensor, hidden: torch.Tensor) -> torch.Tensor:
        return self.rnncell(x_t, hidden)


model = CharRNNCellModel(input_size=4, hidden_size=4, batch_size=1)
criterion = nn.CrossEntropyLoss()
optimizer = torch.optim.Adam(model.parameters(), lr=0.1)

for epoch in range(1, 31):
    optimizer.zero_grad(set_to_none=True)
    hidden = model.init_hidden()
    loss = torch.tensor(0.0)
    preds: list[str] = []

    # 沿时间步手动展开：每步更新 hidden 并把该步 loss 累加到同一张计算图上
    for x_t, y_t in zip(inputs, labels):
        hidden = model(x_t, hidden)          # x_t: (1, 4), hidden: (1, 4)
        loss = loss + criterion(hidden, y_t) # y_t: (1,)
        preds.append(idx2char[int(hidden.argmax(dim=1).item())])

    # 整条序列走完后再统一反向传播（即按时间展开的反向传播 BPTT）
    loss.backward()
    optimizer.step()

    if epoch % 10 == 0 or epoch == 1:
        print(f"epoch={epoch:2d} | loss={loss.item():.4f} | pred={''.join(preds)}")
```

两处关键设计细节：

- **`init_hidden()` 的意义**：每个新序列（新 epoch / 新 batch）开始前必须重新初始化全零 `h_0`，不能把上一轮带历史计算图的 `hidden` 跨 epoch 复用，否则会触发“重复反向传播旧计算图”报错或污染不相关样本的记忆。
- **`loss = loss + criterion(hidden, y_t)` 的意义**：此处累加的是**挂在计算图上的标量 Tensor**（绝不能写 `loss.item()`），这样 5 个时间步的误差都会汇聚到同一个总 `loss`，最后调用一次 `loss.backward()` 就能沿 $t=5 \to 4 \to \dots \to 1$ 完整回传梯度。

### 2. 用 `nn.RNN` 消除手工时间循环

换成 `nn.RNN` 后，不再需要手写 `for x_t, y_t in zip(...)`，整条序列 `(L, B, E)` 一次前向算完，再把 `(L, B, H)` 展平为 `(L * B, H)` 一次性算完所有时间步的交叉熵：

```python
rnn = nn.RNN(input_size=4, hidden_size=4, num_layers=1)  # 默认 batch_first=False
h0 = torch.zeros(1, 1, 4)                                # (num_layers, B, H)
out, hn = rnn(inputs, h0)                                # out: (5, 1, 4), hn: (1, 1, 4)
loss = criterion(out.reshape(-1, 4), labels.reshape(-1)) # 一次完成 5 步总损失
```

> [!tip] 从入门走向实战的三步演进
> 上面的玩具示例刻意省略了真实工程的三个核心问题：词表扩大到上万时 One-hot 会维度爆炸（见 [[Embedding与词向量]]）；序列变长时普通 `nn.RNN` 会梯度消失（见 [[LSTM与GRU]]）；同一个 batch 里序列长短不一且需要利用上下文双向信息（见 [[PyTorch变长序列与NameClassifier实战]]）。

## 五、任务范式延伸：从姓名分类到“作古诗”

几乎所有经典 RNN 系 NLP 应用都共享同一套三段式骨架——**`Embedding → RNN / GRU / LSTM → Linear`**，差别只在于**输入输出的拓扑结构（何时读取输出）**与**推理方式**：

| 任务范式 | 结构特征 | 代表任务 | 关键工程差异 |
| --- | --- | --- | --- |
| **Many-to-One（多对一）** | 读完整条序列，只取末步 `hidden` 送进 `Linear` 产出 1 个类别 | 姓名国籍分类（[[PyTorch变长序列与NameClassifier实战]]）、情感分析 | 关注序列全局表征；常配双向循环层并拼接正反向末态 |
| **Many-to-Many（同步标注）** | 每个时间步的 `out[t]` 都经过 `Linear` 产出该步标签 | `hello -> ohlol`、分词、词性标注、NER | 展平 `(B, L, C)` 算每步交叉熵；若含 `PAD` 需设 `CrossEntropyLoss(ignore_index=PAD_IDX)` |
| **Many-to-Many（自回归生成）** | 训练时预测“下一个 token”（输入右移 1 位作标签），推理时循环把刚生成的字喂回下一步 | **作古诗**、字符级/词级文本续写 | **必须用单向 RNN**（不能偷看未来字）；推理期按 Softmax + 温度系数 $T$（见 [[Softmax与多分类交叉熵]]）采样出下一字并滚动续写 |

以**作古诗**为例，它本质上仍是同一个 `Embedding → GRU/LSTM → Linear(H, vocab_size)` 网络：
- **训练阶段**：把诗句 `"<BOS>床前明月光<EOS>"` 拆成输入 `"<BOS>床前明月光"` 与目标 `"床前明月光<EOS>"`，每个时间步用 `nn.CrossEntropyLoss` 学习“给定前文预测下一个汉字”的条件概率分布；
- **生成阶段**：给定起始提示字（例如藏头诗首字）与初始 `h_0`，模型输出下一个字的概率分布，采样出一个字后，将**这个新字与当前 `hidden`** 一并喂回模型预测再下一个字，如此滚动直到生成 `<EOS>` 或达到格律字数。

## 相关链接

- [[深度学习首页]]
- [[Embedding与词向量]]：从 One-hot 缺点引出 `nn.Embedding`、`Embedding + RNN` 与 `batch_first`
- [[LSTM与GRU]]：长序列梯度消失与门控循环单元作用、接口与选型对比
- [[PyTorch变长序列与NameClassifier实战]]：双向 GRU、维度设计、`padding` / `pack_padded_sequence` 与完整 Name Classifier 代码
- [[CNN概念介绍]]：对比 CNN 的“空间参数共享”与 RNN 的“时间轴参数共享”
- [[Softmax与多分类交叉熵]]：序列每步多分类损失与自回归生成中的温度采样
- [[多层线性网络与激活函数#3. 为什么模型 forward 最后一步通常不做激活？]]：为何 `Linear` 分类头末尾不加激活
- [[直观理解Transformer]]：从 RNN 串行隐藏状态演进到 Transformer 并行自注意力机制
- [[自回归生成与因果掩码]]：对比单向 RNN 串行自回归训练与 Transformer 因果掩码并行训练
- [[文本生成采样]]：作古诗生成阶段的温度采样与 Transformer 解码策略同源（Greedy / Top-k / Top-p / Min-p）
