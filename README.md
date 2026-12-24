# explain-diff

> [Chris-Graffagnino/explain-diff](https://github.com/Chris-Graffagnino/explain-diff) 를 수정한 포크입니다. 기본 모드를 `teach-me` 로 바꾸었고, 설명을 한국어로 출력하며, teach-me 모드는 8개 섹션으로 구성된 형식을 사용합니다. `git diff fec8132 HEAD` 를 실행하면 원본에서 달라진 부분을 모두 확인할 수 있습니다.

> **함께 사용하면 더 좋습니다:** [PoroGramr/fluent-korean](https://github.com/PoroGramr/fluent-korean) 은 Claude Code 가 의미가 명확한 한국어 문장을 쓰도록 하는 출력 스타일(output style)입니다. 이 스킬은 설명을 한국어로 출력하기 때문에, fluent-korean 을 함께 적용하면 설명 문장이 더 자연스럽고 읽기 쉬워집니다.

코드 diff, 커밋, 브랜치, PR 을 읽는 사람에게 필요한 깊이로 설명해 주는 [`SKILL.md`](https://agentskills.io) 에이전트 스킬입니다. 한 화면 분량의 요약부터 단계별로 가르쳐 주는 설명, 리뷰할 때 집중해야 할 지점을 정리한 전문가용 분석까지 제공합니다.

공개 표준인 `SKILL.md` 스킬 형식을 읽는 도구라면 어디에서나 동작합니다. [Claude Code](https://claude.com/claude-code) 와 [OpenAI Codex CLI](https://developers.openai.com/codex/skills) 가 여기에 포함되며, 두 도구가 하나의 스킬 정의를 함께 사용합니다.

이 스킬은 두 부류의 독자를 동시에 대상으로 합니다. 하나는 *무엇이 왜 바뀌었는지* 이해하려는 사람이고, 다른 하나는 버그, 회귀, 설계 문제를 찾기 위해 *어디에 주의를 기울여야 하는지* 판단하려는 리뷰어(사람 또는 AI)입니다.

> **explain-diff 는 변경 사항을 설명하고 주의를 기울일 곳을 알려 주는 도구입니다. 검증된 버그 목록을 만들어 주지는 않습니다.** 위험하다고 표시된 부분을 확인해야 할 때에는, 후속 작업으로 코드 리뷰 전용 명령(Claude Code 의 `/code-review`)을 실행하도록 권장합니다.

## 모드

| 모드 | 대상 독자 | 출력 |
| --- | --- | --- |
| `summary` | 리뷰 대기열을 분류하는 메인테이너, 또는 맥락을 파악하려는 AI 에이전트 | 한 화면 분량: 제목, 무엇을 왜 바꾸었는지, 주제별 변경 지도, 동작 변화, 우선순위를 매긴 주의 사항 목록 |
| `teach-me` *(기본값)* | 경력 1년 차의 현업 개발자 | 변경 사항 요약, 변경 전후의 실행 흐름, 핵심 코드 Before & After, 실행 시뮬레이션, 영향 범위와 위험, 핵심 개념, 최종 정리, 퀴즈 5문제 |
| `expert` | 배경 설명이 필요 없는 해당 분야 전문가 | 의도와 접근 방식, 변경 전후의 의미 차이, 파일 간 영향, 구체적인 실패 시나리오가 포함된 우선순위별 리뷰 집중 지점 |

## 사용법

```
/explain-diff [mode] [--html] [target]
```

**대상(target)** 은 생략할 수 있으며, 생략하면 현재 작업 중인 변경 사항을 설명합니다.

- *생략*: upstream/main 과 비교한 브랜치 변경 사항과 커밋하지 않은 변경 사항
- PR 번호: 예를 들어 `4821` 을 입력하면 `gh pr diff` 로 가져옵니다
- git 범위: 예를 들어 `main..HEAD`, `abc123..def456`
- 커밋: 예를 들어 `HEAD~1` 또는 커밋 SHA
- 브랜치: 저장소의 기본 브랜치와 비교합니다
- 경로: 특정 파일이나 디렉터리로 설명 범위를 제한합니다

**플래그:**

- `--html`: 터미널 출력과 함께, 다른 파일 없이 단독으로 열 수 있는 HTML 페이지(목차, 다이어그램, teach-me 모드의 클릭형 퀴즈)를 `/tmp/YYYY-MM-DD-explanation-<slug>.html` 에 저장합니다

### 예시

```
/explain-diff                     현재 변경 사항을 teach-me 모드로 설명
/explain-diff teach-me 4821       PR #4821 을 teach-me 모드로 설명
/explain-diff expert main..HEAD   브랜치를 전문가용으로 분석
/explain-diff summary src/auth/   src/auth/ 아래의 변경 사항을 요약
/explain-diff help                사용법 출력
```

## 동작 방식

이 스킬은 설명을 쓰기 전에 먼저 변경 사항을 충분히 이해하는 단계를 거칩니다. 변경된 부분(hunk)을 모두 읽고 그 부분을 감싸는 함수 전체도 함께 읽습니다. 커밋 메시지와 PR 설명에 명시된 의도를 스킬이 추론한 의도와 구분하고, 변경된 코드를 호출하는 곳과 관련 테스트를 살펴봅니다. 그리고 여러 가지 **분석 관점(analysis lenses)** 을 적용합니다. 분석 관점에는 변경 유형 분류, 제거된 동작 점검, 파일 간 영향, 불변 조건과 계약의 변화, 설계 적절성 점검, 테스트 변화, 숨은 위험 탐지 규칙이 있습니다. 모든 모드에 나오는 변경 지도와 우선순위별 위험 표시는 이 분석 관점에서 만들어집니다.

설명 전체에 걸쳐 몇 가지 정직성 규칙을 지킵니다. 의심스러운 부분을 확인된 버그처럼 쓰지 않고, 명시된 의도와 추론한 의도를 구분하며, 섹션을 채우려고 내용을 지어내지 않습니다(해당 내용이 없는 섹션에는 "없음"이라고 적습니다). 또한 실제 코드를 인용해서, 독자가 파일을 열어 보았을 때 모든 설명이 사실과 일치하도록 합니다.

## 설치

저장소의 최상위 폴더가 *곧* 스킬 디렉터리입니다(`SKILL.md` 가 들어 있습니다). 두 도구 모두 스킬 이름과 같은 이름의 디렉터리를 찾아서 스킬을 불러오므로, 이 저장소를 `explain-diff` 라는 이름으로 스킬 폴더에 심볼릭 링크로 연결하거나 복사해서 설치합니다.

```sh
git clone https://github.com/PoroGramr/explain-diff.git
```

**Claude Code** 는 `~/.claude/skills/`(사용자 전체) 또는 `.claude/skills/`(프로젝트)를 읽습니다.

```sh
ln -s "$(pwd)/explain-diff" ~/.claude/skills/explain-diff        # 모든 프로젝트에 적용
# 또는 해당 프로젝트에만 적용:
mkdir -p .claude/skills && ln -s "$(pwd)/explain-diff" .claude/skills/explain-diff
```

**OpenAI Codex CLI** 는 `~/.agents/skills/`(사용자 전체) 또는 `.agents/skills/`(프로젝트, 저장소 최상위 폴더까지 올라가며 탐색)를 읽습니다.

```sh
ln -s "$(pwd)/explain-diff" ~/.agents/skills/explain-diff        # 모든 프로젝트에 적용
# 또는 해당 프로젝트에만 적용:
mkdir -p .agents/skills && ln -s "$(pwd)/explain-diff" .agents/skills/explain-diff
```

두 도구 모두 요청 내용이 스킬 설명과 일치하면("이 PR 설명해줘") 스킬을 자동으로 실행합니다. 직접 실행할 수도 있는데, Claude Code 에서는 `/explain-diff` 를 입력하고, Codex 에서는 `/skills` 메뉴 또는 `$explain-diff` 를 사용합니다. PR 을 대상으로 지정하려면 [`gh` CLI](https://cli.github.com/) 가 설치되어 있고 로그인되어 있어야 합니다.

> Codex 도 같은 `SKILL.md` 를 읽습니다. `agents/openai.yaml` 파일은 Codex 에서만 쓰이는 화면 표시 정보(표시 이름, 브랜드 색상)를 추가하며, Claude Code 는 이 파일을 무시하므로 문제가 생기지 않습니다.

## 저장소 구조

```
explain-diff/                       # 이 저장소: 스킬 디렉터리 그 자체
├── SKILL.md                        # 스킬 진입점과 단계별 절차 (두 도구가 공유)
├── AGENTS.md                       # 스킬을 가리키는 프로젝트 지침 (Codex)
├── references/
│   ├── analysis-lenses.md          # 변경 사항을 이해하는 단계에서 적용하는 7가지 분석 관점
│   └── output-formats.md           # 모드별 출력 규칙과 HTML 명세
└── agents/
    └── openai.yaml                 # Codex 전용 선택 메타데이터 (다른 도구에서는 무시됨)
```

## 관련 기능

코드 리뷰 전용 명령(예: Claude Code 의 `/code-review`)은 버그를 찾아서 *검증*하고 리뷰 결과를 게시합니다. explain-diff 는 변경 사항을 이해하도록 돕고 위험이 집중된 위치를 알려 줍니다. 리뷰를 시작하기 *전에* 이 스킬을 사용하고, 그다음에 검증 단계를 실행해서 심각하다고 표시된 부분을 확인하면 됩니다.

## 크레딧

Geoffrey Litt([@geoffreylitt](https://github.com/geoffreylitt))가 만든 원래의 `explain-diff` 스킬에서 영감을 받았습니다.

## 라이선스

[MIT](./LICENSE) © Chris Graffagnino
