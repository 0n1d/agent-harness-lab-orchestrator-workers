# 역할과 책임

- **Orchestrator**: 입력을 검사하고 필요한 Worker와 순서를 정합니다.\n- **Worker**: 배정받은 조사만 수행하고 근거와 상태를 반환합니다.\n- **Aggregator**: Worker 결과의 중복과 충돌을 표시하고 하나로 합칩니다.

