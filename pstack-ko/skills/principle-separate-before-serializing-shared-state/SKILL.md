---
name: principle-separate-before-serializing-shared-state
description: "동시에 움직이는 주체들이 같은 파일, 브랜치, 키, 상태 객체에 쓸 수 있을 때 적용한다. 공유부터 없애고, 쓰는 주체가 하나여야 한다는 것이 진짜 불변 조건일 때만 구조적으로 직렬화한다."
disable-model-invocation: true
---

# Separate Before Serializing Shared State

동시에 움직이는 주체들이 같은 파일, 브랜치, 키, 객체에 쓸 수 있다면, 먼저 그들이 정말 공유 객체 하나가 필요한지, 아니면 서로 독립적인 사실을 내놓는 것인지 묻는다. 기본은 주체마다 자기 파일, 키, 브랜치, 상태 디렉터리를 주고, 상태를 읽는 곳에서만 합치는 것이다. 워커 둘이 `state.json` 하나에 각자 자기 필드를 쓰는 것도 여전히 공유 변경이다.

공유 쓰기 대상이 하나여야 한다는 것이 진짜 불변 조건일 때만 접근을 구조적으로 직렬화한다 (lockfile, 단일 작성자, 순차 단계, compare-and-swap). 지시문은 동시성 제어가 아니다. "락이 필요하다"는 말은 먼저 의심해 볼 냄새다.
