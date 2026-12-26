<!-- 独立设计预览稿。确认采用前不替换 README.md；图片路径按仓库根目录组织。 -->

<p align="center">
  <img src="docs/images/readme-preview/hero.svg" alt="Codex++ — 让 Codex 更顺手。供应商与模型、工作流增强、拓展与个性化。" width="100%">
</p>

<p align="center">
  <strong>给 Codex 桌面应用加一点「++」。</strong><br>
  统一管理供应商与模型，让会话更好用，也让工作区更像你。
</p>

<p align="center">
  <a href="https://github.com/xianyu110/CodexPlusPlus/releases"><img src="https://img.shields.io/github/v/release/xianyu110/CodexPlusPlus?style=flat-square&amp;color=7387ff&amp;label=release" alt="最新版本"></a>
  <a href="https://github.com/xianyu110/CodexPlusPlus/stargazers"><img src="https://img.shields.io/github/stars/xianyu110/CodexPlusPlus?style=flat-square&amp;color=e8b86d" alt="GitHub Stars"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-AGPL--3.0-838da8?style=flat-square" alt="许可证 AGPL-3.0-only"></a>
  <img src="https://img.shields.io/badge/platform-Windows%20%7C%20macOS-838da8?style=flat-square" alt="支持 Windows 和 macOS">
  <img src="https://img.shields.io/badge/built%20with-Rust%20%2B%20Tauri-838da8?style=flat-square" alt="使用 Rust 与 Tauri 构建">
</p>

<p align="center">
  <a href="https://github.com/xianyu110/CodexPlusPlus/releases"><strong>下载最新版 ↗</strong></a> &nbsp; · &nbsp;
  <a href="#快速上手">快速上手</a> &nbsp; · &nbsp;
  <a href="#功能一览">功能一览</a> &nbsp; · &nbsp;
  <a href="https://github.com/xianyu110/CodexPlusPlus/issues">反馈问题</a> &nbsp; · &nbsp;
  <a href="README_EN.md">English</a>
</p>

<p align="center">
  <img src="docs/images/readme-preview/manager-enhancements.png" alt="Codex++ 管理工具：集中管理模型、会话、输入体验和挂件设置" width="100%">
  <br><sub>从供应商配置到界面增强，一个管理工具就够了。</sub>
</p>

Codex++ 是面向 OpenAI Codex / ChatGPT 桌面应用的外部启动器与管理工具，通过 CDP 与本地辅助服务提供供应商切换、协议转换、会话管理和界面增强。它不修改官方应用的 `app.asar`，也不向安装目录写入补丁文件。

## 国内官网入口

国内用户可通过直连入口访问：

- [国内官网入口（直连）](https://momoai.asia/login)
- [TryAllAPI 模型 API](https://tryallapi.com)（一个 Key 调用 GPT-6.3 Astra / Claude Opus 5.6 / Gemini 等 278 个模型，OpenAI 兼容；[278 个模型实测汇总](https://xianyu110.github.io/tryallapi-hub/)）

## 🔗 MaynorAI 高星项目导航

- [awesome-openclaw-tutorial](https://github.com/xianyu110/awesome-openclaw-tutorial)：OpenClaw 中文教程合集，从安装配置到实战案例和常见坑位一站式梳理。
- [clawbot](https://github.com/xianyu110/clawbot)：Clawbot 完整配置指南，帮助开发者把 Claude Code 中转环境快速跑起来。
- [gpt-codex](https://github.com/xianyu110/gpt-codex)：面向国内开发者的 OpenAI Codex 教程网站，覆盖使用入口、配置和实战案例。
- [gemini-nanobanana-pro](https://github.com/xianyu110/gemini-nanobanana-pro)：基于 Gemini 图像模型的 AI 图片生成与编辑 Web 应用。
- [awesome-chatgpt-project](https://github.com/xianyu110/awesome-chatgpt-project)：ChatGPT 注册、项目资源和高效使用技巧整理。
- [awesome-claudcode-tutorial](https://github.com/xianyu110/awesome-claudcode-tutorial)：Claude Code 中文教程与团队级开发工作流。
- [awesome-gptimage2](https://github.com/xianyu110/awesome-gptimage2)：GPT Image 2 中文资料站，聚焦模型能力、提示词框架和商业图片生成场景。
- [CodexPlusPlus](https://github.com/xianyu110/CodexPlusPlus)：Codex App 外部增强启动器（本仓库，无赞助版）。

## 功能一览

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🔌 供应商自由切换</h3>
      官方登录、官方登录 + API、纯 API 与聚合供应商。支持 Responses / Chat Completions、模型测试与 Provider Doctor。
    </td>
    <td width="50%" valign="top">
      <h3>🧠 每个模型，各有空间</h3>
      按模型设置上下文窗口与自动压缩阈值，支持模型元数据导入；按供应商选择 MCP、Skill 和 Plugin。
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h3>💬 会话管理更省心</h3>
      本地会话扫描、删除与撤销、批量管理、Markdown 导出、Token 历史、项目移动和线程 ID。
    </td>
    <td valign="top">
      <h3>🧩 拓展你的工作区</h3>
      浏览与管理社区用户脚本，按需添加模型选择、用量统计等能力；另有 MCP、Skill 与 Codex 插件管理。
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h3>✨ 输入与阅读，都顺手</h3>
      语音输入、粘贴修复、会话宽度、滚动位置恢复、下一步建议、回答大纲与光标打字特效。
    </td>
    <td valign="top">
      <h3>🐳 Agent 桌宠，工作也有陪伴</h3>
      在 Codex 里放一只桌宠，点一下会压扁并播放音效；图片从内置图库挑选或换成自己的。
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <h3>⚡ 纯 API Key 也能选择原生 Fast</h3>
      按需解锁 Codex 原生 Standard / Fast 控件。默认关闭；为模型配置 Fast（priority）支持后，使用供应商提供的优先服务等级，实际支持与计费以供应商为准。
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <h3>🛡️ 请求避震</h3>
      默认关闭，在「本地服务设置 → 请求避震」打开。打开后在本地服务里吸收上游过载：模型容量/过载错误（server_overloaded、server_is_overloaded、at capacity 等）和自选的 HTTP 状态码先退避再重发当前这个模型，用尽后才交给 Codex；模型已在冷却、额度耗尽或登录失效时不重试。流式避震保留实时输出；整段缓冲避震先收完整段响应再转发，任何时点的过载都由代理重试。请求状态条显示「正在重试 ×N」，请求日志记下重试次数。
    </td>
  </tr>
</table>

另外，微信连接支持扫码连接本机 Codex，每个联系人映射到独立会话，并可配置允许访问的微信用户。

## 看看它能做什么

### 把常用增强放到手边

在管理工具中集中配置，在 Codex 内直接使用。插件市场与模型列表、会话操作、输入行为和阅读布局，都可以按自己的习惯开关。

<details>
  <summary><strong>展开查看 Codex 内的增强设置</strong></summary>

<p align="center">
  <img src="docs/images/readme-preview/in-app-settings.png" alt="Codex 内的增强设置示例：后端状态、模型列表与会话操作" width="100%">
</p>

</details>

### 纯 API Key，也能使用原生 Fast 控件

「原生 Fast 强制解锁」让纯 API Key 模式可以在支持的模型上使用 Codex 原生 **Standard / ⚡ Fast** 控件，沿用原生的模型与推理强度菜单。

1. 打开管理器「Codex 增强 → 常用增强」，开启增强总开关与「原生 Fast 强制解锁」（默认关闭）。
2. 确认模型已声明 Fast 服务等级；需要手动配置时，在「供应商配置」中打开对应模型的配置，设置「Fast（priority）支持」，保存模型与供应商。
3. 保存增强设置，从 Codex++ 重新启动 Codex，再打开模型或推理强度菜单，选择 **⚡ Fast**；需要恢复时选择 **Standard**。

实际可用性、提速效果与计费由供应商决定，开启此功能不会让所有模型自动提速。关闭选项并重启 Codex 即可恢复原生身份判断。

### 让拓展适应你的工作流

从拓展市场发现社区脚本，为工作区添加用量面板、模型选择器、提示词优化等工具。你可以按需安装、启停，也可以编写自己的脚本。

<p align="center">
  <img src="docs/images/readme-preview/extension-market.png" alt="Codex++ 拓展市场：浏览社区脚本和工作流工具" width="100%">
</p>

这里的「拓展」是 Codex++ 用户脚本，与 Codex 官方插件市场是两个入口。社区脚本的服务配置和使用要求以各自说明为准。开发说明见 [用户脚本热重载](docs/user-script-reload.md)。

### 认真工作，也可以有点趣味

<p>
  <strong>光标打字特效</strong><br>
  彩虹粒子、烟花与星光，让输入多一点反馈。可随时关闭，系统减少动态效果时暂停。
  <img src="docs/images/readme-preview/typing-effects.png" alt="Codex 输入框中的彩虹粒子打字特效" width="58%">
</p>

Agent 桌宠默认关闭，可在管理器「Agent 桌宠」页开启，目前支持 Codex。图片在运行时联网拉取并缓存在本机，详见 [Agent 桌宠说明](docs/agent-pet.md)。桌宠类型也可选「大肥鱼（DeepSeek 鲸鱼）」，即原版用量挂件，API 余额为可选能力，详见 [大肥鱼说明](docs/whale-widget.md)；鲸鱼角色与素材来自 [MeteorNOX/DeepSeek-Balance-Whale-Widget](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget)，归属见该文档的参考来源。

## 快速上手

### 1. 下载适合你的安装包

前往 [GitHub Releases](https://github.com/xianyu110/CodexPlusPlus/releases)，选择对应平台与架构：

| 你的设备 | 安装包 |
| --- | --- |
| Windows · x64 | `CodexPlusPlus-*-windows-x64-setup.exe` |
| macOS · Apple Silicon | `CodexPlusPlus-*-macos-arm64.dmg` |
| macOS · Intel | `CodexPlusPlus-*-macos-x64.dmg` |

Codex++ 配合官方桌面应用使用，首次启动前请确认本机已安装对应的 Codex / ChatGPT 应用。

### 2. 打开管理工具，完成配置

安装后有两个入口：

| 入口 | 用来做什么 |
| --- | --- |
| **Codex++ 管理工具** | 检查应用路径与运行状态，配置供应商、模型和增强功能，管理更新与诊断。 |
| **Codex++** | 静默启动官方桌面应用，并加载已保存的供应商与增强配置。 |

首次使用先打开 **Codex++ 管理工具**，确认应用路径，再选择供应商模式，按需开启增强功能并保存。

### 3. 从 Codex++ 入口开始工作

从 **Codex++** 启动桌面应用。依赖注入脚本的设置通常需要保存后重启 Codex++ 才会生效。

所有界面增强均可单独关闭；关闭增强总开关后，仍可使用供应商与启动管理能力。后续可在管理工具的「关于」页检查并启动更新。

## 供应商与模型

### 选一种适合你的使用方式

| 模式 | 适用场景 |
| --- | --- |
| **官方登录** | 使用 ChatGPT / Codex 官方账号。 |
| **官方登录 + API** | 保留官方登录状态与插件入口，模型请求始终走配置的兼容 API。 |
| **纯 API** | 使用自定义 Base URL / Key，无需官方账号。 |
| **聚合供应商** | 在多个 API 供应商之间故障转移，或按会话、请求、权重轮转。 |

官方登录 + API 模式下，模型请求不消耗官方额度；它没有「先用官方额度，耗尽再切 API」的行为。Chat Completions 供应商可通过本地代理转换为 Codex 使用的 Responses 协议。

### 给每个模型设置自己的上下文窗口

在模型列表中使用窗口后缀，例如：

```text
deepseek-v4-pro[1M]
your-model[200K]
another-model[128000]
```

支持 `1M`、`200K` 或纯数字。Codex++ 会生成独立的 `model_catalog_json`，让 Codex 按当前模型使用对应窗口；请按实际供应商能力填写。未指定后缀的模型继续使用供应商级上下文配置。

切换供应商时会先保存当前配置，再写入目标配置。API Key 保存在本机，提交反馈前请隐藏密钥与认证信息。

## 常见问题

<details>
  <summary><strong>启动后，为什么没有 Codex++ 菜单？</strong></summary>

确认从 **Codex++** 入口启动。打开管理工具的「安装维护」与「关于」页面，检查应用路径、启动状态和诊断日志。

</details>

<details>
  <summary><strong>切换供应商后，请求为什么失败？</strong></summary>

先在供应商详情中运行模型测试或 Provider Doctor，确认协议、Base URL、Key 与模型匹配。纯 API 和官方登录 + API 使用不同的认证位置，不要手工复制两种模式的 `auth.json`。

</details>

<details>
  <summary><strong>增强功能可以关闭吗？官方应用更新后还能用吗？</strong></summary>

可以分别关闭，也可以关闭增强总开关。Codex++ 依赖官方桌面应用的页面结构、CDP 和本地数据格式；官方应用更新后，部分功能可能需要跟随适配。修改供应商配置或会话数据前，请保留备份。

</details>

<details>
  <summary><strong>配置、会话和日志存在哪里？</strong></summary>

设置了 `CODEX_HOME` 时，Codex 主目录以该变量为准；否则使用 `~/.codex`。

| 数据 | 位置 |
| --- | --- |
| Codex 配置与登录状态 | `~/.codex/config.toml`、`~/.codex/auth.json` |
| 本地数据库 | 优先 `~/.codex/sqlite/*.db`，旧版回退 `~/.codex/state_5.sqlite` |
| Codex++ 状态与日志 | `~/.codex-session-delete/` |
| Provider 同步备份 | `~/.codex/backups_state/provider-sync` |

</details>

## 一起把「++」做得更好

欢迎修复问题、完善文档、开发拓展，或分享你的使用建议。感谢每一位贡献者，也感谢帮助定位问题、测试版本和支持项目的人。

<p align="center">
  <a href="https://github.com/xianyu110/CodexPlusPlus/graphs/contributors">
    <img src="https://contrib.rocks/image?repo=xianyu110/CodexPlusPlus" alt="CodexPlusPlus 代码贡献者头像墙" width="100%">
  </a>
  <br><sub>代码贡献者头像由 <a href="https://contrib.rocks">contrib.rocks</a> 生成，点击查看贡献记录。</sub>
</p>

<details>
  <summary><strong>开发与本地检查</strong></summary>

前端位于 `apps/codex-plus-manager`，核心 Rust 库位于 `crates/codex-plus-core`，数据层位于 `crates/codex-plus-data`，界面注入脚本位于 `assets/inject`。

```bash
# 前端检查（先在 apps/codex-plus-manager 安装项目依赖）
cd apps/codex-plus-manager
npm ci
npm run check
npm test
npm run vite:build

# Rust 检查（回到仓库根目录）
cd ../..
cargo fmt --all -- --check
cargo test
cargo build --release
```

修改 renderer 注入分片后，运行 `node scripts/assemble-renderer-inject.mjs` 重新组装产物。

</details>

## Star History

如果 Codex++ 对你有帮助，欢迎 [点一颗 Star](https://github.com/xianyu110/CodexPlusPlus)。

<p align="center">
  <a href="https://www.star-history.com/#xianyu110/CodexPlusPlus&amp;Date">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=xianyu110/CodexPlusPlus&amp;type=Date&amp;theme=dark">
      <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=xianyu110/CodexPlusPlus&amp;type=Date">
      <img src="https://api.star-history.com/svg?repos=xianyu110/CodexPlusPlus&amp;type=Date" alt="CodexPlusPlus Star 数量随时间变化的曲线" width="100%">
    </picture>
  </a>
  <br><sub>曲线由 <a href="https://www.star-history.com">Star History</a> 提供；在线图表与贡献者头像依赖第三方服务加载。</sub>
</p>

---

<p align="center">
  <img src="docs/images/codex-plus-plus.png" alt="Codex++ 项目标志" width="44"><br>
  <strong>Codex++</strong> · 让 Codex 更顺手。<br>
  <sub>Copyright © 2026 BigPizzaV3 · <a href="LICENSE">AGPL-3.0-only</a></sub>
</p>

CodexPlusPlus 的修改与分发、通过网络提供修改后版本的源代码义务，以 [GNU AGPL v3.0](LICENSE) 为准。许可证覆盖本项目自身代码，第三方素材遵循各自声明；不授予 OpenAI、ChatGPT、Codex 商标或应用资源的权利。
