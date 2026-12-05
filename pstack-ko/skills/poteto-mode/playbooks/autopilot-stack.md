### Autopilot-stack

Autopilot-full 플레이북을 실행하되 머지하지 않는다.

1. **5단계 대신 검증 완료에서 멈춘다.** 각 PR이 현재 head에서 검증되고 초록불이면 멈추고, PR을 운영자에게 넘긴다. 넘긴 뒤에는 운영자의 승인 없이 아무도 push하지 않는다. 루프의 매 틱 프롬프트가 이 파일을 지목하므로, 틱마다 머지 금지 규칙을 보게 된다.
2. **다른 PR 위에 쌓아야 할 때만 스택으로 만든다.** 이것이 3단계의 유일한 예외다. `playbooks/opening-a-pr.md`에 따라 trunk 대신 다른 PR의 브랜치를 base로 삼는다. 2단계의 trunk rebase 대신, 각 PR은 부모 PR의 브랜치로 rebase하고 스택 맨 아래 PR만 trunk로 rebase한다. 아래쪽 PR에 새 head가 생기면 그 위의 PR들을 다시 쌓는다. 다시 쌓아도 `git patch-id`가 바뀌지 않은 PR은 판정을 유지한다.

**Reply:** 머지된 것 대신, PR마다 판정을 붙여 나열한다.
