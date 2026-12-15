<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.png">
  <img alt="OllaMan — The native desktop workspace for Ollama" src="./assets/hero-light.png" width="100%">
</picture>

<br />

<h1>OllaMan</h1>

<p>
  <strong>The native desktop workspace for Ollama.</strong><br />
  Manage local models and VRAM, chat with built-in web search and Agent Mode, discover Hugging Face GGUF models, and build custom models — all in one fast, privacy-first app.
</p>

<p>
  <a href="https://ollaman.com/download"><strong>Download</strong></a>
  &nbsp;·&nbsp;
  <a href="https://ollaman.com/docs">Documentation</a>
  &nbsp;·&nbsp;
  <a href="https://ollaman.com/changelog">Changelog</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/jae-jae/ollaman-releases/issues">Issues &amp; Feedback</a>
</p>

<p>
  <strong>English</strong> &nbsp;|&nbsp; <a href="./README_ZH.md">简体中文</a>
</p>

</div>

---

## Dashboard & Local Ollama Control

Monitor and operate your local Ollama environment without touching a terminal.

- **One-Click Local Ollama Lifecycle**: Automatically detects how Ollama is installed (Ollama.app, Homebrew, systemd, or CLI) so you can start, stop, auto-start on launch, or install Ollama right from the app.
- **Live VRAM & Resource Telemetry**: Track active models, VRAM usage, GPU/CPU offload percentage, context length, and unload countdowns in real time.
- **Instant Actions**: Jump straight into a chat with any running model or unload idle models in one click to reclaim memory.
- **At-a-Glance Overview**: Keep tabs on installed models, total disk footprint, recently added models, and trending picks.

---

## Modern Chat, Web Search & Agent Mode

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/chat-dark.png">
  <img alt="OllaMan redesigned chat interface with folders, web search, thinking toggle, Agent Mode, context usage ring, and token speed metrics" src="./assets/chat-light.png" width="100%">
</picture>

<br />

A calm, focused chat studio built for everyday writing, coding, and deep local workflows.

- **Organized Workspace**: Collapsible icon rail, chat folders, pinned sessions, full-text search, and one-click session export to **Markdown** or **JSON**.
- **Thinking, Vision & Files**: Toggle `<think>` reasoning visualization, attach images for vision models and text/code files for context, and monitor token budget with a configurable context length and live context ring.
- **Built-in Web Search**: Per-agent web search and page fetch that work even in standard chat — includes a zero-setup built-in search option alongside **Ollama Search**, **SearXNG**, and **Tavily**.
- **Agents & Agent Store**: Create reusable personas with tailored models, system prompts, and sampling parameters, or install ready-made presets from the built-in Agent Store.
- **Agent Mode & Skills**: Enable tool-using workflows so local models can read/edit files and run shell commands within a chosen working directory — guarded by human-in-the-loop tool approvals, a customizable command blacklist, configurable iteration limits, and local **Skills** directories.
- **Performance Telemetry**: Real-time streaming with `tok/s`, total token count, generation time, and shareable performance cards.

---

## Model Library & Hugging Face GGUF Discovery

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/gguf-dark.png">
  <img alt="OllaMan Hugging Face GGUF discovery view with capability filters, model families, download counts, and search" src="./assets/gguf-light.png" width="100%">
</picture>

<br />

Explore, install, and keep your entire local model collection organized in one place.

- **Ollama Official Library**: Browse, search, and inspect model tags, sizes, and context windows before downloading.
- **Hugging Face GGUF Discovery**: Search community GGUF repositories directly with capability filters (`Text`, `Vision`, `Code`), file variants, and configurable Hugging Face mirrors.
- **Local GGUF Import**: Import `.gguf` files straight from your machine into Ollama with visual upload progress.
- **Installed Model Management**: Filter by model capability (`Tools`, `Thinking`, `Vision`, `Embedding`), check for model updates, batch-delete unused models, and track concurrent downloads with real-time speed and byte-level progress.

---

## Visual Model Factory

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/factory-dark.png">
  <img alt="OllaMan visual Model Factory for creating custom Ollama models with system prompts and sampling parameters" src="./assets/factory-light.png" width="100%">
</picture>

<br />

Create custom Ollama models visually — no hand-written `Modelfile` syntax required.

- **Pick Any Base Model**: Build tailored variants on top of any locally installed model.
- **Structured Prompt Editor**: Craft Markdown system prompts with starter presets for coding, creative writing, and analysis.
- **Fine-Tuned Sampling Controls**: Visually adjust `Temperature`, `Top P`, and `Top K` and publish the new model directly to your Ollama server.

---

## Built for Power Users & Everyday Desktop Use

| Capability | Highlights |
| --- | --- |
| **Multi-Server Management** | Connect local and remote Ollama servers, switch instantly, inspect latency, and authenticate via **Basic Auth**, **Bearer Token**, or **Custom Headers** (such as Cloudflare Access). |
| **Native Performance** | Built with Tauri and Rust for fast startup, low memory overhead, system tray integration, customizable global shortcuts, macOS vibrancy, and automatic updates. |
| **Themes & Languages** | Light, Dark, and System appearance modes, with **English** and **Simplified Chinese** interface support. |
| **Local-First Privacy** | Your chat history, agents, and settings stay stored locally on your device. |

---

## Get Started

1. **Download** OllaMan for **macOS**, **Windows**, or **Linux** from [ollaman.com/download](https://ollaman.com/download).
2. **Launch** the app — OllaMan detects your local Ollama setup automatically (or helps you start and install it).
3. **Explore & Manage** your installed models, Ollama Library, or Hugging Face GGUF models.
4. **Start Chatting** with streaming responses, web search, custom agents, and Agent Mode.

---

## Support & Feedback

- **Website**: [ollaman.com](https://ollaman.com)
- **Documentation**: [ollaman.com/docs](https://ollaman.com/docs)
- **Bug Reports & Feature Requests**: [GitHub Issues](https://github.com/jae-jae/ollaman-releases/issues)
- **Contact**: [support@ollaman.com](mailto:support@ollaman.com)
