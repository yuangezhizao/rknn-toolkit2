# RKNN-Toolkit2 — GitHub Actions CI 实施计划

> **For agentic workers:** 作者同意本 PR 不必严格遵循 superpowers 的执行流程（根 `AGENTS.md`「优先级」）；按下面的 Task 顺序执行，复选框（`- [ ]`）用于跟踪。spec Q1–Q11 均已定，Task 2 起按此执行。

**Goal:** 以 rknn 例程仓 `dev`（`2bd2737`）为底为本仓新增 GitHub Actions：GHCR 镜像（provenance 签名与复用验证，公开并对下游约定 toolkit 的路径与依赖清单）、toolkit 示例（`rknn-toolkit2/examples/` 中与 RV1106 有关、产物在板上能用的 12 个示例全部按 `rv1106` 运行，核对版本，三个示例比较结果（两个逐字比较、yolov5 按容差），模型与分析结果作为 artifact 上传）、`rknpu2` RV1106 两个示例的 uClibc 交叉编译与兼容性检查、ShellCheck、文档检查（脚本入库）、根 `AGENTS.md` 体积检查，以及 `.github/AGENTS.md` 与相关说明；回填 PR #1 的 V5、V6。

**Architecture:** 推送 spec 与 plan、开草稿 PR、grilling（Task 1）；Dockerfile 注释（Task 2）；检查脚本入库（Task 3）；主 workflow 的 `build-image`、`build-rknn-toolkit2-examples`、`build-rknpu2-examples`（Task 4）；`shellcheck`、`doc-check`（Task 5）；体积检查 workflow（Task 6）；四份 `AGENTS.md`（Task 7）；本地 V1–V3（Task 8）；开发期 CI（Task 9）；按新写法改写 PR #1 的 spec 与 plan（Task 10）；回填 PR #1 文档、整理提交与 V5（Task 11）；按 runner 采样改为混合比较（Task 12）；补 rknpu2 的 run 摘要并合并提交（Task 13）；合并前审查与修复（Task 14）；作者执行的项（Task 15）。

**Tech Stack:** GitHub Actions（`ubuntu-24.04`）、GHCR、`actions/checkout@v7`（稀疏检出）、`docker/login-action@v4`、`actions/attest@v4`、`actions/upload-artifact@v7`、`gh attestation verify`、RKNN-Toolkit2 1.6.0（镜像中的 venv）、CMake、`arm-rockchip830-linux-uclibcgnueabihf`、Python 3 + markdown-it-py、ShellCheck、actionlint、Docker（临时安装）。

**Spec:** [`docs/superpowers/specs/2026-11-30-rknn-toolkit2-github-actions-ci-design.md`](../specs/2026-11-30-rknn-toolkit2-github-actions-ci-design.md)

---

## 1. Global Constraints

- 分支 `cursor/github-actions-ci-76b5`，起点 `origin/dev` `840f452`；PR 指向 fork `yuangezhizao/rknn-toolkit2` 的 `dev`，开发期为草稿，执行者不合并、不改为 ready（作者确认后再改）。
- 参考源取 rknn 例程仓 `dev` `2bd2737`（`/tmp/ref-rknn` 的克隆或固定提交的 raw 链接）。
- 不改上游的任何文件：每个 Task 结束时 `git diff --stat origin/dev --diff-filter=MDR` 只应出现 spec §3.1 列出的本仓文件（Dockerfile、三份 `AGENTS.md`、PR #1 的 spec 与 plan）；`git add` 只写明确的路径；PR #1 的 spec 与 plan 只在单独的提交中修改。
- 本地验证不得改写工作区：在 `git archive` 的副本或 `/tmp` 中构建与运行。
- 提交身份 `Cursor Agent <cursoragent@cursor.com>`，SSH 签名；创建或改写提交的 git 命令前加 `env -u GIT_AUTHOR_NAME -u GIT_AUTHOR_EMAIL -u GIT_COMMITTER_NAME -u GIT_COMMITTER_EMAIL`。本次 Run 的两个 co-author 钩子已是 `远哥制造 <yuangezhizao@users.noreply.github.com>`；推送前 `git log --format=%B origin/dev..HEAD | grep -i co-authored-by` 只应出现该地址。
- rebase（含 fixup、reword）与 `--amend` 保留 author time，不用 `--reset-author`、`--ignore-date`、`--date`、`--committer-date-is-author-date`。
- 提交信息按根 `AGENTS.md`「提交约定」：`<type>(<scope>): <emoji> <描述>`，正文为「- 」开头的要点，PR 写完整链接或 `owner/repo#N`；末尾 `Refs: docs/superpowers/specs/2026-11-30-rknn-toolkit2-github-actions-ci-design.md §X`；spec 与 plan 放在 PR 的最后一个提交。
- 推送用 Cloud Agent 自带的凭据（`git push -u origin cursor/github-actions-ci-76b5`）；创建、更新 PR 用 PR 管理工具，不用 `gh` 写操作；输出中的令牌先打码。
- 新增或修改的 `.sh` 跑 `shellcheck -x -P SCRIPTDIR`，要求 0 条；workflow 跑 actionlint。
- 提交、推送前运行文档检查：Task 3 之前用 `python3 /tmp/ref-rknn/tests/tools/docs/check-headings.py`，之后用入库的 `tests/tools/docs/check-headings.py`；不为 0 处时中止。

## 2. Review Focus

- **与 rknn 例程仓的差异是否只有预期部分**：`check-headings.py` 逐字相同；`check-samples.sh` 只差两份文档的路径与开头注释；`build-image` 只差镜像名、signer workflow、检出范围与出处注释；`agents-md-size.yml` 只差预算出处（附录 A.2）。
- **冒烟不会静默通过**：`target_platform` 的替换次数、模型头部的版本、检测结果都有断言，任一不符即失败（spec §3.4）。
- **交叉编译不会静默跳过**：`RK_RV1106_TOOLCHAIN` 显式检查（上游脚本在变量为空时以 0 退出）；`EXAMPLES` 漏示例时编译前失败；每个示例至少一个可执行文件通过兼容性检查（spec §3.5）。
- **PR 上不构建、不覆盖正式 tag**：最终形态下 `pull_request` 只复用 dev 签名镜像；开发期的临时提交（spec §2.4）不进最终历史。
- **稀疏检出覆盖每个 job 实际用到的路径**（spec Q4）。

## 3. 提交

提交以 `git log` 为准，拆分的约定见 spec §5。开发期 spec 与 plan 最先推送，修订以 fixup 并入对应提交；V4 用的临时提交只在开发期存在（附录 A.4），整理提交的做法与坑见附录 A.5。

## 4. Tasks

### Task 1：spec 与 plan，推送并开草稿 PR，grilling ✅

落地：草稿 PR [yuangezhizao/rknn-toolkit2#2](https://github.com/yuangezhizao/rknn-toolkit2/pull/2)；grilling 的问题与答复见 spec §8（Q1–Q11），作者在 PR 评论中提出的下游需求见 Q1、§2.6。

- [x] `check-headings.py` 0 处；提交 spec 与 plan，推送，开草稿 PR。
- [x] 作者确认没有待定问题后开始 Task 2。

### Task 2：两份 Dockerfile ✅

落地：`.cursor/Dockerfile`、`.cursor/Dockerfile.luckfox_pico`。

- ARM 交叉工具链一行注释掉并写明原因（spec Q6）；toolkit 层末尾生成依赖清单，注释指向 `.cursor/AGENTS.md` 的约定（spec Q8、§3.11）；分组注释的 spec 指针改写（spec §3.9）。
- 两份的 toolkit 层逐字相同（§5.1）。

### Task 3：文档检查脚本入库 ✅

落地：`tests/tools/docs/` 下三个可执行脚本，结果见 §5.1。

- `check-headings.py` 与 rknn 例程仓逐字相同；`check-samples.sh` 只改两份文档的变量（`S1129`、`P1129`）与开头注释；`compare-tokens.py` 本仓新写（spec Q10）。

### Task 4：主 workflow 的 `build-image`、`build-rknn-toolkit2-examples`、`build-rknpu2-examples` ✅

落地：`.github/workflows/rknn-toolkit2-ci.yml`。

- `build-image` 与 rknn 例程仓的差异见 §5.1（spec §3.3）；两个示例 job 按 spec §3.4、§3.5，`run:` 只用环境变量，可在 CI 镜像中原样执行（附录 A.3）。

### Task 5：`shellcheck`、`doc-check` ✅

落地：同一 workflow 的两个 job，只加稀疏检出与 spec §3.6 的文件列表；`doc-check` 是容器 job（spec Q5）。

### Task 6：体积检查 workflow ✅

落地：`.github/workflows/agents-md-size.yml`，预算出处改为本仓 PR #1 spec §3.5，检出只取根目录的文件。

### Task 7：四份 `AGENTS.md` ✅

落地：新增 `.github/AGENTS.md`；更新根 `AGENTS.md`（7,436 字节，含「提交约定」一行，spec Q10）、`.cursor/AGENTS.md`（含 spec §3.11 的对下游约定）；`docs/superpowers/AGENTS.md` 整篇重写（spec Q10）。相对链接都存在（spec §3.10）。

### Task 8：本地 V1–V3 ✅

- [x] 结果见 §5.1–§5.3；V1 与参考仓的比较按附录 A.2，V2、V3 按附录 A.3。

### Task 9：开发期 CI（V4） ✅

- [x] 按附录 A.4 加临时提交，核对全部 job、artifact 与耗时；再推一个改坏 spec 标题的临时提交，确认只有 `📝 文档检查` 失败；结果见 §5.4。

### Task 10：按新写法改写 PR #1 的 spec 与 plan ✅

落地：单独一个提交，在回填提交之前；只改结构、不改事实（spec Q11）。

- 章节号、Q 号、Task 号、附录号不变，`check-samples.sh` 要替换的原文保留（`docs/superpowers/AGENTS.md`「改写已有文档」）。
- plan §5.5 压缩逐轮的叙述，保留审查者分工与模型的表格、各轮汇总表与修正过的 4 条 Important，附录 A.6 的命令（含 `pi -p --no-session --no-skills --no-extensions`）不动。
- 核对结果见 §5.1。

### Task 11：回填 PR #1 文档、整理提交、V5、精简 plan ✅

- [x] 回填 PR #1：plan Task 8 勾选、spec 状态行改为 V5、V6 已通过（指向本 spec §2.5），改正 PR #1 spec Q8 中交叉工具链的说法（spec Q6）；单独一个提交。
- [x] 整理提交，删去临时提交，spec 与 plan 移到末尾（附录 A.5）。
- [x] V5 见 §5.5；精简本 plan（已入库的初稿与全文换成指针），更新 PR 正文。

### Task 12：按 runner 采样改为混合比较 ✅

落地：workflow 的 `TOLERANCE_EXAMPLES`、`SCORE_TOL` 与比较脚本，日志与 `SUMMARY.md` 中的 CPU 型号；spec Q2、§3.4、§4、§6 与 `.github/AGENTS.md`（§6 第 3、4 条）。

- 采样见 §5.6（做法见附录 A.6）；本机验证与反例见 §5.2、§5.3；开发期 CI 见 §5.4，最终形态见 §5.5。
- 调查用的 spike 分支 `cursor/runner-cpu-spike-76b5` 已删去。

### Task 13：补 rknpu2 的 run 摘要并合并提交 ✅

落地：`build-rknpu2-examples` 的「📝 写入 run 摘要」一步与兼容性检查中的结果记录；spec §3.5、Q3、§5 与 `.github/AGENTS.md`（§6 第 5 条）。

- 本机验证见 §5.2。开发期 CI 没有跑：只触发、不等待时，PR 上的下一次推送会把它取消（附录 A.4）；摘要在合并后 dev 的 run 中查看。

### Task 14：合并前审查与修复 ✅

- [x] 三个只读审查者并行审查 `7503f50`，结果见 §5.7；GitHub 上的 Codex 代码审查与安全审查没有发现问题。
- [x] 修复 4 条 Important 与作者同意的 Minor，不采纳的 3 条与原因见 §5.7。workflow 与 `AGENTS.md` 的修改并入各自的提交，提交标题与正文用 `exec git commit --amend -F` 改写（附录 A.5）。
- [x] 本机验证（§5.2、§5.3）：V1 的静态检查；按附录 A.3 原样执行 toolkit 示例 job；取结果的 `grep` 与比较脚本用含长类别名、两位类别号的样例测试；toolkit 示例与 `SUMMARY.md` 两步的失败路径用反例测试。
- [x] 增量复审：三位审查者只审 `7503f50` 之后的改动，B 复跑附录 A.1 与 A.3，结果记入 §5.7。
- [x] 推送；spec 状态行与 PR 正文改为审查后的状态。
- [x] 全量复审：三位审查者对 `475ce43` 再做一次全量审查，8 条 Minor 已修复（§5.7）。
- [x] Codex 安全审查对 `f8355c1` 提出 1 条 P2（有写权限的人可在自己的分支上发布 GHCR 镜像）：按作者决定记为已知风险（spec §6），在线程中回复取舍，线程保留未解决；跨仓修复列入 spec §7。
- [x] Codex 安全审查对 `07f592f` 提出 3 条 P2：按作者决定都不修改，在线程中回复取舍、不标记解决；spec §6 补记依赖不锁对下游的影响（§5.7）。

### Task 15：作者执行的项

- [x] tailnet SSH：作者 11-30 从本地机器执行 `ssh ubuntu@cursor-agent-for-rknn-toolkit2-c4abb7a4` 登录成功、`ssh root@…` 被拒（spec §2.5）。
- [ ] 合并后（V6）：`push(dev)` 的 `build-image` 走可信首建并 attest；可选在 GHCR 包页面删除临时 tag；下一个 PR 的 CI 走 dest-lock 复用，结果记入下一个 PR。
- [ ] 首个 dev 签名镜像发布后，在 `rknn-toolkit2-ci` 的 Package settings → Danger Zone 改为 Public（不可逆，spec §2.6）；未登录时 `docker buildx imagetools inspect ghcr.io/yuangezhizao/rknn-toolkit2-ci:<tag>` 能取到 digest；把 `build-rknn-toolkit2-examples` 通过的那个 run 的 tag 与 digest 告知 rknn_model_zoo 仓 PR #1（spec §3.11）。

## 5. 验证证据

Task 1 前的现状实测见 spec §2.1、§2.5。以下在本 VM（8 核）于 2026-11-30 执行。

### 5.1 V1 静态检查

- actionlint 1.7.12 对两个 workflow 0 条（含其调用的 ShellCheck）；ShellCheck 0.9.0 对 `.cursor/install.sh`、`.cursor/start.sh`、`tests/tools/docs/check-samples.sh` 0 条。
- `check-headings.py` 4 个文件 0 处；`check-samples.sh` 115 个全部符合，从其他目录运行结果相同。
- 与 rknn 例程仓比较：
  - `check-headings.py` 逐字相同；`check-samples.sh` 只差开头注释与两份文档的变量名、路径。
  - `build-image` 及其以上只差显示名、schedule 注释、检出范围与两处注释；镜像名、signer workflow 经名称替换后相同。
  - `shellcheck`、`doc-check` 只差检出范围、文件列表与注释；`agents-md-size.yml` 只差文件名、检出范围与预算出处。
- 两份 Dockerfile 去掉注释后只少 ARM 交叉工具链一行、toolkit 层多依赖清单一行；toolkit 层（含注释）两份逐字相同。
- 根 `AGENTS.md` 7,436 字节；四份 `AGENTS.md` 的相对链接都存在；`git diff --name-only origin/dev --diff-filter=MDR` 只有 spec §3.1 列出的修改。
- `compare-tokens.py`：以改写前的提交、`HEAD`、不存在的提交运行，退出码依次为 1、0、2。
- 对 Task 10 改写的 PR #1 文档运行 `compare-tokens.py`：spec 394 个标记，缺失 0 个；plan 276 个标记，缺失 14 个，都出自删去的 §5.5 逐轮叙述（提交号、逐轮引用的 § 与命令片段），没有漏掉的事实。

### 5.2 V2 本机镜像

- Docker 28.5.2（`fuse-overlayfs`）；`docker build --check` 两份均无告警。
- `.cursor/Dockerfile`：64 秒（apt 层 25 秒、toolkit 层 19 秒），3.94 GB（改前 4.14 GB）；`Dockerfile.luckfox_pico`：3 分 26 秒，4.03 GB。
- 两份镜像中都没有 `arm-linux-gnueabihf-gcc`；依赖清单 58 个包，与 `uv pip freeze` 相同；`RKNN()` 正常。活动镜像中 `make`、`cmake` 存在，markdown-it-py 3.0.0。
- 在活动镜像中以 `--user 0` 原样执行三个容器 job 的全部 `run:`（`git archive` 的副本）：
  - `doc-check`：8 秒，4 个文件 0 处、样例 115 个全部符合。
  - `build-rknpu2-examples`：2 秒，工具链 luckfox-pico `665c7f1`（gcc 8.3.0），两个示例编译成功并通过兼容性检查，`SHA256SUMS` 11 行。
  - `build-rknn-toolkit2-examples`：327 秒；约定校验通过（58 个包）；清单核对为 23 个示例（运行 12、跳过 11）；12 个全部通过，三个示例的结果与期望值相同；`SUMMARY.md` 与写入 run 摘要的内容相同。
  - Task 12 改动后再次原样执行：12 个全部通过，ssd 与 resnet18_qat 逐字相同、yolov5 在容差内；日志与 `SUMMARY.md` 都写有 `runner CPU：Intel(R) Xeon(R) Processor，8 核`。actionlint 与 ShellCheck 仍为 0 条。
  - Task 13 改动后原样执行 `build-rknpu2-examples` 的全部步骤：通过，摘要写有工具链 `665c7f1`、gcc 8.3.0、两个示例 ✅、artifact 11 个文件。本地运行时容器内的 git 要先 `git config --global --add safe.directory '*'`，CI 中由 `actions/checkout` 处理。
    - 反例：编译后删去 yolov5 的可执行文件，兼容性检查退出 1，摘要照常写出，该示例为 0 个可执行文件、❌。
    - 没有兼容性检查的结果时（编译失败），两个示例都写「未运行（编译失败，见日志）」。
  - Task 14 修复后原样执行 toolkit 示例 job：12 个中 11 个照常通过，三个比较结果的示例与期望值相符；另 1 个是改坏的分析示例，见 §5.3。
    - 取结果的 `grep` 在三个比较的示例上取到的行与期望值逐字相同；在 tflite 等示例的日志中也能取到 `[ 42] score:` 这类两位类别号的行。
    - actionlint 与 ShellCheck 仍为 0 条。

### 5.3 V3 门禁的反例

| 反例 | 结果 |
|---|---|
| 工具链目录为空 | 退出 1：`找不到 …-gcc` |
| `EXAMPLES` 删去 `rknn_mobilenet_demo` | 编译前退出 1：`RV1106_RV1103/ 下的示例未加入 EXAMPLES：rknn_mobilenet_demo` |
| 删去 yolov5 的可执行文件 | 退出 1：`… 中没有可执行文件` |
| 用 glibc 工具链编出的程序替换 yolov5 的可执行文件 | 退出 1：interpreter 为 `/lib/ld-linux-armhf.so.3`、`NEEDED` 有 `libc.so.6`、没有 `libc.so.0` |
| 正常产物 | 退出 0 |

toolkit 示例（在镜像中运行修改了 `env` 或文件的步骤，§6 第 2–4 条改动之后）：

| 反例 | 结果 |
|---|---|
| `EXPECTED_ONNX_YOLOV5` 第四行得分改为 runner 上出现过的 0.328 | 退出 0 |
| `EXPECTED_ONNX_YOLOV5` 第四行得分改为 0.320（超出 0.02 的容差） | 退出 1：`第 4 行得分：0.341，应为 0.32 ± 0.02` |
| `EXPECTED_ONNX_YOLOV5` 第五行类别改为 truck | 退出 1：`第 5 行类别：bus，应为 truck` |
| `EXPECTED_TENSORFLOW_SSD_MOBILENET_V1` 第一行得分改为 0.767 | 退出 1：`… 与 EXPECTED_TENSORFLOW_SSD_MOBILENET_V1 不逐字相同` |
| `EXPECTED_PYTORCH_RESNET18_QAT` 第二行得分改为 0.000195 | 退出 1：`… 与 EXPECTED_PYTORCH_RESNET18_QAT 不逐字相同` |
| 比较脚本单独测试（容差 0.02、2） | §5.6 中两组 runner 数值：退出 0；得分差 0.021、类别改变、框差 3 像素、少一行：退出 1 |
| yolov5 的 `test.py` 改为 `target_platform = 'rk3566'` | 退出 1：`找不到 target_platform='rk…'`，后续核对同时报错 |
| `SKIP` 删去 `pytorch/yolov5` | 运行前退出 1：`pytorch/yolov5 在 RUN 与 SKIP 中出现 0 次` |
| `RESNET50V2_SHA256` 改为全 0 | 下载步骤退出 1：`sha256sum` 报 `FAILED` |
| 依赖清单属主改为 `ubuntu` | 约定校验退出 1：`属主为 ubuntu，应为 root` |
| 依赖清单多一行 | 约定校验退出 1：`依赖清单与 venv 的 uv pip freeze 不同` |
| `/usr/local/bin/python3.11` 改指向系统 Python | 约定校验退出 1：`未解析到 /opt/uv/python/ 下的 3.11` |
| 只运行两个分析示例 | 退出 0；产物只有两份 `snapshot/*.txt` 与日志，共 748 KB |
| 分析示例建出 `snapshot/` 后以 3 退出，后面跟一个普通示例 | 退出 1：报「退出码 3」，后一个示例照常运行，最后列出 1 个失败项 |
| 依赖清单为空 | 约定校验退出 1：`依赖清单为空` |
| 依赖清单缺失、示例没有运行时生成 `SUMMARY.md` | 退出 0；表中一行「未运行：前面的步骤失败，见日志」 |

### 5.4 V4 开发期 CI（2026-11-30，北京时间）

- 首次推送后两个 workflow 即为 `active`；最终形态的 [run 46410876412](https://github.com/yuangezhizao/rknn-toolkit2/actions/runs/46410876412)：`build-image` 报 `pull_request：只复用 dev 签名镜像` 后失败，三个容器 job 被跳过，ShellCheck 通过；[run 46410876465](https://github.com/yuangezhizao/rknn-toolkit2/actions/runs/46410876465) 体积检查通过（7,359 / 8,192 字节）。
- 临时提交 1（PR 上构建临时 tag）：[run 46414855079](https://github.com/yuangezhizao/rknn-toolkit2/actions/runs/46414855079)，20:03–20:12。
  - `build-image` 2 分 51 秒：apt 层 22 秒、toolkit 层 22 秒、导出 6 秒、推送 96 秒；临时 tag `pr-2-37594ac1d1b373dce07ce995801d4728`，digest `sha256:500b0862…`，不 attest。
  - 三个容器 job 初始化容器（拉取镜像）各 44–53 秒；`doc-check` 与 `build-rknpu2-examples` 各约 1 分 9 秒，均通过；ShellCheck 6 秒。
  - `build-rknn-toolkit2-examples` 6 分 2 秒，12 个示例共 4 分 39 秒；11 个通过，`onnx/yolov5` 的结果与期望值不同（§6 第 3 条）。
  - artifact：`rknn-toolkit2_examples_rv1106` 解压后 73 MB（zip 63.6 MB），`rknpu2_RV1106_RV1103_examples_uclibc_on-ubuntu-24.04` 解压后 13 MB（zip 11.1 MB）；依赖清单与本机镜像逐字相同。
  - 镜像压缩后的大小：GHCR 的包为私有，用本机同一份 Dockerfile 的镜像估算，`docker save` 经 `gzip -1` 后 1.46 GB。
- 同一临时提交上的第二次 run：[run 46416685189](https://github.com/yuangezhizao/rknn-toolkit2/actions/runs/46416685189)，换了一台 runner，yolov5 的结果与第一次相同（0.334、0.705、533），其余 job 通过。
- 改为容差比较后：[run 46428776124](https://github.com/yuangezhizao/rknn-toolkit2/actions/runs/46428776124)，21:28–21:40，全部 job 通过。
  - `build-image` 6 分 11 秒（推送 109 秒），临时 tag 的 digest `sha256:ac1431e8…`。
  - `build-rknn-toolkit2-examples` 5 分 49 秒，12 个示例全部通过；artifact 解压后 73 MB，含 10 个 `.rknn` 与 `SUMMARY.md`。
  - `rknpu2` 的 artifact 解压后 13 MB，`sha256sum -c` 11 个文件全部通过。
- 临时提交 2（spec 的 `## 4.` 改为 `## 9.`）：[run 46430982172](https://github.com/yuangezhizao/rknn-toolkit2/actions/runs/46430982172)，只有 `📝 文档检查` 失败，报 2 处章号不连续，退出码 1；其余 job 通过。
- 临时提交都在整理提交时删去，最终历史中没有它们。
- Task 12 改为混合比较后，重新加入临时提交 1：[run 46854419442](https://github.com/yuangezhizao/rknn-toolkit2/actions/runs/46854419442)（2026-12-02，17:46–17:56），全部 job 通过。
  - 日志打印 `runner CPU：INTEL(R) XEON(R) PLATINUM 8573C，4 核`；yolov5 为 0.334 那一组（§5.6），在容差内；ssd 与 resnet18_qat 逐字相同。
  - `build-rknn-toolkit2-examples` 7 分 29 秒，12 个示例全部通过；`build-image` 2 分 38 秒。

### 5.5 V5 最终形态（2026-11-30，北京时间）

- 整理后的 [run 46433419566](https://github.com/yuangezhizao/rknn-toolkit2/actions/runs/46433419566)，21:55：`build-image` 报 `pull_request：只复用 dev 签名镜像` 与 tag `37594ac1d1b373dce07ce995801d4728` 不存在后失败，三个容器 job 被跳过，ShellCheck 通过。
- [run 46433419827](https://github.com/yuangezhizao/rknn-toolkit2/actions/runs/46433419827) 体积检查通过（7,359 / 8,192 字节）。
- Task 12 整理后：[run 46857131431](https://github.com/yuangezhizao/rknn-toolkit2/actions/runs/46857131431)（2026-12-02，18:02）结果相同，[run 46857131517](https://github.com/yuangezhizao/rknn-toolkit2/actions/runs/46857131517) 体积检查通过。
- Task 13 合并提交、精简文档后：[run 46864340488](https://github.com/yuangezhizao/rknn-toolkit2/actions/runs/46864340488)（2026-12-02，18:45）结果相同，[run 46864340309](https://github.com/yuangezhizao/rknn-toolkit2/actions/runs/46864340309) 体积检查通过。
- Task 14 修复后：[run 46876431091](https://github.com/yuangezhizao/rknn-toolkit2/actions/runs/46876431091)（2026-12-02，19:58）结果相同，[run 46876431133](https://github.com/yuangezhizao/rknn-toolkit2/actions/runs/46876431133) 体积检查通过（7,436 / 8,192 字节）。

### 5.6 runner 采样与指令集排除（2026-12-02，北京时间）

spike 分支 `cursor/runner-cpu-spike-76b5` 上的 [run 46851192385](https://github.com/yuangezhizao/rknn-toolkit2/actions/runs/46851192385)，17:27–17:30：4 个并行 job 使用临时 tag 的同一镜像，按 `rv1106` 运行三个示例。4 台 runner 都是 4 核，都支持 AVX-512（`avx512f`、`avx512_vnni`、`avx512_bf16`）。

| runner | CPU | yolov5 第 4 个 person | bus | 第 3 个框 ymax |
|---|---|---|---|---|
| 1、2 | Intel Xeon 6975P-C | 0.334 | 0.705 | 533 |
| 4 | AMD EPYC 9V45 | 0.334 | 0.705 | 533 |
| 3 | AMD EPYC 9V74 | 0.328 | 0.705 | 533 |
| 本机 | Intel Xeon（AVX-512） | 0.341 | 0.702 | 534 |

- yolov5 其余数值在各处相同；与期望值的最大差为得分 0.013、坐标 1，`SCORE_TOL` 据此取 0.02（§6 第 4 条）。
- `tensorflow/ssd_mobilenet_v1`、`pytorch/resnet18_qat` 在 4 台 runner 上与期望值逐字相同；加上 §5.4 的三次 run，共 7 次 runner 运行；已知型号的 runner CPU 有 4 种（§5.4 最后一次为 Intel Xeon Platinum 8573C，yolov5 为 0.334 那一组）。
- 本机排除指令集：
  - `OPENBLAS_CORETYPE` 为 Haswell、SandyBridge、Prescott 与默认时，yolov5 的结果都与期望值逐字相同。
  - 用 qemu-user 8.2.2 以 `-cpu EPYC-Milan`、`-cpu Haswell` 运行，numpy 报告没有任何 AVX-512 特性，结果仍与期望值逐字相同。
  - 所以差异不来自 AVX-512 的有无，也不来自 numpy 的 BLAS；原因未定，没有测同一台机器反复运行是否稳定。

### 5.7 合并前审查（2026-12-02，北京时间）

三个只读审查者并行审查 `7503f50` 的全部改动，各在 `/tmp` 的 detached worktree 中工作，不改文件、不做 git 与 `gh` 的写操作。

| 审查者 | 模型 | 范围 | 结果 |
|---|---|---|---|
| A 代码与构建 | gemini-4-neon-high | workflow 的正确性与安全、与参考仓的差异、Dockerfile、最新 CI | 2 条 Important、3 条 Minor |
| B 事实与复现 | gemini-4-neon-high | 文档与 PR 正文中的事实与引用；复跑附录 A.1–A.3、V1 与 `compare-tokens.py` | 2 条 Important、5 条 Minor；复跑全部通过 |
| C 规范与表述 | gemini-4-neon-high | 用户规则、`AGENTS.md` 的约定、提交说明、PR 标题与正文 | 3 条 Important、8 条 Minor |

- 表中合计 7 条 Important，核实后为 4 条：B、C 关于 spec 将来时的两条是同一问题；A 的「`SUMMARY.md` 一步在依赖清单缺失时退出」只发生在约定校验已失败之后，与 C 的「PR 正文裸写 PR #1」一样按严重程度的定义归为 Minor。
- 核实后的 Important：
  - toolkit 示例的循环中，分析示例若在建出 `snapshot/` 后、写出 `*.txt` 前失败，`cp` 匹配不到文件，`set -e` 会中止整个循环，违背「某个失败时继续其余示例」（spec §3.4）。
  - 附录 A.1、A.3 缺 `python3-yaml` 与 `/tmp/extract-steps.py` 的准备，新环境照抄会失败。
  - spec 残留实施前的将来时（「V4 中记录」「待 V2 确认」「预计 8–12 分钟」）。
  - `.cursor/AGENTS.md` 同时引用两份 spec，「spec Q9」会被读成 CI spec 的 Q9。
- 4 条 Important 与作者同意的 Minor 都已修复（Task 14）。
- 不采纳的 3 条：
  - `gcc --version | head -1` 的 SIGPIPE：输出远小于管道缓冲且一次写出，不会触发；参考仓同样写法。
  - workflow 注释的句中换行与「例程构建」的说法：在照搬参考仓的块中，附录 A.2 的比较依赖逐字一致，留待各仓一起改。
  - spec 表格单元格偏长、一句中的交叉引用超过两处：大面积改写的风险大于收益；只拆 `.github/AGENTS.md`（改 workflow 前必读）中最长的一条。

增量复审（修复后的 `615145b`，三位审查者不变，只审 `7503f50` 之后的改动）：

| 审查者 | 结果 |
|---|---|
| A 代码与构建 | 上一轮 4 条 workflow 问题均已修复，未发现新问题；单独测试了比较脚本、`grep` 与 `find` 的边界情况 |
| B 事实与复现 | 上一轮 6 条均已修复；复跑附录 A.3 三个容器 job 全部以 0 退出；1 条 Minor（Task 12 对 §6 的引用） |
| C 规范与表述 | 上一轮 10 条均已修复；2 条 Minor（§5.2、§5.3 的「修改前、修改后」写法；本节条数未对上） |

- 3 条 Minor 已修复，没有 Critical 与 Important，满足合并门槛。

作者要求再做一次全量复审（`475ce43`，三位审查者与模型不变，范围同首轮）：

| 审查者 | 结果 |
|---|---|
| A 代码与构建 | 未发现需要修改的问题 |
| B 事实与复现 | 4 条 Minor；复跑附录 A.2、A.3 与 `compare-tokens.py` 全部通过，核对了 18 个 run |
| C 规范与表述 | 5 条 Minor |

- 没有 Critical 与 Important。去重后 8 条 Minor（Task 14 标题的 ✅ 两人都提出），按作者的决定全部修复，修完不再复审。
- Codex 的安全审查对 `f8355c1` 提出 1 条 P2，见 Task 14 与 spec §6；对 `1a88f32` 没有发现问题；对 `07f592f` 提出 3 条 P2（`docker/login-action` 未锁 SHA、依赖没有带哈希的锁文件、uClibc 工具链跟随 `dev`），都已在 spec §6 记为已知风险，在线程中回复取舍、不标记解决。
- Codex 的代码审查对 `1a88f32` 提出 1 条 P2：`upload-artifact` 的 zip 会让 rknpu2 部署目录丢失可执行权限。下载 [run 46854419442](https://github.com/yuangezhizao/rknn-toolkit2/actions/runs/46854419442) 的 artifact 实测，3 个可执行文件与 2 个 `.so` 为 `-rwxr-xr-x`、其余 7 个文件为 `-rw-r--r--`，`unzip` 解压后仍可执行，与实测不符，在线程中附证据回复并标记解决。

## 6. 与计划的偏离

1. **`tensorflow/ssd_mobilenet_v1` 检出 8 个框**：计划按 car、person 共 7 个框写期望值，实际还有一个 bicycle。期望值按实际的 8 行写；三次运行（单独、4 个并发、串行）逐字相同，`resnet18_qat` 与 yolov5 同样三次相同。
2. **只上传 `snapshot/` 中的 `*.txt`**（作者同意）：`accuracy_analysis` 的 `snapshot/` 有 841 MB，其中 `golden/`、`simulator/` 是逐层的原始张量（各约 420 MB），逐层误差报告只是 `error_analysis.txt`（13 KB）与 `map_name_to_file.txt`（17 KB）。上传整个 `snapshot/` 时 artifact 约 913 MB（计划时估计约 80 MB）；`quantize_algorithm_mmse` 的 `snapshot/` 只有这两个文本文件（24 KB）。只上传 `snapshot/*.txt` 后 artifact 解压后约 73 MB；原始张量需要时在本地运行该示例生成。
3. **yolov5 改为容差比较**（作者同意，spec Q2）：计划中三个示例都逐字比较，但 yolov5 的量化结果随 runner 的 CPU 型号变化（§5.6）。本机第 4 个 person 为 0.341、bus 0.702、第三个框 ymax 534；runner 上为 0.334 或 0.328、0.705、533。
   - 依赖清单与本机镜像逐字相同，不是依赖漂移。
   - 本机以 8 核、限制为 4 核（`--cpuset-cpus 0-3`）、`OMP_NUM_THREADS=1` 运行，结果都与期望值相同，与线程数无关。
   - `ssd_mobilenet_v1`（同样量化）与 `resnet18_qat`（QAT，不量化）在全部 runner 上与期望值逐字相同，仍逐字比较；各示例的 `.rknn` 与本机的不逐字节相同。

4. **容差的取值**（作者同意，spec Q2）：与期望值的最大差为得分 0.013、坐标 1（§5.6）。
   - `SCORE_TOL` 取 0.02，约为最大差的 1.5 倍；`BOX_TOL` 取 2。
   - 「只接受已知的几组数值」被否决：7 次 runner 运行已出现两组，本机是第三组，新的 CPU 型号还可能出现新的一组。

5. **补 rknpu2 的 run 摘要并合并提交**（作者同意）：
   - rknn 例程仓的 `build-example` 不写 run 摘要，本仓照搬后 rknpu2 job 的结果只在日志与 artifact 中；toolkit job 有 `SUMMARY.md`，两者不对称。
   - 提交按 spec §5 的约定合并为 10 个。

## 附录 A

只记以后还会用到、容易踩坑、不容易自己写出的部分；workflow 中已有的步骤（稀疏检出的路径、构建与兼容性检查的命令）以入库的 workflow 为准。都在本仓根目录运行。

### A.1 本地准备

```bash
git clone -q -b dev https://github.com/yuangezhizao/luckfox_pico_rknn_example.git /tmp/ref-rknn   # 参考仓，A.2 与 A.3 用
# uClibc 工具链只取 tools/linux/toolchain，整仓有数 GB
git clone -q --depth 1 --filter=blob:none --sparse -b dev https://github.com/yuangezhizao/luckfox-pico.git /tmp/luckfox-pico
git -C /tmp/luckfox-pico sparse-checkout set tools/linux/toolchain
sudo apt-get install -y shellcheck python3-yaml   # 本 VM 与镜像都没有；python3-yaml 供 A.3 的 extract-steps.py
```

- `extract-steps.py` 不入库：按 A.3 中的链接，把参考仓 CI plan 附录 A.3 的脚本写入 `/tmp/extract-steps.py`。

- actionlint 从 `rhysd/actionlint` 的 release 下载到 `/tmp`，不装进仓库。
- Docker 按 rknn 例程仓 PR #1 plan 附录 A.2 临时安装（该仓已克隆在 `/tmp/ref-rknn`）。

### A.2 与 rknn 例程仓的差异（同步参考仓时复用）

两个 workflow 的文件名、镜像名不同，先把名称替换成占位符再比较，剩下的才是真正的差异：

```bash
K=/tmp/ref-rknn
diff $K/tests/tools/docs/check-headings.py tests/tools/docs/check-headings.py && echo headings-same
diff $K/tests/tools/docs/check-samples.sh tests/tools/docs/check-samples.sh
diff $K/.github/workflows/agents-md-size.yml .github/workflows/agents-md-size.yml
diff <(sed -n '/^  build-image:/,/^  build-example:/p' $K/.github/workflows/build-luckfox-rknn-example.yml | sed '$d; s/build-luckfox-rknn-example/WF/g; s/luckfox-rknn-example-ci/IMG/g') \
     <(sed -n '/^  build-image:/,/^  build-rknn-toolkit2-examples:/p' .github/workflows/rknn-toolkit2-ci.yml | sed '$d; s/rknn-toolkit2-ci\.yml/WF.yml/g; s/rknn-toolkit2-ci/IMG/g')
```

### A.3 在 CI 镜像中原样执行 workflow 的步骤（改 workflow 时复用）

步骤脚本用 rknn 例程仓 CI plan 附录 A.3 的 `extract-steps.py` 从 workflow 中提取（[`2bd2737` 中的原文](https://github.com/yuangezhizao/luckfox_pico_rknn_example/blob/2bd2737c0d6b4694384385b72b34adf45cd560ba/docs/superpowers/plans/2026-11-28-rknn-example-github-actions-ci.md)），job 级与步骤级 `env` 导出为变量，每个 `run:` 一个脚本。

```bash
sudo docker build -q -f .cursor/Dockerfile -t rknn-tk2-ci:active "$(mktemp -d)"   # Dockerfile 不 COPY，用空目录作构建上下文
for job in build-rknn-toolkit2-examples build-rknpu2-examples doc-check; do python3 /tmp/extract-steps.py .github/workflows/rknn-toolkit2-ci.yml $job /tmp/ci-$job; done
ws=/tmp/v2-ws; sudo rm -rf $ws; mkdir -p $ws; git archive HEAD | tar -x -C $ws
for job in build-rknn-toolkit2-examples build-rknpu2-examples doc-check; do
  extra=""; [ $job = build-rknpu2-examples ] && extra="-v /tmp/luckfox-pico:/ws/luckfox-pico:ro"
  sudo docker run --rm --user 0 -v $ws:/ws $extra -v /tmp/ci-$job:/steps:ro -w /ws \
    -e GITHUB_WORKSPACE=/ws -e GITHUB_STEP_SUMMARY=/ws/summary-$job.md -e IMAGE=rknn-tk2-ci:active rknn-tk2-ci:active \
    bash -c "git config --global --add safe.directory '*'; for s in /steps/*.sh; do bash \"\$s\" || exit 1; done" > /tmp/v2-$job.log 2>&1; echo "$job rc=$?"
done
```

- `--user 0`：镜像末尾 `USER ubuntu`，Actions 的 job 容器以 root 运行，本地也要一样。
- `IMAGE`、`GITHUB_STEP_SUMMARY`：toolkit 的「生成 SUMMARY.md」一步读 `IMAGE`（CI 中来自 `build-image` 的输出），未设置时因 `set -u` 退出；两个示例 job 都向 `GITHUB_STEP_SUMMARY` 写摘要。
- `safe.directory`：挂载进来的 luckfox-pico 属主不是 root，容器内的 `git rev-parse` 会拒绝；CI 中由 `actions/checkout` 处理。
- 步骤脚本取自工作区，检出副本取自 `HEAD`：改了 workflow 未提交时照样生效，改了示例或脚本要先提交，或改用 `tar` 复制工作区。
- 反例：复制某一步的脚本，改其中导出的 `env` 后单独运行；toolkit 示例那一步依赖前一步下载的 `resnet50v2.onnx`，单独运行前先跑下载那一步。

### A.4 在 PR 上验证容器 job（改 `.cursor/Dockerfile` 的 PR 复用）

同 rknn 例程仓 plan 附录 A.4：临时提交在 `build-image` 构建步骤的 `env` 加 `PR_NUMBER: ${{ github.event.pull_request.number }}`，`pull_request` 分支改为构建并推送 `pr-${PR_NUMBER}-${TAG}`（`REBUILT` 保持 `false`，不 attest）。

- 同一 PR 的新推送会取消正在运行的 run：下一个临时提交要等上一个 run 结束再推；只想触发、不等结果时不必加临时提交，推最终形态时它会被取消。
- 验证后在整理提交时删去（附录 A.5）。

### A.5 整理提交（rebase 前后的核对与坑）

rknn 例程仓 plan 附录 A.5 的脚本把 spec 与 plan 的提交移到末尾；本 PR 另用到下面几点。

- 合并提交时在 todo 中把被并入的提交写成 `fixup`，紧跟 `exec git commit -q --amend -F <说明文件>` 改写说明；只改说明时同样用 `exec`。被并入提交的 author time 不保留，用的是目标提交的。
- 删去临时提交：todo 中删去含「🚧 临时」的行。
- 核对：
  - 整理前记下 `git rev-parse HEAD^{tree}`（有临时提交时，在 worktree 中 `git revert --no-commit` 后取 `git write-tree`），整理后文件树应相同。
  - 保留下来的提交 `git log --format=%aI` 与整理前相同；每个提交 `git cat-file -p` 中有 SSH 签名；`Co-authored-by` 只有 noreply 地址。
  - 逐个提交用 `git archive` 检出到 `/tmp` 跑 V1 的检查；没有 `.github/` 的提交不要把它写进 `git archive` 的路径，否则整条命令失败。
- 推送：`git push --force-with-lease=<分支>:<远端当前的提交号>`，先用 `git ls-remote origin refs/heads/<分支>` 取得。写本地整理前的 HEAD 时，若它含未推送的提交，推送会以 `stale info` 被拒。

### A.6 在多个 runner 上采样（期望值在 runner 上失效、要看结果随 CPU 怎么变时复用）

- 从 `dev` 开 spike 分支，只放一个临时 workflow：`on: push` 限于该分支，主 workflow 只在 `dev` 的推送与 PR 上运行，不会被触发；不开 PR，用完删去分支。
- `strategy.matrix` 设 4 个相同的 job，`fail-fast: false`，便于分到不同的 runner；容器用已有的镜像 tag（合并后用 dev 签名镜像，开发期用 `pr-…` 临时 tag），`credentials` 用 `GITHUB_TOKEN`，`permissions` 加 `packages: read`。
- 每个 job 先打印 `/proc/cpuinfo` 的 `model name` 与 `avx2`、`avx512f` 等特性，再按 `rv1106` 运行要比较的示例，用与主 workflow 相同的 `grep` 与空白归一化取结果，写入 run 摘要。
- 在本机排除 CPU 特性：
  - `OPENBLAS_CORETYPE=Haswell` 等值改变 numpy 所用 OpenBLAS 的内核。
  - `sudo apt-get install -y qemu-user` 后，用 `qemu-x86_64 -cpu Haswell /opt/rknn-toolkit2/venv/bin/python test.py` 模拟没有 AVX-512 的 CPU，yolov5 一次约 5 分钟；numpy 的 `numpy.core._multiarray_umath.__cpu_features__` 可确认进程看到的特性。
