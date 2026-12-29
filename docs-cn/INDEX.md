# Magnitude 文档中文译本：索引与约定

本目录（`docs-cn/`）是仓库根 `README.md` 与 `docs/`（docs.magnitude.dev 的 Mintlify 站点源码）的中文翻译镜像，供中文读者快速上手与查阅。
译文基线：fork `toneywoo/magnitude` 分支 `cn`，上游基线 commit `49f252d`（跟踪 magnitudedev/magnitude，2026-12-30 随上游 main 同步：309 个提交，重译 5 篇 mdx——hardware（`magnitude memory` 每 GPU VRAM 覆盖）、installation/macos（Homebrew cask 安装节）、introduction（视频组件换 Explore 截图）、reference（memory 三命令表行）、reference/configuration-file（memoryLimits 行改写、chatInstructions/chatSystemPrompt 两新行）；此前 `5f36f24`，2026-12-24 随上游 main 同步：重译 3 篇 mdx——api/network-access（纯 HTTP 段加"除非你经 HTTPS 提供它"、新增 HTTPS 节）、models（推荐来源句改为设置过程中与 **Models → Explore** 下）、reference/configuration-file（键表新增 `network.tls` 行、无效值段补 tls 回退句）。此前为 `0db3298`，2026-12-22 随上游 main 同步：重译 1 篇 mdx——integrations/oh-my-pi（安装链接锚点 #installation 改 #install、MODEL_ID 段补独立发布二进制未改名时按可执行文件名运行一句）。再此前为 `653e41e`，2026-12-21 随上游 main 同步；再此前为 `6481d30`，2026-12-19，`7664be5`，2026-12-18，上游强制推送重写了历史、用移植法重建，`20d05144`，2026-12-17，`56b0ae28`，2026-12-16，`7f57385b`，2026-12-15，`6b15ae63`，2026-12-14）。

## 同步记录

- 2026-12-13：`6e51686` → `19546701`。上游文档改动极小，仅两处：根 README.md 的 Windows 安装器行新增 ARM（`arch=arm64`）链接；docs/installation/windows.mdx"系统要求"的"x64 系统"改为"x64 或 ARM64（Windows 11 on ARM）64 位系统"。对应译文 docs-cn/README.md 与 docs-cn/installation/windows.mdx 已更新并改头注。

- 2026-12-14：`19546701` → `6b15ae63`（36 个提交）。文档改动 4 篇 mdx：api/network-access.mdx——新增"远程 Web 界面"功能（**Remote web interface**/`network.remoteApp` 选择性远程提供 Web 界面、用 API 密钥登录、主机级控制仅限本机、远程 Web 登录始终要求 `network.apiKey`、Tailscale Serve 反向代理说明）；faq.mdx 与 models.mdx——闲置模型卸载新增配置入口（**Settings → General → Unload idle models**、`modelIdleTimeoutMinutes`、`null` 为 **Never**）；reference/configuration-file.mdx——JSON 示例与键表新增 `network.remoteApp`、`modelIdleTimeoutMinutes` 两行，`network.requireApiKey` 行语义改为仅推理连接。对应四篇译文已更新并改头注。

- 2026-12-15：`6b15ae63` → `7f57385b`（区间计数 2338 个提交，系合入的 PR #526 分支带独立历史根，实际文档改动 4 篇 mdx）：hardware.mdx——Windows 行加 ARM64，末段改为多 GPU 拆分（`magnitude devices list/set`）与 RAM/VRAM 上限保留（`magnitude memory set/show/reset`）两段；reference.mdx——命令表新增 devices 两条与 memory 三条、models context 一行，前缀段落补 `--context` 与"硬件、设备、内存与模型命令"的 `--json` 说明，新增"Shell 补全"一节（`magnitude completion`）；reference/configuration-file.mdx——键表新增 `network.port`、`inference.enginePort`、`devices`、`memoryLimits`、`pinnedVersion` 五行；troubleshooting.mdx——端口占用段改写（端口 `10100`、Windows Hyper-V/WinNAT 保留、`MAGNITUDE_PORT` 与 `network.port` 换端口）。对应四篇译文已更新并改头注。
- 2026-12-16：`7f57385b` → `56b0ae28`（32 个提交；docs/ 零变动，无篇目需重译，头注基线保留原值。变动为代码与 .changeset/*）。
- 2026-12-17：`56b0ae28` → `20d05144`（27 个提交；docs/ 零变动，无篇目需重译，头注基线保留原值。变动为代码与 .changeset/*：swapless cgroup 的 active_file 计入、READY_RING_STAGE_COUNT 改由 routed_stage_host 发布、partial-offload 速度估计对齐、离散 VRAM 保留的准入回收等）。
- 2026-12-18：`20d05144` → `7664be57a`（32 个提交；**上游强制推送重写了历史**，旧基线不再是祖先，main 重置到新上游、docs-cn/ 整目录移植到新基线后重建 cn）。docs/ 变动 2 篇 mdx 已重译并改头注：hardware.mdx——其他 GPU 的 Vulkan 要求 1.1 → 1.3，新增 Linux 上 AMD GPU 走 Mesa 自带 RADV 驱动一段（不需 AMDVLK/专有驱动，用 **Settings → General → Your machine** 或 `magnitude hardware` 确认 GPU 带 **Vulkan acceleration · in use**，双显卡笔记本用 `magnitude devices set` 选独显）；troubleshooting.mdx——新增"AMD GPU 上请求报 nonfinite 或 device lost"一节（老卡 RX 400/500 系列长提示词易发，先更新 Magnitude 与 Mesa，`journalctl -k -b` 查 ring gfx timeout，重启后用 `-b -1`）。其余变动为代码与 .changeset/*（Mistral 5/Nano 95B 与 Flash 422B 支持、Vulkan/Metal/CUDA 多项修复），未入镜像。
- 2026-12-19：`7664be57a` → `6481d30b1`（27 个提交；docs/ 零变动，无篇目需重译，头注基线保留原值。变动为代码与 .changeset/*：SM120 解码回归与 M2 Pro UMA 修复、Vulkan Adreno 内联调用与除法器尾循环、mistral5 GGUF 方言支持、闲置 bank 迁出可抢占与 drafter 振荡停止等）。
- 2026-12-21：`6481d30b1` → `653e41e1c`（131 个提交；文档改动 2 篇已重译并改头注：根 README.md——删去 Desktop 0.3.21/0.3.22 应用内更新失败的 NOTE 块（该问题已在后续版本修复）；docs/troubleshooting.mdx——删去"从 0.3.21 或 0.3.22 升级"节与"Windows 保存不了更新"节（0.1.4/0.1.5），0.3.21/0.3.22 段并入"应用更新失败"节末尾（版本号加粗）。其余变动为代码与 .changeset/*，不在镜像范围）。

- 2026-12-22：`653e41e1c` → `0db329818`（35 个提交；文档改动 1 篇 mdx 已重译并改头注：integrations/oh-my-pi.mdx——安装链接锚点 `#installation` 改为 `#install`；MODEL_ID 替换段新增一句：如果下载的是独立发布二进制（例如 `omp-windows-x64.exe`）、没有改名为 `omp`，就用那个可执行文件名运行。其余变动为代码与 .changeset/*（Version Packages #799、executor 的 partial-bank MTP 前置槽幻觉与过早让出修复、experts 的 Bank 租约延迟认领、metal 的 prefill 防护等），不在镜像范围）。

- 2026-12-24：`0db329818` → `5f36f24`（96 个提交；文档改动 3 篇 mdx 已重译并改头注：api/network-access.mdx——纯 HTTP 段首句加"除非你经 HTTPS 提供它"的链接、后半改"没有 HTTPS 时"，新增"## HTTPS"节（用自有证书经 HTTPS 提供网络地址、`network.tls` 写证书（含证书链）与私钥的 PEM 路径、json 配置示例与要点）；models.mdx——推荐来源句由"第一次打开 Magnitude 时、以及在你下载模型之前"改为"设置过程中、以及 **Models → Explore** 下"；reference/configuration-file.mdx——键表新增 `network.tls` 行（证书（含证书链）与私钥的 PEM 文件路径、此后 `network.bind` 地址经 HTTPS 提供，链接 `../api/network-access#https`），无效值段补 tls 回退句。其余变动为 web/ 前端代码与测试，不在镜像范围）。
- 2026-12-30：`5f36f24` → `49f252d`（309 个提交；主线为 `magnitude memory` 每 GPU VRAM 覆盖、Homebrew cask 与聊天自定义指令。文档改动 5 篇 mdx 已重译并改头注：hardware.mdx——内存限制段改写（`--device <device>` 为一块 GPU 覆盖全局 VRAM 默认值、每设备限制替换而非叠加、show 列出生效限制及其来源、reset 可清单块 GPU 的覆盖）；installation/macos.mdx——新增"用 Homebrew 安装"节（`brew install --cask magnitude`、自动分辨 Apple Silicon/Intel 装进 /Applications、命令链接进 PATH、更新由内置更新器处理），卸载段补 Homebrew 措辞（`brew uninstall --cask magnitude`、数据只有 `--zap` 才删）；introduction.mdx——开头 video 组件换 `<img>`（Explore 截图，src 指回 ../docs/explore.webp、alt 译中、style 原样）；reference.mdx——命令表 memory 三行改写（show 加"及其来源"、set 的 `--device` 改"为一块 GPU 覆盖全局 VRAM 默认值"、reset 带可选 `[--device <device>]`）；reference/configuration-file.mdx——`memoryLimits` 行改写（全局独显默认 `vram`、每 GPU 条目替换它），`models` 行后新增 `chatInstructions`（追加到系统提示词的自定义指令、至多 65,536 字符、空则省略键、Settings → Chat → Custom instructions 可配）与 `chatSystemPrompt`（替换内置基础系统提示词、仅 config.json、chatInstructions 仍追加其后）两行。docs/explore.webp 为图片不译。其余变动为 web/ 前端代码与 .changeset/*，不在镜像范围）。

## 组织约定

- **镜像树**：`docs-cn/` 直接镜像 `docs/` 根（同 Strata 译本）：`docs/introduction.mdx` ↔ `docs-cn/introduction.mdx`，
  `docs/installation/docker.mdx` ↔ `docs-cn/installation/docker.mdx`。仓库根 `README.md` 的译文即本目录的 `README.md`。
- **原文不动**：`docs/` 与根 README 保持上游原样。译文只增不改原文，将来 `cn` 分支合并上游时冲突面最小
  （上游永远不碰 `docs-cn/`）。
- **每篇译文头部**带一行元信息：原文路径、基线 commit、翻译日期，便于上游前进后判断是否过期。
  带 YAML frontmatter 的 mdx 文件，frontmatter 保持在文件最顶，元信息行紧随其后（同 llama-swap kb 文章先例）。
- **互链规则**：文内链接若目标已有中文译本则指向译本（相对路径）；否则指回原文英文版（`../docs/<path>.mdx`，注意深度）。
  绝对外链（magnitude.dev、Hugging Face、Discord 等）原样保留。锚点随译文标题改写，改写后需全树校验。
- **MDX 组件**：`<video>`、`<Card>` 等 JSX 组件、`style={{...}}` 与全部属性原样保留，只译组件内的文字与
  frontmatter 的 `title`/`description` 值。
- **不镜像不译**：`docs.json`（Mintlify 导航配置）、媒体文件（gif/video/svg/icons）、`docs/style.css`、`.mintignore`；
  引擎内部文档（`inference/docs/`、`inference/seismic/`、`packages/*/` 下的 README 与架构文档）、
  `AGENTS.md`/`CLAUDE.md`/`CONTRIBUTING.md`、`cli/src/agent-docs/`（CLI 内嵌的 agent 文档）、`.changeset/`、
  CHANGELOG 一律不在本译本范围。
- **保留英文**：代码标识符、flag、配置键、文件名、端点路径（`/v1/chat/completions`）、产品名
  （Magnitude、Pi、OpenCode、Hermes、Codex、Claude Code、Cline、OpenClaw、Oh My Pi、DGX Spark、Mac mini、RTX）、
  格式名（GGUF、NVFP4、IQ3_S、Q2_0、UD-IQ2_XXS）、硬件与厂商名（Apple Silicon、NVIDIA、AMD、Intel）、
  草稿器名（DFlash 2、DSpark、MTP）不译；术语对照见 `glossary.md`，全书统一。

## 批次与进度

| 批次 | 范围 | 规模 | 状态 |
| --- | --- | --- | --- |
| 第一批（面向用户文档全译） | 根 README、docs/ 全部 27 篇 mdx（introduction、get-started、hardware、models、faq、troubleshooting、reference、reference/configuration-file、api/* 4 篇、installation/* 5 篇、integrations/* 10 篇） | 28 篇 / 约 108KB | 完成（2026-12-13，基线 `6e51686`） |

## 翻译约定

- 语气：技术文档直译为主，不添油加醋；原文的警告/提醒句式保留强调语气。
- 长句可拆分为中文短句，但不得增删技术事实。
- 表格、代码块、命令行示例原样保留，仅译表头与说明文字。
- 数字、单位、速度（tok/s）、量化名、型号规格逐字保留。

## 同步约定

- 本地克隆为浅克隆（`--depth 1 --filter=blob:none`，非 cone 稀疏检出只含 `docs/` 的 mdx/json 与根 README，
  媒体文件不落地；链接校验时媒体路径以 `git ls-tree` 核实）。
- 上游极活跃（发布常一天数个版本，docs/ 改动相对代码滞后），同步前先按批次表核对上游 `docs/` 是否变动。
- 同步用移植法：拉最新 main → 把 `docs-cn/` 整目录恢复到新基线 → 对照上游 docs/ 改动重译受影响篇目、
  更新各篇头注基线。浅历史先加深（如 `git fetch --depth 50`）即可正常 merge；找不到公共祖先时才退回纯移植。
- `cn` 分支上有手动的 `.github/workflows/sync-cn.yml`（同 basalt 先例）：触发后报告上游 `docs/` 与
  README 的改动文件并把 upstream/main 合入 cn；重译仍由本地完成。
