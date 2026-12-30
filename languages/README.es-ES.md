# Ejemplos de plugins de StablEdge

<p align="center">
<a href="../README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.zh-TW.md">繁體中文（台灣）</a> · <a href="README.zh-HK.md">繁體中文（香港）</a> · <a href="README.ja-JP.md">日本語</a> · <a href="README.ko-KR.md">한국어</a> · <a href="README.de-DE.md">Deutsch</a> · <a href="README.fr-FR.md">Français</a> · <b>Español</b> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.ru-RU.md">Русский</a> · <a href="README.ar-EG.md">العربية</a> · <a href="README.bn-BD.md">বাংলা</a> · <a href="README.th-TH.md">ไทย</a> · <a href="README.ms-MY.md">Bahasa Melayu</a>
</p>

[StablEdge](https://github.com/StablEdge/StablEdge): ejemplos públicos y plantillas iniciales de plugins, además del Skill (plugin-creator) que se usa en StablEdge para escribir plugins. Puedes modificarlos y usarlos para tus propios plugins. Licencia: Apache-2.0.

## Qué incluye

| Carpeta | Contenido |
|---|---|
| `skills/plugin-creator/` | El Skill de creación de plugins: `SKILL.md` y 14 fascículos sobre el manifiesto, ventanas, Worker, almacenamiento, red, integración con Agent, empaquetado y solución de problemas |
| `templates/` | Tres plantillas iniciales: panel del espacio de trabajo, ventana independiente y Worker en segundo plano |
| `examples/` | Ocho ejemplos pequeños; cada uno muestra solo una o dos capacidades |
| `plugins/` | Tres plugins oficiales completos |
| `sdk/` | Tipos de interfaz (TypeScript) para las API que pueden llamar las páginas de plugins y los Worker |
| `protocol/` | Esquemas de manifiesto y registros de protocolo; los nuevos plugins siguen `protocol/v3/manifest.schema.json` |

**Ejemplos**

| Ejemplo | Qué demuestra |
|---|---|
| `workspace-example` | El panel de espacio de trabajo más pequeño, con un Skill que permite al Agent leerlo y editarlo |
| `idea-board` | Notas de ideas: panel del espacio de trabajo + Agent Skill |
| `task-board` | Tablero de tareas: panel del espacio de trabajo + Agent Skill |
| `worker-ocr` | Plugin con su propio Worker que llama a un servicio OCR; si el servicio no está disponible, usa una alternativa sencilla integrada en el plugin |
| `global-ocr-worker` | Servicio Worker global (Python) compartido por varios plugins |
| `window-demo` | Ventanas de plugin, ventanas flotantes, páginas de primer nivel, barras de información y declaraciones de editor |
| `float-agent-demo` | Llamar al Agent desde una ventana flotante, recibir eventos en streaming y ver el saldo y el consumo |
| `starter-cards-demo` | Tarjetas de ejemplo en la página de nueva conversación y etiquetas de conversación |

**Plugins completos**

| Plugin | Descripción |
|---|---|
| `perf-monitor` | Widget de la barra superior que muestra en tiempo real el uso local de CPU, memoria y GPU |
| `obsidian-notes` | Almacén local de notas Markdown con Worker; el Agent puede leer y escribir notas |
| `desk-pet` | Compañero de escritorio: un personaje en una ventana flotante que parpadea, cabecea y puede preguntar al Agent por ti |

## Cómo usarlo

- **Deja que el Agent lo escriba**: plugin-creator ya viene integrado en StablEdge. Solo di en la conversación qué plugin quieres. Cuando el Agent termina de escribirlo, lo empaqueta con `plugin_pack` en un archivo `.seplugin`; haz doble clic en el paquete de instalación y pulsa «Instalar y activar» en la página de confirmación.
- **Parte de un ejemplo**: entrega la carpeta de ejemplo al Agent, pídele que haga los cambios y lo empaquete con `plugin_pack`. `plugin_pack` vuelve a calcular los hashes a partir de los archivos reales y firma con tu firma local de creador. Algunos manifiestos de ejemplo aún conservan los campos antiguos `publisher_key_id` y `signature`; se sobrescriben al empaquetar y no hace falta escribirlos en un plugin nuevo.
- **Lee el Skill por separado**: `skills/plugin-creator/` es la misma copia que incluye StablEdge. Las rutas `plugin/sdk/…` y `plugin/protocol/…` que aparecen en los fascículos corresponden a `sdk/` y `protocol/` en la raíz de este repositorio; los documentos de `docs/` están en el [repositorio principal de StablEdge](https://github.com/StablEdge/StablEdge).
- **Pruebas**: `plugins/*/tests/` están escritos con vitest y jsdom.

El contenido de este repositorio procede del código fuente de StablEdge Me 0.4.6 y se actualiza con las nuevas versiones de StablEdge.

## Licencia

[Apache-2.0](../LICENSE). En el repositorio principal de StablEdge, estos archivos se licencian bajo FSL-1.1-ALv2; las copias de este repositorio se licencian bajo Apache-2.0. Los archivos de terceros conservan sus propias licencias; consulta la lista en [NOTICE](../NOTICE).

«StablEdge», «StablEdge Me», «稳定岛» y los logotipos de StablEdge son marcas comerciales y no están cubiertos por la licencia Apache-2.0. Puedes indicar que tu plugin es «para StablEdge», pero no lo presentes como un plugin oficial.

## Contribuir

Las Issues y Pull Requests son bienvenidas, y también los plugins que hayas creado. Las contribuciones se licencian bajo Apache-2.0.
