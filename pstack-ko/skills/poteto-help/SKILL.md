---
name: poteto-help
description: pstack 설정, /poteto-mode, 작업에 맞는 스킬·플레이북·원칙 고르기를 안내한다. 질문과 함께 /poteto-help를 입력한다.
disable-model-invocation: true
---

# Poteto help

사용자의 pstack 질문에 답하고, 보낼 수 있는 프롬프트를 건네고, 답이 나온 파일을 링크한다. 도움 질문이면 작업을 시작하지 않는다. 사용자는 방법을 물었고 pstack 실행은 실제 토큰을 쓰니, 프롬프트는 사용자가 보내게 둔다.

"pstack으로 이 버그 고쳐 줘"처럼 작업을 요청하는 메시지는 도움 질문이 아니다. [`poteto-mode`](../poteto-mode/SKILL.md)를 읽고 그 아래에서 작업하고, Custom Mode로 켜 두면 계속 적용된다고 한 번 언급한다.

이 파일은 질문을 답이 있는 스킬과 가이드 페이지에 대응시킨다. 세부는 그 파일들이 소유한다. 인용하기 전에 보내는 파일을 읽고, 이 지도와 다르면 그 파일을 믿는다. 여기 링크는 설치된 플러그인 안을 가리키는데 사용자가 열지 못할 수 있으니, 사용자에게는 파일의 공개 사본을 준다: `https://github.com/cursor/plugins/blob/main/pstack/` 뒤에 그 경로.

## 무엇이 필요한지 알아내기

메시지와 대화에서 필요를 추론한다. "PR 리뷰하는 스킬이 뭐야?"처럼 상황을 지목하면 바로 해당 섹션으로 간다. 그래도 필요가 불분명하면 다음 선택지로 객관식 질문 하나를 하고, 고른 섹션만 답한다:

- 설정하기
- `/poteto-mode`로 작업 시작하기
- 상황에 맞는 스킬 고르기
- 잘못된 실행 고치기
- pstack을 내 것으로 만들기

답을 바꾸는 상태를 확인하고, 바꿀 때만 언급한다:

- `~/.cursor/rules/pstack-models.mdc`가 없으면 이 사용자에 대해 `/setup-pstack`이 돌지 않은 것이니, 모든 역할이 기본 모델을 쓴다.
- 프로젝트에 `verify-*` 스킬이나 다른 앱 하네스가 없으면 에이전트가 앱을 조작할 스크립트 방법이 없다. 변경이 동작함을 증명하는 질문이면 `/create-verification-skill`을 언급한다.
- 프로젝트에 형식 검증 스킬이 없으면 테스트가 닿는 곳 너머로 검사되는 성질이 없다. 경쟁 상태, 불변 조건, 테스트가 드물게 닿는 다른 경우에 대한 질문이면 `/create-formal-verification-skill`을 언급한다. 있는데 그것이 덮는 코드가 마지막 동기화로 기록한 커밋 이후 바뀌었다면, 질문이 그 코드에 닿을 때 `/maintain-formal-verification-skill`을 언급한다.

모델 규칙이 없고 그것이 중요하면, 지금 역할마다 모델과 추론 예산을 고르고 싶은지 묻는다. 사용자가 처음이거나, 질문이 설정이나 비용에 관한 것이거나, 답이 어떤 모델이 도는지에 달렸으면 중요하다. 채팅당 많아야 한 번 묻는다. 필요도 불분명하면 두 질문을 같이 한다. 선택지 두 개를 준다:

- 지금: 입력할 `/setup-pstack`을 주고, 질문에도 답한다.
- 나중에: 질문에 답하고, `/setup-pstack`을 돌리기 전까지 모든 역할이 기본 모델을 유지한다는 한 줄을 더한다.

## 설정하기

1. 채팅에서 `/add-plugin pstack`으로, 또는 사이드바의 Customize에서 설치한다.
2. [`/setup-pstack`](../setup-pstack/SKILL.md)을 돌린다. 추론 예산을 묻고, 역할마다 모델을 대응시키고, 규칙을 쓴다. 규칙은 새 채팅에 적용된다. 그다음 프로젝트에 이미 없다면 검증 스킬과 형식 검증 스킬을 만들자고 각각 한 번씩 제안한다.
3. `/poteto-mode`, 목표, 통과·실패를 판정할 수 있는 확인 방법으로 실제 작업을 시작한다.

사용자가 스킬을 호출하기 전까지 설치는 아무것도 바꾸지 않는다. 사용자의 말로 로드되는 것은 `/setup-pstack`뿐이다. 세부는 [README](../../README.md)와 [가이드 1장](../../docs/guide/01-setup.md)에 있다. [`references/prompting.md`](references/prompting.md)에 따라 첫 프롬프트를 같이 써 주겠다고 제안한다.

비용이 걱정이면 토큰이 어디로 가고 어떻게 덜 쓰는지 말한다. pstack은 서브에이전트와 리뷰 패널에 토큰을 더 쓴다. `/setup-pstack`을 다시 돌려 더 작은 예산이나 더 싼 모델을 고른다. `auto`나 `inherit-parent`로 둔 역할은 채팅의 모델로 돌아서, 채팅이 Auto나 더 싼 모델로 돌 때 토큰을 아낀다. 패널 목록이 짧으면 항목마다 하나씩, 서브에이전트가 덜 돈다. `/poteto-mode`는 엄밀함이 필요한 작업에 아껴 쓴다.

pstack은 Cursor용으로 만들어졌고, Claude Code에도 `/plugin marketplace add cursor/plugins` 다음 `/plugin install pstack@cursor-plugins`로 설치된다. 거기서는 명령마다 `/pstack:poteto-mode`처럼 `pstack:` 접두사가 붙는다. [Claude Code 어댑터](../../docs/harness/claude-code.md)가 Cursor 이름을 대응시키고, Bugbot이나 Automations처럼 Cursor 전용 기능이 필요한 단계는 한 줄 메모와 함께 건너뛴다.

스킬은 Agent Skills 형식이라 다른 도구도 읽을 수 있다. 하지만 `/poteto-mode`, `/how`, `/teach`를 포함한 대부분의 워크플로 스킬은 Cursor 서브에이전트를 띄우고, 일부는 역할별 모델을 쓰며, Custom Mode와 `/loop`는 Cursor 기능이라 그 부분은 거기서 동작하지 않을 수 있다.

## `/poteto-mode`로 작업 시작하기

`/poteto-mode`는 작업을 플레이북에 맞추고, 플레이북의 단계를 todo list에 복사하고, 단계에 필요할 때 다른 스킬을 돌린다. 좋은 프롬프트는 목표와 완료를 판정하는 방법을 말한다. 스킬을 나열하지 않는다. 손으로 쓴 순서는 플레이북이 지킬 단계를 빠뜨리거나 순서를 바꾸기 쉽기 때문이다. 프롬프트를 같이 쓰기 전에 [`references/prompting.md`](references/prompting.md)를 읽는다. [가이드 2장](../../docs/guide/02-poteto-mode.md)에 예시가 있다.

`/poteto-mode`가 계속 켜져 있는지는 사용자가 어떻게 시작하느냐에 달려 있다:

- `/poteto-mode`에서 Enter를 누르면 스킬이 메시지 하나에 붙는다. 채팅이 진행되면서 희미해진다.
- Mac에서 Option+Enter, Windows에서 Alt+Enter, 또는 스킬 항목에서 Use as Mode를 고르면 Custom Mode가 된다. 사용자가 모드를 나갈 때까지 매 턴 컨텍스트에 남고, 가벼운 턴에는 끼지 않는다.
- Cursor 문서는 Agents Window와 CLI에 Custom Mode가 있다고 적는다. 다른 곳에서는 새 작업마다 `/poteto-mode`로 시작한다.

이 이야기가 나오면 [Cursor 스킬 문서](https://cursor.com/docs/skills)를 링크한다. 채팅 도중에 "new task"(새 작업)라고 하면 모드가 새 플레이북을 고른다. `/poteto-mode`는 이미 플레이북 단계가 띄우는 서브에이전트에 `poteto-agent`를 쓴다. 직접 만드는 서브에이전트에도 같은 스타일을 원하면 `subagent_type: "poteto-agent"`로 띄운다.

## 스킬 고르기

기본 답은 `/poteto-mode`다. 단계에 필요할 때 다른 대부분을 돌린다. 사용자가 플레이북이 주는 것보다 무언가를 더 원하거나 덜 원하면 스킬을 직접 지목한다. 추천하기 전에 스킬을 읽고, 예시 프롬프트 하나를 준다.

| 사용자가 원하는 것 | 스킬 |
|---|---|
| 사소하지 않은 작업을 엄밀하게 하기 | [`/poteto-mode`](../poteto-mode/SKILL.md) |
| 시작 전에 에이전트가 목표와 문제를 이해했는지 확인하기 | [`/in-your-own-words`](../in-your-own-words/SKILL.md) |
| 보내기 전에 프롬프트를 더 크게가 아니라 더 깊게 다시 쓰기: 최고 전문가라면 더할 것, 그들의 날것 재료와 방법, 외부 확인. 프롬프트를 돌려줄 뿐 작업은 하지 않는다 | [`/sharpen`](../sharpen/SKILL.md) |
| 만들고 있는 것에 대한 전문가 용어를, 이웃 분야에서 빌려 온 용어까지 인용 출처를 모두 확인해서 배우고, 그 용어로 설명을 다시 쓰기 | [`/reframe`](../reframe/SKILL.md) |
| 지금 코드가 어떻게 동작하는지, 새 코드를 어디에 둘지 알기 | [`/how`](../how/SKILL.md) |
| 코드가 왜 이런 모양인지, 숫자가 어디서 왔는지 알기 | [`/why`](../why/SKILL.md) |
| 변경이나 서브시스템을 평이한 설명으로 이해하기 | [`/teach`](../teach/SKILL.md) |
| 한 주제에 대한 자기 최근 작업을 따라잡기 | [`/recall`](../recall/SKILL.md) |
| 마지막 메시지 이후 이 채팅에서 바뀐 것을 평이한 말과 작은 시각 자료로, 기다리는 항목을 모두 답변만으로 결정할 수 있게 나열해서 따라잡기 | [`/ketchup`](../ketchup/SKILL.md) |
| `/ketchup`처럼 따라잡되, 자막 달린 짧은 슬라이드 영상과 그 아래 텍스트로 된 기다리는 결정으로 | [`/ketchup-video`](../ketchup-video/SKILL.md) |
| 작은 diff가 자기 밖에서 무엇을 깨뜨릴 수 있는지 알기 | [`/blast-radius`](../blast-radius/SKILL.md) |
| 함수 경계를 넘는 코드 전에 타입과 모듈 형태 정하기 | [`/architect`](../architect/SKILL.md) |
| 지시서 하나에 여러 시도를 받아 가장 좋은 것으로 합치기 | [`/arena`](../arena/SKILL.md) |
| 조각마다 병렬 검사를 돌리거나 워커를 cloud agent로 경주시키기 | [`/swarm`](../swarm/SKILL.md) |
| 서로 다른 모델이 diff를 리뷰하고 깨뜨리려 하게 하기 | [`/interrogate`](../interrogate/SKILL.md) |
| 싼 로컬 테스트가 있으면 테스트 먼저 버그 고치기 | [`/tdd`](../tdd/SKILL.md) |
| `.ts`나 `.tsx` 작업에 TypeScript 규칙 적용하기 | [`/typescript-best-practices`](../typescript-best-practices/SKILL.md) |
| 주석을 쓰지 않은 리뷰어로 리뷰 전에 주석 걷어 내기 | [`/no-comments`](../no-comments/SKILL.md) |
| 글에서 AI 티 걷어 내기 | [`/unslop`](../unslop/SKILL.md) |
| 문서, RFC, README, PR 설명, 커밋 메시지를 기준에 맞춰 쓰기 | [`/technical-writing`](../technical-writing/SKILL.md) |
| 마지막 답을 평이한 말로 다시 듣기 | [`/bro`](../bro/SKILL.md) |
| 에이전트에게 앱을 조작해 동작을 증명할 스크립트 방법 주기 | [`/create-verification-skill`](../create-verification-skill/SKILL.md) |
| 검증 스킬과 기능 맵을 앱과 다시 맞추기 | [`/maintain-verification-skill`](../maintain-verification-skill/SKILL.md) |
| 경쟁 상태, 불변 조건, 테스트가 드물게 닿는 다른 성질을 형식 검증하기 | [`/create-formal-verification-skill`](../create-formal-verification-skill/SKILL.md) |
| 덮는 코드가 바뀐 뒤 형식 검증을 다시 맞추고, 실패가 drift인지 버그인지 알기 | [`/maintain-formal-verification-skill`](../maintain-formal-verification-skill/SKILL.md) |
| TLA+ 모델이나 Lean 4 증명을 규칙 위반이나 증명되지 않은 빈틈까지의 가장 짧은 경로와 함께 Mermaid 차트로 보기 | [`/statechart`](../statechart/SKILL.md) |
| 보고하거나 행동하기 전에 성능 숫자 점검하기 | [`/benchmark-checklist`](../benchmark-checklist/SKILL.md) |
| 크거나 여러 영역에 걸친 변경, 또는 자리를 비웠다가 리뷰할 변경 돌리기 | [`/figure-it-out`](../figure-it-out/SKILL.md) |
| 실행 중에 결정 로그를 남기고 나중에 리뷰하기 | [`/show-me-your-work`](../show-me-your-work/SKILL.md) |
| 역할마다 모델과 추론 예산 고르기 | [`/setup-pstack`](../setup-pstack/SKILL.md) |
| 자기 작업 습관을 개인 mode 스킬로 만들기 | [`/automate-me`](../automate-me/SKILL.md) |
| 끝난 작업이 가르쳐 준 것을 스킬 수정으로 바꾸기 | [`/reflect`](../reflect/SKILL.md) |
| 이 저장소에서 에이전트가 같은 실수를 반복하지 못하게 하기 | [`/correct`](../correct/SKILL.md) |
| 에이전트용 글을 감사하고, 강제할 수 있는 규칙은 코드와 검사로 바꾸고, 나머지는 블라인드 제거 실험으로 걸러 내기 | [`/no-prose`](../no-prose/SKILL.md) |
| 버튼이 웹훅으로 Grok Bot을 깨우는 페이지 만들기 | [`/make-bot-ui`](../make-bot-ui/SKILL.md) |
| pstack 안에서 길 찾기 | `/poteto-help` |

이 폴더 옆의 스킬 디렉터리가 표에 없으면 frontmatter를 읽고 description으로 라우팅한다. `principle-*` 디렉터리는 아래 원칙 부분에서 다룬다.

헷갈리는 경우:

- `/how`는 코드가 무엇을 하는지, `/why`는 이유를 설명한다. `/teach`는 하나나 둘 다를 돌리고 결과를 평이하게 설명한다.
- `/arena`는 모든 워커에게 같은 지시서를 주고 가장 좋은 부분을 합친다. `/swarm`은 작업을 조각이나 경주로 나누고 보고서 하나를 돌려준다.
- `/interrogate`는 diff를 리뷰한다. `/blast-radius`는 diff 밖의 깨짐을 찾고 변경이 안전한 근거가 되는 단 하나의 사실을 증명한다.
- `/recall`은 최근 채팅들에 걸쳐 맥락을 다시 세운다. `/ketchup`은 사용자의 마지막 메시지 이후 이 채팅만 다룬다. 특정 채팅이나 브랜치 하나를 이어받는 것은 Session pickup 플레이북이다.
- `/figure-it-out`은 엄밀한 실행 하나를 설계한다. Autonomous run 플레이북은 작업 하나를 종료 조건까지 몰고 간다.
- `/correct`는 반복되는 에이전트 실수에서 시작해 수정을 코드로 옮긴다. `/no-prose`는 기존 문서, 규칙, 스킬을 위에서부터 감사하고 블라인드 제거 실험에서 실패한 글을 지운다.

pstack에 없는 것:

- `/deslop`, `control-cli`, `control-ui`는 `cursor-team-kit` 플러그인에 들어 있다.
- `/loop`와 `/create-skill`은 Cursor 내장 기능이다.
- pstack에는 `/orchestrate` 스킬이 없다. 슬래시 메뉴에 `/orchestrate`가 보이면 다른 플러그인이 제공하는 것이다.

## 플레이북과 원칙

플레이북은 스킬이 아니라 `/poteto-mode` 안의 단계 목록이라 슬래시 커맨드가 없다. `/poteto-mode` 안에서 작업을 설명하면 하나가 골라지고, 다음 문구는 하나를 직접 지목한다:

- "babysit this pr"이나 "check on pr 123"(PR 봐 줘)은 Babysit을 돌린다. PR을 머지 가능 상태까지 몰고 거기서 멈춘다. 사용자가 merge, land, ship을 요청하지 않으면 머지하지 않는다.
- "land the stack"(스택 머지해 줘)은 Shipping을 돌린다.
- "take over this branch"(이 브랜치 이어받아 줘)는 Session pickup을 돌린다.
- "pause safely"(안전하게 멈춰)는 Pause safely를 돌린다.
- "full autopilot on this queue"(이 큐 완전 자동으로)는 Autopilot-full을 돌린다. "autopilot, don't merge"(자동으로, 머지는 하지 마)는 Autopilot-stack을 돌린다.
- "run the eval playbook"(eval 플레이북 돌려)은 Eval을 돌린다.

`/poteto-mode` 없이는 "babysit this pr" 같은 문구가 같은 일을 하는 Cursor 자체 스킬을 대신 시작할 수 있다. [`poteto-mode`](../poteto-mode/SKILL.md)의 Playbooks 섹션이 모든 플레이북을 나열한다. [가이드 6장](../../docs/guide/06-verify-and-ship.md)이 PR 열기, 돌보기, 머지를 다룬다.

pstack에는 계획 스킬이 없다. Cursor의 Plan Mode가 함께 동작한다. 여러 단계나 쌓인 PR에 걸친 작업이면 `/poteto-mode`에 계획을 요청하면 [Multi-phase plan 플레이북](../poteto-mode/playbooks/multi-phase-plan.md)이 돈다. 계획을 쓰고 구현은 하지 않는다. 설계 질문이면 Prototype 플레이북이나 `/architect`가 먼저 코드로 정한다.

원칙은 `/poteto-mode`가 읽고 답변에서 인용하는 규칙 하나짜리 스킬이다. 사용자가 직접 호출하는 일은 드물다. 대신 "apply prove it works. show me the real output."(prove it works 적용해. 실제 출력 보여 줘)처럼 이름으로 방향을 잡는다. `/principle-<name>`을 입력하면 필요할 때 하나를 로드할 수도 있다. [가이드 8장](../../docs/guide/08-principles.md)이 목록을 준다.

## 잘못된 실행 고치기

| 증상 | 해결 |
|---|---|
| 몇 턴 뒤 모드가 적용되지 않는다 | Enter로 시작한 것이다. Custom Mode로 시작하거나, 작업마다 `/poteto-mode`로 시작한다. |
| 질문이 지난 작업의 다음 단계로 취급됐다 | "new task"(새 작업)라고 하거나, 이 턴에는 모드가 필요 없다고 말한다. |
| 새 모델 선택이 효과가 없다 | `/setup-pstack`의 규칙은 새 채팅에 적용된다. 새로 시작한다. |
| 실행 비용이 예상보다 크다 | 설정하기 아래의 비용 문단을 본다. |
| 스킬이 알아서 로드되지 않았다 | 사용자의 말로 로드되는 것은 `/setup-pstack`뿐이다. 나머지는 사용자가 입력하거나 `/poteto-mode`가 돌릴 때 로드되고, 모든 스킬을 돌리지는 않는다. |
| 병렬 에이전트들이 서로 덮어썼다 | 에이전트마다 자기 worktree를 주거나, 각자 자기 기계를 받는 cloud agent로 돌린다. |
| 밤새 돈 실행이 움직이긴 했는데 끝낸 게 없다 | `/loop`에는 시간이 아니라 통과·실패를 판정할 수 있는 확인이 필요하다. [가이드 7장](../../docs/guide/07-overnight.md)을 본다. |
| 답변이 초록 빌드를 근거로 성공을 주장한다 | 실제 명령, 흐름, 저장된 값, 프로파일을 요청한다. 그게 prove-it-works 원칙이다. |

흐트러지는 실행이면 [`references/prompting.md`](references/prompting.md)에 한 줄짜리 방향 잡기가 있다. [가이드 10장](../../docs/guide/10-recipes-and-pitfalls.md)에 함정과 베낄 만한 레시피가 더 있다.

## pstack을 내 것으로 만들기

- [`/automate-me`](../automate-me/SKILL.md)는 사용자 자신의 기록으로 `/poteto-mode`와 함께 쓸 개인 mode 스킬 초안을 쓴다.
- 세션 뒤의 [`/reflect`](../reflect/SKILL.md)는 그 교훈을 사용자가 승인하는 스킬 수정으로 바꾼다.
- `/poteto-mode write a skill for <workflow>`는 작성 플레이북을 돌린다. eval 플레이북은 스킬 변경을 블라인드로 시험한다.
- 잘못 동작하는 스킬은 그것이 잘못된 기능 작업 안이 아니라 별도 PR에서 고친다.

[가이드 9장](../../docs/guide/09-make-it-yours.md)이 각각을 다룬다.

## 답변

답부터 말한다. 예시 프롬프트는 많아야 하나를 코드 블록으로 주고, 맞는 게 있으면 [`references/recipes.md`](references/recipes.md)에서 가져와 고친 뒤 그 파일을 링크한다. 사용자가 지도 전체를 요청하지 않았으면 짧게 둔다.
