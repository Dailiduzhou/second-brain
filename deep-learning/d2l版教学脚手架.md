---
category: deep-learning
type: guide
topic: d2l-scaffold
frameworks:
  - pytorch
  - d2l
status: seedling
tags:
  - deep-learning/pytorch
  - deep-learning/d2l
  - deep-learning/training-loop
---

# d2l 版教学脚手架

*Dive into Deep Learning*（D2L，《动手学深度学习》）在面向对象设计章节（`oo-design.md`）中，把「数据 / 模型 / 训练循环」三件事拆成 `DataModule`、`Module` 与 `Trainer` 三个基类，避免后面每一章（MLP、CNN、RNN、Transformer）都把 data loader、epoch 循环、指标平均和实时画图重写一遍，把新思想埋在样板代码里。本文梳理这套 PyTorch 版教学脚手架的核心抽象、三个类的契约以及与手写 PyTorch 训练循环的对照；手写基础骨架见 [[PyTorch实现线性回归]]，领域总入口见 [[深度学习首页]]。

## 一、核心抽象与手写 PyTorch 的对照

整套脚手架通过三个核心基类配合若干轻量辅助组件，把散落在训练脚本里的重复样板收拢到统一入口：

```mermaid
flowchart LR
    dm["DataModule (train / val dataloader)"] --> tr["Trainer (fit / fit_epoch / validate)"]
    mod["Module (forward / loss / optimizer)"] --> tr
    tr -->|"as_metrics + Averager"| hist["ProgressBoard & trainer.history"]
```

| 抽象 | 位置 | 替你做了什么 | 原始手写写法里对应的东西 |
| --- | --- | --- | --- |
| `HyperParameters` + `save_hyperparameters()` | `d2l/torch.py` | 用 `inspect` 抓 `__init__` 的参数并自动绑成属性，省掉 `self.lr = lr` 这类样板 | 手写 `self.linear = ...`、`lr` 到处传 |
| `Module`（`nn.Module` + `HyperParameters`） | `d2l/torch.py` 中 `class Module` | 约定 `forward`（默认转发 `self.net`）/ `loss` / `training_step` / `validation_step` / `configure_optimizers`；模型只**返回**数值，不打印、不画图 | `LinearModel.forward` + 外部 `criterion` + 外部 `optimizer` |
| `as_metrics` | 同上 | 把「标量 loss」或「指标字典」统一成字典，`Trainer` 才能记录任意命名指标 | 无 |
| `DataModule` + `get_tensorloader` | 同上 | 封装下载 / 预处理 / 切分，暴露 `train_dataloader()` 与 `val_dataloader()`；返回**可重复迭代**的 loader（每个 epoch 重新洗牌、`len()` 为 $O(1)$） | 玩具线性回归中直接使用整块 `x_data` / `y_data` 张量（全批量、无切分）；真实数据集场景对应 [[PyTorch数据集加载与Mini-Batch]] 中的 `Dataset` / `DataLoader` |
| `Trainer` | 同上 | `fit(model, data)` 接管外层 epoch 循环与每个 minibatch 的四步（前向 → loss → 反向 → 更新），内含 `zero_grad`、`model.train()/eval()`、`torch.no_grad()`、`.detach()`，以及梯度裁剪与学习率调度钩子 | 手写 `for epoch ...: zero_grad / backward / step` |
| `Averager` | 同上 | 按 batch 大小加权求 epoch 均值，避免最后一个不满的 batch 被等权放大 | 玩具线性回归只打印当前批 loss；完整脚本需手动按批大小加权累计（见 [[PyTorch处理多维输入和数据集加载#三、相比单维玩具示例，训练循环的 4 处升级]]） |
| `ProgressBoard` + `history` | `d2l/torch.py` | 训练过程中实时重绘 loss 曲线；所有曲线存进 `trainer.history['train_loss']` / `['val_loss']` | `if epoch % 200 == 0: print(...)` |
| 跨框架别名 | `d2l/torch.py` | `d2l.randn` / `matmul` / `reshape` / `numpy` / `reduce_sum` 等只是 `torch.*` 的别名；`Module` / `DataModule` / `Trainer` 在四个框架各有一份实现，同一段代码可跑 PyTorch / TensorFlow / JAX / MXNet | 绑定死 PyTorch |

另有若干教学便利工具：`d2l.synthetic_data`、`d2l.SyntheticRegressionData`、`d2l.set_figsize`、`d2l.use_svg_display`、`DATA_HUB` 下载助手等。

## 二、用最小线性回归对照：脚手架简化了什么

下面用最简单的 $y = 2x$ 线性回归演示脚手架替你省掉了哪些训练循环样板；手写原生 PyTorch 对照版见 [[PyTorch实现线性回归#二、完整最小可运行示例]]：

```python
import torch
from torch import nn
from d2l import torch as d2l

torch.manual_seed(42)


# 1. 数据：DataModule 负责“切分 + 每轮可重新洗牌的 loader”
class TinyData(d2l.DataModule):
    def __init__(self, batch_size=1):
        super().__init__()
        self.save_hyperparameters()          # 自动得到 self.batch_size
        self.X = torch.tensor([[1.0], [2.0], [3.0]])
        self.y = torch.tensor([[2.0], [4.0], [6.0]])

    def get_dataloader(self, train):
        return self.get_tensorloader((self.X, self.y), train)


# 2. 模型：Module 约定 forward / loss / configure_optimizers
class LinearModel(d2l.Module):
    def __init__(self, lr):
        super().__init__()
        self.save_hyperparameters()          # 自动得到 self.lr
        self.net = nn.Linear(1, 1)           # forward 不用写：基类转发 self.net(X)

    def loss(self, y_hat, y):
        return nn.MSELoss()(y_hat, y)

    def configure_optimizers(self):
        return torch.optim.SGD(self.parameters(), self.lr)


# 3. 训练：整个循环交给 Trainer
data = TinyData(batch_size=1)
model = LinearModel(lr=0.01)
trainer = d2l.Trainer(max_epochs=1000)
trainer.board.display = False                # 纯脚本里别弹图；notebook 里去掉这行
trainer.fit(model, data)

print(f"train loss: {trainer.history['train_loss'][-1]:.6f}")
print(f"val   loss: {trainer.history['val_loss'][-1]:.6f}")

w, b = model.net.weight.item(), model.net.bias.item()
print(f"learned: w={w:.4f}, b={b:.4f}")

# 4. 推理：d2l 不管，仍要自己切 eval + no_grad
model.eval()
with torch.no_grad():
    print(f"pred(x=4.0) = {model(torch.tensor([[4.0]])).item():.4f}")
```

> [!note] 与手写示例的两点细微差异
> 1. **未切分验证集**：为与 3 条样本的手写玩具示例保持一致，上述 `TinyData.get_dataloader` 未传 `indices` 切分，训练和验证共用相同的 3 条样本；真实任务需要通过 `indices` 划分训练集与验证集。
> 2. **更新粒度不同**：本例设 `batch_size=1`，每 epoch 做 3 次单样本更新；而 [[PyTorch实现线性回归#二、完整最小可运行示例]] 是全量 3 条样本每 epoch 做 1 次 Batch GD 更新。

## 三、三个核心类的契约

### 1. `d2l.DataModule`

- `__init__(self, root='../data', num_workers=4)` 会自动调用 `save_hyperparameters()`；子类必须自己提供 `batch_size`（`get_tensorloader` 依赖它）。
- `get_tensorloader(tensors, train, indices=slice(0, None))`：PyTorch 版内部就是 `TensorDataset` + `DataLoader(..., shuffle=train)`（`DataLoader` 核心参数与避坑见 [[PyTorch数据集加载与Mini-Batch]]）。
- **Batch 格式约定**：每个 minibatch 是一个元组，**最后一个元素是标签**，前面的元素全部是模型输入。

### 2. `d2l.Module`

- 同时继承 `nn.Module` 与 `HyperParameters`。
- `forward(X)` 默认先 `assert hasattr(self, 'net')` 后 `return self.net(X)`——所以只要把网络挂到 `self.net`，就不必手写 `forward`。
- `loss(y_hat, y)` 必须由子类实现（基类 `raise NotImplementedError`）。
- `training_step(batch)` / `validation_step(batch)` 已默认实现为 `self.loss(self(*batch[:-1]), batch[-1])`，只返回数值（标量 loss 或指标字典），不做打印或画图。
- `configure_optimizers()` 必须由子类实现；PyTorch 版允许返回 `(optimizer, scheduler)` 元组（为后续章节的学习率调度预留）。

### 3. `d2l.Trainer`

- `fit(model, data)`：依次执行 `prepare_data` → `prepare_model` → `prepare_optimizer`，然后跑 `max_epochs` 轮。
- `fit_epoch()`（PyTorch 版）核心仍是标准四步 SGD，并在外层统一接管指标归一化、梯度裁剪、学习率调度和按批加权统计：

```python
self.model.train()
for batch in map(self.prepare_batch, self.train_dataloader):
    out = d2l.as_metrics(self.model.training_step(batch))
    self.optim.zero_grad()
    out['loss'].backward()
    if self.gradient_clip_val > 0:          # 后面章节用
        self.clip_gradients(self.gradient_clip_val, self.model)
    with torch.no_grad():
        self.optim.step()
    if self.scheduler is not None:          # 后面章节用
        self.scheduler.step()
    metrics.add({k: v.detach() for k, v in out.items()}, len(batch[-1]))
```

- `validate()`：切换 `self.model.eval()` 并开启 `torch.no_grad()`，遍历 `val_dataloader`。
- **曲线横坐标落点**：训练 loss 画在 `epoch + 0.5`（epoch 内各步参数一直在变，取中点代表该轮平均状态），验证 loss 画在 `epoch + 1`（用 epoch 末参数评估）。
- **指标记录**：结果全保存在 `trainer.history` 中，常见键为 `'train_loss'`、`'val_loss'`，后续分类章节还会有 `'val_acc'`。

> [!important] 为什么记录指标时要 `.detach()` 并传入 `len(batch[-1])`？
> - **`.detach()` 切断计算图**：防止统计指标时把各批次的计算图一并拖留在内存/显存中（与手写训练循环用 `loss.item()` 的动机一致，详见 [[PyTorch实现线性回归#三、关键流程拆解与常见坑]]）。
> - **按 `len(batch[-1])` 加权**：样本总数无法被 `batch_size` 整除时，最后一个残余批样本更少；传入当前批样本数才能让 `Averager` 算出准确的 epoch 均值，避免尾批被等权放大。

## 四、使用边界与注意事项

> [!warning] 推理阶段不在脚手架职责内
> `d2l.Trainer` 只接管训练与验证循环；推理预测仍需自己切到 `model.eval()` 并套上 `with torch.no_grad():`。

- **纯脚本与 Notebook 区分画图开关**：纯脚本运行时设置 `trainer.board.display = False` 避免弹图或阻塞；在 Jupyter Notebook 中去掉该行即可实时刷新 loss 曲线。
- **教学抽象与原生 PyTorch 的互补定位**：这套脚手架适合按章节快速实验新网络结构，免去反复抄写训练循环；但排查底层机制（如梯度清零、设备迁移、自定义 `Dataset` 与 `collate_fn` 等）时，仍应对照原生 PyTorch 训练代码（[[PyTorch实现线性回归]]、[[PyTorch处理多维输入和数据集加载]]）。

## 相关链接

- [[深度学习首页]]
- [[PyTorch实现线性回归]]：本文线性回归示例的手写原生 PyTorch 对照版，以及 `zero_grad` / `backward` / `step` 与推理上下文详解
- [[PyTorch数据集加载与Mini-Batch]]：`d2l.DataModule` 与 `get_tensorloader` 底层封装的 `Dataset` / `DataLoader` 机制与参数避坑
- [[PyTorch处理多维输入和数据集加载]]：原生 PyTorch 端到端训练/评估循环（含 `model.train()` / `eval()` 与按样本数加权计算 epoch loss）
