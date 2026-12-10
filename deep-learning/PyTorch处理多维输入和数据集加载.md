---
category: deep-learning
type: practice
topic: dataset-and-mlp
frameworks:
  - pytorch
status: seedling
tags:
  - deep-learning/pytorch
  - deep-learning/dataloader
  - deep-learning/mlp
  - deep-learning/mnist
  - deep-learning/softmax
---

# PyTorch 处理多维输入和数据集加载

前面的 [[PyTorch实现线性回归]] 与 [[逻辑斯蒂回归]] 只用几条单维样本演示了核心训练骨架。进入真实项目后，需要把**批量数据加载**、**多维特征建模**与**多分类目标函数**三块能力拼成一个完整闭环。本文以经典的 **MNIST 手写数字 10 分类**为主线作为**端到端实战概览**，聚焦如何把各组件串进同一套训练与评估循环；三个可独立复用的核心专题已分别沉淀为原子笔记：

- 数据加载、Mini-Batch、`shuffle` 与 `num_workers` 原理见 [[PyTorch数据集加载与Mini-Batch]]；
- 多维张量展平、多层 `nn.Linear` 维度流与隐藏层激活函数（Sigmoid vs ReLU）见 [[多层线性网络与激活函数]]；
- 多分类输出层 Softmax 概率映射、交叉熵梯度与 `nn.CrossEntropyLoss()` 数值稳定性见 [[Softmax与多分类交叉熵]]。

环境依赖（`torch` 与 `torchvision`）配置见 [[uv管理PyTorch项目]]，领域总入口见 [[深度学习首页]]。

## 一、MNIST 实战整体链路

MNIST 包含 $60{,}000$ 张训练图与 $10{,}000$ 张测试图，每张图是 `(1, 28, 28)` 的单通道灰度手写数字，对应 `0`~`9` 共 10 个互斥类别。整条端到端数据与训练流如下：

```mermaid
flowchart LR
    ds["MNIST Dataset (60,000 张 28x28 灰度图)"] --> dl["DataLoader (Mini-Batch / shuffle / num_workers)"]
    dl -->|"Batch (B, 1, 28, 28)"| mlp["MLP (Flatten + 多层 Linear + ReLU)"]
    mlp -->|"raw logits (B, 10)"| loss["nn.CrossEntropyLoss (内含 Softmax)"]
    loss -->|"backward & step"| mlp
```

| 流水线环节 | 解决的核心问题 | 对应原子笔记 |
| --- | --- | --- |
| 数据管道 | 把 6 万条样本按 Mini-Batch 异步喂给模型，打破顺序偏差 | [[PyTorch数据集加载与Mini-Batch]] |
| 多层模型 | 将 `(B, 1, 28, 28)` 展平为 `(B, 784)` 并通过非线性多层网络提取特征 | [[多层线性网络与激活函数]] |
| 多分类损失与推理 | 用 Softmax 建模 10 类互斥概率分布，训练期用 `nn.CrossEntropyLoss()` 稳定优化 | [[Softmax与多分类交叉熵]] |

## 二、完整可运行的 MNIST 训练与评估脚本

下面把上述三个环节组合成一份完整的端到端训练脚本（延续 [[PyTorch实现线性回归]] 的四步法骨架，并升级为支持 Mini-Batch、多进程数据加载与 GPU 加速的工程写法）：

```python
import torch
import torch.nn as nn
from torch.utils.data import DataLoader
from torchvision import datasets, transforms


# 1. 定义多层线性分类模型（维度流与激活函数原理见《多层线性网络与激活函数》）
class MNISTClassifier(nn.Module):
    def __init__(self, use_sigmoid: bool = False) -> None:
        super().__init__()
        act: type[nn.Module] = nn.Sigmoid if use_sigmoid else nn.ReLU
        self.net = nn.Sequential(
            nn.Flatten(),         # (B, 1, 28, 28) -> (B, 784)
            nn.Linear(784, 256),  # (B, 784) -> (B, 256)
            act(),
            nn.Linear(256, 128),  # (B, 256) -> (B, 128)
            act(),
            nn.Linear(128, 10),   # (B, 128) -> (B, 10) raw logits（不手动套 Softmax）
        )

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        return self.net(x)


def train_one_epoch(
    model: nn.Module,
    loader: DataLoader,
    criterion: nn.Module,
    optimizer: torch.optim.Optimizer,
    device: torch.device,
) -> float:
    model.train()
    running_loss = 0.0
    total_samples = 0

    for images, labels in loader:
        images = images.to(device, non_blocking=True)
        labels = labels.to(device, non_blocking=True)

        # (1) 前向得到 raw logits -> (2) 经内置 LogSoftmax + NLLLoss 计算交叉熵
        logits = model(images)
        loss = criterion(logits, labels)

        # (3) 清零梯度 -> (4) 反向传播 -> (5) 更新参数
        optimizer.zero_grad(set_to_none=True)
        loss.backward()
        optimizer.step()

        batch_size = images.size(0)
        running_loss += loss.item() * batch_size
        total_samples += batch_size

    return running_loss / total_samples


@torch.no_grad()
def evaluate(
    model: nn.Module,
    loader: DataLoader,
    criterion: nn.Module,
    device: torch.device,
) -> tuple[float, float]:
    model.eval()
    running_loss = 0.0
    correct = 0
    total_samples = 0

    for images, labels in loader:
        images = images.to(device, non_blocking=True)
        labels = labels.to(device, non_blocking=True)

        logits = model(images)
        loss = criterion(logits, labels)

        batch_size = images.size(0)
        running_loss += loss.item() * batch_size
        # Softmax 单调保序，判类别直接对 logits 取 argmax；若需置信度概率再调 torch.softmax(logits, dim=1)
        preds = logits.argmax(dim=1)
        correct += (preds == labels).sum().item()
        total_samples += batch_size

    return running_loss / total_samples, correct / total_samples


def main() -> None:
    torch.manual_seed(42)
    device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
    use_cuda = device.type == "cuda"

    # 2. 数据集与 DataLoader（参数细节见《PyTorch数据集加载与Mini-Batch》）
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
        pin_memory=use_cuda,
    )
    test_loader = DataLoader(
        test_dataset,
        batch_size=256,
        shuffle=False,
        num_workers=2,
        pin_memory=use_cuda,
    )

    # 3. 模型、多分类交叉熵损失与优化器
    model = MNISTClassifier(use_sigmoid=False).to(device)
    criterion = nn.CrossEntropyLoss()
    # 实践中也常直接替换为 torch.optim.Adam(model.parameters(), lr=1e-3)
    optimizer = torch.optim.SGD(model.parameters(), lr=0.01, momentum=0.9)

    # 4. 训练与测试主循环
    epochs = 5
    for epoch in range(1, epochs + 1):
        train_loss = train_one_epoch(model, train_loader, criterion, optimizer, device)
        test_loss, test_acc = evaluate(model, test_loader, criterion, device)
        print(
            f"epoch={epoch:2d} | "
            f"train_loss={train_loss:.4f} | "
            f"test_loss={test_loss:.4f} | "
            f"test_acc={test_acc * 100:.2f}%"
        )

    # 5. 推理示例：对单条测试样本输出 Softmax 概率分布与预测数字
    model.eval()
    with torch.no_grad():
        sample_img, true_label = test_dataset[0]
        logits = model(sample_img.unsqueeze(0).to(device))
        probs = torch.softmax(logits, dim=1).squeeze(0)
        pred_label = int(probs.argmax().item())
        print(
            f"sample[0] | true={true_label} | pred={pred_label} | "
            f"confidence={probs[pred_label].item():.4f}"
        )


if __name__ == "__main__":
    main()
```

## 三、相比单维玩具示例，训练循环的 4 处升级

1. **双层循环按 Mini-Batch 更新**：外层遍历 `epoch`，内层遍历 `train_loader` 消费每个批次；`zero_grad` → `backward` → `step` 移至内层循环，每个 Mini-Batch 更新一次权重。
2. **模型与数据统一迁移设备**：`model.to(device)` 与批数据 `images.to(device)`、`labels.to(device)` 必须落在同一设备上，配合 `pin_memory=True` 与 `non_blocking=True` 降低拷贝开销。
3. **显式区分训练态与评估态**：训练前调 `model.train()`，每个 epoch 结束后切到 `model.eval()` + `@torch.no_grad()` 在独立测试集上衡量泛化准确率，避免只盯着训练损失误判过拟合。
4. **按样本数加权的 epoch 损失**：`nn.CrossEntropyLoss` 默认返回当前 batch 的平均损失，乘以 `images.size(0)` 还原为该批总损失后再除以 `total_samples`，即使最后一个不满 `64` 条的尾批也不会拉偏均值。

> [!tip] 动手对照实验：ReLU vs Sigmoid
> 将脚本里的 `MNISTClassifier(use_sigmoid=False)` 改为 `use_sigmoid=True` 跑同样 5 个 epoch，可以直观观察 Sigmoid 在多层隐藏层下收敛明显更慢的现象；背后原理见 [[多层线性网络与激活函数]]。

## 四、端到端串联排障速查

- **Windows / macOS 启动即报 `RuntimeError`**：启用 `num_workers > 0` 时未将入口包进 `if __name__ == "__main__":`，详见 [[PyTorch数据集加载与Mini-Batch]]。
- **第一层 `nn.Linear` 报形状不匹配**：误把 batch 维一并展平或漏加 `nn.Flatten()`，详见 [[多层线性网络与激活函数]]。
- **训练极慢、准确率卡死或损失报错**：模型末尾误加了 `nn.ReLU` 或多套了一层 `nn.Softmax`，或传给 `nn.CrossEntropyLoss()` 的 `labels` 不是 `(B,)` 的 `torch.int64` 类别索引，详见 [[多层线性网络与激活函数#3. 为什么模型 forward 最后一步通常不做激活？]] 与 [[Softmax与多分类交叉熵]]。

## 相关链接

- [[深度学习首页]]
- [[PyTorch数据集加载与Mini-Batch]]：Mini-Batch 换算、`Dataset`/`DataLoader` 职责与参数详解
- [[多层线性网络与激活函数]]：多维输入展平、多层 MLP 维度流、Sigmoid vs ReLU 与全连接图像局限
- [[Softmax与多分类交叉熵]]：Softmax 性质、交叉熵梯度与 `nn.CrossEntropyLoss()` 工程约定
- [[CNN概念介绍]]：把本文中的全连接 `MNISTClassifier` 升级为卷积神经网络（`SimpleMNISTCNN`）
- [[uv管理PyTorch项目]]：使用 `uv` 准备 `torch` 与 `torchvision` 运行环境
- [[PyTorch实现线性回归]]：PyTorch 训练四步法与 `zero_grad` / `backward` / `step` 基础
- [[逻辑斯蒂回归]]：二分类 Sigmoid + BCE 损失（与多分类 Softmax + Cross-Entropy 形成对照）
- [[d2l版教学脚手架]]：对照本文手写训练/评估循环与按批加权损失，理解 `d2l.Trainer` 与 `Averager` 的抽象封装
