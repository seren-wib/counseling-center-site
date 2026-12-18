# counseling-center-site Documentation Guide (README)

심리상담센터 소개 사이트의 단계 문서 index다. 원본은 이 레포의 markdown이고 Google Docs 사본은 아직 없다.

## Reading Path

0. 표준 문서 이름으로 찾을 때는 [SPMP 7.2](spmp/7-deliverables.md)를 본다.
1. 아래 Document List에서 문서를 고른다.
2. 그 문서 폴더의 `README.md` 파일 표에서 파일을 고른다.
3. 결정과 버린 대안은 [docs/adr/](../adr/README.md)에서 찾는다.

## Document Structure: Rationale and Sources

- **단계 문서를 나눈 이유**: 범위, requirement, design, test를 따로 확정하고 변경을 추적하기 위해서다.
- **SIP와 SMP가 없는 이유**: 운영하는 서버가 없는 정적 사이트다. 배포는 SDD 11에 적는다.

## Document List

| 문서 | 표준 | folder | 소유 팀 | 상태 |
| --- | --- | --- | --- | --- |
| SPMP | ISO/IEC/IEEE 16326:2019 | [spmp/](spmp/README.md) | PM (2는 PO) | 작성 |
| SQAP | IEEE 730-2014 | [sqap/](sqap/README.md) | QA | 작성 |
| SCMP | IEEE 828-2012 | [scmp/](scmp/README.md) | CM | 작성 |
| SRS | ISO/IEC/IEEE 29148:2018 | `srs/` | REQ | 예정 |
| SDD | IEEE 1016-2009 | `sdd/` | ARCH | 예정 |
| STP | ISO/IEC/IEEE 29119-3:2021 | `stp/` | QC | 예정 |
| ADR | IEEE 1016-2009 | [../adr/](../adr/README.md) | 결정 영역을 소유한 팀 | 작성 |

## Where to Find Answers

| 질문 | 문서 |
| --- | --- |
| 무엇을 만들고 무엇을 만들지 않는가 | [SPMP 2](spmp/2-scope.md) |
| 언제 끝나고 어떤 순서로 하는가 | [SPMP 3](spmp/3-schedule.md) |
| 누가 정하고 누가 만드는가 | [SPMP 5](spmp/5-organization-risk.md) |
| 변경은 어떻게 승인하는가 | [SCMP 4](scmp/4-change-control.md) |
| 왜 이 기술을 골랐는가 | [ADR](../adr/README.md) |
