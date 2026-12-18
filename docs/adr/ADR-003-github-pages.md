## ADR-003 GitHub Pages에 배포한다

- Status: Accepted, 2026-12-19 (협의 결정)

### Context

정적 파일을 공개할 hosting이 필요하다. 레포는 public이다.

### Decision

GitHub Pages에 배포하고 기본 주소를 쓴다.

### Alternatives

- Vercel이나 Netlify: 이 demo에 필요한 기능은 GitHub Pages에도 있고, 관리할 외부 계정 연결이 하나 늘어난다.
- 직접 운영하는 서버: 정적 demo를 위해 운영할 대상이 생긴다.

### Consequences

레포와 배포를 한곳에서 관리하고 hosting 비용이 0원이다. 대신 주소에 레포 이름(`/counseling-center-site/`)이 들어가므로 링크와 자산 경로에 base path를 설정해야 한다.
