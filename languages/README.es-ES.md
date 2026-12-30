# Ejemplos de plugins de StablEdge

<p align="center">
<a href="../README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.zh-TW.md">繁體中文（台灣）</a> · <a href="README.zh-HK.md">繁體中文（香港）</a> · <a href="README.ja-JP.md">日本語</a> · <a href="README.ko-KR.md">한국어</a> · <a href="README.de-DE.md">Deutsch</a> · <a href="README.fr-FR.md">Français</a> · <b>Español</b> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.ru-RU.md">Русский</a> · <a href="README.ar-EG.md">العربية</a> · <a href="README.bn-BD.md">বাংলা</a> · <a href="README.th-TH.md">ไทย</a> · <a href="README.ms-MY.md">Bahasa Melayu</a>
</p>

Ejemplos públicos y plantillas de inicio para plugins de [StablEdge](https://github.com/StablEdge/StablEdge), además de la Skill que se usa en StablEdge para escribir plugins (plugin-creator). Puedes modificarlos o usarlos como base para tus propios plugins. Licencia: Apache-2.0.

## Contenido

| Carpeta | Contenido |
|---|---|
| `skills/plugin-creator/` | La Skill para crear plugins: `SKILL.md` y 14 documentos de referencia sobre el manifiesto, las ventanas, el Worker, el almacenamiento, la red, la integración con el Agent, el empaquetado y la solución de problemas |
| `templates/` | Tres plantillas de inicio: panel del espacio de trabajo, ventana independiente, Worker en segundo plano |
| `examples/` | Ocho ejemplos pequeños; cada uno muestra solo una o dos capacidades |
| `plugins/` | Tres plugins oficiales completos |
| `sdk/` | Tipos de las interfaces que pueden llamar las páginas de plugin y el Worker (TypeScript) |
| `protocol/` | Esquemas del manifiesto y registros del protocolo; los plugins nuevos siguen `protocol/v3/manifest.schema.json` |

**Ejemplos**

| Ejemplo | Qué muestra |
|---|---|
| `workspace-example` | El panel del espacio de trabajo más pequeño, con una Skill que permite al Agent leer y modificar el panel |
| `idea-board` | Notas de ideas: panel del espacio de trabajo + Skill del Agent |
| `task-board` | Tablero de tareas: panel del espacio de trabajo + Skill del Agent |
| `worker-ocr` | Plugin con su propio Worker que llama a un servicio de OCR y, si el servicio no está disponible, usa una alternativa sencilla incluida en el plugin |
| `global-ocr-worker` | Servicio de Worker global (Python) compartido por varios plugins |
| `window-demo` | Ventanas de plugin, ventanas flotantes, páginas de primer nivel, barras de información y declaraciones de editor |
| `float-agent-demo` | Llamar al Agent desde una ventana flotante, recibir eventos en streaming y consultar el saldo y el uso |
| `starter-cards-demo` | Tarjetas de ejemplo en la página de nueva conversación y chips de conversación |

**Plugins completos**

| Plugin | Qué es |
|---|---|
| `perf-monitor` | Widget de la barra superior que muestra en tiempo real el uso de CPU, memoria y GPU del equipo |
| `obsidian-notes` | Biblioteca local de notas en Markdown, con Worker; el Agent puede leer y escribir notas |
| `desk-pet` | Compañero de escritorio en una ventana flotante: parpadea, se queda dormido y puede preguntar al Agent por ti |

## Cómo usarlo

- **Deja que el Agent lo escriba**: StablEdge ya incluye plugin-creator; solo tienes que decir en una conversación qué plugin quieres. Cuando termina, el Agent lo empaqueta en un archivo `.seplugin` con `plugin_pack`; haz doble clic en el paquete y pulsa "Instalar y activar" en la página de confirmación.
- **Parte de un ejemplo**: pasa una carpeta de ejemplo al Agent y pídele que haga los cambios y la empaquete con `plugin_pack`. `plugin_pack` vuelve a calcular los hashes a partir de los archivos reales y firma el paquete con tu firma de creador local. Algunos manifiestos de ejemplo aún contienen los campos antiguos `publisher_key_id` y `signature`; se sobrescriben al empaquetar, y no hace falta incluirlos en plugins nuevos.
- **Lee la Skill por separado**: `skills/plugin-creator/` es la misma copia que incluye StablEdge. Las rutas `plugin/sdk/…` y `plugin/protocol/…` que aparecen en los documentos de referencia corresponden a `sdk/` y `protocol/` en la raíz de este repositorio; los documentos de `docs/` están en el [repositorio principal de StablEdge](https://github.com/StablEdge/StablEdge).
- **Pruebas**: `plugins/*/tests/` están escritas con vitest y jsdom.

El contenido de este repositorio procede del código fuente de StablEdge Me 0.4.6 y se actualiza con las nuevas versiones de StablEdge.

## Licencia

[Apache-2.0](../LICENSE). En el repositorio principal de StablEdge estos archivos tienen licencia FSL-1.1-ALv2; las copias de este repositorio tienen licencia Apache-2.0. Los archivos de terceros mantienen sus propias licencias; la lista está en [NOTICE](../NOTICE).

"StablEdge", "StablEdge Me", "稳定岛" y el logotipo de StablEdge son marcas registradas y no están cubiertos por la licencia Apache-2.0. Puedes indicar que tu plugin es "para StablEdge", pero no lo presentes como un plugin oficial.

## Contribuir

Las Issues y las Pull Requests son bienvenidas, y también que compartas los plugins que hayas creado. Las contribuciones enviadas se publican bajo licencia Apache-2.0.
