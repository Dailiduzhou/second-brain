---
category: deep-learning
type: guide
topic: softmax-cross-entropy
frameworks:
  - pytorch
status: seedling
tags:
  - deep-learning/pytorch
  - deep-learning/softmax
  - deep-learning/classification
  - deep-learning/loss-function
---

# Softmax 与多分类交叉熵

在 [[逻辑斯蒂回归]] 中，模型用 Sigmoid 把单个实数得分映射到 $(0, 1)$ 来解决二分类问题；当类别数扩展到 $K > 2$ 个互斥类别（例如 MNIST 手写数字 `0`~`9`）时，就需要用 **Softmax** 将多维原始得分转换为合法的概率分布，并配合**多分类交叉熵损失（`nn.CrossEntropyLoss`）** 完成训练。本文是 [[PyTorch处理多维输入和数据集加载]] 的多分类目标函数专题；领域总入口见 [[深度学习首页]]。

## 一、为什么多分类不能套 $K$ 个独立 Sigmoid？

多分类网络的最后一层线性层（如 `nn.Linear(128, 10)`）会为每条样本输出一个长度为 $K$ 的无界原始得分向量（**logits**）：

$$\mathbf{z} = (z_1, z_2, \dots, z_K) \in \mathbb{R}^K$$

如果对每个分量分别套 Sigmoid，得到的 $K$ 个概率各自独立落在 $(0, 1)$ 内，**它们的和并不等于 $1$**——这对应的是**多标签分类**（一张图里可以同时出现“猫”和“沙发”），而不是“10 个数字里必居其一且互斥”的**单标签多分类**。

单标签多分类需要把任意实数向量 $\mathbf{z}$ 映射为一个离散概率分布（类别分布），同时满足：

1. 每个类别的概率非负：$\hat{y}_k \in (0, 1)$；
2. 所有类别的概率之和严格为 $1$：$\sum_{k=1}^{K} \hat{y}_k = 1$；
3. 得分更高的类别在映射后依然保持更高的概率。

**Softmax** 正是满足上述条件的标准映射函数。

## 二、Softmax 的定义与核心性质

对 logit 向量 $\mathbf{z} = (z_1, \dots, z_K)$，第 $k$ 个类别的预测概率定义为：

$$\hat{y}_k = \text{Softmax}(\mathbf{z})_k = \frac{e^{z_k}}{\sum_{j=1}^{K} e^{z_j}}, \qquad k = 1, 2, \dots, K$$

以 3 分类为例，假设某样本输出 $\mathbf{z} = [2.0, 1.0, 0.1]$：先取指数得到 $e^{\mathbf{z}} \approx [7.39, 2.72, 1.11]$，再除以总和 $11.22$，得到概率分布 $\hat{\mathbf{y}} \approx [0.659, 0.242, 0.099]$。指数运算同时完成了“变正”和“拉大领先优势”两件事，因此 Softmax 常被视为 $\arg\max$ 的可微平滑（soft）版本。

### 四个关键性质

- **严格单调保序**：$z_a > z_b \iff \hat{y}_a > \hat{y}_b$，所以 $\arg\max_k \hat{y}_k = \arg\max_k z_k$。推理阶段若只需要预测类别，直接对 `logits` 做 `argmax(dim=1)` 即可，无需额外做 Softmax。
- **平移不变性（数值稳定的基石）**：对所有 logit 同时减去任意常数 $c$，输出结果完全不变：
  $$\frac{e^{z_k - c}}{\sum_{j=1}^{K} e^{z_j - c}} = \frac{e^{-c} e^{z_k}}{e^{-c} \sum_{j=1}^{K} e^{z_j}} = \frac{e^{z_k}}{\sum_{j=1}^{K} e^{z_j}}$$
  工程实现通常取 $c = \max_j z_j$，使指数项自变量恒满足 $z_k - c \le 0$，从根本上避免 $e^{z_k}$ 上溢成 `inf` 进而产生 `NaN`。
- **$K = 2$ 时退化为 Sigmoid**：当只有两个类别 $(z_1, z_2)$ 时：
  $$\hat{y}_1 = \frac{e^{z_1}}{e^{z_1} + e^{z_2}} = \frac{1}{1 + e^{-(z_1 - z_2)}} = \sigma(z_1 - z_2)$$
  可见 Softmax 就是 [[逻辑斯蒂回归#二、非线性映射：Sigmoid 函数]] 在多类场景下的自然推广；二分类只需直接预测差值 $z = z_1 - z_2$ 这 1 个 logit。
- **温度系数 $T$（延伸）**：在缩放形式 $\text{Softmax}(\mathbf{z} / T)$ 中，$T < 1$ 会拉大得分差距使分布更尖锐（趋近 one-hot），$T > 1$ 会压平差距使分布更均匀；这一特性广泛用于知识蒸馏与大语言模型采样控制（解码采样中的应用见 [[文本生成采样]]）。

## 三、多分类交叉熵损失与梯度推导

### 1. 从交叉熵定义到负对数似然

将真实类别 $c \in \{1, \dots, K\}$ 表示为 one-hot 向量 $\mathbf{y}$（仅 $y_c = 1$，其余 $y_k = 0$），代入信息论交叉熵 $H(p, q) = -\sum_{k=1}^{K} p_k \ln q_k$，单样本的**多分类交叉熵损失**化简为：

$$L_{\text{CE}}(\mathbf{y}, \hat{\mathbf{y}}) = -\sum_{k=1}^{K} y_k \ln \hat{y}_k = -\ln \hat{y}_c = -z_c + \ln \sum_{j=1}^{K} e^{z_j}$$

- **直觉**：损失只惩罚“正确类别 $c$ 分配到的预测概率 $\hat{y}_c$”——$\hat{y}_c \to 1$ 时损失趋近 $0$；$\hat{y}_c \to 0$（模型把高概率全押给了错误类别）时损失趋向 $+\infty$。
- **概率论视角**：与 [[逻辑斯蒂回归]] 中 BCE 对应伯努利分布一致，多分类交叉熵等价于假设标签服从多类离散分布（Categorical distribution）并做 [[概统知识梳理#最大似然估计（MLE）]]。

### 2. Softmax + 交叉熵的极简梯度

把 $L = -z_c + \ln \sum_{j=1}^{K} e^{z_j}$ 直接对第 $k$ 个 logit $z_k$ 求偏导：

$$\frac{\partial L}{\partial z_k} = -\mathbb{I}(k = c) + \frac{e^{z_k}}{\sum_{j=1}^{K} e^{z_j}} = \hat{y}_k - y_k$$

写成向量形式即 $\nabla_{\mathbf{z}} L = \hat{\mathbf{y}} - \mathbf{y}$，与二分类中 Sigmoid + BCE 的导数形式 $\hat{y} - y$ 高度统一：

- 对正确类别（$y_c = 1$）：梯度为 $\hat{y}_c - 1 \le 0$，梯度下降会把 $z_c$ 往大推；
- 对错误类别（$y_k = 0$）：梯度为 $\hat{y}_k \ge 0$，梯度下降会把 $z_k$ 往小压，且误判概率越高的错误类别惩罚力度越大。

## 四、PyTorch 工程写法：`nn.CrossEntropyLoss()` 避坑

> [!important] 模型末尾只输出 raw `logits`，不要手动套 `Softmax`
> 与二分类优先用 `nn.BCEWithLogitsLoss()` 一样，PyTorch 多分类一律推荐**模型输出 raw `logits` + 损失使用 `nn.CrossEntropyLoss()`**。
> `nn.CrossEntropyLoss()` 内部等价于 `nn.LogSoftmax` + `nn.NLLLoss`，借助平移不变性与 LogSumExp 技巧（令 $m = \max_j z_j$）：
> $$\ln \text{Softmax}(\mathbf{z})_c = (z_c - m) - \ln \sum_{j=1}^{K} e^{z_j - m}$$
> 避免了先显式算出 `torch.softmax(logits)` 下溢成 `0.0` 再取 `log(0)` 导致 `-inf` / `NaN` 的风险。如果已经在模型最后一层手动加了 `nn.Softmax(dim=1)` 再传给 `nn.CrossEntropyLoss()`，等于做了**两次 Softmax**，会严重压缩 logit 范围并拖垮训练收敛。

### 最小用法与张量形状约定

```python
import torch
import torch.nn as nn

# 模拟 batch_size=2、num_classes=4 的模型原始输出 logits（未经过 Softmax）
logits = torch.tensor(
    [
        [2.0, 1.0, 0.1, -0.5],
        [-1.0, 0.2, 3.1, 0.4],
    ],
    dtype=torch.float32,
)
# 真实标签是类别索引 (B,)，dtype 必须是 torch.int64（即 long），不需要手动转 one-hot
targets = torch.tensor([0, 2], dtype=torch.long)

# 1. 训练期：直接把 raw logits 和类别索引送进 CrossEntropyLoss
criterion = nn.CrossEntropyLoss()
loss = criterion(logits, targets)

# 2. 推理期：按需取概率分布或直接取预测类别
probs = torch.softmax(logits, dim=1)   # 每行之和为 1，形状 (2, 4)
preds = logits.argmax(dim=1)           # 等价于 probs.argmax(dim=1)，形状 (2,)
```

两个高频报错点：

- **`targets` 形状与类型**：常规分类下 `targets` 必须是形状为 `(B,)` 的一维 `torch.int64` 张量（取值 `0`~`K-1`），不能写成 `(B, 1)`，也不能传 `float32` 索引。
- **`dim` 参数**：`torch.softmax(logits, dim=1)` 与 `logits.argmax(dim=1)` 中 `dim=1` 表示沿着**类别维**归一化或取最大值；误写成 `dim=0` 会沿着 batch 维跨样本归一化，逻辑完全错误。

### 分类任务输出层与损失函数选型速查

| 任务类型 | 类别关系 | 输出层维度 | 推荐损失函数 | 推理写法 |
| --- | --- | --- | --- | --- |
| 二分类 | 互斥 2 类 | `(B, 1)` raw logit | `nn.BCEWithLogitsLoss()` | `torch.sigmoid(logits) >= 0.5`（或直接 `logits >= 0`） |
| 单标签多分类（如 MNIST） | 互斥 $K > 2$ 类 | `(B, K)` raw logits | `nn.CrossEntropyLoss()` | 判类别用 `logits.argmax(dim=1)`；取概率用 `torch.softmax(logits, dim=1)` |
| 多标签多分类 | $K$ 个独立二元属性，可同时成立 | `(B, K)` raw logits | `nn.BCEWithLogitsLoss()` | 对每个类别独立判定 `torch.sigmoid(logits) >= 0.5` |

## 相关链接

- [[深度学习首页]]
- [[PyTorch处理多维输入和数据集加载]]：在 MNIST 10 分类实战中串联数据加载、MLP 与 `nn.CrossEntropyLoss()`
- [[逻辑斯蒂回归]]：二分类特例（Sigmoid + `nn.BCEWithLogitsLoss()`）与 BCE 推导
- [[多层线性网络与激活函数#3. 为什么模型 forward 最后一步通常不做激活？]]：为什么回归/分类模型的 `forward` 末层通常都不加 `ReLU`、`Sigmoid` 或 `Softmax`
- [[CNN概念介绍]]：CNN 分类头输出的 raw logits 同样直接交给 `nn.CrossEntropyLoss()`
- [[RNN概念与实战]]：序列每步多分类损失与自回归生成（作古诗）中的 Softmax 温度采样
- [[PyTorch变长序列与NameClassifier实战]]：多国姓名分类中的 `nn.CrossEntropyLoss()` 与推理置信度计算
- [[直观理解Transformer]]：缩放点积注意力中的 Softmax 权重归一化与 $\sqrt{d_k}$ 防止饱和
- [[自回归生成与因果掩码]]：Softmax 前的 $-\infty$ 因果掩码与推理期 Temperature / Top-k / Top-p 解码采样
- [[文本生成采样]]：温度系数 $T$ 在 LLM 解码采样中的应用与 Top-k / Top-p / Min-p 截断策略
- [[概统知识梳理#最大似然估计（MLE）]]：交叉熵最小化等价于最大似然估计的概率论依据
