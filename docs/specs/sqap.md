# counseling-center-site Software Quality Assurance Plan (SQAP)

작성일 2026-12-29. 단계가 끝날 때마다 그 단계를 만들지 않은 검증자가 확인하고 기록한다. 통과해야 다음 단계로 넘어간다.

## 1. Gate Checklist

| gate | 확인 항목 |
| --- | --- |
| Plan | SPMP의 목표가 수치로 적혀 있다. 범위와 제외 범위가 서로 어긋나지 않는다. 마감과 단계별 기간이 정해져 있다. |
| Requirements | 모든 requirement에 출처와 verification이 있다. SPMP 범위 밖의 requirement가 없다. SPMP 2.1의 모든 항목이 requirement로 이어진다. |
| Design | 모든 FR이 SDD와 STP에 있다(ID로 검색해 확인). 기술 선택마다 ADR이 있다. 5쪽 모두 wireframe이 있다. |
| Implementation | 모든 test가 통과한다. SRS에 있는데 코드에 없는 것과 코드에 있는데 SRS에 없는 것이 없다(보고한 가벼운 작업은 제외). 폼이 입력값을 전송하거나 저장하지 않는다. 모든 페이지에 예시라는 표시가 있다. 실제 업체의 이름, 사람, 주소, 전화번호가 없다. |
| Release | STP 3이 모두 ☑다. SIP 순서대로 배포와 rollback을 해 봤다. secret이 레포에 없다. 배포된 주소에서 SPMP 1의 metric 4개를 측정해 목표를 만족했다. |

## 2. Verification Log

| gate | 날짜 | 검증자 | 결과 | 발견한 것 (issue) | 승인 |
| --- | --- | --- | --- | --- | --- |
