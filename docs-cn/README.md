<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/brand/icon-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/brand/icon-light.svg">
    <img alt="Magnitude icon" src="assets/brand/icon-light.svg" width="120">
  </picture>
</p>

<h1 align="center">Magnitude</h1>

<p align="center"><strong>在你已有的硬件上运行强大的开源模型</strong></p>

<p align="center">
  <a href="https://magnitude.dev/download"><img src="https://img.shields.io/badge/-Download-gray?style=flat-square&labelColor=0369a1&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjZmZmZmZmIiBzdHJva2Utd2lkdGg9IjIuMjUiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTEyIDN2MTIiLz48cGF0aCBkPSJtNyAxMCA1IDUgNS01Ii8%2BPHBhdGggZD0iTTQgMTd2MmEyIDIgMCAwIDAgMiAyaDEyYTIgMiAwIDAgMCAyLTJ2LTIiLz48L3N2Zz4%3D" alt="Download Magnitude"></a>
  <a href="https://docs.magnitude.dev"><img src="https://img.shields.io/badge/%F0%9F%93%95-Docs-0369a1?style=flat-square&labelColor=0369a1&color=gray" alt="Documentation"></a>
  <a href="https://discord.gg/EHt48pPWdC"><img src="https://img.shields.io/badge/-Discord-gray?style=flat-square&labelColor=5865F2" alt="Discord"></a>
  <a href="https://x.com/usemagnitude"><img src="https://img.shields.io/badge/-Twitter-gray?style=flat-square&labelColor=000000" alt="Follow Magnitude on Twitter"></a>
  <a href="https://github.com/magnitudedev/magnitude/stargazers"><img src="https://img.shields.io/github/stars/magnitudedev/magnitude" alt="GitHub Repo stars"></a>
</p>

> 译自 [README.md](../README.md)｜基线 commit `19546701`（2026-12-13 随上游 main 重译）｜2026-12-13 译｜[索引与约定](INDEX.md)

Magnitude 是一个开源推理引擎，把模型铺展在你的 GPU、内存与 SSD 上，让它们能在普通的 Mac 和 PC 上运行。它支持 Apple Silicon、NVIDIA、AMD、Intel，或只用 CPU。一键接入你已在用的 agent（Pi、OpenCode、Hermes、Codex 等）。

⭐ 帮我们触达更多开发者、壮大 Magnitude 社区。给这个仓库点一颗 star！

## 快速上手

下载安装器：

- **macOS：** [Apple silicon](https://magnitude.dev/api/installer?os=darwin&arch=arm64&package=dmg) · [Intel](https://magnitude.dev/api/installer?os=darwin&arch=x64&package=dmg)
- **Windows：** [x64](https://magnitude.dev/api/installer?os=windows&arch=x64&package=windows-exe) · [ARM](https://magnitude.dev/api/installer?os=windows&arch=arm64&package=windows-exe)
- **Linux x64：** [.deb](https://magnitude.dev/api/installer?os=linux&arch=x64&package=deb) · [.rpm](https://magnitude.dev/api/installer?os=linux&arch=x64&package=rpm) · [.pkg.tar.zst](https://magnitude.dev/api/installer?os=linux&arch=x64&package=pacman)
- **Linux ARM64：** [.deb](https://magnitude.dev/api/installer?os=linux&arch=x64&package=deb) · [.rpm](https://magnitude.dev/api/installer?os=linux&arch=x64&package=rpm)

> [!NOTE]
> **从 Desktop 0.3.21 或 0.3.22 升级？** 应用内更新在这两个版本上会失败。下载并运行上面最新的安装器（或从 [magnitude.dev/download](https://magnitude.dev/download) 获取）——它会就地升级并保留你的模型、聊天与设置。

要搭服务器？只装 CLI：

```sh
curl -fsSL https://magnitude.dev/install.sh | sh     # macOS / Linux
irm https://magnitude.dev/install.ps1 | iex          # Windows PowerShell
```

更多信息见[仅 CLI](installation/cli-only.mdx)。Docker 容器安装见 [Docker](installation/docker.mdx)。

## 为什么选 Magnitude？

- **用足整台机器：** 专家从 RAM 与 SSD 流式读入，而不只是待在 GPU 里
- **为你的芯片调优：** 在你的确切硬件上按模型编译并优化内核
- **开箱即用：** 为你的机器自动配置，不用 flag、不用手动调优
- **为并发 agent 而生：** 弹性 KV 内存与共享前缀缓存
- **与你的 agent 配合：** 一键接入 Pi、OpenCode、Hermes、Codex 等
- **免费、私密、开源：** 没有 token 费用，什么都不离开你的机器，Apache 2.0

## 它在日常硬件上如何运行

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/benchmarks/machines-dark.svg">
  <img alt="Decode speed of Qwen 3.8 Flash Next and DeepSeek V4.1 Flash across Mac mini M5 Pro, RTX 3090, DGX Spark, and RTX 5090" src="assets/benchmarks/machines-light.svg" width="800">
</picture>

[查看完整基准 →](https://magnitude.dev/benchmarks)

## FAQ

### 它怎么运行比我内存还大的模型？

如今的大开源模型多为超稀疏 MoE：它们被拆成数百个小部件、称作专家，每个 token 只激活约 5%。Magnitude 把模型分层铺开（GPU 显存放共享层与最常用的专家，系统内存放下一层的常用专家，你的 NVMe SSD 放其余的）。每生成一个 token，Magnitude 都会预测即将用到的专家，赶在 GPU 需要之前把它们从 SSD 到 RAM 再到 VRAM 预取上来。

### 它为什么比其他本地引擎快？

其他引擎发布的是千篇一律的内核，因为为每块芯片手工调每个模型会没完没了。Magnitude 在你下载模型时就按你的实际芯片自动调优内核，给每个模型配上它最好的投机解码草稿器，并提前预测、预取要从 RAM 与 SSD 流式读入的专家。[查看完整基准。](https://magnitude.dev/benchmarks)

### 我需要什么硬件？

任何 Apple Silicon、NVIDIA、AMD 或 Intel GPU，或者只有 CPU，在 macOS、Linux 或 Windows 上都行（桌面应用、无头 CLI 或 Docker）。显存至少要装得下一个模型的活跃专家；在此之上，能在显存与内存里缓存的专家越多跑得越快，更快的 NVMe SSD（如 PCIe 5.0）会加速任何落到盘上的部分。下载之前，Magnitude 会先探测你的机器并推荐最合适的模型。

### 我能运行哪些模型？

Hugging Face 上任何受支持模型家族里的 GGUF 模型，包括微调版和别人做的量化版。我们为每个最受欢迎的开放权重的模型家族编写优化内核，包括从 RAM 与 SSD 流式读取的稀疏 MoE 模型。受支持的家族与我们推荐的模型见 [magnitude.dev/models](https://magnitude.dev/models)。

### 哪些 agent 能与它配合？

一键接入 Pi、OpenCode、Hermes、OpenClaw、Codex、Claude Code、Oh My Pi 与 Cline。其余的任何 agent 都可以通过 OpenAI 兼容 API 接入。

### 流式读取会磨损我的 SSD 或拖慢我的电脑吗？

不会。从 SSD 流式读取模型权重严格只读，所以零闪存磨损。Magnitude 还使用无缓存直接读而不是系统磁盘交换，并在会话闲置时动态收缩 KV 内存，让你的电脑保持响应流畅。

### 它免费且私密吗？

是的。Magnitude 100% 免费、以 Apache 2.0 开源。提示词、文件与模型都留在你的机器上，模型下载之后不需要任何 token 费用、API 密钥或互联网连接。