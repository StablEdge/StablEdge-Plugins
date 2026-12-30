# StablEdge 外掛範例

<p align="center">
<a href="../README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <b>繁體中文（台灣）</b> · <a href="README.zh-HK.md">繁體中文（香港）</a> · <a href="README.ja-JP.md">日本語</a> · <a href="README.ko-KR.md">한국어</a> · <a href="README.de-DE.md">Deutsch</a> · <a href="README.fr-FR.md">Français</a> · <a href="README.es-ES.md">Español</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.ru-RU.md">Русский</a> · <a href="README.ar-EG.md">العربية</a> · <a href="README.bn-BD.md">বাংলা</a> · <a href="README.th-TH.md">ไทย</a> · <a href="README.ms-MY.md">Bahasa Melayu</a>
</p>

[StablEdge](https://github.com/StablEdge/StablEdge) 外掛的公開範例和入門範本，另附 StablEdge 中用來撰寫外掛的那份 Skill（plugin-creator）。可以照著修改，也可以拿來做自己的外掛，授權條款為 Apache-2.0。

## 內容

| 目錄 | 內容 |
|---|---|
| `skills/plugin-creator/` | 外掛建立 Skill：`SKILL.md` 加上 14 份分冊，說明資訊清單、視窗、Worker、儲存空間、網路連線、Agent 連動、打包和疑難排解 |
| `templates/` | 三個入門範本：工作區面板、獨立視窗、背景 Worker |
| `examples/` | 八個小範例，每個只示範一兩項功能 |
| `plugins/` | 三個完整的官方外掛 |
| `sdk/` | 外掛頁面和 Worker 可呼叫的介面型別（TypeScript） |
| `protocol/` | 資訊清單 schema 和協定登錄表；新外掛請依照 `protocol/v3/manifest.schema.json` 撰寫 |

**範例**

| 範例 | 示範內容 |
|---|---|
| `workspace-example` | 最小的工作區面板，附一份讓 Agent 讀寫面板的 Skill |
| `idea-board` | 靈感便利貼：工作區面板 + Agent Skill |
| `task-board` | 任務看板：工作區面板 + Agent Skill |
| `worker-ocr` | 外掛自帶 Worker，呼叫 OCR 服務，服務不在時改用外掛內建的簡易備援 |
| `global-ocr-worker` | 全域 Worker 服務（Python），供多個外掛共用 |
| `window-demo` | 外掛視窗、浮動視窗、一級頁面、資訊列和編輯器宣告 |
| `float-agent-demo` | 在浮動視窗中呼叫 Agent、接收串流事件、查看餘額和用量 |
| `starter-cards-demo` | 新對話頁的範例卡片和對話標籤 |

**完整外掛**

| 外掛 | 簡介 |
|---|---|
| `perf-monitor` | 頂端列小工具，即時顯示本機 CPU、記憶體和 GPU 使用率 |
| `obsidian-notes` | 本機 Markdown 筆記庫，附 Worker，Agent 可以讀寫筆記 |
| `desk-pet` | 桌面小夥伴：浮動視窗中的角色，會眨眼、打瞌睡，還能替你問 Agent |

## 使用方式

- **讓 Agent 寫**：StablEdge 已內建 plugin-creator，直接在對話中說想做什麼外掛就行。Agent 寫完會用 `plugin_pack` 打包成 `.seplugin`，你按兩下安裝套件，在確認頁點「安裝並啟用」。
- **照著範例改**：把範例資料夾交給 Agent，讓它改好後用 `plugin_pack` 打包。`plugin_pack` 會依實際檔案重新填入雜湊值，並用你本機的創作者簽章簽署。有些範例的資訊清單裡留著舊的 `publisher_key_id` 和 `signature`，打包時會被覆寫，自己寫新外掛時不用寫這兩項。
- **單獨閱讀 Skill**：`skills/plugin-creator/` 和 StablEdge 內建的是同一份。分冊中寫的 `plugin/sdk/…`、`plugin/protocol/…`，對應本儲存庫根目錄的 `sdk/`、`protocol/`；`docs/` 下的文件在 [StablEdge 主儲存庫](https://github.com/StablEdge/StablEdge)中。
- **測試**：`plugins/*/tests/` 以 vitest 和 jsdom 撰寫。

本儲存庫的內容取自 StablEdge Me 0.4.6 的原始碼，隨 StablEdge 新版本更新。

## 授權條款

[Apache-2.0](../LICENSE)。這些檔案在 StablEdge 主儲存庫中以 FSL-1.1-ALv2 授權，本儲存庫中的這份以 Apache-2.0 授權。第三方檔案依各自的授權條款授權，清單見 [NOTICE](../NOTICE)。

「StablEdge」「StablEdge Me」「稳定岛」和 StablEdge 標誌是商標，不在 Apache-2.0 授權範圍內。你的外掛可以寫「適用於 StablEdge」，但不要說成官方外掛。

## 參與貢獻

歡迎提出 Issue 和 Pull Request，也歡迎分享你做的外掛。提交的貢獻以 Apache-2.0 授權。
