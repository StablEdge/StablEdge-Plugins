# StablEdge-Plugin-Beispiele

<p align="center">
<a href="../README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.zh-TW.md">繁體中文（台灣）</a> · <a href="README.zh-HK.md">繁體中文（香港）</a> · <a href="README.ja-JP.md">日本語</a> · <a href="README.ko-KR.md">한국어</a> · <b>Deutsch</b> · <a href="README.fr-FR.md">Français</a> · <a href="README.es-ES.md">Español</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.ru-RU.md">Русский</a> · <a href="README.ar-EG.md">العربية</a> · <a href="README.bn-BD.md">বাংলা</a> · <a href="README.th-TH.md">ไทย</a> · <a href="README.ms-MY.md">Bahasa Melayu</a>
</p>

Öffentliche Beispiele und Startvorlagen für [StablEdge](https://github.com/StablEdge/StablEdge)-Plugins, dazu der Skill, mit dem in StablEdge Plugins geschrieben werden (plugin-creator). Du kannst sie anpassen oder als Grundlage für eigene Plugins verwenden. Lizenz: Apache-2.0.

## Inhalt

| Verzeichnis | Inhalt |
|---|---|
| `skills/plugin-creator/` | Skill zum Erstellen von Plugins: `SKILL.md` plus 14 Referenzdateien zu Manifest, Fenstern, Worker, Speicher, Netzwerkzugriff, Agent-Anbindung, Paketierung und Fehlerbehebung |
| `templates/` | Drei Startvorlagen: Arbeitsbereich-Panel, eigenständiges Fenster, Hintergrund-Worker |
| `examples/` | Acht kleine Beispiele, die jeweils nur ein oder zwei Funktionen zeigen |
| `plugins/` | Drei vollständige offizielle Plugins |
| `sdk/` | Typen der Schnittstellen, die Plugin-Seiten und Worker aufrufen können (TypeScript) |
| `protocol/` | Manifest-Schemas und Protokoll-Registries; neue Plugins richten sich nach `protocol/v3/manifest.schema.json` |

**Beispiele**

| Beispiel | Was es zeigt |
|---|---|
| `workspace-example` | Das kleinste Arbeitsbereich-Panel, mit einem Skill, über den der Agent das Panel lesen und bearbeiten kann |
| `idea-board` | Ideen-Notizzettel: Arbeitsbereich-Panel + Agent-Skill |
| `task-board` | Aufgabenboard: Arbeitsbereich-Panel + Agent-Skill |
| `worker-ocr` | Plugin mit eigenem Worker, der einen OCR-Dienst aufruft; ist der Dienst nicht verfügbar, greift ein einfacher Fallback im Plugin |
| `global-ocr-worker` | Globaler Worker-Dienst (Python), den mehrere Plugins gemeinsam nutzen |
| `window-demo` | Plugin-Fenster, schwebende Fenster, Seiten der obersten Ebene, Infoleisten und Editor-Deklarationen |
| `float-agent-demo` | Den Agent aus einem schwebenden Fenster aufrufen, gestreamte Ereignisse empfangen, Guthaben und Verbrauch anzeigen |
| `starter-cards-demo` | Beispielkarten auf der Seite für neue Unterhaltungen und Chat-Chips |

**Vollständige Plugins**

| Plugin | Was es ist |
|---|---|
| `perf-monitor` | Widget in der oberen Leiste, das die CPU-, Arbeitsspeicher- und GPU-Auslastung dieses Computers live anzeigt |
| `obsidian-notes` | Lokale Markdown-Notizsammlung mit Worker; der Agent kann Notizen lesen und schreiben |
| `desk-pet` | Desktop-Begleiter als Figur in einem schwebenden Fenster: blinzelt, döst ein und kann für dich den Agent fragen |

## Verwendung

- **Den Agent schreiben lassen**: plugin-creator ist in StablEdge bereits eingebaut. Sag einfach in einer Unterhaltung, welches Plugin du möchtest. Der Agent packt es mit `plugin_pack` zu einer `.seplugin`-Datei; doppelklicke auf das Paket und wähle auf der Bestätigungsseite "Installieren und aktivieren".
- **Von einem Beispiel ausgehen**: Gib dem Agent einen Beispielordner, lass ihn deine Änderungen vornehmen und das Ergebnis mit `plugin_pack` packen. `plugin_pack` trägt die Hashes anhand der tatsächlichen Dateien neu ein und signiert das Paket mit deiner lokalen Ersteller-Signatur. Einige Beispiel-Manifeste enthalten noch alte Felder `publisher_key_id` und `signature`; sie werden beim Packen überschrieben, und in neuen Plugins brauchst du sie nicht.
- **Den Skill einzeln lesen**: `skills/plugin-creator/` ist dieselbe Fassung, die in StablEdge eingebaut ist. Pfade wie `plugin/sdk/…` und `plugin/protocol/…` in den Referenzdateien entsprechen `sdk/` und `protocol/` im Stammverzeichnis dieses Repositorys; Dokumente unter `docs/` liegen im [StablEdge-Hauptrepository](https://github.com/StablEdge/StablEdge).
- **Tests**: `plugins/*/tests/` sind mit vitest und jsdom geschrieben.

Die Inhalte dieses Repositorys stammen aus dem Quellcode von StablEdge Me 0.4.6 und werden mit neuen StablEdge-Versionen aktualisiert.

## Lizenz

[Apache-2.0](../LICENSE). Im StablEdge-Hauptrepository stehen diese Dateien unter FSL-1.1-ALv2, die Kopien in diesem Repository unter Apache-2.0. Dateien von Drittanbietern stehen unter ihren eigenen Lizenzen; die Liste steht in [NOTICE](../NOTICE).

"StablEdge", "StablEdge Me", "稳定岛" und das StablEdge-Logo sind Marken und nicht von der Apache-2.0-Lizenz abgedeckt. Du darfst dein Plugin als "für StablEdge" bezeichnen, gib es aber nicht als offizielles Plugin aus.

## Mitmachen

Issues und Pull Requests sind willkommen, ebenso Plugins, die du gebaut hast. Eingereichte Beiträge stehen unter Apache-2.0.
