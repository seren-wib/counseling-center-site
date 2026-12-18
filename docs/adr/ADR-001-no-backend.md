## ADR-001 backend 없이 정적 사이트로 만든다

- Status: Accepted, 2026-12-19 (seren-wib 결정)

### Context

포트폴리오 demo이고 마감은 2026-12-20이다. 방문자에게 보여줄 것은 화면과 브라우저 안의 동작이다.

### Decision

server, API, DB를 두지 않고 정적 파일만 배포한다.

### Alternatives

- 직접 만든 backend: 개발, 배포, 보안, 운영 범위가 늘고 demo의 목적에 필요하지 않다.
- serverless function과 hosted DB: 외부 계정과 secret 관리가 생긴다.

### Consequences

운영할 서버가 없어 maintainability와 비용에서 유리하고, 모든 동작을 브라우저에서 test할 수 있다. 대신 데이터를 저장하거나 전송하는 기능은 만들 수 없다.
