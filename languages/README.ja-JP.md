# StablEdge プラグインのサンプル

<p align="center">
<a href="../README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.zh-TW.md">繁體中文（台灣）</a> · <a href="README.zh-HK.md">繁體中文（香港）</a> · <b>日本語</b> · <a href="README.ko-KR.md">한국어</a> · <a href="README.de-DE.md">Deutsch</a> · <a href="README.fr-FR.md">Français</a> · <a href="README.es-ES.md">Español</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.ru-RU.md">Русский</a> · <a href="README.ar-EG.md">العربية</a> · <a href="README.bn-BD.md">বাংলা</a> · <a href="README.th-TH.md">ไทย</a> · <a href="README.ms-MY.md">Bahasa Melayu</a>
</p>

[StablEdge](https://github.com/StablEdge/StablEdge) プラグインの公開サンプルとスターターテンプレート、それに StablEdge でプラグインを書くときに使う Skill（plugin-creator）をまとめています。改変して使うことも、自分のプラグインの土台にすることもできます。ライセンスは Apache-2.0 です。

## 含まれるもの

| ディレクトリ | 内容 |
|---|---|
| `skills/plugin-creator/` | プラグイン作成 Skill：`SKILL.md` と 14 の分冊。マニフェスト、ウィンドウ、Worker、ストレージ、ネットワーク、Agent 連携、パッケージ化、トラブルシューティングを解説 |
| `templates/` | 3 つのスターターテンプレート：ワークスペースパネル、独立ウィンドウ、バックグラウンド Worker |
| `examples/` | 8 つの小さなサンプル。それぞれ 1〜2 個の機能だけを示します |
| `plugins/` | 3 つの完成した公式プラグイン |
| `sdk/` | プラグインのページと Worker から呼び出せるインターフェースの型（TypeScript） |
| `protocol/` | マニフェストのスキーマとプロトコルのレジストリ。新しいプラグインは `protocol/v3/manifest.schema.json` に従って書きます |

**サンプル**

| サンプル | 示す内容 |
|---|---|
| `workspace-example` | 最小のワークスペースパネル。Agent がパネルを読み書きするための Skill 付き |
| `idea-board` | アイデア付箋：ワークスペースパネル + Agent Skill |
| `task-board` | タスクボード：ワークスペースパネル + Agent Skill |
| `worker-ocr` | 独自の Worker を持つプラグイン。OCR サービスを呼び出し、サービスがないときはプラグイン内の簡易フォールバックを使います |
| `global-ocr-worker` | 複数のプラグインで共有するグローバル Worker サービス（Python） |
| `window-demo` | プラグインウィンドウ、フローティングウィンドウ、トップレベルページ、情報バー、エディターの宣言 |
| `float-agent-demo` | フローティングウィンドウから Agent を呼び出し、ストリーミングイベントを受け取り、残高と使用量を確認 |
| `starter-cards-demo` | 新しい会話ページのサンプルカードと会話チップ |

**完成したプラグイン**

| プラグイン | 概要 |
|---|---|
| `perf-monitor` | このパソコンの CPU、メモリ、GPU の使用率をリアルタイムに表示するトップバーのウィジェット |
| `obsidian-notes` | ローカルの Markdown ノート保管庫。Worker 付きで、Agent がノートを読み書きできます |
| `desk-pet` | デスクトップの相棒：フローティングウィンドウのキャラクターで、まばたきや居眠りをし、代わりに Agent に質問することもできます |

## 使い方

- **Agent に書かせる**：StablEdge には plugin-creator が組み込まれているので、会話の中で作りたいプラグインを伝えるだけです。Agent は書き終えると `plugin_pack` で `.seplugin` にパッケージ化します。パッケージをダブルクリックし、確認画面で「インストールして有効化」をクリックしてください。
- **サンプルを改造する**：サンプルのフォルダーを Agent に渡し、変更してから `plugin_pack` でパッケージ化してもらいます。`plugin_pack` は実際のファイルに基づいてハッシュを入れ直し、このパソコンのクリエイター署名で署名します。一部のサンプルのマニフェストには古い `publisher_key_id` と `signature` が残っていますが、パッケージ化の際に上書きされます。新しいプラグインを自分で書くときは、この 2 項目は不要です。
- **Skill だけを読む**：`skills/plugin-creator/` は StablEdge に組み込まれているものと同じです。分冊にある `plugin/sdk/…`、`plugin/protocol/…` は、このリポジトリのルートにある `sdk/`、`protocol/` に対応します。`docs/` 以下のドキュメントは [StablEdge のメインリポジトリ](https://github.com/StablEdge/StablEdge)にあります。
- **テスト**：`plugins/*/tests/` は vitest と jsdom で書かれています。

このリポジトリの内容は StablEdge Me 0.4.6 のソースコードから取ったもので、StablEdge の新しいバージョンに合わせて更新されます。

## ライセンス

[Apache-2.0](../LICENSE)。これらのファイルは StablEdge のメインリポジトリでは FSL-1.1-ALv2 でライセンスされ、このリポジトリにあるものは Apache-2.0 でライセンスされます。サードパーティのファイルはそれぞれのライセンスに従います。一覧は [NOTICE](../NOTICE) を参照してください。

「StablEdge」「StablEdge Me」「稳定岛」および StablEdge のロゴは商標であり、Apache-2.0 のライセンス対象外です。自分のプラグインに「StablEdge 対応」と書くことはできますが、公式プラグインであるかのように表示しないでください。

## コントリビュート

Issue や Pull Request を歓迎します。作ったプラグインの共有も歓迎です。提出されたコントリビューションは Apache-2.0 でライセンスされます。
