## 3. Work and Schedule

WBS, CPM network, Gantt chart: 해당 없음. 작업 기간이 이틀이라 아래 표로 대신한다.

구현은 TDD로 한다.

| 단계 | 작업 | deliverable | 예상 effort |
| --- | --- | --- | --- |
| 0 Plan | SPMP, SQAP, SCMP, ADR, README, CONTRIBUTING 작성 | `docs/specs/spmp/`, `docs/specs/sqap/`, `docs/specs/scmp/`, `docs/adr/` | 2026-12-19 |
| 1 Requirements | SRS 작성 | `docs/specs/srs/` | 2026-12-19 |
| 2 Design | SDD와 wireframe, STP 작성 | `docs/specs/sdd/`, `docs/specs/stp/` | 2026-12-19 |
| 3 Implementation | test와 페이지 구현 | source code와 test | 2026-12-20 |
| 4 Deployment | 배포와 acceptance 확인 | 배포된 사이트 | 2026-12-20 |
| 5 Maintenance | 해당 없음. 운영하는 서버가 없는 demo다 | - | - |

예상 effort 열에는 작업일만 적는다. 실제 작업 시간은 측정해서 레포 밖에 기록한다.

### 3.1 Process Model

- 0 Plan → 1 Requirements → 2 Design → 3 Implementation → 4 Deployment 순서로 진행하고, 단계마다 `seren-wib`의 OK를 받은 뒤 다음 단계를 시작한다. branch와 PR 흐름은 SCMP 4를 따른다.
- 개발 방식 (pair programming 여부): 해당 없음. pair programming을 하지 않는다.
- process 성숙도 목표 (CMMI·SPICE level): 해당 없음. 이틀짜리 demo라 목표를 두지 않는다.

### 3.2 Methods, Tools and Infrastructure

| 용도 | tool | 비고 |
| --- | --- | --- |
| issue·PR | GitHub |  |
| CI | 해당 없음. 아직 없다 | 2 Design의 STP 7에서 정한다 |
| 문서 | 레포의 markdown (`docs/`) |  |
| AI agent | Claude Code | 문서와 코드 작성 |
