# StablEdge 플러그인 예시

<p align="center">
<a href="../README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.zh-TW.md">繁體中文（台灣）</a> · <a href="README.zh-HK.md">繁體中文（香港）</a> · <a href="README.ja-JP.md">日本語</a> · <b>한국어</b> · <a href="README.de-DE.md">Deutsch</a> · <a href="README.fr-FR.md">Français</a> · <a href="README.es-ES.md">Español</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.ru-RU.md">Русский</a> · <a href="README.ar-EG.md">العربية</a> · <a href="README.bn-BD.md">বাংলা</a> · <a href="README.th-TH.md">ไทย</a> · <a href="README.ms-MY.md">Bahasa Melayu</a>
</p>

[StablEdge](https://github.com/StablEdge/StablEdge) 플러그인의 공개 예시와 시작용 템플릿, 그리고 StablEdge에서 플러그인을 작성할 때 쓰는 Skill(plugin-creator)을 모아 놓았습니다. 그대로 고쳐서 자신만의 플러그인을 만들어도 됩니다. 라이선스는 Apache-2.0입니다.

## 들어 있는 내용

| 디렉터리 | 내용 |
|---|---|
| `skills/plugin-creator/` | 플러그인 생성 Skill: `SKILL.md`와 분권 14부로 매니페스트, 윈도우, Worker, 저장소, 네트워킹, Agent 연동, 패키징, 문제 해결을 설명 |
| `templates/` | 시작용 템플릿 세 개: 워크스페이스 패널, 독립 윈도우, 백그라운드 Worker |
| `examples/` | 작은 예시 여덟 개. 각각 한두 가지 기능만 시연 |
| `plugins/` | 완성된 공식 플러그인 세 개 |
| `sdk/` | 플러그인 페이지와 Worker가 호출할 수 있는 인터페이스 타입(TypeScript) |
| `protocol/` | 매니페스트 schema와 프로토콜 레지스트리. 새 플러그인은 `protocol/v3/manifest.schema.json`에 따라 작성 |

**예시**

| 예시 | 시연 내용 |
|---|---|
| `workspace-example` | 가장 작은 워크스페이스 패널. Agent가 패널을 읽고 쓰게 해 주는 Skill 포함 |
| `idea-board` | 아이디어 메모: 워크스페이스 패널 + Agent Skill |
| `task-board` | 작업 보드: 워크스페이스 패널 + Agent Skill |
| `worker-ocr` | 플러그인에 포함된 Worker가 OCR 서비스를 호출하며, 서비스를 사용할 수 없을 때는 플러그인 내부의 간단한 대체 기능 사용 |
| `global-ocr-worker` | 여러 플러그인이 함께 쓰는 전역 Worker 서비스(Python) |
| `window-demo` | 플러그인 윈도우, 플로팅 윈도우, 최상위 페이지, 정보 표시줄, 편집기 선언 |
| `float-agent-demo` | 플로팅 윈도우에서 Agent 호출, 스트리밍 이벤트 수신, 잔액과 사용량 확인 |
| `starter-cards-demo` | 새 대화 페이지의 예시 카드와 대화 칩 |

**완성된 플러그인**

| 플러그인 | 설명 |
|---|---|
| `perf-monitor` | 상단 바 위젯으로 로컬 CPU, 메모리, GPU 사용량을 실시간 표시 |
| `obsidian-notes` | 로컬 Markdown 노트 보관함. Worker가 있으며 Agent가 노트를 읽고 쓸 수 있음 |
| `desk-pet` | 데스크톱 친구: 플로팅 윈도우 캐릭터로 눈을 깜빡이고 졸기도 하며, 대신 Agent에게 물어봐 주기도 함 |

## 사용 방법

- **Agent에게 맡겨 작성**: StablEdge에는 plugin-creator가 이미 내장되어 있어 대화에서 어떤 플러그인을 만들고 싶은지 바로 말하면 됩니다. Agent가 작성한 뒤 `plugin_pack`으로 `.seplugin` 파일로 패키징하며, 설치 패키지를 두 번 클릭하고 확인 페이지에서 「설치 및 사용」을 누르면 됩니다.
- **예시를 참고해 수정**: 예시 폴더를 Agent에게 넘기고 수정을 요청한 뒤 `plugin_pack`으로 패키징하게 하세요. `plugin_pack`은 실제 파일에 따라 해시를 다시 채우고 사용자의 로컬 제작자 서명으로 서명합니다. 일부 예시 매니페스트에는 오래된 `publisher_key_id`와 `signature`가 남아 있는데 패키징 시 덮어씌워지므로 새 플러그인을 작성할 때는 이 두 항목을 적지 않아도 됩니다.
- **Skill만 따로 읽기**: `skills/plugin-creator/`는 StablEdge에 내장된 것과 동일합니다. 분권에 적힌 `plugin/sdk/…`, `plugin/protocol/…`은 이 저장소에서 루트의 `sdk/`, `protocol/`에 해당합니다. `docs/` 아래 문서는 [StablEdge 메인 저장소](https://github.com/StablEdge/StablEdge)에 있습니다.
- **테스트**: `plugins/*/tests/`는 vitest와 jsdom으로 작성합니다.

이 저장소의 내용은 StablEdge Me 0.4.6 소스 코드에서 가져왔으며 StablEdge 새 버전에 맞춰 업데이트됩니다.

## 라이선스

[Apache-2.0](../LICENSE). 이 파일들은 StablEdge 메인 저장소에서 FSL-1.1-ALv2로 라이선스되지만, 이 저장소의 사본은 Apache-2.0으로 라이선스됩니다. 제3자 파일은 각자의 라이선스를 따르며 목록은 [NOTICE](../NOTICE)를 참고하세요.

「StablEdge」「StablEdge Me」「稳定岛」 및 StablEdge 로고는 상표이며 Apache-2.0 라이선스 범위에 포함되지 않습니다. 플러그인에 「StablEdge용」이라고 쓸 수는 있지만 공식 플러그인이라고 소개하지 마세요.

## 기여

Issue와 Pull Request를 환영합니다. 직접 만든 플러그인을 공유해도 좋습니다. 제출한 기여는 Apache-2.0으로 라이선스됩니다.
