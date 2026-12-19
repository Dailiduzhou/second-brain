---
category: deep-learning
type: guide
topic: moe
status: seedling
tags:
  - deep-learning/transformer
  - deep-learning/moe
  - deep-learning/architecture
---

# MoE 架构（混合专家）

**Mixture of Experts（MoE，混合专家）** 是大模型从“稠密计算”走向“稀疏激活”的核心架构改造：它把每个 Transformer Block 里原本单一的大前馈网络（[[Transformer中的MLP|FFN / MLP]]），替换成**路由（Router）+ 多个并列专家网络（Experts）**，让每个 token 只激活其中一小部分专家参与计算。整体组件演进脉络见 [[LLM模型演进]]，领域总入口见 [[深度学习首页]]。

## 一、核心结构：路由 + 多专家替换 FFN

![MoE架构](./assets/MoE.webp)

对比上图左侧的常规稠密（Dense）架构与右侧的 DeepSeek-V3/R1 稀疏（Sparse）架构，可以直观看到改动只集中在 FFN 层：
- **Router（路由器 / 门控网络）**：根据当前 token 的隐藏表示打分，决定把该 token 派发给哪几个专家（Top-$k$ 路由），并给出加权系数；
- **Experts（专家层）**：本质上是多份结构相同的独立 FFN（如 SwiGLU 模块），各专家只处理路由分给自己的 token，最后按路由权重加权合并输出。

## 二、稀疏（Sparse）vs 稠密（Dense）：总参数与激活参数

与每次推理都会调动全部参数的**稠密模型**相对，MoE 属于**稀疏激活模型**：模型可以做很大的总参数量来容纳更多知识，但单个 token 推理时实际参与计算的只有一小部分**激活参数**。

常见开源 MoE 模型的命名会直接标出这两个数字：
- **Qwen3-30B-A3B**：总参数约 `30B`，单 token 推理仅激活约 `3B` 参数（128 个专家中激活 8 个）；
- **DeepSeek-V3 / R1**（如上图）：总参数 `671B`，每次推理仅激活 `37B` 参数（1 个共享专家 + 256 个路由专家中选 8 个）。

> [!important] 核心取舍：计算量按“激活参数”走，显存占用按“总参数”走
> MoE 降低了单 token 的前向计算量与推理延迟，但部署时所有专家权重仍需加载在内存/显存中，因此它省的是算力，不是模型权重的静态显存占用。

## 三、常见 MoE 专家演进形态

专家的数量、大小与激活策略也有不同设计取舍：可以是“少而大”的专家，也可以拆成“多而小”的细粒度专家，还可以把负责通用语言能力的专家常驻加载，再配合特化专家共同生成。

![MoE类型](./assets/moe-types.webp)

对照上图的三种演进形态：

| 演进形态 | 结构特点 | 代表模型 |
| --- | --- | --- |
| **常规粗粒度 MoE**（Conventional Top-$k$） | 专家数量较少、单个专家体积较大，每次仅激活少数（如 Top-2） | Mixtral 8x7B（8 选 2） |
| **细粒度 MoE**（Fine-grained MoE） | 把专家切分得更多、更小，每次激活更多个（如 Top-4 / Top-8），专家组合更灵活 | Qwen3-30B-A3B（128 选 8，无共享专家） |
| **共享专家隔离**（Shared Expert Isolation） | 在大量细粒度特化路由专家之外，固定保留始终激活的**共享/通用专家**，避免各特化专家重复学习通用知识 | DeepSeekMoE / DeepSeek-V3（1 共享 + 256 选 8） |

## 相关链接

- [[深度学习首页]]
- [[LLM模型演进]]：MoE 在主流大模型架构时间线中的落地位置
- [[Transformer中的MLP]]：MoE 所替换的稠密 FFN / MLP 结构与知识存储直觉
- [[注意力机制优化]]：与 MoE 并行的另一条推理降本路线（压缩注意力 KV Cache）
- [[从Qwen3看现代LLM架构]]：Qwen3-30B-A3B 的 from-scratch 路由与专家实现，对应细粒度 MoE 形态
