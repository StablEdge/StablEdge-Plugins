# StablEdge 外掛案例

<p align="center">
<a href="../README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.zh-TW.md">繁體中文（台灣）</a> · <b>繁體中文（香港）</b> · <a href="README.ja-JP.md">日本語</a> · <a href="README.ko-KR.md">한국어</a> · <a href="README.de-DE.md">Deutsch</a> · <a href="README.fr-FR.md">Français</a> · <a href="README.es-ES.md">Español</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.ru-RU.md">Русский</a> · <a href="README.ar-EG.md">العربية</a> · <a href="README.bn-BD.md">বাংলা</a> · <a href="README.th-TH.md">ไทย</a> · <a href="README.ms-MY.md">Bahasa Melayu</a>
</p>

[StablEdge](https://github.com/StablEdge/StablEdge) 外掛的公開案例和入門範本，另外附有 StablEdge 內用來撰寫外掛的 Skill（plugin-creator）。可以照樣修改，也可以拿去製作自己的外掛，許可證為 Apache-2.0。

## 有甚麼內容

| 目錄 | 內容 |
|---|---|
| `skills/plugin-creator/` | 建立外掛的 Skill：`SKILL.md` 加上 14 份分冊，講解清單、視窗、Worker、儲存、網絡連線、Agent 聯動、打包及疑難排解 |
| `templates/` | 三個起步範本：工作區面板、獨立視窗、背景 Worker |
| `examples/` | 八個小範例，每個只示範一至兩項功能 |
| `plugins/` | 三個完整的官方外掛 |
| `sdk/` | 外掛頁面及 Worker 可以呼叫的介面類型（TypeScript） |
| `protocol/` | 清單 schema 及協議註冊表；新外掛按 `protocol/v3/manifest.schema.json` 撰寫 |

**範例**

| 範例 | 示範內容 |
|---|---|
| `workspace-example` | 最小的工作區面板，附有一份讓 Agent 讀寫面板的 Skill |
| `idea-board` | 靈感便條：工作區面板 + Agent Skill |
| `task-board` | 任務看板：工作區面板 + Agent Skill |
| `worker-ocr` | 外掛內置 Worker，呼叫 OCR 服務，服務不在時使用外掛內的簡易備援 |
| `global-ocr-worker` | 全域 Worker 服務（Python），供多個外掛共用 |
| `window-demo` | 外掛視窗、浮動視窗、一級頁面、資訊列及編輯器聲明 |
| `float-agent-demo` | 在浮動視窗中呼叫 Agent、接收串流事件、查看餘額及用量 |
| `starter-cards-demo` | 新對話頁的範例卡及對話標籤 |

**完整外掛**

| 外掛 | 簡介 |
|---|---|
| `perf-monitor` | 頂欄小工具，即時顯示本機 CPU、記憶體及 GPU 使用率 |
| `obsidian-notes` | 本機 Markdown 筆記庫，附有 Worker，Agent 可以讀寫筆記 |
| `desk-pet` | 桌面小夥伴：浮動視窗形象，會眨眼、打瞌睡，還可以替你問 Agent |

## 使用方法

- **讓 Agent 撰寫**：StablEdge 已內置 plugin-creator，直接在對話中說出想製作甚麼外掛即可。Agent 寫完後會用 `plugin_pack` 打包成 `.seplugin`，你雙擊安裝包，在確認頁點擊「安裝並啟用」。
- **照範例修改**：將範例資料夾交給 Agent，讓它修改好後用 `plugin_pack` 打包。`plugin_pack` 會按實際檔案重新填入雜湊值，並用你本機的創作者簽章簽署。有些範例的清單保留了舊的 `publisher_key_id` 和 `signature`，打包時會被覆蓋，自己寫新外掛時不用填這兩項。
- **單獨閱讀 Skill**：`skills/plugin-creator/` 與 StablEdge 內置的是同一份。分冊所寫的 `plugin/sdk/…`、`plugin/protocol/…`，在本儲存庫對應根目錄的 `sdk/`、`protocol/`；`docs/` 下的文件在 [StablEdge 主儲存庫](https://github.com/StablEdge/StablEdge)內。
- **測試**：`plugins/*/tests/` 使用 vitest 和 jsdom 編寫。

本儲存庫的內容取自 StablEdge Me 0.4.6 的源碼，會隨 StablEdge 新版本更新。

## 許可證

[Apache-2.0](../LICENSE)。這些檔案在 StablEdge 主儲存庫中按 FSL-1.1-ALv2 授權，本儲存庫內的這份按 Apache-2.0 授權。第三方檔案按各自的許可證授權，清單見 [NOTICE](../NOTICE)。

「StablEdge」「StablEdge Me」「稳定岛」及 StablEdge 標誌為商標，不在 Apache-2.0 授權範圍內。你的外掛可以寫「適用於 StablEdge」，但不要說成官方外掛。

## 參與

歡迎提出 Issue 和 Pull Request，分享你製作的外掛亦可。提交的貢獻按 Apache-2.0 授權。
