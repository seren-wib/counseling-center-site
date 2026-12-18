## 5. Activities, Outcomes and Tasks

### 5.1 Product Assurance

#### 5.1.1 Evaluate Plans for Conformance

해당 없음. 작은 정적 사이트라 작성하지 않는다.

#### 5.1.2 Evaluate Product for Conformance

| 대상 | 리뷰 방법 | 시점 | 담당 |
| --- | --- | --- | --- |
| 단계 문서 | ID, 링크, section 번호, 문서 사이의 내용이 맞는지 확인한다 | 단계 끝 | QA |
| PR | SCMP 4.5의 필수 reviewer가 확인한다 | merge 전 | SCMP 4.5의 reviewer |

coding rules는 SDD 2.2 참조.

#### 5.1.3 Evaluate Product for Acceptability

해당 없음. 작은 정적 사이트라 작성하지 않는다.

#### 5.1.4 Evaluate Product Life Cycle Support for Conformance

해당 없음. 작은 정적 사이트라 작성하지 않는다.

#### 5.1.5 Measure Products

해당 없음. 작은 정적 사이트라 작성하지 않는다.

### 5.2 Process Assurance

#### 5.2.1 Evaluate Life Cycle Processes for Conformance

| gate | 확인 항목 | 증거 | 통과 기준 |
| --- | --- | --- | --- |
| 0 Plan | SPMP 2의 범위와 완료 기준이 있고, 결정마다 ADR이 있다 | SPMP, `docs/adr/` | 빠진 항목 0건, `seren-wib` OK |
| 1 Requirements | 범위의 모든 항목에 ID와 verification이 있다 | SRS | 빠진 항목 0건, `seren-wib` OK |
| 2 Design | 모든 requirement에 design과 test가 연결된다 | SDD, STP, traceability matrix | 연결되지 않은 requirement 0건, `seren-wib` OK |
| 3 Implementation | test가 구현보다 먼저 commit됐고 전부 통과한다 | commit log, test 결과 | 실패한 test 0개 |
| test | SPMP 2.3의 조건을 모두 만족한다 | STP 9 | 실패 항목 0건, PO의 acceptance |
| 4 Deployment | 배포된 주소에서 모든 페이지가 열린다 | 배포된 사이트 | 열리지 않는 페이지 0개 |

#### 5.2.2 Evaluate Environments for Conformance

해당 없음. 작은 정적 사이트라 작성하지 않는다.

#### 5.2.3 Evaluate Subcontractor Processes for Conformance

해당 없음. 작은 정적 사이트라 작성하지 않는다.

#### 5.2.4 Measure Processes

해당 없음. 작은 정적 사이트라 작성하지 않는다.

#### 5.2.5 Assess Staff Skill and Knowledge

해당 없음. 작은 정적 사이트라 작성하지 않는다.
