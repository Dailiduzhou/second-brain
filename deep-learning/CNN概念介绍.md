---
category: deep-learning
type: guide
topic: cnn
frameworks:
  - pytorch
status: seedling
tags:
  - deep-learning/pytorch
  - deep-learning/cnn
  - deep-learning/computer-vision
---

# CNN 概念介绍

在处理图像等网格型多维数据时，全连接网络（MLP）必须先把所有通道和像素拉平为一维向量，再让每个神经元与全部像素建立连接，不仅参数量与计算量迅速膨胀，还会破坏图像的二维空间结构。**CNN（Convolutional Neural Network，卷积神经网络）** 通过在图像上滑动共享权重的小型卷积核提取局部特征，在大幅削减参数规模的同时保留原始空间关系。本文承接 [[多层线性网络与激活函数]] 的全连接图像瓶颈，梳理 CNN 的核心原理、运算细节与 PyTorch 工程用法；领域总入口见 [[深度学习首页]]。

## 一、为什么图像任务不直接用全连接层？

以 [[PyTorch处理多维输入和数据集加载]] 中的 **MNIST** 手写数字任务为例，即便单张图只是极小的 $1 \times 28 \times 28$ 单通道灰度图，展平后也有 $784$ 维输入：

- **MNIST 全连接首层参数量**：一个 `nn.Linear(784, 256)` 就需要 $784 \times 256 + 256 = 200{,}960$ 个参数；
- **换到常见 RGB 彩色图**：面对 $3 \times 224 \times 224 = 150{,}528$ 个像素值，仅第一层 `nn.Linear(150528, 256)` 就会产生 $150{,}528 \times 256 + 256 = 38{,}535{,}424$（约 3,854 万）个参数，显存与计算开销都不可接受，且极易过拟合；
- **丢弃空间拓扑结构**：`nn.Flatten()` 把二维矩阵拉成一维向量后，上下相邻像素在向量里相隔一整行（如第 0 行第 0 列与第 1 行第 0 列在 MNIST 中相隔 28 格），全连接层无法利用“相邻像素强相关”的先验，也缺乏平移鲁棒性（同一个数字向右移 2 像素就会落到完全不同的特征位置）。

相比之下，CNN 用很小的**卷积核（Kernel / Filter）** 在图像二维网格上滑动计算，既显著降低参数和计算规模，又把像素间的相对位置原样保留到后续特征图中。

## 二、CNN 核心原理

CNN 之所以能同时做到“**大幅减参**”和“**保留原始空间信息**”，靠的是两项核心结构先验（归纳偏置）：

### 1. 局部感受野（Local Receptive Field）——为什么能保留原始空间信息？

图像的底层模式（边缘、拐角、笔画纹理）天然具有**局部性**：判断某处是不是一条竖线，只需观察该像素周围 $3 \times 3$ 或 $5 \times 5$ 的邻域，不必连接整张图。

- 卷积层直接在原始二维网格上对局部窗口（Image Patch）计算响应，输出的特征图（Feature Map）**依然保持二维网格布局**，像素之间的上下左右相对位置没有被拍扁破坏；
- 堆叠多层卷积后，后一层特征图上的 1 个点聚合了前一层一片区域的信息，等价于在原图上覆盖越来越大的范围（**感受野逐层扩大**），从而自然形成“浅层提边缘笔画 → 中层拼局部部件 → 深层识整体类别”的层次化特征表示。

### 2. 参数共享（Weight Sharing）——一幅图 / 同一通道共用同一个卷积核

一个 $3 \times 3$ 卷积核只有 $3 \times 3 = 9$ 个权重（加 1 个偏置共 10 个参数），却在整张图像的所有空间位置上**复用同一套权重**滑动扫描：

- **物理直觉**：用来检测“横边”或“斜笔画”的滤波器，无论出现在图像左上角还是右下角都应该相同，无需为每个像素坐标各自学习一套独立权重；
- **参数量与图像分辨率脱钩**：无论是 $28 \times 28$ 的 MNIST 还是 $224 \times 224$ 的高清图，一个 $3 \times 3$ 卷积核都只需要 $9$ 个权重。例如对 MNIST 用 16 个 $3 \times 3$ 卷积核，首层只需 $16 \times (1 \times 3 \times 3 + 1) = 160$ 个参数，比 `nn.Linear(784, 256)` 的 20 万参数少了三个数量级；
- **平移等变性（Translation Equivariance）**：当图像中的数字向右平移几格，卷积特征图上对应的强响应也会同步向右平移，再配合后续池化即可获得一定程度的局部平移不变性。

单个卷积核只能捕获一种局部模式（如竖直边缘），因此工程上每一层会并行配置 $C_{\text{out}}$ 个**各自独立学习**的卷积核，分别扫描输入并输出 $C_{\text{out}}$ 张特征图（即输出通道数）。

## 三、运算细节与工程参数

### 1. Image Patch 与 Kernel 的运算

![CNN图解](./assets/cnn.webp)

以上图为例，左侧是一张 $6 \times 6$ 的单通道输入图像，绿色方框圈出的左上角 $3 \times 3$ 窗口即当前的 **Image Patch（局部感受野）**，与 $3 \times 3$ 的 **Kernel（卷积核 / 滤波器）**做**逐元素相乘再求和**（此处略去偏置项或设 $b = 0$）：

$$
\begin{aligned}
\text{Output}[0, 0]
&= (1 \times 1 + 0 \times 2 + 1 \times 3) \\
&\quad + (0 \times 4 + 1 \times 5 + 1 \times 6) \\
&\quad + (1 \times 7 + 0 \times 8 + 1 \times 9) \\
&= 4 + 11 + 16 = 31
\end{aligned}
$$

算完左上角后，卷积核向右滑动 1 格对下一个 $3 \times 3$ 窗口重复相同运算，扫完该行再向下换行滑动，最终 $6 \times 6$ 输入经 $3 \times 3$ 卷积核得到右侧 $4 \times 4$ 的输出特征图。

> [!note] 数学卷积 vs 深度学习里的“卷积”
> 信号处理中的严格卷积会先把卷积核旋转 $180^\circ$ 再滑窗乘加；深度学习框架（包括 PyTorch `nn.Conv2d`）实现的直接逐元素乘加严格来说叫**互相关（Cross-Correlation）**。由于卷积核权重本身是通过梯度下降学出来的，是否翻转不影响网络表达能力，工程上统一称作卷积。

### 2. Stride（步长）

**Stride（$S$）** 控制卷积核每次在水平与垂直方向上滑动的像素格数，默认 `stride=1`：

- `stride=1`：逐像素密集扫描，保留最细粒度的空间信息；
- `stride=2`（或更大）：隔格采样，**主动缩小输出特征图的高宽**（下采样），同步降低后续层的计算量与显存占用。在现代 CNN（如 ResNet）中，常直接用 `stride=2` 的卷积层替代部分池化层实现可学习的下采样。

### 3. Padding（填充）

不做填充（`padding=0`）时，每经过一次 $3 \times 3$ 卷积，高宽都会各缩小 2 像素（如上图 $6 \times 6 \to 4 \times 4$），带来两个问题：

1. 网络稍深，特征图很快缩得太小；
2. 图像**边缘与角落像素**被卷积核覆盖的次数远少于中心像素，导致边缘信息丢失。

**Padding（$P$）** 在输入特征图四周补 $P$ 圈常数值（最常见为补 `0`，即 **Zero Padding**）。工程中最常用的搭配是对奇数核（如 $K = 3$）设 `stride=1` 且 `padding=(K - 1) // 2`（即 $3 \times 3$ 配 `padding=1`），称为 **Same Padding**，能让输出高宽与输入保持完全一致，便于堆叠深层网络。

#### 输出特征图尺寸通用公式

给定输入高/宽 $H_{\text{in}}$（$W_{\text{in}}$ 同理）、卷积核尺寸 $K$、填充 $P$、步长 $S$（默认 `dilation=1`）：

$$
H_{\text{out}} = \left\lfloor \frac{H_{\text{in}} + 2P - K}{S} \right\rfloor + 1
$$

- 验算上图示例：$H_{\text{in}} = 6, K = 3, P = 0, S = 1 \implies H_{\text{out}} = \lfloor(6 + 0 - 3)/1\rfloor + 1 = 4$；
- 验算 MNIST Same Padding：$H_{\text{in}} = 28, K = 3, P = 1, S = 1 \implies H_{\text{out}} = (28 + 2 - 3)/1 + 1 = 28$。

### 4. Pooling（池化技术）：Max Pooling 与 Average Pooling

**池化（Pooling）** 在局部窗口（常见为 $2 \times 2$，默认 `stride = kernel_size` 使窗口互不重叠）内对特征图做统计聚合，用于**空间下采样**（把高宽减半、减少后续计算量）并增强**局部平移不变性**（特征在 $2 \times 2$ 窗口内轻微位移时池化输出不变）。

池化层有两个关键特点：**没有任何可学习参数**，且**按通道独立计算**（输入多少通道，输出还是多少通道）。

| 池化类型 | PyTorch API | 运算方式 | 特征倾向与典型用法 |
| --- | --- | --- | --- |
| **Max Pooling（最大池化）** | `nn.MaxPool2d(2)` | 取窗口内最大值 | 突出局部最显著的激活响应（强边缘、纹理峰值），抗背景噪声更强；最常放在中间卷积块之后做下采样 |
| **Average Pooling（平均池化）** | `nn.AvgPool2d(2)` / `nn.AdaptiveAvgPool2d((1, 1))` | 取窗口内算术平均值 | 平滑保留区域整体统计信息；现代网络常在最后一个卷积块后用**全局平均池化（GAP）**把每张特征图压成 1 个标量，直接替代庞大的全连接层 |

### 5. 多通道图像处理（$C_{\text{in}} \to C_{\text{out}}$）

真实图像通常是 RGB 三通道 `(3, H, W)`，卷积网络的中间特征图更是动辄几十到上百通道。多通道卷积遵循两条非常规则的机制：

1. **生成 1 张输出特征图**：当输入有 $C_{\text{in}}$ 个通道时，**单个卷积核的深度必须严格等于 $C_{\text{in}}$**，形状为 `(C_in, K, K)`（可理解为 $C_{\text{in}}$ 张 $K \times K$ 二维小核叠在一起）。计算时各通道分别与对应小核滑窗乘加，再把 **$C_{\text{in}}$ 个通道的结果逐像素求和**并加上 1 个标量偏置 $b$，合并输出 **1 张**二维特征图。
2. **生成 $C_{\text{out}}$ 张输出特征图**：准备 $C_{\text{out}}$ 组上述三维卷积核，各自独立扫描输入并把结果按通道维堆叠，即得到 $C_{\text{out}}$ 个输出通道。

因此 PyTorch 中 `nn.Conv2d(in_channels, out_channels, kernel_size)` 的权重形状与参数量为：

- **权重张量形状**：$(C_{\text{out}}, C_{\text{in}}, K_h, K_w)$
- **总参数量（含偏置）**：$C_{\text{out}} \times (C_{\text{in}} \times K_h \times K_w + 1)$
- **输入 → 输出四维张量（NCHW）**：
  $$(B, C_{\text{in}}, H_{\text{in}}, W_{\text{in}}) \xrightarrow{\text{Conv2d}(C_{\text{in}}, C_{\text{out}}, K, S, P)} (B, C_{\text{out}}, H_{\text{out}}, W_{\text{out}})$$

举个具体例子：将一批 RGB 图像 `(B, 3, 224, 224)` 送入 `nn.Conv2d(3, 16, kernel_size=3, padding=1)`，权重形状为 `(16, 3, 3, 3)`，总参数量仅 $16 \times (3 \times 3 \times 3 + 1) = 448$ 个（对比前文全连接首层的 3,854 万个参数），输出特征图形状为 `(B, 16, 224, 224)`。

## 四、PyTorch 工程示例：用极简 CNN 处理 MNIST

经典的 CNN 分类网络通常分为两段：前半段用 **Conv + ReLU + Pool** 提取保留空间结构的高层特征图，后半段展平送入 **Linear 分类头**输出类别 logits：

```mermaid
flowchart LR
    in["输入 Batch (B, 1, 28, 28)"] --> c1["Conv2d(1, 16, 3, p=1) + ReLU + MaxPool(2)"]
    c1 -->|"(B, 16, 14, 14)"| c2["Conv2d(16, 32, 3, p=1) + ReLU + MaxPool(2)"]
    c2 -->|"(B, 32, 7, 7)"| flat["nn.Flatten()"]
    flat -->|"(B, 1568)"| fc["Linear(1568, 128) + ReLU + Linear(128, 10)"]
    fc --> out["raw logits (B, 10)"]
```

```python
import torch
import torch.nn as nn


class SimpleMNISTCNN(nn.Module):
    def __init__(self) -> None:
        super().__init__()
        self.features = nn.Sequential(
            # (B, 1, 28, 28) -> (B, 16, 28, 28) -> (B, 16, 14, 14)
            nn.Conv2d(in_channels=1, out_channels=16, kernel_size=3, stride=1, padding=1),
            nn.ReLU(),
            nn.MaxPool2d(kernel_size=2, stride=2),
            # (B, 16, 14, 14) -> (B, 32, 14, 14) -> (B, 32, 7, 7)
            nn.Conv2d(in_channels=16, out_channels=32, kernel_size=3, stride=1, padding=1),
            nn.ReLU(),
            nn.MaxPool2d(kernel_size=2, stride=2),
        )
        self.classifier = nn.Sequential(
            nn.Flatten(),              # (B, 32, 7, 7) -> (B, 1568)
            nn.Linear(32 * 7 * 7, 128),
            nn.ReLU(),
            nn.Linear(128, 10),        # 末层直接输出 raw logits，不做激活
        )

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        x = self.features(x)
        return self.classifier(x)
```

- **无缝接入现有训练管线**：把 [[PyTorch处理多维输入和数据集加载]] 中的 `MNISTClassifier` 替换为 `SimpleMNISTCNN`，其余 `DataLoader`、`nn.CrossEntropyLoss()`、优化器与训练/评估循环完全无需修改。
- **末层输出约定**：最后一层 `nn.Linear(128, 10)` 直接输出未经过 `ReLU` 或 `Softmax` 的 raw `logits`，原因详见 [[多层线性网络与激活函数#3. 为什么模型 forward 最后一步通常不做激活？]] 与 [[Softmax与多分类交叉熵]]。

## 相关链接

- [[深度学习首页]]
- [[多层线性网络与激活函数]]：全连接层处理图像的局限，以及为什么模型 `forward` 最后一步通常不做激活
- [[PyTorch处理多维输入和数据集加载]]：MNIST 端到端训练与评估脚手架（可直接换用本文 `SimpleMNISTCNN`）
- [[PyTorch数据集加载与Mini-Batch]]：图像批数据的 `Dataset` 与 `DataLoader` 加载机制
- [[Softmax与多分类交叉熵]]：CNN 分类头输出 raw `logits` 配合 `nn.CrossEntropyLoss()` 的训练与推理写法
- [[RNN概念与实战]]：从处理二维网格图像的 CNN 转向处理一维序列数据的 RNN（空间参数共享 vs 时间轴参数共享）
