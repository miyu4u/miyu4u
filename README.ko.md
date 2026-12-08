# 안녕하세요, miyu4u입니다. 👋

[English](README.md)

**백엔드 엔지니어 · 개발자 도구 · AI 에이전트 엔지니어링**

API 서버, 데이터 파이프라인, 외부 서비스 연동, 장시간 비동기 처리 시스템을 개발해 온 8년차 백엔드 엔지니어입니다.

TypeScript와 Node.js를 주력으로 사용하며, Kubernetes 환경에서 백엔드 서비스를 개발하고 운영한 경험이 있습니다.

현재는 백엔드 시스템 설계 경험을 바탕으로 AI 에이전트 런타임, 개발자 도구, 분산 시스템, 시스템 프로그래밍으로 기술 영역을 확장하고 있습니다. 개발 및 자동화 환경에서 직접 겪는 문제를 해결하기 위한 도구를 만들고 있습니다.

명시적인 동작 계약, 예측 가능한 실행 흐름, 상태 일관성, 장애 복구, 유지보수 가능한 아키텍처를 중요하게 생각합니다.

## 현재 관심 분야

- AI 에이전트 하네스 및 런타임 행동 교정
- 멀티 에이전트 통신 및 오케스트레이션
- 개발자 도구, CLI 애플리케이션 및 MCP 연동
- Rust 기반 시스템 프로그래밍
- 셀프호스팅 인프라 및 Kubernetes

## 주요 프로젝트

### AI 에이전트 엔지니어링

- **[Mayhem Interconnect](https://github.com/miyu4u/mayhem-interconnect)** — 독립적인 에이전트 세션 간의 자율 협업, 협상 및 오케스트레이션을 위한 하네스 독립적 통신 인프라입니다. Rust, TypeScript, Python으로 구성되며 영속적 메시징, 비동기 IPC/RPC 및 Pi, Oh My Pi, Hermes Agent의 네이티브 연동을 지원합니다.

- **[Guiderails](https://github.com/miyu4u/hermes-guiderails)** — Hermes Agent의 도구 호출과 변경 후 파일 내용을 실행 전에 검사하고, 선언적 규칙에 따라 모델의 행동을 교정하는 런타임 플러그인입니다.

- **[Skill Registry](https://github.com/miyu4u/pi-extensions-skill-registry)** — SQLite FTS5 기반 검색을 활용하여 에이전트 스킬을 탐색하고 제한된 컨텍스트를 구성하는 Pi/OMP 확장입니다.

- **[Security Extension](https://github.com/miyu4u/pi-extension-security)** — 명령어 실행, 실행 결과 및 파일 접근을 제어하는 OMP 확장입니다.

### 백엔드 및 개발자 도구

- **[recurl](https://github.com/miyu4u/recurl)** — curl의 기본 동작을 유지하면서 출력 형식 변환, HTML 정제, 네트워크 정책 및 브라우저 렌더링 기능을 제공하는 CLI입니다.

- **[zido](https://github.com/miyu4u/zido)** — 카카오, 네이버, 구글 지도 API를 통합하여 MCP와 CLI 인터페이스로 제공하는 애플리케이션입니다. 공급자별 순차적 폴백을 지원합니다.

## 기술 스택

| 분야 | 기술 |
| --- | --- |
| 주력 언어 | TypeScript, JavaScript |
| 추가 활용 언어 | Python, Rust |
| 백엔드 및 런타임 | Node.js, Bun, NestJS, Koa |
| API 및 프로토콜 | REST, GraphQL, MCP |
| 데이터 및 처리 | PostgreSQL, SQLite, MySQL, MariaDB, Redis, Elasticsearch |
| 인프라 | Kubernetes, Docker, OCI |
| CI/CD | GitHub Actions, GitLab CI, Jenkins |

## 기술적 관심사

에이전트 런타임 · 분산 시스템 · 이벤트 기반 아키텍처 · 정책 엔진 · 개발자 경험 · 로컬 퍼스트 소프트웨어