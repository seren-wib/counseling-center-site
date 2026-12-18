## 7. Deliverables

| 문서 | 위치 | 단계 | 상태 |
| --- | --- | --- | --- |
| SPMP | `docs/specs/spmp/` | 0 Plan | 작성 (2026-12-19) |
| SQAP | `docs/specs/sqap/` | 0 Plan | 작성 (2026-12-19) |
| SCMP | `docs/specs/scmp/` | 0 Plan | 작성 (2026-12-19) |
| ADR | `docs/adr/` | 모든 단계 | Accepted 4건 (2026-12-19) |
| README, CONTRIBUTING | 레포 root | 0 Plan | 작성 (2026-12-19) |
| SRS | `docs/specs/srs/` | 1 Requirements | 예정 |
| SDD | `docs/specs/sdd/` | 2 Design | 예정 |
| STP | `docs/specs/stp/` | 2 Design | 예정 |
| source code와 test | SDD 2에서 정한다 | 3 Implementation | 예정 |
| 배포된 사이트 | GitHub Pages | 4 Deployment | 예정 |

### 7.1 Product Delivery

- GitHub Pages에 배포한 사이트 주소와 이 레포를 포트폴리오로 공개한다.

### 7.2 Information Item Map

| information item | 표준 | 문서 | section | 해당 없음 이유 |
| --- | --- | --- | --- | --- |
| project management plan | ISO/IEC/IEEE 16326:2019 | SPMP | 전체 |  |
| quality assurance plan | IEEE 730-2014 | SQAP | 전체 |  |
| configuration management plan | IEEE 828-2012 | SCMP | 전체 |  |
| verification and validation plan | IEEE 1012 (edition not pinned) | STP | 11, 1 |  |
| risk management plan | ISO/IEC/IEEE 16085 | SPMP | 5.2 (test: STP 1.9, security: SDD 9.1) |  |
| measurement plan | ISO/IEC/IEEE 15939 | - | - | 이틀짜리 demo라 측정 계획을 두지 않는다 |
| stakeholder requirements, concept of operations | ISO/IEC/IEEE 29148:2018 | SPMP, SRS | SPMP 1·2, SRS 1 |  |
| software requirements specification | ISO/IEC/IEEE 29148:2018 | SRS | 전체 |  |
| software design description | IEEE 1016-2009 | SDD | 전체 |  |
| design rationale, decision record | IEEE 1016-2009 | ADR (`docs/adr/`) | 전체 (SPMP 8, SRS 7, SDD 12는 참조 줄) |  |
| test plan | ISO/IEC/IEEE 29119-3:2021 | STP | 1, 7 |  |
| test design·case specification | ISO/IEC/IEEE 29119-3:2021 | STP | 2~6 |  |
| test procedure specification | ISO/IEC/IEEE 29119-3:2021 | STP | 1.3, 8 |  |
| test status·completion report | ISO/IEC/IEEE 29119-3:2021 | STP | 9, 10 |  |
| incident report | ISO/IEC/IEEE 29119-3:2021 | STP | 1.8 | 운영 중 incident는 해당 없음. 운영하는 system이 없다 |
| user documentation | ISO/IEC/IEEE 26514 | - | - | 사용자 문서가 필요 없는 공개 사이트다 |
| installation plan | MIL-STD-498 SIP | - | - | 정적 사이트라 SIP를 만들지 않는다. 배포는 SDD 11에 적는다 |
| training plan | ISO/IEC/IEEE 16326:2019 | - | - | 교육할 사용자와 인력이 없다 |
| release record, version description | IEEE 828-2012 | SCMP | 9 |  |
| maintenance plan | ISO/IEC/IEEE 14764:2022 | - | - | 운영하는 system이 없어 SMP를 만들지 않는다 |
| operating procedure | ISO/IEC/IEEE 15289 (판 미대조) | - | - | 운영하는 system이 없다 |
| disposal plan | ISO/IEC/IEEE 14764:2022 | - | - | 저장하는 데이터가 없다 |
| supplier·acquisition 관리 | ISO/IEC/IEEE 16326:2019 | - | - | 외주와 유료 service가 없다 |
