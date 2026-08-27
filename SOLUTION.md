# 완성형 — Orchestrator-Workers Harness

## 공통 Result Contract

| 필드 | 의미 |
| --- | --- |
| worker | 결과를 만든 역할 |
| task | 맡은 조사 항목 |
| finding | 확인된 사실 또는 원인 후보 |
| evidence | 로그·변경 기록·문서 위치 |
| confidence | high·medium·low |
| next_action | 다음 조사·중단·사람 확인 |

## 요청 1 — 재부팅과 최근 변경이 함께 보고됨

    입력: OTA 배포 후 특정 ECU 재부팅이 증가했고 최근 설정 변경이 있었습니다.
    선택: log_worker, change_worker
    제외: network_worker, supplier_worker

log_worker는 재부팅 시점과 오류 코드를 확인하고, change_worker는 배포·설정 변경과 장애 시점을 비교합니다. 통신 증상이 없으므로 network_worker는 실행하지 않습니다.

| worker | finding | evidence | confidence | next_action |
| --- | --- | --- | --- | --- |
| log_worker | 배포 직후 watchdog reset 증가 | ECU 로그 142~188행 | medium | 원본 로그 시각 확인 |
| change_worker | 같은 시점에 재시도 설정 변경 | 변경 기록 CHG-104 | medium | 설정 복원 영향 검토 |

## 요청 2 — 통신 지연과 공급사 부품 교체가 함께 보고됨

    입력: 특정 구간에서 통신 지연이 발생했고 직전에 공급사 통신 모듈이 교체되었습니다.
    선택: network_worker, supplier_worker
    제외: log_worker, change_worker

요청 1과 Worker 종류가 다르므로, 미리 정한 역할을 모두 실행하는 Parallelization이 아니라 Orchestrator-Workers입니다.

## 충돌과 실패 처리

- 근거가 없는 Worker 결과는 통합하지 않습니다.
- 결과가 충돌하면 원인을 확정하지 않고 충돌 근거를 표시합니다.
- 같은 Worker는 최대 1회만 다시 실행합니다.
- 로그 삭제·설정 변경·공급사 발송은 human_review로 끝냅니다.
