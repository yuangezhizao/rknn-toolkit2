# RKNN-Toolkit2 — Cloud Agent 环境镜像（自建 Ubuntu 24.04 方案 / environment.json 引用本文件）
#
# 目标：把开发环境「代码化」，不依赖任何人的个人快照（Personal snapshot）；任何人从带本文件的分支起 Cloud Agent，都能直接用 /opt/rknn-toolkit2/venv/bin/python 运行 RKNN-Toolkit2 1.6.0，做模型转换、量化与模拟器推理（用法见 AGENTS.md）。
#
# 说明：
# - Cloud Agent 本身就运行在「一个容器」里；本 Dockerfile 只是「声明这个容器长什么样」，并非 docker-in-docker。本仓安装 Tailscale，Agent Run 使用 kernel 模式（luckfox_pico_lvgl_example 仓 docs/superpowers/specs/2026-10-06-lvgl-example-cloudagent-align-luckfox-pico-design.md §3.2；理由见 luckfox-pico 08-30 spec §2.1）；Cursor 官方 userspace 路径只作回退。
# - 本仓是 airockchip/rknn-toolkit2 的 fork，dev 固定在上游标签 v1.6.0：Luckfox Pico（RV1103 / RV1106）固件的 librknnmrt 是 1.6.0，只能加载 1.6.0 及更早的 toolkit 转出的模型（2.x 转出的报 incompatible model version）。本镜像用 uv 另装 Python 3.11 并预装 toolkit（docs/superpowers/specs/2026-11-29-rknn-toolkit2-cloudagent-env-design.md，下方「RKNN-Toolkit2 1.6.0」一节）；除此之外与 luckfox_pico_rknn_example 仓的同名文件相同，只是 ARM 交叉工具链一组改为注释。
#     · rknpu2/ 的 RV1106 示例只能用 luckfox-pico SDK 的 uClibc 工具链（CI 从该仓稀疏检出），本镜像只提供 CMake 与 make（docs/superpowers/specs/2026-11-30-rknn-toolkit2-github-actions-ci-design.md §2.1.1、Q6）。
#     · 本仓不改上游文件，只新增 .cursor/、.github/、docs/、tests/ 与 AGENTS.md。
# - 基于 ubuntu:24.04（贴合默认 Cloud Agent 与本机 24.04 LTS）：官方仅就 computer use 声明镜像须为 Debian/Ubuntu 系；本仓不做 computer use、也没有桌面 GUI，选 Ubuntu 基底是为贴合默认环境与 apt 生态，并与 luckfox_pico_rknn_example、luckfox_pico_rkmpi_example、luckfox_pico_lvgl_example 仓同构。
# - 不要 COPY 项目源码：Cursor 会自行 checkout 正确的 commit 到工作区。
# - FROM 同时锁定 tag 与 digest：tag（24.04）便于人读，digest 保证镜像内容字节级不可变。
#     获取/更新 digest：docker buildx imagetools inspect ubuntu:24.04（取 index digest）。当前对应 24.04.4 LTS。
FROM ubuntu:24.04@sha256:4fbb8e6a8395de5a7550b33509421a2bafbc0aab6c06ba2cef9ebffbc7092d90

# DEBIAN_FRONTEND=noninteractive：无人值守安装，避免 tzdata/keyboard 交互卡住构建。仅构建期需要，用 ARG（不持久化到运行期）。
ARG DEBIAN_FRONTEND=noninteractive
# TZ：设运行期时区环境变量，glibc 据此让 date/localtime() 走 CST，影响容器内时间与日志时间戳（注：它并不改镜像的 /etc/localtime，该文件仍是 tzdata 默认的 Etc/UTC；让 tzdata 免交互安装的是上面的 DEBIAN_FRONTEND）。
ENV TZ=Asia/Shanghai

# ┌─ 平台会「自动安装」的包 ───────────────────────────────────────────────────
# │ Cursor 在 Environment Build 阶段按容器内 /usr/local/share/vnc-desktop.Aptfile，
# │ 以 `apt-get install --no-install-recommends` 安装下列包；Agent Run 时 desktop-init.sh 只负责启动桌面。
# │ 2026-11-27 在 luckfox_pico_lvgl_example 仓的 Cloud Agent（同一 FROM 的自建 Ubuntu 24.04 镜像）复核：sha256=819987b7…，58 个包名与下列清单一致。
# │   VNC     : tigervnc-standalone-server tigervnc-common tigervnc-tools
# │   XFCE    : xfce4 xfce4-terminal xfce4-settings thunar
# │   X11     : x11-utils x11-xserver-utils xdg-utils xdotool xclip procps
# │   D-Bus   : dbus-x11 at-spi2-core
# │   应用    : mousepad seahorse sudo ffmpeg
# │   主题    : adwaita-icon-theme gnome-themes-extra gnome-keyring plank sassc libglib2.0-dev-bin libxml2-utils dconf-cli xz-utils
# │   locale  : locales
# │   字体    : xfonts-base xfonts-terminus fonts-noto fonts-wqy-microhei fonts-droid-fallback fonts-noto-color-emoji fonts-liberation fonts-croscore fonts-cantarell fonts-jetbrains-mono
# │   桌面库  : libx11-dev libxkbfile-dev libsecret-1-dev libgbm-dev libnotify4 libnss3 libxss1
# │   Mesa    : libgl1-mesa-dri libglx-mesa0 libgl1（Aptfile 原文单列「Mesa software rendering for WebGL」，分组同原文）
# │ 本仓注释掉了 libsdl2-dev，Mesa 三包与 libgbm-dev 由平台在 Agent Run 前按 Aptfile 安装；本仓没有桌面 GUI。Aptfile 虽含 libgl1，docker build 与 CI 中没有平台这一步，toolkit 需要的 libgl1 仍由下方「toolkit 运行库」组安装。
# │   Python  : python3-minimal python3-numpy
# │   资产依赖: bash ca-certificates coreutils curl findutils gzip tar
# │   浏览器  : google-chrome-stable（单独脚本 install-google-chrome 安装）
# │ 平台 Build 步骤还会配置 git 身份与 SSH 提交签名（含 git-cleanup 子步骤）、把 gh 软链到 /usr/local/bin/gh、创建 /opt/cursor/artifacts；
# │ Agent Run 启动时 artifacts 被替换为指向 /cursor/stores/self/artifacts 的链接。
# │ ⚠️ 本仓没有 GUI，也不用桌面 computer use，但平台仍会装上述包。该清单只作 Cloud Agent 环境记录，不作为本文件 apt 取舍依据。
# └──────────────────────────────────────────────────────────────────────────────

# apt 取舍只看当前 FROM digest 的 dpkg：不在 FROM 则显式安装，已在 FROM 则不写。2026-11-27 对该 digest 执行 docker run --rm --entrypoint dpkg-query ubuntu:24.04@sha256:4fbb8e6a8395de5a7550b33509421a2bafbc0aab6c06ba2cef9ebffbc7092d90 -W（amd64，92 个包），下列包均不在 FROM。
# 下方 apt 包分组与 luckfox_pico_rknn_example、luckfox_pico_rkmpi_example、luckfox_pico_lvgl_example 仓的同名文件相同（docs/superpowers/specs/2026-11-29-rknn-toolkit2-cloudagent-env-design.md Q8；ARM 交叉工具链改为注释，见 docs/superpowers/specs/2026-11-30-rknn-toolkit2-github-actions-ci-design.md Q6）：先构建依赖（基础工具、平台引导、构建系统，本仓暂不安装、以注释保留的 ARM 交叉工具链、native 验证、32 位运行、preview 工具四组，以及文档检查），再本仓新增的 toolkit 运行库，最后 A / B / C 类；每组前一行组名注释，组内按字母序。被注释的包行由引入相应用途的 PR 取消注释。
# - 基础工具    : git（构建期即需——本文件末尾的 git config 依赖它）、sudo（容器内提权）、ca-certificates（运行期 https：git clone / curl / gh；注意 Ubuntu 官方 apt 源走 http，本行 apt 自身并不需要它）。
# - 平台引导    : curl（Cursor 安装 exec-daemon 时用它从 S3 拉取 tar.gz；该步早于平台按 Aptfile 补装 curl，故必须镜像内自带——ubuntu:24.04 基础镜像默认不含 curl）；curl 还被下一层拉 Tailscale 密钥使用。
# - ARM 交叉工具链: 本仓暂不安装 gcc-arm-linux-gnueabihf、g++-arm-linux-gnueabihf。rknpu2/ 的 RV1106 示例只能链接 uClibc 版 librknnmrt（1.6.0 没有 RV1106 的 glibc 版），要用 luckfox-pico SDK 的 uClibc 工具链，这两个 glibc 工具链编不出能在板上运行的程序；为 Luckfox 的 Ubuntu 固件编 glibc 版程序的 PR 再取消注释（docs/superpowers/specs/2026-11-30-rknn-toolkit2-github-actions-ci-design.md §2.1.1、Q6）。
# - 构建系统    : cmake；build-essential 提供 make（cmake 生成 Makefile）与 native x86 gcc/g++。
# - native 验证 : 本仓暂不安装。lvgl 仓用于 native 渲染验证（libcjson-dev、libdrm-dev、libsdl2-dev、pkg-config）；本仓没有 native 构建。
# - 32 位运行 : 本仓暂不安装 qemu-user。rknpu2/ 示例的产物要打开板上 NPU，qemu 至多做加载冒烟；x86 上的推理用 toolkit 的模拟器即可（docs/superpowers/specs/2026-11-29-rknn-toolkit2-cloudagent-env-design.md §2.6）。由引入该冒烟的 PR 评估并取消注释。
# - preview 工具: 本仓暂不安装 imagemagick、xdotool、xvfb。lvgl 仓用于 GUI 截图、取色与点击；本仓没有桌面 GUI。xdotool 在 Cloud Agent 中仍由平台 Aptfile 安装。
# - 文档检查  : python3-markdown-it（tests/tools/docs/check-headings.py 依赖 markdown-it-py，见 docs/superpowers/AGENTS.md；CI 的 doc-check job 在本镜像中运行它与 check-samples.sh）。不在 FROM，FROM 也没有 python3，由本包的依赖装上 3.12，即系统 python3，与 toolkit 的 3.11 互不影响；noble 中为 3.0.0。
# - toolkit 运行库: libgl1、libglib2.0-0t64。toolkit 依赖的 opencv-python 要加载 libGL.so.1 与 libgthread-2.0.so.0，FROM 都没有；缺少时转换报 ImportError（2026-11-29 实测，spec §2.4）。
# - A 类 iproute2 / jq：`ss` 与 JSON 摘要供 .cursor/start.sh 使用；FROM 没有。procps 已在 FROM，不重复。
# - B 类 tcpdump / htop / neofetch：抓包与排查 CLI。neofetch 在 universe；本 RUN 带 --no-install-recommends，避免拉上 neofetch 推荐的 chafa、w3m-img 等包。
# - B 类 tree / iftop / iotop / screen / ncdu / traceroute / nmap / ngrep / conntrack / psmisc / fping / dmidecode：诊断 CLI。apt 写 conntrack（AlmaLinux 包名 conntrack-tools）；不写 conntrack-tools / conntrackd / iotop-c。nmap/ngrep/ncdu 等在 universe，与 neofetch 相同前提。
# - C 类 通用 CLI：vim / file / rsync / unzip / wget / xz-utils / openssh-client / openssl / locales：与 luckfox-pico 仓库对齐的通用 CLI。
# - 绝不写 which：which 无独立实体包（命令由 essential 包 debianutils 内置、FROM 已有）；ubuntu:24.04（universe 默认开启）上写它会解析到虚包 gnu-which 并安装成功（退出 0）、徒增冗余包，官方镜像 Ubuntu 22.04 上则报 "E: Unable to locate package which" 致退出码 100。
# - 公开 Dockerfile 层不安装 openssh-server：FROM 也没有；server 由 .cursor/install.sh 写入私有 Build 快照，避免 host key 进入公开层。
RUN apt-get update && apt-get install -y --no-install-recommends \
      # 基础工具
      ca-certificates git sudo \
      # 平台引导
      curl \
      # ARM 交叉工具链（本仓暂不安装，原因见上方说明）
      # g++-arm-linux-gnueabihf gcc-arm-linux-gnueabihf \
      # 构建系统
      build-essential cmake \
      # native 验证（本仓暂不安装，原因见上方说明）
      # libcjson-dev libdrm-dev libsdl2-dev pkg-config \
      # 32 位运行（本仓暂不安装，原因见上方说明）
      # qemu-user \
      # preview 工具（本仓暂不安装，原因见上方说明）
      # imagemagick xdotool xvfb \
      # 文档检查
      python3-markdown-it \
      # toolkit 运行库
      libgl1 libglib2.0-0t64 \
      # A 类：start.sh 依赖
      iproute2 jq \
      # B 类：诊断 CLI
      conntrack dmidecode fping htop iftop iotop ncdu neofetch ngrep \
      nmap psmisc screen tcpdump traceroute tree \
      # C 类：通用 CLI
      file locales openssh-client openssl rsync unzip vim wget xz-utils \
    && rm -rf /var/lib/apt/lists/*

# ┌─ RKNN-Toolkit2 1.6.0（spec docs/superpowers/specs/2026-11-29-rknn-toolkit2-cloudagent-env-design.md §3.3、§3.4）──────────────────────────
# │ 为什么另装 Python：1.6.0 的 whl 只有 cp36–cp311，359 个 Cython 扩展与 librknnc 没有源码，torch 1.13.1 等依赖也没有 cp312，Ubuntu 24.04 的系统 Python 3.12 装不上（spec §2.3）；luckfox_pico:1.0 自带的 3.10 能装，但其 requirements 固定 tensorflow 2.8.0，为使两份镜像的依赖一致也另装 3.11（spec §2.10、Q9）。
# │ uv 同时锁定 tag 与 index digest，与 FROM 同理（spec Q11 的追问）：uv 在本层以 root 执行，tag 若被替换为恶意镜像，构建出的镜像之后会拿到 Tailscale 与 SSH 的 Secrets。0.13.10 为 2026-11-24 发布的最新版；更新时 docker buildx imagetools inspect ghcr.io/astral-sh/uv:<版本> 取 index digest，两份 Dockerfile 一并改。Python 写 3.11 不锁，取最新补丁；需要锁定时换成补丁版本如 3.11.18（spec Q11）。
# │ 路径（spec §3.4）：
# │   /usr/local/bin/uv、uvx           uv 本体。
# │   /opt/uv/python/                   uv 管理的 CPython 3.11（带 EXTERNALLY-MANAGED，不能直接 pip 安装，spec Q13）。
# │   /usr/local/bin/python3.11         指向上一行的系统级解释器（UV_PYTHON_BIN_DIR；默认会写到 root 的 ~/.local/bin，spec Q11），不带 toolkit。
# │   /opt/rknn-toolkit2/venv/          toolkit 与全部依赖，入口 bin/python；不进 PATH，系统 python3 不变（spec Q10）。
# │   /opt/rknn-toolkit2/requirements.freeze.txt  venv 的 uv pip freeze，供对比不同镜像的依赖变化。
# │ 以上路径、属主与依赖清单是下游从本仓 CI 镜像 COPY --from 复制 toolkit 的约定，改动前读 .cursor/AGENTS.md「对下游的约定」（docs/superpowers/specs/2026-11-30-rknn-toolkit2-github-actions-ci-design.md §3.11）。
# │ 以 root 安装、放在 USER ubuntu 之前，属主 root、对 ubuntu 只读，加包用 sudo -n（spec Q12）。UV_* 只写在本 RUN 中、不用 ENV：Agent 以 ubuntu 运行 uv 时仍用自己的 ~/.local。
# │ 依赖只约束两项（spec Q7、§2.4.1），其余按 whl 的 Requires-Dist 从 PyPI 解析：
# │   numpy<=1.26.4    onnxruntime 1.16.0、torch 1.13.1 按 NumPy 1.x 编译，NumPy 2 下 build() 段错误；写法同 Rockchip 自 2.2.0 起的 requirements。
# │   setuptools<82    toolkit 在 RKNN() 中 import pkg_resources，setuptools 82.0.0 删除了它；uv 的 venv 不自带 setuptools。
# │ torch 单独一步从 PyTorch 的 CPU 索引以 --no-deps 安装：+cpu 版不带 4 个 nvidia-* 包，venv 约 2.8 GB 而非 5.4 GB；之后 torch==1.13.1 视为已满足，PyTorch 索引不参与其余包的解析。
# │ 两条 uv pip install 都加 --no-build：只装 wheel，不从 sdist 构建。本层以 root 运行，sdist 的构建后端会在安装时执行包自带的代码；--no-build 不固定版本，与「依赖不锁」不冲突（Codex Security Review，spec Q7）。2026-11-29 实测全部依赖都有 wheel，加与不加的安装结果相同；以后某个依赖只发布 sdist 时构建会报 has no usable wheels，届时把该包固定到有 wheel 的版本，或去掉 --no-build。
# │ 要固定全部依赖时（作者需要时再加，spec Q7）：给两条 uv pip install 都加 --exclude-newer <RFC 3339 时刻>，如 2026-11-29T00:00:00Z，只考虑该时刻之前上传的文件；升级依赖时改这个时刻。
# │ whl 取本 fork（yuangezhizao/rknn-toolkit2）固定提交 b25dadac（= v1.6.0）的 raw 地址并核对 SHA-256，不从构建上下文 COPY：environment.json 的上下文是仓库根目录，CI 的是 .cursor（spec §3.3）。
# └──────────────────────────────────────────────────────────────────────────────
COPY --from=ghcr.io/astral-sh/uv:0.13.10@sha256:a3ea1357342c1a4bf9a0c53a3deb1b55379aefa037338d8113d5771efa01774f /uv /uvx /usr/local/bin/
RUN set -eu \
    && export UV_PYTHON_INSTALL_DIR=/opt/uv/python UV_PYTHON_BIN_DIR=/usr/local/bin UV_NO_CACHE=1 \
    && whl='rknn_toolkit2-1.6.0+81f21f4d-cp311-cp311-linux_x86_64.whl' \
    && uv python install 3.11 \
    && uv venv --python 3.11 /opt/rknn-toolkit2/venv \
    && uv pip install --python /opt/rknn-toolkit2/venv --no-deps --no-build \
       --index-url https://download.pytorch.org/whl/cpu 'torch==1.13.1+cpu' \
    && curl -fsSL --retry 3 -o "/tmp/${whl}" \
       "https://raw.githubusercontent.com/yuangezhizao/rknn-toolkit2/b25dadacc24b88eb7dfcaa47c9c525ecca89b319/rknn-toolkit2/packages/${whl}" \
    && echo "f1542483bcb53e99e5bc91d58229b4576046cf3e213522763ad81ef5e202d3d6  /tmp/${whl}" | sha256sum -c - \
    && uv pip install --python /opt/rknn-toolkit2/venv --no-build "/tmp/${whl}" 'numpy<=1.26.4' 'setuptools<82' \
    && rm -f "/tmp/${whl}" \
    && uv pip check --python /opt/rknn-toolkit2/venv \
    && uv pip freeze --python /opt/rknn-toolkit2/venv > /opt/rknn-toolkit2/requirements.freeze.txt

# Tailscale 使用官方 Ubuntu 24.04 Noble stable apt 仓库，不锁定版本；节点认证只在 Agent Run 的 start 阶段进行。本层与上方 apt RUN 一样带 --no-install-recommends。
RUN install -d -m 0755 /usr/share/keyrings \
    && curl -fsSL https://pkgs.tailscale.com/stable/ubuntu/noble.noarmor.gpg \
       -o /usr/share/keyrings/tailscale-archive-keyring.gpg \
    && curl -fsSL https://pkgs.tailscale.com/stable/ubuntu/noble.tailscale-keyring.list \
       -o /etc/apt/sources.list.d/tailscale.list \
    && apt-get update \
    && apt-get install -y --no-install-recommends tailscale \
    && rm -rf /var/lib/apt/lists/*

# Cursor 平台在运行时提供 ubuntu 用户；为 OpenSSH 登录后的提权固化免密 sudo，不在此镜像层安装 openssh-server。
RUN printf '%s\n' 'ubuntu ALL=(ALL) NOPASSWD:ALL' > /etc/sudoers.d/ubuntu \
    && chmod 0440 /etc/sudoers.d/ubuntu \
    && visudo -cf /etc/sudoers.d/ubuntu

# 允许对检出的工作区执行 git（避免 "detected dubious ownership" 报错）。
RUN git config --system --add safe.directory '*'

# Cloud Agent 默认运行用户。须写在 docker build 的全部 RUN 之后：USER 会改变后续 RUN 的身份，构建期没有 sudo -n -E；JSON 的 sudo -n -E 只用于镜像建成后的 install/start。
USER ubuntu
