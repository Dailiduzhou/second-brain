---
category: deep-learning
type: practice
topic: linear-regression
frameworks:
  - pytorch
status: seedling
tags:
  - deep-learning/pytorch
  - deep-learning/linear-regression
---

# PyTorch 实现线性回归

本文把 [[深度学习基础概念]] 中的线性模型、均方误差（MSE）与梯度下降落成第一个可运行的 PyTorch 程序，拆解 PyTorch 训练的标准四步法与训练循环核心细节。环境配置见 [[uv管理PyTorch项目]]，领域总入口见 [[深度学习首页]]。

## 一、PyTorch 训练的标准四步法

无论是只有 2 个参数的线性回归，还是深层神经网络，PyTorch 训练代码几乎都遵循同一套四步骨架：

1. **准备数据集**：当前只有极少量样本，直接用 `x_data` 和 `y_data` 两个张量表示（拟合简单规律 $y = 2x$）。
2. **设计模型**：继承 `torch.nn.Module`，组合内置层（本例为 `nn.Linear(1, 1)`）并实现 `forward`。
3. **构建损失函数与优化器**：损失函数用 `nn.MSELoss()`，优化器用 `torch.optim.SGD` 并指定学习率 `lr=0.01`。
4. **训练循环与推理**：反复执行“前向传播 → 计算损失 → 清零梯度 → 反向传播 → 更新参数”，训练完成后在无梯度上下文中预测。

> [!note] 线性回归 MSE 的概率论视角
> 如果假设样本观测值满足 $y = wx + b + \varepsilon$ 且随机噪声 $\varepsilon \sim N(0, \sigma^2)$ 独立同分布，那么对参数 $(w, b)$ 做 [[概统知识梳理#最大似然估计（MLE）]] 时，最大化对数似然函数等价于最小化均方误差（MSE）。

## 二、完整最小可运行示例

```python
import torch
import torch.nn as nn

# 固定随机种子，方便复现初始权重
torch.manual_seed(42)

# 1. 准备数据集：形状必须是 (N, 1)，即 (样本数, 特征数)
x_data = torch.tensor([[1.0], [2.0], [3.0]], dtype=torch.float32)
y_data = torch.tensor([[2.0], [4.0], [6.0]], dtype=torch.float32)


# 2. 使用 nn.Module 设计线性模型：y_hat = w * x + b
class LinearModel(nn.Module):
    def __init__(self) -> None:
        super().__init__()
        # in_features=1, out_features=1，默认 bias=True
        self.linear = nn.Linear(1, 1)

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        return self.linear(x)


model = LinearModel()

# 3. 构建损失函数与优化器
criterion = nn.MSELoss()  # 默认 reduction="mean"，即对所有样本求均方误差
optimizer = torch.optim.SGD(model.parameters(), lr=0.01)

# 4. 训练循环
epochs = 1000
for epoch in range(1, epochs + 1):
    # (1) 前向传播：通过 model(x) 触发 __call__，不要直接调 model.forward(x)
    y_pred = model(x_data)
    # (2) 计算当前批的损失（标量 Tensor，挂在计算图末端）
    loss = criterion(y_pred, y_data)

    # (3) 清零历史梯度 -> (4) 反向传播算新梯度 -> (5) 按梯度更新参数
    optimizer.zero_grad()
    loss.backward()
    optimizer.step()

    if epoch % 200 == 0 or epoch == 1:
        print(f"epoch={epoch:4d} | loss={loss.item():.6f}")

# 查看学习到的参数（理想值为 w=2.0, b=0.0）
w = model.linear.weight.item()
b = model.linear.bias.item()
print(f"learned: w={w:.4f}, b={b:.4f}")

# 推理预测：切换到 eval 模式并关闭自动求导
model.eval()
with torch.no_grad():
    x_test = torch.tensor([[4.0]], dtype=torch.float32)
    y_test = model(x_test)
    print(f"pred(x=4.0) = {y_test.item():.4f}")
```

在该 3 样本数据集上，学习率 `lr=0.01` 满足收敛步长条件，训练 1000 轮后 `loss` 会迅速降到接近 `0`，参数会逼近 $w \approx 2.0$、$b \approx 0.0$，`x=4.0` 的预测值逼近 `8.0`。

## 三、关键流程拆解与常见坑

### 1. 数据张量构造与形状 `(N, 1)`

> [!warning] 两个最常见的新手报错
> - **构造语法**：`torch.Tensor([1.0], [2.0], [3.0])` 会直接报 `TypeError`（传入了 3 个位置参数）。二维张量必须用嵌套列表 `torch.tensor([[1.0], [2.0], [3.0]])`。
> - **一维 vs 二维形状**：`nn.Linear(1, 1)` 要求输入最后一维等于 `in_features=1`。如果写成 `torch.tensor([1.0, 2.0, 3.0])`（形状 `(3,)`），PyTorch 会把它当成“1 条 3 维特征的样本”，引发矩阵乘法维度不匹配。

此外，日常创建确定数值的张量推荐用小写 **`torch.tensor(...)`**（会拷贝数据并按需推断或显式指定 `dtype`），避免混用大写 `torch.Tensor(...)`（老式类构造，传整数时会分配未初始化的脏内存）。

### 2. 为什么调用 `model(x)` 而不是 `model.forward(x)`？

`nn.Module` 重写了 `__call__`，在调用 `self.forward(x)` 前后还会负责执行注册的 forward/backward hooks 等框架机制。直接调用 `model.forward(x)` 会绕过这些钩子，因此始终应该用 `model(x)`。

### 3. 训练循环核心三步：`zero_grad` / `backward` / `step`

| 调用 | 职责 | 遗漏或写错的后果 |
| --- | --- | --- |
| `optimizer.zero_grad()` | 清空优化器所管理参数的 `.grad`（也可写成 `zero_grad(set_to_none=True)` 减少一次清零写内存） | **梯度累加爆炸**：PyTorch 默认把每次 `backward()` 算出的梯度**累加**到 `.grad` 上，不清零会导致本轮混入之前所有轮次的梯度 |
| `loss.backward()` | 从标量 `loss` 沿本次前向动态建立的计算图反向传播，用链式法则把 $\frac{\partial J}{\partial w}$、$\frac{\partial J}{\partial b}$ 写入各参数的 `.grad` | 参数 `.grad` 为 `None` 或保持旧值，模型不会学习 |
| `optimizer.step()` | 按优化器策略（SGD 为 $\theta \leftarrow \theta - \alpha \cdot \theta.\text{grad}$）原地更新参数 | 梯度白算，参数始终停留在初始化值 |

> [!note] PyTorch 为什么要默认“累加梯度”而不是自动清零？
> 这不是设计失误，而是刻意为之：
> 1. **共享权重 / 多分支输出**：同一参数在计算图里被多条路径使用时，链式法则本身要求把各路径传回的梯度求和。
> 2. **梯度累积（Gradient Accumulation）**：显存装不下大 batch 时，可以连续跑几个小 batch 的 `loss.backward()` 累加梯度，再统一调一次 `optimizer.step()` 和 `optimizer.zero_grad()`，等效放大 batch size。

### 4. 日志取值用 `loss.item()`，推理用 `torch.no_grad()`

- **记录损失必须 `.item()`**：`loss` 是挂载了整张计算图的标量 Tensor。如果直接 `history.append(loss)`，Python 会一直持有整个历史计算图的引用，导致内存/显存随 epoch 线性暴涨；`loss.item()` 只取出纯 Python `float`，不会拖住计算图。
- **推理阶段加 `model.eval()` 与 `with torch.no_grad():`**：`torch.no_grad()` 禁用 Autograd，不构建计算图也不缓存前向激活值，更省显存且更快；`model.eval()` 用于关闭 Dropout、固定 BatchNorm 统计量（虽然 `nn.Linear` 本身无训练/推理行为差异，但尽早养成习惯可避免后续复杂模型踩坑）。

> [!note] 数据量变大之后怎么演进？
> 本例只有 3 条样本，直接把全量 `x_data` 喂进模型（即 Batch GD）。面对真实数据集时，只需替换第一步：用 `torch.utils.data.Dataset` 封装数据、用 `DataLoader(dataset, batch_size=..., shuffle=True)` 按 mini-batch 迭代（详见 [[PyTorch数据集加载与Mini-Batch]]），其余三步几乎保持不变。

## 相关链接

- [[深度学习首页]]
- [[深度学习基础概念]]：本文代码背后的代价函数、梯度下降与反向传播计算图原理
- [[uv管理PyTorch项目]]：使用 `uv` 准备 PyTorch 运行环境
- [[逻辑斯蒂回归]]：在线性模型后引入非线性映射与交叉熵损失，从回归跨入二分类
- [[PyTorch数据集加载与Mini-Batch]]：将全量张量输入升级为 `Dataset` / `DataLoader` 按 Mini-Batch 迭代
- [[多层线性网络与激活函数]]：将单层 `nn.Linear(1, 1)` 扩展为多维输入与多层感知机
- [[PyTorch处理多维输入和数据集加载]]：MNIST 多分类端到端训练实战概览
- [[d2l版教学脚手架]]：用 D2L 的 `DataModule` / `Module` / `Trainer` 改写本文线性回归示例，对照手写训练循环与教学脚手架的职责边界
