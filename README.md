# Orchestrator-Workers Workflow

> 이 저장소는 강사와 함께 구조와 완성 결과를 확인하는 공통 실습입니다. 개인이 빈 파일을 완성하는 과제가 아닙니다. 강사는 INSTRUCTOR.md 순서로 진행하고, 수강생은 SOLUTION.md의 완성 결과를 자신의 업무와 비교합니다.

```text
장애 보고
→ Orchestrator가 필요한 조사 정의
→ 사건에 필요한 Worker를 선택·생성
→ Worker별 조사
→ 결과 합성
```

Parallelization과 달리 Worker의 수와 종류가 미리 고정되지 않습니다. Orchestrator는 작업 목록과 선택 이유를 먼저 기록해야 합니다.

## 파일을 보는 순서

1. AGENTS.md: Orchestrator와 Worker가 지킬 범위
2. workflow.md: 전체 실행 순서
3. SOLUTION.md: 서로 다른 두 요청의 완성 결과
4. INSTRUCTOR.md: 강사 진행 순서와 확인 질문

## Harness 구조를 보는 순서

1. `AGENTS.md`: 모든 역할이 지켜야 할 공통 목표와 금지 행동
2. `knowledge/index.md`: 이 패턴을 사용하는 조건과 사용하지 않을 조건
3. `roles/`: 역할별 책임과 하지 않을 일
4. `contracts/`: 다음 단계에 넘기는 값과 필수 형식
5. `policies/`: 재시도·중단·사람 확인 경계
6. `.agents/skills/orchestrator-workers/SKILL.md`: 실제 처리 순서와 완료 조건
7. `templates/`: 결과에 반드시 포함할 항목과 형식
8. `examples/`: 정상 입력과 정보 부족·실패 입력
9. `work/`: Codex가 만든 결과를 저장할 위치

공통 실습에서는 완성된 파일을 강사와 함께 읽습니다. 각 파일을 자신의 업무로 바꾸는 활동은 개인 프로젝트에서 진행합니다.
