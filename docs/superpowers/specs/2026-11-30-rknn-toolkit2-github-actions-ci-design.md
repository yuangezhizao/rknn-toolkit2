# RKNN-Toolkit2 — GitHub Actions CI 设计规格

- **日期**：2026-11-30
- **状态**：已实施，PR 已改为 ready、未合并；Q1–Q11 均已定，V1–V5 已通过（plan §5）；合并前审查与增量复审无遗留问题（plan §5.7）；V6 与公开镜像待合并后由作者完成（plan Task 15）
- **分支**：`cursor/github-actions-ci-76b5`，起点 `origin/dev` `840f452`（PR [#1](https://github.com/yuangezhizao/rknn-toolkit2/pull/1) 合入），开发期为草稿 PR
- **范围来源**：
  - PR #1 spec [`2026-11-29-rknn-toolkit2-cloudagent-env-design.md`](2026-11-29-rknn-toolkit2-cloudagent-env-design.md) §7 路线图的第二项：镜像构建、转换与模拟器冒烟、`rknpu2` 示例交叉编译、文档检查（该 spec Q3、Q5）。
  - PR #1 plan Task 8 的 V5、V6：在本 PR 的 Cloud Agent 中核对（§2.5）。
  - 作者指定的参考：luckfox-pico 仓 PR [#2](https://github.com/yuangezhizao/luckfox-pico/pull/2)、[#3](https://github.com/yuangezhizao/luckfox-pico/pull/3)、[#12](https://github.com/yuangezhizao/luckfox-pico/pull/12)；lvgl 仓 PR [#4](https://github.com/yuangezhizao/luckfox_pico_lvgl_example/pull/4)、[#12](https://github.com/yuangezhizao/luckfox_pico_lvgl_example/pull/12)、[#16](https://github.com/yuangezhizao/luckfox_pico_lvgl_example/pull/16)；rkmpi 仓 PR [#2](https://github.com/yuangezhizao/luckfox_pico_rkmpi_example/pull/2)；rknn 例程仓 PR [#2](https://github.com/yuangezhizao/luckfox_pico_rknn_example/pull/2)。优先参考最新的 rknn 例程仓。
- **参考实现**：rknn 例程仓 [`dev` `2bd2737`](https://github.com/yuangezhizao/luckfox_pico_rknn_example/tree/2bd2737c0d6b4694384385b72b34adf45cd560ba)（PR #2 合入）的 `.github/` 与 `tests/tools/docs/`。其设计与取舍见该仓 CI spec [`2026-11-28-rknn-example-github-actions-ci-design.md`](https://github.com/yuangezhizao/luckfox_pico_rknn_example/blob/2bd2737c0d6b4694384385b72b34adf45cd560ba/docs/superpowers/specs/2026-11-28-rknn-example-github-actions-ci-design.md)，下称 rknn 例程 CI spec。
- **关联计划**：[`../plans/2026-11-30-rknn-toolkit2-github-actions-ci.md`](../plans/2026-11-30-rknn-toolkit2-github-actions-ci.md)

---

## 1. 概述与目标

PR #1 让 Cloud Agent 开箱即可用 RKNN-Toolkit2 1.6.0，但本仓还没有 CI，因此：

- toolkit 层的依赖除两条约束外不锁（PR #1 spec Q7），每次重建镜像都可能装出新的组合，只有手动转换一次模型才能发现问题（PR #1 spec §6）。
- `rknpu2` 的 RV1106 示例没有人编译过。
- 文档检查脚本要临时克隆 rknn 例程仓才能用。
- 根 `AGENTS.md` 的 8 KiB 预算只是文字约定。

目标：

1. **CI 镜像**：以 `.cursor/Dockerfile` 构建 GHCR 镜像，digest 引用、provenance 签名与复用验证，照搬 rknn 例程仓的 `build-image`（§3.3）。
2. **toolkit 示例**：在镜像中把 `rknn-toolkit2/examples/` 里与 RV1106 有关、产物在 RV1106 板上能用的 12 个示例按 `rv1106` 跑一遍，三个示例比较结果，模型作为 artifact 上传；月度无缓存重建后同样运行，依赖漂移在 CI 中暴露（§3.4，Q2）。
3. **rknpu2 示例**：`rknpu2/examples/RV1106_RV1103/` 的两个示例用 uClibc 工具链交叉编译，做兼容性检查后上传，结果写入 run 摘要（§3.5，Q3）。
4. **检查**：ShellCheck、文档检查（脚本入库）、根 `AGENTS.md` 体积检查（§3.6–§3.8）。
5. **说明与 Dockerfile**：新增 `.github/AGENTS.md`，更新三份 `AGENTS.md` 与两份 Dockerfile 注释；两份 Dockerfile 注释掉本仓用不到的 Ubuntu ARM 交叉工具链（§3.9、§3.10，Q6）。
6. **PR #1 的遗留**：记录 V5、V6（§2.5），回填 PR #1 plan Task 8 与 spec 状态行。
7. **对下游公开**：GHCR 包设为公开，toolkit 的路径与属主写成对外约定并在 CI 中校验，镜像内附依赖清单，旧 digest 不清理（§2.6、§3.11，Q1、Q7–Q9）。
8. **spec 与 plan 的写法**：`docs/superpowers/AGENTS.md` 改为新的写法规则，新增改写时核对信息的 `compare-tokens.py`，并按新写法改写 PR #1 的 spec 与 plan（§3.10，Q10、Q11）。

**不在本规格范围**：转换 rknn 例程仓的模型（Q1）；`rknn_toolkit_lite2` 与 RK35xx 的示例（Q3）；锁定 toolkit 的依赖（PR #1 spec Q7）；修改上游的任何文件。

## 2. 背景

### 2.1 本仓现状与实测（2026-11-30）

在本 Cloud Agent（`.cursor/Dockerfile` 的镜像，8 核）中执行；在镜像中复现的方法见 plan 附录 A.3。

| 方面 | 现状 |
|---|---|
| `.github/` | 不存在，`gh api repos/yuangezhizao/rknn-toolkit2/actions/workflows` 为 0 个；上游 `master`（`v2.5.0`）也没有 `.github/`、`tests/`，以后 rebase 不会冲突 |
| 体积 | `.git` 4.4 GB，`v1.6.0` 的文件树 1.5 GB（PR #1 spec §2.1）；`actions/checkout` 默认 `fetch-depth: 1` 仍要下载整棵文件树 |
| shell 脚本 | `git ls-files '*.sh'` 共 78 个，76 个是上游的（`rknpu2/examples/` 下的 `build-*.sh`、OpenCV 的 `setup_vars_opencv3.sh` 与 `rknn_server` 的 6 个启停脚本）；本仓自己的 `.cursor/install.sh`、`.cursor/start.sh` ShellCheck 0 条 |
| toolkit 示例 | 23 个，能为 `rv1106` 跑通的 15 个，逐个实测见 §2.1.2 |
| `rknpu2` RV1106 示例 | 2 个示例、3 个可执行文件，SDK 的 uClibc 工具链各约 1 秒编译成功，0 条告警（§2.1.1） |
| uClibc 工具链 | 稀疏检出 `yuangezhizao/luckfox-pico` `dev`（`665c7f1`）的 `tools/linux/toolchain`，233 MB，与 rknn 例程仓 CI 所用相同 |
| 文档检查 | rknn 例程仓的 `check-headings.py`（与 rkmpi 仓逐字相同）检查本仓 2 个文件，0 处；`check-samples.sh` 的 `mk` 样例要替换的原文在 PR #1 的 spec 与 plan 中都存在（`### Task 1：`、`### Task 2：`、`### Task 7：`、`（Task 7）`、`**Q2. `） |
| 根 `AGENTS.md` | 7,034 字节，距 8 KiB 余 1,158 字节 |
| Actions 版本 | `actions/checkout` 最新为 v7.0.1；rknn 例程仓所用的 `@v7`、`docker/login-action@v4`、`actions/attest@v4`、`actions/upload-artifact@v7` 均为最新主版本 |

#### 2.1.1 `rknpu2` 的 RV1106 示例

`rknpu2/examples/RV1106_RV1103/` 下只有两个示例，构建脚本 `build-linux_RV1106.sh` 逐字相同：

| 示例 | 可执行文件 |
|---|---|
| `rknn_yolov5_demo` | `rknn_yolov5_demo` |
| `rknn_mobilenet_demo` | `rknn_mobilenet_demo`、`rknn_mobilenet_nhwc_demo` |

- **工具链**：脚本只认 `RK_RV1106_TOOLCHAIN`，即编译器前缀（如 `…/arm-rockchip830-linux-uclibcgnueabihf/bin/arm-rockchip830-linux-uclibcgnueabihf`），与 luckfox-pico SDK 中的是同一套。该变量为空时脚本打印提示后**以 0 退出**，CI 不能只看退出码。
- **只能用 uClibc**：`CMakeLists.txt` 链接 `rknpu2/runtime/Linux/librknn_api/armhf-uclibc/librknnmrt.so`（SHA-256 `675525b7…`，与 rknn 例程仓 `lib/uclibc/` 的相同）。1.6.0 没有 RV1106 的 glibc 版 runtime（PR #1 spec §2.7），Ubuntu 的 `gcc-arm-linux-gnueabihf` 编不出能在板上运行的程序；两份 Dockerfile 注释说该工具链「供下一个 PR 交叉编译 `rknpu2/` 的示例」，不成立（Q6）。
- **glibc 版 `librknnmrt` 从哪里来**（Q6 的追问）：
  - `librknnmrt` 是 Rockchip 闭源的板端 runtime，只发布二进制。本仓 `v1.6.0` 的 `rknpu2/runtime/Linux/librknn_api/` 中，RV1106 用的只有 `armhf-uclibc/librknnmrt.so`；`armhf/`、`aarch64/` 下是给 RK356x / RK3588 的 `librknnrt.so`。上游 `master`（2.x）才新增 `armhf/librknnmrt.so`。
  - rknn 例程仓的 `lib/glibc/librknnmrt.so` 版本串为 `1.6.0 (9a7b5d24c@2024-08-20…)`，与 uClibc 版同一提交、晚 8 个月构建。它由 Luckfox 工程师在 2025-04-28 加入其上游 `LuckfoxTECH/luckfox_pico_rknn_example`（提交 `bc8b6c4`），供 Luckfox 的 Ubuntu 固件使用，不在 Rockchip 的 1.6.0 发布中。
  - 所以 rknn 例程仓、rkmpi 仓能编 glibc 与 uClibc 两行，本仓的上游示例只能编 uClibc 一行。
- **依赖的上游文件**：示例目录、`rknpu2/examples/3rdparty/stb` 与 `fp16`（头文件）、`rknpu2/runtime/Linux/librknn_api/include` 与 `armhf-uclibc`，共约 13 MB。`3rdparty/` 整体有 554 MB，其中 OpenCV 占 522 MB。
- **产物**：`CMakeLists.txt` 把安装目录写死为源码树内的 `install/<示例>_Linux/`（`CMAKE_SYSTEM_NAME` 为 `Linux`），其中有可执行文件、`lib/librknnmrt.so` 与 `model/`（1.2.2、1.5.2 转出的模型与测试图，PR #1 spec §2.5）。
- **ABI**：可执行文件为 ELF32、ARM，interpreter `/lib/ld-uClibc.so.0`，`NEEDED` 为 `librknnmrt.so` `libstdc++.so.6` `libgcc_s.so.1` `libc.so.0`；`librknnmrt.so` 只 `NEEDED libc.so.0`。
- **RPATH 是上游的写法问题**：yolov5 为构建机上的绝对路径（`…/install/rknn_yolov5_demo_Linux/lib`），mobilenet 为相对当前目录的 `lib`。上游 README 在板上用 `LD_LIBRARY_PATH` 运行，所以兼容性检查不查 RPATH，也不改上游文件。

#### 2.1.2 `rknn-toolkit2/examples/` 在 `rv1106` 上的实测（Q2 的追问）

这些是 PC 端的 Python 示例：调用 toolkit 把各框架的模型转换成 `.rknn` 并在模拟器推理，产物是模型文件，不是板端程序。共 22 个示例目录、23 个示例（`functions/custom_op/` 下有两个）。

**逐个实测**：把整棵 `examples/` 复制到 `/tmp`，保留目录结构（`functions/` 下几个示例以相对路径引用 `../../caffe/mobilenet_v2`），全部 `target_platform` 改为 `rv1106`；先在断网环境（`unshare -n`）中运行，下载类示例再联网运行。4 个并发，耗时为墙钟时间：

| 结果 | 示例（耗时，秒） |
|---|---|
| 离线通过，导出 `.rknn`（12 个） | `onnx/yolov5`（17）、`tensorflow/ssd_mobilenet_v1`（32）、`pytorch/resnet18_qat`（44）、`caffe/mobilenet_v2`（39）、`tflite/mobilenet_v1`（15）、`tflite/mobilenet_v1_qat`（18）、`functions/multi_input`（7）、`functions/model_pruning`（30）、`functions/multi_batch`（33）、`functions/dynamic_shape`（50）、`functions/gen_cpp_rknn_deploy_demo`（35）、`functions/custom_op/non-onnx_standard`（28）；模型共约 70 MB |
| 离线通过，不导出模型（1 个） | `functions/quantize_algorithm_mmse`（34，只做量化误差分析） |
| 联网才能通过（2 个） | `onnx/resnet50v2`（70）、`functions/accuracy_analysis`（79），都要从 S3 下载模型 |
| RV1106 不支持（2 个） | `functions/hybrid_quant`、`tensorflow/inception_v3_qat`：报 `float16 not supported in custom_quantize_layers at rv1103/rv1106, only support int8/int16` |
| 要连板子（1 个） | `functions/npu_device_test`：转换后要连设备推理，报 `RuntimeError` |
| 缺依赖（2 个） | `pytorch/resnet18`（`torchvision`，还要下载权重）、`functions/custom_op/replace_onnx`（`matplotlib`），都不在 whl 的依赖中 |
| 模型无法自动获取（2 个） | `darknet/yolov3_416x416`（下载地址返回 403）、`caffe/vgg-ssd`（要从 Google Drive 手动下载） |
| 只有 README（1 个） | `pytorch/yolov5` |

**单个示例的细节**：

- **yolov5**（`rknn-toolkit2/examples/onnx/yolov5/test.py`）：单独运行 11 秒；模型头部 `"version":"1.6.0+81f21f4d"`，7,584,068 字节；检出 person 0.884 / 0.868 / 0.825 / 0.341、bus 0.702，与 PR #1 plan §5.3 相同。它只加载 `onnx`、`onnxruntime`、`onnxoptimizer`、`cv2`，**不加载 `torch` 与 `tensorflow`**（运行后查 `sys.modules`）。
- **ssd_mobilenet_v1**：模型为入库的 `.pb`（29 MB），单独运行 31 秒，加载 tensorflow，检出 car、person、bicycle 共 8 个框。
- **resnet18_qat**：模型为入库的 `resnet18_i8.pt`，单独运行 40 秒，加载 torch，space shuttle 0.9997。
- **下载的模型**：两个联网示例用同一个 `resnet50v2.onnx`，102,442,450 字节，SHA-256 `1e80e8a7c8eec8e8b20c440d7dd7f2f8590779c7c2859dc4514870dc463845d3`。
- **缺依赖的两个**：`replace_onnx` 在 venv 副本中补装 `matplotlib`（3.11.2，`--no-build`）后离线跑通，17 秒。`pytorch/resnet18` 要的 `torchvision` 0.14.1（与 torch 1.13.1 配套）在 PyPI 与 PyTorch 索引上都只有 cp37–cp310 的 wheel，Python 3.11 装不上。
- **`npu_device_test`**：要连接运行 `rknn_server` 的板子（本仓有 `armhf-uclibc` 版），CI 中没有板子。
- **`gen_cpp_rknn_deploy_demo`**：导出模型时另生成一个 C++ 部署示例，但其 `build_linux.sh` 对 `rv1103`、`rv1106` 直接报「this script not support rv110x now」并退出，`CMakeLists.txt` 引用的 `runtime/RV1106/Linux/…` 在本仓也不存在。导出的模型与 `caffe/mobilenet_v2` 是同一个（均为 3,976,052 字节）。
- **下游用到的格式**：rknn_model_zoo 仓的转换脚本 32 个用 `load_onnx`，deeplabv3 用 `load_tensorflow`，没有用 `load_pytorch` 的。

**串行实测**：按 §3.4 的运行清单，在本 VM（8 核）串行、断网运行，两个下载类示例事先放好 `resnet50v2.onnx`。12 个全部通过，共 344 秒；最长的是 `accuracy_analysis` 76 秒、`onnx/resnet50v2` 65 秒、`pytorch/resnet18_qat` 38 秒，其余 7–27 秒。

**能转换不等于板上能用**，依据是 Rockchip 1.6.0 的文档：

- RKNNRT API 手册（`doc/04_…RKNNRT_V1.6.0_CN.pdf`）表 4-1 列出 RV1106/RV1103 不支持的 C API：
  - `rknn_inputs_set`、`rknn_outputs_get`：只能用 `rknn_create_mem` 等零拷贝接口。
  - `rknn_set_input_shapes`：动态 shape。
  - `rknn_register_custom_ops`：自定义算子。
  - 另有 `rknn_matmul_*`、`rknn_dup_context`。
  - 所以 `functions/dynamic_shape` 与两个 `custom_op` 示例能为 `rv1106` 转换，板上却用不了。
- RKNN-Toolkit2 API 手册（`doc/03_…`）中，`export_rknn` 的 `cpp_gen_cfg`（生成 C++ 部署示例）一项写明「目前 RV1106/RV1103 暂不支持此功能」，与上面的 `build_linux.sh` 一致。
- `rknn_batch_size`（`multi_batch` 用到）的说明没有排除 RV1106；用户指南中多 batch 的专节只讲 RK3588 的多核拷贝。`multi_batch` 的模型能否在 RV1106 上运行，文档没写，也未在板上验证。

**`rknn-toolkit2/` 下没有能编成 RV1106 板端程序的示例**，本仓 RV1106 的板端程序只有 §2.1.1 的两个。`rknpu2/examples/` 中其余 12 个示例：

- 10 个只有 RK3562 / RK356x / RK3588 的构建脚本，另 2 个（`librknn_api_android_demo`、`rknn_yolov5_android_apk_demo`）是 Android 工程，没有构建脚本。
- 其中 7 个调用了 RV1106 不支持的 `rknn_inputs_set` 或 `rknn_outputs_get`。
- 只用零拷贝接口的 3 个（`rknn_api_demo`、`rknn_common_test`、`rknn_internal_mem_reuse_demo`）也要改上游文件才能为 RV1106 构建。

#### 2.1.3 几个示例在做什么

§3.4 的运行与跳过清单涉及下面几类示例，用法不同于普通的「转换一个模型」：

- **量化精度分析**（`functions/accuracy_analysis`、`functions/quantize_algorithm_mmse`）：模型转成 int8 后精度会有损失。这两个示例在 PC 的模拟器里逐层对比原始浮点模型和 `rv1106` 量化后的输出，列出每一层的误差（写在 `snapshot/` 中）。以后自己的模型转换后在板上效果变差，可以用同样的方法找出是哪一层误差大。`quantize_algorithm_mmse` 另外演示用 MMSE 量化算法减小误差。
- **multi_batch**（`functions/multi_batch`）：一次推理同时输入多张图（示例里是 4 张，`rknn_batch_size=4`）。它对超小模型能降低 CPU 开销，但 RV1106 上效果如何文档没写，CI 只保证它能转换。
- **QAT**（`pytorch/resnet18_qat`、`tflite/mobilenet_v1_qat`）：训练时已经模拟过量化的模型，转换时不再用数据集量化，直接沿用模型自带的量化参数。
- **剪枝**（`functions/model_pruning`）：转换时打开 `model_pruning`，去掉对结果没有影响的权重。示例的 MobileNet 约去掉 6.9% 的权重、节省约 13.4% 的计算量；只有权重稀疏的模型才有效果。
- **动态 shape**（`functions/dynamic_shape`）：一个模型接受几种预设的输入尺寸，运行时切换。RV1106 的 C API 不支持切换（`rknn_set_input_shapes`），板上用不了，不构建。
- **自定义算子**（`functions/custom_op/`）：toolkit 不支持的算子由用户自己实现，运行时注册给 runtime。RV1106 不支持注册（`rknn_register_custom_ops`），板上用不了，不构建。

### 2.2 参考实现

lvgl 仓 `dev`（`11497f3`，11-01）、luckfox-pico 仓 `dev`（`665c7f1`，11-03）、rkmpi 仓 `dev`（`cf2a0db`，11-20）在 rknn 例程仓 PR #2（11-28 合并）之后都没有新提交，rknn 例程仓 `dev` 已包含各仓的做法；作者所列各 PR 在其中的落点见 rknn 例程 CI spec §2.2。本 PR 逐文件的处理：

| rknn 例程仓文件 | 本仓处理 |
|---|---|
| `.github/workflows/build-luckfox-rknn-example.yml` | 改名为 `rknn-toolkit2-ci.yml`。`build-image` 只改镜像名、signer workflow 与检出范围（Q4）；`build-example` 换成 `build-rknn-toolkit2-examples` 与 `build-rknpu2-examples`（Q2、Q3）；`shellcheck` 只查本仓自己的脚本（§3.6）；`doc-check` 照搬（Q5） |
| `.github/workflows/agents-md-size.yml` | 照搬，预算出处改为本仓 PR #1 spec |
| `.github/AGENTS.md` | 结构照搬，内容按本仓改写（§3.10） |
| `tests/tools/docs/check-headings.py` | 逐字复制 |
| `tests/tools/docs/check-samples.sh` | `mk` 样例改取本仓 PR #1 的 spec 与 plan（§3.7） |
| 两份 Dockerfile | 注释掉 ARM 交叉工具链一组，toolkit 层末尾生成依赖清单，其余改注释（§3.9，Q6、Q8） |

与 rknn 例程仓的差异由本仓的性质决定：

- **镜像大 4 倍**：toolkit 层 2.94 GB，活动镜像共 4.14 GB（PR #1 plan §5.2），rknn 例程仓约 1 GB；每个容器 job 都要拉取一次（§2.3）。
- **仓库大**：文件树 1.5 GB，各 job 只检出需要的路径（Q4）。
- **构建对象不同**：rknn 例程仓编译自己的例程（两种 libc × 4 变体）。本仓的「产品」是镜像中的 toolkit，CI 的主体是运行 toolkit 示例（Q2），交叉编译的只是上游的两个 RV1106 示例（Q3）。
- **上游脚本多**：76 个上游 `.sh` 不在本仓维护范围，ShellCheck 只查本仓新增的目录（§3.6）。
- **Dockerfile 少一组包**：本仓用不到 Ubuntu 的 ARM 交叉工具链，注释掉保留（Q6），非注释行与另外三个仓多这一处差异。

### 2.3 体积、runner 与 GHCR

- **runner**：公开仓库的 `ubuntu-24.04` 为 4 核、16 GB 内存、14 GB SSD（[GitHub-hosted runners reference](https://docs.github.com/en/actions/reference/runners/github-hosted-runners)）。镜像解压后 4.14 GB，拉取时还要暂存压缩层；放得下，但不宜在同一 job 中再检出 1.5 GB 的文件树。
- **稀疏检出**：`actions/checkout` v7.0.1 设置 `sparse-checkout` 时自动加 `--filter=blob:none`（`src/git-source-provider.ts`），只下载所选路径的文件。cone 模式（`git sparse-checkout` 按目录选取的默认模式）下根目录的文件总会检出（`AGENTS.md`、`README.md` 等，共约 20 KB）。
- **构建镜像**：toolkit 层要从 PyPI 与 PyTorch 索引下载约 3 GB。本 Agent 的首个 Environment Build 中这一层约 16 秒（§2.5），runner 上为 22 秒（plan §5.4）。
- **层缓存**：
  - Environment Build 复用层缓存：平台的定时 Build（§2.5 的第二个 Build）中 apt、uv、toolkit、Tailscale、sudoers 各层均为 `build cache hit`，镜像构建只用约 40 秒。所以 Agent 的 toolkit 只在该层的指令或其之前的层变化时才重装。
  - 只改注释不影响缓存（注释不属于指令），但会改变 CI 镜像的 tag（tag 取含注释的文件哈希）。
  - CI 的 runner 每次都是新机器，没有层缓存：新 tag 首建与月度 `--no-cache` 重建都完整安装。
- **GHCR**：公开包免费；容器镜像的存储与流量目前对所有包免费，变更前至少提前一个月通知（[GitHub Packages billing](https://docs.github.com/en/billing/concepts/product-billing/github-packages)）。月度重建会留下未打标签的旧版本，每个约 1.5 GB（压缩后，plan §5.4）。

### 2.4 首个镜像从哪里来

与 rknn 例程仓 PR #2 相同（rknn 例程 CI spec §2.3）：

- 最终形态下 `pull_request` 只复用 dev 签名的镜像。本仓 GHCR 中还没有任何镜像，所以本 PR 的 `build-image` 必然失败，依赖它的容器 job 被跳过。
- 开发期用只在开发期存在的临时提交，把镜像推到 `pr-<PR 号>-<Dockerfile 哈希>` 这类临时 tag，不 attest（attest 指用 `actions/attest` 为镜像生成并上传 provenance 签名），在其中运行 toolkit 示例与交叉编译。
- 验证后用 rebase 删去临时提交；合并后的 `push(dev)` 走可信首建并 attest。

### 2.5 PR #1 遗留的 V5、V6（2026-11-30）

本 Agent 是 PR #1 合并后为本 fork 启动的 Cloud Agent，按 PR #1 plan Task 8 核对：

| 项 | 结果 |
|---|---|
| saved environment | `environment-info` 中 `source` 为 `Repository`、`recordedVia` 为 `REPO_FILE_OBSERVED`、`environmentJsonPath` 为 `.cursor/environment.json`，location 已自动指向该文件 |
| V5 首个 Build | `bld-20261129-ebab7a71-…`，手动，11-30 02:35–02:43（北京时间），约 8 分钟（含完整克隆），`SUCCEEDED` |
| V5 Build 日志 | toolkit 层 `uv pip check` 为「All installed packages are compatible」；镜像构建与 `install.sh` 均 `Exit code: 0`；`ssh-keygen` 生成了 host key |
| V5 定时 Build | `bld-20261129-9b3719e8-…`，平台定时触发，02:47–02:52，`SUCCEEDED`；本 Agent 启动自它 |
| V6 用户与 grilling | `whoami` 为 `ubuntu`（uid 1000），`sudo -n` 可用；`~/.cursor/skills/grilling/SKILL.md` 属主 `ubuntu` |
| V6 Tailscale 与 sshd | tailnet 主机名 `cursor-agent-for-rknn-toolkit2-c4abb7a4`（IP `100.106.45.18`）；sshd 监听 22，`sshd -T` 为 `permitrootlogin no`、`passwordauthentication no` |
| V6 toolkit | `/opt/rknn-toolkit2/venv` 中 numpy 1.26.4、setuptools 81.0.0、torch 1.13.1+cpu、tensorflow 2.14.0；按 Task 8 的步骤转换 rknn 例程仓 3 个模型，大小为 yolov5 7,589,755、retinaface 651,563、facenet 3,557,770 字节，与 PR #1 plan §5.3 逐字节一致；工作区无改动 |
| V6 tailnet SSH | 作者 11-30 从本地机器执行 `ssh ubuntu@cursor-agent-for-rknn-toolkit2-c4abb7a4` 登录成功，`ssh root@…` 被拒 |

### 2.6 下游：rknn_model_zoo 复用 CI 镜像中的 toolkit（2026-11-30）

作者在本 PR 的[评论](https://github.com/yuangezhizao/rknn-toolkit2/pull/2#issuecomment-7269610927)中提出：[yuangezhizao/rknn_model_zoo#1](https://github.com/yuangezhizao/rknn_model_zoo/pull/1) 不在该仓重复安装 toolkit 1.6.0，而是在其两份 Dockerfile（`ubuntu:24.04` 与 `luckfoxtech/luckfox_pico:1.0`）中，从本 PR 产出的 `ghcr.io/yuangezhizao/rknn-toolkit2-ci` 按 tag 与 digest `COPY --from` 复制 toolkit（该仓 spec §2.9、§3.4、Q5）。下游只引用 `dev` 上构建并 attest 的镜像，不引用 PR 的临时 tag，等本 PR 合并、首个签名镜像发布后再实施。要求：

1. GHCR 包设为公开：Cursor 的 Environment Build 没有 GHCR 登录，只能匿名拉取。
2. 路径写成对外约定，改动视为破坏性变更：`/usr/local/bin/uv`、`/usr/local/bin/uvx`、`/usr/local/bin/python3.11`（链接）、`/opt/uv/python/`、`/opt/rknn-toolkit2/venv/`，属主 root；以及下游要在自己的 apt 层安装的运行库（`libgl1`，`ubuntu:24.04` 另加 `libglib2.0-0t64`）。
3. 不清理被下游锁定的旧 digest；以后加清理时保留被引用的版本或提前通知。
4. 可选：附一份 `uv pip freeze` 的清单，下游升级 digest 时直接对比依赖变化。

核实的事实：

- **可见性**：个人账户下首次发布的包默认私有，只能由包的管理员在 Package settings 的 Danger Zone 改为公开；**改为公开后不能再改回私有**。workflow 的 `GITHUB_TOKEN` 不能修改可见性。Container registry 的公开包允许匿名拉取（[Configuring a package's access control and visibility](https://docs.github.com/en/packages/learn-github-packages/configuring-a-packages-access-control-and-visibility)）。rknn 例程仓的 `luckfox-rknn-example-ci` 已是公开。
- **能否公开**（Q1 的追问）：可以。
  - 镜像不含密钥：Dockerfile 只有 `FROM`、apt、`COPY --from` uv、toolkit、Tailscale 的 apt 源、sudoers、`safe.directory` 七层。`openssh-server` 与 host key 由 `install.sh` 写入私有的 Build 快照（Dockerfile 注释已写明这是为公开层设计的）；Tailscale 与 SSH 的 Secrets 在 Agent Run 时由平台注入。
  - 软件允许再分发：镜像中都是公开发布的包；toolkit 的 whl 按本仓 `LICENSE`（BSD 3-Clause 式）允许以二进制形式再分发。
  - 与 rknn 例程仓已公开的镜像同构。
- **匿名 `COPY --from` 可行**：PR #1 的 Environment Build 从 `ghcr.io/astral-sh/uv` 匿名 `COPY --from` 成功（§2.5 的 Build），同一机制可用于本仓的公开镜像。
- **路径不能变**：venv 的 `pyvenv.cfg` 与 `bin/` 下脚本的 shebang 都写着绝对路径（`/opt/uv/python/…`、`/opt/rknn-toolkit2/venv/bin/python`），复制到别的路径就不能用，下游必须原样复制到同一路径。
- **旧 digest**：月度重建把同一 tag 指向新 digest，旧 digest 成为未打标签的版本，除非被删除仍可按 digest 拉取；本设计不删除（§6）。

## 3. 设计（以 §8 QA 结论为准）

### 3.1 新增与修改的文件

- 作者判断「主要包含 `.github` 文件夹」成立：新增的主体是 `.github/` 下的两个 workflow 与 `.github/AGENTS.md`。
- 另有 PR #1 定下随 CI PR 入库的两个检查脚本，以及几处说法的更新。
- 新增的 `.github/`、`tests/` 与 `.cursor/`、`docs/` 一样是本 fork 独有的目录，根 `AGENTS.md`「只新增文件」一条同步列入。

```mermaid
flowchart TB
  subgraph gh[".github/：新增"]
    W["workflows/rknn-toolkit2-ci.yml<br/>build-image、build-rknn-toolkit2-examples、build-rknpu2-examples<br/>shellcheck、doc-check"]
    S["workflows/agents-md-size.yml"]
    GA["AGENTS.md"]
  end
  subgraph tools["tests/tools/docs/：新增"]
    CH["check-headings.py"]
    CS["check-samples.sh"]
    CT["compare-tokens.py"]
  end
  subgraph mod["修改"]
    D[".cursor/Dockerfile、Dockerfile.luckfox_pico<br/>注释 + toolkit 层加依赖清单"]
    A["AGENTS.md、.cursor/AGENTS.md<br/>docs/superpowers/AGENTS.md"]
    P1["PR #1 的 spec 与 plan<br/>按新写法改写；回填 V5、V6"]
  end
  W -->|container 引用镜像| D
  W -->|doc-check 运行| CH
  W -->|doc-check 运行| CS
  S -->|检查| A
```

| 文件 | 新增 / 修改 | 说明 |
|---|---|---|
| `.github/workflows/rknn-toolkit2-ci.yml` | 新增 | 主 workflow（§3.2–§3.7） |
| `.github/workflows/agents-md-size.yml` | 新增 | §3.8 |
| `.github/AGENTS.md` | 新增 | CI 的 gotcha（§3.10） |
| `tests/tools/docs/check-headings.py`、`check-samples.sh` | 新增，可执行位 | §3.7 |
| `tests/tools/docs/compare-tokens.py` | 新增，可执行位 | 改写已有文档时的信息核对，本仓新写（§3.7，Q10） |
| `.cursor/Dockerfile`、`.cursor/Dockerfile.luckfox_pico` | 修改 | 注释掉一组包，toolkit 层加一行，其余改注释（§3.9） |
| `AGENTS.md`、`.cursor/AGENTS.md`、`docs/superpowers/AGENTS.md` | 修改 | §3.10 |
| PR #1 的 plan 与 spec | 修改 | 按新写法改写，只改结构（Q11）；plan Task 8 勾选；spec 状态行改为 V5、V6 已通过，均指向本 spec §2.5；改正 spec Q8 中「下一个 PR 的交叉编译不必改 Dockerfile」的说法（Q6） |
| 本 spec 与 plan | 新增 | PR 的最后一个提交 |

### 3.2 workflow 结构与触发

触发、并发、权限与 rknn 例程仓相同：

- **触发**：`workflow_dispatch`（`force_rebuild`）、`schedule` `0 0 1 * *`（每月 1 日北京时间 08:00）、`push`（`dev`，`paths-ignore: '**.md'`）、`pull_request`（`dev`）。
- **并发**：`concurrency.group` 含 `event_name`，只有 `pull_request` 取消同组旧 run。
- **job 通则**：都 `runs-on: ubuntu-24.04`，按 job 设最小 `permissions`；`actions/checkout` 一律 `persist-credentials: false`，只检出需要的路径（Q4）；容器 job 以 `container.credentials` 拉取 digest，`options: --user 0`。

```mermaid
flowchart LR
  subgraph W["rknn-toolkit2-ci.yml"]
    BI["🐳 build-image<br/>只检出 .cursor/"] --> TS["🧪 build-rknn-toolkit2-examples（容器）<br/>校验对下游的约定<br/>12 个示例按 rv1106 转换 + 模拟器"]
    BI --> BR["🛠️ build-rknpu2-examples（容器）<br/>RV1106 两个示例 · uClibc<br/>兼容性检查"]
    BI --> DC["📝 doc-check（容器）"]
    SC["🐚 shellcheck（runner）"]
  end
  subgraph S["agents-md-size.yml"]
    AS["📏 根 AGENTS.md ≤ 8 KiB（runner）"]
  end
  TS --> A1["artifact：模型、结果图、日志、SUMMARY.md"]
  BR --> A2["artifact：install 目录 + SHA256SUMS"]
```

各事件下的行为同 rknn 例程仓；容器 job 指 `build-rknn-toolkit2-examples`、`build-rknpu2-examples`、`doc-check`：

| 事件 | `build-image` | 容器 job | `shellcheck` |
|---|---|---|---|
| `pull_request` | 只复用 dev 签名镜像，不构建 | 复用成功时运行 | 运行 |
| `push(dev)` | 复用；tag 不存在时可信首建并 attest | 运行 | 运行 |
| `schedule` | 无缓存重建并 attest | 用新镜像运行 | 跳过 |
| `workflow_dispatch` | 复用；在 `dev` 上勾选 `force_rebuild` 时无缓存重建 | 运行 | 运行 |

### 3.3 `build-image`

以 rknn 例程仓的同名 job 为底，逐字保留 `assert_digest`、`dest_lock_or_die`、`require_dev`、按事件分流、buildx metadata 取 digest、run 摘要与新建时 `actions/attest@v4`。只改：

- **镜像名** `ghcr.io/<小写 owner>/rknn-toolkit2-ci`；`--signer-workflow` 指向本 workflow 文件。
- **只检出 `.cursor/`**（`sparse-checkout: .cursor`）：tag 取 `.cursor/Dockerfile` 的内容哈希，构建上下文为 `.cursor`，Dockerfile 不 `COPY` 任何文件（whl 由 `curl` 下载，PR #1 spec §3.3）。
- **出处注释**改为「照搬 rknn 例程仓 `dev` `2bd2737` 的同名 job」；「spec D12」「§9」仍指 lvgl 仓 PR #4 spec 的完整链接。
- `docker/login-action@v4` 照搬，以后与其他仓一起改为脚本内登录（rknn 例程 CI spec Q4）。

### 3.4 `build-rknn-toolkit2-examples`（Q2）

在 CI 镜像中把 `rknn-toolkit2/examples/` 的示例按 `rv1106` 跑一遍。toolkit 的转换 API 就叫 `rknn.build()`，所以与 `build-rknpu2-examples` 同用「build」命名。

- **job 设置**：`needs: build-image`；容器 job；`schedule` 也运行；`permissions` 为 `contents: read`、`packages: read`；`timeout-minutes: 45`。
- **检出**：`rknn-toolkit2/examples`（270 MB）。整棵复制到 `/tmp` 后运行，保留目录结构，不改检出中的文件。
- **第一步校验对下游的约定**（§3.11，Q7），任一不符即失败，改动约定的 PR 在 CI 中暴露：
  - 约定的路径都存在，属主为 root。
  - `/usr/local/bin/python3.11` 与 venv 的解释器都解析到 `/opt/uv/python/` 下的 3.11。
  - 依赖清单与 `uv pip freeze` 的输出相同。
- **运行与跳过清单**：写在 job 级 `env` 中，规则为「与 RV1106 有关、产物在 RV1106 板上能用的才构建」。能否用以 Rockchip 1.6.0 文档为准（§2.1.2），文档未排除的视为能用；各类示例的含义见 §2.1.3。

| 清单 | 示例 | 说明 |
|---|---|---|
| `RUN` | `onnx/yolov5`、`onnx/resnet50v2`、`tensorflow/ssd_mobilenet_v1`、`pytorch/resnet18_qat`、`caffe/mobilenet_v2`、`tflite/mobilenet_v1`、`tflite/mobilenet_v1_qat`、`functions/multi_input`、`functions/model_pruning`、`functions/multi_batch` | 10 个，导出板端模型 |
| `RUN` | `functions/quantize_algorithm_mmse`、`functions/accuracy_analysis` | 2 个，按 `rv1106` 做量化精度分析，不导出模型 |
| `SKIP` | `functions/dynamic_shape`、`functions/custom_op/non-onnx_standard`、`functions/custom_op/replace_onnx`、`functions/gen_cpp_rknn_deploy_demo` | 能转换，板上不能用：动态 shape、自定义算子、生成 C++ 部署示例 |
| `SKIP` | `functions/hybrid_quant`、`tensorflow/inception_v3_qat` | 不能为 RV1106 转换：float16 自定义量化层 |
| `SKIP` | `functions/npu_device_test` | 要连板子 |
| `SKIP` | `pytorch/resnet18` | torchvision 0.14.1 没有 cp311 的 wheel |
| `SKIP` | `darknet/yolov3_416x416`、`caffe/vgg-ssd` | 模型无法自动获取 |
| `SKIP` | `pytorch/yolov5` | 只有 README |

- **清单的完整性**：`SKIP` 每行写「示例 原因」。运行前核对 `examples/` 下每个示例目录（含 `custom_op/` 的两个子目录）恰好在两个清单之一；以后 rebase 到新标签时新增的示例在运行前报错，不会被静默漏掉。
- **下载的模型**：
  - `onnx/resnet50v2` 与 `functions/accuracy_analysis` 用同一个 `resnet50v2.onnx`（102 MB，S3，SHA-256 `1e80e8a7…`）。
  - 每次运行前 `curl --retry 3` 下载一次，核对 SHA-256，再复制到两个示例目录；`test.py` 见到文件已存在就不再下载。下载或核对失败时 job 失败，不静默跳过。
  - 不用 `actions/cache`（Q2）。workflow 注释写明：S3 不稳定时，可按 luckfox-pico 仓固件 workflow 的写法（`actions/cache@v6`）以 SHA-256 为 key 缓存。
- **改目标平台**：每个示例的 `.py` 中 `target_platform='rk…'` 一律改为 `'rv1106'`，并断言每个运行的示例至少替换了 1 处。上游改写法时 `sed` 不报错，不断言就会静默按 RK3566 转换。
- **运行**：用 `/opt/rknn-toolkit2/venv/bin/python` 依次运行各示例的 `test.py`，不并发（Q2）。每个示例的输出折叠在同名分组中并打印耗时；某个失败时继续其余示例，最后列出失败项。
- **核对**：
  - 每个示例退出码为 0。
  - 10 个导出模型的示例都有 `.rknn`，且头部含 `"version":"1.6.0+81f21f4d"`。
  - `onnx/yolov5`、`tensorflow/ssd_mobilenet_v1`、`pytorch/resnet18_qat` 的检测或分类结果按空白归一化后，与 job 级 `env` 中的期望值比较（Q2）：
    - ssd_mobilenet_v1、resnet18_qat 要逐字相同。
    - yolov5（列在 `TOLERANCE_EXAMPLES` 中）按容差比较：类别、个数与顺序相同，得分相差不超过 `SCORE_TOL`（0.02），框坐标相差不超过 `BOX_TOL`（2 像素）。它的量化结果随 runner 的 CPU 型号变化。
    - 不符时打印 `diff` 并失败。依赖漂移（PR #1 spec Q7）改变了结果时，月度重建后这一步会失败；确认新结果合理后更新期望值，或按 Dockerfile 注释固定依赖。
  - 示例步骤开头打印 runner 的 CPU 型号与核数，`SUMMARY.md` 中同样写入，结果变化时据此对照。
- **artifact** `rknn-toolkit2_examples_rv1106`，解压后约 73 MB（zip 约 64 MB），保留期默认 90 天，便于比较不同月份的产物：
  - 10 个 `.rknn` 与结果图。
  - 两个分析示例 `snapshot/` 中的逐层误差报告（`error_analysis.txt` 与 `map_name_to_file.txt`）。`accuracy_analysis` 另外生成的逐层原始张量（`golden/`、`simulator/`，共约 841 MB）不上传，需要时在本地运行该示例生成。
  - 每个示例的完整日志与依赖清单。
  - 生成的 `SUMMARY.md`：runner 的 CPU 型号，每个示例的结果、耗时、模型大小，跳过的示例与原因，`multi_batch` 未在板上验证的说明。

### 3.5 `build-rknpu2-examples`（Q3）

- **job 设置**：`needs: build-image`；容器 job（Q5）；`schedule` 也运行；`permissions` 同上。
- **检出两处**：
  - 本仓只取 §2.1.1 列出的上游路径（cone 模式的 5 个目录）。
  - uClibc 工具链：同 rknn 例程仓，稀疏检出 `yuangezhizao/luckfox-pico` 的 `dev`（`tools/linux/toolchain`），日志打印 SHA，不锁提交（rknn 例程 CI spec §3.10）。
- **示例清单**：写在 job 级 `env` 的 `EXAMPLES` 中（`rknn_yolov5_demo`、`rknn_mobilenet_demo`）。编译前核对 `RV1106_RV1103/` 下每个目录都在清单中，与 rknn 例程仓的 `VARIANTS` 核对相同。
- **构建**：
  - 导出 `RK_RV1106_TOOLCHAIN`，并断言 `${RK_RV1106_TOOLCHAIN}-gcc` 可执行：脚本在变量为空时以 0 退出（§2.1.1）。
  - 对每个示例原样运行上游的 `build-linux_RV1106.sh`，验证的就是上游文档的用法。CI 检出是一次性的，脚本写入源码树内的 `build/`、`install/` 不影响仓库。
  - 某个示例失败时继续其余示例，最后列出失败项；输出折叠在同名分组中。
- **兼容性检查**：沿用 rknn 例程仓 uClibc 行的检查。
  - 每个 `install/<示例>_Linux/` 至少 1 个可执行文件；可执行文件查 ELF32、ARM、interpreter `/lib/ld-uClibc.so.0`、`NEEDED` 有 `libc.so.0` 且没有 `libc.so.6`。
  - `lib/*.so` 查除 interpreter 外的同样各项。
  - 不查版本上限：工具链与板上的 libc 出自同一 SDK。不查 RPATH（§2.1.1）。
- **`SHA256SUMS` 与 artifact**：把各 `install/<示例>_Linux/` 收集到一个目录，递归生成 `SHA256SUMS`；artifact 名 `rknpu2_RV1106_RV1103_examples_uclibc_on-ubuntu-24.04`，`if-no-files-found: error`。
- **run 摘要**：上传 artifact 之前写入，前面的步骤失败时也写（`if: ${{ !cancelled() }}`，Q3）。
  - 工具链的 luckfox-pico SHA 与 gcc 版本。
  - 每个示例的可执行文件数、`lib/*.so` 数与兼容性检查结果；编译失败、没有跑兼容性检查时写明。
  - artifact 名与其中的文件数。

### 3.6 `shellcheck`

- runner 上直接运行，不依赖 `build-image`，`schedule` 跳过。
- `shellcheck -x -P SCRIPTDIR`，默认级别（含 style），要求 0 条。
- 文件列表只取本仓独有的目录：`git ls-files -z -- '.cursor/*.sh' '.github/*.sh' 'tests/*.sh'`。当前为 `.cursor/install.sh`、`.cursor/start.sh`、`tests/tools/docs/check-samples.sh`，以后在这些目录中新增的脚本自动纳入。rknn 例程仓是「全部脚本去掉上游 `build.sh`」，本仓 76 个上游脚本不在维护范围，所以改为只列本仓的目录。
- 检出只取 `.cursor`、`.github`、`tests`。

### 3.7 文档检查脚本与 `doc-check`

- **`tests/tools/docs/check-headings.py`**：逐字复制 rknn 例程仓的文件。出处已是 lvgl 仓的完整链接；`QA_EXEMPT` 为空，本仓的 spec 都按 `**Q1. …` 写。
- **`tests/tools/docs/check-samples.sh`**：以 rknn 例程仓的文件为底，`mk` 样例改写的两份文档换成本仓 PR #1 的 spec 与 plan（`S1129`、`P1129`）。要替换的原文都存在（§2.1），样例写法与个数不变（115 个）。
- **`tests/tools/docs/compare-tokens.py`**（本仓新写，Q10）：比对文档改写前后的行内代码、带单位的数字、链接与 §、Q、Task、附录引用，列出改写后不再出现的标记，有缺失时退出 1。缺失也可能只是写法变化，要人逐条确认，所以不进 CI；与 `check-headings.py` 一样可以直接复制到其他仓库。
- **`doc-check` job** 照搬（Q5）：容器 job，`needs: build-image`；用镜像中的 `python3-markdown-it` 依次运行 `check-headings.py` 与 `check-samples.sh`，每次完整运行。修改 `.cursor/Dockerfile` 的 PR 上与其他容器 job 一同被跳过。检出只取 `docs`、`tests`（Q4）。

### 3.8 `agents-md-size.yml`

照搬 rknn 例程仓：

- 单独的 workflow，`push`（`dev`）与 `pull_request`（`dev`）中改了根 `AGENTS.md` 时触发，在 runner 上运行。
- 超过 8,192 字节时失败。
- 预算出处改为本仓 PR #1 spec §3.5。

### 3.9 两份 Dockerfile（Q6、Q8）

两份同步修改，toolkit 层（含注释）两份仍逐字相同：

- **「ARM 交叉工具链」组**（Q6）：
  - `g++-arm-linux-gnueabihf gcc-arm-linux-gnueabihf` 一行注释掉保留，组名注释改为「本仓暂不安装」，与 native 验证等三组的做法相同。
  - 说明改为：`rknpu2` 的 RV1106 示例只能用 SDK 的 uClibc 工具链（§2.1.1），CI 从 luckfox-pico 仓稀疏检出，镜像只提供 CMake 与 make（`build-essential`）；为 Luckfox 的 Ubuntu 固件编 glibc 版程序的 PR 再取消注释。
  - 这两个包连同依赖共 21 个、约 183 MB（本 VM 的 `apt-get -s purge --autoremove`）。
  - 开头说明中「供下一个 PR 交叉编译 `rknpu2/` 的示例」一句同步删去。
- **toolkit 层**（Q8）：末尾 `uv pip check` 之后加 `&& uv pip freeze --python /opt/rknn-toolkit2/venv > /opt/rknn-toolkit2/requirements.freeze.txt`；注释写明它与 §3.11 的路径同属对下游的约定，并指向 `.cursor/AGENTS.md`。
- **「文档检查」组**：改为「`tests/tools/docs/check-headings.py` 依赖 markdown-it-py」，去掉「随 CI PR 入库」。
- **分组总述**中的 spec 指针加上本 spec。

影响：

- `.cursor/Dockerfile` 的内容哈希变化；本仓还没有任何 CI 镜像，不影响复用。
- apt 层改变后其后各层的缓存都失效，Cloud Agent 的下一次 Environment Build 会重装 toolkit 层（约 3 GB 下载，只影响这一次 Build 的耗时）。
- 镜像本身小约 183 MB；依赖清单只有几 KB。

### 3.10 `AGENTS.md`

按 lvgl 仓 PR #17 spec 的[放置原则](https://github.com/yuangezhizao/luckfox_pico_lvgl_example/blob/11497f3d57d1e74eeade30a07e79a19c0f7f2369/docs/superpowers/specs/2026-11-01-lvgl-example-agents-md-slim-design.md) §3.1，根文件只写几乎每个任务都用得到的 CI 常识，其余写进 `.github/AGENTS.md`。

- **`.github/AGENTS.md`**（新增）：结构与 rknn 例程仓相同（各 job、CI 镜像），内容改为本仓：
  - toolkit 示例：运行与跳过清单（rebase 到新标签后有新示例时同步修改）、三个期望值何时更新、`target_platform` 的断言、下载模型的 SHA-256、哪些示例的模型在 RV1106 板上不能用。
  - RV1106 示例：`EXAMPLES` 清单、`RK_RV1106_TOOLCHAIN` 为空时脚本以 0 退出、RPATH 不查的原因。
  - 各 job 的检出范围，新增依赖的路径时同步修改；镜像 4 GB，容器 job 各拉取一次。
  - CI 只证明转换与编译通过，模拟器结果不代表 NPU 上的精度与速度，板上行为要用物理板子验证。
  - CI 镜像公开、有下游按 digest 引用，不清理旧版本（指向 `.cursor/AGENTS.md` 的约定）。
  - CI 镜像、dest-lock（复用镜像前用 `gh attestation verify` 核对它由 `dev` 上的本 workflow 签名）恢复、排队与 schedule 的条目照搬。
- **根 `AGENTS.md`**，不超过 8 KiB：
  - 「项目」中「只新增文件」列入 `.github/`、`tests/`。
  - 「测试与检查」中「本仓暂无测试与 CI」改为 CI 常识（触发范围、同一 PR 的新推送会取消 CI、改 `.cursor/Dockerfile` 的 PR 上 `build-image` 必然失败、容器 job 被跳过）与入库的检查脚本。
  - 去向表加「改 workflow、排查 CI 失败 → `.github/AGENTS.md`」。
  - 「提交约定」中「正文写成「- 」开头的要点，每条一行，不硬折行，这与 Git 按 72 列折行的惯例不同」改为「正文写成「- 」开头的要点，每条只讲一件事」（Q10）。
- **`.cursor/AGENTS.md`**：
  - 「CI」一条（原为「本仓暂无 CI」）改为指向 `.github/AGENTS.md`，写明镜像 tag 取 `.cursor/Dockerfile` 的内容哈希、改它的 PR 上容器 job 被跳过。
  - 「当前活动」去掉 ARM 交叉工具链，「注释组」加上它（Q6）。
  - 新增「对下游的约定」一条（§3.11）：改 Dockerfile 的人必读这份文件，约定放在这里最不易被忽略。
- **`docs/superpowers/AGENTS.md`**：按 Q10 重写为「写法」「格式」「改写已有文档」「检查」四节。
  - 写法：先结论后依据、一个要点只讲一件事、比较用子项或表格、术语先解释、引用放句末、只写当前结论。
  - 格式：标题编号、附录规则不变；精简 plan 时保留已完成 Task 的标题、不删 Task、不重新编号；QA 条目先写结论再按决定点分条，PR 合并后不再改动编号。
  - 改写已有文档：编号不变、检查样例的原文不变、信息不删（用 `compare-tokens.py` 核对）、只改结构的提交单独成一个，并指向本 spec 作为范例。
  - 检查：改为在仓库根目录运行入库的 `check-headings.py`，修改检查器时再运行 `check-samples.sh`，CI 的 `📝 文档检查` 运行两者；写明 `mk` 样例改写 PR #1 的 spec 与 plan，修改其原文时同步调整样例。

### 3.11 对下游的约定（Q1、Q7–Q9）

CI 镜像 `ghcr.io/yuangezhizao/rknn-toolkit2-ci` 对下游（当前为 rknn_model_zoo 仓）承诺下表。改动任何一项都是破坏性变更，要在 PR 中写明并通知下游，CI 的约定校验（§3.4）同步修改。

| 项 | 约定 |
|---|---|
| 可见性 | 公开，可匿名拉取；首个 dev 签名镜像发布后由作者在包设置中改为公开（不可逆，§2.6） |
| 可引用的镜像 | 只有 `dev` 上构建并 attest、且同一 run 中 `build-rknn-toolkit2-examples` 通过的镜像。`build-image` 先推送、后运行示例，示例失败的 digest 也已在 GHCR 中，不要引用。PR 的临时 tag 不在约定内 |
| 引用方式 | `ghcr.io/yuangezhizao/rknn-toolkit2-ci:<tag>@<digest>`。没有 `latest` 等可变 tag；tag 为 `dev` 上 `.cursor/Dockerfile` 内容哈希的前 32 位，digest 取自 dev run 摘要页的「镜像」一行（Q9）；验证命令见下 |
| 路径与属主 | `/usr/local/bin/uv`、`/usr/local/bin/uvx`、`/usr/local/bin/python3.11`（链接到 `/opt/uv/python/` 下的 3.11）、`/opt/uv/python/`（含绝对路径的小版本链接）、`/opt/rknn-toolkit2/venv/`，属主 root；必须原样复制到同一路径（§2.6） |
| 依赖清单 | `/opt/rknn-toolkit2/requirements.freeze.txt`，即该 digest 中 venv 的 `uv pip freeze`（Q8） |
| 下游自装的运行库 | `libgl1`；`ubuntu:24.04` 另加 `libglib2.0-0t64`（`luckfox_pico:1.0` 的 FROM 已有 `libglib2.0-0`，PR #1 spec §2.4） |
| 旧 digest | 不清理；以后要清理时保留被下游引用的版本，或提前通知 |

验证 provenance：

```bash
gh attestation verify oci://ghcr.io/yuangezhizao/rknn-toolkit2-ci@<digest> --repo yuangezhizao/rknn-toolkit2 \
  --signer-workflow yuangezhizao/rknn-toolkit2/.github/workflows/rknn-toolkit2-ci.yml@refs/heads/dev \
  --source-ref refs/heads/dev --bundle-from-oci
```

不在约定内：

- 镜像中的其他内容：apt 包、交叉工具链、Tailscale 等是 Cloud Agent 环境的一部分，随时可能变化。
- 依赖的具体版本：随月度重建变化，以清单为准（PR #1 spec Q7）。
- 复制到 `luckfox_pico:1.0`（glibc 2.35）后能否运行：由下游验证。toolkit 原生库最高需要 `GLIBC_2.34`（PR #1 spec §2.3），依赖都以 `--no-build` 只装 manylinux wheel。

### 3.12 不做的事

- 不改上游的任何文件（`rknpu2/` 的脚本与 `CMakeLists.txt`、示例、whl、`doc/`）；RPATH 等上游写法问题只记录。
- 不在 CI 中运行 ARM 二进制，不连板推理；不比较 CI 产物与上游附带的模型或二进制。
- 不锁 toolkit 依赖与 uClibc 工具链的提交；不加 README 徽章、不发布 Release。

## 4. 验证

| 编号 | 验证 | 方式 |
|---|---|---|
| V1 | 静态检查 | 见下方 V1 的各项 |
| V2 | 本机镜像 | 当前 VM 临时安装 Docker（`.cursor/AGENTS.md`「核对镜像内容」），构建 `.cursor/Dockerfile` 的镜像；以 `--user 0` 在其中原样执行 `build-rknn-toolkit2-examples` 与 `build-rknpu2-examples` 各步的 `run:`（检出用 `git archive` 的副本）；`doc-check` 同样在该镜像中运行 |
| V3 | 门禁的反例 | 见下方 V3 的各项，每项都应失败并给出原因 |
| V4 | 开发期 CI | 按 §2.4 的临时提交推送：全部 job 通过；记录 `build-image` 的耗时与镜像压缩后的大小、各容器 job 拉取镜像与运行的耗时；两个 artifact 的文件清单与 `SHA256SUMS` 正确；另推一个改坏 spec 标题的临时提交，`📝 文档检查` 失败；run 编号记入 plan |
| V5 | 最终形态 CI | rebase 去掉临时提交后：`build-image` 因无 dev 签名镜像失败，容器 job 跳过；`🐚 ShellCheck` 与 `📏` 体积检查通过 |
| V6 | 合并后 | `push(dev)` 走可信首建并 attest；作者把 GHCR 包改为公开后，未登录时 `docker buildx imagetools inspect` 能取到 digest；下一次 PR 走 dest-lock 复用。由下一个 PR 记录 |
| V7 | PR #1 的 V5、V6 | §2.5 |

V1 静态检查：

- `actionlint`（仓库外下载的二进制）对两个 workflow 0 条；§3.6 的文件列表 ShellCheck 0 条。
- `check-headings.py` 检查全部 spec 与 plan 为 0 处，`check-samples.sh` 不符合 0 个；根 `AGENTS.md` 不超过 8,192 字节。
- 与 rknn 例程仓比较：`check-headings.py` 逐字相同；`check-samples.sh`、`build-image`、`agents-md-size.yml` 只差预期部分。
- 两份 Dockerfile 去掉注释后，与改前相比只少了 ARM 交叉工具链一行、toolkit 层多出生成依赖清单的一行；与另外三个仓相比只差这一行、toolkit 运行库与 toolkit 层；toolkit 层两份仍逐字相同。镜像中 `arm-linux-gnueabihf-gcc` 不存在、`make` 与 `cmake` 存在（V2）。
- `compare-tokens.py`：对本 PR 改写的 PR #1 的 spec 与 plan，缺失项逐条确认为写法变化或已删去的中间状态；参数错误或取不到旧版本时退出 2。
- `git diff --stat dev --diff-filter=MDR` 只有 §3.1 列出的修改。

V3 门禁的反例：

- toolkit 示例：yolov5 的期望值改一个类别、一个得分超出容差；ssd 的期望值一个得分改动 0.001；`target_platform` 的写法匹配不到；`RUN` 与 `SKIP` 漏掉一个示例；下载的模型 SHA-256 不符；约定的路径缺失或属主不是 root；依赖清单与 `uv pip freeze` 不同。
- 交叉编译：`RK_RV1106_TOOLCHAIN` 指向不存在的路径；`EXAMPLES` 漏掉一个示例；删去一个可执行文件；把 glibc 工具链编出的程序放进部署目录。

## 5. 提交与 PR

- 分支 `cursor/github-actions-ci-76b5`：`cursor/` 前缀区分 Cursor Cloud Agent 与 pi 开发的 `pi/` 分支。PR 指向 fork 的 `dev`，开发期为草稿；先推送 spec 与 plan，作者回答 grilling 后据此修订并实施。
- 提交按主题拆分，一个提交只做一件事（根 `AGENTS.md`「提交约定」），清单以 `git log` 为准。拆分的约定：
  - 检查脚本与运行它的 job 同一个提交，审的人不必来回对照；`compare-tokens.py` 不进 CI，与它所服务的写法规则同一个提交（Q10）。
  - 引用某个文件或 job 的注释，放在该文件或 job 入库之后的提交中：Dockerfile 中指向检查脚本的注释放进 `.github/AGENTS.md` 那个提交。
  - 交叉工具链与依赖清单分开：前者删减依赖，后者新增对下游的约定，可单独回退。
  - 体积检查单独成一个：它是另一个 workflow，触发方式不同（§3.8）。
  - 按新写法改写 PR #1 文档与回填 PR #1 文档分开：只改结构的提交与改事实的提交分开（Q11，`docs/superpowers/AGENTS.md`「改写已有文档」）。
  - spec 与 plan 放在最后一个提交，开发期最先推送，最终用 rebase 移到末尾。
- §2.4 的临时提交只在开发期存在，验证后用 rebase 删去，运行记录见 plan。
- rebase、`--amend` 保留 author time；提交身份与 `Co-authored-by` 按根 `AGENTS.md`「Cursor Cloud specific instructions」。
- 合并前精简 plan，只保留未入库的内容：验证证据、偏离、合并后步骤与可复用的命令。

## 6. 风险

- **本 PR 的 CI 最终显示失败**：最终形态下 `build-image` 必然失败（§2.4），评审时以 V4 的 run 为准；合并后的 `push(dev)` 首建。
- **示例的期望值要人工维护**：两个示例逐字比较、yolov5 按容差比较；依赖漂移，或新的 runner CPU 型号使结果不再逐字相同或超出容差时，run 会失败（Q2 的取舍）。失败的镜像已推到正式 tag，之后的 PR 复用它也会失败，直到更新期望值或固定依赖后重建。
- **下载的模型**：`resnet50v2.onnx` 每次运行都从 S3（onnx-model-zoo）下载。
  - S3 暂时不可用时这个 job 失败，重跑即可；频繁时按 workflow 注释加 `actions/cache`。
  - 地址失效或内容变化时 SHA-256 核对失败，届时把这两个示例移入 `SKIP` 或换用其他来源。
- **toolkit 示例的 job 较长**：12 个示例在本 VM（8 核）串行 344 秒（§2.1.2），在 runner（4 核）上整个 job 为 5 分 49 秒到 7 分 29 秒（plan §5.4），是本 workflow 最长的 job。太慢时再按 runner 的核数分组并发。
- **CI 镜像不等于 Agent 的镜像**：Environment Build 复用层缓存（§2.3），Agent 中 toolkit 层的依赖停在首次构建时；CI 每月 `--no-cache` 重建，依赖随 PyPI 变化。CI 验证的是同一份 Dockerfile 在重建时刻的结果，不代表 Agent 中的版本；两者的差异看依赖清单（§3.11）。
- **镜像与磁盘**：3.94 GB 的镜像（plan §5.2）在 14 GB 的 runner 上能运行；镜像继续变大时要先清理 runner 预装的软件。容器 job 各拉取一次；`build-image` 每次 Dockerfile 改动与月度重建都下载约 3 GB 的依赖。
- **GHCR 的旧版本**：月度重建留下的未打标签版本每个约 1.5 GB，目前免费（§2.3）。下游按 digest 引用，不能清理（§3.11）；收费政策变化时再议，清理时保留被引用的版本。
- **公开不可逆**：包改为公开后不能改回私有。镜像中只有公开的软件与本仓的公开文件，不含 Secrets（§2.6）。
- **对下游的约定限制了以后的改动**：路径、属主与依赖清单的位置一旦改变，下游的 `COPY --from` 会失败，或得到不能用的 venv。CI 的约定校验只能提醒本仓，下游要到升级 digest 时才会发现。
- **下游的 digest 会变旧**：本仓每月重建吸收 apt 与依赖的变化，下游锁定的旧 digest 不会自动更新，由下游决定何时升级。
- **依赖不锁的供应链风险扩大到下游**：toolkit 层只约束两个依赖（PR #1 spec Q7），被攻陷但满足约束的 wheel 会在月度重建时装进镜像，随后推送并 attest；镜像公开后，下游复制的 venv 也会带上它（[Codex 安全审查](https://github.com/yuangezhizao/rknn-toolkit2/pull/2#discussion_r4784403373)）。
  - 缓解：两条安装都 `--no-build`，只装 wheel；每个 digest 附带依赖清单，下游升级 digest 前可对比依赖变化；下游按 digest 固定引用，何时升级由下游决定。
  - 要关上这条路，需要带完整传递依赖与哈希的锁文件，并让 CI 镜像 tag 计入它；作者维持 PR #1 spec Q7 的不锁。
- **稀疏检出的路径要人工维护**：`dev` 固定在 `v1.6.0`，上游路径不会变；以后 rebase 到新标签或新增示例时要同步，漏掉路径时构建会明确失败。
- **workflow 未启用**：GitHub 在 fork 中默认不运行 workflow，scheduled workflow 在公开仓库 60 天无活动时停用（[Disabling and enabling a workflow](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/disable-and-enable-workflows)）。停用时在 Actions 页或用 `gh workflow enable` 启用。
- **第三方 Action 与工具链**：`docker/login-action@v4` 是可变标签，uClibc 工具链跟随 luckfox-pico 的 `dev`；与 rknn 例程仓一样暂时接受（rknn 例程 CI spec Q4、§3.10），以后各仓一起改。
- **临时 tag 留在 GHCR**：§2.4 的 `pr-…` tag 不被复用路径信任，合并后可在包页面删除。
- **有写权限的人可以发布镜像**：`build-image` 用 `GITHUB_TOKEN` 的 `packages: write` 推送，`require_dev` 只是 workflow 中的检查。有写权限的人在自己的分支上改掉它，或另加一个 `on: push` 的 workflow，就能推送或覆盖 GHCR 中的镜像（[Codex 安全审查](https://github.com/yuangezhizao/rknn-toolkit2/pull/2#discussion_r4783847568)）。
  - 影响有限：本 fork 有写权限的只有作者与 Cursor 的应用账户；下游按 digest 引用，不受覆盖 tag 的影响；被覆盖的正式 tag 没有 `dev` 的签名，之后的复用在 dest-lock 处失败，不会悄悄用上。
  - 拆分 workflow 关不上这条路。真正的隔离是在 GHCR 包设置中收回本仓 Actions 的写权限，改用只允许 `dev` 使用的 environment 中的发布凭据；四个仓共用这套设计，以后一起改（§7）。

## 7. 后续

- 合并后核对 V6（§4），记入下一个 PR。
- 依赖的固定（PR #1 spec Q7）：示例的期望值频繁失效时，按 Dockerfile 注释加 `--exclude-newer`，或改用带哈希的锁文件（CI 镜像 tag 要把锁文件计入哈希）。
- 跨仓：各仓 `build-image` 去掉 `docker/login-action`、uClibc 工具链锁定提交（rknn 例程 CI spec §7）。
- 跨仓：GHCR 的发布改用 environment 保护的凭据，并收回各仓 Actions 对包的写权限（§6）。
- rknn 例程仓：`scripts/luckfox_onnx_to_rknn/AGENTS.md` 指向本仓的转换环境（PR #1 spec §7）；跨仓转换（Q1 的 B）留到那时再议。
- 下游：rknn_model_zoo 仓 PR #1 在本 PR 合并、首个签名镜像公开后实施（§2.6）；其他仓要复用时同样按 §3.11 引用。

## 8. QA（grilling 记录）

只记录设计决策与约束澄清，命名、验证方式、提交拆法等能从代码与 git 历史看出的问答不记。每条先写结论，再按决定点列出备选、理由与代价；「答」是作者回答经润色后的版本。Q7–Q9 来自作者在 PR 评论中提出的下游需求（§2.6）；追问并入对应条目，涉及的事实写在 §2。

**Q1. PR 范围**

结论：做 PR #1 路线图定的四项，加上镜像对下游公开（A 加 C）；不做跨仓转换（B）。

- **备选**：
  - A：PR #1 spec §7 定的四项（镜像构建、转换与模拟器冒烟、`rknpu2` 示例交叉编译、文档检查），加上 ShellCheck、体积检查、`.github/AGENTS.md` 与 PR #1 V5、V6 的回填，同 rknn 例程仓 PR #2。
  - B：在 A 之外，再稀疏检出 rknn 例程仓，转换其 3 个模型（真实的使用场景）。
  - C：在 A 之外，把 GHCR 镜像设为公开、写明拉取方法，即 PR #1 spec §7 中的「发布预装 toolkit 的镜像」。
- **推荐 A**：
  - B 让本仓 CI 依赖另一个仓库的 `dev`，那边改模型或脚本会让本仓 CI 失败；上游 yolov5 示例已覆盖同一条转换路径（ONNX、量化、`rv1106`）。转换产物与入库模型还差 4 字节、原因未查（PR #1 spec §7），只能比较能否转换成功。
  - C 涉及包的可见性与外部用户的支持，镜像 4 GB，等有实际需要时单独做。
- **答：A 加 C**。作者在 PR 评论中提出 rknn_model_zoo 仓要从本仓 CI 镜像复制 toolkit（§2.6），C 有了实际需要：包设为公开、路径写成对外约定、旧 digest 不清理，可选附依赖清单。具体做法见 §3.11 与 Q7–Q9。
- **追问：能否设为公开**：可以，镜像不含密钥，软件都允许再分发（§2.6）。

**Q2. toolkit 示例：跑哪些、核对什么**

结论：CI 在镜像中依次运行 12 个与 RV1106 有关、产物在板上能用的 toolkit 示例，其中 3 个比较结果（2 个逐字、yolov5 按容差），其余只要求跑通；另外 11 个跳过并写明原因（§3.4）。

- **本 PR 是否就做**：做。
  - rknn 例程仓没有这一步：它的镜像不装 toolkit，CI 只交叉编译（rknn 例程 CI spec §1）。本仓的「产品」就是镜像中的 toolkit，这一步相当于它的 `build-example`。
  - 下游在本 PR 合并后就引用首个签名镜像；不做的话，这个镜像只经过 `uv pip check`。推迟到下一个 PR，要么首个公开镜像未经验证，要么下游要等。
- **核对到什么程度**：ssd_mobilenet_v1、resnet18_qat 与期望值逐字比较，yolov5 按容差比较（得分 0.02、框 2 像素）。
  - 备选：A 逐字比较类别、得分与框；B 只比较类别与个数；C 只看退出码与模型版本。
  - 理由：toolkit 层的依赖不锁（PR #1 spec Q7），月度无缓存重建最容易漂移，逐字比较最灵敏。B 会漏掉得分明显下降这类量化退化，C 只能发现装不上或崩溃。
  - 代价：结果合理变化时要手动更新期望值。
  - yolov5 为什么要容差：它的量化结果随 runner 的 CPU 型号变化（plan §5.6）。
    - 第 4 个 person 的得分在本机为 0.341，在 Intel Xeon 6975P-C、Intel Xeon Platinum 8573C 与 AMD EPYC 9V45 上为 0.334，在 AMD EPYC 9V74 上为 0.328；bus 的得分与一个框坐标另差 0.003、1 像素。
    - 已排除：依赖（依赖清单与本机镜像逐字相同）、核数与线程数、numpy 的 BLAS 内核、AVX-512 的有无（4 台 runner 都有；本机用 qemu 去掉 AVX-512 后结果不变）。原因未定。
    - ssd 与 resnet18_qat 在 7 次 runner 运行（已知 4 种 CPU 型号）中都与本机逐字相同。
  - yolov5 的备选：A 容差比较；B 只接受已知的几组确切数值；C 改用 runner 上的数值逐字比较。
    - B：7 次 runner 运行已出现两组，加上本机共三组，新的 CPU 型号还可能出现新的一组。
    - C：Cloud Agent 中本地验证会失败，新的 CPU 型号也会打破它。
  - 答：按推荐 A。`SCORE_TOL` 0.02 约为观察到的最大得分差（0.013）的 1.5 倍；框坐标的最大差为 1，`BOX_TOL` 为 2。三个示例都按容差比较也被否决：ssd 与 resnet18_qat 没有差异，放宽只会降低灵敏度。
- **哪几个比较结果**：选 B，ONNX 的 `yolov5`、TensorFlow 的 `ssd_mobilenet_v1`、PyTorch 的 `resnet18_qat`。
  - 先选 yolov5：ONNX 是下游最常用的格式（rknn 例程仓与 rknn_model_zoo 仓几乎都走 `load_onnx`）；带量化数据集，模型与图片都入库，不联网，11 秒；检测结果有类别、得分与框，比分类更能反映量化后的数值；PR #1 已有逐字相同的基线。
  - 只跑 yolov5 不够：它不加载 torch 与 tensorflow（§2.1.2），这两个最大、最易出问题的依赖坏了它照样通过。
  - 备选：A 只跑 yolov5；C 只加 TensorFlow（下游只有 rknn_model_zoo 的 deeplabv3 用它）。
  - 两个新示例在本机连跑与全部 runner 上都逐字相同，所以逐字比较（plan §5.6）。
- **跑哪些示例**：作者定的规则：与 RV1106 有关的都跑并上传产物，能转换但板上不能运行的不构建。
  - 备选：只跑上面 3 个；离线能跑通的 13 个都跑；13 个再加 2 个要下载模型的。
  - 「板上能用」以 Rockchip 1.6.0 文档的明确说明为准（§2.1.2），CI 不能在板上验证。由此跳过动态 shape、两个自定义算子与生成 C++ 部署代码的示例；`replace_onnx` 要不要额外装 matplotlib 也就不必考虑。
  - 文档没排除的保留：`multi_batch` 在 `SUMMARY.md` 中注明未在板上验证；两个量化精度分析示例不产出板端模型，但分析的正是 `rv1106` 量化后的逐层误差，换模型时用得上（各示例的含义见 §2.1.3）。
  - 代价：CI 不再覆盖 toolkit 为 `rv1106` 转换动态 shape 与自定义算子模型的路径；以后换用支持这些功能的板子时再加回。
- **job 名**：`build-rknn-toolkit2-examples` 与 `build-rknpu2-examples`，不叫 `toolkit-smoke`：toolkit 的转换 API 就叫 `rknn.build()`，产物是正式的模型文件，不只是冒烟。
- **并发与缓存**：先串行，不引入 `actions/cache`。
  - 一共 14 个示例：toolkit 12 个，`rknpu2` 2 个（另一个 job，与前者并行，各约 1 秒）。toolkit 的 12 个在本 VM 串行 344 秒，runner 上整个 job 为 5 分 49 秒到 7 分 29 秒（plan §5.4），可以接受；太慢时再并发。
  - `actions/cache`：三个例程仓都没用，只有 luckfox-pico 仓的固件 workflow 用 `actions/cache@v6` 缓存 buildroot 下载；作者不想现在引入。改为每次下载 `resnet50v2.onnx` 并核对 SHA-256，缓存的写法留在注释中（§3.4）。

**Q3. `rknpu2` 交叉编译的范围与做法**

结论：只编 `RV1106_RV1103/` 的两个示例，原样运行上游的构建脚本（A）。

- **备选**：
  - A：只编 `RV1106_RV1103/` 的两个示例，原样运行上游的 `build-linux_RV1106.sh`，`RK_RV1106_TOOLCHAIN` 指向稀疏检出的 luckfox-pico SDK 工具链，做 uClibc 兼容性检查并上传 artifact。
  - B：范围同 A，但在 workflow 中直接调用 `cmake`（可把构建目录放在源码树外、并行编译）。
  - C：再编 `rknpu2/examples/` 中面向 RK356x / RK3588 Linux 的示例（armhf 用镜像中的 `gcc-arm-linux-gnueabihf`，aarch64 要另装工具链）。
- **推荐 A**：
  - 本仓服务于 Luckfox Pico（RV1103 / RV1106），其余示例面向 64 位 RK35xx 板子与 Android（PR #1 spec §2.6、§2.7）。
  - 用上游脚本验证的就是上游 README 的用法；`CMakeLists.txt` 把安装目录写死在源码树内，直接调用 `cmake` 也绕不开；每个示例只要 1 秒，并行没有意义。
- **答：按推荐 A**。
- **追问：本仓的 `rknn-toolkit2`、`rknn_toolkit_lite2`、`rknpu2` 是否都会构建**：都不从源码构建，三者的核心都是 Rockchip 只发布二进制的闭源件（PR #1 spec §2.3）。
  - `rknn-toolkit2`：whl 由 `build-image` 装进镜像，`build-rknn-toolkit2-examples` 验证它能转换并在模拟器推理。
  - `rknn_toolkit_lite2`：不安装也不测试。它是 RK35xx 板上用的 aarch64 包，Luckfox Pico 没有它（PR #1 spec §2.6、Q3）；即使在 arm64 runner 上能导入，`init_runtime` 也要打开板上的 NPU。
  - `rknpu2`：runtime（`librknnmrt` 等）是预编译库；只有 `RV1106_RV1103/` 两个示例从源码交叉编译，其余面向 RK3562 / RK356x / RK3588 的 Linux 与 Android 示例不编（§2.1.2）。
- **追问：要不要像 rknn 例程仓那样用 matrix，要不要写 run 摘要**：不用 matrix，补写 run 摘要。
  - matrix：rknn 例程仓的 `build-example` 用同一套步骤编 glibc 与 uClibc 两行。本仓的上游示例只能编 uClibc 一行（§2.1.1），没有 matrix 的维度。只为在页面上单独成框而写单元素 matrix 被否决：读的人会以为还有别的行。
  - run 摘要：rknn 例程仓的 `build-example` 不写摘要，照搬后结果只在日志与 artifact 中，而 toolkit job 有 `SUMMARY.md`。补写的内容见 §3.5。

**Q4. 怎么检出 1.5 GB 的文件树**

结论：每个 job 只稀疏检出需要的路径（A）。

- **备选**：
  - A：每个 job 用 `sparse-checkout` 只检出需要的路径（`build-image` 只要 `.cursor`，交叉编译只要约 13 MB 的 5 个目录），`actions/checkout` 自动加 `--filter=blob:none`。
  - B：照搬 rknn 例程仓，每个 job 默认检出（`fetch-depth: 1`，各下载 1.5 GB）。
- **推荐 A**：容器 job 已要拉取 4 GB 的镜像，再检出 1.5 GB 既慢又挤占 14 GB 的磁盘；`dev` 固定在 `v1.6.0`，上游路径不会变，漏掉路径时构建会明确失败。
- **代价**：各 job 的路径清单要人工维护，`build-image` 与 rknn 例程仓多一处差异。
- **答：按推荐 A**。

**Q5. 哪些 job 在 CI 镜像中运行**

结论：toolkit 示例、交叉编译与文档检查都在镜像中运行，与其他仓统一（A）。

- **备选**（镜像 4.14 GB，每个容器 job 拉取一次）：
  - A：照搬 rknn 例程仓，三者都在镜像中运行。
  - B：只有 toolkit 示例在镜像中，交叉编译与文档检查在 runner 上（runner 自带 CMake，文档检查 `apt-get install python3-markdown-it`）。
  - C：toolkit 示例与交叉编译在镜像中，文档检查在 runner 上。
- **推荐 C**：
  - toolkit 示例验证的就是镜像中的 toolkit，必须在镜像中；交叉编译在镜像中用的是与 Cloud Agent 相同的 CMake 与 binutils，CI 通过即 Agent 中可复现。
  - 文档检查只需要 markdown-it-py，runner 的 noble 源与镜像同为 3.0.0；放在 runner 上省一次 4 GB 的拉取，也不再依赖 `build-image`，修改 `.cursor/Dockerfile` 的 PR 上照常检查。
  - 代价：与其他仓多一处差异，CI 不再验证镜像中装有 `python3-markdown-it`。
- **追问：参考仓为什么把 markdown-it 装在镜像中**：
  - lvgl 仓 PR #16 开发期先在 runner 上运行，合并前改为容器 job，理由是「本机、Cloud Agent 与 CI 完全一致」（该仓 doc-check spec §2.2 的方案 D）。当时还发现 runner 已预装 `python3-markdown-it` 3.0.0-2。
  - rkmpi 仓 CI spec Q7 沿用：CI 与 Cloud Agent 用同一个包、同一个版本；runner 预装的包不受本仓控制，runner 镜像更新时可能变化；改 Dockerfile 的 PR 很少，与其他容器 job 一同跳过可以接受。
  - 本仓的代价只是多拉取一次镜像（44–53 秒，plan §5.4），改 Dockerfile 的 PR 同样很少。
- **答：A**，与其他仓保持统一；以后要改为 runner 上运行时各仓一起改。

**Q6. Dockerfile 中 Ubuntu 的 ARM 交叉工具链**

结论：注释掉 `gcc-arm-linux-gnueabihf`、`g++-arm-linux-gnueabihf`（B），并改正 PR #1 spec Q8 的说法。

- **背景**：PR #1 spec Q8 保留这两个包，理由之一是「下一个 PR 的交叉编译不必改 Dockerfile」，两份 Dockerfile 注释也写着供本 PR 交叉编译 `rknpu2/` 的示例。但 RV1106 示例只能用 SDK 的 uClibc 工具链（§2.1.1），这两个包在本仓没有用途。
- **备选**：
  - A：包行不动，只改注释，说明保留是为了与另外三个仓对齐。
  - B：注释掉这两个包，与 native 验证等三组的做法相同；镜像变小，但非注释行与另外三个仓不再相同。
  - C：把 uClibc 工具链装进镜像，CI 与 Agent 都不必再稀疏检出 luckfox-pico。
- **推荐 A**：
  - 四仓 Dockerfile 的非注释行相同便于同步，两个包只占镜像的一小部分。
  - C 要么复制 233 MB 的工具链进镜像、要么在构建时克隆 luckfox-pico，与另外三个仓的做法都不同，且使 Dockerfile 哈希随工具链变化。
- **追问：「没有 glibc 版 runtime」是什么意思，其他仓为何有 glibc，怎么对齐**：
  - 指 Rockchip 闭源的 `librknnmrt` 在 1.6.0 发布中只有 uClibc 版；rknn 例程仓的 glibc 版由 Luckfox 另行提供，上游 2.x 才自带（§2.1.1）。
  - 对齐的只是 Dockerfile：四仓的 apt 包行相同，Cloud Agent 环境一致，便于逐行同步。以后若要为 Luckfox 的 Ubuntu 固件编 glibc 版示例（需要引入 rknn 例程仓的 glibc 版 `librknnmrt`，即新增上游以外的文件），这两个包正好可用。
- **答：B**，既然本仓用不到就注释掉。
- **追问：其他仓是否也有用不到却启用的包**：
  - rknn 例程仓、rkmpi 仓、lvgl 仓的启用包都有用途，用不到的组已注释掉。ARM 交叉工具链用于三个仓 CI 的 glibc 编译行（`GLIBC_COMPILER=/usr/bin/arm-linux-gnueabihf-`）；lvgl 仓的 native 验证、`qemu-user`、preview 工具由其 `native-tests` 与 preview 步骤使用，两个例程仓都注释掉了这三组。
  - 文档检查、`start.sh` 的依赖各仓都用；B、C 类诊断与通用 CLI 是有意为 Agent 准备的工具，不对应代码中的用途。
  - luckfox-pico 仓的 Dockerfile 不分组，按 Luckfox SDK 官方的 apt 清单加 buildroot 的硬性依赖安装，未逐包核实。
  - 只有本仓因 PR #1 spec Q8 的误判留下了一组用不到的包。`build-essential` 本仓仍需要其中的 `make`（CMake 生成 Makefile），保留。

**Q7. 对下游的约定写在哪、CI 是否校验**

结论：约定写进 `.cursor/AGENTS.md`，CI 在运行示例前校验（A）。

- **备选**：
  - A：约定写进 `.cursor/AGENTS.md`（改 Dockerfile 的人必读），toolkit 层注释加一句指向它；`build-rknn-toolkit2-examples` 第一步校验约定（路径存在、属主 root、链接与 venv 解释器解析到 `/opt/uv/python/` 下的 3.11、依赖清单与 `uv pip freeze` 相同）。
  - B：只写文档，不校验。
  - C：单独新增一个约定文件（如 `.cursor/CONTRACT.md`），校验同 A。
- **推荐 A**：约定是镜像内容的一部分，最可能破坏它的是改 Dockerfile 的人，`.cursor/AGENTS.md` 正是他们改之前要读的文件；校验只多十几行 shell，破坏约定的 PR 在本仓 CI 中就失败，而不是等下游升级 digest 时才发现。C 多一个文件，内容与 `.cursor/AGENTS.md` 重复。
- **答：按推荐 A**。

**Q8. 依赖清单放在哪里**

结论：`/opt/rknn-toolkit2/requirements.freeze.txt`，在 toolkit 层末尾生成（A）。

- **备选**：
  - A：toolkit 层末尾生成 `/opt/rknn-toolkit2/requirements.freeze.txt`，在 venv 之外，下游复制整个 `/opt/rknn-toolkit2/` 时一并得到。
  - B：生成在 venv 内（`/opt/rknn-toolkit2/venv/requirements.freeze.txt`），只复制 venv 也能得到。
  - C：不改 Dockerfile，CI 把 `uv pip freeze` 写进 run 摘要与 artifact，下游也可在镜像中自己运行。
- **推荐 A**：
  - 清单与 digest 一一对应、永久保存；run 摘要与 artifact 90 天后过期，下游锁定的旧 digest 却一直有效，C 不能满足「升级 digest 时对比」。
  - venv 目录只放 uv 生成的内容（`bin/`、`lib/`、`pyvenv.cfg`、`.gitignore`、`CACHEDIR.TAG`）：uv 把它当作可重建的目录，`CACHEDIR.TAG` 还让备份等工具默认跳过它。清单描述的是本镜像这次 toolkit 安装，放在 `/opt/rknn-toolkit2/` 这一层，与下游评论中的示例路径相同。
  - B 的好处只在只复制 venv 的场景；下游复制的是整个 `/opt/uv/` 与 `/opt/rknn-toolkit2/`（rknn_model_zoo 仓 spec §3.4），A、B 都能随之复制。
- **追问：清单由什么生成、有什么用、是否强制检查**：
  - 由 `uv pip freeze` 生成（venv 是 uv 建的，没有 pip），每行一个 `包==版本`，共 58 个。
  - 用途是记录这个 digest 中实际装了什么：下游升级 digest 时 `diff` 两份清单即知依赖变化，Agent 排查问题时也能直接看。
  - 它不是锁文件，不约束安装；CI 只校验它与 venv 的 `uv pip freeze` 相同（Q7），即清单没有过期。
- **追问：多一行是否就多下载 3 GB**：Environment Build 复用层缓存（§2.3），改动 toolkit 层的 `RUN` 指令会让该层缓存失效并完整重装，所以会；镜像本身并未变大，清单只有几 KB。作者不在意这次重装的耗时；Q6 改了 apt 层，toolkit 层无论如何都会重装，单独成层也没有缓存上的好处，所以清单在 toolkit 层末尾生成，安装与记录在同一层完成（§3.9）。
- **答：按推荐 A**，在 toolkit 层末尾生成。

**Q9. 下游怎样找到最新的镜像**

结论：不加可变 tag，在约定中写明取法（A）。

- **背景**：tag 是 `.cursor/Dockerfile` 内容哈希的前 32 位，改注释也会变。
- **备选**：
  - A：不加 tag，约定中写明取法：`dev` 上 Dockerfile 的哈希即 tag，digest 取自 dev run 摘要页，附 `gh attestation verify` 的命令。
  - B：`dev` 上新建或强制重建镜像时再推一个可变 tag `dev`（指向同一 digest），下游用 `imagetools inspect …:dev` 取最新 digest 后再锁定。
- **推荐 A**：下游按 digest 锁定，升级是主动的、频率低，一条命令即可算出 tag；`build-image` 与其他仓保持只差镜像名。B 更方便，但可变 tag 容易被人不锁 digest 直接引用，且复用路径（不重建）也要决定是否移动它，`build-image` 的分流要改。
- **答：按推荐 A**。
- **追问：镜像是否没有 `latest`**：是的。rknn 例程仓同类镜像的 tag 只有 Dockerfile 哈希、PR 的临时 tag 与 `actions/attest` 推送签名用的 `sha256-<digest>`，本仓相同。

**Q10. 文档的写法规则**

结论：`docs/superpowers/AGENTS.md` 改为「写法」「格式」「改写已有文档」「检查」四节，删去「不硬折行」的说法；新增改写时核对信息的 `compare-tokens.py`；放进本 PR，以后由作者同步到其他仓库。

- **起因**：作者发现对话中的回答好读，写进 spec 后很难读（按旧写法，一个 QA 条目可达约 7.5 KB）。
- **原因**：
  - 追问按「同一主题并入原条目」都堆进一个条目，且按时间顺序记录，结论在最后。
  - 「不硬折行」被理解成「一个要点写成一行」，于是一个要点塞进问题、备选、理由与代价，用分号串成一整段。
  - 参考仓的 spec 本来就是这种写法，照搬了过来。superpowers 技能本身不规定写法。
- **写法规则的做法**：
  - 「写法」一节：先结论后依据；一个要点只讲一件事，一两句话写完，超过时拆成子项；比较用子项或表格，单元格只放短事实；术语先解释；引用放句末；只写当前结论（被否决的备选保留）。
  - 「不硬折行」删去：作者认为这是早期模型的问题，现在的模型不会在句子中间折行；根 `AGENTS.md`「提交约定」中「每条一行，不硬折行」同样删去。
  - 编号的两处修正：精简 plan 时保留 Task 标题、不重新编号（`check-samples.sh` 的样例与其他文档引用 Task 号）；QA 在 PR 合并后不再改动编号（提交说明、PR 评论与其他仓库会引用 Q 号）。
- **写法规则的答**：按上述做法；作者的 Cursor 用户规则（规则 3、5 的措辞）由作者另行修改。
- **追问：其他仓库没有本仓的上下文，只靠 `docs/superpowers/AGENTS.md` 够不够**：写新文档基本够，改写已有文档不够。
  - 只有原则没有范例：模型照着范例写比照着原则写稳定。
  - 改写已有文档还有「写法」一节没有覆盖的约束：编号会被其他文档与仓库引用、`check-samples.sh` 依赖某两份文档的原文、要核对信息有没有丢、只改结构与改事实分开提交。
  - `check-headings.py` 只查编号，不查信息有没有丢。
- **改写已有文档的做法**：
  - `docs/superpowers/AGENTS.md` 加「改写已有文档」一节，写明上面的约束，并以本 spec 的 Q2 与 §3.4 为范例（本仓用相对路径，同步到其他仓库时改为本仓合并后的固定提交链接）。
  - 核对方法做成 `tests/tools/docs/compare-tokens.py` 入库（§3.7），与 `check-headings.py` 一样可直接复制到其他仓库。
  - 不做成 skill：跨仓库会自动生效，但更重，且作者的规则中技能只作参考。`check-headings.py` 不加「单行过长」的检查：它由四个仓库共用，表格与链接容易误报，以后单独评估。
- **改写已有文档的答**：按上述做法。

**Q11. PR #1 的 spec 与 plan 是否按新写法改写**

结论：改写，作为本 PR 中单独的一个提交，放在回填 V5、V6 的提交之前。

- **理由**：PR #1 的文档有同样的问题，且更严重：spec 约 50 KB、plan 约 35 KB，spec 中超过 700 字节的单行有 9 处，Q7 一条约 5.5 KB。本 PR 的 spec 大量引用 PR #1 的 §2.3、§2.4、§3.3、Q7 等，两份写法一致读起来更顺；以后同步到其他仓库时也有现成的范例。
- **约束**：
  - 章节号、Q 号、Task 号、附录号不变：两份 Dockerfile 的注释、本 PR 的 spec 与 plan、rknn_model_zoo 仓的 spec 都引用它们。
  - 保留 `check-samples.sh` 要替换的原文（§2.1）。
  - 信息不删，只改结构；改写前后逐个比对行内代码、数字、链接与引用（`tests/tools/docs/compare-tokens.py`，§3.7）。
  - 只改结构的提交放在只改事实的回填提交之前，两个 diff 都容易审。
- **plan §5.5 合并前审查**：压缩逐轮的叙述（9.8 KB）；保留审查者分工与模型的表格、各轮汇总表、修正过的 4 条 Important，附录 A.6 的命令与教训不动。
- **答**：按推荐。
