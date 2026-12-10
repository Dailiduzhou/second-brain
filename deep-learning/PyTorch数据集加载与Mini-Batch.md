---
category: deep-learning
type: guide
topic: dataloader
frameworks:
  - pytorch
status: seedling
tags:
  - deep-learning/pytorch
  - deep-learning/dataloader
  - deep-learning/mini-batch
---

# PyTorch 数据集加载与 Mini-Batch

当训练数据从几条手工张量扩大到数万条真实样本（例如 MNIST）时，不能再像 [[PyTorch实现线性回归]] 那样把全量数据一次性喂进模型。PyTorch 通过 **`Dataset` + `DataLoader`** 把“单样本读取”与“Mini-Batch 调度、随机打乱、多进程预取”解耦，构成了几乎所有训练脚本的统一数据入口。本文是 [[PyTorch处理多维输入和数据集加载]] 的数据加载专题；前置概念见 [[深度学习基础概念#Batch、SGD 与 Epoch]]，领域总入口见 [[深度学习首页]]。

## 一、Mini-Batch 是什么？为什么真实训练离不开它？

**Mini-Batch** 是把完整训练集按固定批大小 $B$（`batch_size`）切分成若干小批次，每次参数更新只取 1 个批次计算平均损失与梯度：

- **显存可控**：真实数据集动辄数万到数百万样本，全量前向传播（Batch GD）会把中间激活值瞬间撑爆显存；按 Mini-Batch 读取可将显存占用稳定在 `batch_size` 对应的可控量级。
- **兼顾硬件并行与收敛质量**：纯 SGD（$B = 1$）无法利用 GPU 矩阵并行且梯度抖动剧烈；Mini-Batch 把 $B$ 条样本拼成矩阵一起做并行矩阵乘法（GEMM），既吃满硬件算力，又保留适度随机噪声帮助跳出平坦区与鞍点。

以 MNIST 训练集 $N = 60{,}000$、设置 `batch_size = 64` 为例，Batch Size、Iteration 与 Epoch 的定量关系如下：

| 概念 | 含义 | MNIST（$N=60{,}000, B=64$）下的具体数值 |
| --- | --- | --- |
| **Batch Size（批大小）** | 单次前向 + 反向传播使用的样本数 $B$ | `64`（通常取 2 的幂次，利于 GPU 内存对齐） |
| **Iteration / Step（迭代步）** | 用 1 个 Mini-Batch 完成一次参数更新 | 每消费 1 个 batch 触发 1 次 `optimizer.step()` |
| **Epoch（轮次）** | 完整遍历一遍训练集 | $\lceil 60{,}000 / 64 \rceil = 938$ 个 step（前 937 批各 64 条，最后 1 批 32 条；若设 `drop_last=True` 则丢弃末尾残余批，共 937 步） |

## 二、`Dataset` 与 `DataLoader` 的职责拆分

PyTorch 将数据管道拆成两层正交抽象：

1. **`torch.utils.data.Dataset`（管单条样本）**：知道数据总共有多少条（`__len__`），以及如何按索引读取并预处理第 `i` 条样本（`__getitem__`）。
2. **`torch.utils.data.DataLoader`（管批量调度）**：包在 `Dataset` 外层，自动负责把单条样本堆叠成 Mini-Batch、在每个 epoch 打乱顺序（`shuffle`），并通过后台多进程异步加载（`num_workers`）。

### 1. 使用内置数据集 `torchvision.datasets.MNIST`

`torchvision.datasets` 已内置 MNIST 的下载与解析（依赖安装见 [[uv管理PyTorch项目]]），配合 `transforms.Compose` 在读取单条样本时即时完成格式转换与标准化：

```python
from torch.utils.data import DataLoader
from torchvision import datasets, transforms

# 预处理流水线：PIL 图像 -> [0, 1] 张量 -> 按 MNIST 训练集统计量标准化
transform = transforms.Compose([
    transforms.ToTensor(),
    transforms.Normalize((0.1307,), (0.3081,)),
])

train_dataset = datasets.MNIST(
    root="./data", train=True, download=True, transform=transform
)
test_dataset = datasets.MNIST(
    root="./data", train=False, download=True, transform=transform
)

train_loader = DataLoader(
    train_dataset,
    batch_size=64,
    shuffle=True,
    num_workers=2,
    pin_memory=True,  # 使用 CUDA 时开启，纯 CPU 机器设为 False
)
test_loader = DataLoader(
    test_dataset,
    batch_size=256,
    shuffle=False,
    num_workers=2,
    pin_memory=True,
)
```

两个预处理步骤各自承担的职责：

- **`transforms.ToTensor()`**：将原始 `PIL.Image`（像素值 `0~255`，形状 `(28, 28)`）转为 `float32` 张量，像素线性缩放到 `[0.0, 1.0]`，同时转为 `(C, H, W)` 通道优先布局，即 `(1, 28, 28)`。
- **`transforms.Normalize((0.1307,), (0.3081,))`**：执行 $x' = (x - \mu) / \sigma$（`0.1307` 与 `0.3081` 是 MNIST 训练集全局均值与标准差），让输入特征大致保持零均值、单位方差，加快梯度下降收敛。

### 2. 自定义 `Dataset` 最小骨架

脱离内置数据集（例如加载本地 CSV、表格特征或自定义图片目录）时，只需继承 `Dataset` 并实现 `__len__` 和 `__getitem__`，即可直接交给同一个 `DataLoader` 使用：

```python
import torch
from torch.utils.data import Dataset


class CustomTabularDataset(Dataset):
    def __init__(self, features: torch.Tensor, labels: torch.Tensor) -> None:
        self.features = features
        self.labels = labels

    def __len__(self) -> int:
        return len(self.labels)

    def __getitem__(self, idx: int) -> tuple[torch.Tensor, torch.Tensor]:
        return self.features[idx], self.labels[idx]
```

## 三、`DataLoader` 核心参数详解

| 参数 | 作用 | 推荐设置与原因 |
| --- | --- | --- |
| `batch_size` | 每次迭代打包返回的样本数量 $B$ | 训练常用 `32 / 64 / 128`；测试阶段不缓存梯度，可适当调大（如 `256`）加快评估 |
| `shuffle` | 是否在每个 epoch 开始前随机打乱样本索引 | **训练集 `True`**：打破原始数据排列（如按类别排序）造成的梯度偏差，并让每个 epoch 组出不同的 Mini-Batch；**测试集 `False`**：评估不更新参数，关闭打乱便于复现与对齐原样本排查错误 |
| `num_workers` | 负责异步读取与预处理数据的后台子进程数量 | `0`（默认）在主进程同步加载，GPU 算完一批必须等 CPU 准备下一批；设为 `2`~`4` 可让子进程提前把下一批送进队列，隐藏 CPU I/O 与预处理耗时 |
| `pin_memory` | 是否将张量放入主机锁页内存（Pinned Memory） | 使用 NVIDIA GPU 时设为 `True` 可加速 CPU → GPU 拷贝；纯 CPU 环境设为 `False` |
| `drop_last` | 总样本数不能被 `batch_size` 整除时，是否丢弃末尾残余批 | 默认 `False` 保留全部样本；若模型含 `BatchNorm` 且尾部批可能仅剩 1 条样本，训练时应设为 `True` |

> [!warning] `num_workers > 0` 在 Windows / macOS 上的多进程避坑
> Windows 和 macOS 上 Python 默认以 `spawn` 方式启动子进程，每个 worker 都会重新导入主脚本并执行顶层代码。如果迭代 `DataLoader` 的训练逻辑未放进 `if __name__ == "__main__":` 保护块内，会触发子进程递归拉起并抛出 `RuntimeError`。此外，`num_workers` 并非越大越好——进程过多会显著增加内存与调度开销，小图数据集通常设为 `2`~`4`（排障时可先改为 `0`）即可。

## 相关链接

- [[深度学习首页]]
- [[PyTorch处理多维输入和数据集加载]]：把本文的 `DataLoader` 接入 MNIST 多分类完整训练循环
- [[PyTorch变长序列与NameClassifier实战]]：自定义 `Dataset` 与 `collate_fn`（`padding` / `pack_padded_sequence`）处理变长文本序列实战
- [[深度学习基础概念#Batch、SGD 与 Epoch]]：Batch GD、SGD、Mini-Batch 与 Epoch 的概念对比
- [[PyTorch实现线性回归]]：从单维全量张量输入演进到 `Dataset` / `DataLoader` 批量迭代
- [[uv管理PyTorch项目]]：声明式安装 `torch` 与 `torchvision` 环境
- [[d2l版教学脚手架]]：D2L 如何用 `DataModule` 与 `get_tensorloader` 封装 `TensorDataset` 与 `DataLoader`
