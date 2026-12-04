# pstack이란 무엇인가

![/poteto-mode가 작업 요청을 BUG FIX, FEATURE, INVESTIGATION 관문으로 분기시키는 장면을 그린 일러스트](images/router.jpg)

원문: {{src:README.md}} {{src:.cursor-plugin/plugin.json}} {{src:plugin.json}} {{src:docs/guide/README.md}} {{src:docs/harness/claude-code.md}}

## 한 문단 요약

pstack은 Cursor 에이전트에게 "어떻게 일할지"를 알려 주는 스킬 묶음입니다. 매니페스트의 작성자는 Lauren Tan이고, README는 1인칭으로 자신을 poteto라고 소개합니다. 플러그인 설명문은 이렇게 요약합니다. "if you want to go fast, go deep first." 빠르게 가려면 먼저 깊이 들어가라는 뜻입니다. 코드를 더 많이 쓰게 하는 도구가 아니라, 더 적게 쓰되 더 높은 품질의 코드를 쓰게 돕는 도구라는 것이 README의 요점입니다.

## 왜 만들었는가

README는 저자의 소개로 시작합니다. 저자는 Meta, Netflix, Cursor에서 수백만 줄 규모의 코드를 다뤘고, React 코어 팀에서 React Compiler를 만들고 유지보수합니다. 그런 사람이 이 도구를 만든 동기를 이렇게 적습니다.

- AI가 슬롭(slop, 조잡하게 양산된 코드)을 너무 많이 쓴다는 우려가 커지고 있고, 저자도 동의합니다.
- 슬롭 제작자 스무 명으로 이루어진 팀처럼 배포하고 싶지 않습니다. 품질 없는 처리량은 목표가 아닙니다.
- 그래서 저자가 Cursor에서 매일 코드를 배포하는 데 쓰는 스킬을 그대로 공개했습니다. 코드 줄 수를 최대화하는 것이 목표가 아니고, 오히려 반대입니다.

README가 내세우는 약속은 세 가지입니다.

| 약속 | README의 설명 |
| --- | --- |
| 더 적게, 더 좋게 | 스킬이 에이전트를 실제 엔지니어링 팀처럼 일하게 만듭니다. 목표는 코드량이 아니라 품질입니다 |
| 두려움 없는 병렬성 | 에이전트 하나를 깊이 파고들게 하고 그 결과를 믿을 수 있으면, 자신 있게 병렬화할 수 있습니다. `poteto-mode`로 에이전트 여러 개를 시작하면 각자 엄격한 엔지니어링 원칙(principle)을 적용합니다 |
| 모델을 가리지 않음 | 모든 프런티어 모델에는 강점과 약점이 있습니다. pstack은 어떤 모델과도 쓸 수 있고, 많은 스킬이 모델별 강점을 활용하려고 여러 모델을 섞는 워크플로를 씁니다 |

README는 "포크하고, 개선하고, 자기 것으로 만들라"고 권하고, PR을 환영한다고 적습니다.

## 무엇으로 이루어져 있는가

`pstack/` 디렉터리에는 다음이 있습니다.

| 구성 요소 | 내용 |
| --- | --- |
| `skills/` | 스킬 60개. 일반 스킬 36개와 `principle-*` 스킬 24개 |
| `agents/` | 서브에이전트 정의 2개: `poteto-agent`, `Comment Sicko`(`name: comment-sicko`) |
| `automations/` | 휴면 상태의 자동화 팩 `benny` |
| `docs/guide/` | 열 장으로 된 사용 안내서와 삽화 |
| `docs/harness/` | Claude Code에서 Cursor 이름을 대응하는 어댑터 문서 |
| `.cursor-plugin/plugin.json` | Cursor용 플러그인 매니페스트. `skills`와 `agents` 디렉터리, 로고, 분류, 태그를 가리킴 |
| `plugin.json` | Agent Plugins v1 루트 매니페스트. 스키마와 이름, 버전, 작성자, 라이선스, 키워드만 둠 |
| `README.md`, `LICENSE` | 소개와 MIT 라이선스 |

매니페스트는 둘이 나란히 있습니다. `.cursor-plugin/plugin.json`은 이름 `pstack`, 버전 `{{version}}`, 작성자 Lauren Tan, 라이선스 MIT, 분류 `developer-tools`를 선언하고 `skills`와 `agents` 디렉터리를 가리킵니다. 태그는 `workflow`, `principles`, `review`, `planning`입니다. 루트의 `plugin.json`은 Agent Plugins v1 스키마(`https://agent-plugins.org/schemas/1.0.0/plugin.schema.json`)를 따르고, 같은 이름과 버전과 작성자와 라이선스와 키워드를 두되 `skills`나 `agents`나 로고는 두지 않습니다. 훅이나 규칙(rule) 파일 같은 자동 실행 요소는 플러그인에 들어 있지 않습니다. 모델 설정 규칙은 `/setup-pstack`을 실행할 때 사용자 쪽에 생성됩니다. 자세한 내용은 [설치와 첫 사용](setup.md)에서 다룹니다.

스킬은 하나의 디렉터리이고 그 안의 `SKILL.md`가 본문입니다. 어떤 스킬은 `references/`에 하위 프롬프트와 판단 기준을, `playbooks/`에 절차를, `scripts/`에 실행 도구를 함께 둡니다.

## 사용 방식

README는 Cursor에서 `/add-plugin pstack`으로 설치하고, Claude Code에서는 마켓플레이스를 더한 뒤 `/plugin install pstack@cursor-plugins`로 설치한다고 합니다. Claude Code는 서드파티 마켓플레이스의 자동 업데이트를 끄므로, pstack은 설치한 버전에 머뭅니다. 켜려면 `/plugin`의 **marketplaces** 탭에서 `cursor-plugins`를 고르고 **enable auto-update**를 선택합니다. 한 번만 손으로 올리려면 `claude plugin update pstack@cursor-plugins`입니다. Claude Code는 플러그인 명령과 에이전트 이름 앞에 접두사를 붙이므로 `/poteto-mode`는 `/pstack:poteto-mode`가 됩니다. 나머지 Cursor 이름과 설치 세부는 [설치와 첫 사용](setup.md)에서 다룹니다.

두 단계면 됩니다. README는 이렇게 안내합니다.

1. `/setup-pstack`을 실행하고 추론 예산(reasoning budget)을 고르고 쓸 모델을 정합니다.
2. 엄밀함이 필요한 작업을 할 때마다 `/poteto-mode`를 씁니다.

막혔거나 어느 스킬이 맞는지 모르겠으면 `/poteto-help`를 질문과 함께 칩니다. README와 안내서 차례가 그렇게 안내합니다. 안내서는 이 스킬이 답을 주고 보낼 프롬프트를 건네며, 일은 시작하지 않는다고 합니다. 칠 때만 돕니다. 목표와 문제를 일을 시작하기 전에 다시 듣기를 원하면 `/in-your-own-words`를 칩니다. 보내기 전에 프롬프트를 더 깊게, 더 크게는 아니게 만들고, 네 가지를 들은 뒤 다시 쓴 프롬프트를 받고 과업은 시키지 않으려면 `/sharpen`을 칩니다. 만드는 것의 이름을 대지 못해 에이전트에게 분명하게 요청하지 못하면 `/reframe`을 칩니다. 전문가의 말과 이웃 분야에서 빌린 말을 배우고, 그 말로 다시 쓴 설명을 받습니다. README는 세 스킬 모두 칠 때만 돈다고 합니다.

작업을 치기 전에 `/` 메뉴에서 `/poteto-mode`를 고르면 Cursor가 그 메시지에 스킬을 붙입니다.

나머지 스킬은 상황에 따라 쓰는 것이고, 모드 스킬이 필요할 때 알아서 부릅니다. 기본 설정에서 코드 위임(기능, 리팩터링, 버그 수정, 성능, hillclimb)과 글과 판단은 opus 5.5가 `xhigh` 추론 강도로 맡고, `xhigh`보다 높게 도는 역할은 없습니다. 리뷰 패널 밖에서 fable 5.2는 사용자가 그 이름을 댈 때나, 같은 브리프(에이전트에게 주는 작업 지시)로 opus 5.5를 두 번 돌려 실패한 뒤에만 돕니다. 기본 패널은 fable 5.2 / opus 5.5 / gemini 4 neon입니다. `/setup-pstack`으로 어느 것이든 바꿀 수 있습니다.

`/poteto-mode`는 요청을 읽고 플레이북(playbook, 작업 유형별 절차서) 중 하나를 고르고, 단계가 필요로 하는 다른 스킬을 실행합니다. 호출되면 세 가지를 합니다.

1. 작업을 플레이북과 맞춰 보고, 첫 항목이 그 플레이북의 단계(그대로 복사한 것)인 할 일 목록을 엽니다.
2. 단계가 진행되면서 필요한 스킬로 넘어갑니다.
3. 슬롭을 뺀 응답을 씁니다. 응답은 사용하는 사람과 유지보수하는 사람의 입장에서 씁니다.

README는 `/poteto-mode`를 받은 채팅이 플레이북과 할 일 목록과 모든 서브에이전트 spawn을 소유한다고 합니다. `poteto-agent`는 실행 중 위임용 래퍼이고, 플레이북 자체를 돌리려고 띄우지 않습니다.

여러 턴에 걸쳐 `/poteto-mode`를 유지하려면 `/` 메뉴에서 고른 뒤 Enter가 아니라 Option+Enter(Mac) 또는 Alt+Enter(Windows)를 누릅니다. 그러면 Cursor의 Custom Mode가 됩니다. 모드를 나갈 때까지 매 턴 컨텍스트에 남습니다. Custom Mode는 Agents Window와 CLI에서 쓸 수 있습니다. Enter만 치면 그 메시지 하나에만 붙고 대화가 이어지면 사라집니다. Cursor의 `/loop` 명령과 잘 어울려서, 엄밀함을 잃지 않고 에이전트를 몇 시간씩 일하게 할 수 있다고 README는 말합니다.

스킬을 직접 부르는 예도 있습니다.

```text
/how 실행 취소는 어떻게 동작하나요? 취소할 실행을 하나씩 조회하면서 N+1이 생기지는 않나요?
```

```text
/interrogate 이 PR을 리뷰해 줘.
```

## 설계 아이디어

README와 `poteto-mode`의 `SKILL.md`에서 읽히는 설계 아이디어를 정리합니다. 각각은 이후 장에서 구체적인 스킬로 다시 나옵니다.

**하나의 입구, 여러 플레이북.** 대부분의 작업은 `poteto-mode`로 들어갑니다. 플레이북은 조사, 버그 수정, 성능, 기능, 리팩터링, PR 유지, 배포처럼 작업 유형마다 있습니다. 크거나 여러 곳에 걸치거나 지켜보는 사람 없이 도는 작업, 그리고 어느 플레이북도 맞지 않는 작업은 `figure-it-out`으로 갑니다. `figure-it-out`은 그 작업만의 플레이북을 설계합니다.

**원칙이 결정의 근거가 된다.** `poteto-mode`는 원칙 24개의 색인을 내장하고 있고, 응답에서 결정에 영향을 준 원칙과 그 원칙이 바꾼 구체적 선택을 밝히라고 요구합니다. 원칙 하나하나는 짧은 스킬입니다. 사용자는 원칙 이름으로 에이전트를 조향할 수도 있습니다.

**깊이 파고들고 나서 만든다.** 코드는 데이터 모양을 먼저 이름 붙이고 씁니다. 코드가 함수 경계를 넘으면 구현 전에 `architect`가 서로 다른 모양 두 가지를 그려 보고 하나를 고릅니다. 논쟁적인 설계는 `interrogate`로 가고, 거기서 여러 모델이 diff를 깨뜨려 봅니다. 이해가 필요하면 `how`와 `why`를 먼저 칠 수 있습니다. README는 `poteto-mode`가 단계에 필요할 때 부르는 스킬로 `why`를 꼽고 `how`는 꼽지 않습니다. `how`는 서브시스템 워크스루를 원할 때 직접 부르는 스킬입니다.

**위임하되 결과에 책임진다.** 서브에이전트에게 일을 나누되, 각 서브에이전트의 작업은 부모가 책임지고 diff를 직접 검토합니다. "두 번째 의견은 같은 프롬프트를 다른 벤더의 모델에 준 것"입니다.

**검증(verification)은 실제 산출물로 한다.** "컴파일된다"는 증거가 아닙니다. 끝났다고 말하기 전에 실제 산출물(artifact)을 확인합니다. Bug fix 플레이북은 맞는 표면에서 먼저 직접 재현하고, 고친 뒤에도 같은 표면에서 확인합니다.

**동의가 기본값이 아니다.** `poteto-mode`는 "아니오도 받아들일 수 있는 답"이라고 적습니다. 요청이나 접근에 대해 진짜 판단을 말하고, 필요하면 반대하거나 "이건 넣을 가치가 없다"고 말하라는 뜻입니다. 추천은 판단이지 인정이 아닙니다.

## 왜 계획 스킬이 없는가

README에는 "왜 계획 스킬이 없는가"라는 절이 있습니다. Cursor에는 이미 훌륭한 계획 모드가 있고 pstack과 잘 어울립니다. 저자는 개인적으로 계획을 믿지 않고, 최고의 명세는 코드라고 말합니다. 계획을 세우고 싶다면 `/poteto-mode`가 다루지만 기본값은 아닙니다.

## pstack에 들어 있지 않은 것

`poteto-mode`가 참조하지만 pstack이 함께 싣지 않는 것이 몇 가지 있습니다. README가 밝히는 목록입니다.

- `/deslop`과 `deslop` 스킬은 `cursor-team-kit` 플러그인에 있습니다.
- CLI와 TUI를 다루는 `control-cli`, 브라우저, Electron, 웹을 다루는 `control-ui`도 `cursor-team-kit`에 있습니다.
- `/create-skill`은 Cursor의 내장 기능입니다. Cursor에는 PR을 감시하는 내장 `/autopilot`도 있는데, `poteto-mode` 안에서는 PR 상태 요청이 babysit 플레이북으로 갑니다.

전체 세트를 쓰려면 pstack과 함께 `cursor-team-kit`을 설치하라고 README는 안내합니다. 이 책은 `cursor-team-kit`의 스킬을 장으로 다루지 않고, 언급이 필요한 자리에서만 그 출처를 밝힙니다.

## 스킬 지도

60개 스킬을 이 책은 다음과 같이 나눕니다. 전체 목록과 트리거 문구는 [부록의 빠른 참조표](quickref.md)에 있습니다.

| 부 | 스킬 |
| --- | --- |
| 시작하기 | `setup-pstack`, `poteto-help`, `in-your-own-words`, `sharpen`, `reframe` |
| 진입점 | `poteto-mode` (플레이북 22개 포함) |
| 이해하기 | `how`, `why`, `teach`, `recall`, `ketchup`, `ketchup-video` |
| 설계하기 | `architect`, `arena`, `swarm`, `figure-it-out`, `principle-*` 24개 |
| 고치고 검증하기 | `tdd`, `blast-radius`, `interrogate`, `benchmark-checklist`, `create-verification-skill`, `maintain-verification-skill`, `create-formal-verification-skill`, `maintain-formal-verification-skill`, `statechart` |
| 글과 코드 정리 | `unslop`, `technical-writing`, `no-comments`, `typescript-best-practices` |
| 나만의 방식과 유틸리티 | `automate-me`, `reflect`, `correct`, `no-prose`, `show-me-your-work`, `bro` |
| 자동화 | `make-bot-ui` |

수를 세면 5 + 1 + 6 + 28 + 9 + 4 + 6 + 1 = 60개입니다. 표의 설계하기 행은 일반 스킬 4개와 원칙 24개를 합쳐 28개입니다.
