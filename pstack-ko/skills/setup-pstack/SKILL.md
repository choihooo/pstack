---
name: setup-pstack
description: pstack이 역할마다 어떤 모델을 어떤 추론 예산으로 쓸지 설정한다. 쓸 수 있는 모델을 감지하고, 스킬 기본값을 덮어쓰는 항상 적용 규칙을 쓴다. /setup-pstack, 'pstack 모델 설정', 'pstack 예산', 또는 pstack의 모델 선택을 바꿀 때 쓴다.
---

# Setup pstack

pstack의 역할별 모델을 정하는 항상 적용 규칙 `~/.cursor/rules/pstack-models.mdc`를 쓴다.

## 단계

### 1. 쓸 수 있는 모델 감지

이 세션에서 `Task` 서브에이전트에 넘길 수 있는 모델 슬러그를 나열한다. 그것이 믿을 만한 출처다. Cursor가 사용자에게 허용된 모델을 나열하는 models API나 CLI도 제공하면, 빠짐없게 그것을 쓴다. 아무것도 감지하지 못하면 사용자에게 접근 가능한 슬러그를 붙여 넣어 달라고 한다. 쓸 수 있다고 확인하지 않은 실제 슬러그는 절대 쓰지 않는다. 별칭 `inherit-parent`와 `auto`는 감지된 슬러그가 아니어도 항상 유효하다.

### 2. 현재 상태 불러오기

기본 역할-모델 대응은 아래 5단계에 보인 규칙 형태다. `~/.cursor/rules/pstack-models.mdc`가 이미 있으면 읽고, 그 `# budget` 줄과 역할 값을 현재 선택으로 본다. 없으면 그 기본값에서 시작한다. 역할이 5단계에 없는 줄(`hardest tasks`, `architect runners`, `reflect tooling`, `why investigators` 등)은 은퇴한 역할에서 온 것이다. 뺀다.

예전 기본값은 패널 자리에 다른 Gemini 모델을, 그다음 `gemini-4-neon-high`를 뒀다. 그러니 어떤 규칙이든 패널 역할(`arena runners`, `arena cross-judge pool`, `interrogate reviewers`)에 있는 `gemini-4-neon-high` 항목, 또는 `gemini-4-neon-*`이 아닌 `gemini-4-*` 항목은 옛 기본값이다. 각각 `gemini-4-neon-xhigh`가 된다. 다른 수준의 Gemini 4 Neon 항목은 사용자의 선택이니 그대로 둔다. 어떤 항목을 바꿨는지 사용자에게 말한다.

`# defaults: 3` 줄이 없는 규칙은 예전 설정에서 온 것이다. 그 설정은 모든 역할의 줄을 썼으므로 값 일부는 선택이 아니라 옛 기본값이다. 3단계 전에 다음 값을 바꾼다:

- 순서와 상관없이 `claude-fable-*` 항목 하나, `claude-opus-*` 항목 하나, `gemini-*` 항목 하나로만 된 `arena cross-judge pool` 목록은 그 역할의 5단계 목록을 받는다. Fable과 Opus는 같은 벤더라서, Fable 항목은 Opus 항목도 심사할 수 있는 곳에서만 심사할 수 있었다.
- `# budget: unlimited` 줄은 `large`가 된다. `xhigh`를 넘는 역할은 없기 때문이다.
- 규칙에 `# defaults: 2` 줄도 없으면, 옛 슬러그는 `grok-*`에 맞는 것이다. `feature, refactoring`, `bug-fix`, `perf-issue`, `hillclimb`, `swarm workers`에 있는 옛 슬러그는 그 역할의 5단계 기본값을 받는다. 패널 역할(`arena runners`, `arena cross-judge pool`, `interrogate reviewers`)에서 순서와 상관없이 `claude-opus-*` 항목 하나와 옛 슬러그 하나로만 된 목록은 그 역할의 5단계 목록을 받는다. 그 밖의 목록에서는 옛 슬러그마다 `claude-opus-5-5-high-fast`가 된다.

다른 모든 값은 사용자의 선택이니 그대로 둔다. 다른 역할의 옛 슬러그와 모든 `inherit-parent`, `auto` 값도 포함한다. 어떤 값을 바꿨는지 사용자에게 말한다.

### 3. 예산, 대응, 확인

**(a) 예산을 묻는다.** 자유 입력보다 AskQuestion을 쓴다. 이 세 선택지를 정확히 이 라벨로 주고, 규칙에 현재 예산이 기록돼 있으면 그것을 밝힌다. 규칙이 없으면 `large`가 스킬 기본값과 같다고 말한다.

- `large — xhigh reasoning`
- `medium — high reasoning`
- `small — medium reasoning`

**(b) 적용한다.** 스킬 기본값으로 작업 표를 만들고, 다시 돌릴 때는 계열, 목록, 별칭(`inherit-parent`, `auto`)을 바꾼 역할을 유지한다. 계열은 `/arena` 스킬의 Phase A가 정의한 것이라 Fable은 자기 계열이다. 역할마다 목표 노력 수준이 있다. 기본값의 노력 수준을 예산만큼 옮긴 것이다. `large`는 그대로, `medium`은 한 단계 내리고, `small`은 두 단계 내린다. 사다리는 `xhigh` > `high` > `medium` > `low`다. `xhigh`를 넘는 역할은 없고, 사다리 맨 아래의 목표는 거기 머문다. 대부분의 기본값은 `xhigh`이고, 예산 라벨마다 그것들이 어디에 떨어지는지 밝힌다. 역할의 모든 실제 슬러그(패널 항목 포함)의 노력 토큰을 역할의 목표로 정한다. 노력 토큰은 마지막 토큰, 또는 끝의 `fast` 바로 앞 토큰이다. 결과가 감지된 슬러그가 아니면 같은 계열에서 목표 이하로 노력 수준이 가장 높은 감지된 슬러그를 쓰고, 없으면 그 역할을 선택이 필요하다고 표시한다. `inherit-parent`와 `auto`는 바뀌지 않는다. 그래서 `medium`은 `claude-opus-5-5-xhigh-fast`를 `claude-opus-5-5-high-fast`로, `claude-opus-5-5-high-fast`를 `claude-opus-5-5-medium-fast`로 바꾸고, `small`은 그것들을 `claude-opus-5-5-medium-fast`와 `claude-opus-5-5-low-fast`로 바꾼다. Opus 5.5는 항상 `-fast` 슬러그로 돌리니 모든 Opus 5.5 값은 `-fast`로 끝난다. Fable 5.2와 Gemini는 fast 슬러그가 없으니 절대 쓰지 않는다. Gemini 4 Neon 슬러그는 `low`부터 `xhigh`까지이고 `max`나 `fast` 슬러그가 없으니, 그 자리는 최상위 슬러그인 `gemini-4-neon-xhigh`로 돈다. 패널 역할의 Gemini 4 Neon 항목은 자기 목표(`xhigh`를 예산만큼 옮긴 것)를 받으니, `large`는 `gemini-4-neon-xhigh`를 유지하고, `medium`은 `gemini-4-neon-high`를, `small`은 `gemini-4-neon-medium`을 쓴다.

**(c) 역할을 보여 주고 확인한다.** 모든 역할을 모델과 함께 보여 주고, 감지된 집합에 없는 실제 슬러그는 선택이 필요하다고 표시한다. 2단계에서 뺀 줄도 모두 나열한다. 그대로 받아들일지 특정 역할을 바꿀지 묻고, 선택지로 `xhigh` 이하의 감지된 모델과 `inherit-parent`, `auto`(둘 다 이 역할이 부모 채팅 모델로 돈다는 뜻이다. Auto 사용자가 Auto에 머무는 방법이다)를 준다. 자유 입력보다 AskQuestion을 쓴다. 패널 역할(arena runners, interrogate reviewers)의 값은 목록이고, 별칭 항목을 포함해 항목마다 서브에이전트 하나가 도니, 목록 길이가 개수를 정한다. `arena cross-judge pool`도 목록이지만 Arena는 심사자 하나만 돌린다. 부모와 다른 벤더의 값만 목록 순서대로 시도하니, 선호 순으로 정렬한다. Fable과 다른 Claude 모델은 같은 벤더다. `inherit-parent`나 `auto` 값은 절대 심사하지 않는다. `swarm workers`는 경주나 비교가 갈래마다 다른 모델을 배정하지 않는 한 모든 워커의 기본 모델이다.

### 4. 검증

쓰는 모든 실제 슬러그는 감지된 집합에 있고 `xhigh` 이하여야 한다. `inherit-parent`와 `auto`는 항상 통과한다. 고른 실제 슬러그를 쓸 수 없으면 멈추고 다시 묻는다.

### 5. 규칙 쓰기

`~/.cursor/rules/pstack-models.mdc`를 `alwaysApply: true`, `# defaults: 3` 줄, 고른 라벨과 그 라벨이 밝히는 노력 수준을 담은 `# budget` 줄, poteto-mode가 쓰는 것과 같은 라벨로 역할마다 한 줄로 쓴다. 다시 돌려도 멱등이 되도록 파일 전체를 덮어쓴다. 형태:

```
---
description: pstack per-role model choices (overrides skill defaults)
alwaysApply: true
---
# pstack model configuration. One line per role. Delete a line to fall back to the skill default.
# `inherit-parent` or `auto` as a value: the role runs on the parent chat model (omit Task `model` and spawn `generalPurpose`). Alias entries in a panel list still count toward its fan-out.
# defaults: 3
# budget: large (xhigh)
feature, refactoring: claude-opus-5-5-xhigh-fast
bug-fix: claude-opus-5-5-xhigh-fast
perf-issue: claude-opus-5-5-xhigh-fast
hillclimb: claude-opus-5-5-xhigh-fast
judgment and prose: claude-opus-5-5-xhigh-fast
arena runners: claude-fable-5-2-high, claude-opus-5-5-high-fast, gemini-4-neon-xhigh
arena cross-judge pool: claude-opus-5-5-high-fast, gemini-4-neon-xhigh
swarm workers: claude-opus-5-5-high-fast
interrogate reviewers: claude-fable-5-2-high, claude-opus-5-5-high-fast, gemini-4-neon-xhigh
```

### 6. 확인

규칙을 썼고 새 세션부터 적용된다고 사용자에게 말한다. 이 스킬을 다시 돌리면 갱신된다.

### 7. 검증 스킬 제안 (선택)

프로젝트에 증명을 위해 실제 앱을 조작할 방법(`verify-*` 스킬이나 기존 하네스)이 있는지 확인한다. 없으면 한 번 제안한다: "에이전트가 사용자처럼 앱을 조작해서 변경이 동작함을 증명할 수 있도록 프로젝트 로컬 검증 스킬을 만들까요? /create-verification-skill로 만들 수 있어요." 좋다고 하면 `/create-verification-skill`을 호출한다 (pstack이 설치된 곳 어디서든 풀린다: 워크스페이스, 사용자, 플러그인). 싫다고 하면 밀어붙이지 않고 넘어간다.

### 8. 형식 검증 스킬 제안 (선택)

프로젝트에 이미 형식 검증 스킬(코드에 대해 모델 체커, 증명, 다른 검증기를 돌리는 프로젝트 스킬)이 있는지 확인한다. 없으면 한 번 제안한다: "테스트가 닿는 경우만이 아니라 범위 안의 모든 경우에 코드의 핵심 성질이 성립함을 에이전트가 증명할 수 있도록 형식 검증 스킬을 만들까요? /create-formal-verification-skill로 만들 수 있어요." 좋다고 하면 `/create-formal-verification-skill`을 호출한다 (pstack이 설치된 곳 어디서든 풀린다: 워크스페이스, 사용자, 플러그인). 싫다고 하면 밀어붙이지 않고 넘어간다.
