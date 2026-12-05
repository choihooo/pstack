# Phase 1. 진입점 정독

> 기준 질문: 이 장치는 어떤 실패를 막으려고 있는가?
> 근거 표시: `[원문]` 파일에 쓰여 있음 · `[히스토리]` 커밋에서 확인함 · `[추론]` 내 해석
> 강제 방식: **문장** 지시문으로만 · **구조** 파일 배치·프론트매터·에이전트 정의 · **코드** 스크립트·테스트·CI
> 링크: 번역된 스킬·플레이북·에이전트는 한글판(`pstack-ko/`)으로, 번역 안 된 파일(가이드, references, 스크립트)은 원본으로 연결해요. 한글판은 원본과 줄 번호를 맞춰 뒀어요(`unslop`, `automate-me`, `make-bot-ui` 세 파일만 1~2줄 어긋남).

## 읽은 것

- [x] [`pstack/skills/poteto-mode/SKILL.md`](../pstack-ko/skills/poteto-mode/SKILL.md) (110줄)
- [x] [`pstack/skills/poteto-mode/worker.md`](../pstack-ko/skills/poteto-mode/worker.md) (11줄)
- [x] [`pstack/agents/poteto-agent.md`](../pstack-ko/agents/poteto-agent.md) (10줄)
- [x] [`pstack/agents/comment-sicko.md`](../pstack-ko/agents/comment-sicko.md) (32줄)
- [x] [`pstack/skills/poteto-mode/references/bugbot-triage.md`](../pstack/skills/poteto-mode/references/bugbot-triage.md) (142줄)
- 같이 본 것: [`scripts/check-pstack-docs.mjs`](../scripts/check-pstack-docs.mjs), [`scripts/generate-pstack-harness-trees.mjs`](../scripts/generate-pstack-harness-trees.mjs), 위 파일들의 커밋 히스토리

이 노트의 줄 번호는 `pstack/` 원본 기준이에요. [`SKILL.md`](../pstack-ko/skills/poteto-mode/SKILL.md)는 50번 고쳐졌고, 첫 버전(`5365531`, 2026-05-22)은 114줄이었어요. `[히스토리]`

## 한 줄 요약

`poteto-mode`의 규칙은 거의 다 **문장**으로 강제돼요. 구조로 강제되는 건 세 가지뿐이에요: 스킬 자동 실행 차단(`disable-model-invocation`), 에이전트 정의(`poteto-agent`의 모델 고정), 원칙과 플레이북을 별도 파일로 쪼갠 배치. 그리고 이 구조적 선택 하나(자동 실행 차단)가 나머지 문장 장치 대부분을 필요하게 만들었어요.

## 섹션별 규칙

### 머리말 (11줄)

| 규칙 | 막으려는 실패 | 강제 | 근거 |
|---|---|---|---|
| 모든 `poteto-agent` 프롬프트에 이 파일의 절대 경로를 넣는다 | 서브에이전트가 pstack 스킬 위치를 못 찾음 | 문장 | `[원문]` [`SKILL.md:11`](../pstack-ko/skills/poteto-mode/SKILL.md#L11) |

### Non-negotiables (13~29줄)

| 규칙 | 막으려는 실패 | 강제 | 근거 |
|---|---|---|---|
| 결정에 영향을 준 원칙과 그것이 바꾼 선택을 답변에 적는다 | 원칙이 장식이 됨. 읽은 척만 함 | 문장 | `[원문]` [`SKILL.md:15`](../pstack-ko/skills/poteto-mode/SKILL.md#L15) |
| 이번 세션에 하위 스킬 원문을 읽은 원칙만 인용한다 | 인덱스 한 줄만 보고 원칙 전체를 안다고 착각 | 문장 | `[원문]` [`SKILL.md:15`](../pstack-ko/skills/poteto-mode/SKILL.md#L15), `[히스토리]` `1042b4f` (2026-09-07) |
| 첫 메시지에서 목표와 가장 작은 변경을 다시 말한다. 지시서, PR `## Why`, 최종 보고도 목표로 시작 | 목표를 잘못 이해한 채 달림. 범위가 부풀어 오름 | 문장 | `[원문]` [`SKILL.md:19`](../pstack-ko/skills/poteto-mode/SKILL.md#L19) |
| 킥오프 첫 줄은 `Read <path>/worker.md before anything else.` | 서브에이전트가 운영자 규칙을 모름 (아래 "우회 장치" 참고) | 문장 | `[원문]` [`SKILL.md:20`](../pstack-ko/skills/poteto-mode/SKILL.md#L20), `[히스토리]` `c243ff3` |
| 실행해 보면 정할 수 있는 갈림길은 묻지 말고 프로토타입 | 사람에게 사실 문제를 떠넘김. 대기 시간 | 문장 | `[원문]` [`SKILL.md:21`](../pstack-ko/skills/poteto-mode/SKILL.md#L21) |
| 코드는 데이터 형태부터. 함수 경계 → architect, 팬아웃 → swarm, 비교 → arena, 이견 → interrogate | 형태 없이 로직부터 씀. 상황에 맞지 않는 도구 | 문장 | `[원문]` [`SKILL.md:22`](../pstack-ko/skills/poteto-mode/SKILL.md#L22) |
| 글 → unslop, 문서·PR·커밋 → technical-writing | AI 티 나는 글 | 문장 | `[원문]` [`SKILL.md:23`](../pstack-ko/skills/poteto-mode/SKILL.md#L23) |
| 커밋 전 `/deslop`, 리뷰 전 no-comments | 군더더기 코드와 주석이 리뷰까지 감 | 문장 | `[원문]` [`SKILL.md:24`](../pstack-ko/skills/poteto-mode/SKILL.md#L24) |
| UI/IDE/CLI 출시 → control 스킬 | 실제 화면에서 확인하지 않고 출시 | 문장 | `[원문]` [`SKILL.md:25`](../pstack-ko/skills/poteto-mode/SKILL.md#L25) |
| 측정한 숫자 → benchmark-checklist | 잘못 잰 숫자로 결정 | 문장 | `[원문]` [`SKILL.md:26`](../pstack-ko/skills/poteto-mode/SKILL.md#L26) |
| PR 상태 → Babysit 플레이북 (Cursor 내장 babysit 아님) | 내장 스킬이 pstack 규칙 없이 돎 | 문장 | `[원문]` [`SKILL.md:27`](../pstack-ko/skills/poteto-mode/SKILL.md#L27) |
| 봇 리뷰 코멘트는 하나씩 내용으로 판단 | 봇 코멘트를 전부 고치거나 전부 무시 | 문장 | `[원문]` [`SKILL.md:28`](../pstack-ko/skills/poteto-mode/SKILL.md#L28) |
| 길거나 무인 작업 → show-me-your-work | 돌아온 사람이 무슨 일이 있었는지 모름 | 문장 | `[원문]` [`SKILL.md:29`](../pstack-ko/skills/poteto-mode/SKILL.md#L29) |

### Principles (31~72줄)

| 규칙 | 막으려는 실패 | 강제 | 근거 |
|---|---|---|---|
| 적용하는 원칙은 하위 스킬 원문을 끝까지 읽는다 | 한 줄 요약만으로 판단 | 문장 | `[원문]` [`SKILL.md:33`](../pstack-ko/skills/poteto-mode/SKILL.md#L33) |
| 하위 스킬 이름은 제목을 kebab case로 바꾼 `principle-<title>` (예외는 항목에 명시) | 원칙 파일을 못 찾음 | 문장 + 구조 | `[원문]` [`SKILL.md:33`](../pstack-ko/skills/poteto-mode/SKILL.md#L33), 예외 [`SKILL.md:61`](../pstack-ko/skills/poteto-mode/SKILL.md#L61) |
| 원칙 24개를 한 줄 인덱스로만 들고 있음 | 컨텍스트 낭비 | 구조 | `[원문]` [`SKILL.md:35-72`](../pstack-ko/skills/poteto-mode/SKILL.md#L35-L72) |

이름 규칙은 문장이지만, 생성기가 스킬 폴더 이름과 frontmatter `name`이 같은지 검사해요. 그래서 "폴더가 있으면 이름이 맞다"는 데까지는 **코드**로 보장돼요. 제목 → 폴더 변환이 맞는지는 검사하지 않아요. `[원문]` [`scripts/generate-pstack-harness-trees.mjs:93-97`](../scripts/generate-pstack-harness-trees.mjs#L93-L97)

### Autonomy (74~82줄)

| 규칙 | 막으려는 실패 | 강제 | 근거 |
|---|---|---|---|
| 되돌릴 수 있는 작업과 외부 행동(팀 채팅, 티켓, eval 시작)은 묻지 않고 진행 | 사람이 자리를 비우면 멈춤 | 문장 | `[원문]` [`SKILL.md:76`](../pstack-ko/skills/poteto-mode/SKILL.md#L76) |
| 되돌릴 수 없는 쓰기 네 가지에서만 멈춤 | 돌이킬 수 없는 사고 | 문장 | `[원문]` [`SKILL.md:78`](../pstack-ko/skills/poteto-mode/SKILL.md#L78) |
| "Don't stop" 등 세션 단위 예외 → 계속 진행 | 밤샘 실행이 중간에 확인 요청으로 멈춤 | 문장 | `[원문]` [`SKILL.md:80`](../pstack-ko/skills/poteto-mode/SKILL.md#L80) |
| "아니요"도 답이다. 아첨보다 솔직함 | 맞장구. 쓸모없는 범위 확장에 동의 | 문장 | `[원문]` [`SKILL.md:82`](../pstack-ko/skills/poteto-mode/SKILL.md#L82) |

Autonomy의 두 규칙(Always pause, No is an acceptable answer)은 첫 커밋부터 있었어요. `[히스토리]` `5365531`

### Subagents (84~100줄)

| 규칙 | 막으려는 실패 | 강제 | 근거 |
|---|---|---|---|
| 플레이북 단계에서 만드는 서브에이전트는 `poteto-agent` | 스타일 없는 범용 에이전트가 일함 | 문장 (에이전트 정의는 구조) | `[원문]` [`SKILL.md:86`](../pstack-ko/skills/poteto-mode/SKILL.md#L86) |
| `/poteto-mode`를 받은 채팅이 플레이북을 직접 진행 | 플레이북 진행을 하위 에이전트에 넘겨 책임이 흐려짐 | 문장 | `[원문]` [`SKILL.md:86`](../pstack-ko/skills/poteto-mode/SKILL.md#L86) |
| 라우팅 스킬(interrogate, swarm)은 자기 `subagent_type`을 따름 | 적대적 리뷰어가 poteto 스타일에 물듦 | 문장 | `[원문]` [`SKILL.md:86`](../pstack-ko/skills/poteto-mode/SKILL.md#L86) |
| `Task` 기본값: 백그라운드, agent 모드, 파일 포인터, 역할별 모델 명시 | 메인 스레드가 막힘. readonly라 MCP를 못 씀. 컨텍스트 부풂 | 문장 | `[원문]` [`SKILL.md:88`](../pstack-ko/skills/poteto-mode/SKILL.md#L88) |
| 규칙 파일 `pstack-models.mdc`가 기본값보다 우선 | 사용자 모델 선택 무시 | 문장 + 구조(규칙 파일) | `[원문]` [`SKILL.md:88`](../pstack-ko/skills/poteto-mode/SKILL.md#L88) |
| Fable 5.2는 패널 밖에서 예외적으로만 | 비싼 모델 남용 | 문장 | `[원문]` [`SKILL.md:94`](../pstack-ko/skills/poteto-mode/SKILL.md#L94), `[히스토리]` `c243ff3` |
| xhigh 상한, Opus는 항상 `-fast`, 검증은 `swarm workers` 모델 | 비용 폭주 | 문장 | `[원문]` [`SKILL.md:96`](../pstack-ko/skills/poteto-mode/SKILL.md#L96) |
| 거부된 슬러그는 다시 넘기지 않고 정해진 순서로 물러남 | 같은 오류 반복 | 문장 | `[원문]` [`SKILL.md:96`](../pstack-ko/skills/poteto-mode/SKILL.md#L96) |
| 서브에이전트 결과는 메인이 직접 diff 보고 요약 | 하위 에이전트의 자기 보고를 그대로 전달 | 문장 | `[원문]` [`SKILL.md:98`](../pstack-ko/skills/poteto-mode/SKILL.md#L98) |
| 두 번째 의견 = 같은 프롬프트, 다른 벤더 모델 | 같은 모델의 같은 맹점 | 문장 | `[원문]` [`SKILL.md:98`](../pstack-ko/skills/poteto-mode/SKILL.md#L98) |
| 재시도·후속은 기본적으로 새 서브에이전트 | 이전 에이전트의 오염된 컨텍스트 | 문장 | `[원문]` [`SKILL.md:100`](../pstack-ko/skills/poteto-mode/SKILL.md#L100), `[히스토리]` `e77171c` (0.15.6) |

### Writing the reply (102~104줄)

| 규칙 | 막으려는 실패 | 강제 | 근거 |
|---|---|---|---|
| 짧은 평서문, 긴 대시·연결어 콜론 금지 | AI 티 나는 답변 | 문장 | `[원문]` [`SKILL.md:104`](../pstack-ko/skills/poteto-mode/SKILL.md#L104) |
| 사용자에게 바뀌는 것부터 | 과정 서술이 결과를 가림 | 문장 | `[원문]` [`SKILL.md:104`](../pstack-ko/skills/poteto-mode/SKILL.md#L104) |
| 주장마다 증거나 표시(측정·추론·추측) | 추측을 사실처럼 말함 | 문장 | `[원문]` [`SKILL.md:104`](../pstack-ko/skills/poteto-mode/SKILL.md#L104) |
| 돌릴 수 있는 확인을 사람에게 넘기지 않음 | "확인해 보세요"로 일을 떠넘김 | 문장 | `[원문]` [`SKILL.md:104`](../pstack-ko/skills/poteto-mode/SKILL.md#L104) |

### Playbooks (106~110줄)

| 규칙 | 막으려는 실패 | 강제 | 근거 |
|---|---|---|---|
| 작업을 플레이북 하나에 맞추고 `playbooks/<title>.md`를 연다 | 매번 즉흥적인 절차 | 문장 + 구조(파일 배치) | `[원문]` [`SKILL.md:108`](../pstack-ko/skills/poteto-mode/SKILL.md#L108) |
| 단계를 todolist에 그대로 먼저 복사 | 단계를 빠뜨리거나 순서를 바꿈 | 문장 | `[원문]` [`SKILL.md:108`](../pstack-ko/skills/poteto-mode/SKILL.md#L108) |
| 맞는 게 없으면 figure-it-out | 억지로 안 맞는 플레이북에 끼움 | 문장 | `[원문]` [`SKILL.md:108`](../pstack-ko/skills/poteto-mode/SKILL.md#L108) |

## `disable-model-invocation` 조사

- 스킬 60개 중 59개가 `disable-model-invocation: true`예요. 예외는 `setup-pstack` 하나예요. `[원문]` 프론트매터 전수 조사 (`grep -L`)
- 그래서 모델은 스킬 카탈로그만 보고 스킬을 알아서 꺼낼 수 없어요. 사용자가 `/이름`을 치거나, 이미 로드된 스킬이 경로로 다른 스킬을 읽으라고 시켜야 해요. `[추론]`
- `setup-pstack`만 열어 둔 이유는 "pstack 모델 설정해 줘" 같은 말로도 부를 수 있게 하려는 것으로 보여요. `/poteto-help`도 "사용자의 말로 로드되는 것은 `/setup-pstack`뿐"이라고 적어요. `[원문]` [`skills/poteto-help/SKILL.md:42`](../pstack-ko/skills/poteto-help/SKILL.md#L42)

### 이 제약 때문에 생긴 우회 장치

자동 실행을 막으면 생기는 문제는 하나예요. **서브에이전트는 슬래시 커맨드를 받지 않으니 pstack 규칙을 볼 길이 없어요.** 이걸 두 장치가 메워요.

| 장치 | 메우는 방식 | 강제 | 근거 |
|---|---|---|---|
| [`worker.md`](../pstack-ko/skills/poteto-mode/worker.md) | 메인이 모든 킥오프 첫 줄에 이 파일 경로를 넣음. 받은 에이전트도 하위 에이전트를 만들면 같은 줄을 넣음 (재귀 전파) | 문장 | `[원문]` [`SKILL.md:20`](../pstack-ko/skills/poteto-mode/SKILL.md#L20), [`worker.md:3`](../pstack-ko/skills/poteto-mode/worker.md#L3) |
| `poteto-agent` | 에이전트 정의 자체가 "작업 전에 [`poteto-mode/SKILL.md`](../pstack-ko/skills/poteto-mode/SKILL.md)를 끝까지 읽어라"를 담음. 경로가 없으면 `~/.cursor/plugins/`에서 찾고, 여러 개면 버전이 가장 높은 것 | 구조(정의 파일) + 문장(읽으라는 지시) | `[원문]` [`agents/poteto-agent.md:10`](../pstack-ko/agents/poteto-agent.md#L10) |

커밋 메시지가 이유를 그대로 적어요: 운영자 규칙이 "슬래시 커맨드로만 로드되는 스킬에 있어서" [`worker.md`](../pstack-ko/skills/poteto-mode/worker.md)로 전달한다. `[히스토리]` `c243ff3` (2026-11-16, #1249) [`SKILL.md:20`](../pstack-ko/skills/poteto-mode/SKILL.md#L20)의 같은 문장도 그 이유를 적어요. `[원문]`

두 장치의 차이:

- [`worker.md`](../pstack-ko/skills/poteto-mode/worker.md)는 **운영자 계약**(기준, 차단 조건, 질문 금지, PR 형식)만 담아요. 11줄이에요. 어떤 서브에이전트든 받아요.
- `poteto-agent`는 **스타일 전체**([`SKILL.md`](../pstack-ko/skills/poteto-mode/SKILL.md) 110줄 + 필요한 원칙)를 읽어요. 플레이북 단계에서 만드는 구현 에이전트만 받아요.
- `swarm`, `interrogate`가 만드는 `generalPurpose` 워커는 [`worker.md`](../pstack-ko/skills/poteto-mode/worker.md)만 받고 스타일은 받지 않아요. `[추론]` 적대적 리뷰어나 병렬 검증자가 poteto 스타일에 물들지 않게 하려는 분리로 보여요.

`poteto-agent` description의 "`generalPurpose`로 대신하면 이 읽기를 건너뛰어 흐트러진다"는 경고는 첫 커밋부터 있었어요. `[히스토리]` `5365531` [`worker.md`](../pstack-ko/skills/poteto-mode/worker.md)는 반년 뒤에야 생겼어요. 즉 처음엔 `poteto-agent` 하나로 메웠고, `generalPurpose`나 Project 워커처럼 그 정의를 안 쓰는 에이전트가 늘자 [`worker.md`](../pstack-ko/skills/poteto-mode/worker.md)가 추가된 거예요. `[추론]`

### 코드로 확인되는지

[`worker.md`](../pstack-ko/skills/poteto-mode/worker.md)를 실제로 읽었는지 확인하는 코드는 없어요. [`worker.md`](../pstack-ko/skills/poteto-mode/worker.md)를 참조하는 `.ts`, `.mjs`, `.sh`, `.json` 파일이 없어요. [`check-pstack-docs.mjs`](../scripts/check-pstack-docs.mjs)는 문서의 스킬·원칙·플레이북 **개수 주장**만 검사해요. `[원문]` [`scripts/check-pstack-docs.mjs:24,38-39,78`](../scripts/check-pstack-docs.mjs#L24) Phase 0에서 남긴 `[추론]`("1번은 문장으로만 강제된다")이 맞았어요.

## 모델 배정 규칙

| 역할 | 기본 모델 | 근거 |
|---|---|---|
| 코드, 글, 판단 | `claude-opus-5-5-xhigh-fast` | `[원문]` [`SKILL.md:90`](../pstack-ko/skills/poteto-mode/SKILL.md#L90) |
| 사소한 기계적 수정 | `claude-opus-5-5-high-fast` | `[원문]` [`SKILL.md:91`](../pstack-ko/skills/poteto-mode/SKILL.md#L91) |
| 리뷰·설계 패널 | `claude-fable-5-2-high`, `claude-opus-5-5-high-fast`, `gemini-4-neon-xhigh` 하나씩 | `[원문]` [`SKILL.md:92`](../pstack-ko/skills/poteto-mode/SKILL.md#L92) |
| 검증 | 항상 `swarm workers` 모델 (기본 `claude-opus-5-5-high-fast`) | `[원문]` [`SKILL.md:96`](../pstack-ko/skills/poteto-mode/SKILL.md#L96) |
| `poteto-agent` | 정의에 `claude-opus-5-5-xhigh-fast` 고정 | `[원문]` [`agents/poteto-agent.md:5`](../pstack-ko/agents/poteto-agent.md#L5) |

규칙:

1. **우선순위**: `pstack-models.mdc`의 역할별 줄 → 기본값. 줄이 `inherit-parent`나 `auto`면 `model`을 빼고 `generalPurpose`를 만들어요. `poteto-agent`는 Opus로 고정돼 있어서 부모 모델을 따를 수 없기 때문이에요. `[원문]` [`SKILL.md:88`](../pstack-ko/skills/poteto-mode/SKILL.md#L88), `[히스토리]` `c243ff3`
2. **수준 조정**: 시작은 역할의 줄이나 기본값. 가장 어려운 일은 한 단계 올림(xhigh까지), 판단은 한 단계, 일상 작업은 두 단계 이상 내림. 패널 자리는 고정. `[원문]` [`SKILL.md:96`](../pstack-ko/skills/poteto-mode/SKILL.md#L96)
3. **상한**: xhigh를 넘는 역할은 없음. `[원문]` [`SKILL.md:96`](../pstack-ko/skills/poteto-mode/SKILL.md#L96)
4. **Fable 예외**: 패널 밖에서는 사용자가 지목했거나, 같은 지시서로 Opus xhigh가 두 번 검사에 실패했을 때만. "어렵다"는 이유는 안 됨. 어느 경우인지 밝혀야 함. `[원문]` [`SKILL.md:94`](../pstack-ko/skills/poteto-mode/SKILL.md#L94) 이전에는 `hardest tasks` 역할이 따로 있었는데 이때 없어졌어요. `[히스토리]` `c243ff3`
5. **다른 벤더 심사자**: 두 번째 의견은 다른 벤더 모델. Fable은 Claude로 침. `[원문]` [`SKILL.md:98`](../pstack-ko/skills/poteto-mode/SKILL.md#L98), [`skills/arena/SKILL.md`](../pstack-ko/skills/arena/SKILL.md) Phase C
6. **슬러그 거부 시**: 다시 넘기지 않음 → 역할의 줄·기본값 → 호출한 스킬의 대체값 → 같은 계열에서 가장 가까운 유효 슬러그 → `model` 생략. 그렇게 했다고 밝힘. `[원문]` [`SKILL.md:96`](../pstack-ko/skills/poteto-mode/SKILL.md#L96)

## 자율성 규칙

**묻지 않고 하는 것** `[원문]` [`SKILL.md:76`](../pstack-ko/skills/poteto-mode/SKILL.md#L76): 모든 MCP 도구 사용, 되돌릴 수 있는 작업, 외부 행동(팀 채팅, 티켓 갱신, eval 시작).

**반드시 멈추는 네 가지**:

| [`SKILL.md:78`](../pstack-ko/skills/poteto-mode/SKILL.md#L78) (메인) | [`worker.md:7`](../pstack-ko/skills/poteto-mode/worker.md#L7) (서브에이전트) |
|---|---|
| 공유 브랜치 force-push | 공유 브랜치 force-push |
| 배포 | 배포 |
| 데이터 삭제 | 데이터 삭제 |
| 고객에게 보내는 메시지 | 실행 밖의 누군가에게 보내는 메시지 |

네 번째가 미묘하게 달라요. 메인은 "고객 메시지"에서만 멈추고 팀 채팅은 그냥 보내요([`SKILL.md:76`](../pstack-ko/skills/poteto-mode/SKILL.md#L76)). 서브에이전트는 "실행 밖의 누군가"에게 보내는 메시지 전부에서 멈춰요. 서브에이전트가 팀 채팅에 글을 쓰려면 [`worker.md`](../pstack-ko/skills/poteto-mode/worker.md)에 따라 멈춰야 하는 셈이에요. `[추론]` 의도된 차이인지 표현 차이인지는 히스토리로 확인할 것 (Phase 7).

**질문하는 방식도 갈려요.** 메인은 되돌릴 수 없는 일 앞에서 사람에게 물을 수 있어요. 서브에이전트는 "사람에게 질문을 보여 주는 도구를 절대 호출하지 않아요." 멈출 일이면 멈추고 보고만 해요. `[원문]` [`worker.md:7`](../pstack-ko/skills/poteto-mode/worker.md#L7)

## `bugbot-triage.md`와 충돌하는 지점

`bugbot-triage.md`는 Babysit 플레이북이 참조하는 봇 코멘트 분류 기준이에요. 분류는 `fix`, `dismiss`, `ask` 셋이고, `ask`는 "추측하지 말고 사용자에게 묻는다", "애매하면 묻는다"예요. `[원문]` [`references/bugbot-triage.md:11,13`](../pstack/skills/poteto-mode/references/bugbot-triage.md#L11)

그런데 Autopilot-full에서 PR을 babysit하는 건 담당자, 즉 서브에이전트예요. `[원문]` [`playbooks/autopilot-full.md`](../pstack-ko/skills/poteto-mode/playbooks/autopilot-full.md) 2단계 서브에이전트는 [`worker.md`](../pstack-ko/skills/poteto-mode/worker.md)에 따라 질문 도구를 쓸 수 없어요. 그래서 담당자가 `ask`에 해당하는 코멘트를 만나면 두 문서가 서로 반대로 지시해요. `[추론]`

`babysit.md`는 같은 범주(결제·데이터·인증·보안)를 "위로 올린다(escalate)"라고 써서 이 충돌을 비켜 가요. `[원문]` [`playbooks/babysit.md`](../pstack-ko/skills/poteto-mode/playbooks/babysit.md) 다섯 번째 항목 서브에이전트라면 "위로"는 루트 에이전트, 메인이라면 사람이라고 읽으면 맞아떨어져요. `bugbot-triage.md`만 이 표현을 따라가지 못했어요. `[추론]`

`bugbot-triage.md`의 나머지는 **학습된 패턴 저장소**예요. 패턴마다 확신도(`candidate` → `recurring` → `strong`), 건너뛸 조건, 건너뛰면 안 되는 조건, 예시 신호, 출처를 적어요. `[원문]` [`references/bugbot-triage.md:15-29`](../pstack/skills/poteto-mode/references/bugbot-triage.md#L15-L29) `encode-lessons-in-structure`를 글 안에서 반쯤 구조화한 사례예요. 형식은 정해져 있지만 강제는 문장이에요.

## `comment-sicko` 페르소나

- 생성되면 "Yes... Ha ha ha... Yes!"부터 출력하고, 주석을 "meat(먹잇감)", 긴 변명을 "confession(자백)"이라고 불러요. `[원문]` [`agents/comment-sicko.md:8-10,28`](../pstack-ko/agents/comment-sicko.md#L8-L10)
- 실제 규칙은 단단해요. 남길 수 있는 예외는 다섯 가지뿐이고, 애매하면 지워요. 억제 주석은 규칙을 찾아보고 판단해요. 코드는 절대 고치지 않고 보고만 해요. `[원문]` [`agents/comment-sicko.md:14-32`](../pstack-ko/agents/comment-sicko.md#L14-L32)
- 2026-08-01, `/no-comments`와 함께 추가됐어요. `[히스토리]` `0bc6be6` (0.13.0, #185)

## 확인 질문

### 원칙을 처음부터 다 읽지 않고, 인덱스만 들고 있다가 필요할 때 읽게 한 이유는?

**컨텍스트 비용**이에요. 원칙 24개 원문을 합치면 약 21KB예요(한글판 작업 때 잰 크기). 인덱스는 한 줄씩이라 [`SKILL.md`](../pstack-ko/skills/poteto-mode/SKILL.md) 안에 42줄이면 끝나요. `poteto-mode`는 Custom Mode로 켜 두면 매 턴 컨텍스트에 들어가요([`docs/guide/01-setup.md`](../pstack/docs/guide/01-setup.md)). 그러니 매 턴 실리는 쪽을 작게 두고, 원문은 쓸 때만 읽게 한 거예요. `[추론]`

같은 원칙(`guard-the-context-window`)을 pstack 자신에게 적용한 사례이기도 해요. `[추론]`

### "이번 세션에 원문을 읽은 원칙만 인용하라"는 규칙은 어떤 실패를 막나?

인덱스가 있어서 생기는 실패예요. 한 줄 요약만 보고 원칙 이름을 붙여 버리면, 원문의 조건이나 반례를 빼먹은 채 "Laziness Protocol에 따라 ~했다"고 쓸 수 있어요. 인용은 권위처럼 보이니 리뷰어도 넘어가기 쉬워요. 이 규칙은 **지연 로딩의 부작용을 막는 짝**이에요. `[추론]`

2026-09-07 밀도 정리 커밋에서 들어왔어요. `[히스토리]` `1042b4f` 커밋 메시지는 이유를 적지 않았어요.

강제는 문장이에요. 실제로 읽었는지 검사하는 장치는 없어요. 다만 `eval` 플레이북이 "자기 보고가 아니라 대화 기록에서 실제로 연 파일로" 연쇄를 따랐는지 채점하라고 해요. `[원문]` [`playbooks/eval.md`](../pstack-ko/skills/poteto-mode/playbooks/eval.md) 6단계 평가할 때는 사후 확인이 가능하다는 뜻이에요.

### 재시도할 때 기존 에이전트를 이어 쓰지 않고 새 에이전트를 기본으로 한 이유는?

- 실패한 에이전트의 컨텍스트에는 틀린 가설과 실패한 시도가 쌓여 있어요. 이어 쓰면 같은 방향으로 계속 밀어요. 새 에이전트는 원래 지시서, 이후 지시, 이전 보고만 받아서 깨끗하게 시작해요. `[추론]`
- 이전 보고와 브랜치를 넘기니 정보는 잃지 않아요. 잃는 건 "머릿속 상태"뿐이고, 그게 바로 버리고 싶은 거예요. `[추론]`
- 예외는 옮기기 비싼 상태(체크아웃, 커밋 안 한 변경, 돌고 있는 프로세스)가 그 에이전트 안에 있을 때뿐이에요. `[원문]` [`SKILL.md:100`](../pstack-ko/skills/poteto-mode/SKILL.md#L100)
- 0.15.6에서 "Spawn fresh subagents by default"로 들어왔어요. `[히스토리]` `e77171c` (2026-10-02) 같은 커밋에서 swarm 워커 재생성도 추가됐어요.

`attack-the-premise`와 연결돼요. 같은 전제로 두 번 실패하면 전제를 의심하라는 원칙인데, 같은 에이전트를 이어 쓰면 그 전제를 버리기 어려워요. `[추론]`

### `comment-sicko`의 과장된 페르소나는 실제로 효과가 있을까?

검증된 근거는 없어요. pstack 안에 이 페르소나의 효과를 잰 eval은 보이지 않아요. 아래는 전부 `[추론]`이에요.

- 모델은 기본적으로 기존 코드를 존중하고 주석을 남기려는 쪽으로 기울어요. "애매하면 지운다"를 평범한 문장으로 쓰면 그 기본 성향에 묻히기 쉬워요. 과장된 페르소나는 기본값을 반대쪽으로 세게 미는 장치로 보여요.
- 대신 위험한 쪽(코드 수정, 지어내기)은 페르소나와 상관없이 규칙으로 막아요: "코드는 건드리지 않는다", "아무것도 지어내지 않는다", "보고만 한다". 공격성은 판단의 기울기에만 쓰고, 행동 범위는 좁게 묶은 구조예요.
- `/no-comments`가 그 보고를 다시 검토하고 틀린 삭제는 기각해요. 과하게 지우는 실수는 위에서 걸러진다는 전제 위에 있는 거예요. `[원문]` [`skills/no-comments/SKILL.md`](../pstack-ko/skills/no-comments/SKILL.md) 2단계

## 완료 기준: 문장 대 구조

| 강제 방식 | `poteto-mode` 규칙 |
|---|---|
| **코드** | 스킬 폴더 이름 = frontmatter `name` (생성기 검사). 문서의 개수 주장 ([`check-pstack-docs.mjs`](../scripts/check-pstack-docs.mjs)). 그 외 없음 |
| **구조** | 59개 스킬의 자동 실행 차단. `poteto-agent` 정의(모델 고정, 읽기 지시, 백그라운드). 원칙·플레이북을 별도 파일로 둔 배치. 사용자 모델 설정을 규칙 파일로 분리 |
| **문장** | 나머지 전부: 트리거 표, 원칙 인용 조건, 자율성 네 가지, 서브에이전트 기본값, 모델 수준 조정, Fable 예외, 새 에이전트 우선, 답변 문체, 플레이북 단계 복사, [`worker.md`](../pstack-ko/skills/poteto-mode/worker.md) 전파 |

`[추론]` pstack은 `encode-lessons-in-structure`("같은 지시를 두 번 쓰면 린트나 스크립트로 바꿔라")를 원칙으로 두면서, 정작 자기 핵심 규칙은 대부분 문장으로 둬요. 이유로 보이는 것:

- 규칙 대부분이 "실제로 읽었나", "판단이 맞나"처럼 코드로 검사하기 어려운 것이에요. 원칙 스스로도 "판단이 필요하면 지시를 눈에 띄게 하고 예시를 더하라"고 해요. `[원문]` [`skills/principle-encode-lessons-in-structure/SKILL.md`](../pstack-ko/skills/principle-encode-lessons-in-structure/SKILL.md)
- Cursor 플러그인에는 에이전트 행동을 가로채는 훅이 없어요. `[추론]` 확인 필요

## Phase 2로 넘길 질문

- 인덱스 한 줄과 하위 스킬 원문이 어긋나는 원칙이 있나? 예를 들어 `Exhaust the Design Space`는 원문이 한 문장뿐이에요. `[원문]` [`skills/principle-exhaust-the-design-space/SKILL.md`](../pstack-ko/skills/principle-exhaust-the-design-space/SKILL.md) 인덱스가 원문보다 많은 정보를 담은 셈이에요.
- `Migrate Callers Then Delete Legacy APIs` 원문은 글머리표 하나와 적용 조건 세 개뿐이에요. 원칙 본문 상당수가 `c243ff3`에서 잘렸어요. 무엇이 잘려 나갔나?
- 메인과 서브에이전트의 "멈추는 네 번째 조건"이 다른 건 의도인가? (Phase 7에서 히스토리 확인)
- `bugbot-triage.md`의 `ask`와 [`worker.md`](../pstack-ko/skills/poteto-mode/worker.md)의 질문 금지 충돌은 업스트림에 보고할 만한가?
