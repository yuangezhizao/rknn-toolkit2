# GitHub Actions

改 `.github/workflows/` 下的 workflow 或排查 CI 失败前读本文件。设计与取舍见 spec [`2026-11-30-rknn-toolkit2-github-actions-ci-design.md`](../docs/superpowers/specs/2026-11-30-rknn-toolkit2-github-actions-ci-design.md)。CI 成功只证明 toolkit 示例能按 `rv1106` 转换并在模拟器推理、RV1106 示例能交叉编译；模拟器结果不代表 NPU 上的精度与速度，板上行为要用物理板子验证。

## toolkit 示例（`build-rknn-toolkit2-examples`）

- **清单**：job 级 `env` 中的 `RUN`（12 个）与 `SKIP`（11 个，每行「示例 原因」）。规则是「与 RV1106 有关、产物在 RV1106 板上能用的才运行」，能否用以 Rockchip 1.6.0 文档为准（spec §2.1.2）。
- **新示例**：`examples/` 下每个示例要恰好在两个清单之一，rebase 到新标签后多出来的示例在运行前报错，按上面的规则加入其一。
- **期望值**：`onnx/yolov5`、`tensorflow/ssd_mobilenet_v1`、`pytorch/resnet18_qat` 的模拟器结果与 job 级 `env` 中的 `EXPECTED_<示例>` 比较。
  - ssd_mobilenet_v1、resnet18_qat 要逐字相同。
  - yolov5 列在 `TOLERANCE_EXAMPLES` 中，按容差比较：类别、个数与顺序相同，得分相差不超过 `SCORE_TOL`（0.02），框坐标相差不超过 `BOX_TOL`（2 像素）。
  - yolov5 的量化结果随 runner 的 CPU 型号变化，原因未定（spec Q2）；日志与 `SUMMARY.md` 开头记有 CPU 型号，结果变化时先对照它。
  - toolkit 层的依赖不锁，月度无缓存重建后结果可能变化：确认新结果合理后更新期望值，或按 Dockerfile 注释固定依赖。
  - 失败的镜像已推到正式 tag，修好之前，之后的 PR 复用它也会失败。
- **目标平台**：每个示例的 `.py` 中 `target_platform='rk…'` 改为 `'rv1106'`，并断言至少替换 1 处；上游改了写法时这一步报错，不会静默按 RK3566 转换。
- **下载的模型**：`resnet50v2.onnx`（`onnx/resnet50v2` 与 `functions/accuracy_analysis` 共用）每次从 S3 下载并核对 SHA-256。S3 暂时不可用时重跑；频繁失败时按 workflow 注释加 `actions/cache`。
- **约定校验**：第一步校验对下游的约定（[`.cursor/AGENTS.md`](../.cursor/AGENTS.md)「对下游的约定」）；改动约定的路径、属主或依赖清单时这一步失败。
- **产物**：artifact `rknn-toolkit2_examples_rv1106` 中有模型、结果图、分析示例的逐层误差报告（`snapshot/*.txt`，逐层原始张量约 841 MB，不上传）、日志、`requirements.freeze.txt` 与 `SUMMARY.md`；`SUMMARY.md` 也写入 run 摘要页。这些 `.rknn` 是示例模型，没有对应的板端程序。
- **耗时**：示例依次运行、不并发，是本 workflow 最长的 job；太慢时再按 runner 的核数分组并发。

## RV1106 示例（`build-rknpu2-examples`）

- **范围**：只编 `rknpu2/examples/RV1106_RV1103/` 下的示例，清单在 job 级 `env` 的 `EXAMPLES` 中；新增示例时同步修改，漏加时编译前报错。其余 `rknpu2` 示例面向 RK35xx，没有 RV1106 的构建脚本。
- **工具链**：`RK_RV1106_TOOLCHAIN` 指向 CI 内 `yuangezhizao/luckfox-pico@dev` 的稀疏检出（`tools/linux/toolchain/`，跟随 `dev`，日志打印 SHA）。上游 `build-linux_RV1106.sh` 在该变量为空时打印提示后以 0 退出，所以先断言编译器存在。
- **构建**：原样运行上游脚本；`CMakeLists.txt` 把安装目录写死为源码树内的 `install/<示例>_Linux/`，CI 检出是一次性的。
- **兼容性检查**：可执行文件为 ELF32、ARM，interpreter `/lib/ld-uClibc.so.0`，`NEEDED` 有 `libc.so.0` 且没有 `libc.so.6`；`lib/*.so` 查除 interpreter 外的同样各项。不查版本上限（工具链与板上的 libc 出自同一 SDK）；不查 RPATH（上游写成构建机的绝对路径或相对当前目录的 `lib`，板上用 `LD_LIBRARY_PATH` 运行）。
- **产物**：artifact `rknpu2_RV1106_RV1103_examples_uclibc_on-ubuntu-24.04` 是两个部署目录，`SHA256SUMS` 覆盖全部文件；其中的模型是上游附带的、由 toolkit 1.2.2 与 1.5.2 转出。
- **run 摘要**：工具链的 SHA 与 gcc 版本、每个示例的产物数与兼容性结果、artifact 的文件数；编译失败时也会写，失败项在表中显示。

## CI 镜像

- **构建与复用**：CI 镜像 `ghcr.io/<owner>/rknn-toolkit2-ci` 只在 `dev` 上构建并 attest；`pull_request` 只复用 dest-lock（signer/source=`dev`）通过的 digest，失败即退出，不覆盖 GHCR。在非 `dev` 分支手动触发时同样只能复用：勾选 `force_rebuild`，或 tag 不存在需要首建时，`build-image` 在推送前报错退出。
- **tag**：取 `.cursor/Dockerfile` 内容哈希（含注释），所以修改该文件的 PR 在合并前 `build-image` 必然失败，三个容器 job 被跳过，合并后 `dev` 推送重建镜像才恢复。合并前要在 PR 上验证时，用只在开发期存在的临时提交把镜像推到 `pr-<PR 号>-<哈希>` 这类临时 tag，合并前用 rebase 删去（spec §2.4）。
- **dest-lock 失败**：不一定是投毒。正式 tag 存在但没有 `dev` 签名（如 run 在推送之后、签名之前中断）时同样报「强验证未通过」，宽松复验会打印实际的 signer/source 或「未取到 attestation」。确认 tag 不是外部推送的之后，在 `dev` 上手动触发并勾选 `force_rebuild`，重建并重新签名即可恢复。
- **排队**：`dev` 推送、手动触发与 `schedule` 的 run 排队而不互相取消，只有 `pull_request` 取消旧 run，以免在推送与签名之间被打断。
- **容器用户**：镜像末尾 `USER ubuntu`，三个容器 job 以 `options: --user 0` 运行（Actions 要求 job 容器为超级用户）。
- **体积**：镜像约 4 GB，三个容器 job 各拉取一次；`build-image` 每次 Dockerfile 改动与月度重建都要下载约 3 GB 的 toolkit 依赖。
- **run 摘要**：`build-image` 把触发事件、分支、镜像来源（复用、首建、强制重建）与完整镜像引用写入 run 摘要页；下游从这里取 digest。
- **月度重建**：`schedule` 每月 1 日北京时间 08:00 无缓存重建镜像并 attest，随后用新镜像运行全部容器 job；在 `dev` 上手动触发并勾选 `force_rebuild` 同样无缓存重建。fork 中 scheduled workflow 默认禁用，公开仓库 60 天无活动也会停用，停用时在 Actions 页或用 `gh workflow enable` 启用。
- **公开与下游**：镜像公开，有下游按 digest 引用，GHCR 中的旧版本不清理（[`.cursor/AGENTS.md`](../.cursor/AGENTS.md)「对下游的约定」）。

## 检出范围

- 各 job 只稀疏检出用到的路径：`build-image` 为 `.cursor`；`build-rknn-toolkit2-examples` 为 `rknn-toolkit2/examples`；`build-rknpu2-examples` 为 `RV1106_RV1103/`、`3rdparty/` 的 `stb` 与 `fp16`、`runtime/Linux/librknn_api/` 的 `include` 与 `armhf-uclibc`；`shellcheck` 为 `.cursor`、`.github`、`tests`；`doc-check` 为 `docs`、`tests`。
- 文件树有 1.5 GB，不要改回完整检出。示例引用了新的上游路径时同步修改，漏掉时构建会明确失败。

## 其他 job

- **`🐚 ShellCheck`**：在 runner 上直接运行（不用容器、不依赖 `build-image`），对 `.cursor/`、`.github/`、`tests/` 下的 `*.sh` 执行 `shellcheck -x -P SCRIPTDIR`，要求 0 条（含 style 级）；上游的 76 个脚本不在本仓维护范围。两份 Dockerfile 都不装 `shellcheck`，本地检查前 `sudo apt-get install -y shellcheck`。
- **`📝 文档检查`**（`doc-check`）：用同一镜像，每次完整运行，不按改动文件跳过：先 `tests/tools/docs/check-headings.py` 检查全部 spec 与 plan，再 `check-samples.sh` 运行检查器自身的样例（用法见 [`docs/superpowers/AGENTS.md`](../docs/superpowers/AGENTS.md)）。修改 `.cursor/Dockerfile` 的 PR 上它与其他容器 job 一同被跳过；只改 `.md` 的 `dev` 推送因 `paths-ignore` 不触发 workflow，文档在 PR 上已检查。`compare-tokens.py` 要人逐条确认结果，不在 CI 中运行。
- **`📏 检查根 AGENTS.md 的体积`**：单独的 workflow `agents-md-size.yml`，`dev` 的推送与指向 `dev` 的 PR 中改了根 [`AGENTS.md`](../AGENTS.md) 时触发，在 runner 上直接运行，所以只改 `.md` 的 `dev` 推送与改 Dockerfile 的 PR 上也照常检查；超过 8,192 字节时失败。超限时先按 lvgl 仓的[放置原则](https://github.com/yuangezhizao/luckfox_pico_lvgl_example/blob/11497f3d57d1e74eeade30a07e79a19c0f7f2369/docs/superpowers/specs/2026-11-01-lvgl-example-agents-md-slim-design.md) §3.1 把内容移到子目录说明或代码注释，再考虑调整预算。
