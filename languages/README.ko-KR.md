# StablEdge 플러그인 예제

<p align="center">
<a href="../README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.zh-TW.md">繁體中文（台灣）</a> · <a href="README.zh-HK.md">繁體中文（香港）</a> · <a href="README.ja-JP.md">日本語</a> · <b>한국어</b> · <a href="README.de-DE.md">Deutsch</a> · <a href="README.fr-FR.md">Français</a> · <a href="README.es-ES.md">Español</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.ru-RU.md">Русский</a> · <a href="README.ar-EG.md">العربية</a> · <a href="README.bn-BD.md">বাংলা</a> · <a href="README.th-TH.md">ไทย</a> · <a href="README.ms-MY.md">Bahasa Melayu</a>
</p>

[StablEdge](https://github.com/StablEdge/StablEdge) 플러그인의 공개 예제와 시작 템플릿, 그리고 StablEdge에서 플러그인을 작성할 때 쓰는 Skill(plugin-creator)이 들어 있습니다. 고쳐서 쓰거나 자신의 플러그인을 만드는 바탕으로 써도 됩니다. 라이선스는 Apache-2.0입니다.

## 구성

| 디렉터리 | 내용 |
|---|---|
| `skills/plugin-creator/` | 플러그인 생성 Skill: `SKILL.md`와 분책 14개. 매니페스트, 창, Worker, 스토리지, 네트워크, Agent 연동, 패키징, 문제 해결을 설명 |
| `templates/` | 시작 템플릿 3개: 작업 공간 패널, 독립 창, 백그라운드 Worker |
| `examples/` | 작은 예제 8개. 각각 한두 가지 기능만 보여 줌 |
| `plugins/` | 완성된 공식 플러그인 3개 |
| `sdk/` | 플러그인 페이지와 Worker가 호출할 수 있는 인터페이스 타입(TypeScript) |
| `protocol/` | 매니페스트 스키마와 프로토콜 레지스트리. 새 플러그인은 `protocol/v3/manifest.schema.json`에 따라 작성 |

**예제**

| 예제 | 보여 주는 내용 |
|---|---|
| `workspace-example` | 가장 작은 작업 공간 패널. Agent가 패널을 읽고 쓰게 하는 Skill 포함 |
| `idea-board` | 아이디어 메모: 작업 공간 패널 + Agent Skill |
| `task-board` | 작업 보드: 작업 공간 패널 + Agent Skill |
| `worker-ocr` | 자체 Worker가 있는 플러그인. OCR 서비스를 호출하고, 서비스가 없으면 플러그인에 내장된 간단한 대체 처리를 사용 |
| `global-ocr-worker` | 여러 플러그인이 함께 쓰는 전역 Worker 서비스(Python) |
| `window-demo` | 플러그인 창, 플로팅 창, 최상위 페이지, 정보 표시줄, 편집기 선언 |
| `float-agent-demo` | 플로팅 창에서 Agent 호출, 스트리밍 이벤트 수신, 잔액과 사용량 확인 |
| `starter-cards-demo` | 새 대화 페이지의 예시 카드와 대화 칩 |

**완성된 플러그인**

| 플러그인 | 설명 |
|---|---|
| `perf-monitor` | 이 컴퓨터의 CPU, 메모리, GPU 사용률을 실시간으로 보여 주는 상단 바 위젯 |
| `obsidian-notes` | 로컬 Markdown 노트 보관소. Worker가 있어 Agent가 노트를 읽고 쓸 수 있음 |
| `desk-pet` | 데스크톱 친구: 플로팅 창 속 캐릭터로, 눈을 깜빡이고 꾸벅꾸벅 졸며, 대신 Agent에게 물어봐 주기도 함 |

## 사용 방법

- **Agent에게 맡기기**: StablEdge에는 plugin-creator가 이미 내장되어 있으니, 대화에서 만들고 싶은 플러그인을 말하면 됩니다. Agent가 작성을 마치면 `plugin_pack`으로 `.seplugin` 파일로 패키징합니다. 패키지를 더블 클릭하고 확인 페이지에서 "설치 및 활성화"를 누르세요.
- **예제를 고쳐 쓰기**: 예제 폴더를 Agent에게 주고, 수정한 뒤 `plugin_pack`으로 패키징하게 하세요. `plugin_pack`은 실제 파일을 기준으로 해시를 다시 채우고, 이 컴퓨터의 크리에이터 서명으로 서명합니다. 일부 예제의 매니페스트에는 예전 `publisher_key_id`와 `signature`가 남아 있는데, 패키징할 때 덮어쓰이므로 새 플러그인을 직접 작성할 때는 이 두 항목을 쓰지 않아도 됩니다.
- **Skill만 따로 읽기**: `skills/plugin-creator/`는 StablEdge에 내장된 것과 같은 내용입니다. 분책에 적힌 `plugin/sdk/…`, `plugin/protocol/…`는 이 저장소 루트의 `sdk/`, `protocol/`에 해당하며, `docs/` 아래 문서는 [StablEdge 메인 저장소](https://github.com/StablEdge/StablEdge)에 있습니다.
- **테스트**: `plugins/*/tests/`는 vitest와 jsdom으로 작성되어 있습니다.

이 저장소의 내용은 StablEdge Me 0.4.6 소스 코드에서 가져온 것으로, StablEdge 새 버전에 맞춰 업데이트됩니다.

## 라이선스

[Apache-2.0](../LICENSE). 이 파일들은 StablEdge 메인 저장소에서는 FSL-1.1-ALv2로 라이선스되며, 이 저장소에 있는 사본은 Apache-2.0으로 라이선스됩니다. 서드파티 파일은 각자의 라이선스를 따르며, 목록은 [NOTICE](../NOTICE)를 참고하세요.

"StablEdge", "StablEdge Me", "稳定岛" 및 StablEdge 로고는 상표이며 Apache-2.0 라이선스 범위에 포함되지 않습니다. 플러그인에 "StablEdge용"이라고 쓸 수는 있지만, 공식 플러그인처럼 소개하지는 마세요.

## 참여하기

Issue와 Pull Request를 환영하며, 직접 만든 플러그인을 공유해 주셔도 좋습니다. 제출된 기여는 Apache-2.0으로 라이선스됩니다.
