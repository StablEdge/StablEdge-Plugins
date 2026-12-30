# Exemplos de plugins do StablEdge

<p align="center">
<a href="../README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.zh-TW.md">繁體中文（台灣）</a> · <a href="README.zh-HK.md">繁體中文（香港）</a> · <a href="README.ja-JP.md">日本語</a> · <a href="README.ko-KR.md">한국어</a> · <a href="README.de-DE.md">Deutsch</a> · <a href="README.fr-FR.md">Français</a> · <a href="README.es-ES.md">Español</a> · <b>Português (Brasil)</b> · <a href="README.ru-RU.md">Русский</a> · <a href="README.ar-EG.md">العربية</a> · <a href="README.bn-BD.md">বাংলা</a> · <a href="README.th-TH.md">ไทย</a> · <a href="README.ms-MY.md">Bahasa Melayu</a>
</p>

Exemplos públicos e modelos iniciais de plugins para o [StablEdge](https://github.com/StablEdge/StablEdge), além da Skill que o StablEdge usa para escrever plugins (plugin-creator). Você pode modificá-los ou usá-los como base para seus próprios plugins. Licença: Apache-2.0.

## O que há aqui

| Pasta | Conteúdo |
|---|---|
| `skills/plugin-creator/` | A Skill de criação de plugins: `SKILL.md` mais 14 arquivos de referência sobre manifesto, janelas, Worker, armazenamento, rede, integração com o Agent, empacotamento e solução de problemas |
| `templates/` | Três modelos iniciais: painel do espaço de trabalho, janela independente, Worker em segundo plano |
| `examples/` | Oito exemplos pequenos, cada um mostrando só um ou dois recursos |
| `plugins/` | Três plugins oficiais completos |
| `sdk/` | Tipos das interfaces que as páginas do plugin e o Worker podem chamar (TypeScript) |
| `protocol/` | Schemas do manifesto e registros do protocolo; plugins novos seguem `protocol/v3/manifest.schema.json` |

**Exemplos**

| Exemplo | O que mostra |
|---|---|
| `workspace-example` | O menor painel de espaço de trabalho, com uma Skill que permite ao Agent ler e editar o painel |
| `idea-board` | Notas de ideias: painel do espaço de trabalho + Skill do Agent |
| `task-board` | Quadro de tarefas: painel do espaço de trabalho + Skill do Agent |
| `worker-ocr` | Plugin com Worker próprio que chama um serviço de OCR e, quando o serviço não está disponível, usa uma alternativa simples embutida no plugin |
| `global-ocr-worker` | Serviço de Worker global (Python), compartilhado por vários plugins |
| `window-demo` | Janelas de plugin, janelas flutuantes, páginas de primeiro nível, barras de informação e declarações de editor |
| `float-agent-demo` | Chamar o Agent a partir de uma janela flutuante, receber eventos em streaming, ver saldo e uso |
| `starter-cards-demo` | Cartões de exemplo na página de nova conversa e chips de conversa |

**Plugins completos**

| Plugin | O que é |
|---|---|
| `perf-monitor` | Widget da barra superior que mostra em tempo real o uso de CPU, memória e GPU do computador |
| `obsidian-notes` | Cofre local de notas em Markdown, com Worker; o Agent pode ler e escrever notas |
| `desk-pet` | Companheiro de área de trabalho em uma janela flutuante: pisca, cochila e pode perguntar ao Agent por você |

## Como usar

- **Deixe o Agent escrever**: o plugin-creator já vem embutido no StablEdge. Basta dizer numa conversa que plugin você quer. Ao terminar, o Agent empacota o plugin em um `.seplugin` com `plugin_pack`; dê um clique duplo no pacote e clique em "Instalar e ativar" na página de confirmação.
- **Parta de um exemplo**: entregue uma pasta de exemplo ao Agent e peça que ele faça as alterações e empacote com `plugin_pack`. O `plugin_pack` recalcula os hashes a partir dos arquivos reais e assina o pacote com sua assinatura de criador local. Alguns manifestos de exemplo ainda trazem os campos antigos `publisher_key_id` e `signature`; eles são sobrescritos no empacotamento, e você não precisa deles em plugins novos.
- **Leia a Skill separadamente**: `skills/plugin-creator/` é a mesma cópia que vem embutida no StablEdge. Os caminhos `plugin/sdk/…` e `plugin/protocol/…` citados nos arquivos de referência correspondem a `sdk/` e `protocol/` na raiz deste repositório; os documentos em `docs/` estão no [repositório principal do StablEdge](https://github.com/StablEdge/StablEdge).
- **Testes**: `plugins/*/tests/` são escritos com vitest e jsdom.

O conteúdo deste repositório vem do código-fonte do StablEdge Me 0.4.6 e é atualizado a cada nova versão do StablEdge.

## Licença

[Apache-2.0](../LICENSE). No repositório principal do StablEdge esses arquivos são licenciados sob FSL-1.1-ALv2; as cópias deste repositório são licenciadas sob Apache-2.0. Arquivos de terceiros seguem suas próprias licenças; a lista está em [NOTICE](../NOTICE).

"StablEdge", "StablEdge Me", "稳定岛" e o logotipo do StablEdge são marcas registradas e não estão cobertos pela licença Apache-2.0. Você pode dizer que seu plugin é "para StablEdge", mas não o apresente como plugin oficial.

## Como contribuir

Issues e Pull Requests são bem-vindos, assim como plugins que você criou. As contribuições enviadas são licenciadas sob Apache-2.0.
