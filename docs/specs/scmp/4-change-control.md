## 4. Configuration Change Control

### 4.1 Change Procedure

1. issue를 만든다.
2. `main`에서 branch를 만든다.
3. PR을 열고 본문에서 issue를 닫는다고 적는다.
4. 4.5의 필수 review를 받는다.
5. `seren-wib`의 승인을 받아 squash merge한다.
6. 단계의 마지막 PR이면 gate를 확인하고 baseline tag를 만든다.

### 4.2 Branch and Tag Rules

| branch | base branch | merge 대상 | 보호 규칙 |
| --- | --- | --- | --- |
| `main` | - | - | 설정하지 않았다. 직접 push하지 않는다 |
| 작업 branch (예: `plan-docs`) | `main` | `main` | 없음. merge한 뒤 지운다 |

빈 레포에는 PR의 base가 없어서 첫 commit(`.gitignore`, `.gitattributes`)만 `main`에 바로 올렸다.

- 태그 규칙: baseline은 3.3의 이름, release는 `v<major>.<minor>.<patch>`

### 4.3 Change Classes and Approval

| 변경 종류 | 요청 경로 | 승인 | 절차 원본 |
| --- | --- | --- | --- |
| requirement·scope | issue → ADR → SPMP 2 → SRS | `seren-wib` | SPMP 9.1 |
| design | issue → ADR → SDD | `seren-wib` | 4.1 |
| code: small PR (bug fix, 문구, config) | issue → PR | `seren-wib` | 4.1 |
| code: feature PR | issue → PR | QC 확인 뒤 `seren-wib` | 4.1 |
| content PR (content directory만) | 해당 없음. CONTENT를 열지 않았다 | - | - |
| baseline 뒤 문서 변경 | issue → PR | `seren-wib` | 4.1 |
| release 뒤 변경 | issue → PR | `seren-wib` | 4.1 |
| emergency (hotfix) | 해당 없음. 운영하는 system이 없다 | - | - |

### 4.4 Cross-team Change Requests

1. 소유하지 않은 문서는 직접 고치지 않고 issue로 요청한다. 제목 앞에 `[<팀 code>]`를 적고, 본문에 대상 파일과 이유를 적는다.
2. 구현 팀은 자기 PR에서 STP 2~6의 test 행을 추가하거나 SDD 4·5와 코드의 불일치를 고칠 수 있다. 이 수정은 commit을 따로 나눈다.

### 4.5 Required Reviews

SPMP 5.1에서 열지 않은 팀의 review는 그 팀을 겸하는 역할이 한다. SIP와 SMP 행은 해당 없음이다. 만들지 않는 문서다.

| 바뀌는 것 (경로·활동) | RACI 행 | 필수 reviewer (조건) |
| --- | --- | --- |
| `docs/specs/spmp/` (2 제외) | SPMP (2 제외), risk register | PO, ARCH |
| `docs/specs/spmp/2-scope.md` | SPMP 2 Scope | 개발자, PM, REQ, QC |
| `docs/specs/sqap/` | SQAP | PM, QC, CM |
| `docs/specs/scmp/`, `.github/workflows/` | SCMP | PM; QC (required check가 바뀔 때); PLAT (deploy workflow가 바뀔 때. workflow는 CM, 그것이 부르는 IaC·container 설정은 PLAT 소유) |
| `docs/specs/srs/` | SRS | PO, ARCH, QC |
| SRS priority 값 | SRS priority 값 | 개발자, PM |
| `docs/specs/sdd/` (6·7·9·10·11 제외), `spikes/` | SDD | QC; 그 part를 구현하는 팀 (FE, BE, MOB, DATA, PLAT 중) |
| `docs/specs/sdd/6-data-model.md` | SDD 6 Data Model | ARCH, BE |
| `docs/specs/sdd/7-screens.md`, `docs/images/wireframe-SCR-*`, `docs/images/screen-navigation*` | SDD 7 Screen Design, wireframe | ARCH, FE, MOB |
| `docs/specs/sdd/9-security.md` | SDD 9 Security and Privacy | ARCH (Security 담당이 QA도 겸해 ARCH가 쓰면 SEC) |
| `docs/specs/sdd/10-environment.md`, `docs/specs/sdd/11-deployment.md` | SDD 10·11 | ARCH, CM, OPS |
| `docs/specs/stp/` (8·10 제외) | STP, test case 설계 | REQ (verification 열과 맞는지), ARCH |
| `docs/specs/stp/8-rehearsal.md`, `docs/specs/stp/10-completion.md` | test 실행, completion report | 없음 |
| `docs/specs/sip/` (1 제외) | SIP (1 제외) | PLAT, QC, OPS |
| `docs/specs/sip/1-environments.md` | SIP 1 Environments | ARCH, CM, OPS |
| `docs/specs/smp/` | SMP | CM |
| `README.md`, `CONTRIBUTING.md`, repo 작업 규칙 file | repo 문서 | PM |
| design system, design-tool 산출물 | design system | ARCH, FE, MOB |
| feature PR (web frontend, server·API, mobile app code와 test) | code 세 행, feature PR test·merge | QC (test 뒤 merge); SEC (authentication, secret, 개인정보를 건드릴 때) |
| small PR (4.3) | small PR merge | 없음 (required CI check만) |
| DB schema, migration | DB schema, migration, data quality | ARCH (A), BE |
| IaC, container, cluster 설정 | IaC, container, cluster, environment | ARCH (A), SEC |
| content directory | content, content PR merge | PO (`[PO review]`) |
| `docs/adr/ADR-*.md` | 결정 기록 ADR 작성 | 그 결정 영역 경로 행의 reviewer |
| baseline을 바꾸는 ADR | baseline을 바꾸는 ADR 승인 (CCB) | CCB 구성원 (2.1) |
| `docs/adr/README.md`, `docs/specs/README.md` | ADR index | 없음 |
| traceability matrix | traceability matrix | 없음 (생성물, CI `--check`) |
| acceptance 판정 | acceptance 판정 | 개발자 |
| stage gate 판정 | stage gate 판정 | PO, QC (test gate의 acceptance), SEC (2 Design·4 Deployment gate의 security review) |
| waiver·deviation 승인 | waiver·deviation 승인 | SEC (security 규칙의 waiver일 때) |
| requirement·scope 변경 | requirement·scope 변경 (SPMP 9.1) | 개발자, ARCH, QC |
| release·deploy | release·deploy | PLAT, SEC (release 전 security review), QC (installation test), OPS (인수) |
| release 뒤 change request | release 뒤 change request (SMP 2) | PO, PM |
| security review 결과, consistency review, process audit, non-conformance, baseline·tag, incident 대응, 회고 | 같은 이름의 행 | 없음 (결과는 I로 통보, finding은 대상 팀에 issue) |
