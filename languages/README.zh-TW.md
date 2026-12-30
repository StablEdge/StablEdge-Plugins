# StablEdge 外掛範例

<p align="center">
<a href="../README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <b>繁體中文（台灣）</b> · <a href="README.zh-HK.md">繁體中文（香港）</a> · <a href="README.ja-JP.md">日本語</a> · <a href="README.ko-KR.md">한국어</a> · <a href="README.de-DE.md">Deutsch</a> · <a href="README.fr-FR.md">Français</a> · <a href="README.es-ES.md">Español</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.ru-RU.md">Русский</a> · <a href="README.ar-EG.md">العربية</a> · <a href="README.bn-BD.md">বাংলা</a> · <a href="README.th-TH.md">ไทย</a> · <a href="README.ms-MY.md">Bahasa Melayu</a>
</p>

[StablEdge](https://github.com/StablEdge/StablEdge) 外掛的公開範例與入門範本，另外附上 StablEdge 中撰寫外掛所用的那份 Skill（plugin-creator）。可以照著修改，也可以用來打造自己的外掛，授權為 Apache-2.0。

## 內容有哪些

| 目錄 | 內容 |
|---|---|
| `skills/plugin-creator/` | 建立外掛的 Skill：`SKILL.md` 加上 14 份分冊，講解清單、視窗、Worker、儲存、網路連線、Agent 整合、打包與疑難排解 |
| `templates/` | 三個入門範本：工作區面板、獨立視窗、背景 Worker |
| `examples/` | 八個小範例，每個只示範一或兩項能力 |
| `plugins/` | 三個完整的官方外掛 |
| `sdk/` | 外掛頁面與 Worker 可呼叫的 API 型別（TypeScript） |
| `protocol/` | 清單 schema 與協定登錄表；新外掛請依 `protocol/v3/manifest.schema.json` 撰寫 |

**範例**

| 範例 | 示範內容 |
|---|---|
| `workspace-example` | 最小的工作區面板，附帶一份讓 Agent 讀寫面板的 Skill |
| `idea-board` | 靈感便條：工作區面板 + Agent Skill |
| `task-board` | 任務看板：工作區面板 + Agent Skill |
| `worker-ocr` | 外掛內建 Worker，呼叫 OCR 服務，服務不可用時改用外掛內的簡易備援 |
| `global-ocr-worker` | 全域 Worker 服務（Python），可供多個外掛共用 |
| `window-demo` | 外掛視窗、浮動視窗、一級頁面、資訊列與編輯器宣告 |
| `float-agent-demo` | 在浮動視窗中呼叫 Agent、接收串流事件、查看餘額與用量 |
| `starter-cards-demo` | 新對話頁的範例卡片與對話標籤 |

**完整外掛**

| 外掛 | 說明 |
|---|---|
| `perf-monitor` | 頂欄小工具，即時顯示本機 CPU、記憶體與 GPU 使用率 |
| `obsidian-notes` | 本機 Markdown 筆記庫，附帶 Worker，Agent 可讀寫筆記 |
| `desk-pet` | 桌面小夥伴：浮動視窗角色，會眨眼、打瞌睡，還能幫你詢問 Agent |

## 使用方式

- **讓 Agent 撰寫**：StablEdge 已內建 plugin-creator，只要在對話中說出想做什麼外掛即可。Agent 寫完後會用 `plugin_pack` 打包成 `.seplugin`，你雙擊安裝包，在確認頁面點選「安裝並啟用」。
- **參照範例修改**：把範例資料夾交給 Agent，請它修改好後用 `plugin_pack` 打包。`plugin_pack` 會依實際檔案重新填入雜湊值，並以你本機的創作者簽章進行簽署。部分範例的清單中仍留有舊的 `publisher_key_id` 和 `signature`，打包時會被覆寫，自行撰寫新外掛時不必填寫這兩項。
- **單獨閱讀 Skill**：`skills/plugin-creator/` 與 StablEdge 內建的是同一份。分冊中提到的 `plugin/sdk/…`、`plugin/protocol/…`，在本儲存庫對應根目錄下的 `sdk/`、`protocol/`；`docs/` 下的文件則位於 [StablEdge 主儲存庫](https://github.com/StablEdge/StablEdge)。
- **測試**：`plugins/*/tests/` 使用 vitest 和 jsdom 撰寫。

本儲存庫的內容取自 StablEdge Me 0.4.6 的原始碼，會隨 StablEdge 新版本更新。

## 授權條款

[Apache-2.0](../LICENSE)。這些檔案在 StablEdge 主儲存庫中依 FSL-1.1-ALv2 授權，本儲存庫中的這份則依 Apache-2.0 授權。第三方檔案依各自授權條款授權，清單請見 [NOTICE](../NOTICE)。

「StablEdge」「StablEdge Me」「稳定岛」與 StablEdge 標誌為商標，不在 Apache-2.0 授權範圍內。你的外掛可以寫「適用於 StablEdge」，但不要宣稱是官方外掛。

## 參與貢獻

歡迎提出 Issue 與 Pull Request，也歡迎分享你製作的外掛。提交的貢獻依 Apache-2.0 授權。
