---
name: orchestrator-workers
description: 장애 보고를 읽고 요청마다 필요한 조사 Worker를 정하고 결과를 같은 형식으로 통합할 때 사용합니다.
---

# Orchestrator-Workers Skill

## 목적

요청마다 필요한 하위 작업의 수와 종류가 달라질 때 사용합니다. Orchestrator가 작업 목록과 선택 이유를 먼저 만들고, Worker 결과를 같은 형식으로 받은 뒤 합칩니다. 작업이 항상 고정되어 있다면 Parallelization이나 Prompt Chaining이 더 단순합니다.

## 실행 순서

1. 입력의 증상·시점·영향 범위를 확인합니다.
2. 필요한 Worker 목록과 선택 이유를 만듭니다.
3. 각 Worker에 자료·질문·완료 조건을 전달합니다.
4. Worker 결과의 Contract를 검사합니다.
5. 결과를 합치고 충돌·누락을 표시합니다.
6. 완료·재조사·사람 확인 중 하나로 끝냅니다.

## 완료 조건

정상 결과뿐 아니라 정보 부족·중단·사람 확인 결과도 정해진 Contract와 함께 남깁니다.
