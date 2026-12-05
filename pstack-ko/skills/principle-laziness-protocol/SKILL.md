---
name: principle-laziness-protocol
description: "리팩터링할 때, diff 크기를 평가할 때, 추상화나 계층이나 신호 전달 경로를 더하고 싶을 때 적용한다. 삭제 쪽으로, 문제를 푸는 가장 작은 변경 쪽으로 기운다."
disable-model-invocation: true
---

# Laziness Protocol

- **결정을 한곳에 모은다.** 같은 선택을 여러 곳에서 반복하지 않는다. 하나의 진실 공급원 뒤에 두고, 결과는 단순한 플래그로 넘긴다.
- **diff를 최소화한다.** 문제를 푸는 가장 작은 변경을 한다. "우아한" 보일러플레이트보다 줄 수가 적은 쪽이 낫다.
