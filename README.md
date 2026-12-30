# StablEdge Plugins

<p align="center">
<b>English</b> · <a href="languages/README.zh-CN.md">简体中文</a> · <a href="languages/README.zh-TW.md">繁體中文（台灣）</a> · <a href="languages/README.zh-HK.md">繁體中文（香港）</a> · <a href="languages/README.ja-JP.md">日本語</a> · <a href="languages/README.ko-KR.md">한국어</a> · <a href="languages/README.de-DE.md">Deutsch</a> · <a href="languages/README.fr-FR.md">Français</a> · <a href="languages/README.es-ES.md">Español</a> · <a href="languages/README.pt-BR.md">Português (Brasil)</a> · <a href="languages/README.ru-RU.md">Русский</a> · <a href="languages/README.ar-EG.md">العربية</a> · <a href="languages/README.bn-BD.md">বাংলা</a> · <a href="languages/README.th-TH.md">ไทย</a> · <a href="languages/README.ms-MY.md">Bahasa Melayu</a>
</p>

Example plugins and starter templates for [StablEdge](https://github.com/StablEdge/StablEdge), plus the skill StablEdge uses to write plugins (plugin-creator). Copy them, change them, build your own plugins on them. Licensed under Apache-2.0.

## What's here

| Folder | Contents |
|---|---|
| `skills/plugin-creator/` | The plugin-creator skill: `SKILL.md` plus 14 reference files on the manifest, windows, workers, storage, networking, agent integration, packaging and troubleshooting |
| `templates/` | Three starter templates: workspace panel, standalone window, background worker |
| `examples/` | Eight small examples, each showing one or two capabilities |
| `plugins/` | Three complete official plugins |
| `sdk/` | TypeScript types for the APIs that plugin pages and workers can call |
| `protocol/` | Manifest schemas and protocol registries; new plugins follow `protocol/v3/manifest.schema.json` |

**Examples**

| Example | What it shows |
|---|---|
| `workspace-example` | The smallest workspace panel, with a skill that lets the agent read and update it |
| `idea-board` | Idea notes: workspace panel + agent skill |
| `task-board` | Task board: workspace panel + agent skill |
| `worker-ocr` | A plugin with its own worker that calls an OCR service, with a simple built-in fallback when the service is missing |
| `global-ocr-worker` | A global worker service (Python) shared by several plugins |
| `window-demo` | Plugin windows, floating windows, top-level pages, info bars and editor declarations |
| `float-agent-demo` | Calling the agent from a floating window, receiving streamed events, showing balance and usage |
| `starter-cards-demo` | Starter cards on the new-conversation page, and chat chips |

**Complete plugins**

| Plugin | What it is |
|---|---|
| `perf-monitor` | A top-bar widget showing live CPU, memory and GPU usage |
| `obsidian-notes` | A local Markdown notes vault with a worker; the agent can read and write notes |
| `desk-pet` | A desktop companion in a floating window: it blinks, dozes off, and can ask the agent for you |

## How to use it

- **Let the agent write it**: plugin-creator is built into StablEdge. Just say in a conversation what plugin you want. The agent packs it into a `.seplugin` file with `plugin_pack`; double-click the package and choose "Install and enable" on the confirmation page.
- **Start from an example**: hand an example folder to the agent, ask it to make your changes and pack it with `plugin_pack`. `plugin_pack` refills the file hashes from the actual files and signs the package with your local creator signature. Some example manifests still carry old `publisher_key_id` and `signature` fields; they are overwritten when packing, and you don't need them in new plugins.
- **Read the skill on its own**: `skills/plugin-creator/` is the same copy that ships with StablEdge. Paths written as `plugin/sdk/…` and `plugin/protocol/…` map to `sdk/` and `protocol/` at the root of this repository; documents under `docs/` are in the [StablEdge repository](https://github.com/StablEdge/StablEdge).
- **Tests**: `plugins/*/tests/` use vitest and jsdom.

The contents are taken from the StablEdge Me 0.4.6 source and are updated with new StablEdge releases.

## License

[Apache-2.0](LICENSE). In the StablEdge repository these files are licensed under FSL-1.1-ALv2; the copies in this repository are licensed under Apache-2.0. Third-party files keep their own licenses; see [NOTICE](NOTICE).

"StablEdge", "StablEdge Me", "稳定岛" and the StablEdge logos are trademarks and are not licensed under Apache-2.0. You may say your plugin is "for StablEdge", but don't present it as an official plugin.

## Contributing

Issues and pull requests are welcome, and so are plugins you've built. Contributions are licensed under Apache-2.0.
