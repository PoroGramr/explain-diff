# Output formats

Section-by-section writing guidance for each mode, plus the HTML output spec. Read the relevant mode's section before writing.

Universal rules, all modes:

- **Write in Korean**, following "Reader and ground rules" in `SKILL.md`. The English section labels of summary and expert mode may be translated; their structure stays the same.
- **Order by importance, not file order.** The reader should be able to stop at any point and have read the most valuable material so far. (teach-me mode: use importance to decide what to include, and execution order to arrange it.)
- **Cite locations as `file:line`** so they're clickable in the terminal.
- **Quote small snippets** (a few lines) when the code itself is the clearest explanation; never paste whole hunks.
- **Empty sections say "None."** Do not invent content to fill a skeleton.
- **Mark inference.** "The PR description says X" vs "this appears to be for X" are different claims; keep them distinguishable.

---

## summary mode

Audience: a maintainer triaging their review queue, or an AI agent loading context before working in the area. Budget: roughly one screen (~40 lines) for a typical PR; two sentences for a trivial change.

The skeleton:

```
## <One-line title for the change>

**What it does:** 2–3 sentences.
**Why:** stated intent, or inferred intent clearly marked as inferred.

### Change map
- **<Theme>** (`files`) — one line: what changed and why.

### Behavior changes
- <before> → <after>, for anything user-, API-, or data-visible. "None" is a valid answer.

### Watch out for
- `file:line` — one sentence: what could break and under what conditions. (max 5)
```

Section by section:

- **Title** — name the change by its effect, not its mechanics: "Cache keys become tenant-scoped," not "Update cache.py."
- **What it does** — 2–3 sentences covering the observable outcome.
- **Why** — one line. Stated intent if available, inferred intent marked as inferred.
- **Change map** — one bullet per theme (typically 2–6 themes), boldface theme name, the files in backticks, then one line of what-and-why. A reader should be able to navigate the diff from this map alone.
- **Behavior changes** — only user-, API-, or data-visible differences, as `before → after` in prose. This is the section an agent needs most; be precise about conditions ("only when `retries > 0`").
- **Watch out for** — at most 5, ranked, each one line: `file:line` — what could break, under what conditions. Draw from the analysis lenses. If a callout is serious, append "(worth a dedicated code-review pass)".

## teach-me mode

Audience: a working developer in their first year. They can read code, so do not explain basic syntax, but they may be new to this codebase, this domain, or professional review. Voice: Martin Kleppmann — concrete before abstract, one idea per paragraph, smooth transitions, zero condescension. Length: as long as it needs to be, but every section must earn its length.

Use the eight headings below, in this order and with this wording, then the quiz. Keep every heading even for a small change; when a section has nothing to say, write "없음" and one sentence on why. Pick one running example with concrete data early on and reuse it in sections 2, 3, and 5. Define each piece of jargon at first use, in one clause, in place.

```
## <변경의 효과를 나타내는 한 줄 제목>
### 1. 변경 사항 요약
### 2. 기존 코드의 동작 방식
### 3. 수정된 코드의 동작 방식
### 4. 핵심 코드 Before & After
### 5. 실행 시뮬레이션
### 6. 영향 범위 및 잠재적 문제
### 7. 개발자로서 알아야 할 핵심 개념
### 8. 최종 정리
### 이해도 확인 퀴즈
```

- **1. 변경 사항 요약** — answer three questions: 무엇이 변경되었는가, 왜 변경되었는가, 어떤 문제가 해결되었는가. For the "why", name the source (commit message, PR description, code comment, current conversation) or mark it "추론:".
- **2. 기존 코드의 동작 방식** — start with two or three sentences on what this part of the system is for and who calls it, so the reader has the background. Then give the old flow as numbered steps in execution order, naming the real functions and citing `file:line`. If the old code had a problem, state the exact condition that triggers it and walk the running example into it. If nothing was wrong (a new feature, a refactor), say so; do not invent a defect.
- **3. 수정된 코드의 동작 방식** — the new flow as numbered steps in the same style: function calls, conditions, data conversions, state changes. Make clear at which step it departs from section 2.
- **4. 핵심 코드 Before & After** — one block per core change, in execution order. Themes with no effect on behavior are left out. For each:
  - 파일 경로 및 라인 번호 — line numbers of the old version for the before code and of the new version for the after code
  - 수정 전 코드 / 수정 후 코드 — real code, trimmed to the lines that matter, in two fenced blocks. For added or deleted code write "해당 코드 없음" on the missing side
  - 달라진 동작 — which input or state now gives a different result
  - 이렇게 수정한 이유 — stated reason with its source, or "추론:"
  - 다른 구현 방식과의 비교 — at least one realistic alternative for this code, with pros and cons of both. The alternatives are your own analysis unless the author mentions them, so do not imply that the author considered them
- **5. 실행 시뮬레이션** — run the same input through the old and the new code. Show variable values, which branch each condition takes, and the final result; a table with 단계 / 수정 전 / 수정 후 columns works well. Say whether the values are real (from tests, logs, config) or "가상 데이터", and trace the actual code rather than guessing. If you did not run the code, say that this is a trace made by reading it. For complex changes add a diagram: a text diagram by default because a terminal does not render Mermaid, or Mermaid when the output will be read where it renders.
- **6. 영향 범위 및 잠재적 문제** — the results of the lenses, under these labels:
  - 영향을 받는 클래스와 함수 — include callers found by searching, with `file:line`
  - 기존 기능과의 호환성
  - 발생 가능한 사이드 이펙트
  - 예외 처리 및 엣지 케이스
  - 테스트로 검증된 부분 — name the test and what it asserts. A test that exists is not a test that passed; only say it passes if you ran it or saw the result
  - 추가 검증이 필요한 부분 — what to check and how

  Teach the risks instead of only listing them: name the general pattern ("when code deletes a validation check, someone has to prove it is re-established elsewhere — this is called a removed-behavior audit"), show how it applies here, and say how a reviewer would check it.
- **7. 개발자로서 알아야 할 핵심 개념** — one to four techniques, design patterns, data structures, or algorithms from this change that are worth learning. For each: a short definition, where it appears in this code (`file:line`), and why this project needs it here. Skip concepts that are not actually used in the change.
- **8. 최종 정리** — 3 to 5 sentences the reader could say aloud to explain this change to another developer. Cover the problem, the solution, and the most important caution.
- **이해도 확인 퀴즈** — 5 multiple-choice questions, medium difficulty: answerable only by someone who understood the substance, but no gotchas or trivia. For a change of only a few lines, fewer questions are fine. Each question has 4 options; wrong options should be plausible misreadings, not jokes. In markdown, hide each answer in a `<details><summary>정답</summary>…</details>` block, and in the answer explain why the right option is right *and* why the tempting wrong option is wrong.

## expert mode

Audience: a domain expert about to review this PR. Zero background, no term definitions, no restating what the reader can see in one glance at the diff. Every sentence load-bearing. Dense is good; cryptic is not — full sentences, precise claims.

- **Intent & approach** — what the change accomplishes and the strategy chosen. If the diff makes an implicit design choice visible (e.g. invalidation chosen over versioned keys), name the road not taken in one line — reviewers disagree with approaches more often than with lines.
- **Delta semantics** — the contract-level truth of the change: invariants added, removed, weakened; state-machine and ordering changes; error-contract changes; compatibility with old data and in-flight requests. Include the **removed-behavior audit table**: each deleted invariant → where it was enforced → where it's re-established now, or **"unaccounted for"** in bold. This table is often the highest-value artifact in the whole output.
- **Cross-file impact** — callers now facing new preconditions, changed return shapes, or new failure modes, as `file:line` — one-line consequence. Only entries where something actually changed for the caller.
- **Review-focus map** — the payload. Ranked list (most severe × most likely first) of where bugs, regressions, or design problems are most likely, each entry: `file:line` — the concern — the **concrete failure scenario** ("state/inputs → wrong outcome"). These are attention pointers, not verified findings; do not present them as confirmed bugs. Cap at what's real — 3 strong entries beat 10 padded ones. Close the section by offering a dedicated code-review pass to verify the serious ones.
- **Open questions** — questions only the author can answer: intent ambiguities, migration/rollout ordering, "was dropping X deliberate?" Questions a reviewer would otherwise have to ask in comments.

---

## HTML output (`--html`)

One single self-contained HTML file — CSS and JavaScript inline, no external resources. Written **in addition to** the terminal markdown, never instead of it.

**File location:** `/tmp/YYYY-MM-DD-explanation-<slug>.html` using today's real date and a short kebab-case slug of the change title. The date prefix keeps files time-sorted and out of version control. Report the full path when done.

**Structure:** one long page (no tabs at the top level) with a sticky or top-anchored table of contents linking to section headers, and the sections of whichever mode is active. Basic responsive styling so it reads well on a phone. Use `<html lang="ko">` and put `<meta charset="utf-8">` first in `<head>`, otherwise Korean text can appear garbled.

**Diagrams:** pick a small family of 1–2 diagram types and reuse them throughout so the reader learns the visual vocabulary once. Useful families:

- a very simplified rendering of the UI the user sees, for UI changes
- a system/data-flow diagram showing components and the data moving between them — always with concrete example data on the arrows, never bare boxes

Build diagrams from simple styled HTML (flexbox boxes, borders, arrows via characters or borders). **Never ASCII art**, and no Mermaid in the HTML file, because it needs an external script. Use HTML lists for lists.

**Code blocks:** use `<pre>` tags. If a custom-styled `div` is used instead, it **must** have `white-space: pre` or `pre-wrap` in its CSS or the browser collapses all newlines. Before saving the file, scan every code block in the HTML source and confirm this property is present.

**Callouts:** styled callout boxes for key concepts and definitions, important edge cases, and risk warnings — visually distinct per kind (e.g. info vs warning).

**Quiz (teach-me mode):** the 5 questions become interactive multiple-choice — clicking an option immediately shows whether it was correct plus the explanation for that specific option. No frameworks; a few lines of vanilla JS. Summary and expert mode HTML omit the quiz; expert mode renders the removed-behavior audit and review-focus map as real HTML tables.
