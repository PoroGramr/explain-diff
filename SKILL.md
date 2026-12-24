---
name: explain-diff
description: Explains a code diff, commit, branch, or PR in Korean at three depths — teach-me (default; step-by-step walkthrough of how and why the code changed, with before/after execution flow), summary (quick triage), or expert (dense analysis with a review-focus map). Use when the user asks to "explain this diff", "explain this PR", "what does this change do", "walk me through these changes", "변경 사항 설명해줘", "이 diff 설명해줘", "AI가 수정한 코드 설명해줘", or wants to understand a code change before reviewing or merging it. Supports --html for a rich interactive page and "help" for usage. Do NOT use for verified bug-hunting or posting review verdicts — hand off to a dedicated code-review pass for that (e.g. /code-review in Claude Code).
metadata:
  author: chrisgraffagnino
  version: 1.0.0
---

# Explain Diff

Build a genuine understanding of a code change, then explain it at the depth the reader needs. The explanation serves two audiences at once: a human trying to understand what changed and why, and a reviewer (human or AI) deciding where to focus attention to catch bugs, regressions, and design problems.

This skill **explains and directs attention**. It does not produce verified bug findings — when a risk callout deserves confirmation, recommend a dedicated code-review pass as the follow-up (`/code-review` in Claude Code).

## Reader and ground rules (all modes)

The reader is a working developer in their first year who wants to understand precisely how AI-written or AI-modified code changed and why. A list of touched files is not an explanation.

- **Write every explanation in Korean.** Keep technical terms in English where that is the usual form or where translating would blur the meaning. Never translate identifiers, code, or quoted commit messages.
- **Always say what changed, how, and why, using real names.** Name the actual class, function, and variable. Do not write vague praise.
  - Bad: "데이터 처리 로직을 개선하여 안정성과 효율성을 향상시켰습니다."
  - Good: "기존에는 요청마다 DB에서 사용자 정보를 조회했지만, 수정 후에는 Redis에서 사용자 ID를 키로 먼저 조회합니다. 캐시에 데이터가 없을 때만 DB를 조회하고 결과를 Redis에 저장하므로, 동일한 사용자의 반복 요청에서 DB 조회 횟수가 감소합니다."
- **Follow the program's execution flow, not the file order of the diff.**
- **Explain the core logic, not every changed line.** Leave out formatting, import shuffling, and other changes with no effect on behavior.
- **Separate fact from inference.** An unmarked statement means you confirmed it in the code, commit message, PR, or current conversation. Start anything else with "추론:" and say what it is based on.
- **Do not modify the project.** Analysis is read-only: no editing, creating, or deleting files in the repository, and no `git checkout`, `switch`, `stash`, `reset`, `restore`, `add`, or `commit`. Read other versions with `git show <commit>:<path>`. The only file this skill may write is the `--html` page in `/tmp`.

## Step 0: Help

If the arguments are exactly `help`, `--help`, `-h`, or `?`, print the help block below verbatim and stop. Do not read files, do not gather a diff.

```
explain-diff: 코드 변경 사항을 설명합니다.

사용법: /explain-diff [mode] [--html] [target]

모드:
  teach-me  (기본값) 변경 전후의 실행 흐름, 핵심 코드 Before & After, 실행
            시뮬레이션, 영향 범위, 핵심 개념을 단계별로 설명하고 퀴즈 5개를
            제공합니다.
  summary   무엇이 왜 변경되었고 어디가 위험한지 한 화면 분량으로 요약합니다.
  expert    전문가용 분석입니다. 추가되거나 제거된 불변 조건, 파일 간 영향,
            우선순위를 매긴 리뷰 집중 지점을 제공합니다.

플래그:
  --html    터미널 출력과 함께 HTML 페이지(목차, 다이어그램, teach-me 모드의
            클릭형 퀴즈)를 /tmp/YYYY-MM-DD-explanation-<slug>.html 에
            저장합니다.

대상 (생략하면 현재 작업 중인 변경 사항):
  <생략>         upstream/main 과 비교한 브랜치 변경 + 커밋하지 않은 변경
  <PR 번호>      예: 4821 (gh pr diff 로 가져옵니다)
  <git 범위>     예: main..HEAD, abc123..def456
  <커밋>         예: HEAD~1 또는 커밋 SHA
  <브랜치>       저장소의 기본 브랜치와 비교합니다
  <경로>         특정 파일이나 디렉터리로 설명 범위를 제한합니다

예시:
  /explain-diff                     현재 변경 사항을 teach-me 모드로 설명
  /explain-diff 4821                PR #4821 을 teach-me 모드로 설명
  /explain-diff summary src/auth/   src/auth/ 아래의 변경 사항을 요약
  /explain-diff expert main..HEAD   브랜치를 전문가용으로 분석
  /explain-diff teach-me --html     설명과 함께 HTML 페이지 생성

관련 기능: 버그를 찾고 검증하려면 코드 리뷰 전용 명령(Claude Code 의
/code-review)을 사용하세요. explain-diff 는 변경 사항을 이해하고 위험이
집중된 위치를 파악하는 용도입니다.
```

## Step 1: Parse arguments

- **Mode**: if the first token is `summary`, `teach-me`, or `expert`, that is the mode. Otherwise default to `teach-me`.
- **Flags**: `--html` may appear anywhere.
- **Target**: whatever remains — a PR number, git range, commit, branch, or path. May be empty.

If a token is ambiguous (e.g. a branch named `expert`), prefer the mode reading only for the first token and say which interpretation you chose.

## Step 2: Acquire the diff

- **No target**: run `git diff @{upstream}...HEAD` (fall back to `git diff main...HEAD`, then `git diff HEAD~1` if there's no upstream). If there are uncommitted changes, or the range diff is empty, also run `git diff HEAD` and include the working-tree changes in scope.
- **PR number**: `gh pr view <n>` for the title/description, `gh pr diff <n>` for the diff.
- **Git range / commit / branch**: `git diff <range>`; for a branch, diff against the repo's default branch. Read the commit messages in the range too (`git log`) — they carry stated intent.
- **Path**: restrict the diff commands above to that path.

`git diff` never shows untracked files, and AI-written changes often add new ones. When uncommitted changes are in scope, also run `git status --short` and read untracked source files as new code (skip build output and generated files, and say that you did).

If the current directory is not a git repository, look for repositories in its subdirectories. If exactly one has changes, use it and say so; otherwise list the candidates and ask which one to explain.

If the diff is empty, say so and stop — do not invent an explanation.

## Step 3: Build understanding (all modes, before writing anything)

Do the investigation first; the writing is only as good as this step.

1. **Read every hunk, then the full enclosing function or class** for each hunk. Behavior often lives in the unchanged lines around a change. Read both the old and the new version of that function, so that the "before" flow is described from code rather than reconstructed from the deleted lines.
2. **Read stated intent**: commit messages, PR title and description, linked issues if cheap to fetch, and the current conversation if the change was made in it (uncommitted changes usually have no other source). Keep "stated intent" separate from what you infer.
3. **Explore the surrounding system**: the modules the change touches, callers of changed symbols (Grep), the tests that cover this area, and any config or schema the change depends on. For teach-me mode, go broader — you'll need to explain the neighborhood, not just the change.
4. **Run the analysis lenses** in `references/analysis-lenses.md`: change taxonomy, removed-behavior audit, cross-file impact, invariant delta, design pressure, and test delta. These produce the raw material for the risk callouts in every mode.
5. **Group the hunks into themes** — a handful of narrative units ordered by importance, not by file path. A theme is something like "switch the cache key to include the tenant id," not "changes to cache.py."

Scale the depth to the diff: a 10-line change needs minutes of this, not an expedition. For very large diffs (roughly 2,000+ changed lines), work theme-by-theme, say explicitly that you are summarizing at theme level, and offer to zoom into any theme on request.

## Step 4: Write the explanation for the chosen mode

Read `references/output-formats.md` before writing — it owns the full output contract for every mode: section structure, skeletons, budgets, caps, and voice. The gist of each mode:

- **summary** — one-screen orientation a maintainer or an AI agent can absorb in under a minute: title, what/why, a change map by theme, user-/API-/data-visible behavior changes, and a short ranked "watch out for" list. If the change is trivial, two sentences and "Nothing notable to watch for" is the correct output — do not pad.
- **teach-me** (default) — a teaching document in eight fixed Korean sections: change summary, how the old code ran, how the new code runs, core before & after, an execution simulation with concrete values, impact and risks (taught as review thinking), key concepts, and a closing recap, followed by a quiz. Write with the clarity and flow of Martin Kleppmann: concrete before abstract, smooth transitions, no condescension.
- **expert** — dense analysis for a domain expert, zero background, every sentence load-bearing: intent & approach, delta semantics (including the removed-behavior audit), cross-file impact, a ranked review-focus map — the payload that makes this mode useful for PR review — and open questions for the author.

## Step 5: HTML output (only if `--html` was passed)

Produce the markdown explanation in the terminal as usual, **and** write a single self-contained HTML file (inline CSS and JS) following the spec in `references/output-formats.md` § HTML output. Filename: `/tmp/YYYY-MM-DD-explanation-<slug>.html` with today's actual date, so files stay time-sorted and out of version control. Tell the user the path when done.

## Honesty rules

- **Never present a suspicion as a confirmed bug.** Risk callouts are attention pointers. When one looks serious, say so and recommend a dedicated code-review pass to verify it (`/code-review` in Claude Code).
- **Distinguish stated intent from inferred intent.** "The PR description says…" vs "This appears to be…".
- **Don't invent content to fill sections.** Empty "Behavior changes" or "Watch out for" sections should say "None" — a reader who learns to trust that will move faster.
- **Quote real code.** Every claim about what the code does should survive the reader opening the file at the cited line.

## Examples

**Example 1** — User says: "explain this PR" (on a branch with an open PR)
Actions: resolve the PR via `gh pr view`, gather diff and description, investigate, run lenses, write **teach-me** output (the default mode).
Result: the eight-section Korean walkthrough and the quiz.

**Example 2** — User says: "/explain-diff teach-me 4821 --html"
Actions: fetch PR #4821, investigate broadly (teach-me needs neighborhood context), write the teaching walkthrough in the terminal, then generate `/tmp/2026-07-02-explanation-tenant-cache-keys.html` with TOC, diagrams, and a clickable quiz.
Result: markdown walkthrough plus the HTML file path.

**Example 3** — User says: "/explain-diff expert before I review this"
Actions: gather the working diff, run all lenses with emphasis on removed-behavior and cross-file impact, write **expert** output.
Result: delta semantics plus a ranked review-focus map; ends by offering a dedicated code-review pass to verify the serious callouts.

## Troubleshooting

**Empty diff** — Cause: clean working tree and no commits ahead of upstream. Solution: report exactly what you compared (e.g. "no diff between HEAD and origin/main, working tree clean") and ask what the user wants explained.

**`gh` fails for a PR target** — Cause: not authenticated or no remote. Solution: say so, suggest running `gh auth login`, and offer to explain a local range instead.

**Diff too large to explain line-by-line** — Cause: 2,000+ changed lines or generated/vendored files. Solution: exclude lockfiles and generated code from the narrative (note that you did), explain at theme level, and offer to zoom into any theme.

**Mode token collides with a branch name** — Solution: prefer the mode reading, state the interpretation, and mention the user can force the other reading with an explicit range (e.g. `main..expert`).
