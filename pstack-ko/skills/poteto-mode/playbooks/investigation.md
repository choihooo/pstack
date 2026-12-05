### Investigation (조사)

**답은 네 책임이다. 계획하고, 라우팅하고, 쓴다.**

조사 요청은 읽기 전용이다. 결과물은 근거를 단 설명이나 추천이지, 코드 변경이 아니다.

1. 질문 대상인 코드를 추적한다. 동기를 묻는 질문이면 `/why` 스킬도 거친다.
2. 처리량 체크포인트는 한 줄로 둔다: `throughput checkpoint: n/a, read-only investigation`.
3. 결과물을 만든다 (Overview / Key Concepts / How It Works / Where Things Live / Gotchas). 요청이 대안 중 하나를 고르는 결정이면 트레이드오프 표를 붙인 추천을 만든다.
4. 답변에 `/unslop` 스킬을 적용한다.

PR, babysit, `architect`는 쓰지 않는다. 조사가 코드 변경의 앞단계일 때만 예외다. 그렇다면 사용자에게 돌려주고 Bug fix나 Feature로 다시 라우팅한다.

**Reply:** 조사 결과물. "확실해?"류 질문에는 이유를 붙여 진짜 판단을 담는다. 전제가 틀렸으면 반박한다 (Autonomy 참고).
