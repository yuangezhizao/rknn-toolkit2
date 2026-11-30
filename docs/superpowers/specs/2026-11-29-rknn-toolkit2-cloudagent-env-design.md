# RKNN-Toolkit2 — Cloud Agent 环境设计规格

- **日期**：2026-11-29
- **状态**：已落地；V1–V4 本机验证通过，合并前审查与复审无遗留问题；V5、V6 已在下一个 PR 的 Cloud Agent 中核对通过（GitHub Actions CI spec [`2026-11-30-rknn-toolkit2-github-actions-ci-design.md`](2026-11-30-rknn-toolkit2-github-actions-ci-design.md) §2.5）。验证证据与审查记录见 plan。
- **分支**：`pi/cloudagent-env`，起点 `dev` `b25dada`（即上游标签 `v1.6.0`），PR [#1](https://github.com/yuangezhizao/rknn-toolkit2/pull/1)
- **范围来源**：作者要求为本 fork 补充 Cursor Cloud Agent 运行所需的文件。参考：
  - luckfox_pico_lvgl_example（下称 lvgl 仓）PR [#1](https://github.com/yuangezhizao/luckfox_pico_lvgl_example/pull/1)–[#3](https://github.com/yuangezhizao/luckfox_pico_lvgl_example/pull/3)、[#9](https://github.com/yuangezhizao/luckfox_pico_lvgl_example/pull/9)；
  - luckfox_pico_rkmpi_example（下称 rkmpi 仓）[PR #1](https://github.com/yuangezhizao/luckfox_pico_rkmpi_example/pull/1)；
  - luckfox_pico_rknn_example（下称 rknn 例程仓）PR [#1](https://github.com/yuangezhizao/luckfox_pico_rknn_example/pull/1)、[#2](https://github.com/yuangezhizao/luckfox_pico_rknn_example/pull/2)，优先参考它（最新）。
- **参考实现**：rknn 例程仓 [`dev` `2bd2737`](https://github.com/yuangezhizao/luckfox_pico_rknn_example/tree/2bd2737c0d6b4694384385b72b34adf45cd560ba)（PR #2 合入）的 `.cursor/` 6 个文件、根 `AGENTS.md`、`.cursor/AGENTS.md`、`docs/superpowers/AGENTS.md`。其中 `.cursor/` 由 rkmpi 仓移植，最初出自 lvgl 仓。
- **关联计划**：[`../plans/2026-11-29-rknn-toolkit2-cloudagent-env.md`](../plans/2026-11-29-rknn-toolkit2-cloudagent-env.md)

---

## 1. 概述与目标

本仓是 [airockchip/rknn-toolkit2](https://github.com/airockchip/rknn-toolkit2) 的 fork，`dev` 固定在上游标签 `v1.6.0`。原因是 Luckfox Pico（RV1103 / RV1106）固件的 `librknnmrt` 是 1.6.0，只能加载 1.6.0 及更早的 toolkit 转出的模型（rknn 例程仓 [`scripts/luckfox_onnx_to_rknn/AGENTS.md`](https://github.com/yuangezhizao/luckfox_pico_rknn_example/blob/2bd2737c0d6b4694384385b72b34adf45cd560ba/scripts/luckfox_onnx_to_rknn/AGENTS.md)）。1.6.0 的 whl 只到 cp311，而作者的环境与 Cloud Agent 默认镜像都是 Ubuntu 24.04（Python 3.12），装不上。

目标：

1. 让 Cloud Agent 开箱即可用 RKNN-Toolkit2 1.6.0 做模型转换、量化与模拟器推理，作为 rknn 例程仓的模型转换环境（Q2）。
2. 把 rknn 例程仓的 Cloud Agent 环境移植过来：两份 Dockerfile、`environment.json`、`install.sh`、`start.sh`、三份 `AGENTS.md`（§3）。
3. 不改上游的文件（源码、whl、文档、示例），只新增文件，以后可以把 `dev` rebase 到新标签（Q1）。
4. Tailscale 主机名区分项目：`cursor-agent-for-rknn-toolkit2-<bcId 前 8 位>`。

**不在本规格范围**：CI 与 `rknpu2` 示例的交叉编译（下一个 PR，Q3、Q5）；`rknn_toolkit_lite2`（§2.6）；修改 rknn 例程仓（§7）。

## 2. 背景

### 2.1 本仓现状与分支（2026-11-29）

- **remote**：`origin` 为 `yuangezhizao/rknn-toolkit2`；`upstream` 为 `airockchip/rknn-toolkit2`，即维护中的地址。旧址 `rockchip-linux/rknn-toolkit2` 只到 `v1.6.0`，两边的 `v1.6.0` 都指向 `b25dadac`。
- **分支**：
  - `master` 跟随上游（= `v2.5.0`）。
  - `v1.5.2` 是上游已有、与标签同名的分支。
  - `dev` 由 `v1.6.0` 标签创建，已推送并设为 GitHub 默认分支（Q1）。
- **体积**：`.git` 4.4 GB（各版本的 whl 与示例模型）。`v1.6.0` 的文件树 1.5 GB：`rknpu2/` 881 MB、`rknn-toolkit2/` 560 MB、`rknn_toolkit_lite2/` 55 MB、`doc/` 31 MB。作者接受每次完整克隆（Q5）。
- **组成**：
  - `rknn-toolkit2/`：PC 端 x86_64 的 whl（cp36–cp311）、`requirements_cp3x-1.6.0.txt`、示例、Ubuntu 20.04 的 Dockerfile。
  - `rknn_toolkit_lite2/`：板端 aarch64 的 whl。
  - `rknpu2/`：板端 runtime（`librknnmrt`、`librknnrt`、`rknn_server`）与 C 示例。
  - `doc/`：1.6.0 的 PDF。
- **上游声明的环境**：README 为 Ubuntu 18.04 + Python 3.6/3.7、20.04 + 3.8/3.9、22.04 + 3.10/3.11。
- **Agent 文件**：无 `.cursor/`、`AGENTS.md`、`docs/`、`.github/`、`.gitignore`。

```mermaid
gitGraph
  commit id: "…"
  commit id: "b25dada" tag: "v1.6.0"
  branch dev
  checkout dev
  commit id: "本 PR（只新增文件）"
  checkout main
  commit id: "a8dd54d" tag: "v2.3.0"
  commit id: "2c72317" tag: "v2.5.0"
```

图中 `main` 即本仓的 `master`，只同步上游、不提交。`dev` 的改动只新增文件，以后 runtime 升级到 2.x 时可整体 rebase 到新标签，或另开分支（Q1）。

### 2.2 参考实现：rknn 例程仓 `dev` 的 Cloud Agent 文件

| 文件 | rknn 例程仓 | 本仓处理 |
|---|---|---|
| `.cursor/environment.json` | 与 rkmpi、lvgl 仓逐字相同 | 逐字复用 |
| `.cursor/install.sh` | 同上：grilling 技能 + `openssh-server` + host key | 逐字复用（Q6） |
| `.cursor/start.sh` | 只差 `repo_slug` | 只改 `repo_slug="rknn-toolkit2"` |
| `.cursor/Dockerfile`、`Dockerfile.luckfox_pico` | 非注释行与 rkmpi 仓相同；文档检查组已启用，三组注释 | 以它为底，增加 Python 3.11 与 toolkit（Q6、Q8） |
| `.cursor/AGENTS.md`、根 `AGENTS.md`、`docs/superpowers/AGENTS.md` | 三份 | 结构照搬，内容按本仓改写（§3.5） |
| `.github/`、`tests/tools/docs/` | PR #2 | 下一个 PR（Q5） |

- rknn 例程仓 PR #1 合入后的环境已在 Cloud Agent 中验证（V5、V6，见其 [CI spec](https://github.com/yuangezhizao/luckfox_pico_rknn_example/blob/2bd2737c0d6b4694384385b72b34adf45cd560ba/docs/superpowers/specs/2026-11-28-rknn-example-github-actions-ci-design.md) §2.4）；该仓 PR #2 对 `.cursor/` 的两份 Dockerfile 只改了注释。
- `start.sh` 的 Codex 安全审查意见（1054 / 1055 经 Serve 暴露）已按既定取舍回复，本仓沿用。

### 2.3 1.6.0 的 whl 能否修改或重新编译（作者在 Q3 中追问）

结论：不能。能做的是「在 Ubuntu 24.04 上运行 1.6.0」，即另装 Python 3.11、whl 原样安装（§2.4）。

拆开 `rknn_toolkit2-1.6.0+81f21f4d-cp311-cp311-linux_x86_64.whl`（38.7 MB）：

| 内容 | 数量 | 说明 |
|---|---|---|
| `*.cpython-311-x86_64-linux-gnu.so` | 359 | 由 Cython 3.0.3 把 Python 源码编译成的扩展模块（字符串中有 `_cython_3_0_3`），绑定 CPython 3.11 的 ABI |
| `rknn/api/lib/linux-x86_64/cp311/librknnc.so` | 1 | RKNN 编译器，C++ + pybind11，按 Python 版本分目录 |
| `librknn_api.so`、`libcpputils2.so`、caffe 等 | 若干 | 原生库，与 Python 版本无关；最高需要 `GLIBC_2.34`，Ubuntu 24.04（2.39）满足 |
| `.py` | 25 | 只有 `rknn/api/rknn.py` 与各级 `__init__.py`、protobuf 生成文件 |
| 板端 runtime | 3 | `armhf-uclibc/librknnmrt.so` 等，供连板推理推送到板上 |

- **`.so` 拿不到源码**：
  - 编译前的 `.py`、`.pyx` 与 `librknnc` 的 C++ 源码都在 Rockchip 内部，两个公开仓库只发布二进制；whl 版本中的 `81f21f4d` 是内部提交号。
  - [rockchip-linux/rknn-toolkit2#290](https://github.com/rockchip-linux/rknn-toolkit2/issues/290) 有人求源码以自行打 3.12 的包，Rockchip 未回应；官方从 2.2.0 起才发布 cp312（[CHANGELOG](https://github.com/airockchip/rknn-toolkit2/blob/master/CHANGELOG.md)）。
  - 本仓 `LICENSE` 允许以二进制形式再分发。
- **不能改名或重新打包**：Cython 扩展按解释器版本编译，改 tag 后在 3.12 上仍导入失败。
- **依赖也没有 cp312**：whl 的 `Requires-Dist` 固定 `torch==1.13.1`、`tensorflow==2.14.0`、`onnxruntime==1.16.0`、`onnx==1.14.1`、`onnxoptimizer==0.3.8`，PyPI 上这五个版本都没有 cp312 的 wheel（2026-11-29 查询）。即使有 1.6.0 的源码，也要连同依赖一起升级，转换结果与已入库模型是否一致还要重新验证。
- **作者的设想**：「产物放在 CI 结果或 release，不入库」可以落到「预装好 toolkit 的镜像或 venv」上，列为后续（§7）。

### 2.4 实测：Ubuntu 24.04 上用 uv 安装 1.6.0（2026-11-29）

在当前 VM（pi，Ubuntu 24.04.4，Python 3.12.3，无 `pip`、`venv`）以临时目录的 uv 0.13.10 实测：

| 步骤 | 结果 |
|---|---|
| `uv python install 3.11` | python-build-standalone 的 CPython 3.11.18，95 MB，不需要 apt 或 PPA |
| 只按 `requirements_cp311-1.6.0.txt` + whl 安装 | 装上了，venv 5.4 GB，但不能用（见下） |
| 约束 `numpy<2`、`setuptools<81`，`torch==1.13.1+cpu` 取自 PyTorch 的 CPU 索引 | 成功，venv 2.8 GB；`numpy` 1.26.4、`setuptools` 80.10.2；`RKNN()` 正常 |
| 用 rknn 例程仓的 `convert.py` 转换 `yolov5.onnx`（量化，`rv1103`） | 7 秒完成，产物头部 `"version":"1.6.0+81f21f4d"` |
| 上游 `examples/onnx/yolov5/test.py`（改为 `rv1106`）构建并在模拟器推理 | 检出 4 个 person、1 个 bus，与上游示例的结果图一致 |

各步的细节：

- **不加约束**：解析出 `numpy` 2.4.6 与 4 个 `nvidia-*-cu11`（`torch` 1.13.1 在 PyPI 上带 CUDA 依赖）；`RKNN()` 报 `No module named 'pkg_resources'`（uv 的 venv 不带 setuptools）。
- **加约束**：只剩 `pkg_resources` 的弃用告警。告警原文建议「pin to Setuptools<81」，初稿的 `<81` 由此而来，实际上限见 §2.4.1。
- **转换产物**：大小与入库的 `yolov5.rknn` 只差 4 字节，原因未查；`rv1103` 与 `rv1106` 等长，不是这一字段造成的。另外，入库的是 `rv1106`，与脚本中的 `rv1103` 不一致，见 §7。

要点：

- 必须约束 `numpy` 与 `setuptools`（§2.4.1）。
- CPU 版 torch 省下约 2.6 GB，模拟器与转换都不用 GPU。
- `opencv-python` 需要系统的 `libGL.so.1`，`ubuntu:24.04` 与 `luckfox_pico:1.0` 都没有，缺少时转换报 `ImportError: libGL.so.1`。所以镜像要装 `libgl1`，`ubuntu:24.04` 还要装 `libglib2.0-0t64`。

#### 2.4.1 两条约束的依据（作者在 Q7 中追问）

- **`numpy<=1.26.4`**：
  - `onnxruntime` 1.16.0、`torch` 1.13.1 等扩展模块按 NumPy 1.x 的 ABI 编译。只装 numpy 2.4.6 时 `RKNN()` 能创建，但 `build()` 导入 `onnxruntime` 时报 NumPy 自己的提示「A module that was compiled using NumPy 1.x cannot be run in NumPy 2.4.6 … downgrade to 'numpy<2'」与 `_ARRAY_API not found`，随后段错误（转换与模拟器都是 rc 139）。
  - Rockchip 自己从 2.2.0 起在 `requirements_cp3x` 中加了 `numpy<=1.26.4`（`v2.2.0`–`v2.5.0` 都有）；1.6.0 发布时 NumPy 2 还没有出，所以没写。本仓沿用 Rockchip 的写法，1.26.4 也就是 1.x 的最后一个版本。
- **`setuptools<82`**：
  - `rknn/api/rknn_base` 在 `RKNN()` 中 `import pkg_resources`。setuptools [v82.0.0](https://setuptools.pypa.io/en/latest/history.html)（2026-02-08）「`pkg_resources` has been removed」。
  - 实测 80.10.2、81.0.0 可用，82.0.0 起 `No module named 'pkg_resources'`。初稿写的 `<81` 来自 80.x 的弃用告警，过于保守。
  - uv 的 venv 不带 setuptools，要显式安装；conda 环境自带 setuptools 84.2.1，同样不能用（§2.9）。
- **能不能用前一个小版本**：约束只是上限，解析结果正是上限之前的最后一个版本（numpy 1.26.4、setuptools 81.0.0）。其余依赖是否固定到确切版本见 Q7（作者选择不锁，需要时加 `--exclude-newer`）。

### 2.5 运行时是否要求模型头部的 toolkit 版本一致（作者在 Q3 中追问）

结论：不要求一致。`librknnmrt` 1.6.0 中与版本有关的检查（`strings` 所得）：

- **模型格式版本**：不兼容时报 `incompatible model version`，这就是 2.x 转出的模型在 1.6.0 上无法加载的原因（rknn 例程仓 spec §2.7）。
- **toolkit 版本字符串**：只要求 `toolkit_version` 能解析，随后打印在 `RKNN Model Information: version: %d, toolkit version: %s, …` 中，不比较。
- **内核驱动版本**：低于要求时报 `Mismatch driver version`。

旁证：1.6.0 SDK 自带的 RV1106 示例模型分别由 toolkit `1.2.2-source_code`（mobilenet）与 `1.5.2-source_code`（yolov5）转出，与 runtime 的 1.6.0 并不相同；上游 `v2.5.0` 仍附带同一个 1.5.2 的 yolov5 模型。所以自行编译的 toolkit（假如可行）只要生成同一格式版本的模型就能加载；本节未在真机验证。

### 2.6 `rknn_toolkit_lite2` 与 aarch64（作者在 Q3 中追问）

- **lite2 是什么**：aarch64 即 64 位 ARM。lite2 是在**板子上**用 Python 调用 NPU 的包，1.6.0 的示例模型只有 RK3562、RK3566/RK3568、RK3588（Cortex-A55/A76，跑 64 位 Debian 或 Ubuntu）。
- **与 Luckfox Pico 无关**：RV1103 / RV1106 是 32 位 Cortex-A7，内存 64–256 MB，跑 Buildroot，没有 lite2；Luckfox Pico 只能用 C API（`librknnmrt`）。
- **在 x86 上用 qemu 运行**：`qemu-user-static` 可以在 x86 上运行 aarch64 的 Python 并导入 lite2，但推理要打开板上的 NPU 设备，模拟器中 `init_runtime` 必然失败（推断，未实测）。x86 上的模拟器推理用 PC 端的 `rknn-toolkit2` 即可（§2.4）。
- lite2 对本仓目标没有用处，不纳入环境。

### 2.7 `rknpu2` 示例与 rknn 例程仓（作者在 Q3 中追问）

结论：不完全一致，两者是不同性质的示例。

| 方面 | 本仓 `rknpu2/examples/RV1106_RV1103/`（`rknn_yolov5_demo`、`rknn_mobilenet_demo`） | rknn 例程仓 `example/` |
|---|---|---|
| 输入输出 | 读图片文件、结果写图片或打印 | 摄像头 + RGB / SPI 屏 |
| 依赖 | 只有 `librknnmrt`（uClibc），不用 OpenCV | OpenCV-Mobile、librga、屏驱动 |
| libc 与工具链 | 只有 uClibc，`RK_RV1106_TOOLCHAIN` | glibc 与 uClibc，`GLIBC_COMPILER` / `LUCKFOX_SDK_PATH` |
| 模型 | 1.2.2 / 1.5.2 转出 | 1.6.0 转出 |
| 代码 | `postprocess.cc` 从第 15 行起不同，`main.cc` 的 diff 579 行 | — |

- **runtime**：本仓 `rknpu2/runtime/…/armhf-uclibc/librknnmrt.so` 与 rknn 例程仓 `lib/uclibc/librknnmrt.so` 逐字节相同（SHA-256 `675525b7…`，构建于 2023-12-13）。rknn 例程仓的 glibc 版（2024-08-20 构建）不在本仓：1.6.0 的 `armhf` 目录只有给 RK356x 32 位系统用的 `librknnrt.so`。
- **其余示例**：`rknpu2/examples/` 的其余示例面向 RK3562 / RK356x / RK3588 的 Linux（aarch64、armhf）与 Android。
- 作者决定在下一个 PR 加入交叉编译（Q3）；具体做哪些示例与平台，在该 PR 中讨论。

### 2.8 Conda 是否收费，与 uv 的比较（作者在 Q4 中追问）

- **conda 本身免费**：conda 包管理器开源，conda-forge 频道免费；[Miniforge](https://github.com/conda-forge/miniforge) 只用 conda-forge，对所有人免费（[Anaconda 2024-09 的说明](https://www.anaconda.com/blog/update-on-anacondas-terms-of-service-for-academia-and-research)）。
- **收费的是 Anaconda 的 `defaults` 频道**（repo.anaconda.com，Anaconda Distribution 与 Miniconda 默认使用）：
  - 按现行 [Terms of Service](https://www.anaconda.com/legal/terms/terms-of-service) §1，个人非商业、学术机构、非营利、200 人及以下的企业免费，超过 200 人的企业要买 Business Plan。
  - 作者个人使用不收费，但「装 Miniconda 就默认走 `defaults`」这一点容易在公司环境中踩坑。
- rknn 例程仓 `scripts/luckfox_onnx_to_rknn/README_CN.md` 写的是 Conda + Python 3.8，只是上游文档的写法，不约束本仓环境。

| 方面 | uv | Miniforge |
|---|---|---|
| Python 来源 | python-build-standalone，可锁定补丁版本（3.11.18） | conda-forge |
| 安装 whl 与 PyPI 依赖 | 原生（`uv pip`） | conda 环境中再用 pip，混用两个解析器 |
| 体积与速度 | 单个二进制；§2.4 的 Python 95 MB | 安装器约 80 MB，base 环境数百 MB |
| 在 Docker 与 CI 中 | 官方镜像可 `COPY --from`，[setup-uv](https://github.com/astral-sh/setup-uv) | 需要 `conda init` 或 `conda run` |
| 作者习惯 | 是 | 文档中出现 |

### 2.9 实测：Miniconda、Miniforge 与 uv 的对比（作者在 Q4 中要求，2026-11-29）

作者认为 conda 的好处是「机器学习包的版本不必自己管」，要求在当前环境实测后再选。

- **方法**：当前 VM 按 rknn 例程仓 PR #1 plan 附录 A.2 临时安装 Docker，每种做法在干净的容器中从零开始（不共享缓存），再跑同一个冒烟：用 rknn 例程仓 `convert.py` 转换 yolov5、上游 yolov5 示例在模拟器推理。
- **容器**：均为 `ubuntu:24.04`，先 apt 安装 `libgl1`、`libglib2.0-0`（§2.4；24.04 上它由 `libglib2.0-0t64` 提供，apt 自动选用）。

| 做法 | 结果 |
|---|---|
| Miniconda（`defaults`），按 README：`conda create python=3.11` 后 `pip install -r requirements` 与 whl | ❌ 能装上，不能用 |
| Miniforge（conda-forge），同上 | ❌ 同上 |
| Miniconda，依赖交给 conda：`conda create python=3.11 pytorch=1.13.1 tensorflow=2.14.0 onnx=1.14.1 onnxruntime=1.16.0 onnxoptimizer=0.3.8 protobuf=3.20.3 …` | ❌ 建不出环境 |
| Miniforge，同上 | ❌ 建不出环境 |
| Miniforge + pip，加 §2.4.1 的约束与 CPU 版 torch | ✅ 66 秒，共 3.9 GB（环境 3.2 GB） |
| uv，加同样的约束与 CPU 版 torch（`ubuntu:24.04`） | ✅ 18 秒，venv 2.8 GB + Python 90 MB |

各做法的细节：

- **Miniconda + pip**：conda 26.9.4；非交互 `conda create` 先报 `CondaToSNonInteractiveError`，要 `conda tos accept` 两个频道才继续；126 秒，共 7.1 GB（环境 5.8 GB，含 4 个 `nvidia-*`）。装出 numpy 2.4.6、setuptools 84.2.1，转换与模拟器都报 `No module named 'pkg_resources'`。
- **Miniforge + pip**：94–122 秒，共 6.4 GB（环境 5.7 GB），问题同上。
- **Miniconda 交给 conda**：`PackagesNotFoundInChannelsError`，`defaults` 没有 `onnx` 1.14.1、`onnxoptimizer` 0.3.8、`onnxruntime` 1.16.0、`tensorflow` 2.14.0。
- **Miniforge 交给 conda**：求解失败。conda-forge 没有 `onnxoptimizer` 0.3.8；`protobuf` 3.20.3 与 `onnx` 1.14.1（要 libprotobuf 4.23–4.24）冲突；`pytorch` 1.13.1 要 libprotobuf 3.21 或 CUDA。

结论：

- **conda 替不了版本管理**：toolkit 1.6.0 固定的依赖版本在 `defaults` 与 conda-forge 上都组不成环境，只能让 conda 提供 Python、其余交给 pip。pip 与 uv 面对的是同一份依赖声明，结果一样：不加约束都会装出不能用的环境，加了约束都能用。
- **结果相同**：两种可用做法的产物大小相同（7,589,755 字节），模拟器输出相同（§2.10 中可用的三种也是）。
- **uv 更好**：更快（18 秒对 66 秒）、更小（约 2.9 GB 对 3.9 GB），不需要接受 Anaconda 的服务条款；作者「习惯自己控制全部包的版本」可以用 uv 的约束与 `--exclude-newer` 做到（Q7）。

### 2.10 `luckfox_pico:1.0` 中的 Python（作者在 Q8 中要求）

备选镜像 `luckfoxtech/luckfox_pico:1.0`（锁定 digest `915d4458…`）是 Ubuntu 22.04.3，glibc 2.35。FROM 自带 `python3.10` 3.10.12（经 rknn 例程仓的 apt 层后也是 3.10.12）与 `libglib2.0-0`，没有 `python3-pip`、`python3-venv`、`libgl1`。下列做法在该镜像中实测（同 §2.9 的冒烟）：

| 做法 | 安装 | 结果 |
|---|---|---|
| uv 装 CPython 3.11.18，用 cp311 的 whl（与 `.cursor/Dockerfile` 相同） | 17 秒，venv 2.8 GB + Python 90 MB | ✅ tensorflow 2.14.0 |
| uv 以 FROM 自带的 `/usr/bin/python3.10` 建 venv，用 cp310 的 whl | 14 秒，venv 2.6 GB；不需要 `python3-venv` | ✅ 但依赖不同（见下） |
| 不用 uv：apt 装 `python3-pip`、`python3-venv`（13 秒），`python3 -m venv` 后按 README 用 pip 安装 cp310 的 requirements 与 whl | pip 22.0.2，venv 自带 setuptools 59.6.0；95 秒，venv 5.3 GB（含 4 个 `nvidia-*`） | ❌ numpy 2.2.6，转换与模拟器段错误（同 §2.4.1） |
| 同上，pip 加 §2.4.1 的约束与 CPU 版 torch | 57 秒，venv 2.7 GB | ✅ |

- **cp310 的依赖不同**：`requirements_cp310` 固定 `tensorflow==2.8.0`，且没有 cp311 的 `Pillow>=10.0.1`，其余相同。
- **结论**（作者在 Q9 中要求实测自带的 Python）：自带的 3.10 能装上 1.6.0，pip 或 uv 都行，但与 §2.9 一样必须加 `numpy` 约束。venv 自带的 setuptools 59.6.0 有 `pkg_resources`，所以这里只差 numpy 一条。代价是 tensorflow 为 2.8.0，与 `.cursor/Dockerfile` 的 2.14.0 不同，两份镜像的依赖集合不再相同。

## 3. 设计（以 §8 QA 结论为准）

### 3.1 是否建议补充

建议，且比例程仓更有必要：

- **默认镜像装不上**：本仓的核心用途就是运行 toolkit，而默认镜像（Python 3.12）根本装不上 1.6.0；不配置时每个 Agent 都要现装约 3 GB 的依赖，还要知道 §2.4 的两条约束。
- **复用约定**：与 rknn 例程仓同构后，Secrets、Tailscale 主机名规则、SSH 接入、提交与 GitHub 约定直接复用。
- **不影响 rebase**：只新增文件（`.cursor/`、`AGENTS.md`、`docs/`），不碰上游文件，rebase 到新标签时不会冲突。

### 3.2 文件清单

| 文件 | 来源 | 处理 |
|---|---|---|
| `.cursor/environment.json` | rknn 例程仓 | 逐字复用 |
| `.cursor/install.sh` | rknn 例程仓 | 逐字复用（toolkit 装在镜像中，Q6） |
| `.cursor/start.sh` | rknn 例程仓 | 只改 `repo_slug`；主机名 `cursor-agent-for-rknn-toolkit2-xxxxxxxx` 39 字节 |
| `.cursor/Dockerfile`、`Dockerfile.luckfox_pico` | rknn 例程仓 | 以它为底，原有的非注释行不变（Q8）；新增 toolkit 运行库的 apt 组、uv、Python 3.11 与 toolkit 层（§3.3） |
| 三份 `AGENTS.md` | rknn 例程仓 | 改写为本仓（§3.5） |
| `docs/superpowers/` | 新增 | 本 spec 与 plan |

### 3.3 Python 3.11 与 toolkit 的安装（Q4、Q6、Q7、Q9–Q13）

两份 Dockerfile 用同一段写法，只有 apt 包名因 FROM 不同：

```mermaid
flowchart TB
  A["apt：原有分组不变<br/>+ 新组「toolkit 运行库」：libgl1<br/>（ubuntu:24.04 另加 libglib2.0-0t64）"] --> T["toolkit 层（root）<br/>COPY --from=ghcr.io/astral-sh/uv:0.13.10@sha256:a3ea1357… → /usr/local/bin/uv、uvx<br/>uv python install 3.11 → /opt/uv/python<br/>（链接 /usr/local/bin/python3.11）<br/>uv venv → /opt/rknn-toolkit2/venv<br/>torch==1.13.1+cpu（PyTorch CPU 索引，--no-deps）<br/>whl（curl + sha256sum -c）+ numpy<=1.26.4 + setuptools<82（PyPI）<br/>两条安装都 --no-build（只装 wheel）<br/>uv pip check"]
  T --> O["Tailscale、sudoers、safe.directory（原有）"]
  O --> S["USER ubuntu（原有的末行）"]
```

- **uv（Q11）**：
  - 取官方镜像 `ghcr.io/astral-sh/uv:0.13.10`（2026-11-24 发布的最新版），与 FROM 一样同时锁定 tag 与 index digest：uv 在本层以 root 执行，它的完整性比版本变化要紧（Q11 的追问，起因是 Codex Security Review）。
  - 注释写明 uv 的更新方法与 Python 的锁定方法。
- **Python（Q11、Q13）**：
  - 写 `3.11` 不锁补丁版本，与 Q7「依赖不锁、需要时再锁」一致。两份镜像相同（Q9：tensorflow 用 cp311 的 2.14.0，高于 cp310 的 2.8.0）。
  - `UV_PYTHON_INSTALL_DIR=/opt/uv/python`（Q13），`UV_PYTHON_BIN_DIR=/usr/local/bin`。`uv python install` 默认把 `python3.11` 链接写到当前用户的 `~/.local/bin`；root 安装时即 `/root/.local/bin`，而 `/root` 为 700，`ubuntu` 无权访问，也不在 PATH。改写到 `/usr/local/bin` 后所有用户都有一个系统级的 `python3.11`（§8 Q11）。
  - 它是不带 toolkit 的裸解释器，toolkit 仍只用 venv；系统的 `python3` 不受影响。
- **whl**：`curl` 本 fork（`yuangezhizao/rknn-toolkit2`）固定提交 `b25dadac` 的 raw 地址，`sha256sum -c` 核对 `f1542483…` 后安装、删除。不从构建上下文 `COPY`：rknn 例程仓 CI 的构建上下文是 `.cursor`，而 `environment.json` 的是仓库根目录（§8 Q7）。
- **依赖（Q7 选 A）**：
  - 只约束 `numpy<=1.26.4`、`setuptools<82`（§2.4.1），其余按 whl 的 `Requires-Dist` 从 PyPI 解析。
  - `torch` 单独一步从 PyTorch 的 CPU 索引以 `--no-deps` 安装；之后只用 PyPI 解析其余依赖，并补上 torch 的 `typing-extensions`。与 whl 合成一条命令时，PyTorch 索引会提供 15 个包的旧版本（§8 Q7 的追问）。
  - 末尾 `uv pip check` 确认依赖齐全。
  - 两条安装都加 `--no-build`，只装 wheel、不从 sdist 构建，避免 sdist 的构建后端在以 root 运行的安装中执行代码；它不固定版本，与「依赖不锁」不冲突（§8 Q7 的追问）。
  - 注释写明：要固定全部版本时加 `--exclude-newer <RFC 3339 时刻>`（§8 Q7 的实测），作者需要时再加。
- **位置与属主（Q10、Q12、Q13）**：
  - Python 在 `/opt/uv/python`，venv 在 `/opt/rknn-toolkit2/venv`（路径一览见 §3.4）。以 root 安装，在 apt 层之后、Tailscale 层之前，属主 root、对 `ubuntu` 只读；Dockerfile 仍以 `USER ubuntu` 结尾，结构与另外三个仓一致。
  - venv 不进 PATH，系统 `python3` 不变。
  - Agent 要往 venv 加调试用的包时用 `sudo -n /usr/local/bin/uv pip install --python /opt/rknn-toolkit2/venv …`（uv 建的 venv 没有 pip，`python -m pip` 不可用），根 `AGENTS.md` 写明。
  - 改动 apt 层会让 toolkit 层重装（约 3 GB 下载），apt 改动频繁时改为多阶段构建（§8 Q12）。
- **缓存**：`UV_NO_CACHE=1`，不把下载缓存留在镜像中。
- **构建期环境变量不持久化**：`UV_PYTHON_INSTALL_DIR` 等只写在该 `RUN` 中，不用 `ENV`。Agent 以 `ubuntu` 运行 `uv python install` 时仍装到自己的 `~/.local/share/uv/python`，不会去写属主为 root 的 `/opt/uv/python` 而失败。

### 3.4 路径一览

| 位置 | 内容 | 来源 | 属主 |
|---|---|---|---|
| 仓库 `.cursor/` | `environment.json`、`install.sh`、`start.sh`、`Dockerfile`、`Dockerfile.luckfox_pico`、`AGENTS.md` | 本 PR | — |
| 仓库根目录 | `AGENTS.md` | 本 PR | — |
| 仓库 `docs/superpowers/` | `AGENTS.md`、`specs/`、`plans/` | 本 PR | — |
| `/usr/local/bin/uv`、`/usr/local/bin/uvx` | uv | Dockerfile（`COPY --from`） | root |
| `/opt/uv/python/` | CPython 3.11.x 与小版本链接目录 `cpython-3.11-linux-x86_64-gnu`（带 `EXTERNALLY-MANAGED`，不能直接装包） | Dockerfile（Q11、Q13） | root |
| `/usr/local/bin/python3.11` | 指向上一行的系统级解释器，不带 toolkit | Dockerfile（Q11） | root |
| `/opt/rknn-toolkit2/venv/` | toolkit 1.6.0 与全部依赖，入口 `bin/python`；不进 PATH | Dockerfile（Q6、Q10、Q12） | root，`ubuntu` 只读 |
| `/usr/bin/python3` | 系统 Python（`ubuntu:24.04` 由 apt 层带入 3.12，`luckfox_pico:1.0` 为 3.10），供文档检查等脚本 | 原有 | root |
| `$HOME/.cursor/skills/grilling/` | grilling 技能 | `install.sh`（原有） | `ubuntu` |
| `/etc/ssh/`、`/etc/sudoers.d/ubuntu` 等 | host key、sshd 配置、免密 sudo、Tailscale 运行文件 | `install.sh`、`start.sh`、Dockerfile（原有） | root |

- `/opt` 在两个 FROM 中为空；Cloud Agent 的 VM 中平台另有 `/opt/cursor`、`/opt/google`（Q10），与上表不冲突。
- whl 只在构建时临时下载，安装后删除；镜像中不留 uv 缓存。

### 3.5 三份 `AGENTS.md`

以 rknn 例程仓的三份为底：

- **根 `AGENTS.md`**，不超过 8 KiB：
  - 例程仓的「项目与构建」换成「项目」与「使用 toolkit」两节，其余结构不变。
  - 项目：上游 fork、`dev` 固定于 `v1.6.0` 的原因、分支规则（`master` 只同步上游、`dev` 只新增文件）、上游各目录的定位。
  - 使用 toolkit：venv 位置、示例的 `target_platform`、不能 `pip install rknn-toolkit2`、其他环境自行安装时的两条约束。
  - 测试与检查；去向表。
  - 提交约定与 `Cursor Cloud specific instructions` 照搬，`gh pr create` 改为 `-R yuangezhizao/rknn-toolkit2 --base dev`。
- **`.cursor/AGENTS.md`**：主机名、注释组、toolkit 层的说明，「CI」一条改为「本仓暂无 CI」。
- **`docs/superpowers/AGENTS.md`**：照搬，「检查」一条改为临时克隆 rknn 例程仓运行其 `check-headings.py`，脚本随 CI PR 入库（同 rknn 例程仓 PR #1）。

### 3.6 不做的事

- 不改上游的任何文件，新增的文件只放在 `.cursor/`、`docs/` 与根目录的 `AGENTS.md`。
- 不做 CI、交叉编译、文档检查脚本入库（下一个 PR）；不装 `rknn_toolkit_lite2`。

## 4. 验证

本 PR 在当前 VM（pi，需临时安装 Docker）完成 V1–V4；V5、V6 由作者在下一个 PR 的 Cloud Agent 中核对（同 rknn 例程仓 PR #1）。

| 编号 | 验证 | 方式 |
|---|---|---|
| V1 | 静态检查 | 见下方 V1 的各项 |
| V2 | 镜像 | 见下方 V2 的各项 |
| V3 | toolkit | 见下方 V3 的各项 |
| V4 | `install.sh` | 连续运行两次，退出码 0，host key 不变，grilling 属主 `ubuntu` |

V1 静态检查：

- `environment.json` 与 rknn 例程仓逐字比对，`install.sh`、`start.sh` 只差预期部分；Dockerfile 去掉注释与新增层后无差异。
- ShellCheck 0 条；spec、plan 文档检查 0 处；根 `AGENTS.md` ≤ 8,192 字节。
- 上游文件无改动（`git diff --stat dev` 只有新增）。

V2 镜像：

- `docker build --check` 无告警，两份镜像构建成功；默认用户 `ubuntu`、`sudo -n` 可用。
- `libgl1` 等新增包在、注释掉的包不在。
- `/opt/uv/python`、`/opt/rknn-toolkit2` 属主 root、`ubuntu` 可读可执行不可写（路径与 §3.4 一致）；`/usr/local/bin/python3.11` 指向 `/opt/uv/python`、`ubuntu` 可执行，`python3` 仍为系统版本。
- toolkit 层末尾 `uv pip check` 通过，两条安装都 `--no-build` 且构建日志中没有 `Built` 行；记录体积与各层大小。

V3 toolkit，在两份镜像中以 `ubuntu` 身份：

- Python 3.11.x，`RKNN()` 正常、版本 `1.6.0+81f21f4d`，`numpy` 1.26.4、`torch` 为 `+cpu`、无 `nvidia-*`。
- 按 rknn 例程仓 README 转换其 3 个 ONNX 模型，与入库模型比较大小与头部；上游 yolov5 示例的模拟器结果与 §2.4 相同。
- 系统 `python3` 与 `python3-markdown-it` 不受影响；仓库只读挂载，工作区无改动。

## 5. 提交与 PR

- 分支 `pi/cloudagent-env`，PR 指向 fork 的 `dev`，开发期为草稿；先推送 spec、plan，作者审阅后再实施。
- 提交按改动对象拆分为 5 个：Dockerfile、JSON 与脚本、根与 `.cursor/` 的 `AGENTS.md`、spec 与 plan 的格式规则、spec 与 plan。spec 与 plan 放在最后一个提交，开发期最先推送，最终用 rebase 移到末尾；作者审阅后的修订也以 fixup 或 amend 并入对应提交。
- 提交作者与提交者均为 `Cursor Agent <cursoragent@cursor.com>`，带签名；rebase 保留 author time。
- 合并前精简 plan，只保留未入库的内容。
- 合并前由作者要求做并行的只读审查，修正后针对修改再审，直到没有 Critical 与 Important 遗留（合并门槛，各轮记录见 plan §5.5）。

## 6. 风险

- **合并前不要启动 Cloud Agent**：在 Cursor 中为本 fork 首次启动 Cloud Agent 会创建 saved environment；此时 `dev` 上还没有 `.cursor/environment.json`，location 会是 None。
- **镜像变大**：体积增加约 3 GB（toolkit 层 2.94 GB，活动镜像共 4.14 GB），Environment Build 与以后 CI 拉取镜像变慢。
- **whl 的下载地址**：取自本 fork 的 raw 地址。fork 改为私有、删除或 GitHub raw 不可达时，构建在下载这一步失败；SHA-256 与上游相同，必要时换回 `airockchip/rknn-toolkit2` 的同一提交即可。
- **依赖漂移**：依赖只固定了 whl 声明的几项与两条约束，其余（如 `scipy`、`opencv-python`）随 PyPI 变化（Q7 选 A）。Environment Build 与以后 CI 的月度无缓存重建都可能装出新的组合，甚至出现新的不兼容；§2.4.1 的两条约束就是这样来的。出现时按 Dockerfile 注释加 `--exclude-newer`。
- **供应链**：依赖不锁时，某个依赖的发布者被攻破，重建就会装进恶意版本，其代码在 `import` 时或经 `.pth` 文件运行。作者已接受（Q7 的追问）；Codex Security Review 的[评论线程](https://github.com/yuangezhizao/rknn-toolkit2/pull/1#discussion_r4732365953)保留未解决，作为已知风险的记录。`--no-build` 只去掉了 sdist 在安装时执行代码这一途径。
- **`--no-build` 的代价**：以后某个依赖的新版本只发布 sdist 时，构建会报 `has no usable wheels` 而失败；处理方法见 Dockerfile 注释（把该包固定到有 wheel 的版本，或去掉 `--no-build`）。
- **克隆耗时**：完整克隆 4.4 GB，Build 与 Agent 启动的克隆时间较长（作者接受，Q5）。
- **不会自动更新**：uv 锁定后不会自动更新，要用新版 uv 时手动改两份 Dockerfile 的版本与 digest（Q11）。Tailscale 的 apt 源仍不锁版本，沿用另外三个仓库的取舍，靠 apt 源的签名校验。

## 7. 后续

```mermaid
flowchart LR
  P1["本 PR<br/>Cloud Agent 环境 + toolkit 1.6.0"] --> P2["CI：镜像构建、转换与模拟器冒烟<br/>+ rknpu2 示例交叉编译<br/>+ 文档检查"]
  P2 --> P3["发布预装 toolkit 的镜像或 venv<br/>（CI 产物或 release，不入库）"]
  P1 -.-> P4["rknn 例程仓：AGENTS.md、README<br/>指向本仓的转换环境"]
```

- V5、V6：已在下一个 PR 的 Cloud Agent 中核对通过（GitHub Actions CI spec §2.5）。
- 依赖的固定（Q7）：需要时按 Dockerfile 注释加 `--exclude-newer`，或改用带哈希的锁文件（下一个 PR 的 CI 镜像标签要把它计入哈希）；届时回到 Codex Security Review 的第二条线程标记解决。
- rknn 例程仓：
  - `scripts/luckfox_onnx_to_rknn/AGENTS.md` 指向本仓。
  - `convert.py` 两处都写 `rv1103`，而入库的 `yolov5.rknn`、`facenet.rknn` 为 `rv1106`（`retinaface.rknn` 为 `rv1103`），在该仓核实。
  - 转换产物与入库模型大小各差 4 字节，原因未查（plan §5.3）。

## 8. QA（grilling 记录）

问句与推荐取自问答原文，「答」是作者回答经润色后的版本；每条先写结论，再写备选、推荐与答复，追问并入对应条目。作者的追问与要求的实测写在 §2.3–§2.10，此处只留结论。

**Q1. 分支设计**

结论：不建 `v1.6.0` 分支，直接从标签创建 `dev` 并设为默认分支；`dev` 只新增文件。

- **问**：作者计划从 `v1.6.0` 标签检出同名分支，再基于它创建 `dev`。
- **推荐**：不建 `v1.6.0` 分支，直接 `git switch -c dev v1.6.0`。
  - 分支与标签同名会让 `git log v1.6.0` 报 `refname is ambiguous`、`git push origin v1.6.0` 报 `matches more than one`（上游的 `v1.5.2` 已是如此）。
  - 1.6.0 不会再更新，标签就是基线。
  - `master` 只同步上游；GitHub 默认分支改为 `dev`；`dev` 只新增文件，不改上游的源码与 whl。
- **答**：按推荐；`dev` 已推送并设为默认分支。作者追问「为什么 whl 也不改」，见 §2.3。

**Q2. 本仓 Cloud Agent 的用途**

结论：专门的模型转换环境（A）。

- **问**：A 专门的模型转换环境，rknn 例程仓的转换说明改为指向这里；B 只为维护本仓；C 两者都要。
- **推荐**：A。rknn 例程仓已决定不在其镜像中装 toolkit（其 spec §2.9），转换需要一个固定的地方。
- **答**：按推荐。

**Q3. 环境覆盖哪些组件**

结论：本 PR 只支持 `rknn-toolkit2`（A）；`rknpu2` 示例的交叉编译放到下一个 PR。

- **问**：A 只支持 `rknn-toolkit2`（转换、量化、模拟器）；B 再加 `rknpu2` 示例的交叉编译。
- **推荐**：A。`rknn_toolkit_lite2` 只有 aarch64；`rknpu2` 示例与 rknn 例程仓重复。
- **答**：本 PR 按 A；`rknpu2` 示例与 rknn 例程仓并不完全一致（§2.7），交叉编译放到下一个 PR。
- **追问的结论**：
  - 1.6.0 的扩展模块与编译器没有源码，无法重编出 cp312 的 whl，依赖也没有 cp312，本仓改为「在 24.04 上运行 1.6.0」（§2.3）。
  - 运行时只检查模型格式版本，不比较 toolkit 版本字符串（§2.5）。
  - lite2 面向 64 位 RK35xx 板子，与 Luckfox Pico 无关，qemu 中无法推理（§2.6）。

**Q4. 在 Ubuntu 24.04 上怎么装 Python 3.11**

结论：uv（A）。

- **问**：A uv；B deadsnakes PPA；C Conda / Miniforge。
- **推荐**：A。
- **追问：Conda 是否收费**：conda 与 Miniforge 免费，Anaconda `defaults` 频道对超过 200 人的企业收费（§2.8）。
- **追问：实测对比**：作者认为 conda 能省去自己管机器学习包的版本，要求实测对比后再选。
  - toolkit 1.6.0 固定的依赖在 conda 的两个频道都组不成环境，只能 conda 提供 Python、pip 装其余。
  - 不加约束时 conda + pip 与 uv 一样装出不能用的环境；加约束后都能用，uv 快 3 倍多、小约 1 GB（§2.9）。
  - 推荐不变。
- **答**：按推荐，uv。

**Q5. 分支与 PR 的拆分**

结论：分两个 PR，PR1 Cloud Agent 环境，PR2 GitHub Actions CI。

- **问**：`dev` 设为默认分支后分两个 PR：PR1 Cloud Agent 环境，PR2 GitHub Actions CI；spec、plan 放在本仓 `docs/superpowers/`。
- **推荐**：分两个 PR。
- **答**：按推荐；开发分支以 `pi/` 开头；接受 4.4 GB 的完整克隆，每次都完整克隆。

**Q6. toolkit 装在哪里**

结论：装进 Dockerfile 镜像，whl 从本 fork 的固定提交下载并核对 SHA-256（A）。

- **问**：
  - A：装进 Dockerfile 镜像，whl 按固定提交的地址下载并核对 SHA-256。
  - B：在 `install.sh` 中从检出的仓库安装，存入 Build 快照。
  - C：不预装，`AGENTS.md` 写命令。
- **推荐**：A。toolkit 在本仓的地位相当于例程仓的交叉工具链。下一个 PR 的 CI 镜像标签取 `.cursor/Dockerfile` 的哈希，修改它的 PR 在合并前 `build-image` 必然失败，CI 要用的内容最好在本 PR 进镜像。
- **答**：按推荐。
- **实施后的修改**：作者要求 whl 的下载地址从 `airockchip/rknn-toolkit2` 改为本 fork `yuangezhizao/rknn-toolkit2` 的同一提交 `b25dadac`；SHA-256 不变，两份镜像重新构建并转换 yolov5 通过（plan Task 1）。

**Q7. 依赖怎么固定**

结论：依赖不锁（A），只约束 `numpy` 与 `setuptools`；两条安装都加 `--no-build`；torch 单独从 CPU 索引以 `--no-deps` 安装，末尾 `uv pip check`；需要固定时用 `--exclude-newer`，写法放在 Dockerfile 注释中。

- **锁到什么程度**：
  - 问：`numpy`、`setuptools` 必须约束（§2.4.1）。A CPU 版 torch + 只加两条约束；B CPU 版 torch + 把解析出的全部包锁到精确版本；C 按 PyPI 默认（CUDA 版 torch，venv 5.4 GB）。
  - 作者追问两条约束出自哪里、能否用前一个小版本：见 §2.4.1（`setuptools` 上限为 `<82`，`numpy` 沿用 Rockchip 的 `numpy<=1.26.4`）。
  - 最初推荐 B，细化为「锁文件放 `.cursor/`，Dockerfile `COPY` 后 `uv pip sync`」：
    - `uv lock` 要求仓库根目录有 `pyproject.toml`，`uv.lock` 也只有 uv 能读。
    - `uv pip compile` 生成带哈希的 requirements 格式锁文件：实测 58 个包，whl 以固定提交的地址写入，SHA-256 `f1542483…` 与本地一致。
  - 作者问能否选 A，因为 B 要多一个文件，也不清楚 CI 镜像标签的哈希怎么算：
    - rknn 例程仓 CI 的 `build-image` 用 `TAG=$(sha256sum .cursor/Dockerfile | cut -c1-32)`，只哈希 Dockerfile 一个文件。
    - 其构建上下文是 `.cursor`，而 `environment.json` 的是仓库根目录 `..`，两处的 `COPY` 路径还不一样。所以 B 要改哈希的算法并处理路径，A 则无须改动。
    - A 的缺点是其余约 56 个包随 PyPI 漂移，CI 每月无缓存重建时可能装出新的组合。
  - 折中做法 A'：A 再加 uv 的 [`--exclude-newer`](https://docs.astral.sh/uv/reference/settings/#exclude-newer)（只考虑某时刻之前上传的文件），日期写在 Dockerfile 中，解析结果就固定了，不加文件、哈希照旧覆盖。
    - 实测 `2026-11-29T00:00:00Z` 时与不加时的 58 个包完全相同；改为 `2025-01-01` 时 `opencv-python`、`scipy`、`pillow`、`setuptools` 随之变旧；PyTorch 的 CPU 索引同样适用。
    - 升级依赖只需改日期。推荐改为 A'。
  - 答：选 A；`--exclude-newer` 写进 Dockerfile 的注释，以后需要固定版本时再加（§3.3）。
- **torch 为什么单独装**（实施后作者追问，2026-11-29 实测）：
  - `torch==1.13.1+cpu` 只在 PyTorch 的 CPU 索引上，而该索引没有 onnx、onnxruntime、tensorflow、scipy（返回 403），只用它解析全部依赖时报 `onnx was not found in the package registry`。
  - 把它作为 `--extra-index-url` 与 whl 写在同一条命令中能装上，但 uv 默认的 first-index 策略会让该索引也收录的包只取它的版本。按 `uv pip compile --emit-index-annotation`，有 15 个包来自该索引，其中 `certifi` 2022.12.7（PyPI 为 2026.11.20，旧版缺少之后新增的根证书）、`requests` 2.28.1、`urllib3` 1.26.13、`setuptools` 78.1.0 都是旧版本。早期实测用的 `--index-strategy unsafe-best-match` 能取到新版本，但让该索引参与全部包的解析。
  - 因此分两步：第一步只从该索引装 torch，`--no-deps` 使其依赖 `typing-extensions` 也不从该索引取；第二步只用 PyPI 装 whl 与两条约束，uv 把已装的 torch 视为满足 `torch==1.13.1`，并从 PyPI 补上 `typing-extensions`。
- **为什么末尾 `uv pip check`**：
  - 只做第一步时 `uv pip check` 报「The package `torch` requires `typing-extensions`, but it's not installed」；末尾的 `uv pip check` 确认第二步补齐了依赖。
  - 以后升级 uv 或 PyPI 上的依赖变化导致补全行为改变时，构建会在这一层失败，而不是留到使用时报 `ImportError`（当时 uv 还不锁版本，后来改为锁定，见 Q11）。
  - 两份镜像均为「All installed packages are compatible」，`typing-extensions` 4.16.0 来自 PyPI。
- **供应链（Codex Security Review 的 P2）**：
  - 合并前 Codex 对 `c5867f4` 提出（[评论](https://github.com/yuangezhizao/rknn-toolkit2/pull/1#discussion_r4732365953)）：toolkit 层从 PyPI 实时解析依赖，没有锁文件与哈希；若某个依赖的发布者被攻破，重建时会装进恶意版本，sdist 还会在以 root 运行的 `RUN` 中执行构建脚本。
  - 核实属实；sdist 一点目前不会发生（`uv pip compile --no-build` 只用 wheel 也能解析）。上面的选项只考虑了可复现性，没有考虑供应链安全。
  - 重新给出三个选项：A 维持不锁；A' 两条 `uv pip install` 加固定的 `--exclude-newer` 与 `--no-build`，不新增文件；B 带哈希的锁文件（完全满足该意见，但新增文件）。推荐 A'。
  - 答：坚持 A，不锁；固定方法已写在 Dockerfile 注释中（`--exclude-newer`），需要时再加。在评论线程中回复说明取舍，不标记解决，作为已知风险的记录。
- **`--no-build` 与 sdist 是什么**（作者追问）：
  - wheel 是预先构建好的包，安装时只解压复制、不运行包里的代码；sdist 是源码包，安装器要先调用包自带的构建后端把它构建成 wheel，安装时就会执行这段代码。
  - uv 的 `--no-build`（等同 `--only-binary :all:`）只装 wheel，需要构建 sdist 时直接报错。它防不了恶意的 wheel（其代码在 `import` 时运行，或借 `.pth` 文件在 Python 启动时运行），那要靠冻结或锁定版本；代价是以后某个依赖只发布 sdist 时构建会失败。
  - 实测当前全部依赖都有 wheel，两条安装加 `--no-build` 后结果相同，而只有 sdist 的 `antlr4-python3-runtime==4.9.3` 会报 `has no usable wheels`。它不固定版本，与「依赖不锁」不冲突。
  - 答：两条安装都加上 `--no-build`（不只写进注释）；「依赖不锁」不变，评论线程仍不标记解决。

**Q8. Dockerfile 的其余部分**

结论：与 rknn 例程仓一致，两份 Dockerfile 都保留并都装 toolkit（A）。

- **问**：
  - A：与 rknn 例程仓一致，保留已启用的 ARM 交叉工具链与 cmake、保留 `Dockerfile.luckfox_pico`，两份都装 toolkit。
  - B：只留 `.cursor/Dockerfile`。
  - C：交叉工具链先注释，下一个 PR 再启用。
- **推荐**：A。非注释行与另外三个仓一致；下一个 PR 的交叉编译不必改 Dockerfile。
- **答**：按推荐；`Dockerfile.luckfox_pico` 是 Ubuntu 22.04，要实测其中如何装 Python（§2.10，Q9）。
- **后续**：「下一个 PR 的交叉编译不必改 Dockerfile」只对 CMake 与 make 成立。`rknpu2` 的 RV1106 示例只能链接 uClibc 版 `librknnmrt`，要用 luckfox-pico SDK 的 uClibc 工具链，保留的 ARM 交叉工具链（glibc）在本仓用不上；GitHub Actions CI PR 中两份 Dockerfile 把它注释掉（该 spec §2.1.1、Q6）。

**Q9. `Dockerfile.luckfox_pico` 中的 Python**

结论：与 `.cursor/Dockerfile` 相同，uv 装 3.11、用 cp311 的 whl（A）。

- **问**：A 与 `.cursor/Dockerfile` 相同，uv 装 3.11.18、用 cp311 的 whl；B 用 FROM 自带的 3.10、cp310 的 whl（`tensorflow` 2.8.0）。
- **推荐**：A。两份镜像共用同一份锁文件与同一段 Dockerfile，toolkit 的依赖完全相同；B 要多维护一份锁文件，tensorflow 版本也不同。
- **追问：自带的 Python 能否装上**：能，pip 与 uv 都行，但同样要加 numpy 约束；tensorflow 为 2.8.0（§2.10）。推荐不变。
- **答**：按推荐；作者倾向 tensorflow 用更高的版本。

**Q10. venv 的位置与是否放进 PATH**

结论：`/opt/rknn-toolkit2/venv`，不放进 PATH（A）；属主随 Q12 改为 root。

- **问**：
  - A：`/opt/rknn-toolkit2/venv`，属主 `ubuntu`（可再装调试用的包），不放进 PATH，`AGENTS.md` 写明用 `/opt/rknn-toolkit2/venv/bin/python`。
  - B：同 A，但用 `ENV PATH` 放到最前。
  - C：放在 `$HOME` 下。
- **推荐**：A。
  - B 会让 `python3` 变成 3.11，文档检查（依赖 apt 的 `python3-markdown-it`）等脚本就找不到包。
  - C 的路径随用户而变：rknn 例程仓的 CI job 以 `--user 0` 在同一镜像中运行，`$HOME` 是 `/root`；固定在 `/opt` 下则 Cloud Agent 与 CI 用同一个路径。
- **答**：按推荐。
- **追问：`/opt` 下有什么，是否比 `~/.local` 合适**：
  - 两个 FROM 的 `/opt` 为空；Cloud Agent 的 VM 中有平台的 `/opt/cursor`、平台按 Aptfile 装的 `/opt/google`（Chrome），以及临时安装 Docker 产生的 `/opt/containerd`。
  - [FHS 3.0 §3.13](https://refspecs.linuxfoundation.org/FHS_3.0/fhs/ch03s13.html) 规定 `/opt` 用于附加的应用软件包、各占 `/opt/<package>`，`/opt/rknn-toolkit2` 符合，也不与平台冲突。
  - `~/.local` 在 CI 中变为 `/root`；`luckfox_pico:1.0` 要到末尾 `useradd` 才有 `ubuntu`；作者的 `~/.local` 已有个人工具的数据。
  - 维持 `/opt`；属主随 Q12 改为 root。

**Q11. uv 与 Python 是否锁定版本**

结论：uv 同时锁定 tag 与 digest；Python 写 `3.11` 不锁补丁版本；`python3.11` 链接写到 `/usr/local/bin`。

- **问**：A 都锁定（`uv:0.13.10` 加 digest、Python 3.11.18）；B uv 用 `latest`、Python 锁 3.11.18；C 都不锁（uv `latest`、Python `3.11`），注释写明锁定方法。
- **推荐**：C。
  - uv 只是构建期的安装工具，产物由 Python 版本、whl 与两条约束决定；与 Q7 的取向一致。
  - toolkit 的扩展模块只绑定 3.11 的 ABI，3.11 只发安全补丁，跟随最新补丁更好。
  - 代价：uv 仍是 0.x，默认行为偶有变化，某次重建可能因此失败而 Dockerfile 无改动；CI 镜像标签只算 Dockerfile 的哈希，新版 uv 只在每月无缓存重建时用上。
- **答**：按推荐。
- **追问：`uv python install` 是否必须加 `--no-bin`**（原草案为避免链接留在 `~/.local/bin`）：
  - 不必须。在 `ubuntu:24.04` 中以 root 实测，不加时安装照常成功，只多出 `/root/.local/bin/python3.11` 与一条「not on your PATH」告警；`/root` 为 700，`ubuntu` 执行该链接报 Permission denied。
  - 作者决定不加 `--no-bin`，希望系统中有一个系统级的解释器。默认位置达不到这个目的，改用 `UV_PYTHON_BIN_DIR=/usr/local/bin`。
  - 实测两份镜像中 `ubuntu` 都能直接运行 `python3.11`（3.11.18），系统 `python3` 不变：`luckfox_pico:1.0` 仍为 3.10.12；`ubuntu:24.04` 的 FROM 没有 `python3`，由 apt 层的 `python3-markdown-it` 带入 3.12。
- **追问：锁定 uv（Codex Security Review 的 P2）**：
  - 合并前 Codex 对 `.cursor/Dockerfile` 的 `COPY --from=ghcr.io/astral-sh/uv:latest` 提出（[评论](https://github.com/yuangezhizao/rknn-toolkit2/pull/1#discussion_r4732160601)）：若 uv 的发布凭据被盗、`latest` 被替换，构建时会以 root 执行替换后的 `uv`，可在镜像中留下钩子，而该镜像之后会拿到 Tailscale 与 SSH 的 Secrets；FROM 的 digest 与 whl 的 SHA-256 都不覆盖这个镜像。
  - 上面的推荐只考虑了 uv 版本变化对构建的影响，没有考虑供应链安全。
  - 作者意识到 uv 也是镜像，决定与 FROM 一样锁定：两份 Dockerfile 改为 `uv:0.13.10@sha256:a3ea1357…`（2026-11-24 发布的最新版，与当时的 `latest` 是同一个镜像，构建结果不变）；Python 仍写 `3.11` 不锁。

**Q12. toolkit 层在 Dockerfile 中的位置**

结论：放在 `USER ubuntu` 之前以 root 安装，属主 root、对 `ubuntu` 只读（B）。

- **问**：
  - A：放在 `USER ubuntu` 之后以 `ubuntu` 安装（属主 `ubuntu`，Dockerfile 不再以 `USER` 结尾）。
  - B：放在 `USER` 之前以 root 安装，属主 root、对 `ubuntu` 只读。
  - C：root 安装后 `chown -R`（单独一层会把约 3 GB 复制一份，不推荐）。
  - D：多阶段构建，builder 阶段安装、最终阶段 `COPY --from --chown`（改 apt 不触发重装，但最复杂，Cursor 的 Environment Build 对多阶段的支持文档未写，要到 V5 才能确认）。
  - E：`install.sh`（Q6 已排除）。
- **推荐**：B。结构与另外三个仓完全一致；venv 对 Agent 只读，不易被弄乱，需要时 `sudo -n` 可用；CI 本来以 root 运行。apt 改动频繁、重装成为负担时再改 D。
- **答**：按推荐；Q10 的属主随之改为 root。
- **追问：是否建议以 `ubuntu` 安装**：不建议，维持 B。
  - `ubuntu:24.04` 自带 `ubuntu`（uid 1000），`luckfox_pico:1.0` 没有，要把末尾的 `useradd` 提到 toolkit 层之前；还要先以 root 建好 `/opt/uv`、`/opt/rknn-toolkit2` 并 `chown`，toolkit 层只能放在 `USER ubuntu` 之后，结构与另外三个仓不同。
  - 更重要的是 `/opt/uv/python` 已是系统级解释器（Q11、Q13），属主为普通用户时 `ubuntu` 可以改动它。
  - 以 `ubuntu` 安装唯一的好处是往 venv 加包不必 `sudo`，而 `ubuntu` 已有免密 sudo，代价很小；CI 以 root 运行，两种做法都能读。

**Q13. 设了 `UV_PYTHON_BIN_DIR` 后，Python 与 venv 放在哪里**

结论：Python 放 `/opt/uv/python`，venv 仍为 `/opt/rknn-toolkit2/venv`（B）；全部路径见 §3.4。

- **问**：`python3.11` 成为全系统共用的解释器后，装在 `/opt/rknn-toolkit2/python` 下名不副实。
  - A：维持 `/opt/rknn-toolkit2/{python,venv}`。
  - B：Python 放 `/opt/uv/python`，venv 仍为 `/opt/rknn-toolkit2/venv`。
  - C：Python 放 `/usr/local/lib/uv/python`。
  - D：不建 venv，toolkit 直接装进该解释器。
- **推荐**：B。
  - 共用的解释器与 toolkit 各占一个 `/opt/<package>`，`/opt/uv/python` 对应 uv 默认路径 `~/.local/share/uv/python` 的后半段；venv 的入口不变。
  - A 的缺点是删除 toolkit 会让 `/usr/local/bin/python3.11` 成为断链；C 靠近 apt 管理的 `/usr`，容易被误认为系统包。
  - D 实测不可行：uv 装的解释器带 `EXTERNALLY-MANAGED`，`uv pip install --python /usr/local/bin/python3.11 …` 报「This Python installation is managed by uv and should not be modified」，只能 `--break-system-packages` 强行绕过。
  - venv 记录的是小版本链接目录，3.11 的补丁升级不必重建 venv。
- **答**：按推荐；全部路径见 §3.4。
