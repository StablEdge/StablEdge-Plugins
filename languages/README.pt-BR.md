# Exemplos de plugins do StablEdge

<p align="center">
<a href="../README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.zh-TW.md">繁體中文（台灣）</a> · <a href="README.zh-HK.md">繁體中文（香港）</a> · <a href="README.ja-JP.md">日本語</a> · <a href="README.ko-KR.md">한국어</a> · <a href="README.de-DE.md">Deutsch</a> · <a href="README.fr-FR.md">Français</a> · <a href="README.es-ES.md">Español</a> · <b>Português (Brasil)</b> · <a href="README.ru-RU.md">Русский</a> · <a href="README.ar-EG.md">العربية</a> · <a href="README.bn-BD.md">বাংলা</a> · <a href="README.th-TH.md">ไทย</a> · <a href="README.ms-MY.md">Bahasa Melayu</a>
</p>

[StablEdge](https://github.com/StablEdge/StablEdge): exemplos públicos e modelos iniciais de plugins, além do Skill (plugin-creator) usado no StablEdge para escrever plugins. Você pode adaptar e usar como base para seus próprios plugins. Licença: Apache-2.0.

## O que há aqui

| Pasta | Conteúdo |
|---|---|
| `skills/plugin-creator/` | O Skill de criação de plugins: `SKILL.md` mais 14 fascículos sobre manifesto, janelas, Worker, armazenamento, rede, integração com Agent, empacotamento e solução de problemas |
| `templates/` | Três modelos iniciais: painel da área de trabalho, janela independente e Worker em segundo plano |
| `examples/` | Oito exemplos pequenos, cada um mostrando só uma ou duas capacidades |
| `plugins/` | Três plugins oficiais completos |
| `sdk/` | Tipos de interface (TypeScript) das APIs que páginas de plugins e Worker podem chamar |
| `protocol/` | Esquemas de manifesto e registros de protocolo; novos plugins seguem `protocol/v3/manifest.schema.json` |

**Exemplos**

| Exemplo | O que mostra |
|---|---|
| `workspace-example` | O menor painel de área de trabalho, com um Skill que permite ao Agent ler e editar o painel |
| `idea-board` | Notas de ideias: painel de área de trabalho + Agent Skill |
| `task-board` | Quadro de tarefas: painel de área de trabalho + Agent Skill |
| `worker-ocr` | Plugin com Worker próprio que chama um serviço OCR, com uma alternativa simples embutida no plugin quando o serviço não está disponível |
| `global-ocr-worker` | Serviço Worker global (Python) compartilhado por vários plugins |
| `window-demo` | Janelas de plugin, janelas flutuantes, páginas de primeiro nível, barras de informação e declarações de editor |
| `float-agent-demo` | Chamar o Agent a partir de uma janela flutuante, receber eventos em streaming e ver saldo e consumo |
| `starter-cards-demo` | Cartões de exemplo na página de nova conversa e chips de conversa |

**Plugins completos**

| Plugin | O que é |
|---|---|
| `perf-monitor` | Widget da barra superior que mostra em tempo real o uso local de CPU, memória e GPU |
| `obsidian-notes` | Acervo local de notas Markdown com Worker; o Agent pode ler e escrever notas |
| `desk-pet` | Companheiro de desktop: um personagem em janela flutuante que pisca, cochila e ainda pode perguntar ao Agent por você |

## Como usar

- **Deixe o Agent escrever**: o plugin-creator já vem incluído no StablEdge. Basta dizer na conversa qual plugin você quer. Depois de escrever, o Agent empacota tudo com `plugin_pack` em um arquivo `.seplugin`; dê um clique duplo no pacote de instalação e clique em “Instalar e ativar” na página de confirmação.
- **Parta de um exemplo**: entregue a pasta de exemplo ao Agent, peça para fazer as alterações e empacotar com `plugin_pack`. O `plugin_pack` recalcula os hashes com base nos arquivos reais e assina com sua assinatura local de criador. Alguns manifestos de exemplo ainda têm os campos antigos `publisher_key_id` e `signature`; eles são sobrescritos ao empacotar e você não precisa incluí-los em plugins novos.
- **Leia o Skill separadamente**: `skills/plugin-creator/` é a mesma cópia que vem com o StablEdge. Os caminhos `plugin/sdk/…` e `plugin/protocol/…` nos fascículos correspondem a `sdk/` e `protocol/` na raiz deste repositório; os documentos em `docs/` estão no [repositório principal do StablEdge](https://github.com/StablEdge/StablEdge).
- **Testes**: `plugins/*/tests/` são escritos com vitest e jsdom.

O conteúdo deste repositório vem do código-fonte do StablEdge Me 0.4.6 e é atualizado com as novas versões do StablEdge.

## Licença

[Apache-2.0](../LICENSE). No repositório principal do StablEdge, esses arquivos são licenciados sob FSL-1.1-ALv2; as cópias deste repositório são licenciadas sob Apache-2.0. Arquivos de terceiros mantêm suas próprias licenças; veja a lista em [NOTICE](../NOTICE).

“StablEdge”, “StablEdge Me”, “稳定岛” e os logotipos do StablEdge são marcas registradas e não estão licenciados sob Apache-2.0. Você pode dizer que seu plugin é “para StablEdge”, mas não o apresente como um plugin oficial.

## Contribuição

Issues e Pull Requests são bem-vindos, assim como plugins que você criou. As contribuições são licenciadas sob Apache-2.0.
