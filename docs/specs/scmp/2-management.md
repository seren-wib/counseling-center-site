## 2. CM Management

### 2.1 Organization and Responsibilities

| 역할 | 담당 | 승인 권한 |
| --- | --- | --- |
| CCB (configuration control board) | `seren-wib`(의장, PO), `DEV`(PM, ARCH), `QA`(QA) | baseline 뒤의 변경, baseline을 바꾸는 ADR, release 범위. 최종 결정은 의장이 한다 |
| configuration manager | `DEV` | tag와 release 작성 |
| feature PR merge 위임 (QC) | 해당 없음. 맡기지 않아 `seren-wib`의 승인을 받는다 | - |
| small PR 머지 위임 (구현 팀) | 해당 없음. 맡기지 않아 `seren-wib`의 승인을 받는다 | - |
| content PR merge 위임 (CONTENT, PO review 뒤) | 해당 없음. CONTENT를 열지 않았다 | - |

### 2.2 Policies and Rules

| 규칙 | 원본 |
| --- | --- |
| commit message | CONTRIBUTING.md |
| PR | CONTRIBUTING.md, 이 문서 4 |
| 머지 방식 | CONTRIBUTING.md |
| commit·push 권한 | `seren-wib` |

### 2.3 Tools

해당 없음. 작은 정적 사이트라 작성하지 않는다.
