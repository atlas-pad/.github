# AtlasPad

[English](#english) | [简体中文](#简体中文)

---

## English

**AI might not need a scratchpad, but I do.**

AI generates faster than humans can process. AtlasPad is a scratchpad next to your AI — a place to spread out options, compare trade-offs, annotate screenshots, and think at your own pace.

**Quick Links**: [Try AtlasPad & Live Demos](https://atlaspad.ai) · [Marketplace](https://atlaspad.ai/marketplace) · [Discord](https://discord.gg/yRRkJKAUc) · [Community Discussions](https://github.com/atlas-pad/community/discussions) · [Feedback & Issues](https://github.com/atlas-pad/community/issues)

### Watch the Films

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://atlaspad.ai/#promo-video">
        <img src="https://raw.githubusercontent.com/atlas-pad/.github/main/profile/assets/promo-same-page.jpg" alt="Watch On the Same Page (1:30)" />
      </a>
      <br />
      <strong><a href="https://atlaspad.ai/#promo-video">On the Same Page (1:30)</a></strong><br />
      What happens when you stop steering AI through chat alone and share a scratchpad.
    </td>
    <td width="50%" valign="top">
      <a href="https://atlaspad.ai/#promo-video">
        <img src="https://raw.githubusercontent.com/atlas-pad/.github/main/profile/assets/promo-seat-a7.jpg" alt="Watch Seat A7 Debug (0:40)" />
      </a>
      <br />
      <strong><a href="https://atlaspad.ai/#promo-video">Seat A7 Debug (0:40)</a></strong><br />
      Sketch the ticketing flow with Codex, comment directly on the lock step, and ship the fix.
    </td>
  </tr>
</table>

### Why AtlasPad

- **Bridge the speed gap**: AI output scales exponentially while human comprehension doesn't. Pull up a scratchpad mid-chat whenever plain text stops being enough.
- **Bring Your Own Agent (BYOA)**: Works with Codex, Antigravity, DeepSeek Harness, and MCP-compatible agents. No built-in AI lock-in.
- **Decision-first workflow**: Anchor proposals directly on widgets, table rows, or screenshots and let your agent read back your choices.
- **Start from proven experience**: Borrow reference scratchpads with real completed examples from the Marketplace — for UX audits, color system reviews, and engineering checks.
- **Local-first, cloud on demand**: Start locally with zero account friction; move a board to the cloud only when you want to share.

### Open Ecosystem (Rolling Open Source)

We are gradually open-sourcing AtlasPad components, plugins, skills, and specs under `atlas-pad`:

- **[atlas-pad/dsh-plugin](https://github.com/atlas-pad/dsh-plugin)** — AtlasPad plugin for DeepSeek Harness (`dsh`): live local MCP App whiteboard in the right sidebar
- **[atlas-pad/codex-shell](https://github.com/atlas-pad/codex-shell)** — Declarative, interactive Codex-style demo shell and action playback engine for React ([Live Demo on AtlasPad Homepage](https://atlaspad.ai))
- **[atlas-pad/community](https://github.com/atlas-pad/community)** — Public issues, roadmap, changelog, and feedback (English & 中文)
- **[AtlasPad Marketplace](https://atlaspad.ai/marketplace)** — Reference scratchpads with real examples, ready for your work
- **`atlas-pad/skills`** *(coming next)* — `$atlas` skill, Codex/MCP setup, and Canvas Composer guides

---

## 简体中文

**AI 可能用不着草稿纸，但是我需要。**

AI 的生成速度越来越快，但人的理解速度并没有同步增长。AtlasPad 是一张和 AI 共用的草稿纸——聊乱了就铺开来看，摊开方案、对比取舍、批注截图，按自己的节奏把事情想清楚。

**快速入口**：[体验 AtlasPad 与在线演示](https://atlaspad.ai) · [广场 Marketplace](https://atlaspad.ai/marketplace) · [Discord 社区](https://discord.gg/yRRkJKAUc) · [GitHub 讨论区](https://github.com/atlas-pad/community/discussions) · [问题反馈与许愿](https://github.com/atlas-pad/community/issues)

### 看看两支短片

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://atlaspad.ai/#promo-video">
        <img src="https://raw.githubusercontent.com/atlas-pad/.github/main/profile/assets/promo-same-page.jpg" alt="播放《终于在同一页上了》(1:30)" />
      </a>
      <br />
      <strong><a href="https://atlaspad.ai/#promo-video">终于在同一页上了（1:30）</a></strong><br />
      只靠聊天框带 AI 找路 vs. 摊开同一张草稿纸。
    </td>
    <td width="50%" valign="top">
      <a href="https://atlaspad.ai/#promo-video">
        <img src="https://raw.githubusercontent.com/atlas-pad/.github/main/profile/assets/promo-seat-a7.jpg" alt="播放《A7 重复售票》(0:40)" />
      </a>
      <br />
      <strong><a href="https://atlaspad.ai/#promo-video">A7 重复售票（0:40）</a></strong><br />
      让 Codex 在白板画出购票流程，直接评论定下 10 分钟锁座，回到代码一次修好。
    </td>
  </tr>
</table>

### 为什么用 AtlasPad

- **填补人与 AI 的速度差**：聊乱了随时呼出 `$atlas` 铺开一张草稿纸，把长对话整理成一眼看清的空间结构。
- **自带 Agent（BYOA）**：不内置 AI 助手、不绑定模型，原生支持 Codex、Antigravity、DeepSeek Harness 与任意 MCP Agent。
- **围绕决策的工作流**：直接在组件、表格行或截图上挂决策评论，拍板后由 Agent 自动回读并继续推进。
- **借用别人验证过的好经验**：在广场直接复用带真实样例的参考草稿纸，照着同一把尺子做 UX 走查、配色审计和工程体检。
- **本地优先，按需上云**：零账号门槛即可在本地使用，需要分享给别人看时再按需 Move to Cloud。

### 渐进式开源生态

我们正在 `atlas-pad` 下逐步开源 AtlasPad 的组件、插件、Skill、协议与核心模块：

- **[atlas-pad/dsh-plugin](https://github.com/atlas-pad/dsh-plugin)** — DeepSeek Harness（`dsh`）官方插件，在右侧边栏直接打开本地 AtlasPad 白板
- **[atlas-pad/codex-shell](https://github.com/atlas-pad/codex-shell)** — 声明式交互 Codex 演示壳与动作回放引擎（React，[AtlasPad 首页即 Live Demo](https://atlaspad.ai)）
- **[atlas-pad/community](https://github.com/atlas-pad/community)** — 公开 Issue、Roadmap、更新日志与社区反馈（支持中英文）
- **[AtlasPad 广场](https://atlaspad.ai/marketplace)** — 带真实样例的参考草稿纸，直接用到自己的项目里
- **`atlas-pad/skills`** *(即将发布)* — `$atlas` Skill、Codex / MCP 接入与 Canvas Composer 指南
