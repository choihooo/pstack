### Worktree and simulator cleanup (worktree와 시뮬레이터 정리)

1. 스냅샷을 찍고 감사한다. `df -h /`를 기록하고 `scripts/worktree-audit.sh [-b <pr-base-ref>] [repo-path]`를 돌린다 (principle-build-the-lever). `-b`가 없으면 `origin/HEAD` 기준으로 `MERGED`를 확인하므로, PR이 다른 브랜치를 대상으로 하면 `-b origin/<branch>`를 넘긴다. 경로는 손으로 치지 않고 `git worktree list`에서 읽는다. 손으로 친 `myrepo-worktrees/x`는 `.cursor/worktrees/myrepo/x`에 있는 것을 놓치기 때문이다 (principle-encode-lessons-in-structure). 스크립트는 worktree마다 크기, 나이, 머지 상태, 커밋하지 않은 작업, PR 상태, 그것을 건드린 가장 최근 대화를 분류하고 분류 버킷을 제안한다. 대화 기록 스캔은 느리니 백그라운드로 돌린다.
2. 버킷은 조언이지 허락이 아니다. 고정된 대화와 진행 중인 대화가 진짜 산출물이다 (principle-prove-it-works). 그 목록을 사용자나 사이드바에서 받아 모든 후보와 대조한다. 도구가 사용자가 고정해 둔 worktree를 `safe`로 표시한 적이 있으니, 고정 목록이 이긴다.
3. 지우기 전에 사용 여부를 확인한다. `verify-recent-chat` 행이나 의심스러운 것마다 서브에이전트를 팬아웃해 대화 기록을 읽고, 그 대화가 고정됐거나 진행 중인지, 어떤 worktree를 건드리는지 보고받는다 (principle-guard-the-context-window, 대화 기록은 대량이다). 고정된 대화는 백그라운드 서브에이전트로 arena와 재현용 트리를 형제 worktree에 만들고, 그것들은 이름이 사이드바에 안 떠도 사용 중이다. 서브에이전트마다 일에 맞는 추론 수준을 Subagents 섹션에 따라 고른다.
4. 되돌릴 수 없는 손실 앞에서 멈춘다. `wip:N`은 추적되는데 커밋하지 않은 수정 N개다. diff를 보여 주고 먼저 결정을 받는다. 깨끗한 worktree는 지워도 브랜치로 복구할 수 있지만, 커밋하지 않은 작업은 사라진다. `scratch:N`은 추적되지 않는 임시 파일이라 지워도 되지만 파일 이름은 밝힌다. Autonomy에 따라 깨끗하고, 머지됐고, 사용 중이 아니면 진행한다. `wip`와 사용 중인 것은 멈춘다.
5. 확인된 목록을 정리한다. 경로마다 `git worktree remove --force <path>`. 무시된 빌드 산출물 때문에 디렉터리가 남으면 `rm -rf`로 지우고 `git worktree prune`. 브랜치 ref는 남으므로 커밋은 잃지 않는다. `df -h /`와 목록을 다시 확인한다.
6. 시뮬레이터와 그 밖의 공간 회수. 보통 시뮬레이터가 그다음으로 크게 남는다. `xcrun simctl --set testing delete all`(XCTestDevices 복제본), `xcrun simctl delete unavailable`, 그리고 오래된 런타임은 `xcrun simctl runtime list` 후 `runtime delete <id>`. 더 필요하면: Xcode `DerivedData`와 `iOS DeviceSupport`, `~/Library/Application Support/Cursor`(`state.vscdb.backup`, 그리고 워크스페이스로 연 폴더 이름의 `<root>`가 부풀어 있는 `snapshots/roots/<root>`), 패키지 캐시(pnpm, uv, brew, yarn). 사용자가 남기라고 한 캐시는 지우지 않는다.

코드 리뷰 없이 사용자 상태를 지우는 유일한 플레이북이라, 위의 게이트가 곧 리뷰다.

**Reply:** 전후 `df -h /`와 회수한 공간, 정리한 worktree, 남겨 둔 것마다 한 줄 이유(어느 대화가 쓰고 있는지, 또는 커밋하지 않은 작업).
