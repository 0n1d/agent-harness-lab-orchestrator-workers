# Orchestrator-Workers 지식

요청마다 필요한 하위 작업의 수와 종류가 달라질 때 사용합니다. Orchestrator가 작업 목록과 선택 이유를 먼저 만들고, Worker 결과를 같은 형식으로 받은 뒤 합칩니다. 작업이 항상 고정되어 있다면 Parallelization이나 Prompt Chaining이 더 단순합니다.

이 문서는 패턴 선택 기준을 설명합니다. 역할별 책임은 `roles/README.md`, 전달 형식은 `contracts/result-contract.md`, 실행 제한은 `policies/execution-boundary.md`에서 확인합니다.

