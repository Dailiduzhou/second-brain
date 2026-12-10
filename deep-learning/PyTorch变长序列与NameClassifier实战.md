---
category: deep-learning
type: practice
topic: rnn-name-classifier
frameworks:
  - pytorch
status: seedling
tags:
  - deep-learning/pytorch
  - deep-learning/rnn
  - deep-learning/gru
  - deep-learning/nlp
---

# PyTorch 变长序列与 Name Classifier 实战

真实的文本与时序数据往往长度参差不齐——例如**姓名国籍分类（Name Classifier）** 任务中，把 `Maclean` 预测为 `English`、把 `Vajnichy` 预测为 `Russian`，每个姓名的字符数各不相同。本文以 **`Embedding -> Bidirectional GRU -> Linear`** 架构串联自定义 `Dataset` / `collate_fn`、`padding`、**`pack_padded_sequence`** 与双向隐藏态 `concat`，重点拆解循环网络的维度设计规范。本文是 [[RNN概念与实战]] 的进阶实战专题；前置知识见 [[Embedding与词向量]]、[[LSTM与GRU]] 与 [[PyTorch数据集加载与Mini-Batch]]，领域总入口见 [[深度学习首页]]。

## 一、设计 RNN/GRU 网络时，如何系统设定各层维度？

初学者在搭建 `Embedding -> GRU -> Linear` 时，最容易把“词表大小”、“嵌入维度”、“隐藏层维度”和“双向翻倍”四个数字混在一起。把整条前向链路的张量形状画出来，每个超参数的边界一目了然：

```mermaid
flowchart LR
    in["padded_ids (B, L_max) int64"] --> emb["nn.Embedding(V=128, E, padding_idx=0)"]
    emb -->|"(B, L_max, E)"| pack["pack_padded_sequence"]
    pack -->|"PackedSequence"| gru["nn.GRU(input_size=E, hidden_size=H, num_layers=N, bidirectional=True)"]
    gru -->|"hidden: (2N, B, H)"| cat["torch.cat([hidden[-2], hidden[-1]], dim=1)"]
    cat -->|"(B, 2H)"| fc["nn.Linear(2H, C)"]
    fc --> out["raw logits (B, C)"]
```

各核心超参数的设定规则：

| 参数 | 由谁决定 | 设定原则（以 Name Classifier 为例） |
| --- | --- | --- |
| `vocab_size` ($V$) | 数据编码方式（硬约束） | ASCII 字符共 128 个（`0` 留作 `PAD`），故 $V = 128$，**只传给 `nn.Embedding`** |
| `embedding_dim` ($E$) | 架构超参数（人为设定） | 字符级任务常用 `32~128`；决定每个字符向量长度，**必须等于 `GRU` 的 `input_size`** |
| `hidden_size` ($H$) | 架构超参数（人为设定） | 决定循环单元记忆容量，常用 `64 / 128 / 256`；过小欠拟合、过大在小数据集上易过拟合 |
| `num_layers` ($N$) | 架构超参数（人为设定） | 堆叠层数，常用 `1~3`；第 1 层输入维为 $E$，第 2 层起 PyTorch 自动把输入维对齐到上一层输出维 $H \times D$ |
| `num_directions` ($D$) | `bidirectional` 决定 | 单向 $D = 1$，双向 $D = 2$；决定 `hidden` 第 0 维长度（$N \times D$）及分类头输入维（$H \times D$） |
| `num_classes` ($C$) | 标签类别数（硬约束） | 国籍总数（如 18 国），作为末层 `nn.Linear(H * D, C)` 的输出维（输出 raw logits，不做激活） |

## 二、双向 RNN（Bidirectional）与隐藏态 `concat`

![bi-directional-rnn](./assets/bi-directional-rnn.png)

单向 RNN 从左往右读完姓名时，末尾隐藏状态对结尾字符记忆最清晰，却容易淡忘开头特征（例如苏格兰/爱尔兰姓氏的前缀 `Mac-` / `Mc-` 与俄语姓氏后缀 `-sky` / `-chy` 同样重要）。开启 **`bidirectional=True`** 后，同一层内并行维护两条独立的循环链：

- **前向链（Forward）**：从 $x_1 \to x_2 \to \dots \to x_N$ 推进，产生前向隐藏态 $h_1^f, \dots, h_N^f$；
- **反向链（Backward）**：从 $x_N \to x_{N-1} \to \dots \to x_1$ 逆序推进，产生反向隐藏态 $h_1^b, \dots, h_N^b$。

PyTorch 的两个返回值分别对应不同的使用方式：

1. **序列标注 / 每步分类（用 `output`）**：形状为 `(B, L, 2 * H)`（`batch_first=True` 时）。PyTorch 已经像上图顶部那样，在**每个时间步**把对应位置的前向与反向状态直接拼好（`Concat`）。
2. **整句分类（如 Name Classifier，用 `hidden`）**：`hidden` 的形状**始终**是 `(num_layers * num_directions, B, H)`（即使 `batch_first=True` 也不例外）。其第 0 维按层交替排列为：
   ```text
   index 0 -> 第 0 层前向终态 (layer0_fwd)
   index 1 -> 第 0 层反向终态 (layer0_bwd)
   index 2 -> 第 1 层前向终态 (layer1_fwd)
   index 3 -> 第 1 层反向终态 (layer1_bwd)
   ```
   因此对于多层双向 GRU，直接取**最后一层**的前向终态 `hidden[-2]`（形状 `(B, H)`）与反向终态 `hidden[-1]`（形状 `(B, H)`），沿特征维拼成一个向量：
   ```python
   # (B, H) 与 (B, H) 沿 dim=1 拼接 -> (B, 2 * H)
   feat = torch.cat([hidden[-2], hidden[-1]], dim=1)
   ```
   若为单向（`bidirectional=False`），则直接取最后一层 `feat = hidden[-1]`（形状 `(B, H)`）送入 `nn.Linear`。

## 三、变长序列核心：`padding` 与 `pack_padded_sequence` 详解

### 1. 为什么要做 Padding，但又不能“只做 Padding”？

同一个 Mini-Batch 里的姓名长度不等（如 `Li` 长度 2、`Maclean` 长度 7、`Vajnichy` 长度 8），而张量必须是规整矩阵 `(B, L_max)`，所以必须在 `DataLoader` 的自定义 `collate_fn` 中用 `0`（`PAD`）把短序列补齐到当前 batch 的最大长度。

但如果直接把补了大量 `0` 的张量丢进 GRU，会带来两个严重问题：

- **无效算力浪费**：GPU 要对所有填充出来的 `0` 执行完整的门控矩阵乘法；
- **隐藏态被污染**：即使 `nn.Embedding(..., padding_idx=0)` 把 `0` 映射成全零向量，GRU 内部仍有偏置项 $b$ 与旧隐状态 $h_{t-1}$，多走好几步全零输入会持续改写隐藏态——尤其是**反向链**会先连续吞入一堆 `PAD` 才碰到真正字符，严重扭曲表征。

### 2. `pack_padded_sequence` 的内部压缩机制

`torch.nn.utils.rnn.pack_padded_sequence` 会根据每条样本的真实长度 `lengths`，把规整的填充张量压缩成一个紧凑的 `PackedSequence` 对象（包含 `data` 与 `batch_sizes` 两个核心属性）。

以 batch 中 3 条姓名 `Vajnichy`(8)、`Maclean`(7)、`Li`(2) 为例：

- 原始 Padding 后的输入有 $3 \times 8 = 24$ 个位置（含 7 个无效 `PAD`）；
- 按长度降序排列后逐时间步切片压缩：
  - `packed.data`：只保留真实的 $8 + 7 + 2 = 17$ 个字符向量，**彻底剔除 `PAD`**；
  - `packed.batch_sizes`：`[3, 3, 2, 2, 2, 2, 2, 1]`。
- GRU 拿到 `PackedSequence` 后按 `batch_sizes` 动态收缩步宽：第 1~2 步同时算 3 条样本；第 3~7 步只算前 2 条（**`Li` 在第 2 步结束时立即冻结并保存其真实终态**，不再被后续 `PAD` 污染）；第 8 步只算最长的 1 条。反向链同样自动从每条样本各自的真实末字符出发，完美跳过 `PAD`！

### 3. 工程使用时的 4 个关键注意事项

1. **`lengths` 必须放在 CPU 上**：`pack_padded_sequence` 硬性要求 `lengths` 是一维 CPU 整型张量，否则直接报 `RuntimeError`——务必写成 `lengths.cpu()`。
2. **开启 `enforce_sorted=False`**：旧版 PyTorch 要求手动按长度降序排好序并记录索引再还原；现代写法直接传 `enforce_sorted=False`，PyTorch 会在内部自动排序，并在返回的 `hidden` 中自动还原成原始 batch 顺序。
3. **`batch_first` 保持一致**：`pad_sequence(..., batch_first=True)`、`pack_padded_sequence(..., batch_first=True)` 与 `nn.GRU(..., batch_first=True)` 三处保持统一。
4. **何时需要 `pad_packed_sequence`？**：若后续需要**每个时间步**的输出（如序列标注），用 `pad_packed_sequence(packed_out, batch_first=True)` 还原回 `(B, L_max, 2 * H)`；Name Classifier 只消费最终隐藏态 `hidden`（本来就是规整张量 `(2N, B, H)`），无需解包 `packed_out`。

## 四、完整可运行的 Name Classifier 实战脚本

下面脚本内置了一组代表性多国姓名样本（含 `Maclean -> English`、`Vajnichy -> Russian`），零外部文件即可直接运行验证全链路张量维度与训练收敛；同时 `NameDataset.from_csv_gz()` 给出了无缝切换真实离线数据集（每行 `name,country` 的 `.csv.gz` 文件）的接口。

> [!note] 为什么此处优化器选用 `Adam`？
> 在 NLP 序列模型中，不同字符/词在每个 batch 里出现频率差异极大（`nn.Embedding` 的行向量梯度天然稀疏），相比统一学习率的 `SGD`，`torch.optim.Adam` 为每个参数独立维护一阶与二阶动量实现自适应步长，在 `Embedding + GRU` 结构上通常收敛更快、对学习率更不敏感。

```python
import csv
import gzip
from pathlib import Path

import torch
import torch.nn as nn
from torch.nn.utils.rnn import pack_padded_sequence
from torch.nn.utils.rnn import pad_sequence
from torch.utils.data import DataLoader, Dataset

PAD_IDX = 0
VOCAB_SIZE = 128  # ASCII 0~127，其中 0 保留给 PAD

# 内置小型演示数据（零外部文件可直接跑通；完整训练可替换为 names_train.csv.gz）
DEMO_SAMPLES: list[tuple[str, str]] = [
    ("Maclean", "English"),
    ("Smith", "English"),
    ("Johnson", "English"),
    ("Williams", "English"),
    ("Taylor", "English"),
    ("Davies", "English"),
    ("Vajnichy", "Russian"),
    ("Ivanov", "Russian"),
    ("Petrov", "Russian"),
    ("Sokolov", "Russian"),
    ("Smirnov", "Russian"),
    ("Volkov", "Russian"),
    ("Li", "Chinese"),
    ("Wang", "Chinese"),
    ("Zhang", "Chinese"),
    ("Chen", "Chinese"),
    ("Liu", "Chinese"),
    ("Zhao", "Chinese"),
    ("Takahashi", "Japanese"),
    ("Watanabe", "Japanese"),
    ("Kobayashi", "Japanese"),
    ("Nakamura", "Japanese"),
    ("Yamamoto", "Japanese"),
    ("Sato", "Japanese"),
]


def name_to_tensor(name: str) -> torch.Tensor:
    """将姓名字符串编码为一维 ASCII 索引张量（避开 PAD_IDX=0）。"""
    codes = [min(max(ord(ch), 1), VOCAB_SIZE - 1) for ch in name.strip()]
    return torch.tensor(codes, dtype=torch.long)


# 1. 自定义 Dataset：支持内存样例与 .csv.gz 文件两种加载方式
class NameDataset(Dataset):
    def __init__(
        self,
        samples: list[tuple[str, str]],
        country2idx: dict[str, int] | None = None,
    ) -> None:
        self.samples = samples
        if country2idx is None:
            countries = sorted({country for _, country in samples})
            self.country2idx = {c: i for i, c in enumerate(countries)}
        else:
            self.country2idx = country2idx
        self.idx2country = {i: c for c, i in self.country2idx.items()}

    @classmethod
    def from_csv_gz(
        cls,
        path: str | Path,
        country2idx: dict[str, int] | None = None,
    ) -> "NameDataset":
        """读取标准 names_train.csv.gz / names_test.csv.gz（每行格式：name,country）。"""
        samples: list[tuple[str, str]] = []
        with gzip.open(path, mode="rt", encoding="utf-8") as f:
            reader = csv.reader(f)
            for row in reader:
                if len(row) >= 2 and row[0].strip():
                    samples.append((row[0].strip(), row[1].strip()))
        return cls(samples, country2idx=country2idx)

    def __len__(self) -> int:
        return len(self.samples)

    def __getitem__(self, idx: int) -> tuple[torch.Tensor, int]:
        name, country = self.samples[idx]
        return name_to_tensor(name), self.country2idx[country]


# 2. 自定义 collate_fn：按当前 batch 最大长度做 Padding，并记录真实长度
def collate_names(
    batch: list[tuple[torch.Tensor, int]],
) -> tuple[torch.Tensor, torch.Tensor, torch.Tensor]:
    seqs, labels = zip(*batch)
    lengths = torch.tensor([len(s) for s in seqs], dtype=torch.long)
    padded_seqs = pad_sequence(seqs, batch_first=True, padding_value=PAD_IDX)  # (B, L_max)
    labels_tensor = torch.tensor(labels, dtype=torch.long)                   # (B,)
    return padded_seqs, lengths, labels_tensor


# 3. 模型设计：Embedding -> Bidirectional GRU -> Linear
class NameClassifier(nn.Module):
    def __init__(
        self,
        vocab_size: int,
        embedding_dim: int,
        hidden_size: int,
        num_classes: int,
        num_layers: int = 2,
        bidirectional: bool = True,
    ) -> None:
        super().__init__()
        self.bidirectional = bidirectional
        self.num_directions = 2 if bidirectional else 1

        self.embedding = nn.Embedding(
            num_embeddings=vocab_size,
            embedding_dim=embedding_dim,
            padding_idx=PAD_IDX,
        )
        self.gru = nn.GRU(
            input_size=embedding_dim,  # 与 embedding_dim 严格对齐
            hidden_size=hidden_size,
            num_layers=num_layers,
            batch_first=True,
            bidirectional=bidirectional,
        )
        # 双向时拼接前向与反向最终隐状态，特征维为 hidden_size * 2；输出 raw logits 不做激活
        self.fc = nn.Linear(hidden_size * self.num_directions, num_classes)

    def forward(self, padded_seqs: torch.Tensor, lengths: torch.Tensor) -> torch.Tensor:
        # padded_seqs: (B, L_max) -> embedded: (B, L_max, E)
        embedded = self.embedding(padded_seqs)

        # 压缩掉 PAD 位置；lengths 必须在 CPU 上，enforce_sorted=False 自动排序与还原
        packed = pack_padded_sequence(
            embedded,
            lengths.cpu(),
            batch_first=True,
            enforce_sorted=False,
        )

        # hidden 形状固定为 (num_layers * num_directions, B, H)
        _, hidden = self.gru(packed)

        if self.bidirectional:
            # 取最后一层的前向终态 hidden[-2] 与反向终态 hidden[-1] 沿特征维拼接 -> (B, 2H)
            feat = torch.cat([hidden[-2], hidden[-1]], dim=1)
        else:
            feat = hidden[-1]  # (B, H)

        return self.fc(feat)   # (B, num_classes) raw logits


def main() -> None:
    torch.manual_seed(42)
    device = torch.device("cuda" if torch.cuda.is_available() else "cpu")

    # 替换为真实数据集时：train_ds = NameDataset.from_csv_gz("./data/names_train.csv.gz")
    dataset = NameDataset(DEMO_SAMPLES)
    loader = DataLoader(
        dataset,
        batch_size=8,
        shuffle=True,
        collate_fn=collate_names,
    )

    model = NameClassifier(
        vocab_size=VOCAB_SIZE,
        embedding_dim=64,
        hidden_size=64,
        num_classes=len(dataset.country2idx),
        num_layers=2,
        bidirectional=True,
    ).to(device)

    criterion = nn.CrossEntropyLoss()
    optimizer = torch.optim.Adam(model.parameters(), lr=1e-3)

    epochs = 40
    for epoch in range(1, epochs + 1):
        model.train()
        running_loss = 0.0
        total_samples = 0

        for padded_seqs, lengths, labels in loader:
            padded_seqs = padded_seqs.to(device)
            labels = labels.to(device)

            logits = model(padded_seqs, lengths)
            loss = criterion(logits, labels)

            optimizer.zero_grad(set_to_none=True)
            loss.backward()
            torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)
            optimizer.step()

            batch_size = labels.size(0)
            running_loss += loss.item() * batch_size
            total_samples += batch_size

        if epoch % 10 == 0 or epoch == 1:
            print(f"epoch={epoch:2d} | loss={running_loss / total_samples:.4f}")

    # 推理验证：对单条姓名做预测并打印 Softmax 置信度
    model.eval()
    with torch.no_grad():
        for test_name in ["Maclean", "Vajnichy", "Chen", "Takahashi"]:
            seq = name_to_tensor(test_name).unsqueeze(0).to(device)  # (1, L)
            length = torch.tensor([seq.size(1)], dtype=torch.long)
            logits = model(seq, length)
            probs = torch.softmax(logits, dim=1).squeeze(0)
            pred_idx = int(probs.argmax().item())
            print(
                f"{test_name:10s} -> {dataset.idx2country[pred_idx]:8s} "
                f"(p={probs[pred_idx].item():.4f})"
            )


if __name__ == "__main__":
    main()
```

> [!warning] 常见报错自查清单
> - **`RuntimeError: 'lengths' argument should be a 1D CPU int64 tensor`**：把 `lengths` 也 `.to(device)` 搬去了 GPU；保持 `lengths.cpu()` 即可。
> - **`RuntimeError: mat1 and mat2 shapes cannot be multiplied`**：开启了 `bidirectional=True`，但 `nn.Linear` 仍写成 `nn.Linear(hidden_size, num_classes)` 忘了乘 `2`。
> - **`ValueError: Expected input batch_size ... to match target batch_size`**：误把 `hidden`（形状 `(2N, B, H)`）直接传进 `nn.Linear`，而未先提取最后一层的 `hidden[-2]` 与 `hidden[-1]` 做拼接。

## 相关链接

- [[深度学习首页]]
- [[RNN概念与实战]]：RNN 基础原理、多层维度流与 NLP 序列任务范式（含“作古诗”延伸）
- [[Embedding与词向量]]：`nn.Embedding` 查表原理与 `padding_idx` 作用
- [[LSTM与GRU]]：为何本实战优先选用 `nn.GRU` 替代基础 `nn.RNN` 与 `nn.LSTM`
- [[PyTorch数据集加载与Mini-Batch]]：自定义 `Dataset` 与 `DataLoader` 基础机制
- [[多层线性网络与激活函数#3. 为什么模型 forward 最后一步通常不做激活？]]：为何 `self.fc(feat)` 直接返回 raw logits
- [[Softmax与多分类交叉熵]]：多国姓名分类为何使用 `nn.CrossEntropyLoss()` 并在推理期用 `torch.softmax` 取置信度
