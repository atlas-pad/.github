# AtlasPad

[English](#english) | [简体中文](#简体中文)

---

## English

**See your whole project, not just a chat.** A shared visual workspace where your AI turns complex threads into interactive tables, diagrams, and decisions you control.

When AI output outpaces human comprehension and linear chat gets too dense, open a persistent board beside your AI — interactive tables, diagrams, prototypes, screenshots, and anchored decision comments — so you can see the whole picture and make the call.

**Quick Links**: [Try AtlasPad & Live Demos](https://atlaspad.ai) · [Marketplace](https://atlaspad.ai/marketplace) · [Build Log](https://atlaspad.ai/build-log) · [Discord](https://discord.gg/yRRkJKAUc) · [Community Discussions](https://github.com/atlas-pad/community/discussions) · [Feedback & Issues](https://github.com/atlas-pad/community/issues)

### Why AtlasPad

- **Built for human comprehension**: Keep a persistent visual workspace beside your chat whenever scrolling plain text stops being enough.
- **Your own AI via MCP**: Works with Codex, Antigravity, DeepSeek Harness (`dsh`), and any MCP-compatible agent. No built-in AI lock-in.
- **Decision comments**: Anchor proposals directly on widgets, table rows, or screenshots and let your AI read back your choices.
- **Start from proven boards**: Adapt real-example board templates for UX audits, color system reviews, architecture checks, and project overviews.
- **Local out of the box, cloud when you share**: Start locally with zero account friction; sync a board to the cloud whenever you want cross-device or team collaboration.

### Open Ecosystem (Rolling Open Source)

We are gradually open-sourcing AtlasPad plugins, demo shells, skills, and specs under `atlas-pad`:

- **[atlas-pad/mermaid-flowchart-ops](https://github.com/atlas-pad/mermaid-flowchart-ops)** — Bidirectional Mermaid flowchart engine in TypeScript: ELK layout, atomic node/edge edits, and lossless source rewrite (`npm: @atlas-pad/mermaid-flowchart-ops`)
- **[atlas-pad/dsh-plugin](https://github.com/atlas-pad/dsh-plugin)** — AtlasPad plugin for DeepSeek Harness (`dsh`): live shared visual workspace via MCP App in the right sidebar (`npm: @atlas-pad/dsh-plugin`)
- **[atlas-pad/skills](https://github.com/atlas-pad/skills)** — Official Agent Skills for AtlasPad: shared visual workspace workflow, Bright Paper canvas design guide, and Flow execution
- **[atlas-pad/codex-shell](https://github.com/atlas-pad/codex-shell)** — Declarative, interactive Codex-style demo shell and action playback engine for React ([Live Demo on AtlasPad](https://atlaspad.ai))
- **[atlas-pad/dsh-shell](https://github.com/atlas-pad/dsh-shell)** — Standalone, interactive DSH-style light desktop/web demo shell for React
- **[atlas-pad/antigravity-shell](https://github.com/atlas-pad/antigravity-shell)** — Standalone, interactive Antigravity-style dark obsidian desktop demo shell for React
- **[atlas-pad/community](https://github.com/atlas-pad/community)** — Public issues, roadmap, changelog, and feedback (English & 中文)
- **[AtlasPad Marketplace](https://atlaspad.ai/marketplace)** — Proven board structures with real examples ready for you and your AI

---

## 简体中文

**看清项目全局，而不是困在聊天框里。** 和 AI 共用的可视化工作区：把复杂对话变成可交互的表格、图示，以及由你掌控的决策。

当 AI 的生成速度超过人的理解速度、线性对话变得密密麻麻时，打开一块独立持久的画板（Board）——把表格、流程图、原型、截图与方案对比铺成全局，不再对长对话盲目点头。

**快速入口**：[体验 AtlasPad 与在线演示](https://atlaspad.ai) · [广场 Marketplace](https://atlaspad.ai/marketplace) · [开发实录 Build Log](https://atlaspad.ai/build-log) · [Discord 社区](https://discord.gg/yRRkJKAUc) · [GitHub 讨论区](https://github.com/atlas-pad/community/discussions) · [问题反馈与许愿](https://github.com/atlas-pad/community/issues)

### 为什么用 AtlasPad

- **帮人跟上 AI 的节奏**：聊乱了随时呼出 `$atlas` 打开持久画板，把复杂长对话铺成清晰的二维全局。
- **通过 MCP 接入你自己的 AI**：不内置 AI 助手、不绑定模型，原生支持 Codex、Antigravity、DeepSeek Harness（`dsh`）与任意 MCP Agent。
- **决策评论（Decision Comments）**：直接在组件、表格行或截图上挂决策评论，拍板后由你的 AI 自动回读并继续推进。
- **借用验证过的好结构**：带真实样例的画板模板，直接和你的 AI 套用到自己的项目与审计流程里。
- **本地免账号开箱，按需上云共享**：本机零门槛即开即用，需要跨设备或团队协作时随时同步到云端。

### 渐进式开源生态

我们正在 `atlas-pad` 下逐步开源 AtlasPad 的插件、交互演示壳、Skill、协议与核心模块：

- **[atlas-pad/mermaid-flowchart-ops](https://github.com/atlas-pad/mermaid-flowchart-ops)** — 纯 TypeScript 双向 Mermaid 流程图引擎：ELK 布局、节点/边原子增删改与无损回写源码（已发布 npm：`@atlas-pad/mermaid-flowchart-ops`）
- **[atlas-pad/dsh-plugin](https://github.com/atlas-pad/dsh-plugin)** — DeepSeek Harness（`dsh`）右侧栏实时可视化工作区插件（已发布 npm：`@atlas-pad/dsh-plugin`）
- **[atlas-pad/skills](https://github.com/atlas-pad/skills)** — AtlasPad 官方 Agent Skills：画板协作流程、Bright Paper 设计指南与 Flow 执行说明
- **[atlas-pad/codex-shell](https://github.com/atlas-pad/codex-shell)** — 声明式交互 Codex 演示壳与动作回放引擎（React，[AtlasPad 首页即 Live Demo](https://atlaspad.ai)）
- **[atlas-pad/dsh-shell](https://github.com/atlas-pad/dsh-shell)** — 独立可交互的 DSH 浅色桌面/Web 演示壳（React）
- **[atlas-pad/antigravity-shell](https://github.com/atlas-pad/antigravity-shell)** — 独立可交互的 Antigravity 深色黑曜石桌面演示壳（React）
- **[atlas-pad/community](https://github.com/atlas-pad/community)** — 公开 Issue、Roadmap、更新日志与社区反馈（支持中英文）
- **[AtlasPad 广场](https://atlaspad.ai/marketplace)** — 带真实样例的画板模板与实测案例
