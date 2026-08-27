# Orchestrator-Workers Workflow

```text
장애 보고
→ Orchestrator가 필요한 조사 정의
→ 사건에 필요한 Worker를 선택·생성
→ Worker별 조사
→ 결과 합성
```

Parallelization과 달리 Worker의 수와 종류가 미리 고정되지 않습니다. Orchestrator는 작업 목록과 선택 이유를 먼저 기록해야 합니다.
