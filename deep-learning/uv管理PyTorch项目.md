---
category: deep-learning
type: tool
topic: uv-pytorch
frameworks:
  - pytorch
status: seedling
tags:
  - deep-learning/pytorch
  - deep-learning/environment
  - python/uv
---

# uv 管理 PyTorch 项目

本文记录如何使用 `uv` 在 Windows 与 Linux 上声明式管理 PyTorch（CUDA / CPU）依赖、验证 GPU 可用性并接入 Jupyter，作为后续 [[PyTorch实现线性回归]] 等实践笔记的环境底座。领域总入口见 [[深度学习首页]]。

> [!important] 为什么不能直接 `uv add torch`？
> PyTorch 针对不同加速后端（CPU、CUDA 12.x/13.x 等）构建了不同的 wheel，托管在独立的官方源（`https://download.pytorch.org/whl/...`）而非默认 PyPI。
> 尤其是在 **Windows** 上，默认 PyPI 上的 `torch` 只有 CPU 版本——直接运行 `uv add torch` 不会报错，但 `torch.cuda.is_available()` 会始终返回 `False`。

## 一、快速选择配置方案

| 场景 | 推荐做法 | 特点 |
| --- | --- | --- |
| 长期工程 / 协作 / 需在 CUDA 与 CPU 之间切换 | `pyproject.toml` 声明 `optional-dependencies` + `[tool.uv.sources]` + `conflicts` | 同一份 `uv.lock` 同时锁定 CPU 与 CUDA，跨机器复现最稳 |
| 单机固定 CUDA 环境（Windows/Linux） | `pyproject.toml` 声明单一 CUDA `[[tool.uv.index]]` + platform marker | 配置最简，直接 `uv run` 无需每次带 `--extra` |
| 临时试验 / 一次性脚本 | `uv pip install torch --torch-backend=auto` | `uv` 自动探测本机 GPU 驱动匹配索引，但属于非声明式安装 |

> [!note] CUDA 版本号核对
> 先运行 `nvidia-smi` 查看右上角 `CUDA Version: XX.Y`——它表示当前显卡驱动**最高支持**的 CUDA 版本。PyTorch 索引后缀（如 `cu126`、`cu128`、`cu130`）必须 **$\le$ 驱动支持的最高版本**；可用最新索引列表以 [PyTorch 官方安装页](https://pytorch.org/get-started/locally/) 与 [uv PyTorch 集成指南](https://docs.astral.sh/uv/guides/integration/pytorch/) 为准。下文以 `cu128` 为例，按需替换为你的目标版本。

## 二、初始化项目

```bash
# 创建项目目录并指定 Python 版本（PyTorch 预编译 wheel 通常滞后最新 Python 几个月，3.11/3.12 最稳）
uv init dl-playground --python 3.12
cd dl-playground
```

`uv init` 会生成 `pyproject.toml` 和 `.python-version`，后续所有依赖和虚拟环境（`.venv`）都由 `uv` 自动维护，无需手动 `conda activate`。

## 三、声明式配置 `pyproject.toml`

### 方案 A（推荐）：用 `extra` 自由切换 CPU 与 CUDA

适合同时在无独显机器（或 CI）和 NVIDIA GPU 机器上开发的项目。通过 `explicit = true` 限制只有被显式映射的包才走 PyTorch 源，其他普通依赖（如 `numpy`、`matplotlib`）仍走默认 PyPI；通过 `[tool.uv] conflicts` 告诉解析器 `cpu` 和 `cu128` 互斥，避免生成全局锁文件时冲突。

```toml
[project]
name = "dl-playground"
version = "0.1.0"
requires-python = ">=3.11,<3.13"
dependencies = []

[project.optional-dependencies]
cpu = [
  "torch>=2.6.0",
  "torchvision>=0.21.0",
]
cu128 = [
  "torch>=2.6.0",
  "torchvision>=0.21.0",
]

[tool.uv]
conflicts = [
  [
    { extra = "cpu" },
    { extra = "cu128" },
  ],
]

[tool.uv.sources]
torch = [
  { index = "pytorch-cpu", extra = "cpu" },
  { index = "pytorch-cu128", extra = "cu128" },
]
torchvision = [
  { index = "pytorch-cpu", extra = "cpu" },
  { index = "pytorch-cu128", extra = "cu128" },
]

[[tool.uv.index]]
name = "pytorch-cpu"
url = "https://download.pytorch.org/whl/cpu"
explicit = true

[[tool.uv.index]]
name = "pytorch-cu128"
url = "https://download.pytorch.org/whl/cu128"
explicit = true
```

同步与运行命令：

```bash
# 在 NVIDIA GPU 机器（Windows / Linux）上同步
uv sync --extra cu128

# 在纯 CPU 机器上同步
uv sync --extra cpu

# 运行脚本（注意带上对应的 --extra，原因见下文常见坑）
uv run --extra cu128 python main.py
```

### 方案 B：单机固定 CUDA（按操作系统自动分流）

如果所有 Windows/Linux 机器都统一使用 CUDA（例如 macOS 自动走默认 PyPI / MPS，Windows 与 Linux 走指定 CUDA 源），可以把 `torch` 直接放进主 `dependencies`，用 `marker` 区分平台：

```toml
[project]
name = "dl-playground"
version = "0.1.0"
requires-python = ">=3.11,<3.13"
dependencies = [
  "torch>=2.6.0",
]

[tool.uv.sources]
torch = [
  { index = "pytorch-cu128", marker = "sys_platform == 'linux' or sys_platform == 'win32'" },
]

[[tool.uv.index]]
name = "pytorch-cu128"
url = "https://download.pytorch.org/whl/cu128"
explicit = true
```

这样日常直接执行 `uv sync` 和 `uv run python main.py` 即可，不用每次传 `--extra`。

### 方案 C：命令行自动探测后端（临时环境）

在使用 `uv pip` 工作流或快速搭建一次性环境时，可以让 `uv` 根据本机硬件和驱动自动选择 PyTorch 后端：

```bash
# 自动探测本机 GPU 后端
uv pip install torch --torch-backend=auto

# 或显式指定后端
uv pip install torch --torch-backend=cu128
```

## 四、验证 PyTorch 与 CUDA 可用性

安装完成后，用一行命令确认实际安装的构建版本与 GPU 状态：

```bash
uv run --extra cu128 python -c "import torch; print('torch:', torch.__version__, 'cuda:', torch.version.cuda, 'available:', torch.cuda.is_available(), 'device:', torch.cuda.get_device_name(0) if torch.cuda.is_available() else 'N/A')"
```

健康输出的特征：

- `torch.__version__` 带有 `+cu128`（或对应的 CUDA 后缀），而不是 `+cpu` 或无后缀的 Windows 默认版。
- `torch.cuda.is_available()` 为 `True`，且 `get_device_name(0)` 打印出你的显卡型号。

## 五、日常工作流与 Jupyter 接入

### 常用命令速查

```bash
uv add numpy matplotlib          # 添加普通 PyPI 依赖并更新 uv.lock
uv add --dev pytest              # 添加开发期依赖
uv remove matplotlib             # 移除依赖
uv lock --upgrade-package torch  # 只升级指定包并刷新锁文件
uv sync --frozen --extra cu128   # 严格按 uv.lock 安装，不重新解析（适合复现/CI）
```

### 在项目环境中运行 Jupyter

参考 [uv Jupyter 集成指南](https://docs.astral.sh/uv/guides/integration/jupyter/)，无需把 `jupyter` 写死进生产依赖，可以直接临时注入并在当前 `.venv` 中启动：

```bash
# 方式 1：临时附带 jupyterlab，复用当前项目的 torch 环境（方案 A 记得带 --extra）
uv run --extra cu128 --with jupyter jupyter lab

# 方式 2：给已有外部 Jupyter 注册本项目的独立 kernel
uv add --dev ipykernel
uv run --extra cu128 ipython kernel install --user --name=dl-playground
```

## 六、常见坑与排查

> [!warning] 避坑 1：`uv run` 默认会先执行一次 `uv sync`
> 使用方案 A（`extra` 切换）时，如果之前运行了 `uv sync --extra cu128`，后面直接跑 `uv run python train.py`（漏写 `--extra cu128`），`uv` 会认为当前不需要 `cu128` extra，从而**把刚装好的 CUDA 版 `torch` 卸载掉**。
> 解决办法：要么统一传 `uv run --extra cu128 ...`，要么确认环境已同步后用 `uv run --no-sync python train.py`；如果不需要双版本切换，优先选方案 B。

> [!warning] 避坑 2：漏写 `explicit = true` 导致依赖解析失败或装错旧版
> PyTorch 的 wheel 源里也放了一部分依赖包（如 `numpy`、`pillow` 等）的特定版本。如果 `[[tool.uv.index]]` 没加 `explicit = true`，`uv` 可能会把其他普通包也解析到 PyTorch 源上，引发版本冲突或拉取极旧版本。

- **装完还是 CPU 版**：先打印 `torch.__version__` 看有没有 `+cuXXX` 后缀；若没有，检查 `pyproject.toml` 里的 `marker`（Windows 必须是 `win32`，不是 `windows`）以及是否漏了 `--extra`。
- **驱动版本不够**：若 `torch.__version__` 已有 `+cu128` 但 `torch.cuda.is_available()` 为 `False`，通常是本机 NVIDIA 驱动版本低于所选 CUDA 工具包要求，升级驱动或改用更低版本的 `cuXXX` 索引即可。
- **跨平台 `uv.lock` 提交策略**：`uv.lock` 是跨平台通用锁文件，**应该提交进 Git**；不同机器（Windows 开发机、Linux 训练机）共用同一份 `pyproject.toml` 和 `uv.lock`，各自只同步对应平台的 wheel。
- **网络慢 / 代理问题**：PyTorch CUDA wheel 体积常超过 2 GB，拉取超时可适当调大 `UV_HTTP_TIMEOUT`（例如设为 `300`），或通过 `HTTPS_PROXY` 走稳定网络；不建议把整个默认索引换成不完整镜像，以免缺少特定平台的 `+cuXXX` wheel。

## 相关链接

- [[深度学习首页]]
- [[PyTorch实现线性回归]]
