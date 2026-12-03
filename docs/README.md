# 개발 문서

말모이는 AI 와 함께 쓰는 한국어 글의 품질을 지키는 Claude Code 플러그인이다.
이 디렉토리는 개발 문서다. 사용자 안내는 배포 단계에서 루트 README 에 둔다.

## 읽는 순서

| 문서 | 내용 |
|---|---|
| [goals.md](goals.md) | 풀려는 문제, 목표와 비목표, 성공 기준 |
| [plan.md](plan.md) | 단계와 완료 기준, 정하지 않은 것 |
| [design/architecture.md](design/architecture.md) | 세 층, 구성 요소, 데이터 흐름 |
| [design/engine.md](design/engine.md) | 검사 엔진의 처리 순서, 지표, 출력과 종료 코드 |
| [design/rules.md](design/rules.md) | 규칙 레지스트리 형식, 심각도와 승격, 첫 카탈로그 |
| [design/config.md](design/config.md) | 설정 계층, 프로필, 개인 문체 |
| [design/harness.md](design/harness.md) | 스킬, 에이전트, 훅, 검토 흐름 |
| [design/testing.md](design/testing.md) | 검사기 자신을 검사하는 방법 |
| [adr/](adr/README.md) | 되돌리기 비싼 결정과 뒤집는 조건 |

## 규격

| 문서 | 내용 |
|---|---|
| [conventions/writing.md](conventions/writing.md) | 이 저장소의 문서 작성 규격 |
| [conventions/git.md](conventions/git.md) | 커밋, 브랜치, PR 규격 |

설계를 바꾸면 해당 설계 문서를 같은 PR 에서 고친다. 되돌리기 비싼 결정이면 ADR 을 새로 쓴다.
