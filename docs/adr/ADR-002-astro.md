## ADR-002 Astro로 정적 페이지를 만든다

- Status: Accepted, 2026-12-19 (협의 결정)

### Context

여러 페이지가 header, footer, 버튼 같은 component를 같이 쓴다. backend는 없다(ADR-001).

### Decision

Astro를 쓴다. Astro는 component로 쓴 페이지를 build할 때 정적 HTML로 만드는 framework다.

### Alternatives

- framework 없는 HTML과 CSS: header와 footer를 페이지마다 복사해야 해서 하나를 바꿀 때 모든 페이지를 고친다.
- Next.js 정적 export: React runtime이 함께 배포되고, 이 범위에서 쓰지 않는 server 기능이 많다.

### Consequences

component를 한 번만 고치면 되어 maintainability가 좋고, 기본 설정에서는 브라우저로 JavaScript를 보내지 않는다. 대신 Node.js와 build 단계가 dependency로 생긴다. version은 SDD에서 고정한다.
