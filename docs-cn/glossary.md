# 术语对照表

全书统一译法。不译的词（产品名、格式名、硬件名、flag、配置键等）见 `INDEX.md` 的"保留英文"清单。

| 英文 | 中文 | 备注 |
| --- | --- | --- |
| inference engine | 推理引擎 | |
| expert | 专家 | MoE 的专家 |
| ultra sparse MoE | 超稀疏 MoE | |
| shared layers | 共享层 | |
| tiers | 层（分层存放） | GPU 显存层、RAM 层、SSD 层 |
| streamed experts | 流式专家 | 从 RAM/SSD 按需读入的专家 |
| hot / warm / cold experts | 热 / 温 / 冷专家 | 按使用频率 |
| predict and prefetch | 预测并预取 | |
| drafter | 草稿器 | |
| speculative decoding | 投机解码 | |
| kernel | 内核 | 计算内核 |
| decode / prefill | 解码 / 预填充 | 速度单位 tok/s 保留 |
| KV cache / KV memory | KV 缓存 / KV 内存 | |
| shared prefix cache | 共享前缀缓存 | |
| session | 会话 | |
| conversation | 对话 | 与"会话"区分（同 basalt 译本惯例） |
| context window | 上下文窗口 | |
| quant / quantization | 量化 | 量化名（NVFP4 等）不译 |
| VRAM | 显存 | |
| system RAM | 系统内存 | |
| unified memory | 统一内存 | Apple Silicon |
| flash wear | 闪存磨损 | |
| direct uncached reads | 无缓存直接读 | 绕过 OS 页缓存与磁盘 swap |
| OS disk swap | 系统磁盘交换 | |
| sidecar | sidecar | 不译 |
| agent | agent | 不译 |
| headless CLI | 无头 CLI | |
| desktop app | 桌面应用 | |
| installer | 安装器 | |
| OpenAI-compatible API | OpenAI 兼容 API | |
| model family | 模型家族 | |
| fine-tune | 微调 | |
| checkpoint | 检查点 | |
| token | token | 不译 |
| slot | 槽 | |
| batch / batching | 批 / 批处理 | |
| multimodal / vision | 多模态 / 视觉 | |
| recommendation | 推荐 | 下载前的模型推荐 |
| hardware profile | 硬件探测 | profiles your machine |