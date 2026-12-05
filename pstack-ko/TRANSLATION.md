# pstack 한글판 번역 규칙

`pstack/`의 스킬, 플레이북, 에이전트를 한글로 옮긴 사본이다. 원본은 `../pstack/`에 그대로 있다.

## 옮긴 것

- `skills/*/SKILL.md`의 본문과 frontmatter `description`
- `skills/poteto-mode/playbooks/*.md`
- `skills/poteto-mode/worker.md`
- `agents/*.md`의 본문과 `description`

`references/`, `scripts/`, `docs/`, `automations/`, `statechart`의 하위 문서는 아직 영어다.

## 영어로 둔 것

에이전트가 이름으로 파일을 찾거나 생성기가 문자열을 검사하기 때문에 다음은 바꾸지 않았다.

| 항목 | 이유 |
|---|---|
| frontmatter `name`, 폴더 이름, 슬래시 커맨드 | Claude Code와 Cursor가 이 이름으로 스킬을 찾는다. |
| 원칙 제목 (`**Laziness Protocol.**` 등) | 제목을 kebab case로 바꾼 것이 `principle-*` 폴더 이름이다. |
| 플레이북 제목 (Bug fix, Feature 등) | 제목을 kebab case로 바꾼 것이 `playbooks/*.md` 파일 이름이다. |
| 도구와 필드 이름 (`Task`, `subagent_type`, `run_in_background`, todo list 등) | 생성기의 `TERMS` 검사와 하네스 대응표가 영어 문자열에 맞춰져 있다. |
| 모델 슬러그, 경로, 코드, 명령어 | 그대로 실행되는 값이다. |
| PR 제목 형식, `##` 제목 (`Why`, `What changed` 등) | 산출물 형식이라 원본과 같게 둔다. |
| 사용자가 그대로 입력하는 문구 ("Don't stop" 등) | 사용자가 영어로 칠 수도 있어서 원문을 같이 적었다. |

다른 스킬을 가리키는 "the **name** skill"은 "`/name` 스킬"로 옮겼다. 생성기가 `` `/name` `` 형태도 스킬 참조로 인식한다.

## 문체

지시문은 한다체로 쓴다. 한 문장에 한 가지 지시만 담는다.

## 용어

| 원문 | 번역 |
|---|---|
| operator | 운영자 |
| kickoff | 킥오프 |
| brief | 지시서 |
| subagent | 서브에이전트 |
| delegate | 위임 에이전트 |
| bar | 기준 |
| gate | 게이트 |
| fan-out | 팬아웃 |
| bakeoff | 비교 대결 |
| slop / unslop | 군더더기 / unslop |
| leaf skill | 하위 스킬 원문 |
| verify / verification | 검증 |
| repro | 재현 |
| head / base | head / base |
| land / ship | 머지 / 출시 |
