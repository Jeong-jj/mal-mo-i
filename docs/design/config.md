# 설정과 프로필

작성일 2026-12-01. 계층으로 두는 근거는 [ADR 0004](../adr/0004-layered-config.md).

## 계층

아래로 갈수록 앞선다.

| 순서 | 층 | 자리 | 누가 정하나 |
|---|---|---|---|
| 1 | 패키지 기본값 | `rules/`, `profiles/` | 이 패키지 |
| 2 | 사용자 전역 | 플러그인 `userConfig` 와 `~/.config/mal-mo-i/config.json` | 사용자 |
| 3 | 프로젝트 | 저장소 루트의 `.mal-mo-i.json` | 프로젝트 |
| 4 | 개인 문체 | 설정이 가리키는 문체 파일 | 사용자 |
| 5 | 인라인 억제 | 문서 안 주석 | 쓰는 사람, 사유 필수 |

사용자 전역은 개인 원칙의 자리다. 어느 프로젝트에서도 바뀌지 않아야 하는 규칙을 여기서
`locked` 로 묶으면 프로젝트 설정과 인라인 억제가 그 규칙을 낮추지 못한다.
em dash 를 쓰지 않는다는 원칙을 한 프로젝트가 밀도 허용으로 풀어 버리는 일을 막는다.

프로젝트 설정 파일은 저장소에 커밋한다. 같은 저장소에서 일하는 사람과 세션이 같은 기준을 쓴다.

## 형식

JSON 이다. 파이썬 3.9 표준 라이브러리로 읽어야 하기 때문이다. 근거는 [ADR 0002](../adr/0002-stdlib-only-engine.md).
주석 대신 `"$comment"` 키를 쓴다. 엔진은 `$` 로 시작하는 키를 읽지 않는다.

```json
{
  "$schema": "https://<배포 주소>/schema/config-1.json",
  "version": 1,
  "paths": [
    {"glob": "docs/adr/**/*.md", "profile": "tech-doc"},
    {"glob": "proposals/**/*.md", "profile": "formal"},
    {"glob": "README.md", "profile": "tech-doc", "register": "hapsyo"},
    {"glob": "drafts/**", "profile": "off"}
  ],
  "rules": {
    "ko.rhythm.uniform-length": {"severity": "info"},
    "ko.density.sentence-conjunction": {"limit": 0}
  },
  "glossary": [
    {"avoid": "유저", "use": "사용자", "$comment": "용어집 표기로 고정"}
  ],
  "proper_nouns": ["말모이"],
  "commit": {
    "title_pattern": "^(feat|fix|docs|refactor|test|chore|release)(\\([a-z0-9-]+\\))?: .+",
    "title_max": 50,
    "title_ending": "noun",
    "forbidden_trailers": ["Co-Authored-By", "Claude-Session"]
  },
  "style": "styles/me.json"
}
```

`paths` 는 위에서부터 처음 맞는 항목을 쓴다. 어느 항목에도 맞지 않는 마크다운은
`default_profile` 을 쓰고, 그 값의 기본은 `tech-doc` 이다.

어느 파일에도 맞지 않는 `glob` 은 경고한다. 경로를 옮기면서 패턴이 조용히 죽는 일을 잡는다.

## 프로필

글 종류마다 허용 폭이 다르다. 프로필은 규칙별 심각도와 기준값, 기대 종결, 인용 역할을 묶는다.

| 프로필 | 대상 | 기대 종결 | 인용 역할 | 성격 |
|---|---|---|---|---|
| `chat` | 대화 응답 | 해요체 또는 사용자 설정 | 필자 | 기호와 언어 이탈 중심. 리듬 지표는 끔 |
| `commit` | 커밋 메시지, PR 제목과 본문 | 제목 체언, 본문 해라체 | 해당 없음 | 형식 검사 중심 |
| `tech-doc` | README, ADR, 설계, 가이드, SKILL.md | 문서별 설정 | 필자 | 번역투와 상투구 엄격 |
| `formal` | 제안서, 보고서, 공문 같은 제출 문서 | 합쇼체 | 필자 | 가장 엄격. 문두 접속사 0 |
| `article` | 칼럼, 에세이, 뉴스레터 | 문체 파일이 정함 | 자동 판정 | 헤지와 접속사에 너그러움 |
| `comment` | 코드 주석 | 해라체 또는 명사형 | 해당 없음 | 기호와 번역투만 |
| `off` | 검사하지 않음 | | | |

종결 값은 `hapsyo`, `haeyo`, `haera`, `nominal`, `haera+nominal`, `any` 중 하나다.
설계 문서처럼 평서형과 명사형을 섞는 문서는 `haera+nominal` 을 쓴다.

프로필 파일은 `profiles/<이름>.json` 이다. 다른 플러그인은 `extends` 로 기존 프로필을 물려받아
자기 프로필을 만든다.

```json
{"name": "newsletter", "extends": "article", "rules": {"letter.cliche.greeting": {"severity": "warn"}}}
```

## 개인 문체

문체 파일은 일반 규칙이 다루지 않는 그 사람의 습관과, 일반 규칙과 충돌하는 그 사람의 선택을
기계가 읽는 형태로 담는다.

```json
{
  "version": 1,
  "register": "haeyo",
  "rules": {
    "ko.density.sentence-conjunction": {"limit": 6, "$comment": "문장을 '그리고' 로 자주 시작한다"},
    "ko.number.hangul-numeral": {"severity": "off", "$comment": "작은 수는 한글로 쓴다"}
  },
  "guidance": "guidance.md"
}
```

문체가 일반 규칙과 충돌하면 문체를 따른다. 합쇼체를 쓰는 사람의 글을 해요체로 고치면
그 사람 글이 아니게 된다. 다만 `locked` 규칙은 문체 파일도 풀지 못한다.

`guidance` 는 기계로 잴 수 없는 습관을 적은 산문이다. 지식 스킬이 생성 단계에서 읽는다.
산문 지시와 기계 설정을 같은 파일에 섞지 않는 이유는, 산문으로만 적은 우선순위는
검사기가 읽지 못해서 실행마다 판단이 갈리기 때문이다.

문체 파일을 글 표본에서 만드는 학습 기능은 확장 단계에 있다. [plan.md](../plan.md) 참고.

## 사용자 전역 설정

플러그인 `userConfig` 로 받는 값은 설치할 때 묻는다.

| 키 | 형 | 기본 | 뜻 |
|---|---|---|---|
| `reply_language_check` | boolean | false | 응답을 끝내기 전에 언어 이탈을 본다 |
| `post_write_check` | boolean | true | 파일을 쓴 직후 검사한다 |
| `commit_check` | boolean | true | 커밋과 PR 생성 직전에 메시지를 검사한다 |
| `default_register` | string | `any` | 대화 응답의 기대 종결 |

규칙 단위의 전역 설정과 `locked` 지정은 `~/.config/mal-mo-i/config.json` 에 둔다.
`userConfig` 는 짧은 값 몇 개에 맞는 장치라 규칙 표를 담기에 맞지 않는다.

## 설정 버전과 이전

설정 파일과 프로필 파일은 `version` 을 가진다. 형식을 바꾸면 버전을 올리고 이전 기록을 남긴다.

- 사용자 소유인 설정은 키 단위로 비교하고 사용자 값을 보존한다.
- 패키지 소유인 프로필은 통째로 바꾼다.
- 기록이 없는 버전 사이를 건너뛰지 않는다. 이전이 멈추면 무엇이 비었는지 보고한다.
