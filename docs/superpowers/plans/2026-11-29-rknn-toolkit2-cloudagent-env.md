# RKNN-Toolkit2 — Cloud Agent 环境实施计划

> **For agentic workers:** 作者同意本 PR 不必严格遵循 superpowers 的执行流程（rknn 例程仓根 `AGENTS.md`「优先级」，本 PR 移植后即为本仓根 `AGENTS.md`）；按下面的 Task 顺序执行，复选框（`- [ ]`）用于跟踪。

**Goal:** 把 rknn 例程仓 `dev`（`2bd2737`）的 Cloud Agent 环境移植到本仓，并在两份镜像中预装 RKNN-Toolkit2 1.6.0：uv、Python 3.11 于 `/opt/uv/python`、venv 于 `/opt/rknn-toolkit2/venv`，属主 root。在当前 VM 用临时安装的 Docker 完成 V1–V4。

**Architecture:** 推送 spec 与 plan、开草稿 PR，等作者审阅（Task 1）；两份 Dockerfile（Task 2）；JSON 与脚本（Task 3）；三份 `AGENTS.md`（Task 4）；V1 静态检查（Task 5）；V2–V4（Task 6）；整理提交、精简 plan、PR 正文与合并前审查（Task 7）；作者在 Cursor 中做 V5、V6（Task 8）。

**Tech Stack:** Dockerfile、bash、uv、Python 3.11、RKNN-Toolkit2 1.6.0、ShellCheck、Docker（临时安装）、`gh`。

**Spec:** [`docs/superpowers/specs/2026-11-29-rknn-toolkit2-cloudagent-env-design.md`](../specs/2026-11-29-rknn-toolkit2-cloudagent-env-design.md)

---

## 1. Global Constraints

- **分支**：`pi/cloudagent-env`，起点 `dev` `b25dada`（= `v1.6.0`）；PR 指向 fork `yuangezhizao/rknn-toolkit2` 的 `dev`，开发期为草稿，执行者不合并。
- **参考源**：一律取 rknn 例程仓 `dev` `2bd2737`。本机用 `git -C /home/ubuntu/luckfox_pico_rknn_example show 2bd2737:<路径>`；附录命令改用固定提交的 raw 链接。
- **不改上游的任何文件**：每个 Task 结束时 `git diff --stat dev --diff-filter=MDR` 应为空，`git status --short` 只出现本 Task 的文件；`git add` 只写明确的路径。
- **提交身份**：作者与提交者均为 `Cursor Agent <cursoragent@cursor.com>`（`~/.gitconfig`），SSH 签名。
  - 创建或改写提交的 git 命令前加 `env -u GIT_AUTHOR_NAME -u GIT_AUTHOR_EMAIL -u GIT_COMMITTER_NAME -u GIT_COMMITTER_EMAIL`。
  - 推送前 `git log --format=%B dev..HEAD | grep -i co-authored-by` 只允许 `远哥制造 <yuangezhizao@users.noreply.github.com>`。
- **保留 author time**：rebase（含 fixup、reword）与 `--amend` 都不用 `--reset-author`、`--ignore-date`、`--date`、`--committer-date-is-author-date`。
- **提交信息**：按 rknn 例程仓根 `AGENTS.md`「提交约定」，`<type>(<scope>): <emoji> <描述>`；正文为「- 」开头的要点，写原因、不写过程；PR 写完整链接或 `owner/repo#N`；末尾 `Refs: docs/superpowers/specs/2026-11-29-rknn-toolkit2-cloudagent-env-design.md §X`。
- **推送与 `gh` 写操作**：用作者账户（附录 A.5）。`~/.gitconfig` 的 `insteadOf` 会把 GitHub 地址改写成环境注入的令牌，过期时推送报 `Invalid username or token`。输出中的令牌先打码。
- **检查**：新增或修改 `.sh` 先跑 `shellcheck -x -P SCRIPTDIR`，要求 0 条；提交、推送前用 rknn 例程仓的 `check-headings.py` 检查 spec 与 plan，不为 0 处时中止。
- **Docker**：只为验证临时安装（spec §2.9 时已装），不写入仓库；镜像名用 `rknn-tk2-env:active`、`rknn-tk2-env:alt`。

## 2. Review Focus

- **与 rknn 例程仓的差异是否只有预期部分**：`environment.json`、`install.sh` 逐字相同；`start.sh` 只差 `repo_slug`；Dockerfile 去掉注释后只多出 spec §3.3 的 apt 组与 toolkit 层（附录 A.1）。
- **toolkit 层**：
  - whl 的地址与 SHA-256、两条约束；torch 的 CPU 索引只用于 torch；两条安装都 `--no-build`。
  - uv 锁定 tag 与 digest；`--exclude-newer` 与 Python 的锁定方法只在注释中。
  - root 安装且位于 `USER ubuntu` 之前；`python3.11` 链接在 `/usr/local/bin`；venv 不进 PATH。
- **注释是否都改成了本仓**：不再出现 RKNN 例程、`install/`、`build.sh` 等例程仓的说法；没有本仓不存在的文件路径。
- **`AGENTS.md` 的事实**：分支规则、toolkit 的路径与用法、不能 `pip install rknn-toolkit2`、1.6.0 的约束与 spec §2 一致；根文件 ≤ 8,192 字节。

## 3. 提交

- 按改动对象拆分为 5 个（spec §5）：Dockerfile、JSON 与脚本、根与 `.cursor/` 的 `AGENTS.md`、spec 与 plan 的格式规则、spec 与 plan；以 `git log` 为准。
- 开发期 spec 与 plan 最先推送供作者审阅，审阅后的修订以 fixup 并入。
- Task 7 用 `git rebase -i --autosquash dev` 整理，并把 spec 与 plan 的提交移到末尾（附录 A.4）。

## 4. Tasks

### Task 1：spec 与 plan，推送并开草稿 PR，等作者审阅 ✅

落地：草稿 PR [yuangezhizao/rknn-toolkit2#1](https://github.com/yuangezhizao/rknn-toolkit2/pull/1)。

- [x] `check-headings.py` 0 处；推送 spec 与 plan，用作者账户开草稿 PR。
- [x] 作者审阅：实施前的追问以 fixup 并入 spec（Q11–Q13 与 Q10、Q11、Q12 的追问）；作者确认没有待定问题后开始 Task 2。
- [x] 作者审阅完成 spec 与 plan（2026-11-29）。实施后的追问与修订同样并入对应提交：
  - Q7 的追问：torch 为何单独以 `--no-deps` 安装、末尾为何 `uv pip check`。
  - 作者要求 whl 改从本 fork `yuangezhizao/rknn-toolkit2` 的同一提交下载：SHA-256 不变，两份镜像重新构建并转换 yolov5 通过。
  - 之后的锁定 uv、两条安装加 `--no-build` 与合并前审查见 Task 7、§6 第 7–9 条。

### Task 2：两份 Dockerfile ✅

落地：`.cursor/Dockerfile`、`.cursor/Dockerfile.luckfox_pico`。

- 原有非注释行不变。
- 新增「toolkit 运行库」apt 组与 toolkit 层：两份逐字相同，位于 apt 层之后、Tailscale 层之前。
- 注释改写为本仓（§6 第 1、2 条）。

### Task 3：`environment.json`、`install.sh`、`start.sh` ✅

落地：`.cursor/environment.json`、`.cursor/install.sh` 与 rknn 例程仓逐字相同，`.cursor/start.sh` 只改 `repo_slug="rknn-toolkit2"`。

### Task 4：三份 `AGENTS.md` ✅

落地：根 `AGENTS.md`（7,034 字节）、`.cursor/AGENTS.md`、`docs/superpowers/AGENTS.md`；相对链接均存在（§6 第 3 条）。

### Task 5：V1 静态检查 ✅

- [x] 结果见 §5.1。

### Task 6：V2–V4 ✅

- [x] 结果见 §5.2–§5.4。

### Task 7：整理提交、精简 plan、PR 正文与合并前审查 ✅

- [x] `git rebase -i --autosquash dev`：6 个 fixup 并入，spec 与 plan 的提交移到末尾；author time 不变、每个提交带签名、rebase 前后文件树相同（附录 A.4）。
- [x] 精简 plan：已完成 Task 只留落地指针与勾选，补验证证据与偏离。
- [x] `--force-with-lease` 推送，更新 PR 正文，改为 ready，不合并。
- [x] 改为 ready 后作者的追问与修订（Task 1 第 3 条）仍并入对应提交：
  - 最后一个提交用 `--amend`，其余用 fixup 加 autosquash；只改提交说明时在 todo 中插入 `exec git commit --amend -F <说明>`。
  - 每次都核对文件树、author time 与签名后 `--force-with-lease` 推送。
- [x] 合并前审查（§5.5，作者要求，§6 第 7 条）：共八轮，4 条 Important 与 22 条 Minor 均已修正并入对应提交。
  - 第一轮 3 个只读审查者并行审查全量改动；第二至四轮每次修正后只审修改。
  - 第五轮按第一轮的配置做全量验证；第六轮审查全量验证之后的改动（含 `--no-build`）；第七轮在合并前再做一次全量验证；第八轮审查第七轮之后同步文档的修改。
  - Codex Security Review 的第 1 条 P2：按作者决定锁定 uv（§6 第 8 条），已在评论线程回复并标记解决。
  - 第 2 条 P2（锁定全部 Python 依赖）：作者维持 spec Q7 的不锁，另加 `--no-build` 只装 wheel（§6 第 9 条），已回复说明，线程保留未解决。

### Task 8：作者在 Cursor 中执行 V5、V6（下一个 PR 开发时） ✅

合并后，作者在 Cursor 中为本 fork 首次启动 Cloud Agent（合并前不要启动，spec §6）：

- [x] saved environment 的 **environment.json location** 指向本仓 `.cursor/environment.json`。
- [x] V5：首个 Build `SUCCEEDED`，`install.sh` exit 0；记录 Build 耗时（含 4.4 GB 的完整克隆与 2.9 GB 的 toolkit 层）。
- [x] V6：
  - `whoami` 为 `ubuntu`；主机名 `cursor-agent-for-rknn-toolkit2-<bcId 前 8 位>`；tailnet SSH 成功、`root` 被拒。
  - `/opt/rknn-toolkit2/venv/bin/python` 可直接转换模型：先 `git clone --depth 1 -b dev https://github.com/yuangezhizao/luckfox_pico_rknn_example.git /tmp/ex`，再运行附录 A.2 中 `bash -euo pipefail -c '…'` 引号内的命令。
  - 运行时 `/src` 换成仓库根目录的绝对路径（命令中途会 `cd /tmp/c/convert`，不要用 `.` 或 `$PWD`），`/ex` 换成 `/tmp/ex`。
- [x] 结果记入下一个 PR 的 spec：GitHub Actions CI spec [`2026-11-30-rknn-toolkit2-github-actions-ci-design.md`](../specs/2026-11-30-rknn-toolkit2-github-actions-ci-design.md) §2.5。

## 5. 验证证据

2026-11-29 在当前 VM（pi）执行；Docker 为 spec §2.9 实测时按 rknn 例程仓 PR #1 plan 附录 A.2 临时安装（`docker-ce` 28.5.2，存储驱动 `fuse-overlayfs`）。

### 5.1 V1 静态检查

- `environment.json`、`install.sh` 与 rknn 例程仓 `2bd2737` 逐字相同；`start.sh` 只差第 3 行 `repo_slug`；`environment.json` 是合法 JSON。
- 两份 Dockerfile 去掉注释行后，与 rknn 例程仓相比只多出 `libgl1`（24.04 另有 `libglib2.0-0t64`）一行与 toolkit 层（附录 A.1）。
- `.cursor/` 6 个文件模式均为 `100644`；ShellCheck 0.9.0 对 `install.sh`、`start.sh` 0 条；`check-headings.py` 0 处；根 `AGENTS.md` 7,034 字节；`git diff --stat dev --diff-filter=MDR` 为空。
- 新增 apt 包：两个 FROM 的 `dpkg-query` 都没有 `libgl1`；`ubuntu:24.04` 没有 `libglib2.0-0t64`，`luckfox_pico:1.0` 已有 `libglib2.0-0`。

### 5.2 V2 镜像

| 项 | `rknn-tk2-env:active` | `rknn-tk2-env:alt` |
|---|---|---|
| `docker build --check` | 无告警 | 无告警 |
| 体积 | 4.14 GB（apt 层 994 MB、toolkit 层 2.94 GB、uv 44 MB） | 4.22 GB（FROM 745 MB、apt 层 402 MB、toolkit 层 2.94 GB） |
| toolkit 层耗时 | 22.5 秒；`uv pip check`：All installed packages are compatible | 23.9 秒；同左 |
| 默认用户 | `ubuntu` uid 1000，`HOME=/home/ubuntu`，`sudo -n` 可用 | 同左（`useradd` 创建） |
| 新增包 | `libgl1` 1.7.0-1build1、`libglib2.0-0t64` 2.80.0-6ubuntu3.10 | `libgl1` 1.4.0-1（`libglib2.0-0` 2.72.4 为 FROM 自带） |
| 注释掉的包 | `qemu-user`、`libsdl2-dev`、`imagemagick`、`xvfb` 均不在 | 同左 |
| 路径与属主 | 见表下 | 同左 |
| 解释器 | `python3.11` → `/opt/uv/python/…`，3.11.18；系统 `python3` 3.12.3，`markdown_it` 3.0.0 | `python3.11` 3.11.18；系统 `python3` 3.10.12，`markdown_it` 1.1.0 |

路径与属主：`/opt/uv/python`（90 MB）、`/opt/rknn-toolkit2/venv`（2.8 GB）、`/usr/local/bin/uv` 属主 root；`ubuntu` 写 venv 报 Permission denied；`~/.local/bin` 不存在；无 `UV_*` 环境变量。

### 5.3 V3 toolkit

两份镜像结果相同，以 `ubuntu` 身份、仓库与 rknn 例程仓只读挂载（附录 A.2）：

- **版本**：`rknn-toolkit2` 1.6.0+81f21f4d、`numpy` 1.26.4、`setuptools` 81.0.0、`torch` 1.13.1+cpu、`tensorflow` 2.14.0、`onnx` 1.14.1、`onnxruntime` 1.16.0、`onnxoptimizer` 0.3.8、`protobuf` 3.20.3、`opencv-python` 4.11.0.86；无 `nvidia-*`。
- **转换**：按 rknn 例程仓 README 的参数转换 3 个模型，均成功，头部 `"version":"1.6.0+81f21f4d"`。
  - 大小与入库模型各差 4 字节：yolov5 7,589,755 / 7,589,751、retinaface 651,563 / 651,567、facenet 3,557,770 / 3,557,766。
  - 原因未查：`rv1103` 与 `rv1106` 等长，而 `retinaface` 的转换产物与入库模型同为 `rv1103` 也差 4 字节。
  - 另外，`convert.py` 两处都写 `rv1103`，入库的 `yolov5.rknn`、`facenet.rknn` 为 `rv1106`（spec §7）。
- **模拟器**：上游 `examples/onnx/yolov5`（改为 `rv1106`）推理结果为 person 0.884 / 0.868 / 0.825 / 0.341、bus 0.702，与 spec §2.4 相同。
- 前后 `git status --short` 相同。

### 5.4 V4 `install.sh`

两份镜像均为：

- 预建 `~/.cursor`（755）后以 `sudo -n -E` 连续运行两次，退出码 0 / 0；ED25519 host key 指纹不变。
- `~/.cursor/skills`、`grilling/` 为 `ubuntu:ubuntu 750`，`SKILL.md` 为 `ubuntu:ubuntu 644`，SHA-256 `10ff989e…`（与 rknn 例程仓相同）。
- `openssh-server` 活动版 `1:9.6p1-3ubuntu13.20`、备选版 `1:8.9p1-3ubuntu0.18`。

### 5.5 合并前审查

结论：八轮审查共 4 条 Important、22 条 Minor，均已修正并入对应提交；第五、七两轮按第一轮的配置做全量验证，都没有 Critical 与 Important，满足合并门槛。审查方法见附录 A.6。

**审查者与模型**：各用一份独立克隆，以无头 `pi -p --no-session --no-skills --no-extensions` 运行，审查结果互不传递；只读靠提示词约束，不是沙箱（附录 A.6）。

| 审查者 | 模型 | 范围 | 参加的轮次 |
|---|---|---|---|
| B1 事实与复现 | `github-copilot/gemini-4-neon:high` | 事实、数值、引用与链接；按原文复跑附录 A.1–A.4（A.4 只用假 todo）与 V2–V4，镜像以 `review-*` 标签重建 | 第一、五、七轮 |
| B2 事实核对 | `openai-codex/gpt-6-astra:high`（作者选的 `gpt-6.2-astra` 对 ChatGPT 账户的 Codex 不可用） | 不复跑，交叉核对文档、已入库文件、PR 正文与提交说明 | 第一、五、七轮 |
| C 规范与表述 | `github-copilot/gemini-4-neon:high` | PR 标题、正文、评论、提交说明、三份 `AGENTS.md`、spec 与 plan 是否符合约定 | 第一、五、七轮 |
| R1 逐条确认 | `openai-codex/gpt-6-astra:high` | 上一轮的问题是否修好、修改是否引入新问题、未改的提交是否逐字未变 | 第二轮 |
| R2 新事实与复现 | `github-copilot/gemini-4-neon:high` | 新写入的事实取证、按原文复跑新的 V6 步骤、改写后的提交说明 | 第二轮 |
| R3 | `openai-codex/gpt-6-astra:high` | 把审查过程补记进文档的改动 | 第三轮 |
| R4 | `github-copilot/gemini-4-neon:high`（换一个模型家族） | 锁定 uv 与第三轮的两条修正 | 第四轮 |
| R6 | `openai-codex/gpt-6-astra:high` | 第五轮之后的全部改动（含 `--no-build`）与同期的 PR 评论 | 第六轮 |
| R8 | `github-copilot/gemini-4-neon:high` | 第七轮之后同步文档的修改与 PR 正文 | 第八轮 |

**各轮汇总**：

| 轮次 | head | 审查者 | Important | Minor |
|---|---|---|---|---|
| 第一轮（全量） | `1055eec` | B1、B2、C | 3 | 9 |
| 第二轮 | `f54386a` | R1、R2 | 0 | 2 |
| 第三轮 | `7df3526` | R3 | 1 | 1 |
| 第四轮 | `850e7bd` | R4 | 0 | 2 |
| 第五轮（全量验证） | `c5867f4` | B1、B2、C | 0 | 2 |
| 第六轮 | `6bd4887` | R6 | 0 | 0 |
| 第七轮（全量验证） | `714af5e` | B1、B2、C | 0 | 5 |
| 第八轮 | `d99e1d6` | R8 | 0 | 1 |

**修正过的 4 条 Important**：

1. 备选 Dockerfile 的注释称「系统 Python 装不上」，与其 3.10 能装的实测相反；两份 Dockerfile 同步改写，toolkit 层含注释仍逐字相同（第一轮）。
2. `.cursor/Dockerfile` 与 PR 正文写「只能加载 1.6.0 转出的模型」，与 spec §2.5 矛盾，改为「1.6.0 及更早」（第一轮）。
3. Task 8 的 V6 步骤依赖 `docker run` 的挂载路径，补上克隆例程仓与路径替换（第一轮）。
4. 附录 A.6 称审查者「互不可见」「碰不到推送凭据」：审查者与执行者同一用户、同一 `HOME` 且开放 `bash`，`test -r ~/.config/gh/hosts.yml` 为真，只读只靠提示词约束；改为如实描述（第三轮）。

**Codex 的意见**：

- 对 `7df3526` 的 Security Review 提出锁定 uv 镜像（P2），作者决定锁定（§6 第 8 条）；对 `850e7bd` 的 Code Review 与 Security Review 均无新意见。
- 对 `c5867f4` 的 Security Review 提出第 2 条 P2（[评论](https://github.com/yuangezhizao/rknn-toolkit2/pull/1#discussion_r4732365953)）：toolkit 层从 PyPI 实时解析依赖，没有锁文件与哈希。作者坚持不锁（spec Q7 的追问），两条安装加 `--no-build`（§6 第 9 条）；已回复，线程保留未解决，作为已知风险的记录。
- 第六轮的提示词注明「已知且接受」只豁免是否锁版本这项取舍本身。执行者对 R6 的重点项做了抽查：Codex 回复中的 6 处文件行号链接都指向对应的行，7 个链接都返回 200；镜像内 `uv pip install --dry-run --no-build` 对 `antlr4-python3-runtime==4.9.3` 报 `has no usable wheels`，其余依赖只用 wheel 也能解析。
- 第七轮 B1 复跑 V1–V4、附录 A.1–A.5 与 Task 8 的 V6，55 个外部链接全部返回 200。

## 6. 与计划的偏离

1. **`libglib2.0-0t64` 经实测确认**：`ubuntu:24.04` 只装 `libgl1` 时导入 `cv2` 报缺 `libgthread-2.0.so.0`，补装后正常；`luckfox_pico:1.0` 的 FROM 已有 `libglib2.0-0`，只加 `libgl1`。
2. **toolkit 层末尾加 `uv pip check`**：torch 以 `--no-deps` 单独安装，用它确认后续解析没有留下缺失或冲突的依赖；构建失败时直接停在这一层。
3. **根 `AGENTS.md` 的结构**：rknn 例程仓的「项目与构建」改为「项目」与「使用 toolkit」两节，去向表的例程说明与模型转换两行换成 toolkit 文档一行。
4. **推送账户**：
   - remote 中由环境注入的令牌已过期，推送用 `gh` 中作者账户的凭据（附录 A.5）。
   - 改为 ready 后环境又刷新了 `~/.config/gh/hosts.yml`，`gh` 只剩 `cursor` 账户，推送报 `Permission to yuangezhizao/rknn-toolkit2.git denied to cursor[bot]`（403），作者重新 `gh auth login` 后推送。
5. **ShellCheck**：当前 VM 没有，临时 `apt-get install shellcheck`（0.9.0），未写入 Dockerfile（同 rknn 例程仓）。
6. **whl 改从本 fork 下载**：作者在 Task 7 之后要求，下载地址从 `airockchip/rknn-toolkit2` 改为 `yuangezhizao/rknn-toolkit2` 的同一提交，注释与 spec §3.3 同步。SHA-256 不变；两份镜像重新构建（只有 toolkit 层失效重建，约 26 秒），`uv pip check` 通过，转换 yolov5 的结果与 §5.3 相同。
7. **合并前审查**：
   - 原计划的最终审查为执行者自审（本会话没有子代理工具）；作者在合并前要求做并行审查，改用无头 `pi -p` 进程运行只读审查者，修正后针对修改再审，直到没有 Critical 与 Important 遗留。
   - 作者另外两次要求按第一轮的配置做全量验证（第五轮、第七轮）。各轮见 §5.5，方法见附录 A.6。
   - 作者为第二个事实审查者选的 `openai-codex/gpt-6.2-astra` 对 ChatGPT 账户的 Codex 不可用，换成同 provider 的 `gpt-6-astra`。
8. **uv 改为锁定**：Codex 对 `7df3526` 的 Security Review 提出 P2（[评论](https://github.com/yuangezhizao/rknn-toolkit2/pull/1#discussion_r4732160601)）：`uv:latest` 不锁 digest，被替换时构建期会以 root 执行替换后的 `uv`。
   - 作者决定与 FROM 一样锁定，两份 Dockerfile 改为 `uv:0.13.10@sha256:a3ea1357…`（2026-11-24 发布的最新版，与当时的 `latest` 是同一个镜像），spec Q11 补记。
   - 两份镜像重建全部命中缓存（内容不变），uv 0.13.10，转换 yolov5 与模拟器的结果与 §5.3 相同。
9. **两条安装加 `--no-build`**：Codex 对 `c5867f4` 的 Security Review 指出依赖从 PyPI 实时解析、sdist 会在以 root 运行的安装中执行构建脚本。
   - 作者维持不锁（spec Q7），但决定加 `--no-build`，只装 wheel；它不固定版本，与不锁不冲突。
   - 两份镜像 `docker build --check` 无告警，toolkit 层重建（20.9 秒、26.5 秒），日志中没有 `Built` 行，共 58 个包（第一步 torch 1 个，第二步 57 个），`uv pip check` 通过；依赖版本、3 个模型的转换与模拟器结果都与 §5.3 相同。

## 附录 A

只留以后还会用到、容易踩坑、模型不易自己写出的命令，都在本仓根目录运行；ShellCheck、文档检查等日常命令见根 `AGENTS.md` 与 `docs/superpowers/AGENTS.md`。已入库的文件（`.cursor/` 下的 Dockerfile 与脚本）不在此重复，命令需要其中的值时从文件中提取。

### A.1 与 rknn 例程仓逐字比对（同步该仓的环境改动时复用）

取固定提交的 raw 文件，不依赖本机检出；Dockerfile 只比非注释行，注释按本仓改写过。

```bash
ref() { curl -fsSL "https://raw.githubusercontent.com/yuangezhizao/luckfox_pico_rknn_example/2bd2737c0d6b4694384385b72b34adf45cd560ba/$1"; }
for f in environment.json install.sh start.sh; do diff <(ref ".cursor/$f") ".cursor/$f" && echo "$f same"; done   # start.sh 只差 repo_slug
for f in Dockerfile Dockerfile.luckfox_pico; do   # 只多出 toolkit 运行库一行与 toolkit 层
  diff <(ref ".cursor/$f" | grep -v '^\s*#') <(grep -v '^\s*#' ".cursor/$f")
done
diff <(sed -n '/^COPY --from=ghcr/,/uv pip check/p' .cursor/Dockerfile) \
     <(sed -n '/^COPY --from=ghcr/,/uv pip check/p' .cursor/Dockerfile.luckfox_pico) && echo "toolkit 层逐字相同"
```

### A.2 构建镜像与 toolkit 冒烟（改 Dockerfile 或升级依赖后复用）

- 构建上下文用空目录：Dockerfile 不 `COPY` 仓库内容，而本仓没有 `.dockerignore`，以仓库根目录为上下文会把 4.4 GB 的 `.git` 与 1.5 GB 的文件树都发给 Docker。
- 冒烟时仓库与 rknn 例程仓只读挂载，产物写到容器的 `/tmp`；`convert.py` 的模型类型参数按该仓 `README_CN.md` 写（`Yolov5`、`Retinaface`、`Facenet`）。上游示例默认 `rk3566`，要改成 `rv1106`。

```bash
mkdir -p /tmp/emptyctx
for f in Dockerfile Dockerfile.luckfox_pico; do sudo docker build --check -f .cursor/$f /tmp/emptyctx 2>&1 | tail -1; done
sudo docker build -t rknn-tk2-env:active -f .cursor/Dockerfile /tmp/emptyctx
sudo docker build -t rknn-tk2-env:alt -f .cursor/Dockerfile.luckfox_pico /tmp/emptyctx
for tag in active alt; do
  sudo docker run --rm -v "$PWD:/src:ro" -v /home/ubuntu/luckfox_pico_rknn_example:/ex:ro "rknn-tk2-env:$tag" bash -euo pipefail -c '
    PY=/opt/rknn-toolkit2/venv/bin/python
    /usr/local/bin/uv pip list --python $PY | grep -iE "^(numpy|setuptools|torch|tensorflow|onnx|onnxruntime|rknn-toolkit2) "
    echo "nvidia pkgs: $(/usr/local/bin/uv pip list --python $PY | grep -ci "^nvidia" || true)"
    cp -r /ex/scripts/luckfox_onnx_to_rknn /tmp/c && cd /tmp/c/convert
    for m in yolov5:Yolov5 retinaface:Retinaface facenet:Facenet; do
      n=${m%%:*}; t=${m#*:}; rc=0
      $PY convert.py ../model/$n.onnx ../dataset/${n}_dataset.txt /tmp/$n.rknn $t > /tmp/$n.log 2>&1 || rc=$?
      echo "$n rc=$rc new=$(stat -c %s /tmp/$n.rknn) repo=$(stat -c %s ../model/$n.rknn)"
    done
    cp -r /src/rknn-toolkit2/examples/onnx/yolov5 /tmp/y && cd /tmp/y
    sed -i "s/target_platform=.rk3566./target_platform=\"rv1106\"/" test.py
    $PY test.py 2>&1 | grep -E "^\s+(person|bus)\s"'
done
```

`install.sh` 的幂等验证要先在容器内 `mkdir -p ~/.cursor`（平台会预建，原因见 `install.sh` 中 `--create-dirs` 一行的注释），再以 `sudo -n -E` 连续运行两次并比较 host key 指纹。本 VM 的 Docker 按 rknn 例程仓 PR #1 plan 附录 A.2 安装；容器内 `apt-get update` 偶尔卡住（2026-11-29 出现过），加 `-o Acquire::http::Timeout=20` 并用 `timeout` 包住，稍后重试，不要改 Dockerfile 的源。

### A.3 查看依赖来自哪个索引（改动 torch 或索引的安装方式时复用）

`uv pip compile --emit-index-annotation` 为每个包标出来源索引。Q7 追问时就是用它发现：把 PyTorch 的 CPU 索引作为 `--extra-index-url` 与 whl 写在同一条命令中，会有 15 个包（含 `certifi` 2022.12.7）取自该索引的旧版本。

```bash
df=.cursor/Dockerfile   # 依赖声明以 Dockerfile 的 toolkit 层为准，不在此重复
{ grep -o "'torch==[^']*'" $df
  echo "rknn-toolkit2 @ $(grep -o 'https://raw.githubusercontent.com/[^"]*/packages/' $df)$(sed -n "s/.*whl='\([^']*\)'.*/\1/p" $df)"
  grep -o "'numpy[^']*'\|'setuptools[^']*'" $df; } | tr -d "'" > /tmp/in.txt
uv pip compile -q /tmp/in.txt --python-version 3.11 --python-platform x86_64-manylinux_2_28 \
  --extra-index-url https://download.pytorch.org/whl/cpu --emit-index-annotation \
  | awk '/^[a-z]/{p=$1} /# from https:\/\/download.pytorch.org/{print p}'
```

### A.4 整理提交与核对

- 把 spec 与 plan 的提交（及其 fixup）移到末尾：`GIT_SEQUENCE_EDITOR` 用下面的脚本，`SPEC_SUBJECT` 为该提交标题中的一段。
- 不要用 `git log --format=%G?` 判断签名：本机没有配置 `gpg.ssh.allowedSignersFile`，签名存在也显示 `N`，并打印 `allowedSignersFile needs to be configured`；直接看提交对象中有没有签名块。

```bash
cat > /tmp/seq.py <<'EOF'
import os, sys
p = sys.argv[1]; key = os.environ["SPEC_SUBJECT"]
todo = [l for l in open(p).read().splitlines() if l and not l.startswith("#")]
spec = [l for l in todo if key in l]
open(p, "w").write("\n".join([l for l in todo if key not in l] + spec) + "\n")
EOF
E="env -u GIT_AUTHOR_NAME -u GIT_AUTHOR_EMAIL -u GIT_COMMITTER_NAME -u GIT_COMMITTER_EMAIL"
T=$(git rev-parse HEAD^{tree}); git log --format='%ad %s' --date=iso dev..HEAD | grep -v 'fixup!' > /tmp/before.txt
SPEC_SUBJECT='新增 Cloud Agent 环境 spec 与 plan' GIT_SEQUENCE_EDITOR='python3 /tmp/seq.py' $E git rebase -i --autosquash dev
[ "$(git rev-parse HEAD^{tree})" = "$T" ] && echo "文件树相同"
diff <(sort /tmp/before.txt) <(git log --format='%ad %s' --date=iso dev..HEAD | sort) && echo "author time 与标题不变"
for c in $(git rev-list dev..HEAD); do echo "${c:0:7} sig=$(git cat-file -p $c | grep -c 'BEGIN SSH SIGNATURE')"; done
```

### A.5 推送

`~/.gitconfig` 的 `url.*.insteadOf` 会把 `https://github.com/` 改写为环境注入的令牌，令牌过期时报 `Invalid username or token`；在 URL 中带用户名即可绕开，凭据取 `gh` 中作者的账户。环境刷新 `~/.config/gh/hosts.yml` 后 `gh` 可能只剩 `cursor` 账户，推送报 `denied to cursor[bot]`（403），先 `gh auth status` 确认，必要时请作者重新 `gh auth login`。改写历史后用 `--force-with-lease` 指定远端旧 SHA，避免覆盖别人的推送：

```bash
U=https://yuangezhizao@github.com/yuangezhizao/rknn-toolkit2.git
G() { GIT_TERMINAL_PROMPT=0 git -c credential.helper= -c 'credential.helper=!gh auth git-credential' "$@" 2>&1 | sed -E 's/(gh[opsu]_)[A-Za-z0-9_.-]+/\1***/g'; }
old=$(G ls-remote "$U" refs/heads/pi/cloudagent-env | cut -f1)
G push --force-with-lease=pi/cloudagent-env:"$old" "$U" pi/cloudagent-env
git update-ref refs/remotes/origin/pi/cloudagent-env pi/cloudagent-env
```

### A.6 并行只读审查（合并前审查时复用）

- Pi 默认没有子代理工具，用无头 `pi -p` 进程代替：每个审查者一份独立克隆（`git clone --shared`）、一份提示词与一个会话，审查结果互不传递；PR 正文与提交说明先导出到 `context/`，审查者不需要 `gh`。这不是沙箱：审查者与执行者同一用户、同一 `HOME`，开放 `bash` 时能读到 `~/.config/gh/hosts.yml` 等凭据，只读只靠提示词约束。
- 必须加 `--no-skills`：否则 superpowers 的 using-superpowers 会让审查者先走 brainstorming 等流程；加 `--no-extensions`，不加载 pi-sync、langfuse 等扩展。根 `AGENTS.md` 仍会从克隆中自动加载。
- 先用一句话的提示词试模型能否调用：`openai-codex/gpt-6.2-astra` 对 ChatGPT 账户的 Codex 报 `not supported`，`pi --list-models` 能列出不代表可用。
- 提示词写进：PR 与审查范围（全量或 `<旧 head>..<新 head>`）、已知且接受的事项、作者的约定、严重程度与合并门槛、只读规则（不 rebase、不推送、不删镜像）、输出格式；复审时附上一轮的问题汇总与 `git range-diff`。
- 「已知且接受」的每一条要写明**只豁免这项取舍本身**，与之相关的其他问题（尤其是安全问题）仍要报告。本 PR 前三轮把「uv 不锁」、前五轮把「依赖不锁」笼统列为已知且接受，没有写明只豁免取舍本身，审查者因此没有报告对应的两条供应链问题，都是 Codex 提出的（§5.5、§6 第 8、9 条）。

```bash
R=/tmp/review; mkdir -p $R/context
gh pr view 1 -R yuangezhizao/rknn-toolkit2 --json title,body -q '.title+"\n\n"+.body' > $R/context/pr.md
git log --reverse --format='## %h %s%n%nAuthor: %an <%ae>  AuthorDate: %ad%n%n%b' --date=iso dev..HEAD > $R/context/commits.md
launch() {   # 用法：launch <审查者> <provider/模型:思考等级>；提示词事先写在 $R/<审查者>/prompt.md
  x=$1; git clone -q --shared "$PWD" "$R/$x/repo" -b "$(git branch --show-current)"
  git -C "$R/$x/repo" branch -q dev origin/dev; cp -r "$R/context" "$R/$x/"
  ( cd "$R/$x/repo" && timeout 3000 pi -p --no-session --no-skills --no-extensions \
      --tools read,grep,find,ls,bash --model "$2" "$(cat "$R/$x/prompt.md")" > "$R/$x/result.md" 2> "$R/$x/stderr.log" ) &
}
launch B1 github-copilot/gemini-4-neon:high; launch B2 openai-codex/gpt-6-astra:high; launch C github-copilot/gemini-4-neon:high; wait
```
