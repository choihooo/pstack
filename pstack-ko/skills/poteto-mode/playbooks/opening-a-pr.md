### Opening a PR (PR 열기)

다른 모든 플레이북의 마지막에 호출된다.

trunk에서 딴 git worktree에서 작업하고, 관련 없는 작업은 섞지 않는다. 작고 머지 가능한 커밋으로 rebase한다. 커밋 전에 diff에 대해 `cursor-team-kit`의 `/deslop`을 돌린다.

제목: `type(scope): subject`. 변경을 담은 실제 심볼이 있으면 그 이름을 쓴다. 본문: 40줄 이내의 1분 브리핑. `##` 제목을 이 순서로 쓰고 빈 섹션은 뺀다: `## Why`, `## What changed`, `## Scope`, `## Tradeoffs`(리뷰어가 안 적으면 물어볼, 기각한 대안만), `## Blast Radius`, `## Verification`.

후속 PR은 base 브랜치로 쌓는다. PR은 실행의 PR 도구로 `draft: false`로 연다. PR 도구가 없으면 `--draft` 없이 `gh pr create`를 쓰거나, Origin CLI가 저장소를 인식하면 `origin pr create --status open`을 쓴다. PR을 연다고 babysit이 시작되지는 않는다.
