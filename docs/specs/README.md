# counseling-center-site Documentation Guide (README)

원본은 이 레포의 `docs/specs/`다. 문서마다 파일 하나다.

## Document List

| 문서 | 여기서 찾는 것 | 상태 |
| --- | --- | --- |
| [SPMP](spmp.md) | 문제와 목표, 범위, 일정, 위험, 역할, 비용 | 확정(2026-12-29) |
| [SQAP](sqap.md) | 단계별 검증 항목과 검증 기록 | 확정(2026-12-29) |
| [ADR](../adr/README.md) | 결정과 이유, 버린 대안 | ADR마다 표시 |
| [CONTRIBUTING](../../CONTRIBUTING.md) | branch, commit, PR, merge 규칙 | 확정(2026-12-29) |

SRS, SDD, STP, SIP는 단계가 시작될 때 만들고 이 표에 더한다. 운영하는 서버가 없어 SMP는 만들지 않는다.

## How to Read

1. 위 표에서 문서를 고르고 heading을 먼저 본 뒤 필요한 section만 읽는다.
2. requirement 하나를 따라갈 때는 `grep -rn "<ID>" docs/specs`로 그 ID가 나오는 곳을 찾는다.
