# 실습 A — Orchestrator-Workers 완성형 함께 읽기

## 함께 확인할 결과

강사가 서로 다른 요청 두 개를 실행합니다. 수강생은 요청에 따라 Worker의 수와 종류가 달라지고, 모든 Worker가 같은 결과 형식으로 응답하는 과정을 확인합니다.

## 강사와 함께 확인

1. 강사가 `AGENTS.md`에서 Orchestrator의 입력 검사와 중단 조건을 보여 줍니다.
2. `workflow.md`에서 고정 Worker와 요청마다 달라지는 Worker의 차이를 비교합니다.
3. 완성된 요청 두 개를 실행하고 각 요청에서 선택된 Worker 목록과 선택 이유를 확인합니다.
4. `task`, `finding`, `evidence`, `confidence`, `next_action`이 모든 Worker 결과에 공통으로 들어가는지 확인합니다.
5. 결과가 충돌하거나 근거가 없을 때 재조사·중단·사람 확인 중 어느 경로로 가는지 Trace에서 확인합니다.

## 함께 확인을 마치는 기준

- 두 요청에서 Worker 수나 종류가 다릅니다.
- Orchestrator가 각 Worker를 선택한 이유가 보입니다.
- 결과 통합과 사람 확인 조건이 있습니다.

## Codex로 완성 예시 실행하기

### 정상 입력

```text
이 저장소의 AGENTS.md, knowledge/index.md, .agents/skills/orchestrator-workers/SKILL.md를 먼저 확인하세요.

examples/input-normal.md의 장애 보고를 분석하여 필요한 Worker만 선택하고,
templates/result.md 형식으로 work/normal-result.md를 작성하세요.

각 Worker를 선택한 이유와 사용할 자료를 적고, 근거가 없는 내용은 추측하지 마세요.
실제 장애 조치나 외부 발송은 하지 마세요.
```

### 정보 부족·실패 입력

```text
같은 원칙과 Skill을 사용하여 examples/input-failure.md를 처리하세요. 정보가 부족하면 Worker 결과를 꾸며내지 말고, 부족한 입력과 중단 이유를 templates/result.md 형식으로 work/failure-result.md에 작성하세요.
```

### 결과에서 확인할 것

정상 입력에서는 로그 분석·변경 이력 확인처럼 필요한 Worker와 선택 이유가 나타납니다. 정보 부족 입력에서는 원인을 만들지 않고 `needs_input` 또는 사람 확인으로 끝납니다.
