# Phase 2. 원칙 24개

> 기준 질문: 이 장치는 어떤 실패를 막으려고 있는가?
> 근거 표시: `[원문]` 파일에 쓰여 있음 · `[히스토리]` 커밋에서 확인함 · `[추론]` 내 해석
> 강제 방식: **문장** 지시문으로만 · **구조** 파일 배치·프론트매터·에이전트 정의 · **코드** 스크립트·테스트·CI
> 링크: 번역된 스킬·플레이북·에이전트는 한글판(`pstack-ko/`)으로, 번역 안 된 파일(가이드, references, 스크립트)은 원본으로 연결해요. 한글판은 원본과 줄 번호를 맞춰 뒀어요(`unslop`, `automate-me`, `make-bot-ui` 세 파일만 1~2줄 어긋남).

## 읽은 것

- [x] `pstack/skills/principle-*/SKILL.md` 24개 (`poteto-mode` 인덱스 순서대로)
- [x] [`poteto-mode/SKILL.md`](../pstack-ko/skills/poteto-mode/SKILL.md) 인덱스 (35~72줄)
- 같이 본 것: 원칙 하위 스킬의 커밋 히스토리 (`c10aa47`, `afb88c0`, `e8ff0db`, `1042b4f`, `fc0cfab`)

## 한 줄 요약

원칙은 세 겹으로 실려요. `poteto-mode`의 한 줄 인덱스(항상 로드), 하위 스킬의 `description`(한두 문장), 본문(모델이 그냥은 안 하는 것만). 본문은 2026-09~10월에 "모델이 글 없이도 이미 따르는 것"을 걷어 내는 정리를 여러 번 거쳐 짧아졌어요. 그래서 몇몇 원칙은 **본문보다 인덱스와 description에 규칙이 더 많이** 남아 있어요.

원칙 24개 중 6개는 `poteto-mode` 인덱스 말고는 어디서도 이름으로 불리지 않아요. 원칙끼리 부딪힐 때 어느 쪽이 이기는지 정하는 일반 규칙은 없고, 충돌은 플레이북마다 그 자리에서 풀려 있어요.

## 원칙의 세 겹

| 겹 | 위치 | 언제 실리나 | 담는 것 |
|---|---|---|---|
| 인덱스 | [`poteto-mode/SKILL.md:35-72`](../pstack-ko/skills/poteto-mode/SKILL.md#L35-L72) | `/poteto-mode`를 받으면 항상 | 언제 적용하는지 + 규칙 한 문장 |
| description | 하위 스킬 frontmatter | 하위 스킬을 읽을 때 | 언제 + 무엇을, 한두 문장 |
| 본문 | 하위 스킬 본문 | 하위 스킬을 읽을 때 | 모델이 그냥은 안 하는 세부, 시험 방법 |

본문을 줄인 기준은 커밋 메시지에 그대로 있어요.

- "Opus 5.5가 글 없이도 따르는 지시 19개를 더 잘랐다" `[히스토리]` `afb88c0` (2026-09-23, #419)
- "에이전트가 글 없이도 이미 따르는 섹션을 지웠다. 지우기 전후로 스킬의 동작을 확인했고, 동작을 바꾸는 삭제는 넣지 않았다" `[히스토리]` `c10aa47` (2026-10-11, #571)

`[추론]` 원칙 본문은 "규칙 설명"이 아니라 "모델의 기본 행동과의 차이"만 담는 방향으로 다듬어졌어요. 이건 `subtract-before-you-add`의 "프롬프트를 단순하게 한다(중복 지시를 뺀다)"를 pstack 자신에게 적용한 거예요. `[원문]` [`skills/principle-subtract-before-you-add/SKILL.md`](../pstack-ko/skills/principle-subtract-before-you-add/SKILL.md)

### 본문이 인덱스보다 얇아진 원칙

| 원칙 | 지금 본문 | 잘린 것 | 근거 |
|---|---|---|---|
| Exhaust the Design Space | "논리가 아니라 느낌에 달린 제품 설계 결정에도 적용한다" 한 문장 | 규칙("2~3개 프로토타입을 나란히 비교"), 적용할 때·안 할 때 목록 | `[히스토리]` 첫 버전 `5365531` vs `c10aa47` |
| Encode Lessons in Structure | "판단이 필요하면 지시를 눈에 띄게, 실패 예시를 더하라" + 따름정리 | 핵심 절차(1. 린트·플래그·검사·스크립트로 바꿀 수 있나 2. 있으면 바꾸고 지시를 지운다), "가장 강한 장치를 고른다" 서열, 안티패턴 | `[히스토리]` `c10aa47` |
| Guard the Context Window | 이유 한 줄 + 글머리표 하나 | "큰 페이로드는 서브에이전트로, 메인에는 요약", "매번 쓰는 건 인라인" | `[히스토리]` `c10aa47` |
| Migrate Callers Then Delete Legacy APIs | 글머리표 하나 + 적용 조건 셋 | (Phase 7에서 확인) | `[히스토리]` `e8ff0db`, `1042b4f` |

`[추론]` 이 넷은 지금 본문만 읽으면 규칙을 알 수 없어요. 예를 들어 Encode Lessons의 본문은 "코드로 바꿀 수 **없을** 때 할 일"만 남아 있고, 정작 "바꿀 수 있으면 바꿔라"는 description에만 있어요. "적용하는 원칙은 하위 스킬을 끝까지 읽어라"([`SKILL.md:33`](../pstack-ko/skills/poteto-mode/SKILL.md#L33))는 규칙이 이 넷에서는 사실상 description을 읽으라는 뜻이 돼요. 잘라도 동작이 같다는 게 커밋의 주장이니 실패로 보긴 어렵지만, 사람이 읽고 배우기에는 불친절해요.

## 원칙별 요약

형식: **언제** 적용하나 / **무엇을** 하라는가 / **반례** (적용하면 안 되는 경우, 또는 원문이 스스로 그은 경계). 반례가 원문에 없으면 `[추론]`.

### Core (10)

**[Laziness Protocol](../pstack-ko/skills/principle-laziness-protocol/SKILL.md)**
- 언제: 리팩터링, diff 크기 판단, 추상화·계층·신호 전달 경로를 더하고 싶을 때
- 무엇을: 같은 결정은 한곳(진실 공급원)에 모으고 결과를 단순한 플래그로 넘긴다. 가장 작은 diff. "우아한" 보일러플레이트보다 줄 수가 적은 쪽
- 반례: Prototype 플레이북에서는 뒤집힌다 `[원문]` [`playbooks/prototype.md:5`](../pstack-ko/skills/poteto-mode/playbooks/prototype.md#L5). Feature에서 arena 위임을 건너뛰는 근거로 쓸 수 없다 `[원문]` [`playbooks/feature.md:12`](../pstack-ko/skills/poteto-mode/playbooks/feature.md#L12)

**[Foundational Thinking](../pstack-ko/skills/principle-foundational-thinking/SKILL.md)**
- 언제: 로직을 쓰기 전
- 무엇을: 데이터 형태와 핵심 타입을 먼저. 접근 패턴을 추적해 주된 경로에 맞는 구조. 공유 상태는 "다른 주체가 동시에 바꾸면?"에 "아무 일 없음"이 아니면 격리. 뼈대(CI, 테스트, 공유 타입)가 먼저
- 반례: "모든 줄이 아니라 구조를 DRY하게" `[원문]`. 즉 줄 단위 중복 제거는 이 원칙의 목표가 아님

**[Redesign from First Principles](../pstack-ko/skills/principle-redesign-from-first-principles/SKILL.md)**
- 언제: 기존 설계에 새 요구사항을 넣을 때
- 무엇을: 덧대지 말고 처음부터 그 요구사항이 기반이었던 것처럼 재설계. 영향받는 파일 전부 읽기, 타입·문서·예제까지 전파. 생각은 전체로, 전달은 점진적으로
- 반례: Refactoring 플레이북에서 재설계는 허용되지만 "그렇다고 밝히고 Feature로 보낸다" `[원문]` [`playbooks/refactoring.md:5`](../pstack-ko/skills/poteto-mode/playbooks/refactoring.md#L5). 동작 보존 작업 안에서 재설계를 몰래 하지 말라는 경계

**[Attack the Premise](../pstack-ko/skills/principle-attack-the-premise/SKILL.md)**
- 언제: 같은 전제를 공유하는 수정이 두 번 이상 같은 게이트에서 실패했을 때
- 무엇을: 전제를 한 문장으로 적고, 전제가 거짓이면 달라질 관찰을 해 본다. 실패의 크기만이 아니라 분포를 본다. 한쪽이 늘 지면 뒤처리 장치를 더하지 말고 원인을 바꾼다
- 반례: 첫 실패에는 적용하지 않음. 기준이 "두 번 이상"이라 `[원문]`

**[Subtract Before You Add](../pstack-ko/skills/principle-subtract-before-you-add/SKILL.md)**
- 언제: 추가, 리팩터링, 재작성의 순서를 정할 때
- 무엇을: 지우고 나서 만든다. 다듬기 전에 자른다. 관찰된 사용에 맞춰 설계. 스펙 이상의 검증기·방어 코드 금지. 프롬프트도 단순하게. 새 내용 없는 참조는 지운다
- 반례: `[추론]` 운영·보안 안전장치. `no-prose`는 "강제하는 코드가 생기기 전에는 운영·위험·정책 안전장치를 지우지 말라"고 따로 막아 둠 `[원문]` [`skills/no-prose/SKILL.md`](../pstack-ko/skills/no-prose/SKILL.md) 2단계 3번

**[Minimize Reader Load](../pstack-ko/skills/principle-minimize-reader-load/SKILL.md)**
- 언제: 따라가기 어려운 코드를 리뷰하거나 다듬을 때
- 무엇을: 두 축을 지킨다. 질문과 답 사이 계층 수, 머릿속에 들고 있어야 할 숨은 상태. 전달만 하는 래퍼 인라인, 상태 범위 축소(변경보다 반환), 불변 조건은 경계에서 한 번. 시험: 새 사람이 "X는 어디서 오나, 무엇이 X를 바꾸나"에 30초 안에 답하는가
- 반례: `[추론]` 경계 계층(어댑터)이 두 번째 구현을 앞두고 있을 때. 원문은 "두 번째 구현이 없는 어댑터"만 없애라고 함

**[Outcome-Oriented Execution](../pstack-ko/skills/principle-outcome-oriented-execution/SKILL.md)**
- 언제: 단계 경계가 분명한 계획된 재작성과 마이그레이션
- 무엇을: 매끄러운 중간 상태보다 최종 상태. 중간의 깨짐은 계획됐고 범위가 정해졌고 되돌릴 수 있으면 허용. 계획 끝에 정적·런타임 검증 전부
- 반례: 원문이 스스로 범위를 묶음. "계획된 재작성과 마이그레이션"에만 쓰고, 깨짐을 허용하는 곳을 선언해야 함 `[원문]`

**[Experience First](../pstack-ko/skills/principle-experience-first/SKILL.md)**
- 언제: 제품, UX, 기능 범위의 트레이드오프
- 무엇을: 구현 편의보다 사용자 만족. 덜 출시하고 더 잘 출시. 세부(전환, 정렬, 간격, 오류 상태). 사용자에는 라이브러리를 import하는 동료와 다음 유지보수자도 포함
- 반례: "Foundational thinking은 작업의 *순서*를, 이 원칙은 *목표*를 다스린다" `[원문]`. 순서 결정에는 이 원칙을 쓰지 않음

**[Exhaust the Design Space](../pstack-ko/skills/principle-exhaust-the-design-space/SKILL.md)**
- 언제: 코드베이스에 선례가 없는 새 인터랙션이나 아키텍처 결정, 느낌에 달린 제품 설계
- 무엇을: 경쟁하는 프로토타입 2~3개를 나란히 비교한 뒤 정한다 (description에만 있음)
- 반례: 첫 버전에 있던 "안 할 때": 패턴이 정해진 기계적 구현, 목표가 분명한 버그 수정·리팩터링, 제약상 길이 하나뿐인 변경 `[히스토리]` `5365531`. 지금은 지워짐

**[Build the Lever](../pstack-ko/skills/principle-build-the-lever/SKILL.md)**
- 언제: 사소하지 않은 모든 작업 (대량 작업만이 아님)
- 무엇을: 손으로 하지 말고 그 일을 하거나 증명하는 도구를 만든다. 첫 단위는 손으로, 그다음 도구로 다시 돌려 증명. 결정적 도구가 팬아웃보다 낫다. 적용하면 파일이 생긴다
- 반례: "뻔한 수정 두어 개"는 건너뜀. 프레임워크는 만들지 않음 `[원문]`

### Architecture (6)

**[Model the Domain](../pstack-ko/skills/principle-model-the-domain/SKILL.md)**
- 언제: 상태 있는 로직, 분기가 많거나 같은 형태 가정을 여러 파일에서 반복할 때
- 무엇을: 흩어진 조건문 대신 구조(상태 기계, 타입 모델, 맵·레지스트리·판별 유니온, 리듀서). 신호: if/else에 분기가 하나 더 붙음, 첫 번째와 맞춰야 하는 두 번째 boolean
- 반례: "억지로 하지 않는다". 형태가 분명하고 국소적이고 커질 일 없으면 평범한 코드. 분기를 지우지 않고 간접만 더하는 추상화는 의심 `[원문]`

**[Boundary Discipline](../pstack-ko/skills/principle-boundary-discipline/SKILL.md)**
- 언제: 검증, 오류 처리, 프레임워크 어댑터 연결
- 무엇을: 검사는 경계(CLI, 설정, 네트워크, 외부 API)에. 안에서는 타입을 믿음. 비즈니스 로직은 순수 함수, 껍데기는 얇게
- 반례: 시험 두 개가 곧 경계. "이 데이터가 지금 경계를 넘나? 아니면 그 검증은 중복" `[원문]`

**[Type System Discipline](../pstack-ko/skills/principle-type-system-discipline/SKILL.md)**
- 언제: 타입이나 시그니처 설계, 정적 타입 언어로 코드 작성
- 무엇을: 원시 타입에 브랜드, 외부 데이터는 경계에서 파싱 전까지 타입 없음, 권위 있는 스키마에서 파생
- 반례: `[추론]` 동적 타입 언어. 문법 세부는 `typescript-best-practices`로 넘김

**[Make Operations Idempotent](../pstack-ko/skills/principle-make-operations-idempotent/SKILL.md)**
- 언제: 크래시, 재시작, 재시도 속에서 도는 명령·수명주기·루프
- 무엇을: 이전 실행의 의도가 아니라 지금 상태에서 도출. 현재 상태와 목표의 차이만 적용. 남긴 것(락, 임시 파일)은 다음 실행이 낡았다고 알아볼 수 있게. 임시 경로에 쓰고 rename
- 반례: `[추론]` 한 번만 도는 일회성 스크립트. 원문의 시험("두 번 돌면? 모든 지점에서 크래시하면?")이 의미 없는 경우

**[Migrate Callers Then Delete Legacy APIs](../pstack-ko/skills/principle-migrate-callers-then-delete-legacy-apis/SKILL.md)**
- 언제: 옛 호출자가 남아 있는데 새 내부 API를 들일 때
- 무엇을: 같은 회차에 옮기고 지운다(인덱스·description). 테스트는 새 계약을 단언하고, 옛 구현 세부만 지키던 테스트는 지운다(본문)
- 반례: 원문의 적용 조건이 곧 경계. 하위 호환에 기대는 외부 사용자가 있으면 적용 안 함 `[원문]`

**[Separate Before Serializing Shared State](../pstack-ko/skills/principle-separate-before-serializing-shared-state/SKILL.md)**
- 언제: 동시에 움직이는 주체가 같은 파일·브랜치·키·객체에 쓸 수 있을 때
- 무엇을: 정말 공유 객체 하나가 필요한지 먼저 묻는다. 기본은 주체마다 자기 것을 주고 읽는 곳에서 합치기. `state.json` 하나에 각자 필드를 쓰는 것도 공유 변경
- 반례: 단일 작성자가 진짜 불변 조건이면 구조적으로 직렬화(lockfile, 단일 작성자, CAS). "지시문은 동시성 제어가 아니다" `[원문]`

### Verification (5)

**[Prove It Works](../pstack-ko/skills/principle-prove-it-works/SKILL.md)**
- 언제: 작업 후, 완료 선언 전
- 무엇을: 진짜를 직접 확인(기능 실행, 실제 값, diff). 대리 지표(mtime, 자기 보고, 캐시, "컴파일된다")는 무효. 검사가 실패하면 시스템보다 관찰 방법부터 의심. 가능하면 스크립트로
- 반례: `[추론]` 없음. 모든 작업 끝에 적용되는 유일한 원칙에 가까움

**[Fix Root Causes](../pstack-ko/skills/principle-fix-root-causes/SKILL.md)**
- 언제: 디버깅
- 무엇을: 문제가 드러난 곳이 아니라 처음 잘못된 곳에서. 증상을 일으킨 상태가 정상이면 깨진 곳에서 처리, 존재하면 안 되는 상태면 만든 쪽을 찾는다. 사례가 아니라 패턴. 깊이 팠으면 "처음에 보여 줬을 싼 신호"를 제안
- 반례: 방어 코드는 그것이 다루는 상태가 정상일 때만 수정으로 인정 `[원문]`. 즉 정상 상태 처리는 방어 코드여도 됨

**[Sequence Work into Verifiable Units](../pstack-ko/skills/principle-sequence-verifiable-units/SKILL.md)**
- 언제: 여러 단계 작업, 커밋·PR 쌓기
- 무엇을: 각 단위가 확인 가능한 상태로 끝나게. 초록불이 될 때까지 다음으로 안 감. 도구가 수정해도 단위별 검사. 증명하는 순서로 전달(실패 테스트 → 수정, 빼기 → 재구성, 기준선 → 처치)
- 반례: `[추론]` Outcome-Oriented Execution의 "계획된 중간 깨짐"과 부딪힘 (아래 충돌 참고)
- 이름 예외: 인덱스 제목은 "Sequence Work into Verifiable Units"인데 폴더는 `principle-sequence-verifiable-units`라 kebab case 규칙에서 벗어나요. 인덱스가 괄호로 이름을 따로 적어 둔 유일한 원칙이에요 `[원문]` [`SKILL.md:61`](../pstack-ko/skills/poteto-mode/SKILL.md#L61)

**[Test Behavior, Not Implementation](../pstack-ko/skills/principle-test-behavior-not-implementation/SKILL.md)**
- 언제: 테스트를 쓰거나 고치거나 남길지 정할 때
- 무엇을: 상상 속 수정 두 개로 판단. 동작을 깨면 실패해야 하고, 내부만 바꾸면 통과해야 함. 둘 다 만족하는 것만 남김. 기댓값은 요구사항에서. 외부 서비스가 받는 것은 동작, 내부 헬퍼 호출은 아님
- 반례: `[추론]` 외부 계약이 곧 구현인 경우(직렬화 형식, 프로토콜). 원문도 "외부 서비스가 받는 것은 동작"이라고 해서 이 경우를 동작 쪽으로 분류

**[Explain the Number](../pstack-ko/skills/principle-explain-the-number/SKILL.md)**
- 언제: 측정 전, 그리고 측정한 숫자를 믿거나 보고하거나 행동하기 전
- 무엇을: 돌리기 전에 결정을 바꿀 결과와 잡음 하한을 적는다. "왜 두 배는 아닌가"로 제한 요인을 프로파일로 찾는다. 숫자가 대신 재고 있을 것들을 증거로 배제. 실행 횟수·편차·제한 요인을 숫자와 함께
- 반례: `[추론]` 사용자가 대략적인 감만 원할 때. `benchmark-checklist`가 이 경우를 "한 번 실행, 질문 4와 7만"으로 완화 `[원문]` [`skills/benchmark-checklist/SKILL.md`](../pstack-ko/skills/benchmark-checklist/SKILL.md)

### Delegation (2)

**[Guard the Context Window](../pstack-ko/skills/principle-guard-the-context-window/SKILL.md)**
- 언제: 컨텍스트가 찰 때(큰 출력, 긴 파일, 반복 읽기, 팬아웃 계획)
- 무엇을: 대량은 서브에이전트로, 메인에는 요약(description). 단계 크기와 범위 상한, 턴 예산, 장치 자체의 비용 계산(본문)
- 반례: 잘려 나간 문장 "매번 쓰는 건 별도 파일 말고 스킬 안에 인라인" `[히스토리]` `c10aa47`. 무조건 밖으로 빼는 게 아니라는 경계였음

**[Never Block on the Human](../pstack-ko/skills/principle-never-block-on-the-human/SKILL.md)**
- 언제: 되돌릴 수 있는 작업인데 "X를 할까요?"라고 묻고 싶을 때
- 무엇을: 진행하고, 보여 주고, 방향 수정은 사람에게. 문제는 기록하고 다음 회차에 고침. 제품 방향은 사람이 정하되 실행은 막히지 않음
- 반례: 되돌릴 수 없는 행동(force-push, 프로덕션 데이터 삭제, 외부 메시지)은 확인 필요 `[원문]`

### Meta (1)

**[Encode Lessons in Structure](../pstack-ko/skills/principle-encode-lessons-in-structure/SKILL.md)**
- 언제: 같은 지시를 두 번째로 쓰고 있을 때, 같은 교정이 반복될 때
- 무엇을: 글 대신 린트, 메타데이터 플래그, 런타임 검사, 스크립트로(description). 구조적 수정이 가능하면 그것만 쓴다. "지시는 증상이다"(본문 따름정리)
- 반례: 판단이 필요해 코드로 못 바꾸는 교훈. 그때는 지시를 눈에 띄게 하고 실패 예시를 더함 `[원문]`

## 원칙 × 사용처 매트릭스

`poteto-mode` 인덱스를 뺀 나머지 스킬·플레이북·에이전트에서 원칙을 이름으로 부르는 곳을 셌어요. kebab case(`principle-x`, `**x**`), 단어 경계가 있는 `x`, 인덱스의 Title Case 제목을 모두 잡았어요. 가이드 문서와 README는 뺐어요. 원칙 하위 스킬끼리의 참조는 셌어요.

| 원칙 | 수 | 부르는 곳 |
|---|---|---|
| [sequence-verifiable-units](../pstack-ko/skills/principle-sequence-verifiable-units/SKILL.md) | 8 | Feature, Perf issue, Hillclimb, Autonomous run, Bug fix, Multi-phase plan, Refactoring, figure-it-out |
| [prove-it-works](../pstack-ko/skills/principle-prove-it-works/SKILL.md) | 7 | Session pickup, Worktree cleanup, Hillclimb, Refactoring, poteto-help, arena, figure-it-out |
| [laziness-protocol](../pstack-ko/skills/principle-laziness-protocol/SKILL.md) | 6 | Feature, Prototype, Hillclimb, Refactoring, arena, figure-it-out |
| [encode-lessons-in-structure](../pstack-ko/skills/principle-encode-lessons-in-structure/SKILL.md) | 5 | Worktree cleanup, Authoring a skill, show-me-your-work, no-prose, figure-it-out |
| [guard-the-context-window](../pstack-ko/skills/principle-guard-the-context-window/SKILL.md) | 5 | Session pickup, Runtime forensics, Trace forensics, Worktree cleanup, Hillclimb |
| [separate-before-serializing-shared-state](../pstack-ko/skills/principle-separate-before-serializing-shared-state/SKILL.md) | 5 | Feature, Visual parity, Hillclimb, arena, figure-it-out |
| [redesign-from-first-principles](../pstack-ko/skills/principle-redesign-from-first-principles/SKILL.md) | 3 | Refactoring, arena, no-comments |
| [boundary-discipline](../pstack-ko/skills/principle-boundary-discipline/SKILL.md) | 2 | typescript-best-practices (+ references/patterns) |
| [build-the-lever](../pstack-ko/skills/principle-build-the-lever/SKILL.md) | 2 | Worktree cleanup, Hillclimb |
| [foundational-thinking](../pstack-ko/skills/principle-foundational-thinking/SKILL.md) | 2 | Refactoring, figure-it-out |
| [model-the-domain](../pstack-ko/skills/principle-model-the-domain/SKILL.md) | 2 | Feature, Refactoring |
| [type-system-discipline](../pstack-ko/skills/principle-type-system-discipline/SKILL.md) | 2 | typescript-best-practices (+ references/patterns) |
| [exhaust-the-design-space](../pstack-ko/skills/principle-exhaust-the-design-space/SKILL.md) | 1 | Prototype |
| [fix-root-causes](../pstack-ko/skills/principle-fix-root-causes/SKILL.md) | 1 | no-comments |
| [migrate-callers-then-delete-legacy-apis](../pstack-ko/skills/principle-migrate-callers-then-delete-legacy-apis/SKILL.md) | 1 | Refactoring |
| [minimize-reader-load](../pstack-ko/skills/principle-minimize-reader-load/SKILL.md) | 1 | Refactoring |
| [never-block-on-the-human](../pstack-ko/skills/principle-never-block-on-the-human/SKILL.md) | 1 | figure-it-out |
| [subtract-before-you-add](../pstack-ko/skills/principle-subtract-before-you-add/SKILL.md) | 1 | Refactoring |
| **[attack-the-premise](../pstack-ko/skills/principle-attack-the-premise/SKILL.md)** | **0** | |
| **[experience-first](../pstack-ko/skills/principle-experience-first/SKILL.md)** | **0** | |
| **[explain-the-number](../pstack-ko/skills/principle-explain-the-number/SKILL.md)** | **0** | |
| **[make-operations-idempotent](../pstack-ko/skills/principle-make-operations-idempotent/SKILL.md)** | **0** | |
| **[outcome-oriented-execution](../pstack-ko/skills/principle-outcome-oriented-execution/SKILL.md)** | **0** | |
| **[test-behavior-not-implementation](../pstack-ko/skills/principle-test-behavior-not-implementation/SKILL.md)** | **0** | |

`[원문]` 검색 스크립트 결과, 2026-12-05 `main` 기준

읽는 법:

- **Refactoring 플레이북이 원칙 허브예요.** 원칙 10개를 이름으로 불러요. 다른 플레이북은 많아야 4~5개예요. `[추론]` 동작을 바꾸지 않고 구조만 바꾸는 일은 "무엇이 좋은 구조인가"라는 판단이 전부라, 판단 기준인 원칙을 가장 많이 끌어 쓰는 것으로 보여요.
- **Verification 원칙 두 개가 가장 넓게 쓰여요.** sequence-verifiable-units와 prove-it-works. pstack의 중심이 "증명"이라는 README의 주장과 맞아요.
- **0인 원칙 6개**는 죽은 원칙이 아니에요. `poteto-mode` 인덱스는 항상 로드되니 모델이 상황을 보고 고를 수 있어요. 다만 어떤 플레이북도 이 원칙을 단계로 묶어 두지 않아서, 적용 여부가 전적으로 모델 판단이에요. `[추론]`
  - explain-the-number는 특이해요. 같은 내용의 `benchmark-checklist`를 Perf issue와 Hillclimb가 부르고, explain-the-number 본문도 benchmark-checklist를 링크해요. 그런데 거꾸로 부르는 곳은 없어요. 숫자 점검은 스킬이 맡고, 원칙은 인덱스에서 상기시키는 역할만 하는 셈이에요. `[추론]`
  - test-behavior-not-implementation은 `correct` 3단계("검사하는 동작이 깨져도 통과하는 테스트는 고치거나 지운다")와 `tdd` 3단계("현재 구현을 따라 하지 말고 의도한 동작을 담는다")가 같은 내용을 **이름 없이** 다시 써요. `[원문]` [`skills/correct/SKILL.md`](../pstack-ko/skills/correct/SKILL.md), [`skills/tdd/SKILL.md`](../pstack-ko/skills/tdd/SKILL.md) 원칙을 가리키지 않고 내용을 복사한 사례예요.
  - attack-the-premise는 Bug fix 2단계의 이분 탐색, Autonomous run 6단계의 "정체하면 접근을 바꾼다"와 맞닿는데 이름으로 이어져 있지 않아요. `[추론]`

## 원칙끼리의 충돌

| 쌍 | 부딪히는 지점 | 어디서 풀었나 |
|---|---|---|
| Exhaust the Design Space ↔ Laziness Protocol | 시안 2~3개 vs 가장 작은 변경 | Prototype 플레이북이 "Laziness의 '가장 작은 변경'과 검증 기준이 뒤집히는 유일한 플레이북"이라고 선언 `[원문]` [`playbooks/prototype.md:5`](../pstack-ko/skills/poteto-mode/playbooks/prototype.md#L5). figure-it-out은 "정해진 설계에 arena를 또 돌리는 건 과잉 설계(laziness-protocol)"라고 반대 방향 경계도 그음 `[원문]` [`skills/figure-it-out/SKILL.md`](../pstack-ko/skills/figure-it-out/SKILL.md) Phase B |
| Laziness Protocol ↔ arena 위임 (Feature) | 유효한 형태가 여럿이면 arena로 맡겨야 하는데 줄 수로는 손해 | "필수다. 이유를 대고 건너뛰는 탈출구는 없고, Laziness Protocol도 이것을 덮어쓰지 못한다(얻는 것은 줄 수가 아니라 리뷰 분리)" `[원문]` [`playbooks/feature.md:12`](../pstack-ko/skills/poteto-mode/playbooks/feature.md#L12) |
| Redesign from First Principles ↔ Laziness Protocol | 처음부터 다시 설계 vs 가장 작은 diff | Refactoring이 둘 다 부르면서 "재설계는 허용하되 밝히고 Feature로", "목표 형태에 닿는 가장 작은 변경"으로 역할을 나눔 `[원문]` [`playbooks/refactoring.md:5,10`](../pstack-ko/skills/poteto-mode/playbooks/refactoring.md#L5). Redesign 원문도 "생각은 전체로, 전달은 점진적으로"로 완충 `[원문]` |
| Outcome-Oriented Execution ↔ Sequence Verifiable Units | 계획된 중간 깨짐 허용 vs 단위마다 초록불 | 명시적으로 푼 곳 없음. `[추론]` Outcome 원문의 "손대는 영역에는 신호가 강한 검사를 유지"가 접점. "전체 시스템 초록"은 포기하되 "지금 단위의 검사 초록"은 지키는 식으로 읽으면 양립 |
| Never Block on the Human ↔ 묻기를 요구하는 곳 | 묻지 말고 진행 vs 멈추고 물어라 | Visual parity "기준선이 틀려 보이면 고치지 말고 멈춰서 묻는다" `[원문]` [`playbooks/visual-parity.md:6`](../pstack-ko/skills/poteto-mode/playbooks/visual-parity.md#L6). bugbot-triage의 `ask` (Phase 1 노트 참고). `[추론]` 둘 다 "되돌릴 수 있는 작업"이 아니라 "기준 자체를 바꾸는 일"로 분류하면 원칙의 예외(제품 방향은 사람이 정함)에 들어감 |
| Build the Lever ↔ Laziness Protocol | 도구를 만들면 diff가 커짐 | Build the Lever 원문이 "가장 작은 스크립트, 프레임워크는 절대 안 됨", "뻔한 수정 두어 개는 건너뜀"으로 스스로 상한을 둠 `[원문]` |
| Experience First ↔ Subtract Before You Add | 세부를 제대로(다듬기) vs 다듬기 전에 자르기 | 명시 없음. `[추론]` 순서로 풀림. 자르고(Subtract) 남은 적은 기능을 다듬음(Experience: "덜 출시하고 더 잘") |

### 충돌 해결 규칙은 어디에 있나

**일반 규칙은 없어요.** `poteto-mode`는 원칙 사이의 우선순위를 정하지 않아요. Non-negotiables도 원칙끼리의 서열을 말하지 않아요. `[원문]` [`SKILL.md:13-72`](../pstack-ko/skills/poteto-mode/SKILL.md#L13-L72)

대신 충돌은 **플레이북이 그 자리에서** 풀어요. Prototype은 Laziness를 끄고, Feature는 arena를 Laziness보다 위에 두고, Refactoring은 Redesign을 Feature로 보내요. 원칙은 "무엇이 좋은가"를, 플레이북은 "이 작업에서 어느 좋음이 이기나"를 정하는 분업이에요. `[추론]`

빈틈은 플레이북 밖이에요. figure-it-out으로 간 작업이나, 0인 원칙 6개처럼 어떤 플레이북도 묶지 않은 원칙이 부딪히면 해결 규칙이 없어요. `[추론]`

## 확인 질문

### 충돌하는 원칙 쌍이 있을 때 어느 쪽이 이기는가? 그 규칙은 어디에 쓰여 있나?

일반 규칙은 없고, 플레이북마다 그 자리에 쓰여 있어요. 위 표의 "어디서 풀었나" 열이 전부예요. 가장 강하게 쓰인 건 Feature의 "Laziness Protocol도 이것을 덮어쓰지 못한다"예요([`playbooks/feature.md:12`](../pstack-ko/skills/poteto-mode/playbooks/feature.md#L12)). 원칙이 다른 원칙을 이긴다고 이름까지 밝힌 유일한 문장이에요.

### `encode-lessons-in-structure`를 pstack 스스로는 얼마나 지키고 있나?

**지키는 곳**

| 사례 | 무엇을 코드로 바꿨나 | 근거 |
|---|---|---|
| 스킬 폴더 이름 = `name` | 생성기가 검사, 어기면 실패 | `[원문]` [`scripts/generate-pstack-harness-trees.mjs:93-97`](../scripts/generate-pstack-harness-trees.mjs#L93-L97) |
| 문서의 개수 주장 | [`check-pstack-docs.mjs`](../scripts/check-pstack-docs.mjs)가 "24 principles" 같은 문구를 실제 개수와 대조 | `[원문]` [`scripts/check-pstack-docs.mjs:24,78`](../scripts/check-pstack-docs.mjs#L24) |
| Cursor 용어의 하네스 대응 | 생성기가 용어를 찾으면 어댑터에 대응 행이 있는지 검사 | `[원문]` [`scripts/generate-pstack-harness-trees.mjs:28-51,99-102`](../scripts/generate-pstack-harness-trees.mjs#L28-L51) |
| worktree 경로 | 손으로 치지 말고 `git worktree list`에서 읽는 `worktree-audit.sh` (플레이북이 이 원칙을 직접 인용) | `[원문]` [`playbooks/worktree-cleanup.md:3`](../pstack-ko/skills/poteto-mode/playbooks/worktree-cleanup.md#L3) |
| 결정 로그 형식 | `show-me-your-work`의 `scripts/log.sh`가 타임스탬프, 헤더, 탭 제거, 수식 주입 방지를 처리 | `[원문]` [`skills/show-me-your-work/SKILL.md`](../pstack-ko/skills/show-me-your-work/SKILL.md) |
| PR 감시 | `watch-pr` 스크립트 | `[원문]` [`playbooks/babysit.md`](../pstack-ko/skills/poteto-mode/playbooks/babysit.md), [`playbooks/shipping.md`](../pstack-ko/skills/poteto-mode/playbooks/shipping.md) |

**어기는 곳**

- **같은 지시가 18번 반복돼요.** "서브에이전트마다 일에 맞는 추론 수준을 Subagents 섹션에 따라 고른다"가 18개 파일에 거의 같은 문장으로 있어요. `[원문]` `grep -rc "per the Subagents section"` 결과 원칙이 말하는 "같은 지시를 두 번째로 쓰는" 상황이 18번이에요.
- **"`~/.cursor/projects/*/`를 glob으로 훑지 마라"가 4개 파일에 반복돼요** (Session pickup, Eval, automate-me, show-me-your-work). `[원문]` 경로 검사 스크립트나 공용 헬퍼가 없어요.
- **핵심 규칙 대부분이 문장이에요.** Phase 1 노트의 결론과 같아요.

`[추론]` 이 반복이 원칙 위반인지는 애매해요. 원칙 본문이 "판단이 필요해서 코드로 못 바꾸면 지시를 눈에 띄게 하라"고 하니, 스킬마다 반복하는 건 "눈에 띄게"의 한 방법일 수 있어요. 각 스킬은 따로 로드되니 공용 문서를 가리키면 읽기가 하나 더 늘어나요. 잘려 나간 Guard the Context Window 문장("매번 쓰는 건 인라인")이 이 선택을 정당화했었어요. `[히스토리]` `c10aa47` 반대로 glob 금지는 판단이 아니라 기계적 규칙이라 스크립트로 바꿀 수 있는 쪽이에요.

### 원칙 24개를 보지 않고 그룹별로 말할 수 있나 (완료 기준)

| 그룹 | 수 | 원칙 | 한 줄 성격 |
|---|---|---|---|
| Core | 10 | Laziness, Foundational, Redesign, Attack the Premise, Subtract, Reader Load, Outcome, Experience, Design Space, Lever | 무엇을 얼마나 만들지 |
| Architecture | 6 | Domain, Boundary, Type System, Idempotent, Migrate Callers, Separate Shared State | 코드의 형태 |
| Verification | 5 | Prove It Works, Root Causes, Verifiable Units, Test Behavior, Explain the Number | 됐다는 걸 어떻게 아나 |
| Delegation | 2 | Context Window, Never Block | 에이전트를 어떻게 굴리나 |
| Meta | 1 | Encode Lessons | 교훈을 어디에 남기나 |

## Phase 3로 넘길 질문

- 플레이북마다 부르는 원칙과 실제 단계가 맞나? 예를 들어 Bug fix는 Fix Root Causes를 이름으로 부르지 않는데, 단계 자체가 그 원칙을 풀어 쓴 것인가?
- 원칙이 0인 6개 중, 이름으로 묶으면 좋을 플레이북이 있나? (Attack the Premise ↔ Bug fix, Make Operations Idempotent ↔ Autopilot-full, Explain the Number ↔ Eval)
- Outcome-Oriented와 Verifiable Units의 충돌을 Multi-phase plan은 어떻게 다루나? 둘 다 "단계"를 다루는 플레이북이에요.
