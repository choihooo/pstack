---
name: statechart
description: "TLA+ 모델을 TLC로, 또는 Lean 4 증명을 검사하고 Mermaid로 그린다. TLA+는 가장 짧은 버그 경로를, Lean 4는 평이한 말로 된 보조정리 그래프, 증명 트리, 빈틈, 실패하는 단계, 네이티브 코드, 커스텀 공리를 보고한다. /statechart에 쓴다."
disable-model-invocation: true
---

# Statechart

TLA+ 시스템이 상태 사이를 어떻게 움직이는지, 또는 Lean 4 증명이 어떻게 동작하는지를 운영자의 말로 그린다.

## 실행

`scripts/statechart`는 Node 22.18~22.x, Node 23.6 이상, Bun 1.1.5 이상, Deno 2.0 이상으로 `scripts/statechart.ts`를 돌린다. 네이티브 Windows에서는 Node 22.18~22.x 또는 Node 23.6 이상으로 `node --disable-warning=ExperimentalWarning <skill dir>/scripts/statechart.ts`를 돌린다. 첫 번째 위치 인자가 TLA+ 모드와 Lean 4 모드를 고른다. 두 모드 모두 `--out DIR`은 새것이거나 비어 있어야 한다.

### TLA+ 모델

저장소 밖의 임시 폴더에서 작업하고, TLA+ 스펙과 설정을 쓰고, 이렇게 돌린다:

```sh
<skill dir>/scripts/statechart SPEC.tla [--config FILE] [--view FILE] [--out DIR]
```

첫 TLA+ 실행은 mise로 TLC와 Java를 설치하고 네트워크 접근이 필요하다. `--tactics`는 `.lean` 파일에만 적용되고 `.tla` 입력에서는 2로 종료한다.

### Lean 4 증명

Lean `v4.34.1`에 고정된 `.lean` 파일, 또는 `lean-toolchain`이 없는 단독 `.lean` 파일에 대해 돌린다:

```sh
<skill dir>/scripts/statechart FILE.lean THEOREM [--view FILE] [--tactics] [--out DIR]
```

- `THEOREM`은 `FILE.lean` 안의 전체 선언 이름이나 유일한 점 구분 접미사를 받는다. unsafe 선언과 정리가 아닌 정의는 2로 종료한다.
- 차트가 체크아웃 밖에 머물도록 `--out`은 저장소 밖의 임시 폴더를 가리킨다. `--out`이 없으면 출력은 `FILE.lean` 옆의 `<short-theorem>-proof`로 간다.
- `--view FILE`은 `lemmas.mmd`와 `proof.mmd`에 평이한 말로 된 view 모듈을 적용한다.
- `--tactics`는 `proof.mmd` 상자 안에 원본 Lean tactic 줄을 보여 준다.
- `--config`는 TLA+ 스펙에만 적용되고 `.lean` 입력에서는 2로 종료한다.
- 툴체인 탐색은 `LEAN_SYSROOT`, 그다음 패키지 루트에서 `PATH`의 `lean`과 `lake`, 그다음 `v4.34.1`로 고정된 `mise` `http:lean` 설치를 확인한다. 찾은 모든 바이너리는 `v4.34.1`을 보고해야 한다. 다른 고정이나 버전은 2로 종료한다.
- Lake 패키지에서 돌리면 제자리에서 `lake setup-file`을 호출한다. `lake setup-file`은 gitignore된 `.lake/` 폴더를 쓰고, 패키지에 `lake-manifest.json`이 없으면 만들 수 있다. `.lake/`가 체크아웃 밖에 머물도록 먼저 Lake 패키지를 임시 폴더로 복사한다.

## TLA+ 흐름

### 스펙 쓰기

- 운영자가 동의한 규칙마다 `INVARIANT`로 쓴다. 규칙은 화면, 결과, 저장된 값, 메시지를 검사할 수 있다. 규칙에 필요한 변수는 더하고, 성립시키려고 규칙을 약하게 하지 않는다.
- `Next`는 `YouPressPlay \/ YouPressStop`처럼 행동들의 논리합으로 쓴다. 그러지 않으면 TLC가 모든 단계를 `Next`라고 부른다.
- 나가는 단계가 없는 상태는 유효한 최종 상태라도 `NoDeadlock`을 깬다. `INVARIANT`나 `PROPERTY`가 이미 `NoDeadlock`을 쓰고 있으면 규칙 이름은 `CHECK_DEADLOCK`이다. `Done == phase \in {"paid", "failed"} /\ UNCHANGED vars`처럼 아무것도 하지 않는 최종 상태 행동을 `Next`에 더하고, `step()`에서 라벨을 붙인다.

### TLA+ 차트 고르기

운영자의 상태 라벨, 화살표 라벨, 단계, 색, 제목은 `--view FILE` 모듈에 둔다. 그 모듈의 `state(vars)` export가 차트 형태를 고른다:

- 문자열은 평평한 차트를 그린다: `export const state = (v) => (v.paid ? "Paid" : "Paying");`
- 배열은 부모 상태를 그린다: `export const state = (v) => v.main.split(".");`
- 객체는 키마다 병렬 영역 하나를 그린다: `export const state = (v) => ({ Playback: v.playback, Volume: v.volume });`

상태에는 변수 이름 없이 운영자가 보거나 신경 쓰는 것으로 라벨을 붙인다. 예를 들면 "결제 중"이나 "임대 보유, 쓰기 대기". `vars`에서 TLA+ 시퀀스는 1부터 키가 붙은 객체라서 `v.pc[1]`이 `pc[1]`이다. 집합은 배열이다.

`step(action, from, to)`를 export해서 TLC 행동 이름과 전후 `vars`로 화살표에 라벨을 붙인다. 코드나 TLA+ 행동 이름 없이 운영자가 보는 일어난 일을 쓴다. 예를 들면 "재생을 누른다", "연결이 실패한다". 두 행동이 같은 차트 전이를 만들면 같은 라벨을 줘서 화살표 하나를 공유하게 한다.

단계에 조건이 필요하면 운영자의 말로 대괄호 안에 덧붙인다. 예를 들면 `재생을 누른다 [파일을 불러오는 동안]`. 영역 차트에서는 다른 영역에 대한 대괄호는 뺀다. 명령이 `[when Offline]` 같은 다른 영역 조건을 자동으로 더하고, 직접 쓴 대괄호가 그것을 덮어쓴다. 라벨이 없는 값이 도착 상태를 정하면 라벨에 결과를 밝힌다. 예를 들면 "명단 읽기가 실패한다".

view는 선택 속성 세 개를 더 export할 수 있다:

- `group(vars)`는 단계 이름을 돌려준다. 차트 상태의 모델 상태들이 서로 다른 그룹에 속하면 그 차트 상태는 색을 받지 않는다.
- `colors`는 그룹 이름마다 `blue`, `orange`, `purple`, `yellow`, `teal`, `tan`, `pink` 중 하나를 대응시킨다.
- `title`은 차트 제목을 정한다.

`state()`, `group()`, `step()`은 인자에만 의존하게 한다. 명령은 모델 상태마다 `state()`와 `group()`을 많아야 한 번, 단계마다 `step()`을 많아야 한 번 부르고, 그 답을 차트와 `report.md` 양쪽에 재사용한다.

차트는 한 상태 라벨 안에 머무는 단계를 뺀다. 운영자가 그런 단계를 봐야 하면 라벨을 쪼갠다.

화살표는 20개 이하를 목표로 한다. 먼저 `state()` 라벨을 거칠게 한다. 비슷하게 동작하는 값은 합치고, 반환이 아무것도 바꾸지 않는 진행 중 호출처럼 운영자에게 필요 없는 세부는 뺀다. 버그 경로의 모든 상태와 모든 표시는 남긴다. `breaks` 상태를 `mayBreak`로 바꾸거나 서로 다른 규칙을 깨는 상태를 합치지 않는다. 그래도 차트가 복잡하면, 전역 초기화나 중복 화살표처럼 필요 없는 단계에 대해 `step()`에서 `null`을 돌려준다. 단계를 숨길 때는 네 규칙을 따른다:

- 모든 차트 상태가 시작 상태에서 화살표로 닿을 수 있게 둔다.
- 모델에서 단계를 밟을 수 있는 모든 차트 상태에서 나가는 화살표를 최소 하나 남긴다.
- 화살표 뒤의 단계는 전부 숨기거나 하나도 숨기지 않아서, 그 조건을 좁히지 않는다.
- 숨긴 단계는 넘길 때 나열한다.

### TLA+ 보고서 읽기

- 그 뒤의 모든 모델 상태가 규칙을 깨면 상태는 `breaks`를, 일부만 깨면 `mayBreak`를 받는다. 범례는 표시마다 깨진 규칙을 나열하고 여러 규칙을 표시 하나에 합치니, 넘길 때 어느 상태가 어느 규칙을 깨는지 밝힌다. 영역 차트에서는 그 상태를 포함하는 영역 상태의 모든 조합이 규칙을 깰 수 있을 때 그 상태가 표시를 받는다. 어떤 조합이 규칙을 깰 수 있는데 그 상태 중 어느 것도 표시가 없으면, 그 조합의 모든 상태가 표시를 받는다.
- TLC는 깨진 상태 너머까지 탐색하니, 차트에는 버그 이후 상태가 들어가고 한계가 없는 모델은 영원히 돌 수 있다. 상수를 작게 두거나 `CONSTRAINT`를 더한다.
- `VIEW`나 `SYMMETRY`가 있으면 TLC는 동등한 상태를 대표 하나로 접는다. 화살표가 단계가 도달한 상태 대신 그 대표를 가리킬 수 있고, 그럴 때 `report.md`에 적힌다.
- TLC는 `CONSTRAINT`나 `ACTION_CONSTRAINT` 너머의 상태에서도 규칙을 검사하지만, 그것들을 탐색하거나 교착을 검사하지는 않는다. 차트는 가장 짧은 버그 경로가 거기서 끝날 때만 한계 너머 상태를 그리고, `report.md`가 그 경로를 준다. TLC는 다른 경로가 다음 상태에 닿더라도 `ACTION_CONSTRAINT`가 제외한 단계 뒤에서도 규칙을 검사한다. 차트는 가장 짧은 버그 경로가 그것으로 끝날 때만 제외된 단계를 그린다.
- 명령은 적힌 그대로의 설정으로 워커 하나로 TLC를 돌린다. 규칙이 깨지면 그 규칙을 빼고 깨지는 규칙이 없을 때까지 TLC를 다시 돌린다. 첫 깨짐 이후의 재실행은 서로 다른 상태 100,000개에서 멈춘다. 재실행이 그 상한에 닿거나 오류로 멈추면 `report.md`가 건너뛴 규칙을 "Rules not checked" 아래에 나열하고 차트는 그것들을 표시하지 않는다. 그 규칙들은 성립할 수도 깨질 수도 있다. 검사하려면 깨진 규칙을 설정에서 빼거나 모델을 줄인다. 상한 모듈이 TLC의 변수 순서를 바꾸므로, `PROPERTY` 재실행은 다른 반례를 돌려줄 수 있다.
- `tlc.out`은 적힌 그대로의 설정에 대한 TLC 출력을 담는다. 차트가 깨진 규칙의 버그 경로를 빼면, `tlc-RULE.out`이 그것을 찾은 실행의 출력을 담는다. Java가 `-XX:+UseParallelGC`로 돌고 TLC가 첫 경고를 반복하면, TLC가 `-tool` 출력에서 중복을 빼기 때문에 `tlc.out`은 그 경고를 한 번만 기록한다.

## Lean 4 흐름

한 번의 실행은 `FILE.lean`을 한 번 정교화하고 `--out`에 파일을 최대 네 개 쓴다:

- `lemmas.mmd`는 정리 의존성 `flowchart TD`를 그리고, 노드는 60개로 제한된다. 보조정리마다 짧은 이름 위에 docstring 요약을 단어나 절 경계에서 잘라 앞세우고, 범례에는 `Arrows mean uses`가 적힌다. 실선은 컴파일러 보조 정의만 건넌다. 점선 `via def`는 사용자 정의, opaque, inductive를 건넌다. 굵은 선은 증명되지 않은 가장 짧은 경로를 따라간다.
- `proof.mmd`는 정리에 tactic 단계가 있을 때 증명 트리 `flowchart TD`를 그리고, 블록은 40개로 제한된다. 상자는 타입과 binder 머리말을 빼고, 중첩된 분할에서 `mp.` 같은 반복되는 부모 접두사를 걷어 낸다. 표준 Lean case 태그 `mp`, `mpr`, `inl`, `inr`, `zero`, `succ`, `nil`, `cons`, `true`, `false`를 평이한 영어로 옮긴다. `--tactics`가 없으면 상자는 원본 tactic 스크립트를 빼고 주장, 새 지역 가정, 호출한 보조정리, 결과를 보여 준다: `Proven`, `Unproven gap (sorry)`, `Failing step`, `Open goal`, `Depends on unproven gap`.
- `report.md`는 감사 판정, 증명되지 않은 가장 짧은 경로, 전체 공리 목록, 블록마다 잘리지 않은 가설·목표·tactic 스크립트, 보조정리 진술, 대상 정리로 범위를 좁힌 Lean 진단을 나열한다.
- `facts.json`은 `scripts/lean/Extract.lean`이 만든 `format: 1` JSON을 저장한다.

### Lean 4 view 쓰기

평이한 말로 된 제목, 주장 요약, 그룹 이름, 분기 설명은 `--view FILE` 모듈에 둔다:

- `title`은 문자열이나 `{ lemmas?: string, proof?: string }`이다.
- `lemma(info)`는 평이한 말로 된 문자열, `{ label, group?, hide? }`, 깨끗한 보조 보조정리를 숨기는 `null`, 또는 `undefined`를 돌려준다.
- `group(info)`는 원본 모듈 이름을 대신할 평이한 말로 된 서브그래프 제목, `null`, 또는 `undefined`를 돌려준다.
- `branch(info)`는 증명 트리 노드에 대해 평이한 말로 된 문자열이나 `{ label, detail? }`를 돌려준다. `info`에는 `"root"`, `"root.0"` 같은 안정적인 `id` 값과 함께 `goal`, `newHyps`, `tactics`, `lemmas`, `status`, `caseTag`, `rawCaseTag`, `depth`, `isRoot`, `isLeaf`, `times`가 담긴다. `times > 1`이 목표가 다른 분기들을 접으면 `info.goal`은 `""`이고 `info.newHyps`는 비어 있다.
- `caseLabel(tag, info)`는 분할 분기에 대해 평이한 말로 된 간선 라벨이나 `undefined`를 돌려준다.

컴파일러는 건전성 규칙 세 가지를 강제한다:

- view는 대상 정리, `sorry`나 실패하는 단계가 있는 노드, 커스텀 공리, 네이티브 계산 노드, 증명되지 않은 빈틈이나 공리에 의존하는 보조정리를 절대 숨길 수 없다. view가 그중 하나를 숨기려 하면 명령은 2로 종료한다.
- view는 신뢰 등급을 바꾸거나 증명되지 않은 분기를 초록으로 바꿀 수 없다. 상태 등급, 빨강이나 주황 모양, 굵은 선, 신뢰 배지는 항상 Lean 사실에서 온다.
- view가 깨끗한 보조 보조정리를 숨기면, 컴파일러는 그것을 건너 전이적 의존 간선을 잇고, `checkAxioms`가 계속 `Lean.collectAxioms`와 일치하도록 모든 공리를 보존하고, 숨긴 개수를 차트 범례와 `report.md`에 기록한다.

### 종료 코드와 신뢰 경계

- 종료 `0`은 많아야 `propext`, `Classical.choice`, `Quot.sound`를 쓰는 닫힌 증명이라는 뜻이다.
- 종료 `1`은 감사 발견이라는 뜻이다: `sorry`, 대상 정리의 실패하는 단계, 열린 목표, `native_decide`나 `Lean.ofReduceBool` 같은 검사되지 않은 네이티브 코드, 커스텀 공리.
- 종료 `2`는 잘못된 인자, 잘못된 `--view` export나 건전성 위반, 지원하지 않는 Lean 고정, `module` 헤더 파일, 없거나 모호한 정리, `checkAxioms`나 `checkTree` 불변 조건 실패라는 뜻이다.
- 종료 `130`이나 `143`은 `SIGINT`나 `SIGTERM`이 실행을 멈추고, 워커 프로세스 그룹을 죽이고, 아무것도 쓰지 않았다는 뜻이다.

tactic 추출은 패키지 코드를 정교화하므로, Lean 차트는 증명을 설명할 뿐 단독 빌드나 공리 검증 게이트를 대신하지 않는다.

## 차트 보여 주기

TLA+는 `chart.mmd`를, Lean 4는 `lemmas.mmd`를 먼저 보여 주고 `proof.mmd`를 선택적인 상세 보기로, `mermaid` 코드 블록으로 보여 준다.

TLA+의 차트 예산은 적힌 그대로의 설정에서 TLC가 센 상태 500개다. 500개를 넘으면 명령은 버그 경로만 그리고, 깨지는 규칙이 없으면 `chart.mmd`를 쓰지 않는다. 그래도 규칙마다 검사하고, `report.md`가 상태 수와 버그 경로마다 준다. 그래프 전체를 그리려면 모델을 줄인다.

운영자가 이미지를 요청하거나 차트가 너무 커서 텍스트로 읽을 수 없으면 `references/render.md`에 따라 Pele로 차트를 렌더링한다. 운영자가 요청하지 않으면 다른 렌더러를 쓰지 않는다.

## 넘기기

운영자에게 차트마다, 그 Mermaid 텍스트, 새 `--out` 폴더로 파일을 다시 생성하는 명령을 준다.

- TLA+라면 버그마다 한 줄로 규칙, 그 규칙에 대한 운영자의 문장, `report.md`의 번호 매긴 경로를 더한다. 모델이 빼놓은 것과 `--view`가 숨긴 단계를 밝힌다.
- Lean 4라면 평이한 말로 된 보조정리 차트 `lemmas.mmd`로 시작하고 `proof.mmd`를 선택적인 상세 보기로 넣는다. `report.md`의 증명되지 않은 경로마다와 종료 판정을 나열하고, `--view`가 숨긴 보조 보조정리를 적는다.

TLA+ 모델이 코드를 설명한다면, 버그 경로마다 실제 코드에 대해 행동 하나당 단계 하나로 테스트나 라이브 재현으로 재생한다. 버그가 일어나지 않으면, 달리 증명하기 전까지 모델이 틀렸다고 본다.
