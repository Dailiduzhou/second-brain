---
category: deep-learning
type: guide
topic: kv-cache
frameworks:
  - pytorch
status: seedling
tags:
  - deep-learning/transformer
  - deep-learning/attention
  - deep-learning/kv-cache
  - deep-learning/inference
  - deep-learning/pytorch
---

# KV Cache 概念与细节

> [!note] 源码版本
> 本文实现分析基于 submodule `source/LLMs-from-scratch` 的 commit `5c08640`（`5c086406c49b09a1186f2a68c6db92d343b038ef`），重点目录为 `ch04/03_kv-cache`（对应上游 [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch/tree/main/ch04/03_kv-cache)）。

Decoder-only Transformer 的推理过程是**自回归（autoregressive）** 的：每生成一个新 token，都把它拼回输入序列，再重新前向计算以预测下一个 token。如果不做任何缓存，每生成一步都要把所有历史 token 的 Key 和 Value 全部重算一遍。**KV Cache** 将历史 token 的 $K$、$V$ 投影结果缓存在显存中直接复用，以**显存空间换取推理速度**，是 LLM 推理部署中最基础的加速手段。本文承接 [[自回归生成与因果掩码]] 与 [[多头注意力机制]]，领域总入口见 [[深度学习首页]]。

## 一、核心直觉：为什么只需缓存 $K, V$（不缓存 $Q$）？

以 `"Time flies"` 续写 `"fast"` 为例：

![KV Cache](./assets/kv-cache.png)

对比上下两轮生成过程可以看到：
1. **历史 $K, V$ 严格不变，无需重算**：当序列从 `"Time flies"` 增长到 `"Time flies fast"` 时，前两个 token 的 $k^{(1)}, v^{(1)}$ 与 $k^{(2)}, v^{(2)}$ 的计算结果**完全一致**。根本原因在于 [[自回归生成与因果掩码|因果掩码]]——历史位置只能关注自己及更早的 token，尾部新追加的 token 不会反向影响前面任何一层的隐藏状态，因此它们的 $K, V$ 向量一经算出就永远不会改变。
2. **为什么不缓存 $Q$？** 在生成第 $t$ 个新 token 后的下一步，我们只需要**最新位置**的注意力输出来预测下一个词，只需要拿当前新 token 的查询向量 $q^{(t)}$ 去和全部历史与当前键 $[k^{(1)}, \dots, k^{(t)}]$ 做点积、再对 $[v^{(1)}, \dots, v^{(t)}]$ 加权求和；历史查询 $q^{(1)}, \dots, q^{(t-1)}$ 以后再也用不到。
3. **计算量收益**：无缓存时，生成第 $t$ 步要重算全长 $t$ 的注意力（单步 $O(t^2)$，生成 $L$ 步累计复杂度随长度平方以上增长）；启用 KV Cache 后，每个新 token 的 $K, V$ 只算一次并复用，每步只需 $1 \times t$ 的向量-矩阵点积（单步注意力计算降为 $O(t)$）。

> [!important] KV Cache 仅用于推理期，不能用于训练期
> 训练阶段采用并行 Teacher Forcing 一次性算完整条序列的梯度并更新权重；权重每步都在变化，缓存历史 $K, V$ 既失去意义也会破坏计算图。因此推理代码通过 `use_cache=True` 开关单独启用。

## 二、推理两阶段：Prefill 与 Decode

引入 KV Cache 后，一次完整的生成请求（对应 [gpt_with_kv_cache.py](source/LLMs-from-scratch/ch04/03_kv-cache/gpt_with_kv_cache.py) 中的 `generate_text_simple_cached`）自然拆分为两个阶段：

```mermaid
flowchart LR
    reset["reset_kv_cache() 清空旧状态"] --> prefill["Prefill 预填充: 整段 Prompt 一次前向"]
    prefill -->|"写入全部 Prompt 的 K/V，产出首 token"| sample["解码采样 1 个 next_idx: (B, 1)"]
    sample --> decode["Decode 逐词解码: 仅送入 next_idx"]
    decode -->|"追加新 K/V，复用历史缓存"| sample
```

| 阶段 | 送入模型的输入形状 | 计算特征 | 缓存动作 |
| --- | --- | --- | --- |
| **Prefill（预填充）** | 整段 prompt `(B, L_prompt)` | 类似训练期并行矩阵乘（计算密集） | 初始化并写入全部 prompt token 的 $K, V$ |
| **Decode（逐词解码）** | 单个新 token `(B, 1)` | 每步只算 1 个 token 的投影与注意力（访存带宽密集） | 仅把新 token 的 $K, V$ 追加到缓存末尾，复用全部历史 |

采样选出 `next_idx` 的具体策略（Greedy / Temperature / Top-k / Top-p / Min-p）见 [[文本生成采样]]；此外，源码在 `step + 1 < max_new_tokens` 时才继续调用 `model(next_idx, use_cache=True)`，省掉了最后一个已生成 token 不必要的前向计算。

## 三、显存代价与并发瓶颈

KV Cache 是一笔非常值得的“以空间换时间”取舍，但**显存占用会随序列长度与并发批大小线性增长**，在长上下文或多用户并发服务场景下极易成为首要显存瓶颈。

每一层都需要为每个样本的每个 token 同时缓存 $K$ 和 $V$ 两个张量，因此总显存占用为：

$$
\text{KV Cache 显存} = 2 \times n_{\text{layers}} \times B \times L \times n_{\text{kv\_heads}} \times d_{\text{head}} \times \text{bytes}
$$

- 系数 $2$：对应 $K$ 与 $V$ 两份缓存；
- 标准多头注意力（MHA）下 $n_{\text{kv\_heads}} \cdot d_{\text{head}} = d_{\text{model}}$；
- $\text{bytes}$：每个元素的字节数（FP32 为 $4$、FP16/BF16 为 $2$）。

以源码中 GPT-2 124M 配置（`n_layers=12`、`emb_dim=768`、`context_length=1024`）为例：单条满长度序列（$B = 1, L = 1024$）在 FP16 下约占 $2 \times 12 \times 1 \times 1024 \times 768 \times 2\text{ B} \approx 36\text{ MiB}$（FP32 约 $72\text{ MiB}$）。放到百亿参数、数万上下文、高并发 batch 的生产部署中，$B \times L$ 迅速膨胀到数十 GB 级别，这也是工业界引入滑动窗口截断、[[注意力机制优化|MQA / GQA / MLA]] 与 PagedAttention 等优化的直接动机。

## 四、源码拆解：位置编码与因果掩码的特别适配

`source/LLMs-from-scratch/ch04/03_kv-cache` 提供了三份渐进对照脚本，可以直接对照 diff 看清改动边界：

| 文件                                                                                                         | 职责与核心变化                                              |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------- |
| [gpt_ch04.py](source/LLMs-from-scratch/ch04/03_kv-cache/gpt_ch04.py)                                       | 无 KV Cache 的基线实现，每步把完整 `idx[:, -context_size:]` 重喂模型 |
| [gpt_with_kv_cache.py](source/LLMs-from-scratch/ch04/03_kv-cache/gpt_with_kv_cache.py)                     | 基础版 KV Cache：用 `torch.cat` 动态追加缓存，侧重可读性              |
| [gpt_with_kv_cache_optimized.py](source/LLMs-from-scratch/ch04/03_kv-cache/gpt_with_kv_cache_optimized.py) | 优化版 KV Cache：预分配定长张量 + 滑动窗口截断，避免反复分配内存               |

### 1. 缓存注册与跨请求状态重置

在 `MultiHeadAttention.__init__` 中，缓存以 `persistent=False` 注册为 buffer：

```python
self.register_buffer("cache_k", None, persistent=False)
self.register_buffer("cache_v", None, persistent=False)
```

- 注册为 buffer 后，缓存会随 `model.to(device)` 自动迁移设备；设置 `persistent=False` 避免把运行时临时缓存写进模型权重 `state_dict`。
- 为把 `use_cache` 参数透传进每一层，`GPTModel` 将 `self.trf_blocks` 从 `nn.Sequential` 改为 `nn.ModuleList`，并在模型层提供 `reset_kv_cache()`（遍历各块调用 `blk.att.reset_cache()` 并将位置指针归零）。**每次开始独立的新序列生成前必须重置缓存**，否则上一轮请求的历史 $K, V$ 会污染当前输出。

### 2. 适配一：位置编码偏移指针

无缓存时，模型每次收到的是从位置 `0` 开始的整段序列，直接 `torch.arange(0, seq_len)` 查表即可。但启用 KV Cache 进入 Decode 阶段后，每次送入 `GPTModel.forward` 的 `in_idx` 只有 **1 个新 token（`seq_len = 1`）**——如果继续从 `0` 开始编号，所有新生成出来的 token 都会拿到第 `0` 号位置编码，语义立刻崩坏。

源码在 `GPTModel` 中维护全局位置指针（[gpt_with_kv_cache.py](source/LLMs-from-scratch/ch04/03_kv-cache/gpt_with_kv_cache.py) 中为 `self.current_pos`，[gpt_with_kv_cache_optimized.py](source/LLMs-from-scratch/ch04/03_kv-cache/gpt_with_kv_cache_optimized.py) 中为 `self.ptr_current_pos`），每次前向按累计偏移查表并推进指针。

> [!tip] 推广到 RoPE 同样需要这个位置偏移
> 上述源码使用的是 GPT-2 风格的可学习绝对位置编码（见 [[Transformer位置编码#2. 可学习绝对位置编码（Learned Absolute PE，BERT / GPT-2）]]）；在采用 RoPE 的现代 LLM 中，同样需要维护当前偏移量 `cur_pos`，用来对 `cos_cached` / `sin_cached` 切片 `[cur_pos : cur_pos + seq_len]`，确保每个新 token 的 $Q, K$ 旋转到正确的绝对角度后再写入缓存。

### 3. 适配二：非方阵因果掩码切片

无缓存时，$Q$ 和 $K$ 长度相等，`attn_scores` 是 `(L, L)` 方阵，直接取上三角 `self.mask[:L, :L]` 即可。启用 KV Cache 后：
- `queries` 的长度是本轮新输入块长度 `num_tokens_Q`（Decode 阶段为 `1`）；
- `keys` 的长度是“历史缓存 + 本轮新块”的总长度 `num_tokens_K`；
- 因此 `attn_scores` 变成**非方阵 `(num_tokens_Q, num_tokens_K)`**，直接从左上角截 `[:num_tokens_Q, :num_tokens_K]` 会错位（甚至在 `num_tokens_Q = 1` 时只剩下 `[0, :K]`，把第 `1` 位之后的所有历史键全遮成 $-\infty$！）。

于是[gpt_with_kv_cache.py](source/LLMs-from-scratch/ch04/03_kv-cache/gpt_with_kv_cache.py), [gpt_with_kv_cache_optimized.py](source/LLMs-from-scratch/ch04/03_kv-cache/gpt_with_kv_cache_optimized.py) 给出了两种答案。在此不详细说明。
## 相关链接

- [[深度学习首页]]
- [[自回归生成与因果掩码]]：因果约束保证历史 $K, V$ 不变，以及训练期并行 vs 推理期自回归循环
- [[多头注意力机制]]：多头张量形状 `(B, h, L, d_k)` 与 `Q @ K.T`、`attn @ V` 的计算流
- [[注意力机制优化]]：通过 MQA / GQA / MLA 压缩 KV Cache 与显存带宽开销
- [[Transformer位置编码]]：绝对位置编码长度上限与 RoPE 旋转角度偏移
- [[文本生成采样]]：Decode 每步从末位 logits 采样出 `next_idx` 的策略与 PyTorch 实现
- [[直观理解Transformer]]：缩放点积自注意力与 Decoder-only 整体生成链路
- [[Git submodule 使用规范]]：仓库引用 `source/LLMs-from-scratch` 源码的版本固定约定
- [[从Qwen3看现代LLM架构]]：Qwen3 的 KV Cache 实现，含 RoPE `offset`、GQA 缓存前不扩展与 `current_pos` 位置指针
