# Go/No-Go · 설계와 검증

## 데이터 구조

SQLite 스키마 중 Trace 한 건에서 Hold 요청으로 이어지는 외래 키만 표시했습니다. 원본 수신, 출처 판정, 모델 결과와 제어 결정을 분리해 사후에 추적합니다.

```mermaid
erDiagram
    raw_receipts ||--o| interaction_traces : first_receipt_id
    raw_receipts ||--o| receipt_assessments : receipt_id
    interaction_traces ||--o{ inference_results : interaction_id
    interaction_traces ||--o{ gate_decisions : interaction_id
    gate_decisions ||--o| hold_requests : decision_id
```

## 데이터 흐름

```mermaid
flowchart LR
    N0["기기 Trace"] --> N1["Pi 수신 기록"] --> N2["SQLite 판정 기록"] --> N3["허용 동작"]
```

ESP가 보낸 Trace를 Pi가 받으면 원본 수신과 상호작용을 분리해 보관합니다. Gate 결정은 어느 수신 판정에서 나왔는지 참조합니다. 지연·재전송 기록은 현재 제어에서 분리합니다.

## 어디서 확인할 수 있나

| 단계 | 구현·기록 |
|---|---|
| Trace 계약 | [configs/interaction_trace.schema.json](https://github.com/jinsan02/gonogo-aihome/blob/82500a79f6d1671a0574ce35a178f64567b45286/configs/interaction_trace.schema.json) |
| 원본·판정 저장 | [configs/rpi5/internal-schema-v0.1.sql](https://github.com/jinsan02/gonogo-aihome/blob/82500a79f6d1671a0574ce35a178f64567b45286/configs/rpi5/internal-schema-v0.1.sql) |
| 본선 기록 | [docs/project-closeout-2026-10-16.md](https://github.com/jinsan02/gonogo-aihome/blob/82500a79f6d1671a0574ce35a178f64567b45286/docs/project-closeout-2026-10-16.md) |

## 검증 결과와 범위

2026 Matter AX Sprint 우수상(한국AI스마트홈산업협회장상). 통합 시연 1회에서 Hold 응답 1.284초와 최종 OFF를 기록했습니다. 반복 운영 측정은 후속 과제입니다.

[파트별 기여](https://github.com/jinsan02/gonogo-aihome/blob/82500a79f6d1671a0574ce35a178f64567b45286/docs/team/parts.md) · [기존 상세 문서](https://github.com/jinsan02/gonogo-aihome/blob/82500a79f6d1671a0574ce35a178f64567b45286/README.md)

## 결과를 다시 확인하는 방법

지연된 Trace가 SQLite에 남으면서 현재 Gate 결정을 다시 일으키지 않는지 확인합니다. 단회 통합 시연과 장시간 반복 운전은 따로 기록합니다.
