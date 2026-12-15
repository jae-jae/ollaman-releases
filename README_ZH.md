<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.png">
  <img alt="OllaMan — 原生 Ollama 桌面工作台" src="./assets/hero-light.png" width="100%">
</picture>

<br />

<h1>OllaMan</h1>

<p>
  <strong>原生 Ollama 桌面工作台。</strong><br />
  在一个轻快、本地优先的桌面应用中，统一管理本地模型与显存、使用内置联网搜索和 Agent Mode 对话、发现 Hugging Face GGUF 模型并可视化定制专属模型。
</p>

<p>
  <a href="https://ollaman.com/download"><strong>立即下载</strong></a>
  &nbsp;·&nbsp;
  <a href="https://ollaman.com/docs">使用文档</a>
  &nbsp;·&nbsp;
  <a href="https://ollaman.com/changelog">更新日志</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/jae-jae/ollaman-releases/issues">问题反馈</a>
</p>

<p>
  <a href="./README.md">English</a> &nbsp;|&nbsp; <strong>简体中文</strong>
</p>

</div>

---

## 仪表盘与本地 Ollama 服务管理

无需打开终端，直接掌控本地 Ollama 运行状态与显存占用。

- **本地 Ollama 一键启停与安装**：自动识别本机 Ollama 安装方式（Ollama.app、Homebrew、systemd 或 CLI），支持在应用内直接启动、停止、随应用自启或安装 Ollama。
- **实时显存与运行监控**：清晰查看当前运行中的模型、VRAM 显存占用、GPU/CPU 分配比例、上下文长度以及自动卸载倒计时。
- **快捷操作**：一键进入任意运行中模型的对话，或一键卸载闲置模型以快速释放显存。
- **全局资源概览**：一目了然掌握已安装模型数量、磁盘占用空间、最近安装记录与热门趋势模型。

---

## 现代对话、联网搜索与 Agent Mode

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/chat-dark.png">
  <img alt="OllaMan 对话界面，包含文件夹分组、思考开关、内置联网搜索、Agent Mode、上下文用量环与生成速度统计" src="./assets/chat-light.png" width="100%">
</picture>

<br />

专为日常写作、编程与本地深度工作流打造的沉浸式对话体验。

- **高效会话管理**：支持可折叠图标导航栏、聊天文件夹分组、会话置顶、全文检索，并支持一键将对话导出为 **Markdown** 或 **JSON**。
- **推理过程、多模态与上下文监控**：支持 `<think>` 思考过程开关、视觉模型图片上传与代码/文本文件附件，可自定义上下文长度并通过上下文用量环实时查看占用。
- **内置联网搜索**：按 Agent 独立开关网页搜索与网页正文抓取，普通对话即可直接使用；支持开箱即用的内置搜索，也支持接入 **Ollama Search**、**SearXNG** 与 **Tavily**。
- **Agent 体系与 Agent Store**：为不同任务保存专属系统提示词、默认模型和采样参数，也可直接从内置 Agent Store 一键安装精选预设。
- **Agent Mode 与 Skills 扩展**：开启后可让本地模型在指定工作目录内读写文件、执行终端命令；内置工具审批面板、可自定义命令黑名单、最大迭代次数控制与本地 **Skills** 目录扫描，兼顾能力与安全。
- **性能指标与分享**：流式输出实时展示生成速率（`tok/s`）、Token 计数与耗时，并支持生成精美的性能分享卡片。

---

## 模型库与 Hugging Face GGUF 发现

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/gguf-dark.png">
  <img alt="OllaMan Hugging Face GGUF 模型发现界面，支持能力筛选、模型分类与搜索" src="./assets/gguf-light.png" width="100%">
</picture>

<br />

一站式浏览、导入与维护你的本地模型生态。

- **Ollama 官方模型库**：按分类与关键词搜索官方模型，下载前即可查看各规格体积与上下文窗口信息。
- **Hugging Face GGUF 发现**：直接检索社区 GGUF 仓库，支持按能力筛选（`Text`、`Vision`、`Code`）、查看多量化文件，并支持自动切换或自定义 Hugging Face 镜像源。
- **本地 GGUF 导入**：支持将本机已有的 `.gguf` 文件直接导入 Ollama，并可视化展示哈希校验与上传进度。
- **本地模型与下载队列管理**：清晰标注模型能力标签（`Tools`、`Thinking`、`Vision`、`Embedding`），支持模型更新检测、批量清理以及多任务并行下载进度监控。

---

## 可视化 Model Factory

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/factory-dark.png">
  <img alt="OllaMan 可视化 Model Factory，无需手写 Modelfile 即可基于本地模型定制专属模型" src="./assets/factory-light.png" width="100%">
</picture>

<br />

无需手写 `Modelfile`，通过直观界面即可定制专属 Ollama 模型。

- **基于任意本地模型扩展**：选择任意已安装的本地模型作为底座，快速派生专用模型。
- **结构化提示词编辑器**：支持 Markdown 格式系统提示词，并提供编程、写作与分析等快捷模板。
- **可视化参数调节**：滑动微调 `Temperature`、`Top P` 与 `Top K`，一键创建并写入本地 Ollama 服务。

---

## 为桌面效率与隐私而生

| 特性 | 说明 |
| --- | --- |
| **多服务器管理与灵活鉴权** | 支持本地与远程 Ollama 服务器快速切换与延迟检测，支持 **Basic Auth**、**Bearer Token** 以及 **Custom Headers**（如 Cloudflare Access）。 |
| **原生轻量体验** | 基于 Tauri 与 Rust 构建，启动迅速、资源占用低；支持系统托盘、自定义全局快捷键、macOS 毛玻璃视觉效果与自动更新。 |
| **主题与多语言** | 支持浅色、深色与跟随系统主题，内置 **英文** 与 **简体中文** 界面。 |
| **本地优先与隐私保护** | 对话记录、Agent 配置与本地 SQLite 数据全部保留在你的设备上。 |

---

## 快速开始

1. 前往 [ollaman.com/download](https://ollaman.com/download) 下载适用于 **macOS**、**Windows** 或 **Linux** 的安装包。
2. 启动 **OllaMan**，应用会自动检测本机 Ollama 状态（也可直接在应用内一键启动或安装）。
3. 浏览并管理已安装模型、Ollama 官方库或 Hugging Face GGUF 模型。
4. 开始使用流式对话、联网搜索、自定义 Agent 与 Agent Mode。

---

## 支持与反馈

- **官方网站**：[ollaman.com](https://ollaman.com)
- **使用文档**：[ollaman.com/docs](https://ollaman.com/docs)
- **问题反馈与功能建议**：[GitHub Issues](https://github.com/jae-jae/ollaman-releases/issues)
- **联系邮箱**：[support@ollaman.com](mailto:support@ollaman.com)
