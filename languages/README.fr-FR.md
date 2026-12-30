# Exemples de plugins StablEdge

<p align="center">
<a href="../README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.zh-TW.md">繁體中文（台灣）</a> · <a href="README.zh-HK.md">繁體中文（香港）</a> · <a href="README.ja-JP.md">日本語</a> · <a href="README.ko-KR.md">한국어</a> · <a href="README.de-DE.md">Deutsch</a> · <b>Français</b> · <a href="README.es-ES.md">Español</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.ru-RU.md">Русский</a> · <a href="README.ar-EG.md">العربية</a> · <a href="README.bn-BD.md">বাংলা</a> · <a href="README.th-TH.md">ไทย</a> · <a href="README.ms-MY.md">Bahasa Melayu</a>
</p>

[StablEdge](https://github.com/StablEdge/StablEdge) : exemples publics et modèles de départ pour plugins, ainsi que le Skill (plugin-creator) utilisé dans StablEdge pour écrire des plugins. Vous pouvez les copier et les modifier pour créer vos propres plugins. Licence : Apache-2.0.

## Contenu

| Dossier | Contenu |
|---|---|
| `skills/plugin-creator/` | Le Skill de création de plugins : `SKILL.md` et 14 fascicules sur le manifeste, les fenêtres, les Worker, le stockage, le réseau, l'intégration Agent, l'empaquetage et le dépannage |
| `templates/` | Trois modèles de départ : panneau d'espace de travail, fenêtre autonome, Worker en arrière-plan |
| `examples/` | Huit petits exemples, chacun ne présentant qu'une ou deux capacités |
| `plugins/` | Trois plugins officiels complets |
| `sdk/` | Types d'interface (TypeScript) des API que les pages de plugins et les Worker peuvent appeler |
| `protocol/` | Schémas de manifeste et registres de protocole ; les nouveaux plugins suivent `protocol/v3/manifest.schema.json` |

**Exemples**

| Exemple | Ce qu'il montre |
|---|---|
| `workspace-example` | Le plus petit panneau d'espace de travail, avec un Skill permettant à l'Agent de le lire et de le modifier |
| `idea-board` | Notes d'idées : panneau d'espace de travail + Agent Skill |
| `task-board` | Tableau des tâches : panneau d'espace de travail + Agent Skill |
| `worker-ocr` | Plugin avec son propre Worker qui appelle un service OCR, avec un repli simple intégré au plugin si le service est absent |
| `global-ocr-worker` | Service Worker global (Python) partagé par plusieurs plugins |
| `window-demo` | Fenêtres de plugin, fenêtres flottantes, pages de premier niveau, barres d'information et déclarations d'éditeur |
| `float-agent-demo` | Appeler l'Agent depuis une fenêtre flottante, recevoir des événements en flux, consulter le solde et l'utilisation |
| `starter-cards-demo` | Cartes d'exemple sur la page de nouvelle conversation et puces de conversation |

**Plugins complets**

| Plugin | Présentation |
|---|---|
| `perf-monitor` | Widget de barre supérieure affichant en temps réel l'utilisation locale du CPU, de la mémoire et du GPU |
| `obsidian-notes` | Base de notes Markdown locale avec Worker ; l'Agent peut lire et écrire les notes |
| `desk-pet` | Compagnon de bureau : une figure dans une fenêtre flottante qui cligne des yeux, somnole et peut interroger l'Agent pour vous |

## Utilisation

- **Laisser l'Agent écrire** : plugin-creator est intégré à StablEdge. Il suffit de dire dans une conversation quel plugin vous voulez. Une fois écrit, l'Agent le conditionne avec `plugin_pack` dans un fichier `.seplugin` ; vous double-cliquez sur le paquet d'installation et cliquez sur « Installer et activer » sur la page de confirmation.
- **Partir d'un exemple** : remettez le dossier d'exemple à l'Agent, demandez-lui d'y apporter vos modifications puis de le conditionner avec `plugin_pack`. `plugin_pack` recalcule les hachages à partir des fichiers réels et signe avec votre signature locale de créateur. Certains manifestes d'exemple contiennent encore les anciens champs `publisher_key_id` et `signature` ; ils seront écrasés lors du conditionnement et vous n'avez pas à les écrire dans un nouveau plugin.
- **Lire le Skill seul** : `skills/plugin-creator/` est identique à celui intégré à StablEdge. Les chemins `plugin/sdk/…` et `plugin/protocol/…` indiqués dans les fascicules correspondent à `sdk/` et `protocol/` à la racine de ce dépôt ; les documents sous `docs/` se trouvent dans le [dépôt principal StablEdge](https://github.com/StablEdge/StablEdge).
- **Tests** : `plugins/*/tests/` sont écrits avec vitest et jsdom.

Le contenu de ce dépôt provient du code source de StablEdge Me 0.4.6 et est mis à jour avec les nouvelles versions de StablEdge.

## Licence

[Apache-2.0](../LICENSE). Dans le dépôt principal StablEdge, ces fichiers sont sous FSL-1.1-ALv2 ; la copie de ce dépôt est sous Apache-2.0. Les fichiers tiers restent sous leurs propres licences ; la liste figure dans [NOTICE](../NOTICE).

« StablEdge », « StablEdge Me », « 稳定岛 » et les logos StablEdge sont des marques et ne sont pas couverts par la licence Apache-2.0. Vous pouvez indiquer que votre plugin est « pour StablEdge », mais ne le présentez pas comme un plugin officiel.

## Contribution

Les Issues et Pull Requests sont les bienvenues, tout comme les plugins que vous avez créés. Les contributions sont sous licence Apache-2.0.
