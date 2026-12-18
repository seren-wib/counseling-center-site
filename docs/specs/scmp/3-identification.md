## 3. Configuration Identification

### 3.1 Configuration Items

| 종류 | 대상 | 식별자 규칙 | 위치 |
| --- | --- | --- | --- |
| code | 페이지, component, test | SDD 2에서 정한다 | SDD 2에서 정한다 |
| 문서 | 단계 문서, ADR | section 번호 파일 이름, `ADR-NNN` | `docs/specs/`, `docs/adr/` |
| 그림 | wireframe, architecture | 영어 kebab-case | `docs/images/` |
| infra 설정 | 배포 workflow | SDD 11에서 정한다 | `.github/workflows/` |
| HW | 해당 없음. 관리하는 HW가 없다 | - | - |
| network | 해당 없음. 관리하는 network가 없다 | - | - |
| 시설물 | 해당 없음. 시설물이 없다 | - | - |
| 공급업체 | GitHub (레포, Pages) | - | - |

### 3.2 Document Ownership

`team:` label은 아직 만들지 않았다. 만들기 전에는 issue 제목 앞에 `[<팀 code>]`를 적는다.

문서·section·산출물별 소유 팀은 SPMP 5.1의 두 소유 표 참조. 열지 않은 팀의 소유물을 겸하는 역할은 SPMP 5.1 역할 배정 표 참조.

| 경로 | issue label |
| --- | --- |
| `docs/specs/README.md` (home index) | `team:pm` |
| `docs/specs/spmp/` (2 제외) | `team:pm` |
| `docs/specs/spmp/2-scope.md` | `team:po` |
| `docs/specs/sqap/` | `team:qa` |
| `docs/specs/scmp/` | `team:cm` |
| `docs/specs/srs/` | `team:req` |
| `docs/specs/sdd/` (아래 파일 제외) | `team:arch` |
| `docs/specs/sdd/6-data-model.md` | `team:arch` |
| `docs/specs/sdd/7-screens.md` | `team:ux` |
| `docs/specs/sdd/9-security.md` | `team:arch` |
| `docs/specs/sdd/10-environment.md`, `docs/specs/sdd/11-deployment.md` | `team:arch` |
| `docs/specs/stp/` | `team:qc` |
| `docs/specs/sip/` (1 제외) | 해당 없음. 만들지 않는 문서다 |
| `docs/specs/sip/1-environments.md` | 해당 없음. 만들지 않는 문서다 |
| `docs/specs/smp/` | 해당 없음. 만들지 않는 문서다 |
| `docs/adr/README.md` (ADR index) | `team:pm` |
| `docs/adr/ADR-*.md` | 그 ADR의 결정 영역을 소유한 팀의 라벨 (index의 결정 영역 열) |
| `docs/images/wireframe-SCR-*`, `docs/images/screen-navigation*` | `team:ux` |
| `docs/images/` (그 외 그림) | 그 그림을 참조하는 section을 소유한 팀의 라벨 |
| `README.md`, `CONTRIBUTING.md`, 레포 작업 규칙 파일 | `team:cm` |
| `.github/workflows/` | `team:cm` |
| `spikes/` | `team:arch` |
| `tools/` | `team:qc` |
| web frontend code: SDD 2에서 정한다 | `team:fe` |
| server·API code: 해당 없음 | 해당 없음. SPMP 5.1에서 열지 않은 팀이다 |
| mobile app code: 해당 없음 | 해당 없음. SPMP 5.1에서 열지 않은 팀이다 |
| DB schema·migration: 해당 없음 | 해당 없음. SPMP 5.1에서 열지 않은 팀이다 |
| IaC·container·cluster 설정: 해당 없음 | 해당 없음. SPMP 5.1에서 열지 않은 팀이다 |
| content: 해당 없음 | 해당 없음. SPMP 5.1에서 열지 않은 팀이다 |

### 3.3 Baselines

| baseline | 포함하는 것 | 만드는 시점 | tag | 승인 |
| --- | --- | --- | --- | --- |
| plan | SPMP, SQAP, SCMP | 0 Plan gate 통과 | `baseline-plan` | `seren-wib` |
| requirements | SRS | 1 Requirements gate 통과 | `baseline-srs` | `seren-wib` |
| design | SDD, STP | 2 Design gate 통과 | `baseline-design` | `seren-wib` |
| product (release) | 레포 전체 | acceptance 뒤 | `v1.0.0` | `seren-wib` |
