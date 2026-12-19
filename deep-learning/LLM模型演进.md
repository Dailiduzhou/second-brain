---
category: deep-learning
type: guide
topic: llm-evolution
status: seedling
tags:
  - deep-learning/transformer
  - deep-learning/llm
  - deep-learning/architecture
---

# LLM 模型演进

现代大语言模型（Decoder-only）的架构演进，整体上符合一种很朴素的工程直觉：**保留 Transformer 主干，围绕几个关键模块逐一做组件替换**，验证能否带来更好的模型效果，或更低的训练与推理成本。本文以经典的 GPT-2 为起点串联各核心组件的变化，并按时间梳理代表模型的论文与技术报告佐证；领域总入口见 [[深度学习首页]]。

## 一、以 GPT-2 为起点的组件替换主线

![GPT-2架构](./assets/gpt2-architecture.png)

GPT-2 定型了现代 Decoder-only LLM 的基本骨架（`Token Embedding + Positional Embedding -> N × Transformer Block -> Output Layer`）。后续数年的主流模型演进，主要围绕以下五个组件展开替换：

- **归一化层**：`LayerNorm` → **`RMSNorm`**（去掉均值中心化步骤，计算更轻且稳定性相当，普遍采用 Pre-Norm）；
- **激活函数 / FFN**：`GELU` → **`SwiGLU`**（引入门控线性单元，用更高表达力换取更好的缩放效果，基础结构见 [[Transformer中的MLP]]）；
- **位置编码**：可学习绝对位置编码 → **`RoPE`**（旋转位置编码，兼具相对位置建模与更好的长上下文扩展能力，见 [[Transformer位置编码]]）；
- **注意力机制**：`MHA` → **`MQA` / `GQA` → `MLA`**（核心目标是压缩 [[KV Cache概念与细节|KV Cache]] 与显存带宽开销，见 [[注意力机制优化]]）；
- **前馈层形态**：**稠密 FFN（Dense）** → **稀疏混合专家（[[MoE架构|MoE]]）**（在扩大总参数容量的同时控制单 token 激活计算量）。

## 二、主流开源 / 代表模型演进对照表

按论文或技术报告发布时间整理关键节点（均基于对应公开论文 / 技术报告）：

| 时间 | 模型 | 归一化 | 激活 / FFN | 位置编码 | 注意力机制 | 稠密 / MoE | 论文 / 技术报告 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2019.02 | **GPT-2** | Pre-LayerNorm | GELU | Learned Absolute PE | MHA | Dense | [OpenAI GPT-2 Paper](https://cdn.openai.com/better-language-models/language_models_are_unsupervised_multitask_learners.pdf) |
| 2022.04 | **PaLM** | Pre-LayerNorm | SwiGLU | RoPE | **MQA** | Dense（540B） | [arXiv:2204.02311](https://arxiv.org/abs/2204.02311) |
| 2023.02 | **LLaMA** | **Pre-RMSNorm** | SwiGLU | RoPE | MHA | Dense | [arXiv:2302.13971](https://arxiv.org/abs/2302.13971) |
| 2023.07 | **Llama 2** | Pre-RMSNorm | SwiGLU | RoPE | MHA（7B/13B）/ **GQA**（34B/70B） | Dense | [arXiv:2307.09288](https://arxiv.org/abs/2307.09288) |
| 2024.01 | **Mixtral 8x7B** | Pre-RMSNorm | SwiGLU | RoPE | GQA | **MoE**（8 选 2，总 47B / 激活 13B） | [arXiv:2401.04088](https://arxiv.org/abs/2401.04088) |
| 2024.05 | **DeepSeek-V2** | Pre-RMSNorm | SwiGLU | RoPE（解耦） | **MLA** | **MoE**（细粒度 + 共享专家） | [arXiv:2405.04434](https://arxiv.org/abs/2405.04434) |
| 2024.07 | **Llama 3** | Pre-RMSNorm | SwiGLU | RoPE | **全尺寸 GQA** | Dense（8B / 70B / 405B） | [arXiv:2407.21783](https://arxiv.org/abs/2407.21783) |
| 2024.12 | **DeepSeek-V3** | Pre-RMSNorm | SwiGLU | RoPE（解耦） | MLA | MoE（总 671B / 激活 37B，1 共享 + 256 选 8） | [arXiv:2412.19437](https://arxiv.org/abs/2412.19437) |
| 2025.05 | **Qwen3** | Pre-RMSNorm | SwiGLU | RoPE | GQA | Dense + **MoE**（如 `30B-A3B`，128 选 8 无共享） | [arXiv:2505.09388](https://arxiv.org/abs/2505.09388) |

> [!important] 一眼看懂演进收敛点
> 1. **底座收敛**：`Pre-RMSNorm + SwiGLU + RoPE` 自 LLaMA 之后已成为绝大多数开源 LLM 的通用默认组合；
> 2. **推理降本两条主线**：注意力侧沿着 `MHA -> GQA / MLA` 压缩 KV Cache，前馈侧沿着 `Dense -> 细粒度 / 共享专家 MoE` 降低单 token 激活算力。

## 相关链接

- [[深度学习首页]]
- [[直观理解Transformer]]：Decoder-only 自注意力核心直觉与基础结构
- [[注意力机制优化]]：MHA、MQA、GQA 与 MLA 的核心思路对比
- [[MoE架构]]：混合专家路由机制、稀疏激活与三种专家形态
- [[Transformer位置编码]]：Learned Absolute PE 到 RoPE 的演进原理
- [[Transformer中的MLP]]：Transformer 块中 FFN / MLP 的计算结构
- [[KV Cache概念与细节]]：推动注意力机制持续优化的推理显存瓶颈
- [[从Qwen3看现代LLM架构]]：Qwen3 的 from-scratch 源码实现，对应上表 2025.05 一行的组件落地细节
