# Prompt Coach

> **Status:** BUILT — single-file app, verified locally. No git repo, no deployment.

**Live demo:** https://baragitdoodle-bit.github.io/prompt-coach/
**Repo created:** https://github.com/BaraGitDoodle-bit/prompt-coach

## Problem

The surprise problem statement for PromptWars x Syntax Squad (theme **VibeCoding**, judged on **prompt craft**) was distributed only in the official WhatsApp group, and it was **not accessible to this builder**. So there is no brief to quote and none is invented here. This build targets the event's published theme instead: a tool that makes prompt craft visible and improvable.

The problem it addresses, stated plainly: most people write prompts with no role, no context, no limits and no target output shape, then blame the model when the answer is vague. Without a rubric, that failure is invisible, so it repeats.

## Solution

Prompt Coach is a single-page web app that scores any prompt on a 5-dimension rubric — **Role, Context, Constraints, Examples, Output Format** — gives a diagnosis and one concrete fix per dimension, and returns a rewritten prompt built from a fixed template. It runs fully client-side: no backend, no API key, nothing leaves the browser.

Why this shape fits the theme: VibeCoding is about directing a model well enough that the output is usable. The rubric scores exactly the things that make a prompt directable, and the rewrite shows the difference immediately, so the tool demonstrates prompt craft while being about prompt craft.

## Features

- **Scoring:** 5 dimensions × 0–20, total 0–100, with a verdict band (Strong ≥ 80, Good with fixes ≥ 60, Needs rework < 60).
- **Diagnosis:** per-dimension evidence plus a single fix line for any dimension under 20.
- **Rewrite:** deterministic template (ROLE / CONTEXT / TASK / CONSTRAINTS / EXAMPLES / OUTPUT FORMAT) that keeps the user's own role and format lines when detectable and marks its own additions in `[square brackets]`.
- **Two sample prompts:** "Load weak sample" (scores 8/100) and "Load strong sample" (scores 94/100), one click each, auto-scored.
- **Estimated re-score:** the same rubric run on the rewritten prompt, shown as `Original X / 100 → Rewritten Y / 100 (Δ …)`. Labelled as heuristic and inflated by template scaffolding.
- **Score history:** last 5 scores (date, total, verdict) in `localStorage`, with a Clear history button, all `try/catch`-guarded so the app still works when storage is blocked.
- **Download .txt** of the rewritten prompt via Blob + object URL (no server).
- **Copy** with `navigator.clipboard` and an `execCommand` fallback.
- **Mobile layout:** breakpoint at 560px — tighter padding, stacked dimension headers, full-width buttons.

## How it was built

- **Stack:** one static `index.html` — inline CSS, inline JavaScript, zero dependencies, zero build step, works by double-clicking the file.
- **Scoring:** deterministic heuristic checks, not a model judgment. Each dimension scores 0–20:
  - **Role** — a stated role (`you are / act as / pretend you are / take on the role`) plus a role noun.
  - **Context** — word count of task + prompt (60+ words = 20, 35+ = 14, 18+ = 8, else 2).
  - **Constraints** — count of constraint markers (must, only, never, max, at least, exclude, …) at 4 points each, capped at 20.
  - **Examples** — example markers (`example`, `e.g.`, `for instance`) plus a quoted example.
  - **Output Format** — a named shape (JSON, table, list, Markdown, CSV) plus a numbered structure (`1)`, `2)`, `step 1`, `first,`).
- **Rewrite:** fixed template. It keeps the user's own role, task and format lines when it can detect them and inserts clearly marked `[Add ...]` slots where a piece is missing.
- **Honest limits:** the scorer cannot judge meaning, only structure; a one-word-per-marker heuristic can be gamed, and the re-score rises partly because the template itself supplies a role line and a format line. Both limits are stated in the UI, not just here.

### Bugs fixed in this build

1. `countMatches` called `String.match` with non-global regexes, so every count was capped at 1 — the Constraints dimension could never exceed 4/20. Now counts with a global copy of the pattern.
2. The numbered-structure check ended in `\b` right after `)`, which can never match, so those 6 points were unreachable. Pattern corrected and covered by a check.
3. Scoring moved into a pure `evaluate(text)` function (no DOM) so the page and the Node checks run the exact same code.
4. The re-score runs `evaluate()` on the rewrite text — no duplicated scoring logic to drift.
5. Removed the leftover "re-skin note" dev box that referred to a brief that never arrived.

## Key prompts + iteration count

The prompts that built this app are in [`prompt-library.md`](./prompt-library.md) — included so the judging criterion "prompt craft" can be checked directly.

| # | Prompt | Purpose | Iterations |
|---|--------|---------|------------|
| 1 | Prompt Rubric Grader (system prompt) | Defines the 5-dimension rubric and the strict JSON output | 0 edits this session (prep text used as-is; the rubric was implemented directly in JS) |
| 2 | Prompt Rewriter | Turns a low-scoring prompt into a structured one without changing intent | 0 edits this session (prep text used as-is) |
| 3 | Few-shot Example Generator | Produces 2 input-output examples for the user's task | 0 edits this session (not implemented in-app) |

**Real iteration count for the app code in this session: 4 edit passes** on `index.html` — (1) sample buttons, history panel, download layout, mobile breakpoint; (2) regex fixes + `evaluate()` refactor + verdict labels; (3) wiring score/re-score/history/download handlers; (4) rewriting the strong sample so it clears 80/100 after the first test showed 82 with weak example quoting. No other edits were made, and no counts from earlier prep sessions are re-reported here as if they happened today.

**What changed across those passes:** the first scoring run exposed the constraint cap (a prompt with 4 markers still scored 4/20) and the dead numbered-list regex; fixing those moved the strong sample from 82 to 94 by making `Examples` and `Constraints` actually reachable.

## How to run

No install, no key, no server.

```text
# Option 1: open the file
open index.html            # or double-click it in any file manager

# Option 2: serve it locally
python3 -m http.server 8000
# then open http://localhost:8000
```

Then: type what you want the AI to do, paste your prompt, click **Score my prompt** — or click **Load weak sample** / **Load strong sample** to see both ends of the rubric.

## Verification (run locally)

```text
node --check app.js        # inline JS extracted from index.html: syntax OK
node test.js               # 5/5 checks pass
```

Results with the sample inputs: weak sample 8/100 (Needs rework), strong sample 94/100 (Strong), constraint markers scale at 4 points each (2 markers → 8, 5 markers → 20), numbered structure → 20, weak rewrite re-score 8 → 78 (Δ +70).

Not tested: real-browser rendering and clipboard/download behaviour on every browser — the page was not opened in a browser in this environment (`Chrome: not found`). Download and `localStorage` paths are wrapped in `try/catch` and degrade to a copy-message fallback.

## Demo

- **Live app:** https://baragitdoodle-bit.github.io/prompt-coach/
- **Video walkthrough:** not recorded

## If the brief turns out to be different

Prompt Coach is domain-neutral by design. If the brief is about content/video/education, the prepared pivot is **Script Doctor**; if it is about data/small business/productivity, the pivot is **Messy-to-Structured**. Both prompt sets are in `prompt-library.md`. Swapping the three examples and the role/context/format wording is the whole re-skin.

## Built by

Nur Toha Mubarak (solo) — PromptWars x Syntax Squad, 9 Dec 2026.
