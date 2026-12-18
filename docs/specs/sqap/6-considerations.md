## 6. Additional Considerations

### 6.1 Contract Review

해당 없음. 작은 정적 사이트라 작성하지 않는다.

### 6.2 Quality Measurement

해당 없음. 작은 정적 사이트라 작성하지 않는다.

### 6.3 Waivers and Deviations

1. 규칙을 따르지 않으려면 먼저 issue로 요청하고, 승인을 받은 뒤 7.4에 기록한다.

| 항목 | 내용 |
| --- | --- |
| 요청 방법 | GitHub issue |
| 요청에 적는 것 | 대상 규칙, 범위와 기간, 이유, 생기는 위험 |
| 평가 | QA |
| 승인자 | `seren-wib` |
| 승인하지 못하는 팀 | 요청 팀, PM, QA |
| 만료 | 적은 기간이 끝나거나 다음 gate가 시작될 때 |

### 6.4 Task Repetition

해당 없음. 작은 정적 사이트라 작성하지 않는다.

### 6.5 Risks to Performing SQA

해당 없음. 작은 정적 사이트라 작성하지 않는다.

### 6.6 Communications Strategy

해당 없음. 작은 정적 사이트라 작성하지 않는다.

### 6.7 Non-conformance Process

| 종류 | 예 | 원본 |
| --- | --- | --- |
| process 위반 | gate 전에 다음 단계 시작, ADR 없는 결정 | 이 문서 5.2.1 |
| product 불일치 | 문서와 코드가 다름 | 해당 단계 문서 |
| 결함 | test 실패 | STP 1.8 |

1. issue로 등록한다.
2. severity를 분류한다.
3. 위반 팀이 시정 조치한다.
4. QA가 확인하고 종결한다.
5. 같은 위반이 반복되면 예방 조치를 남긴다(SPMP 9.6 회고 표나 ADR).

| severity | 뜻 | 기한 |
| --- | --- | --- |
| gate 차단 | 고치기 전에는 다음 단계로 갈 수 없다 | 그 gate 전 |
| 다음 gate 전 | 지금 단계는 진행할 수 있다 | 다음 gate 전 |
| 기록만 | 고치지 않아도 결과에 영향이 없다 | 없음 |
