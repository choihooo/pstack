# Phase 0. 전체 그림

> 기준 질문: 이 장치는 어떤 실패를 막으려고 있는가?
> 근거 표시: `[원문]` 파일에 쓰여 있음 · `[추론]` 내 해석
> 링크: 번역된 스킬·플레이북·에이전트는 한글판(`pstack-ko/`)으로, 번역 안 된 파일(가이드, references, 스크립트)은 원본으로 연결해요. 한글판은 원본과 줄 번호를 맞춰 뒀어요(`unslop`, `automate-me`, `make-bot-ui` 세 파일만 1~2줄 어긋남).

## 읽은 것

- [x] [`pstack/README.md`](../pstack/README.md)
- [x] [`pstack/docs/guide/README.md`](../pstack/docs/guide/README.md)
- [x] [`pstack/docs/guide/01-setup.md`](../pstack/docs/guide/01-setup.md)
- [x] [`pstack/docs/guide/02-poteto-mode.md`](../pstack/docs/guide/02-poteto-mode.md)
- [x] [`pstack/plugin.json`](../pstack/plugin.json), [`pstack/.cursor-plugin/plugin.json`](../pstack/.cursor-plugin/plugin.json)
- 같이 본 것: [`skills/poteto-mode/SKILL.md`](../pstack-ko/skills/poteto-mode/SKILL.md), [`skills/poteto-mode/worker.md`](../pstack-ko/skills/poteto-mode/worker.md), [`agents/poteto-agent.md`](../pstack-ko/agents/poteto-agent.md), [`agents/comment-sicko.md`](../pstack-ko/agents/comment-sicko.md) (Phase 1에서 정독 예정)

## 한 줄 요약

`/poteto-mode`를 받은 메인 채팅이 플레이북을 하나 고르고, 그 단계에 따라 스킬과 서브에이전트를 불러요. 서브에이전트는 모두 [`worker.md`](../pstack-ko/skills/poteto-mode/worker.md)를 먼저 읽고 일해요.

pstack 스스로의 한 줄 요약은 이거예요.

> "Give the agent a goal and a way to check it, in your own words" `[원문]` [`docs/guide/README.md`](../pstack/docs/guide/README.md)

## 구성 요소 4종

| 구성 요소 | 정의 | 수량 | 위치 |
|---|---|---|---|
| **스킬** | 에이전트가 읽고 따르는 지시서 한 개([`SKILL.md`](../pstack-ko/skills/poteto-mode/SKILL.md)). 사용자가 `/이름`으로 부르거나 다른 스킬이 불러요. | 60개 (커맨드 36 + 원칙 24) | `skills/*/SKILL.md` |
| **플레이북** | 작업 유형 하나에 대한 단계 목록. `poteto-mode`가 골라서 할 일 목록에 그대로 복사해요. | 22개 | `skills/poteto-mode/playbooks/*.md` |
| **원칙** | 판단 기준 하나를 담은 짧은 스킬(10~20줄). `poteto-mode`는 한 줄 인덱스만 들고 있다가 적용할 때 원문을 읽어요. | 24개 | `skills/principle-*/SKILL.md` |
| **에이전트** | 서브에이전트 정의. 어떤 모델로 무엇을 먼저 읽고 무엇만 하는지 정해요. | 2개 | `agents/*.md` |

여기에 구성 요소는 아니지만 구조를 붙잡는 파일이 하나 더 있어요.

| 파일 | 역할 |
|---|---|
| [`skills/poteto-mode/worker.md`](../pstack-ko/skills/poteto-mode/worker.md) | 모든 서브에이전트의 공통 계약. 킥오프 첫 줄에서 읽게 강제해요. |

## 호출 관계도

TDS 스타일로 그린 다이어그램: https://claude.ai/artifact/92AtoD3DFzaH5jKCBHN9YD (비공개 링크라 소유자만 열 수 있어요)

GitHub에서 바로 보이는 버전:

```mermaid
flowchart LR
    U[사용자] -->|실행| PM

    subgraph Main[메인 채팅]
        PM[poteto-mode<br/>판단·분배]
        PB[플레이북 22개]
        PR[원칙 24개]
        RS[라우팅 스킬<br/>architect·arena·swarm·interrogate 등]
        PM -->|1개 선택| PB
        PM -.->|필요할 때만 읽음| PR
        PB -->|단계마다 호출| RS
    end

    subgraph Sub[서브에이전트]
        PA[poteto-agent<br/>구현]
        GP[generalPurpose<br/>병렬 작업·적대적 검증]
        CS[comment-sicko<br/>주석 리뷰]
        W[worker.md<br/>공통 계약]
    end

    PB -->|구현 위임| PA
    RS -->|swarm·interrogate| GP
    RS -->|no-comments| CS
    PA -.->|SKILL.md 전문 읽음| PM
    PA -.-> W
    GP -.-> W
    CS -.-> W
```

실선은 호출과 위임, 점선은 문서를 읽는 관계예요.

## 메인 채팅과 서브에이전트의 역할

| | 메인 채팅 (`/poteto-mode`를 받은 채팅) | 서브에이전트 |
|---|---|---|
| **책임** | 플레이북, 할 일 목록, 서브에이전트 생성 전부 `[원문]` [`README.md:217`](../pstack/README.md#L217) | 킥오프에 적힌 일 하나 |
| **먼저 읽는 것** | [`poteto-mode/SKILL.md`](../pstack-ko/skills/poteto-mode/SKILL.md) (슬래시 커맨드로 로드됨) | 킥오프 첫 줄의 [`worker.md`](../pstack-ko/skills/poteto-mode/worker.md) `[원문]` [`SKILL.md:20`](../pstack-ko/skills/poteto-mode/SKILL.md#L20) |
| **기준** | 플레이북 단계와 검증 게이트 | 킥오프 기준이 전부. 검사·승인 단계를 더하지 않음 `[원문]` [`worker.md:4`](../pstack-ko/skills/poteto-mode/worker.md#L4) |
| **사람에게 묻기** | 되돌릴 수 없는 일 네 가지 앞에서만 멈춤 `[원문]` [`SKILL.md:78`](../pstack-ko/skills/poteto-mode/SKILL.md#L78) | 질문 도구 자체를 쓰지 않음 `[원문]` [`worker.md:7`](../pstack-ko/skills/poteto-mode/worker.md#L7) |
| **결과 처리** | 서브에이전트의 diff를 직접 검토하고 요약도 직접 씀 `[원문]` [`SKILL.md:98`](../pstack-ko/skills/poteto-mode/SKILL.md#L98) | 보고 |
| **재시도** | 새 서브에이전트에 원래 지시와 이전 리포트를 넘김 `[원문]` [`SKILL.md:100`](../pstack-ko/skills/poteto-mode/SKILL.md#L100) | (해당 없음) |

에이전트별 차이:

| 에이전트 | 누가 부르나 | 하는 일 | 특이점 |
|---|---|---|---|
| `poteto-agent` | 플레이북 단계 안에서 메인 채팅 `[원문]` [`SKILL.md:86`](../pstack-ko/skills/poteto-mode/SKILL.md#L86) | 구현, 보조 작업 | 작업 전에 [`poteto-mode/SKILL.md`](../pstack-ko/skills/poteto-mode/SKILL.md)를 끝까지 읽음 `[원문]` [`agents/poteto-agent.md:10`](../pstack-ko/agents/poteto-agent.md#L10) |
| `generalPurpose` | `swarm`, `interrogate`, `how` 같은 라우팅 스킬 | 병렬 작업, 적대적 검증, 탐색 | 스킬이 정한 `subagent_type`을 그대로 따름 `[원문]` [`SKILL.md:86`](../pstack-ko/skills/poteto-mode/SKILL.md#L86) |
| `comment-sicko` | `no-comments` 스킬 | 주석 리뷰 | 리포트만 쓰고 코드는 고치지 않음 `[원문]` [`agents/comment-sicko.md:30,32`](../pstack-ko/agents/comment-sicko.md#L30) |

## 확인 질문

### 사용자가 직접 부르는 스킬과 `poteto-mode`가 대신 부르는 스킬은 어떻게 나뉘나?

- 60개 중 59개가 `disable-model-invocation: true`예요. 모델이 알아서 부를 수 없고 슬래시 커맨드나 다른 스킬의 지시로만 실행돼요. 예외는 `setup-pstack` 하나예요. `[원문]` 프론트매터 전수 조사
- README는 두 부류로 나눠요. `poteto-mode`가 단계에 따라 대신 부르는 것(`why`, `architect`, `arena`, `swarm`, `interrogate`, `unslop`, `no-comments`, `technical-writing`, `tdd`, 원칙들)과, 사용자가 필요할 때 직접 부르는 것이에요. `[원문]` [`README.md`](../pstack/README.md) skills 섹션
- 일부는 사용자만 부를 수 있다고 못박혀 있어요. `/poteto-help`, `/in-your-own-words`는 "runs only when you type" `[원문]` [`README.md`](../pstack/README.md)
- 가이드는 프롬프트에 스킬 순서를 직접 나열하지 말라고 해요. 플레이북이 이미 순서를 정하고 있어서, 손으로 쓴 순서는 단계를 빠뜨리거나 바꾸기 쉽다는 이유예요. `[원문]` [`docs/guide/02-poteto-mode.md`](../pstack/docs/guide/02-poteto-mode.md) Pitfall

### "fearless parallelism"이라는 주장은 어떤 장치에 기대고 있나?

README의 주장은 "에이전트 하나를 믿을 수 있으면 여러 개를 자신 있게 돌릴 수 있다"예요. `[원문]` [`README.md`](../pstack/README.md) 그 믿음을 만드는 장치는 지금까지 본 범위에서 네 가지예요.

1. **같은 규칙의 전파.** 모든 서브에이전트가 [`worker.md`](../pstack-ko/skills/poteto-mode/worker.md)를 먼저 읽고, 그 서브에이전트가 또 에이전트를 만들 때도 첫 줄에 같은 지시를 넣어요. `[원문]` [`worker.md:3`](../pstack-ko/skills/poteto-mode/worker.md#L3)
2. **격리.** 병렬 작업은 각자 worktree나 클라우드 VM을 써요. 같은 작업 폴더를 두고 싸우지 않게 해요. `[원문]` [`docs/guide/02-poteto-mode.md`](../pstack/docs/guide/02-poteto-mode.md) "Give parallel work its own machine"
3. **검증 게이트.** 플레이북마다 "완료"를 실행 결과로 확인하는 단계가 있어요. `[원문]` bug-fix 플레이북 4단계 (Phase 3에서 전체 확인 예정)
4. **최종 책임은 메인 채팅.** 서브에이전트 결과를 그대로 넘기지 않고 메인 채팅이 diff를 다시 봐요. `[원문]` [`SKILL.md:98`](../pstack-ko/skills/poteto-mode/SKILL.md#L98)

`[추론]` 1번은 문장으로만 강제돼요. 서브에이전트가 [`worker.md`](../pstack-ko/skills/poteto-mode/worker.md)를 실제로 읽었는지 확인하는 코드는 아직 못 찾았어요. Phase 6에서 확인할 것.

## 완료 기준 확인: 버그 수정을 맡기면

프롬프트 예시 `[원문]` [`docs/guide/README.md`](../pstack/docs/guide/README.md):

```text
/poteto-mode the export writes duplicate rows when a retry lands mid-run. repro first, then fix and verify.
```

1. 메인 채팅이 [`poteto-mode/SKILL.md`](../pstack-ko/skills/poteto-mode/SKILL.md)를 로드해요. 원칙 인덱스를 훑어요.
2. 사용자의 목표와 가장 작은 변경을 한 번 다시 말해요. `[원문]` [`SKILL.md`](../pstack-ko/skills/poteto-mode/SKILL.md) Non-negotiables 첫 줄
3. "repro first"와 결함 신고를 보고 **Bug fix 플레이북**을 골라요. 단계를 할 일 목록에 그대로 복사해요.
4. 직접 재현하고, 가설을 이분 탐색으로 좁혀요. 회귀 이력은 `why` 스킬로 봐요.
5. 수정이 함수 경계를 넘으면 `architect`를 먼저 돌려요.
6. 구현은 `poteto-agent`에 맡겨요. 킥오프 첫 줄은 `Read <path>/worker.md before anything else.`예요. `poteto-agent`는 [`poteto-mode/SKILL.md`](../pstack-ko/skills/poteto-mode/SKILL.md)를 끝까지 읽고 시작해요.
7. 메인 채팅이 같은 환경에서 다시 재현해서 고쳐졌는지 확인해요. 커밋은 실패하는 재현을 먼저, 수정을 나중에 쌓아요.
8. `Opening a PR` 플레이북으로 PR을 열어요.

## 설정과 비용 (가이드 1장)

- 모델은 `/setup-pstack`이 역할별로 정해서 규칙 파일에 써요. Claude Code에서는 `~/.claude/rules/pstack-models.md`예요. `[원문]` [`01-setup.md`](../pstack/docs/guide/01-setup.md)
- 기본값은 코드·글·판단이 Opus 5.5 xhigh, 리뷰 패널과 swarm 워커가 high예요. xhigh를 넘는 역할은 없어요. `[원문]` [`01-setup.md`](../pstack/docs/guide/01-setup.md)
- 비용을 줄이는 방법도 공식으로 적혀 있어요. 예산 낮추기, 역할을 `auto`로 두기, 패널 줄이기, 작은 수정에는 `/poteto-mode`를 쓰지 않기. `[원문]` [`01-setup.md`](../pstack/docs/guide/01-setup.md) "Keep the cost in check"
- 설정 끝에 프로젝트 검증 스킬을 만들자고 제안해요. 가이드는 이게 가장 효과가 크다고 해요. 스스로 확인할 수 있는 에이전트는 통과할 때까지 계속 가고, 못 하는 에이전트는 확인을 사람에게 넘긴다는 이유예요. `[원문]` [`01-setup.md`](../pstack/docs/guide/01-setup.md)

## 좋은 프롬프트의 다섯 요소 (가이드 2장)

| 요소 | 뜻 |
|---|---|
| 목표 | 무엇이 잘못됐나, 무엇을 원하나 |
| 완료 확인 | 통과·실패로 판정할 수 있어야 함 |
| 보고 싶은 증거 | 명령 출력, 영상, 저장된 값, 전후 숫자 |
| 이미 아는 것 | 증상, 재현 단계, 로그, 링크 |
| 실제 제약 | "repro first", "코드는 아직 바꾸지 마", "동작 변화 0" |

빼라는 것은 두 가지예요. 방법(how)과, 처음부터 내놓는 원인 추측이에요. 추측이 탐색 범위를 좁히기 때문이에요. `[원문]` [`02-poteto-mode.md`](../pstack/docs/guide/02-poteto-mode.md)

## Phase 1로 넘길 질문

- 59개 스킬을 슬래시 커맨드 전용으로 막은 이유는? 막아서 생긴 문제를 [`worker.md`](../pstack-ko/skills/poteto-mode/worker.md)와 `poteto-agent`가 어떻게 메우나?
- [`SKILL.md:15`](../pstack-ko/skills/poteto-mode/SKILL.md#L15)의 "이번 세션에 원문을 읽은 원칙만 인용하라"는 규칙은 어떤 실패를 막나?
- 메인 채팅에서 `/poteto-mode`가 한 메시지에만 붙는 경우와 Custom Mode로 계속 켜 둔 경우, 동작이 어떻게 달라지나? `[원문]` [`01-setup.md`](../pstack/docs/guide/01-setup.md) 마지막 문단
