# StablEdge-Plugin-Beispiele

<p align="center">
<a href="../README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.zh-TW.md">繁體中文（台灣）</a> · <a href="README.zh-HK.md">繁體中文（香港）</a> · <a href="README.ja-JP.md">日本語</a> · <a href="README.ko-KR.md">한국어</a> · <b>Deutsch</b> · <a href="README.fr-FR.md">Français</a> · <a href="README.es-ES.md">Español</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.ru-RU.md">Русский</a> · <a href="README.ar-EG.md">العربية</a> · <a href="README.bn-BD.md">বাংলা</a> · <a href="README.th-TH.md">ไทย</a> · <a href="README.ms-MY.md">Bahasa Melayu</a>
</p>

[StablEdge](https://github.com/StablEdge/StablEdge) – öffentliche Beispiele und Startvorlagen für Plugins sowie der Skill (plugin-creator), mit dem in StablEdge Plugins geschrieben werden. Sie können sie anpassen und als Grundlage für eigene Plugins verwenden. Lizenz: Apache-2.0.

## Was enthalten ist

| Ordner | Inhalt |
|---|---|
| `skills/plugin-creator/` | Der Skill zum Erstellen von Plugins: `SKILL.md` plus 14 Einzelbände zu Manifest, Fenstern, Worker, Speicher, Netzwerk, Agent-Integration, Paketierung und Fehlerbehebung |
| `templates/` | Drei Startvorlagen: Arbeitsbereichs-Panel, eigenständiges Fenster, Hintergrund-Worker |
| `examples/` | Acht kleine Beispiele, jedes zeigt nur ein oder zwei Funktionen |
| `plugins/` | Drei vollständige offizielle Plugins |
| `sdk/` | Schnittstellentypen (TypeScript) für die APIs, die Plugin-Seiten und Worker aufrufen können |
| `protocol/` | Manifest-Schemas und Protokollregister; neue Plugins folgen `protocol/v3/manifest.schema.json` |

**Beispiele**

| Beispiel | Was es zeigt |
|---|---|
| `workspace-example` | Das kleinste Arbeitsbereichs-Panel mit einem Skill, mit dem der Agent es lesen und bearbeiten kann |
| `idea-board` | Ideenzettel: Arbeitsbereichs-Panel + Agent-Skill |
| `task-board` | Aufgabenboard: Arbeitsbereichs-Panel + Agent-Skill |
| `worker-ocr` | Plugin mit eigenem Worker, der einen OCR-Dienst aufruft; ist der Dienst nicht verfügbar, greift ein einfacher Fallback im Plugin |
| `global-ocr-worker` | Globaler Worker-Dienst (Python), der von mehreren Plugins gemeinsam genutzt wird |
| `window-demo` | Plugin-Fenster, schwebende Fenster, Top-Level-Seiten, Infoleisten und Editor-Deklarationen |
| `float-agent-demo` | Den Agent aus einem schwebenden Fenster aufrufen, Streaming-Ereignisse empfangen, Guthaben und Verbrauch anzeigen |
| `starter-cards-demo` | Beispielkarten auf der Seite für neue Unterhaltungen und Chat-Chips |

**Vollständige Plugins**

| Plugin | Beschreibung |
|---|---|
| `perf-monitor` | Widget in der oberen Leiste, zeigt lokale CPU-, Arbeitsspeicher- und GPU-Auslastung in Echtzeit |
| `obsidian-notes` | Lokale Markdown-Notizsammlung mit Worker; der Agent kann Notizen lesen und schreiben |
| `desk-pet` | Desktop-Begleiter: eine Figur in einem schwebenden Fenster, die blinzelt und döst und den Agent für Sie fragen kann |

## Verwendung

- **Den Agent schreiben lassen**: plugin-creator ist in StablEdge integriert. Sagen Sie einfach in einer Unterhaltung, welches Plugin Sie möchten. Der Agent verpackt es mit `plugin_pack` in eine `.seplugin`-Datei; Sie doppelklicken auf das Installationspaket und wählen auf der Bestätigungsseite „Installieren und aktivieren“.
- **Beispiele abwandeln**: Geben Sie einen Beispielordner an den Agent und lassen Sie ihn die Änderungen vornehmen und mit `plugin_pack` verpacken. `plugin_pack` berechnet die Hashes anhand der tatsächlichen Dateien neu und signiert das Paket mit Ihrer lokalen Ersteller-Signatur. Einige Beispiel-Manifeste enthalten noch alte Felder `publisher_key_id` und `signature`; sie werden beim Verpacken überschrieben, in neuen Plugins brauchen Sie sie nicht.
- **Den Skill einzeln lesen**: `skills/plugin-creator/` ist dieselbe Fassung wie in StablEdge. Die in den Einzelbänden genannten Pfade `plugin/sdk/…` und `plugin/protocol/…` entsprechen in diesem Repository `sdk/` und `protocol/` im Wurzelverzeichnis; Dokumente unter `docs/` finden Sie im [StablEdge-Hauptrepository](https://github.com/StablEdge/StablEdge).
- **Tests**: `plugins/*/tests/` sind mit vitest und jsdom geschrieben.

Die Inhalte stammen aus dem Quellcode von StablEdge Me 0.4.6 und werden mit neuen StablEdge-Versionen aktualisiert.

## Lizenz

[Apache-2.0](../LICENSE). Im Hauptrepository von StablEdge stehen diese Dateien unter FSL-1.1-ALv2; die Kopien in diesem Repository stehen unter Apache-2.0. Dateien von Dritten behalten ihre eigenen Lizenzen; die Liste steht in [NOTICE](../NOTICE).

„StablEdge“, „StablEdge Me“, „稳定岛“ und die StablEdge-Logos sind Marken und nicht unter Apache-2.0 lizenziert. Sie dürfen sagen, dass Ihr Plugin „für StablEdge“ ist, dürfen es aber nicht als offizielles Plugin darstellen.

## Mitwirken

Issues und Pull Requests sind willkommen, ebenso Plugins, die Sie gebaut haben. Beiträge stehen unter Apache-2.0.
