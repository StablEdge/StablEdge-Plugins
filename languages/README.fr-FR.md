# Exemples de plugins StablEdge

<p align="center">
<a href="../README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.zh-TW.md">繁體中文（台灣）</a> · <a href="README.zh-HK.md">繁體中文（香港）</a> · <a href="README.ja-JP.md">日本語</a> · <a href="README.ko-KR.md">한국어</a> · <a href="README.de-DE.md">Deutsch</a> · <b>Français</b> · <a href="README.es-ES.md">Español</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.ru-RU.md">Русский</a> · <a href="README.ar-EG.md">العربية</a> · <a href="README.bn-BD.md">বাংলা</a> · <a href="README.th-TH.md">ไทย</a> · <a href="README.ms-MY.md">Bahasa Melayu</a>
</p>

Exemples publics et modèles de départ pour les plugins [StablEdge](https://github.com/StablEdge/StablEdge), ainsi que la Skill utilisée dans StablEdge pour écrire des plugins (plugin-creator). Vous pouvez les modifier ou vous en servir comme base pour vos propres plugins. Licence : Apache-2.0.

## Contenu

| Dossier | Contenu |
|---|---|
| `skills/plugin-creator/` | La Skill de création de plugins : `SKILL.md` et 14 fichiers de référence sur le manifeste, les fenêtres, le Worker, le stockage, le réseau, l'intégration avec l'Agent, le packaging et le dépannage |
| `templates/` | Trois modèles de départ : panneau d'espace de travail, fenêtre autonome, Worker en arrière-plan |
| `examples/` | Huit petits exemples, chacun ne montrant qu'une ou deux fonctionnalités |
| `plugins/` | Trois plugins officiels complets |
| `sdk/` | Types des interfaces que les pages de plugin et le Worker peuvent appeler (TypeScript) |
| `protocol/` | Schémas de manifeste et registres de protocole ; les nouveaux plugins suivent `protocol/v3/manifest.schema.json` |

**Exemples**

| Exemple | Ce qu'il montre |
|---|---|
| `workspace-example` | Le plus petit panneau d'espace de travail, avec une Skill qui permet à l'Agent de lire et modifier le panneau |
| `idea-board` | Notes d'idées : panneau d'espace de travail + Skill pour l'Agent |
| `task-board` | Tableau de tâches : panneau d'espace de travail + Skill pour l'Agent |
| `worker-ocr` | Plugin avec son propre Worker, qui appelle un service OCR et utilise une solution de repli simple intégrée au plugin si le service est absent |
| `global-ocr-worker` | Service Worker global (Python), partagé par plusieurs plugins |
| `window-demo` | Fenêtres de plugin, fenêtres flottantes, pages de premier niveau, barres d'information et déclarations d'éditeur |
| `float-agent-demo` | Appeler l'Agent depuis une fenêtre flottante, recevoir des événements en streaming, consulter le solde et la consommation |
| `starter-cards-demo` | Cartes d'exemple sur la page de nouvelle conversation et puces de conversation |

**Plugins complets**

| Plugin | Description |
|---|---|
| `perf-monitor` | Widget de la barre supérieure qui affiche en direct l'utilisation du CPU, de la mémoire et du GPU de l'ordinateur |
| `obsidian-notes` | Coffre de notes Markdown local, avec Worker ; l'Agent peut lire et écrire les notes |
| `desk-pet` | Compagnon de bureau dans une fenêtre flottante : il cligne des yeux, s'assoupit et peut interroger l'Agent à votre place |

## Utilisation

- **Laisser l'Agent l'écrire** : plugin-creator est déjà intégré à StablEdge. Décrivez simplement dans une conversation le plugin que vous voulez. L'Agent l'empaquette en `.seplugin` avec `plugin_pack` ; double-cliquez sur le paquet et choisissez « Installer et activer » sur la page de confirmation.
- **Partir d'un exemple** : confiez un dossier d'exemple à l'Agent et demandez-lui de faire vos modifications, puis d'empaqueter le résultat avec `plugin_pack`. `plugin_pack` recalcule les hachages à partir des fichiers réels et signe le paquet avec votre signature de créateur locale. Certains manifestes d'exemple contiennent encore d'anciens champs `publisher_key_id` et `signature` ; ils sont écrasés lors de l'empaquetage, et vous n'en avez pas besoin dans un nouveau plugin.
- **Lire la Skill séparément** : `skills/plugin-creator/` est la même version que celle intégrée à StablEdge. Les chemins `plugin/sdk/…` et `plugin/protocol/…` cités dans les fichiers de référence correspondent à `sdk/` et `protocol/` à la racine de ce dépôt ; les documents sous `docs/` se trouvent dans le [dépôt principal de StablEdge](https://github.com/StablEdge/StablEdge).
- **Tests** : `plugins/*/tests/` sont écrits avec vitest et jsdom.

Le contenu de ce dépôt provient du code source de StablEdge Me 0.4.6 et est mis à jour avec les nouvelles versions de StablEdge.

## Licence

[Apache-2.0](../LICENSE). Dans le dépôt principal de StablEdge, ces fichiers sont sous licence FSL-1.1-ALv2 ; les copies de ce dépôt sont sous licence Apache-2.0. Les fichiers tiers restent sous leur propre licence ; la liste figure dans [NOTICE](../NOTICE).

« StablEdge », « StablEdge Me », « 稳定岛 » et le logo StablEdge sont des marques et ne sont pas couverts par la licence Apache-2.0. Vous pouvez indiquer que votre plugin est « pour StablEdge », mais ne le présentez pas comme un plugin officiel.

## Contribuer

Les Issues et les Pull Requests sont les bienvenues, tout comme le partage des plugins que vous avez créés. Les contributions soumises sont placées sous licence Apache-2.0.
