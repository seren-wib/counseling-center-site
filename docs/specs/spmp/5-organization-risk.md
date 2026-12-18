## 5. Organization and Risk Management

### 5.1 Organization

조직도 그림: 해당 없음. 담당이 셋이라 아래 표로 대신한다.

| 역할 | 담당 | 겸직 |
| --- | --- | --- |
| 개발자 | `seren-wib` | PO |
| PO | `seren-wib` | 개발자 |
| PM | `DEV` | Requirements, Architect, UX·Design, FE, CM·Release |
| Requirements | `DEV` | PM 행과 같음 |
| CONTENT | 해당 없음. post나 glossary 같은 자체 content가 없다 | 화면 문구는 FE |
| Architect | `DEV` | PM 행과 같음 |
| UX·Design | `DEV` | PM 행과 같음 |
| FE | `DEV` | PM 행과 같음 |
| BE | 해당 없음. backend가 없다 | 없음 |
| Mobile | 해당 없음. mobile app이 없다 | 없음 |
| Data | 해당 없음. DB가 없다 | Architect |
| Platform·Infra | 해당 없음. 직접 관리하는 environment가 없다 | Architect(SDD 10·11), CM·Release(hosting 설정) |
| QC·Test | `QA` | QA |
| CM·Release | `DEV` | PM 행과 같음 |
| Operations·Maintenance | 해당 없음. release 뒤 운영하는 system이 없다 | CM·Release |
| QA | `QA` | QC·Test |
| Security | 해당 없음. login, 결제, 개인정보 저장이 없다 | Architect(SDD 9) |
| Red Team (선택) | 해당 없음. 작은 demo라 두지 않는다 | 없음 |

`DEV`와 `QA`는 Claude가 맡은 역할의 이름이다. SIP와 SMP는 만들지 않으므로 아래 표에서 두 문서의 행은 해당 없음이다. 배포는 SDD 11에 적는다.

문서별 소유:

| 문서 | 표준 | 만드는 팀 (document owner) | section별 소유 | 읽기만 하는 주요 팀 |
| --- | --- | --- | --- | --- |
| SPMP | ISO/IEC/IEEE 16326:2019 | PM | 2 → PO | 모든 팀 (5.1 역할 배정·소유·RACI), QA (gate·audit) |
| SQAP | IEEE 730-2014 | QA | 없음 | 개발자, PM, QC, CM |
| SCMP | IEEE 828-2012 | CM | 없음 | 구현 팀 (FE, BE, MOB, DATA, PLAT), QC, QA |
| SRS | ISO/IEC/IEEE 29148:2018 | REQ | 없음 (priority 값은 PO가 정하고 REQ가 적는다. SRS 5 끝 traceability matrix는 생성물이라 소유 밖) | PO, ARCH, UX, DATA, SEC, QC, CONTENT |
| SDD | IEEE 1016-2009 | ARCH | 6 → DATA, 7 → UX, 9 → SEC (SEC 담당이 QA도 겸하면 9는 ARCH가 쓰고 SEC는 review), 10·11 → PLAT | FE, BE, MOB, QC, CM, OPS |
| STP | ISO/IEC/IEEE 29119-3:2021 (V&V: IEEE 1012, edition not pinned) | QC | 없음 (2~6 test 행은 구현 팀이 자기 PR에서 추가 가능, SCMP 4.4) | REQ, ARCH, 구현 팀, QA |
| SIP | MIL-STD-498 SIP DID | CM | 1 → PLAT | OPS, QC |
| SMP | ISO/IEC/IEEE 14764:2022 | OPS | 없음 | CM, PLAT, DATA, SEC |
| `docs/specs/README.md` (home index) | - | PM | 없음 | 모든 팀 |
| 레포 문서 (README, CONTRIBUTING, 레포 작업 규칙 파일) | - | CM | 없음 | 모든 팀 |
| `docs/adr/` (결정 기록) | IEEE 1016-2009 design rationale | PM (index `README.md`) | ADR file → 그 결정 영역(문서 section)을 소유한 팀. baseline을 바꾸는 ADR은 CCB 승인 (SCMP 2.1) | 모든 팀 |

팀별 산출물:

| 팀 | code | 만드는 문서 | 맡는 section | 코드·기타 산출물 | 하지 않는 일 |
| --- | --- | --- | --- | --- | --- |
| 개발자 | - | 없음 | 없음 | stage gate OK, 머지 권한과 그 위임 범위 (SCMP 2.1) | 다른 팀 소유 문서 직접 수정 |
| PO (Product Owner) | PO | 없음 | SPMP 2 (2.3 포함) | backlog 우선순위 (issue 순서), SRS priority 결정, acceptance 판정 (`[PO acceptance]` issue comment, QC가 STP 9에 옮김) | 일정·비용 관리 (PM), requirement 문장 작성 (REQ), design 결정 |
| PM (Project Manager) | PM | SPMP (2 제외), `docs/specs/README.md`, `docs/adr/README.md` (ADR index) | SPMP 1, 3~9 | 작업 분배 (issue assignee) | 범위·우선순위·acceptance 결정 (PO), QA·Security 판정 뒤집기, waiver 승인 |
| Requirements | REQ | SRS | - | - | design 결정, priority 결정 (PO) |
| CONTENT | CONTENT | 없음 | 없음 | 프로젝트의 content directory (블로그면 post, glossary, image). 글쓰기 규칙은 팀의 작성 규칙이 원본 | product code, 문서 작성, requirement 추가 |
| Architect | ARCH | SDD | SDD 1~5, 8, 12 | `spikes/` | requirement 추가, 다른 팀 소유 section 직접 수정 |
| UX·Design | UX | 없음 | SDD 7 | `docs/images/wireframe-SCR-*`, `docs/images/screen-navigation*`, design system, design-tool 산출물 | product code, requirement 추가 |
| FE | FE | 없음 | 없음 | web frontend 코드와 그 테스트 code | SDD·SRS 직접 수정 (SCMP 4.4 예외 제외), 다른 팀 directory 수정 |
| BE | BE | 없음 | 없음 | server·API code와 그 test code | 위와 같음, DB schema·migration 수정 |
| Mobile | MOB | 없음 | 없음 | mobile app code와 그 test code | 위와 같음 |
| Data | DATA | 없음 | SDD 6 | DB schema, migration, seed, data quality 검사 | application logic |
| Platform·Infra | PLAT | 없음 | SDD 10·11, SIP 1 | IaC, container, cluster 설정 | branch·tag·release (CM), monitoring·incident (OPS), product code |
| QC·Test | QC | STP | - | `tools/`, feature PR test·merge 기록 | 결함 수정, CI가 돌리는 test 재실행 |
| CM·Release | CM | SCMP, SIP | SIP 2~10 | `.github/workflows/`, README, CONTRIBUTING, repo 작업 규칙 file, baseline tag | environment 구성 (PLAT), product code |
| Operations·Maintenance | OPS | SMP | - | 운영 중 incident 기록 | 새 기능 구현, environment 구성 (PLAT) |
| QA | QA | SQAP | - | gate report, audit report, non-conformance·waiver log | code·product 문서 작성, test 설계, PR 단위 review |
| Security | SEC | 없음 | SDD 9 (threat model 포함. SEC 담당이 QA도 겸하면 ARCH가 쓰고 SEC는 review만) | security review 결과 | product code·IaC 작성, test 실행 (QC) |
| Red Team | - | 없음 | 없음 | 없음 (반론만, decision record에 남음) | 파일 소유, 코드 작성 |

| 문서·활동 | 개발자 | PO | PM | REQ | ARCH | UX | FE | BE | MOB | DATA | PLAT | SEC | QA | QC | CM | OPS | CONTENT |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SPMP (2 제외) | A | C | R | I | C | I | I | I | I | I | I | I | I | I | I | I | I |
| SPMP 2 Scope (2.3 Product Acceptance 포함) | C | AR | C | C | I | I | I | I | I | I | I | I | I | C | I | I | I |
| SQAP | A | I | C | I | I | I | I | I | I | I | I | I | R | C | C | I | I |
| SCMP | A | I | C | I | I | I | I | I | I | I | C | I | I | C | R | I | I |
| SRS | A | C | I | R | C | I | I | I | I | I | I | I | I | C | I | I | I |
| SRS priority 값 (Must·Should·Could) | C | A | C | R | I | I | I | I | I | I | I | I | I | I | I | I | I |
| SDD (아래 네 행의 file 제외, spikes 포함) | A | I | I | I | R | I | C | C | C | C | C | I | I | C | I | I | I |
| SDD 6 Data Model | A | I | I | I | C | I | I | C | I | R | I | I | I | I | I | I | I |
| SDD 7 Screen Design, wireframe | A | I | I | I | C | R | C | I | C | I | I | I | I | I | I | I | I |
| SDD 9 Security and Privacy | A | I | I | I | C | I | I | I | I | I | I | R | I | I | I | I | I |
| SDD 10·11 Environment, Deployment | A | I | I | I | C | I | I | I | I | I | R | I | I | I | C | C | I |
| STP (2~6 test 행 제외) | A | I | I | C | C | I | I | I | I | I | I | I | I | R | I | I | I |
| SIP (1 제외) | A | I | I | I | I | I | I | I | I | I | C | I | I | C | R | C | I |
| SIP 1 Environments | A | I | I | I | C | I | I | I | I | I | R | I | I | I | C | C | I |
| SMP | A | I | I | I | I | I | I | I | I | I | I | I | I | I | C | R | I |
| repo 문서 (README, CONTRIBUTING, repo 작업 규칙 file) | A | I | C | I | I | I | I | I | I | I | I | I | I | I | R | I | I |
| web frontend code, test code | I | I | I | I | A | I | R | I | I | I | I | C | I | C | I | I | I |
| server·API code, test code | I | I | I | I | A | I | I | R | I | I | I | C | I | C | I | I | I |
| mobile app code, test code | I | I | I | I | A | I | I | I | R | I | I | C | I | C | I | I | I |
| design system, design-tool 산출물 | I | I | I | I | C | AR | C | I | C | I | I | I | I | I | I | I | I |
| DB schema, migration, data quality | I | I | I | I | A | I | I | C | I | R | I | I | I | I | I | I | I |
| IaC, container, cluster, environment | I | I | I | I | A | I | I | I | I | I | R | C | I | I | I | I | I |
| security review (design, PR, release 전) | I | I | I | I | I | I | I | I | I | I | I | AR | I | I | I | I | I |
| test case 설계 (STP 2~6 행) | I | I | I | C | C | I | I | I | I | I | I | I | I | AR | I | I | I |
| feature PR test·merge (label `team:qc`) | A | I | I | I | I | I | I | I | I | I | I | C | I | R | I | I | I |
| small PR merge (required CI check만, SCMP 4.3) | A | I | I | I | I | I | R | R | R | R | R | I | I | I | I | I | I |
| content (post, glossary, image) | I | A | I | I | I | I | I | I | I | I | I | I | I | I | I | I | R |
| content PR merge (`Class: content`) | A | C | I | I | I | I | I | I | I | I | I | I | I | I | I | I | R |
| test 실행, completion report (STP 8, 10) | A | I | I | I | I | I | I | I | I | I | I | I | I | R | I | I | I |
| acceptance 판정 (STP 9, SPMP 2.3 기준) | C | A | I | I | I | I | I | I | I | I | I | I | I | R | I | I | I |
| 결정 기록 ADR 작성 (`docs/adr/`, R은 그 결정 영역을 소유한 팀 하나) | A | R | R | R | R | R | I | I | I | R | R | R | R | R | R | R | R |
| ADR index (`docs/adr/README.md`) | I | I | AR | I | I | I | I | I | I | I | I | I | I | I | I | I | I |
| baseline을 바꾸는 ADR 승인 (CCB, SCMP 2.1) | A | C | C | I | C | I | I | I | I | I | I | I | C | I | I | I | I |
| traceability matrix (`trace.mjs`) | I | I | I | I | I | I | I | I | I | I | I | I | I | AR | I | I | I |
| consistency review (단계 문서, gate 때) | I | I | I | I | I | I | I | I | I | I | I | I | AR | I | I | I | I |
| process audit | I | I | I | I | I | I | I | I | I | I | I | I | AR | I | I | I | I |
| stage gate 판정 | A | C | I | I | I | I | I | I | I | I | I | C | R | C | I | I | I |
| waiver·deviation 승인 | A | I | I | I | I | I | I | I | I | I | I | C | R | I | I | I | I |
| non-conformance 등록·추적·종결 | I | I | I | I | I | I | I | I | I | I | I | I | AR | I | I | I | I |
| risk register (SPMP 5.2) | I | C | AR | I | C | I | I | I | I | I | I | I | I | I | I | I | I |
| requirement·scope 변경 (SPMP 9.1) | C | A | R | R | C | I | I | I | I | I | I | I | I | C | I | I | I |
| baseline·tag | I | I | I | I | I | I | I | I | I | I | I | I | I | I | AR | I | I |
| release·deploy | A | I | I | I | I | I | I | I | I | I | C | C | I | C | R | C | I |
| incident 대응 | I | I | I | I | I | I | I | I | I | I | I | I | I | I | I | AR | I |
| release 뒤 change request (SMP 2) | A | C | C | I | I | I | I | I | I | I | I | I | I | I | I | R | I |
| 회고 (SPMP 9.6) | I | I | AR | I | I | I | I | I | I | I | I | I | I | I | I | I | I |

- non-conformance의 시정 조치는 위반한 팀이 수행한다. QA는 등록하고 확인한 뒤 종결한다.
- waiver·deviation의 R은 평가와 기록이다. 요청 팀, PM, QA는 승인하지 못한다. 1인 프로젝트는 개발자가 승인하고 SQAP 7.4에 `자기 승인`으로 적으며, 다음 gate에서 문서를 쓰지 않은 사람이 그 waiver를 다시 본다. security 규칙의 waiver는 SEC의 의견(C)이 있어야 승인한다.
- 열지 않은 팀의 열은 지우지 않는다. 그 팀의 R·A는 SPMP 5.1 역할 배정 표에 적힌 겸하는 역할이 맡는다.
- PR 머지의 A는 개발자(팀 프로젝트면 팀장)다. 개발자가 맡긴 범위 안에서 QC(feature PR), 구현 팀(small PR), CONTENT(content PR, PO 리뷰 뒤)가 대신 승인하고, 맡긴 범위는 SCMP 2.1 승인 권한 칸에 적는다. QA는 PR마다 관여하지 않는다.
- 범위, 범위 변경, SRS priority, acceptance의 A는 PO다. 개발자(외주면 의뢰인)는 그 행에서 C이고 stage gate OK는 그대로 개발자가 한다.
- 결정 기록 ADR 작성 행의 C는 결정 영역마다 달라서 칸에 적지 않는다. SCMP 4.5에서 그 결정 영역 경로 행의 reviewer가 C다.
- QA는 SQAP, consistency review, process audit, stage gate, waiver, non-conformance, CCB 행과 QA 소유 결정 영역의 ADR 작성 행에만 I가 아닌 칸이 있다. PR review는 하지 않는다.

### 5.2 Risks

| 위험 | 영향 | 대응 | 담당 팀 |
| --- | --- | --- | --- |
| 사이트 3개의 문서와 구현이 이틀에 몰림 | 마감 초과 또는 품질 저하 | 범위를 2.1로 고정하고 세 사이트가 같은 구조와 기술을 쓴다. 늦어지면 범위를 줄이는 ADR을 쓴다 | PM |
| 방문자가 실제 상담센터로 오인해 폼에 민감한 내용을 적음 | 개인정보 노출 우려, 상담이 필요한 사람이 답을 받지 못함 | 모든 페이지에 포트폴리오용 예시라고 표시하고, 폼은 전송과 저장을 하지 않으며 그 사실을 폼 옆에 적는다 | FE |
| 레퍼런스의 디자인, 사진, 문구를 그대로 옮김 | 저작권 침해 | 구성과 기능만 참고하고 사진과 문구는 직접 만들거나 사용 허락이 확인된 것만 쓴다 | UX·Design |
| 완료 기준이 승인자의 판단에 달려 있음 | 완료 시점이 불분명해짐 | 2.3의 측정 가능한 조건을 먼저 통과한 뒤 판단한다 | PO |

### 5.3 Staffing and Training

해당 없음. 작은 정적 사이트라 작성하지 않는다.

### 5.4 Subcontractors and External Services

해당 없음. 작은 정적 사이트라 작성하지 않는다.

### 5.5 Communication and Reporting

해당 없음. 작은 정적 사이트라 작성하지 않는다.
