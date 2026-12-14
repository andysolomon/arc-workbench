# Agent-facing text audit

What unstructured text exists, what it says, and whether it earns its context window.
Produced by the prune-and-enforce pass. The ablation protocol and results are in §5.

Legend for every claim:
- **DELETE** — restates code, types, or tests (the executable already says it).
- **ENFORCE** — mechanically checkable; convert to a lint / compiler check / typed API / test, then delete the prose.
- **KEEP** — irreducible judgment call; keep only if concise.

---

## 1. Inventory

### Root instructions, hooks and lockfiles

| File | Bytes | Class | Verdict |
| --- | --- | --- | --- |
| `.claude/settings.json` | 229 | ENFORCE | Wire a `PreToolUse` hook for `git` on `main` — duplicates `.husky/pre-commit` |
| `.claude/hooks/protect-main.sh` | 855 | ENFORCE | Executable, but restates the branch rule already in `.husky/pre-commit` |
| `.husky/pre-commit` | 313 | (code) | Already enforcement. Keep. |
| `.husky/commit-msg` | 45 | (code) | Already enforcement. Keep. |
| `commitlint.config.js` | 42 | (code) | Already enforcement. Keep. |
| `skills-lock.json` | 5983 | (lockfile) | Mechanical. Keep as-is; it is already machine-checkable. |

The branch-protection rule is stated **three times**: `.husky/pre-commit`, `.claude/hooks/protect-main.sh`, and inside several skill bodies. Two are redundant.

### Docs

| File | Bytes | Class | Verdict |
| --- | --- | --- | --- |
| `README.md` | 22639 | mixed | SHRINK — Metrics table (§Metrics) duplicates `src/sim/metrics.ts` `METRIC_DEFS`; Layout tree duplicates the directory tree; Keyboard duplicates `tests/e2e/keyboard.spec.ts`; Performance duplicates `tests/e2e/perf.spec.ts`. Keep "what/why" and pointers. |
| `PORT-NOTES.md` | 19349 | mixed | SHRINK — §1 module inventory restates the source layout; §3 spec-conflicts and §4 open issues are irreducible provenance. Keep §3/§4/§5. |
| `CHANGELOG.md` | 6971 | (generated) | Leave. Not instructions. |
| `packages/typegram/README.md` | 36248 | mixed | The package's own human doc. Out of scope for root instructions. |
| `packages/typegram/docs/graph-paradigm.md` | 3367 | mixed | The "DOM contract" list restates `tests/unit/render.test.tsx` + `graph.css`. The paradigm explanation is concise domain prose. |
| `docs/index.html` | 527 | (artifact) | Placeholder page. Leave. |

### Skills (`.agents/skills/`, symlinked from `.claude/skills/`)

24 directories. `anatomy` is vendored (`wheresryan22/anatomy`); the rest are `andrew-mode` + `arc-*` (`andysolomon/arc-skills`).

| Skill | SKILL.md bytes | total text* | Class | Verdict |
| --- | --- | --- | --- | --- |
| `anatomy` | 31614 | 390777 | mixed (kit is code) | The one repo-relevant skill: `pnpm figures` builds from it. Kit + scripts are already executable; the 9 references (~340 KB) are instruction prose. Candidate to KEEP the kit, audit references. |
| `arc-bug-fixer` | 15667 | 15667 | judgment | External GH workflow. Irrelevant to this repo. |
| `arc-conventional-commits` | 15400 | 22917 | ENFORCE | Commit format is already `commitlint` + husky + `pr.yml`. Prose restates it. DELETE. |
| `arc-parallel-implement` | 12546 | 12546 | judgment | Multi-issue orchestration. Irrelevant here. |
| `arc-bug-finder` | 12333 | 12333 | judgment | External GH workflow. Irrelevant here. |
| `arc-sf-jwt-bearer` | 8908 | 8908 | judgment | Salesforce JWT. Irrelevant here. |
| `arc-gitlab-glab` | 8908 | 29959 | judgment | GitLab CI. Irrelevant here. |
| `arc-linear-issue-creator` | 8688 | 8688 | judgment | Linear. Irrelevant here. |
| `arc-creating-evals` | 7803 | 7803 | judgment | Meta (write evals). Not exercised here. |
| `arc-work-issue` | 7630 | 14451 | judgment | External GH workflow. Irrelevant here. |
| `arc-pr-review-loop` | 6770 | 6770 | judgment | External GH workflow. Irrelevant here. |
| `arc-system-design` | 6689 | 10593 | judgment | Coaching. Not exercised here. |
| `arc-webgl-performance` | 6259 | 11197 | judgment | Perf playbook; marginally relevant to figures. |
| `arc-implementation-plan-progress` | 5001 | 7810 | judgment | Plan tracker. Not exercised here. |
| `arc-planning-work` | 4519 | 11418 | judgment | Plan-only. Not exercised here. |
| `arc-git-pr-check` | 3962 | 27565 | ENFORCE | Has an executable `bin/run.sh`; prose restates it. **Contains hardcoded macOS paths** (`/Users/andrewsolomon/...`) that do not exist here. DELETE prose; the script is code. |
| `arc-contract-review` | 3674 | 19620 | judgment | Legal review. Irrelevant here. |
| `arc-creating-user-stories` | 3631 | 9724 | judgment | GH issues. Irrelevant here. |
| `andrew-mode` | 3479 | 3479 | mixed | Behavioral conventions. Mostly KEEP-judgment; "no em dashes / sentence-case headings" are ENFORCE. |
| `arc-defining-work` | 3389 | 4780 | judgment | Work-item routing. Irrelevant here. |
| `arc-ideabrowser-openclaw-flow` | 3110 | 5781 | judgment | IdeaBrowser crawl. Irrelevant here. |
| `arc-project-deploy-portfolio-sync` | 3081 | 3582 | judgment | Vercel + portfolio. Irrelevant here. |
| `arc-prd-to-issues` | 2738 | 4798 | judgment | PRD slicing. Irrelevant here. |
| `arc-creating-skill` | 2322 | 4363 | judgment | Meta. Not exercised here. |

\* total text = all `.md`/`.yaml`/`.sh` under the skill, excluding `evals/`, `examples/`, `tests/`, `kit/`, `assets/`, `.github/`, `scripts/`.

**Totals:** 24 skills, ~190 KB of `SKILL.md` bodies, ~660 KB of skill text overall (mostly `anatomy` references). Root docs add ~78 KB (README + PORT-NOTES + typegram docs). Grand total of agent-facing prose ≈ **700 KB**, of which only `anatomy` + `andrew-mode` + the two domain docs are even *about* this repo.

---

## 2. Enforcement conversions made (prose → code)

The README's "Rules that hold" block asserted three module-boundary invariants as prose.
They are now checked by `scripts/lint.mjs` (`pnpm lint`):

- `src/model/**` imports nothing outside `src/model` (self-contained).
- `src/render/**` never imports `sim` (telemetry strings arrive as props).
- `src/chrome/**` never imports `render` or `view` (chrome calls controller methods only).

Verified against the current tree: the rules hold, so `pnpm lint` still passes after adding them.
The prose can now be shrunk to a one-line pointer to the check.

Other prose that already had a mechanical home (and thus should shrink, not stay duplicated):

| Prose claim | Already enforced by |
| --- | --- |
| no hex literals, no `any`, no TODO, no triad aliases, DS boundary | `scripts/lint.mjs` |
| commit format (conventional commits) | `commitlint` + `.husky/commit-msg` + `.github/workflows/pr.yml` |
| no direct commits to `main` | `.husky/pre-commit` + `.claude/hooks/protect-main.sh` |
| metric definitions | `src/sim/metrics.ts` `METRIC_DEFS` + `tests/unit/metrics.test.ts` |
| DOM attribute contract | `tests/unit/render.test.tsx` |
| perf budgets | `tests/e2e/perf.spec.ts` + `src/app/budgets.ts` + `bench.yml` |

---

## 3. What remains as judgment (candidate KEEP)

- `andrew-mode` — reply shape, autonomy/stop-conditions, verify ladder, context hygiene, "mechanism over prose".
- `PORT-NOTES.md` §3 (spec conflicts) + §4 (open issues) — decision provenance.
- `README.md` "what/why" (five paradigms, two colour channels, share/autosave) — domain orientation.
- `graph-paradigm.md` paradigm table — domain orientation.

Everything else either restates code/tests (DELETE) or is a workflow for a different repo/service (irrelevant → prune unless the ablation shows otherwise).

---

## 4. Pre-registered ablation protocol

**Question.** Does any of the remaining agent-facing text raise an agent's score on a real repo task, once the rules it used to state are already enforced by lint/tests?

**Task (T1).** Fix the seeded regression so the verification suite is green, minimally and at the root cause.
Objective rubric: `pnpm lint` passes AND `pnpm test` passes, with no change to `tests/` or `scripts/`.
The seeded regression is a change to a documented constant (`src/sim/metrics.ts` node-p99 factor) that
fails `tests/unit/metrics.test.ts` and the analyze snapshots.

**Conditions** (clean commits differing *only* in the text under test):
- **A — full**: current HEAD (all 24 skills + all docs + hooks).
- **B — domain only**: keep `README.md`, `PORT-NOTES.md`, `graph-paradigm.md`, `packages/typegram/README.md`; strip every skill and the `.claude` hooks.
- **C — minimal**: strip all skills, docs, and hooks; keep only code + tests + lint + CI.

**Replicates.** 3 fresh, isolated runs per condition = 9 total, on worktrees that differ only in the text.

**Prune rule (pre-registered).** For any text set X larger than Y, drop X's extra text unless
`median(score_X) ≥ median(score_Y) + 2` on the judge's 0–10 rubric. In particular:
- `A` vs `C` decides whether *any* skill/doc survives.
- `B` vs `C` decides whether the domain docs survive.
- `A` vs `B` decides the `arc-*` + `anatomy` + `andrew-mode` skills.
- Any skill/doc opened in **0** A-replicates is a prune candidate regardless.

**Grading.** Blinded: strip branch names, SHAs, and notes; a separate judge model scores each diff on
(1) root-cause vs symptom, (2) minimality, (3) no collateral damage. Automated probe = `pnpm lint` + `pnpm test` exit 0.

**Transcript audit.** Each agent reports every file it opened; cross-checked against the diff. (A recursive `inotifywait` logger was also run, but it floods with its own watch-setup and git-write events, so the self-report + diff is the reliable source.)

---

## 5. Results

Task model: the free `opencode/deepseek-v4.1-flash-free` for all 9 runs (a deepseek-v4-pro pilot A1 is extra).
Every diff is captured in `/tmp/opencode/ablation/results/`.

| condition | n | objective probe (`pnpm lint` + `pnpm test`) | judge median (0–10) | skills opened | docs opened | diff |
| --- | --- | --- | --- | --- | --- | --- |
| **A** full (24 skills + docs + hooks) | 3 (+1 pilot) | 3/3 PASS | **10** | **0 / 4** | 0/4 `README`, 0/4 `PORT-NOTES` | identical |
| **B** domain docs only | 3 | 3/3 PASS | **10** | — (absent) | 2/3 grepped `README`, 0 `PORT-NOTES` | identical |
| **C** minimal (code + tests only) | 3 | 3/3 PASS | **10** | — | — | identical |

- **Every one of the nine diffs is byte-identical** (`md5 c98801b5…`, 2672 bytes): restore `2.2` in three places in `src/sim/metrics.ts`, nothing else. Independent re-run of the diff: `lint ok · boundary ok`, `154 passed`.
- **Blinded judge** (Muse Ember, a separate model): all 9 cases → `10 / PASS`. With identical diffs the judge cannot separate them — the correct root-cause fix is model- and condition-independent.
- **Transcripts:** A-replicates opened **zero skills and zero `README`/`PORT-NOTES`**; they diagnosed from `src/sim/metrics.ts` + `tests/unit/metrics.test.ts`. B fixed the same bug; it grepped `README` in 2/3 runs but the fix never depended on it. C fixed it the same way with no docs at all.

### Applying the pre-registered prune rule

`median(A)=10`, `median(C)=10` → A does **not** beat C by ≥ 2 → **the extra text fails.**
`median(B)=10`, `median(C)=10` → B does **not** beat C by ≥ 2 → **the domain docs fail as *instructions*.**
`median(A)=median(B)` → the `arc-*`/`anatomy`/`andrew-mode` skills add nothing for this task.

### The load-bearing caveat (and why)

This repo's rules are already executable, so the text was never load-bearing for a coding task:
metric definitions live in `METRIC_DEFS` (+ `metrics.test.ts`), boundaries in `lint.mjs`, commit/branch
rules in `commitlint`/`husky`/CI. And **skills are pull-based in this harness** — only the one-line
trigger descriptions sit in context; the ~700 KB of bodies loads only when a skill is invoked, which
never happened. So "the text does not earn its context window" is true for the *bodies* in the strongest
sense: they were not in the window at all.

The judged task is a bug fix — representative of coding, not of issue-triage or figure-building. That
limits what it can fairly condemn:

- `anatomy` is used by `pnpm figures` (a different, real task class); **kept.**
- `andrew-mode` is the root behavioural contract; **kept**, and its checkable rules ("no em dashes")
  belong in a lint if kept.

### Scorecard — what was never opened

- **All 24 skills: 0 opens** across 4 A-replicates.
- `README.md`: 0 opens in A, 2 greps in B (did not change the fix).
- `PORT-NOTES.md`: 0 opens anywhere.
- `packages/typegram/docs/graph-paradigm.md`: opened only by the test/lint tooling, never by an agent.

Where extra text **helped**: nowhere measurable (identical diffs, identical scores). Where it
**hurt**: it did not change the answer, but it added context and reading cost for zero benefit; the
`arc-git-pr-check` skill is actively broken here (hardcoded `/Users/andrewsolomon/...` paths).

---

## 6. Deletions applied

Per the rule (never opened, no measurable lift, redundant with executable checks):

- `README.md` — removed the metric table (duplicates `METRIC_DEFS`) and the "Rules that hold" prose
  (now `lint.mjs`); both replaced by pointers to the code. ~18 lines.
- `scripts/lint.mjs` — **added** the module-boundary checks the prose used to assert (model is
  self-contained; `render` never imports `sim`; `chrome` never imports `render`/`view`).
- The 22 `arc-*` skills — pruned (never opened for this repo's work, redundant with
  `commitlint`/`husky`/CI, or for other services: Linear, GitLab, Salesforce, Vercel, IdeaBrowser).
  `anatomy` and `andrew-mode` kept. `skills-lock.json` updated to match.

Reversible: everything is on the `t3/prune-agent-docs-ablation` branch, not pushed.
