# Phase 3. 플레이북 22개

> 기준 질문: 이 장치는 어떤 실패를 막으려고 있는가?
> 근거 표시: `[원문]` 파일에 쓰여 있음 · `[히스토리]` 커밋에서 확인함 · `[추론]` 내 해석
> 강제 방식: **문장** 지시문으로만 · **구조** 파일 배치·프론트매터·에이전트 정의 · **코드** 스크립트·테스트·CI
> 링크: 번역된 스킬·플레이북·에이전트는 한글판(`pstack-ko/`)으로, 번역 안 된 파일(가이드, references, 스크립트)은 원본으로 연결해요. 한글판은 원본과 줄 번호를 맞춰 뒀어요(`unslop`, `automate-me`, `make-bot-ui` 세 파일만 1~2줄 어긋남).

## 읽은 것

- [x] 진단: [`playbooks/investigation.md`](../pstack-ko/skills/poteto-mode/playbooks/investigation.md), [`playbooks/bug-fix.md`](../pstack-ko/skills/poteto-mode/playbooks/bug-fix.md), [`playbooks/perf-issue.md`](../pstack-ko/skills/poteto-mode/playbooks/perf-issue.md), [`playbooks/runtime-forensics.md`](../pstack-ko/skills/poteto-mode/playbooks/runtime-forensics.md), [`playbooks/trace-forensics.md`](../pstack-ko/skills/poteto-mode/playbooks/trace-forensics.md)
- [x] 구현: [`playbooks/feature.md`](../pstack-ko/skills/poteto-mode/playbooks/feature.md), [`playbooks/refactoring.md`](../pstack-ko/skills/poteto-mode/playbooks/refactoring.md), [`playbooks/prototype.md`](../pstack-ko/skills/poteto-mode/playbooks/prototype.md), [`playbooks/visual-parity.md`](../pstack-ko/skills/poteto-mode/playbooks/visual-parity.md), [`playbooks/hillclimb.md`](../pstack-ko/skills/poteto-mode/playbooks/hillclimb.md)
- [x] PR 수명주기: [`playbooks/opening-a-pr.md`](../pstack-ko/skills/poteto-mode/playbooks/opening-a-pr.md), [`playbooks/babysit.md`](../pstack-ko/skills/poteto-mode/playbooks/babysit.md), [`playbooks/shipping.md`](../pstack-ko/skills/poteto-mode/playbooks/shipping.md)
- [x] 장시간·무인: [`playbooks/autonomous-run.md`](../pstack-ko/skills/poteto-mode/playbooks/autonomous-run.md), [`playbooks/autopilot-full.md`](../pstack-ko/skills/poteto-mode/playbooks/autopilot-full.md), [`playbooks/autopilot-stack.md`](../pstack-ko/skills/poteto-mode/playbooks/autopilot-stack.md), [`playbooks/multi-phase-plan.md`](../pstack-ko/skills/poteto-mode/playbooks/multi-phase-plan.md)
- [x] 세션 관리: [`playbooks/session-pickup.md`](../pstack-ko/skills/poteto-mode/playbooks/session-pickup.md), [`playbooks/pause-safely.md`](../pstack-ko/skills/poteto-mode/playbooks/pause-safely.md), [`playbooks/worktree-cleanup.md`](../pstack-ko/skills/poteto-mode/playbooks/worktree-cleanup.md)
- [x] 메타: [`playbooks/authoring-a-skill.md`](../pstack-ko/skills/poteto-mode/playbooks/authoring-a-skill.md), [`playbooks/eval.md`](../pstack-ko/skills/poteto-mode/playbooks/eval.md)
- 같이 본 것: 플레이북별 추가 커밋과 수정 횟수, 지워진 `orchestrate.md`

## 한 줄 요약

플레이북은 대부분 같은 틀을 써요: **"X는 네 책임이다" 한 줄 → 번호 단계 → 검증 게이트 → (코드가 바뀌면) Opening a PR → `**Reply:**` 줄.** 묶음마다 "완료"를 증명하는 방식이 달라요. 진단은 무엇을 증거로 인정하는지, 구현은 무엇과 비교하는지, PR 묶음은 누가 판정하는지가 핵심이에요.

22개 중 9개가 첫 커밋(`5365531`, 2026-05-22)부터 있었고, PR 수명주기·자동화 쪽은 8월에 몰려서 들어왔어요. 11월에 Orchestrate가 지워지고 그 역할은 figure-it-out 스킬로 넘어갔어요. `[히스토리]`

## 플레이북의 공통 틀

| 요소 | 있는 수 | 없는 곳 | 하는 일 |
|---|---|---|---|
| `**You own X.**` 첫 줄 | 19 | Opening a PR, Autopilot-stack, Worktree cleanup | 메인 채팅이 무엇을 책임지는지 한 문장으로 못 박음 |
| `**Reply:**` 마지막 줄 | 20 | Opening a PR, Babysit | 최종 답변에 반드시 들어갈 항목 |
| Opening a PR 호출 | 8 + 간접 3 | 진단·세션·메타 대부분 | 코드가 바뀌는 작업의 마지막 단계 |
| "서브에이전트 추론 수준은 Subagents 섹션에 따라" | 9 | | Phase 2에서 본 18번 반복의 절반이 여기 |
| "'결론 없음'이나 다른 화면은 통과가 아니다" | 3 (Bug fix, Perf issue, Feature) | | 애매한 검증 결과를 통과로 세는 실패를 막음 |
| 처리량 체크포인트 | 4 (Investigation, Runtime/Trace forensics는 `n/a` 한 줄, Feature는 todo 4개) | | 아래 "잔재" 참고 |

`[원문]` 검색 스크립트 결과, 2026-12-05 `main` 기준

`**You own X.**`의 X가 플레이북의 성격을 가장 짧게 보여 줘요.

| X가 "코드가 아닌 것" | X가 "결과물" |
|---|---|
| Prototype: 코드가 아니라 설계 결정 | Feature: 설계 |
| Multi-phase plan: 코드가 아니라 계획 | Refactoring: 계약 |
| Autopilot-full: PR이 아니라 판정 | Shipping: 머지되는 것 |

`[추론]` "코드가 아니라 ~"라고 굳이 부정하는 플레이북은 모델이 코드를 쓰고 싶어 하는 기본 성향을 막아야 하는 곳이에요. 프로토타입을 다듬거나, 계획을 쓰다 구현하거나, 오토파일럿의 루트가 직접 PR을 고치는 실패요.

### 잔재: 처리량 체크포인트

`poteto-mode`에서 "처리량 체크포인트 트리거"는 11월에 지워졌어요. `[히스토리]` `c243ff3` 커밋 메시지 "the throughput-checkpoint trigger go" 그런데 플레이북 네 곳에는 아직 남아 있어요. Investigation과 두 포렌식은 `throughput checkpoint: n/a, read-only ...`라는 한 줄을 쓰라고 하고([`playbooks/investigation.md:8`](../pstack-ko/skills/poteto-mode/playbooks/investigation.md#L8), [`playbooks/runtime-forensics.md:9`](../pstack-ko/skills/poteto-mode/playbooks/runtime-forensics.md#L9), [`playbooks/trace-forensics.md:12`](../pstack-ko/skills/poteto-mode/playbooks/trace-forensics.md#L12)), Feature는 todo 항목 네 개로 쓰라고 해요([`playbooks/feature.md:7`](../pstack-ko/skills/poteto-mode/playbooks/feature.md#L7)). `[원문]`

`[추론]` Feature의 네 항목은 그 자체로 의미가 있어서 남은 것 같아요(병렬화 판단). 읽기 전용 플레이북의 `n/a` 한 줄은 트리거가 사라진 지금은 무엇을 위한 줄인지 설명이 없어요. 업스트림에 정리 제안을 할 만한 지점이에요.

## 묶음별 정리

형식: **흐름** 한 줄 / 트리거 / 입력 → 산출물 / 검증 게이트 / 부르는 스킬·원칙 / Reply

### 진단 (5)

| | Investigation | Bug fix | Perf issue | Runtime forensics | Trace forensics |
|---|---|---|---|---|---|
| **흐름** | 코드 추적(+why) → 결과물 or 트레이드오프 표 → unslop | 직접 재현 → 이분 탐색 → architect → 위임 → 같은 화면 재검증 → 실패 테스트 먼저 커밋 → PR | 기준 트레이스 → 가설 → 성능 주문 순서로 시도 → 위임 → 수정 후 트레이스 → 비교 → PR | 살아 있는 신호 캡처 → 결정적 증거로 축소 → 계측 주입으로 메커니즘 증명 → 소스 매핑 | 형식 확인 → sqlite로 변환 → 질의로 원인 좁힘 → 소스 매핑 → (짝 캡처 diff) |
| **트리거** | "X는 어떻게/왜", "확실해?" | 결함 신고, "repro first" | 측정된 느림 | 실행 중 증상(누수, 공회전, 화면 깨짐) | 이미 잡힌 프로파일 산출물 |
| **산출물** | 근거 단 설명이나 추천 | 수정 + PR | 수정 + 측정 + PR | 근거 단 진단 (수정 없음) | 근거 단 진단 (수정 없음) |
| **증거로 인정하는 것** | 코드 + 커밋·PR 기록 | 런타임 증거. 재현이 실패→통과 | 같은 조건의 전후 트레이스 숫자 | 살아 있는 프로세스에서 잡은 산출물 + 계측으로 확인한 메커니즘 | 고정된 산출물 + 그 안의 심볼. 짝 캡처 없으면 "가장 강한 가설" |
| **인정하지 않는 것** | | 단위 테스트 통과("분기 동작일 뿐 버그 부재가 아님"), "도움이 될지도 모르는" 이중 안전장치 | 소스를 읽고 한 추측, 다른 화면의 측정 | 소스를 보고 한 추측 | 소스 매핑 없는 프레임 |
| **스킬** | why, unslop | why, architect, interrogate, tdd, control | benchmark-checklist, architect, control | control | |
| **원칙** | | sequence-verifiable-units | sequence-verifiable-units | guard-the-context-window | guard-the-context-window |
| **PR** | 없음 | 있음 | 있음 | 없음 | 없음 |

`[원문]` 각 플레이북. 인정하지 않는 것은 [`playbooks/bug-fix.md:5,10`](../pstack-ko/skills/poteto-mode/playbooks/bug-fix.md#L5), [`playbooks/perf-issue.md:3,6`](../pstack-ko/skills/poteto-mode/playbooks/perf-issue.md#L3), [`playbooks/runtime-forensics.md:3`](../pstack-ko/skills/poteto-mode/playbooks/runtime-forensics.md#L3), [`playbooks/trace-forensics.md:10`](../pstack-ko/skills/poteto-mode/playbooks/trace-forensics.md#L10)

**공통 뼈대**: 증거를 잡는다 → 줄인다 → 소스에 연결한다 → (고칠 거면) 같은 조건에서 다시 증거를 잡는다. `[추론]`

**무엇이 갈리나**: 증거가 **어디서 오나**로 갈려요. 코드와 기록(Investigation) → 재현(Bug fix) → 측정(Perf) → 살아 있는 프로세스(Runtime) → 고정된 파일(Trace). 오른쪽으로 갈수록 "소스를 읽고 추측하지 마라"가 강해져요. `[추론]`

포렌식 둘은 고치지 않고 Bug fix나 Perf issue로 **넘기는** 플레이북이에요. 진단과 수정을 나눠서, 진단이 수정하고 싶은 마음에 오염되지 않게 해요. `[추론]`

### 구현 (5)

| | Feature | Refactoring | Prototype | Visual parity | Hillclimb |
|---|---|---|---|---|---|
| **흐름** | 추적 → architect → 처리량 체크포인트 4개 → 위임(유효한 형태가 여럿이면 arena 필수) → 검증 → 작은 커밋 → (이견이면 interrogate) → PR | 동작 계약 고정 → 빠진 구조 → 목표 형태 → 빼기 → 작은 단계로 이동 → 동등성 증명 → 읽는 부담 줄었나 → PR | 결정 범위 → (참고 자료) → 임시 폴더에 버릴 것 → 전환기 → 관찰 → 추천 → Feature로 | 기준선 하네스 → 지름길 금지 선언 → 컴포넌트 하나씩 → 이미지 diff 0까지 → PR | 작업량 파악·지표·멈춤 조건 → 하네스 고정 → 결정 로그 → 가설 → 변경 하나·측정 하나·유지 or 되돌림 루프 → 정체 돌파 → PR |
| **"완료"의 정의** | 해당 화면에서 동작 확인 | 고정한 계약이 계속 초록 + 읽는 부담 감소 | 결정이 내려짐 (코드는 버림) | 기준선 대비 이미지 diff 0 | 조건식(목표 + 최소 시도 횟수) 충족 |
| **비교 대상** | 성공 기준 | 변경 전의 자기 자신 | 다른 변형들 | 기준선 스크린샷 | 기준 지표 |
| **금지하는 지름길** | Laziness로 arena 건너뛰기 | 호환 심, 옛것·새것 병행 경로, 타입 체크를 고정으로 치기 | (지름길이 곧 목적) 프로덕션 프레임워크·테스트·추상화 금지 | 하네스 수정, 기준선 조작, diff 통과용 구조 변경 | 시험 안 한 변경 쌓기, 코드 보고 이겼다고 주장, 조건식 완화 |
| **스킬** | architect, arena, interrogate | architect, figure-it-out | architect, control | control | benchmark-checklist, show-me-your-work |
| **원칙** | 4 | 10 | 2 | 1 | 6 |

`[원문]` 각 플레이북. 금지 조항은 [`playbooks/feature.md:12`](../pstack-ko/skills/poteto-mode/playbooks/feature.md#L12), [`playbooks/refactoring.md:7,11`](../pstack-ko/skills/poteto-mode/playbooks/refactoring.md#L7), [`playbooks/prototype.md:11`](../pstack-ko/skills/poteto-mode/playbooks/prototype.md#L11), [`playbooks/visual-parity.md:6`](../pstack-ko/skills/poteto-mode/playbooks/visual-parity.md#L6), [`playbooks/hillclimb.md:5,13`](../pstack-ko/skills/poteto-mode/playbooks/hillclimb.md#L5)

**공통 뼈대**: 비교 기준을 **먼저** 만든다(계약, 기준선, 하네스, 성공 기준) → 작게 바꾼다 → 기준과 비교한다. 다섯 다 "바꾸기 전에 기준"이에요. `[추론]`

**Prototype이 특이한 이유**: 다른 넷은 기준에 맞추는 작업인데 Prototype은 기준을 **고르는** 작업이에요. 그래서 다듬기와 테스트를 금지하고 "Laziness와 검증 기준이 뒤집히는 유일한 플레이북"이라고 스스로 선언해요. `[원문]` [`playbooks/prototype.md:5`](../pstack-ko/skills/poteto-mode/playbooks/prototype.md#L5)

### PR 수명주기 (3)

| | Opening a PR | Babysit | Shipping |
|---|---|---|---|
| **흐름** | trunk worktree → 작은 커밋 rebase → `/deslop` → 제목·본문 → ready로 열기 | 모드 선언 → 충돌 → 스레드 → CI → (승인 대기) | 포지 결정 → PR마다 독립 검증 → 맨 아래부터 이어지는 검증 구간만 → patch-id 재확인 → 하나씩 머지 → 손 떼기 → 천장에서 멈춤 |
| **게이트** | 형식 (제목, 본문 6개 `##`, 40줄) | 충돌은 보고만, Bugbot은 의심하며 분류 | `PASS`/`PASS+NOTES` 판정. **코드를 쓰지 않은 에이전트**의 판정만 인정 |
| **하지 않는 것** | babysit 시작 | rebase, retarget, force-push, **머지** | 천장 너머 머지, 머지 중 스택 손대기 |
| **누가 판정하나** | (없음) | CI와 리뷰어 | 독립 검증자 (cloud agent) |

`[원문]` [`playbooks/opening-a-pr.md`](../pstack-ko/skills/poteto-mode/playbooks/opening-a-pr.md), [`playbooks/babysit.md:7,10`](../pstack-ko/skills/poteto-mode/playbooks/babysit.md#L7), [`playbooks/shipping.md:3,5`](../pstack-ko/skills/poteto-mode/playbooks/shipping.md#L3)

**머지까지의 게이트 순서**: 형식(Opening) → CI 초록 + 스레드 정리(Babysit) → 사용자처럼 실행한 독립 판정 + patch-id 일치(Shipping) → 아래부터 하나씩. `[추론]`

**핵심 장치**: "초록 CI와 봇 리뷰 승인은 판정이 아니다. 둘 다 사용자처럼 변경을 실행하지 않기 때문이다." `[원문]` [`playbooks/shipping.md:5`](../pstack-ko/skills/poteto-mode/playbooks/shipping.md#L5) 그리고 판정은 커밋이 아니라 **패치**에 붙어요. rebase로 SHA가 바뀌어도 `git patch-id`가 같으면 판정이 살아남아요. `[원문]` [`playbooks/shipping.md:7`](../pstack-ko/skills/poteto-mode/playbooks/shipping.md#L7) 스택을 쌓을 때마다 전부 다시 검증하는 비용을 피하는 장치예요. `[추론]`

Babysit은 머지 권한이 없다는 걸 두 번 말해요. "babysit은 머지를 허락하지 않는다"([`playbooks/babysit.md:10`](../pstack-ko/skills/poteto-mode/playbooks/babysit.md#L10)), 그리고 Opening a PR의 "PR을 연다고 babysit이 시작되지는 않는다"([`playbooks/opening-a-pr.md:9`](../pstack-ko/skills/poteto-mode/playbooks/opening-a-pr.md#L9)). `[원문]` 돌보기와 머지를 분리해서, 초록불이 됐다고 자동으로 머지되는 실패를 막아요. `[추론]`

### 장시간·무인 실행 (4)

| | Autonomous run | Autopilot-full | Autopilot-stack | Multi-phase plan |
|---|---|---|---|---|
| **흐름** | 종료 조건식 → `/loop`로 깨우기 → 반복(작은 변경·검증·커밋 or 버림) → 곁가지는 직접 처리 → 체크포인트 → 조건식 충족 시 멈춤 | 운영자 게이트 → PR마다 담당자 → 병렬(스택 금지) → code-ready에서 swarm 검증 1번 → 머지 직전 trunk 영향 판단 → 루트 계층(`/loop 1h` 감사, 연서) → 멈춤 명령 시 즉시 물러남 | Autopilot-full + 검증 완료에서 멈춤 + 의존하는 PR만 스택 | 열린 질문은 프로토타입으로 → 계획 파일(PR별 체크박스) → 넘기고 멈춤 |
| **사람 없이 품질을 지키는 장치** | 확인 가능한 조건식, 정체해도 멈추지 않기, 조건식 완화 금지 | 코드를 안 쓴 swarm의 판정, VM이 죽는다는 가정(작업마다 push, 결정 기록), 멈춘 에이전트 탐지·교체, 게이트를 느슨하게 하는 변경엔 루트의 연서 | 운영자에게 넘긴 뒤 아무도 push 안 함 | unit·live·perf 칸이 모두 체크돼야 검증. 인터랙션 바꾸는 PR은 운영자 리뷰 |
| **루트(메인)의 역할** | 직접 진행 | **판정만**. PR은 담당자가 소유 | 판정만 | 계획만 |
| **멈추는 곳** | 조건식 충족, 진짜 막다른 길 | 운영자 게이트, 세 번째 rebase | 검증 완료 | 계획 파일 경로를 넘긴 뒤 |

`[원문]` 각 플레이북

**공통 뼈대**: 시작 전에 "끝"을 확인 가능하게 정의한다 → 사람 대신 스크립트·다른 에이전트·기록이 확인한다 → 끝의 정의는 실행 중에 바꾸지 않는다. `[추론]`

### 세션 관리 (3)

| | Session pickup | Pause safely | Worktree cleanup |
|---|---|---|---|
| **흐름** | 이전 기록 찾기 → 상태 재구성 → 끝난 것과 남은 것 비교 → 맞는 플레이북으로 넘김 → 물려받은 주장 검증 | 안전한 경계에서 멈춤 → 되돌릴 수 없는 행동 안 함 → `wip:` 커밋 → 재개 메모 | 스냅샷·감사 스크립트 → 고정 목록과 대조 → 사용 여부 확인 → 손실 앞에서 멈춤 → 정리 → 시뮬레이터 등 |
| **막으려는 실패** | 끝난 일을 처음부터 다시 함. 이전 기록을 못 믿음 | 멈추면서 작업을 잃음. 다음 에이전트가 맥락 없이 시작 | 쓰고 있는 worktree나 커밋 안 한 작업을 지움 |
| **기록을 대하는 태도** | 이전 기록은 **신뢰할 수 있는 입력** | 다음을 위한 기록을 **쓴다** | 스크립트의 분류는 **조언일 뿐** |

`[원문]` [`playbooks/session-pickup.md:6,7`](../pstack-ko/skills/poteto-mode/playbooks/session-pickup.md#L6), [`playbooks/pause-safely.md`](../pstack-ko/skills/poteto-mode/playbooks/pause-safely.md), [`playbooks/worktree-cleanup.md:4`](../pstack-ko/skills/poteto-mode/playbooks/worktree-cleanup.md#L4)

Worktree cleanup은 "코드 리뷰 없이 사용자 상태를 지우는 유일한 플레이북이라, 위의 게이트가 곧 리뷰다"라고 스스로 적어요. `[원문]` [`playbooks/worktree-cleanup.md:10`](../pstack-ko/skills/poteto-mode/playbooks/worktree-cleanup.md#L10) 또 "도구가 사용자가 고정한 worktree를 `safe`로 표시한 적이 있다"는 실제 사고를 문장으로 남겼어요. `[원문]` [`playbooks/worktree-cleanup.md:4`](../pstack-ko/skills/poteto-mode/playbooks/worktree-cleanup.md#L4) Build the Lever로 도구를 만들고도, 그 도구를 Prove It Works로 다시 의심하는 구조예요. `[추론]`

Session pickup과 Pause safely는 짝이에요. Pause가 쓴 재개 메모를 Pickup이 읽어요. Pickup은 "처음부터 확인해 보자"를 금지하는데, 그러면서도 5단계에서 "물려받은 주장을 실제 산출물에서 검증"하라고 해요. `[원문]` [`playbooks/session-pickup.md:7,9`](../pstack-ko/skills/poteto-mode/playbooks/session-pickup.md#L7) `[추론]` 재현을 다시 돌리지는 말되, 최종 목표에 대한 확인은 직접 하라는 구분이에요. 과정은 믿고 결과는 확인한다.

### 메타 (2)

| | Authoring a skill | Eval |
|---|---|---|
| **흐름** | create-skill → frontmatter·참조·링크 검증 → (구조적이면) 테스트 → PR | 사전 등록 → 세척한 환경 → 자연스러운 프롬프트 → 다른 모델로 후보 N개 → 결정적 채점 후 블라인드 심사 → 대화 기록으로 오염 검증 → 직접 전부 읽기 |
| **원칙** | encode-lessons-in-structure | (arena의 Phase B, C 재사용) |
| **산출물** | 스킬 + PR | 변형을 승격·다듬기·기각할지 추천 |

Authoring a skill의 "애매하면 지운다. 결정을 바꾸는 문장만 남긴다"([`playbooks/authoring-a-skill.md:10`](../pstack-ko/skills/poteto-mode/playbooks/authoring-a-skill.md#L10))는 Phase 2에서 본 원칙 본문 정리(`c10aa47`)와 같은 기준이에요. `[추론]`

## 플레이북 사이의 관계

```mermaid
flowchart LR
    INV[Investigation] -->|코드 변경이 필요하면| BF[Bug fix]
    INV --> FE[Feature]
    RF[Runtime forensics] -->|원인 확인 후| BF
    RF --> PI[Perf issue]
    TF[Trace forensics] --> BF
    TF --> PI
    PI -->|지속 개선이면| HC[Hillclimb]
    PR[Prototype] -->|방향이 정해지면| FE
    RE[Refactoring] -->|재설계·버그 발견 시| FE
    RE --> BF
    MP[Multi-phase plan] -.->|운영자 승인 후| AF[Autopilot-full]
    AS[Autopilot-stack] -->|머지 빼고 재사용| AF
    AF --> BS[Babysit]
    AF --> OP
    BF --> OP[Opening a PR]
    FE --> OP
    PI --> OP
    HC --> OP
    RE --> OP
    OP -.->|따로 요청 시| BS
    BS -.->|따로 요청 시| SH[Shipping]
    SP[Session pickup] -->|남은 작업| ANY((맞는 플레이북))
```

`[원문]` 각 플레이북이 다른 플레이북을 이름이나 경로로 부르는 곳을 모았어요. 점선은 자동으로 이어지지 않고 따로 요청해야 하는 관계예요.

## 확인 질문

### 진단 묶음 다섯 개는 증거 기준이 서로 어떻게 다른가?

증거의 출처가 달라요. 위 표의 "증거로 인정하는 것" 줄이에요. 한 줄로 줄이면:

- Investigation: 코드와 기록. 실행하지 않아도 됨
- Bug fix: 재현. 실패하던 재현이 통과해야 함
- Perf issue: 같은 조건의 전후 측정 숫자
- Runtime forensics: 살아 있는 프로세스 + 계측으로 메커니즘 확인
- Trace forensics: 이미 있는 파일. 확인 수단이 없으면 "가설"로 낮춰 보고

`[추론]` Trace forensics만 증거의 **확신도를 낮춰 보고하는 규칙**이 있어요(짝 캡처가 없으면 확인된 원인이 아니라 가장 강한 가설). 다른 넷은 증거를 더 모을 수 있는데, 고정된 파일은 더 모을 수 없기 때문이에요.

### `autopilot-full`과 `autopilot-stack`의 차이는 머지 여부 말고 또 무엇이 있나?

| | Autopilot-full | Autopilot-stack |
|---|---|---|
| 끝 | 머지 | 검증 완료에서 운영자에게 넘김 |
| 스택 | **금지**. 모두 trunk에서 병렬 | 다른 PR 위에 지어야 할 때만 허용 |
| rebase 대상 | trunk | 부모 PR의 브랜치 (스택 맨 아래만 trunk) |
| 넘긴 뒤 | (해당 없음) | 운영자의 승인 없이 **아무도 push 안 함** |
| 규칙 전달 | | 루프의 매 틱 프롬프트가 이 파일을 지목해서 틱마다 머지 금지를 보게 함 |
| Reply | `/ketchup`으로 따라잡기 | PR마다 판정 목록 |

`[원문]` [`playbooks/autopilot-stack.md:5,6`](../pstack-ko/skills/poteto-mode/playbooks/autopilot-stack.md#L5), [`playbooks/autopilot-full.md:13`](../pstack-ko/skills/poteto-mode/playbooks/autopilot-full.md#L13)

`[추론]` "매 틱 프롬프트가 이 파일을 지목한다"는 장치가 눈에 띄어요. 긴 루프에서 처음 지시가 컨텍스트에서 밀려나 결국 머지해 버리는 실패를 막으려고, 금지 규칙을 틱마다 다시 읽게 해요. 문장으로만 강제되는 규칙을 **반복 주입**으로 버티는 방식이에요.

### `eval` 플레이북은 스킬 변경의 효과를 어떻게 블라인드로 측정하나?

세 겹으로 가려요. `[원문]` [`playbooks/eval.md`](../pstack-ko/skills/poteto-mode/playbooks/eval.md)

1. **후보가 모르게**: 디렉터리·파일·프롬프트에 `eval`, `test`, `judge` 같은 단어 금지. 자연스러운 사용자 요청처럼. 어떤 스킬을 적용했는지 묻지 않고 코드 형태로 채점. 다른 후보가 있다고 알리지 않음
2. **심사자가 모르게**: 출력은 세척한 라벨로만, 모델 이름은 절대 안 보임. 두 묶음을 한 번에 같은 척도로. 쌍대 비교는 A/B 순서를 바꿔 두 번(위치 편향), 승자가 그냥 긴지 확인(장황함 편향)
3. **자기 보고를 믿지 않게**: 후보가 실제로 연 파일은 대화 기록으로 확인. 대조군이 형제 변형이나 git 히스토리를 읽지 않았는지 확인

여기에 실험 설계가 붙어요: 사전 등록(돌리기 전에 승격 기준 고정), 수정하지 않은 대조군, 음성 대조 과제, 제거 실험(쓸모없는 조항이 묻어가지 않게), 칸마다 `k >= 2`번 시행, intention-to-treat 합계.

`[추론]` 자기 보고를 믿지 않는 3번이 pstack다운 부분이에요. Prove It Works를 평가 방법에 적용한 거예요.

### 22개 중 어디에도 맞지 않는 작업은 `figure-it-out`으로 간다. 그 경계는 어디인가?

`poteto-mode`는 네 경우를 figure-it-out으로 보내요: **크거나, 여러 영역에 걸치거나, 사람이 지켜보지 않거나, 맞는 플레이북이 없는** 작업. `[원문]` [`SKILL.md:108`](../pstack-ko/skills/poteto-mode/SKILL.md#L108) Refactoring도 "크거나 여러 영역에 걸친 구조 작업"을 figure-it-out으로 보내요. `[원문]` [`playbooks/refactoring.md:5`](../pstack-ko/skills/poteto-mode/playbooks/refactoring.md#L5)

**경계가 겹치는 곳** `[추론]`

- **"사람이 지켜보지 않는"**: Autonomous run도 사람 없이 끝까지 가는 플레이북이에요. 둘의 차이는 `poteto-help`가 적어 둔 "figure-it-out은 엄밀한 실행 하나를 **설계**하고, Autonomous run은 작업 하나를 종료 조건까지 **몰고 간다**"예요. `[원문]` [`skills/poteto-help/SKILL.md:113`](../pstack-ko/skills/poteto-help/SKILL.md#L113) 즉 절차를 모르면 figure-it-out, 절차는 알고 끝까지 돌리기만 하면 되면 Autonomous run이에요.
- **"여러 영역에 걸치는"**: Multi-phase plan도 여러 단계·여러 PR 작업이에요. 차이는 Multi-phase plan은 **계획만** 쓰고 멈추고, figure-it-out은 설계하고 **실행까지** 한다는 점이에요.
- **"큰"**: 크기의 기준은 어디에도 숫자로 없어요. Multi-phase plan만 "파일 한두 개이고 접근이 뻔하면 계획을 건너뛴다"는 아래쪽 경계를 줘요. `[원문]` [`playbooks/multi-phase-plan.md:5`](../pstack-ko/skills/poteto-mode/playbooks/multi-phase-plan.md#L5)

Orchestrate 플레이북이 있던 자리가 이 경계예요. 11월에 "프로그램 규모의 작업은 figure-it-out으로" 보내면서 지워졌어요. `[히스토리]` `c243ff3` figure-it-out이 플레이북이 아니라 **플레이북을 설계하는 스킬**이라서, 22개 바깥을 맡을 수 있어요. `[추론]`

## 완료 기준: 작업이 들어오면 어디로 가나

| 요청 | 플레이북 | 게이트 |
|---|---|---|
| "이거 어떻게 동작해?" | Investigation | 근거 인용, 코드 변경 없음 |
| "스크롤이 750ms마다 튐, 재현 먼저" | Bug fix | 같은 화면에서 실패→통과 재현 |
| "목록 로딩이 느림, 트레이스 떠 봐" | Perf issue | 전후 숫자 + benchmark-checklist |
| "메모리가 계속 늘어남" | Runtime forensics | 계측으로 확인한 메커니즘, 수정 없음 |
| "이 heap snapshot 봐 줘" | Trace forensics | 소스 매핑, 짝 캡처 없으면 가설 |
| "기능 플래그 뒤에 기능 하나" | Feature | 해당 화면 확인, 형태가 여럿이면 arena |
| "동작 그대로, 구조만 정리" | Refactoring | 고정 계약 초록 + 읽는 부담 감소 |
| "렌더러 시안 두 개 비교" | Prototype | 관찰 + 추천, 코드는 버림 |
| "이 화면 새 컴포넌트로, 픽셀 똑같이" | Visual parity | 이미지 diff 0 |
| "시작 시간 50% 줄여, 최소 10번 시도" | Hillclimb | 조건식 충족 |
| "PR 봐 줘" | Babysit | 머지 가능 상태까지, 머지 안 함 |
| "스택 머지해 줘" | Shipping | 독립 판정 + patch-id |
| "자러 간다, 끝까지" | Autonomous run | 종료 조건식 |
| "이 큐 완전 자동으로" | Autopilot-full | swarm 판정 + 루트 감사 |
| "계획만 세워 줘" | Multi-phase plan | 계획 파일, 구현 안 함 |
| "이 브랜치 이어받아" | Session pickup | 다시 하지 않기 + 결과 검증 |
| "안전하게 멈춰" | Pause safely | `wip:` 커밋 + 재개 메모 |
| "디스크 정리" | Worktree cleanup | 고정 목록 우선, `wip`는 멈춤 |
| "스킬 하나 만들어 줘" | Authoring a skill | frontmatter·링크 검증 |
| "이 스킬 변경 효과 있어?" | Eval | 블라인드 + 대화 기록 검증 |
| 위 어디에도 안 맞음 | figure-it-out 스킬 | 직접 설계한 플레이북 |

## Phase 4로 넘길 질문

- arena의 Phase B·C를 Eval이 재사용하고, interrogate도 재사용해요. 세 곳에서 같은 단계가 어떻게 다르게 쓰이나?
- Shipping의 독립 검증자와 Autopilot-full의 swarm 검증은 같은 장치인가? swarm 스킬의 "선택 규칙 사전 선언"은 여기서 어떻게 쓰이나?
- Feature가 "유효한 형태가 여럿이면 arena 필수"라고 하는데, "여럿"인지는 누가 판단하나? architect의 "두 형태 스케치"와 어떻게 이어지나?
- 처리량 체크포인트 `n/a` 한 줄은 업스트림에 정리 제안할 만한가?
