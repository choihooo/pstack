# pstack 분석 로드맵

> 링크: 번역된 스킬·플레이북·에이전트는 한글판(`pstack-ko/`)으로, 번역 안 된 파일(가이드, references, 스크립트)은 원본으로 연결해요. 한글판은 원본과 줄 번호를 맞춰 뒀어요(`unslop`, `automate-me`, `make-bot-ui` 세 파일만 1~2줄 어긋남).
## 목표

pstack의 스킬 목록을 외우는 게 목표가 아니다. 다음 세 가지를 할 수 있게 되는 것이 목표다.

1. pstack이 에이전트를 **어떤 장치로 통제하는지** 설명할 수 있다.
2. 각 장치가 **어떤 실패를 막으려고 생겼는지** 근거를 들어 말할 수 있다.
3. 그중 무엇을 남기고, 빼고, 바꿀지 정해서 **내 버전을 설계**할 수 있다.

## 분석 대상 규모

| 항목 | 수량 | 위치 |
|---|---|---|
| 스킬 | 60개 (커맨드 36 + 원칙 24) | `pstack/skills/` |
| 플레이북 | 22개 | `pstack/skills/poteto-mode/playbooks/` |
| 에이전트 | 2개 (`poteto-agent`, `comment-sicko`) | `pstack/agents/` |
| 가이드 | 10장 | `pstack/docs/guide/` |
| 하네스 문서 | Claude Code 대응표 | [`pstack/docs/harness/claude-code.md`](../pstack/docs/harness/claude-code.md) |
| 스크립트 | `bootstrap.ts`, `watch-pr/`, `worktree-audit.sh` | `pstack/skills/poteto-mode/scripts/` |
| 자동화 팩 | benny (Cursor 전용) | `pstack/automations/benny/` |
| 생성기 | harness 사본 생성, 문서 검사 | `scripts/` |
| 커밋 | 184개 (2026-05-22 ~ 2026-12-04), [`poteto-mode/SKILL.md`](../pstack-ko/skills/poteto-mode/SKILL.md)만 50개 | git history |

## 공통 규칙

- **기준 질문**: 이 장치는 어떤 실패를 막으려고 있는가?
- **노트 위치**: Phase마다 `notes/NN-주제.md` 파일 하나에 정리한다.
- **근거 표시**: 노트에 쓰는 주장마다 근거를 단다. 표시는 세 가지만 쓴다.
  - `[원문]`: 파일에 그렇게 쓰여 있음 (경로:줄 번호를 같이 적음)
  - `[히스토리]`: 커밋이나 PR에서 확인함 (SHA를 같이 적음)
  - `[추론]`: 내 해석
- **장치 분류**: 규칙을 발견하면 어떤 방식으로 강제되는지 같이 적는다.
  - **문장**: 지시문으로만 강제됨 (모델이 어길 수 있음)
  - **구조**: 파일 배치, 프론트매터, 에이전트 정의로 강제됨
  - **코드**: 스크립트, 테스트, CI로 강제됨
- **원문 인용**: 영어 원문 핵심 문장은 번역하지 말고 그대로 옮긴 뒤 해석을 붙인다.

---

## Phase 0. 전체 그림

**기간**: 반나절
**노트**: `00-overview.md`

### 읽을 것
- [ ] [`pstack/README.md`](../pstack/README.md)
- [ ] [`pstack/docs/guide/README.md`](../pstack/docs/guide/README.md)
- [ ] [`pstack/docs/guide/01-setup.md`](../pstack/docs/guide/01-setup.md)
- [ ] [`pstack/docs/guide/02-poteto-mode.md`](../pstack/docs/guide/02-poteto-mode.md)
- [ ] [`pstack/plugin.json`](../pstack/plugin.json), `.cursor-plugin/` 설정

### 할 일
- [ ] 구성 요소 4종(스킬, 플레이북, 원칙, 에이전트)을 한 문장씩 정의한다.
- [ ] 호출 관계도를 그린다. `/poteto-mode` → 플레이북 → 스킬 → 서브에이전트 흐름이 보여야 한다.
- [ ] 메인 채팅이 맡는 일과 서브에이전트가 맡는 일을 표로 나눈다.

### 확인 질문
- 사용자가 직접 부르는 스킬과 `poteto-mode`가 대신 부르는 스킬은 어떻게 나뉘는가?
- README의 "fearless parallelism"이라는 주장은 어떤 장치에 기대고 있는가?

### 완료 기준
관계도 한 장만 보고 `/poteto-mode`에 버그 수정을 맡겼을 때의 흐름을 설명할 수 있다.

---

## Phase 1. 진입점 정독

**기간**: 하루
**노트**: `01-poteto-mode.md`

### 읽을 것
- [x] [`pstack/skills/poteto-mode/SKILL.md`](../pstack-ko/skills/poteto-mode/SKILL.md) (110줄, 한 줄씩)
- [x] [`pstack/skills/poteto-mode/worker.md`](../pstack-ko/skills/poteto-mode/worker.md)
- [x] [`pstack/agents/poteto-agent.md`](../pstack-ko/agents/poteto-agent.md)
- [x] [`pstack/agents/comment-sicko.md`](../pstack-ko/agents/comment-sicko.md)
- [x] [`pstack/skills/poteto-mode/references/bugbot-triage.md`](../pstack/skills/poteto-mode/references/bugbot-triage.md)

### 할 일
- [x] [`SKILL.md`](../pstack-ko/skills/poteto-mode/SKILL.md)의 섹션별로 규칙을 전부 뽑아서 표로 만든다. 섹션은 Non-negotiables, Principles, Autonomy, Subagents, Writing the reply, Playbooks다.

  | 규칙 | 막으려는 실패 | 강제 방식 (문장/구조/코드) | 근거 |
  |---|---|---|---|

- [x] 60개 스킬의 프론트매터에서 `disable-model-invocation` 값을 조사한다. 현재 확인된 바로는 `setup-pstack` 하나만 예외다.
- [x] 위 제약 때문에 생긴 우회 장치를 정리한다.
  - [`worker.md`](../pstack-ko/skills/poteto-mode/worker.md): 킥오프 첫 줄에 "이 파일을 읽어라"를 강제하고, 하위 에이전트로 재귀 전파
  - `poteto-agent`: 작업 전에 [`poteto-mode/SKILL.md`](../pstack-ko/skills/poteto-mode/SKILL.md)를 통째로 읽게 함
- [x] 모델 배정 규칙을 정리한다. 역할별 기본 모델, xhigh 상한, Fable 예외 조건, 다른 벤더 심사자, 슬러그가 거부될 때의 대체 순서.
- [x] 자율성 규칙을 정리한다. 묻지 않고 하는 일과 반드시 멈추는 일 네 가지.

### 확인 질문
- 원칙을 처음부터 다 읽지 않고, 인덱스만 들고 있다가 필요할 때 읽게 한 이유는?
- "Cite only principles whose leaf SKILL.md you read this session"이라는 규칙은 어떤 실패를 막는가?
- 재시도할 때 기존 에이전트를 이어 쓰지 않고 새 에이전트를 기본으로 한 이유는?
- `comment-sicko`의 과장된 페르소나는 실제로 효과가 있을까? 있다면 왜?

### 완료 기준
`poteto-mode`의 규칙 중 **문장으로만** 강제되는 것과 **구조로** 강제되는 것을 구분해서 말할 수 있다.

---

## Phase 2. 원칙 24개

**기간**: 하루
**노트**: `02-principles.md`

### 읽을 것
`pstack/skills/principle-*/SKILL.md` 24개. 각각 10~20줄이다. `poteto-mode`의 그룹 순서대로 읽는다.

- [x] **Core (10)**: laziness-protocol, foundational-thinking, redesign-from-first-principles, attack-the-premise, subtract-before-you-add, minimize-reader-load, outcome-oriented-execution, experience-first, exhaust-the-design-space, build-the-lever
- [x] **Architecture (6)**: model-the-domain, boundary-discipline, type-system-discipline, make-operations-idempotent, migrate-callers-then-delete-legacy-apis, separate-before-serializing-shared-state
- [x] **Verification (5)**: prove-it-works, fix-root-causes, sequence-verifiable-units, test-behavior-not-implementation, explain-the-number
- [x] **Delegation (2)**: guard-the-context-window, never-block-on-the-human
- [x] **Meta (1)**: encode-lessons-in-structure

### 할 일
- [x] 원칙마다 세 줄로 요약한다: 언제 적용하나 / 무엇을 하라는가 / 반례.
- [x] 원칙을 실제로 불러 쓰는 곳을 찾는다.
  ```bash
  for p in pstack/skills/principle-*/; do
    n=$(basename $p)
    echo "$n: $(grep -rl "$n\|${n#principle-}" pstack/skills --include='*.md' | grep -v "$p" | wc -l)"
  done
  ```
  이 검색은 kebab-case 이름만 잡는다. `poteto-mode`의 원칙 인덱스는 `Attack the Premise`처럼 Title Case로 쓰여 있어서 여기서 빠지므로 따로 확인한다.
- [x] 원칙 × 사용처 매트릭스를 만든다. 아무 데서도 부르지 않는 원칙이 있으면 표시한다.
- [x] 원칙끼리 충돌하는 경우를 찾는다. 예: `exhaust-the-design-space`(시안 2~3개) vs `laziness-protocol`(최소 변경)

### 확인 질문
- 충돌하는 원칙 쌍이 있을 때 어느 쪽이 이기는가? 그 규칙은 어디에 쓰여 있나?
- `encode-lessons-in-structure`를 pstack 스스로는 얼마나 지키고 있나?

### 완료 기준
원칙 24개를 보지 않고 그룹별로 말할 수 있고, 각각 어느 플레이북·스킬에서 쓰이는지 매트릭스로 보여 줄 수 있다.

---

## Phase 3. 플레이북 22개

**기간**: 2~3일
**노트**: `03-playbooks.md`

### 읽을 것 (묶음별)

| 묶음 | 파일 | 비교 포인트 |
|---|---|---|
| 진단 | `investigation`, `bug-fix`, `perf-issue`, `runtime-forensics`, `trace-forensics` | 무엇을 증거로 인정하나 |
| 구현 | `feature`, `refactoring`, `prototype`, `visual-parity`, `hillclimb` | "완료"를 어떻게 정의하고 검증하나 |
| 장시간·무인 실행 | `autonomous-run`, `autopilot-full`, `autopilot-stack`, `multi-phase-plan` | 사람 없이 품질을 유지하는 장치 |
| PR 수명주기 | `opening-a-pr`, `babysit`, `shipping` | 머지까지 어떤 게이트를 거치나 |
| 세션 관리 | `session-pickup`, `pause-safely`, `worktree-cleanup` | 상태를 어떻게 넘기고 정리하나 |
| 메타 | `authoring-a-skill`, `eval` | 스킬을 어떻게 만들고 효과를 측정하나 |

추천 순서: 진단 → 구현 → PR 수명주기 → 장시간 실행 → 세션 관리 → 메타.
`autopilot-full`(약 6.8KB)이 가장 길고 복잡하니 장시간 실행 묶음에서 시간을 넉넉히 잡는다.

### 할 일
- [x] 플레이북마다 한 줄 흐름을 쓴다. 예: `재현 → 이분 탐색 → architect → 위임 → 같은 환경에서 검증 → 실패 테스트 먼저 커밋 → PR`
- [x] 플레이북마다 다음 항목을 기록한다.
  - 트리거: 어떤 요청이 이 플레이북으로 오나
  - 입력과 산출물
  - 검증 게이트
  - 호출하는 스킬과 원칙
  - 최종 답변 형식 (`**Reply:**` 줄)
- [x] 묶음마다 공통 뼈대를 뽑는다.
- [x] 22개 전체에 공통으로 들어가는 요소를 찾는다. 예: 마지막에 `Opening a PR` 호출하기

### 확인 질문
- 진단 묶음 다섯 개는 증거 기준이 서로 어떻게 다른가?
- `autopilot-full`과 `autopilot-stack`의 차이는 머지 여부 말고 또 무엇이 있나?
- `eval` 플레이북은 스킬 변경의 효과를 어떻게 블라인드로 측정하나?
- 22개 중 어디에도 맞지 않는 작업은 `figure-it-out`으로 간다. 그 경계는 어디인가?

### 완료 기준
임의의 작업 요청을 받았을 때 어느 플레이북으로 가는지, 그 플레이북의 게이트가 무엇인지 말할 수 있다.

---

## Phase 4. 오케스트레이션 스킬

**기간**: 하루
**노트**: `04-orchestration.md`

### 읽을 것 (이 순서대로)
- [ ] `arena`: 기준이 되는 패턴
- [ ] `swarm`
- [ ] `interrogate`: arena의 단계를 재사용하므로 arena 다음에 읽는다
- [ ] `figure-it-out`
- [ ] `architect`
- [ ] `blast-radius`
- [ ] `tdd`

### 할 일
- [ ] 세 스킬을 같은 축으로 비교하는 표를 만든다.

  | 축 | arena | swarm | interrogate |
  |---|---|---|---|
  | 병렬 형태 | | | |
  | 워커에게 주는 정보 | | | |
  | 판정 방식 | | | |
  | 결과 합치는 방법 | | | |
  | 워커가 실패했을 때 | | | |
  | 쓰는 모델 | | | |

- [ ] "실행으로 증명된 것만 남긴다"는 기준이 각 스킬에서 어떤 문장으로 구현되어 있는지 원문을 모은다.
- [ ] 스킬끼리 단계를 재사용하는 관계를 그린다. 예: interrogate → arena의 Phase A 3~4단계와 Phase B
- [ ] 격리 방식을 정리한다: worktree, `/tmp/arena-*`, cloud 환경.

### 확인 질문
- arena에서 루브릭을 후보에게 보여 주지 않는 이유는?
- 심사자를 꼭 다른 벤더 모델로 고르는 이유는?
- swarm에서 선택 규칙을 실행 **전에** 선언하게 한 이유는?
- interrogate에서 스타일과 네이밍 지적을 아예 받지 않는 이유는?

### 완료 기준
"이 작업에는 arena, swarm, interrogate 중 무엇을 써야 하나"에 이유를 들어 답할 수 있다.

---

## Phase 5. 나머지 스킬

**기간**: 1~2일
**노트**: `05-other-skills.md`

### 읽을 것 (성격별)
- [ ] **글**: `unslop`, `technical-writing`, `no-prose`, `bro`, `no-comments`
- [ ] **맥락**: `how`, `why`, `teach`, `recall`, `ketchup`, `ketchup-video`, `in-your-own-words`, `sharpen`, `reframe`
- [ ] **자기 개선**: `reflect`, `correct`, `automate-me`, `show-me-your-work`
- [ ] **검증 생성기**: `create-verification-skill`, `maintain-verification-skill`, `create-formal-verification-skill`, `maintain-formal-verification-skill`, `statechart`
- [ ] **설정·도움말**: `setup-pstack`, `poteto-help`
- [ ] **기타**: `benchmark-checklist`, `typescript-best-practices`, `make-bot-ui`

`statechart`는 파일이 498개다. [`SKILL.md`](../pstack-ko/skills/poteto-mode/SKILL.md)와 폴더 구조만 보고 나머지는 훑는다.

### 할 일
- [ ] 스킬마다 한 줄 요약과 "언제 직접 부르나"를 쓴다.
- [ ] 자기 개선 스킬 네 개가 학습한 내용을 **어디에** 남기는지 추적한다. 텍스트(스킬 문서)인지, 구조(린트, 테스트, CI)인지.
- [ ] `how`와 `why`가 근거를 어디서 가져오는지 비교한다. how는 코드, why는 커밋과 PR 기록이다.
- [ ] `setup-pstack`이 쓰는 설정 파일(`pstack-models`)의 형식과 역할을 정리한다.

### 확인 질문
- `unslop`이 정의하는 "AI 티"는 구체적으로 무엇인가?
- `correct`가 말하는 강제 수준의 우선순위(아키텍처 → 타입·린트·CI → 테스트 → 문서)는 원칙 `encode-lessons-in-structure`와 어떻게 연결되나?
- 검증 생성기 스킬들은 "스킬을 만드는 스킬"이다. 만들어진 스킬은 어떤 형태인가?

### 완료 기준
36개 커맨드 스킬을 성격별로 묶어서 설명할 수 있다.

---

## Phase 6. 코드와 인프라

**기간**: 반나절~하루
**노트**: `06-infra.md`

### 읽을 것
- [ ] [`pstack/skills/poteto-mode/scripts/bootstrap.ts`](../pstack/skills/poteto-mode/scripts/bootstrap.ts), `package.json`
- [ ] `pstack/skills/poteto-mode/scripts/watch-pr/`: `cli.ts`, `github.ts`, `policy.ts`, `render.ts`, `types.ts`, 테스트 파일들
- [ ] [`pstack/skills/poteto-mode/scripts/worktree-audit.sh`](../pstack/skills/poteto-mode/scripts/worktree-audit.sh)
- [ ] [`scripts/generate-pstack-harness-trees.mjs`](../scripts/generate-pstack-harness-trees.mjs)
- [ ] [`scripts/check-pstack-docs.mjs`](../scripts/check-pstack-docs.mjs)
- [ ] [`pstack/docs/harness/claude-code.md`](../pstack/docs/harness/claude-code.md)
- [ ] `pstack/automations/benny/` (README와 `FOR_AGENTS.md`만)

### 할 일
- [ ] `watch-pr`가 무엇을 감시하고 어떤 정책으로 판단하는지 정리한다. `policy.ts`가 핵심이다.
- [ ] 생성기가 Cursor용 원본을 Claude Code용으로 바꿀 때 무엇을 고치는지 목록으로 만든다.
  ```bash
  diff -r pstack/skills harness/pstack/claude-code/skills | head -50
  ```
- [ ] 하네스마다 달라지는 부분과 어디서나 같은 부분을 표로 나눈다.
- [ ] [`check-pstack-docs.mjs`](../scripts/check-pstack-docs.mjs)가 검사하는 규칙을 정리한다. 문서에 쓰인 규칙을 코드로 강제하는 사례다.

### 확인 질문
- pstack에서 **코드로** 강제되는 규칙은 무엇이고, **문장으로만** 강제되는 규칙은 무엇인가?
- 다른 하네스(Codex, OpenCode 등)로 옮기려면 생성기에 무엇을 더해야 하나?

### 완료 기준
원본을 고쳤을 때 Claude Code 사본까지 어떤 과정을 거쳐 반영되는지 설명할 수 있다.

---

## Phase 7. 진화 과정

**기간**: 하루
**노트**: `07-history.md`

### 할 일
- [ ] 전체 타임라인을 훑는다.
  ```bash
  git log --reverse --format='%ad %h %s' --date=short
  ```
- [ ] [`poteto-mode/SKILL.md`](../pstack-ko/skills/poteto-mode/SKILL.md)의 변경 50개를 추적한다.
  ```bash
  git log --reverse --oneline -- pstack/skills/poteto-mode/SKILL.md
  git log -p --follow -- pstack/skills/poteto-mode/SKILL.md
  ```
- [ ] 핵심 스킬(`swarm`, `arena`, `interrogate`)의 변경 이력을 본다.
- [ ] 다음 사건을 찾아 시점과 이유를 기록한다.
  - 스킬이 추가되거나 삭제된 시점
  - 플레이북이 추가되거나 합쳐진 시점 (예: orchestrate 플레이북 제거)
  - 모델 기본값이 바뀐 시점
  - 원칙이 추가된 시점
- [ ] 커밋 메시지에 PR 번호가 있으면 `gh pr view <번호> -R cursor/plugins`로 논의를 확인한다.

### 확인 질문
- 어떤 규칙이 나중에 추가됐나? 어떤 실패를 겪고 나서 생겼나?
- 처음 버전과 지금 버전에서 가장 크게 달라진 설계 결정은 무엇인가?
- 반대로 처음부터 바뀌지 않은 핵심은 무엇인가?

### 완료 기준
"이 규칙은 왜 있나"를 Phase 1~5에서는 `[추론]`으로 남겼던 항목 중 최소 다섯 개를 `[히스토리]` 근거로 바꿀 수 있다.

---

## Phase 8. 종합

**기간**: 하루
**노트**: `08-synthesis.md`

### 할 일
- [ ] **설계 패턴 카탈로그**를 만든다. 패턴마다 이름, 문제, 해법, pstack 안의 위치, 강제 방식을 적는다. 후보 패턴:
  - 지연 로딩 원칙 인덱스
  - 킥오프 첫 줄에 계약서 읽기 강제 ([`worker.md`](../pstack-ko/skills/poteto-mode/worker.md))
  - 다른 벤더 심사자
  - 실행 전 선택 규칙 선언
  - 실행으로 증명된 발견만 남기기
  - 과장된 페르소나로 모델의 기본 성향 상쇄 (`comment-sicko`)
  - 재시도는 새 에이전트 + 이전 리포트
  - 되돌릴 수 없는 네 가지만 멈추기
- [ ] **비판적 평가**를 쓴다.
  - 비용: 기본 패널과 xhigh 설정이 토큰을 얼마나 쓰나
  - 과한 부분: 작은 작업에도 무거운가
  - 빈틈: 문장으로만 강제돼서 모델이 어길 수 있는 규칙
  - 스타일 의존: 포테토 개인 취향인 부분 (주석 금지, 계획 불신 등)
- [ ] **내 버전 계획**을 세운다.

  | 항목 | 남김 / 뺌 / 바꿈 | 이유 |
  |---|---|---|

### 완료 기준
나만의 `-mode` 스킬 초안을 쓸 수 있을 만큼 결정이 정리되어 있다.

---

## 일정

| Phase | 기간 | 누적 |
|---|---|---|
| 0. 전체 그림 | 0.5일 | 0.5일 |
| 1. 진입점 | 1일 | 1.5일 |
| 2. 원칙 | 1일 | 2.5일 |
| 3. 플레이북 | 2~3일 | 4.5~5.5일 |
| 4. 오케스트레이션 | 1일 | 5.5~6.5일 |
| 5. 나머지 스킬 | 1~2일 | 6.5~8.5일 |
| 6. 인프라 | 0.5~1일 | 7~9.5일 |
| 7. 히스토리 | 1일 | 8~10.5일 |
| 8. 종합 | 1일 | 9~11.5일 |

하루 1~2시간씩 하면 2~3주 걸린다.

## 시간이 부족할 때

**1 → 4 → 3(진단 묶음만) → 7** 순서로 먼저 한다. pstack의 핵심 장치가 이 네 단계에 모여 있다.

## 진행 상황

- [x] Phase 0 ([00-overview.md](./00-overview.md))
- [x] Phase 1 ([01-poteto-mode.md](./01-poteto-mode.md))
- [x] Phase 2 ([02-principles.md](./02-principles.md))
- [x] Phase 3 ([03-playbooks.md](./03-playbooks.md))
- [ ] Phase 4
- [ ] Phase 5
- [ ] Phase 6
- [ ] Phase 7
- [ ] Phase 8
