# StablEdge 插件案例

<p align="center">
<a href="../README.md">English</a> · <b>简体中文</b> · <a href="README.zh-TW.md">繁體中文（台灣）</a> · <a href="README.zh-HK.md">繁體中文（香港）</a> · <a href="README.ja-JP.md">日本語</a> · <a href="README.ko-KR.md">한국어</a> · <a href="README.de-DE.md">Deutsch</a> · <a href="README.fr-FR.md">Français</a> · <a href="README.es-ES.md">Español</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.ru-RU.md">Русский</a> · <a href="README.ar-EG.md">العربية</a> · <a href="README.bn-BD.md">বাংলা</a> · <a href="README.th-TH.md">ไทย</a> · <a href="README.ms-MY.md">Bahasa Melayu</a>
</p>

[StablEdge](https://github.com/StablEdge/StablEdge) 插件的公开案例和起步模板，外加 StablEdge 里写插件用的那份 Skill（plugin-creator）。照着改、拿去做自己的插件都行，许可证是 Apache-2.0。

## 里面有什么

| 目录 | 内容 |
|---|---|
| `skills/plugin-creator/` | 插件创建 Skill：`SKILL.md` 加 14 份分册，讲清单、窗口、Worker、存储、联网、Agent 联动、打包和排障 |
| `templates/` | 三个起步模板：工作区面板、独立窗口、后台 Worker |
| `examples/` | 八个小示例，每个只演示一两项能力 |
| `plugins/` | 三个完整的官方插件 |
| `sdk/` | 插件页面和 Worker 能调用的接口类型（TypeScript） |
| `protocol/` | 清单 schema 和协议注册表；新插件按 `protocol/v3/manifest.schema.json` 写 |

**示例**

| 示例 | 演示什么 |
|---|---|
| `workspace-example` | 最小的工作区面板，带一份让 Agent 读写面板的 Skill |
| `idea-board` | 灵感便签：工作区面板 + Agent Skill |
| `task-board` | 任务看板：工作区面板 + Agent Skill |
| `worker-ocr` | 插件自带 Worker，调用 OCR 服务，服务不在时用插件内的简易回退 |
| `global-ocr-worker` | 全局 Worker 服务（Python），给多个插件共用 |
| `window-demo` | 插件窗口、悬浮窗、一级页面、信息条和编辑器声明 |
| `float-agent-demo` | 悬浮窗里调用 Agent，接收流式事件，查看余额和用量 |
| `starter-cards-demo` | 新对话页的示例卡和对话包裹 |

**完整插件**

| 插件 | 是什么 |
|---|---|
| `perf-monitor` | 顶栏小部件，实时显示本机 CPU、内存和 GPU 占用 |
| `obsidian-notes` | 本地 Markdown 笔记库，带 Worker，Agent 能读写笔记 |
| `desk-pet` | 桌面小伙伴：悬浮窗形象，会眨眼、打瞌睡，还能替你问 Agent |

## 怎么用

- **让 Agent 写**：StablEdge 已经内置 plugin-creator，直接在对话里说想做什么插件就行。Agent 写完会用 `plugin_pack` 打包成 `.seplugin`，你双击安装包，在确认页点「安装并启用」。
- **照着示例改**：把示例文件夹交给 Agent，让它改好后用 `plugin_pack` 打包。`plugin_pack` 会按实际文件重新填哈希，并用你本机的创作者签名签名。有些示例的清单里留着旧的 `publisher_key_id` 和 `signature`，打包时会被覆盖，自己写新插件时不用写这两项。
- **单独读 Skill**：`skills/plugin-creator/` 和 StablEdge 内置的是同一份。分册里写的 `plugin/sdk/…`、`plugin/protocol/…`，在本仓库对应根目录的 `sdk/`、`protocol/`；`docs/` 下的文档在 [StablEdge 主仓库](https://github.com/StablEdge/StablEdge)里。
- **测试**：`plugins/*/tests/` 用 vitest 和 jsdom 写。

本仓库的内容取自 StablEdge Me 0.4.6 的源码，随 StablEdge 新版本更新。

## 许可证

[Apache-2.0](../LICENSE)。这些文件在 StablEdge 主仓库里按 FSL-1.1-ALv2 授权，本仓库里的这份按 Apache-2.0 授权。第三方文件按各自的许可证授权，清单见 [NOTICE](../NOTICE)。

「StablEdge」「StablEdge Me」「稳定岛」和 StablEdge 标志是商标，不在 Apache-2.0 授权范围内。你的插件可以写「适用于 StablEdge」，但不要说成官方插件。

## 参与

欢迎提 Issue 和 Pull Request，分享你做的插件也行。提交的贡献按 Apache-2.0 授权。
