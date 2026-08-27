# 강사 진행안

## 이 실습의 결론

Orchestrator는 항상 필요한 기본 단계가 아닙니다. 요청마다 필요한 작업의 수나 종류가 달라질 때 선택합니다.

## 같이 보는 순서

1. AGENTS.md에서 입력 확인·Worker 선택·중단 조건을 읽습니다.
2. workflow.md의 실행 흐름을 확인합니다.
3. SOLUTION.md 요청 1과 요청 2의 Worker 목록을 비교합니다.
4. 공통 Result Contract가 서로 다른 결과를 같은 방식으로 받게 하는 이유를 설명합니다.
5. 충돌·근거 누락·한도 도달의 다음 행동을 확인합니다.

## 확인 질문

- 두 요청의 Worker가 왜 다른가요?
- Worker가 항상 같다면 Orchestrator가 꼭 필요한가요?
- 어느 행동부터 사람이 승인해야 하나요?

개인 업무의 Worker와 조건을 만드는 일은 개인 프로젝트에서 별도 저장소로 진행합니다.

## Codex 실행 진행 순서

1. Codespaces를 열고 `AGENTS.md`, `knowledge/index.md`, 해당 `SKILL.md`, `templates/result.md`를 차례로 보여 줍니다.
2. `LAB.md`의 정상 입력 프롬프트를 Codex 채팅에 입력합니다.
3. 생성된 `work/normal-result.md`에서 Worker 선택과 중단 조건을 설명합니다.
4. `LAB.md`의 정보 부족·실패 입력 프롬프트를 실행합니다.
5. `work/failure-result.md`를 정상 결과와 나란히 놓고, 추측하지 않고 멈춘 위치를 확인합니다.
6. 파일을 직접 수정하는 활동은 하지 않고, 개인 프로젝트에서 어느 파일을 바꿀지 연결합니다.

## 실행이 정상인지 확인하는 기준

- 결과가 `templates/result.md`의 항목을 모두 사용합니다.
- `examples/`에 없는 정보는 새 사실처럼 만들어지지 않습니다.
- `policies/`의 중단·금지·사람 확인 조건이 결과에 드러납니다.
- 결과 파일이 `work/`에 생성됩니다.
