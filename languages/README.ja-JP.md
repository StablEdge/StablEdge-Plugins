# StablEdge プラグインの例

<p align="center">
<a href="../README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.zh-TW.md">繁體中文（台灣）</a> · <a href="README.zh-HK.md">繁體中文（香港）</a> · <b>日本語</b> · <a href="README.ko-KR.md">한국어</a> · <a href="README.de-DE.md">Deutsch</a> · <a href="README.fr-FR.md">Français</a> · <a href="README.es-ES.md">Español</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.ru-RU.md">Русский</a> · <a href="README.ar-EG.md">العربية</a> · <a href="README.bn-BD.md">বাংলা</a> · <a href="README.th-TH.md">ไทย</a> · <a href="README.ms-MY.md">Bahasa Melayu</a>
</p>

[StablEdge](https://github.com/StablEdge/StablEdge) のプラグインの公開例とスターターテンプレートに加え、StablEdge でプラグインを書くための Skill（plugin-creator）をまとめたものです。改変して自分のプラグインを作ることもできます。ライセンスは Apache-2.0 です。

## 収録内容

| ディレクトリ | 内容 |
|---|---|
| `skills/plugin-creator/` | プラグイン作成用の Skill：`SKILL.md` と 14 冊の分冊で、マニフェスト、ウィンドウ、Worker、ストレージ、ネットワーク、Agent 連携、パッケージ化、トラブルシューティングを解説 |
| `templates/` | 3 つのスターターテンプレート：ワークスペースパネル、独立ウィンドウ、バックグラウンド Worker |
| `examples/` | 8 つの小さな例。それぞれ 1～2 個の機能だけを紹介 |
| `plugins/` | 3 つの公式プラグイン（完成版） |
| `sdk/` | プラグインページと Worker が呼び出せる型定義（TypeScript） |
| `protocol/` | マニフェスト schema とプロトコルレジストリ。新しいプラグインは `protocol/v3/manifest.schema.json` に従って書く |

**例**

| 例 | 紹介内容 |
|---|---|
| `workspace-example` | 最小構成のワークスペースパネル。Agent がパネルを読み書きするための Skill 付き |
| `idea-board` | アイデアメモ：ワークスペースパネル + Agent Skill |
| `task-board` | タスクボード：ワークスペースパネル + Agent Skill |
| `worker-ocr` | プラグイン自身の Worker が OCR サービスを呼び出す。サービスがない場合はプラグイン内の簡易フォールバックを使用 |
| `global-ocr-worker` | 複数のプラグインで共有するグローバル Worker サービス（Python） |
| `window-demo` | プラグインウィンドウ、フローティングウィンドウ、トップレベルページ、情報バー、エディター宣言 |
| `float-agent-demo` | フローティングウィンドウから Agent を呼び出し、ストリーミングイベントを受信し、残高と使用量を確認 |
| `starter-cards-demo` | 新しい会話ページのサンプルカードと会話チップ |

**完成したプラグイン**

| プラグイン | 内容 |
|---|---|
| `perf-monitor` | トップバーのウィジェット。ローカルの CPU、メモリ、GPU 使用率をリアルタイム表示 |
| `obsidian-notes` | ローカルの Markdown ノート保管庫。Worker 付きで、Agent がノートを読み書き可能 |
| `desk-pet` | デスクトップの相棒：フローティングウィンドウのキャラクター。まばたきしたり居眠りしたり、Agent に代わりに質問してくれる |

## 使い方

- **Agent に書いてもらう**：StablEdge には plugin-creator が組み込み済みです。会話の中で作りたいプラグインを伝えるだけです。Agent が書き終えると `plugin_pack` で `.seplugin` にパッケージ化し、あなたはインストールパッケージをダブルクリックし、確認ページで「インストールして有効化」をクリックします。
- **例を参考に改変する**：例のフォルダーを Agent に渡し、修正後に `plugin_pack` でパッケージ化してもらいます。`plugin_pack` は実際のファイルに基づいてハッシュを再計算し、あなたのローカルの作成者署名で署名します。一部の例のマニフェストには古い `publisher_key_id` と `signature` が残っていますが、パッケージ化時に上書きされるため、新しいプラグインを書くときにこれらを記述する必要はありません。
- **Skill を単体で読む**：`skills/plugin-creator/` は StablEdge に組み込まれているものと同じです。分冊にある `plugin/sdk/…`、`plugin/protocol/…` は、このリポジトリではルートの `sdk/`、`protocol/` に対応します。`docs/` 配下のドキュメントは [StablEdge メインリポジトリ](https://github.com/StablEdge/StablEdge)にあります。
- **テスト**：`plugins/*/tests/` は vitest と jsdom で書かれています。

このリポジトリの内容は StablEdge Me 0.4.6 のソースコードから取得しており、StablEdge の新しいバージョンに合わせて更新されます。

## ライセンス

[Apache-2.0](../LICENSE)。これらのファイルは StablEdge メインリポジトリでは FSL-1.1-ALv2 でライセンスされていますが、このリポジトリのものは Apache-2.0 でライセンスされています。第三者のファイルはそれぞれのライセンスに従っており、一覧は [NOTICE](../NOTICE) を参照してください。

「StablEdge」「StablEdge Me」「稳定岛」および StablEdge のロゴは商標であり、Apache-2.0 のライセンス範囲外です。あなたのプラグインに「StablEdge に対応」と書くことはできますが、公式プラグインだと称さないでください。

## コントリビューション

Issue や Pull Request を歓迎します。作成したプラグインの共有も大歓迎です。投稿された貢献は Apache-2.0 でライセンスされます。
