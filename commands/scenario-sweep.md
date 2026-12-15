---
description: Whole-feature scenario sweep — model a feature or product end-to-end from the real code, generate a scenario matrix (role · state · data · concurrency · failure · version · caller), trace every scenario through the code, and report the cases nothing handles, each proven by a trace or a failing test
argument-hint: "<feature / flow / path / issue# | blank = the feature under discussion> [+axis or focus, e.g. +concurrency, +frappe15]"
---

# /scenario-sweep — find the cases nobody handled

Point this at a **feature or a whole product area** as it exists today. It builds a facts-only **model** of the feature from the real code, generates a **scenario matrix** along fixed axes, **traces each scenario through the code** to the line that handles it, and reports the scenarios that **nothing handles**. Each one must be proven, by a trace or a failing test.

The other gates do not do this:

```
/plan-check      → design soundness       before code, judges a plan
/review-loop     → build quality          a diff, judges what changed
/wear-the-coat   → lived experience       a flow, judges it as a user
/scenario-sweep  → unhandled cases        a whole feature, judges it against a scenario matrix
```

`/review-loop` sees a diff, but the expensive misses usually sit in code the diff never touched: a filter path that returns HTTP 500, a crash that only happens on the older framework version, a permission field that reports `complete`, a scope that leaks under sharing. `/scenario-sweep` reads the whole feature, whatever the diff.

**When to run it:** on an existing feature before a large change to it; after `/implement` and before `/review-loop` on T2/T3 work; or on its own as a hunt for gaps. It is never a mandatory gate.

It is **report-only**. It never fixes and never merges. A missed case worth fixing goes into the normal path: `/plan-check` → plan → `/implement` → `/review-loop`.

**Scale to tier** (Risk-Tiered Three-Gate SOP — classify by blast radius × reversibility; **state the tier early**, round up when unsure):
- **T0/T1** → inline: the controller writes a short model, picks the 10–20 riskiest cells and traces them itself. No fan-out.
- **T2** → model + matrix on Opus, **2–3** Sonnet tracers, one Opus verifier.
- **T3** → the full sweep below, **at most 6 tracers**, plus the failing-test proof for every High finding.

First load **`quality-code-review`**: §1 (correctness, atomicity), §2 (permissions, trust boundaries), §4 (concurrency) and §7 (scenario coverage) are the rubric for deciding whether a scenario is "handled". For a Frappe app, also load **`frappe-app-dev`**.

## 1. Resolve the target from `$ARGUMENTS`
- **a described feature or flow** (e.g. `document intake`, `macro scheduling`) → the whole feature, across every surface it touches.
- **a path** (e.g. `jarvis/chat/admission.py`) → the feature that code serves, not only the file.
- **an issue or PR number** → the feature it concerns. Read it with `gh`, then sweep the feature as it stands on trunk, with the PR's change applied if the PR is open.
- **empty** → the feature under discussion in this session.
- **trailing `+text`** → weight one axis or focus (e.g. `+concurrency`, `+frappe15`, `+permissions`).

Sweep the code as it is **on trunk** (detect it: `develop` / `main` / `master`, and follow the project's `CLAUDE.md` because the GitHub default branch may not be the trunk). When local clones may be stale, fetch and read `origin/<trunk>` in a worktree under the job's temp directory, not the checkout. Respect the project's `CLAUDE.md` and memory. **Never assume. Read the code.**

## 2. Build the feature model (facts, no opinions) — Opus
One Opus pass (two at T3 if the feature spans several repos, split by repo) writes a **facts-only model** to a shared context file. Every line carries a `file:line` anchor.

- **Entry points** — every way in: HTTP / whitelisted methods, UI actions, background jobs, schedulers, hooks and doc events, webhooks, agent tool calls, CLI / migrate / patches.
- **Actors and permissions** — who can reach each entry point, and what checks it (role, permission query, row ownership, sharing, permlevel, token or HMAC).
- **State** — each record's states and the transitions between them, including what sets them and what can leave a record stuck.
- **Data touched** — what it reads and writes, child tables, files, caches, external stores; which writes must be atomic together.
- **Seams** — every hop across a process or service (queue → worker, bench → container, control plane → fleet host), with its timeout, retry and idempotency.
- **Invariants** — what must always be true (e.g. "a user only sees their own chats", "a held macro never runs", "a total equals the sum of its rows"), each with where it is enforced, or `NOT ENFORCED` when nothing enforces it.
- **Variants** — framework / app versions supported (e.g. Frappe 15 and 16), config flags, self-host vs hosted, mobile vs desktop surfaces.
- **Known decisions** — open issues, earlier review notes and owner decisions about this feature (from memory and the tracker), so the sweep does not raise again what is already decided or filed.

**Stop and show the owner the model** (a short summary plus the file) before the matrix is built when the tier is T2/T3. A wrong model makes every scenario wrong. If the owner is away, continue and mark the model as `not owner-reviewed` in the report.

## 3. Generate the scenario matrix — Opus
From the model, generate scenarios along **fixed axes**, so coverage can be measured and gaps in the sweep itself are visible:

| Axis | Values to consider |
|---|---|
| **Actor** | owner · other user · admin / System Manager · guest · user with partial permissions · user whose permissions changed midway · the agent acting as a user · a scheduled job (Administrator) |
| **State** | each state from the model, and each transition, including the ones the UI hides (cancelled, amended, deleted, renamed, held, disabled) |
| **Data shape** | empty · one · very many (paging limits, timeouts) · huge values · unicode / RTL / emoji · nulls and zero · duplicates · links to deleted or renamed records · child-table rows · wrong case on a case-insensitive DB · locale-formatted numbers and dates · time zones |
| **Concurrency** | two users at once · double submit · retry while the first try still runs · a job running while the record is edited · out-of-order callbacks |
| **Failure** | each seam from the model: down, slow, times out, the process dies midway, duplicated message, lost message, partial write |
| **Version / variant** | each supported framework version · each flag value · self-host vs hosted · each client surface |
| **Caller** | through the UI · through the API directly (no UI validation) · through the agent tool with odd or missing kwargs · through import / patch / migrate |

Do not take the full cross-product. Build **combinations that are plausible and risky**: each value on its own against the happy path, then **pairs** where two axes interact (e.g. *partial-permission actor × child-table filter*, *Frappe 15 × locale number*, *retry × non-idempotent write*). Score each scenario by **likelihood × damage** and keep the matrix to a size the tier allows (T2 ≈ 40–80 scenarios, T3 ≈ 80–200). List every cell you **left out** and why, so the coverage is honest.

Each scenario is one line: `S-<n> · axes · setup · action · expected outcome by the model's invariants`.

## 4. Trace — Sonnet tracers, in parallel
Split the matrix by **subsystem or entry point** (not by axis, so one tracer keeps one code path in its head) across fresh **Sonnet (high effort)** tracers. Each gets the model file plus its scenarios, and for **every** scenario returns exactly one verdict:

- **HANDLED** — the `file:line` that handles it, and how (a guard, a validation, a lock, a retry, a permission check). A handled scenario with no anchor counts as UNKNOWN.
- **UNHANDLED** — the path traced step by step from entry to the point where it goes wrong, with `file:line` at each step, and the concrete result: crash and its error, wrong data, a leak, stuck state, silent loss, a misleading message.
- **PARTIAL** — handled in one path or version but not another (e.g. handled in the UI, not over the API; on Frappe 16, not 15).
- **UNKNOWN** — cannot be settled by reading (it depends on framework internals, a live model, real data). State what would settle it.

Rules for tracers: follow the path **across repo and process boundaries** (do not stop at a function call into another module); read the framework source when behaviour depends on it, instead of guessing; check the **test suite** for a test that already covers the scenario and cite it; no fixes, no code edits.

## 5. Verify — Opus, adversarial
Every **UNHANDLED** and **PARTIAL** verdict goes to one fresh **Opus** verifier (two at T3, split by subsystem) whose job is to **knock it down**: prove that the scenario is handled somewhere else, cannot happen (unreachable, prevented upstream, blocked by permissions), or does not cause the claimed damage. Use a **different angle than the tracer**: search by synonym or another name, look for a wrapper, a framework default or a DB constraint, check git history for a fix, look for the test.

- A finding the verifier refutes is **dropped**, with a one-line reason kept in the appendix.
- The verifier also spot-checks the model's **load-bearing facts** (the ones several findings depend on). A finding resting on a wrong fact is dropped with it.
- Then **prove it**. For every surviving **High** finding (and Medium findings when cheap): write a **failing test** that reproduces the scenario and run it **only on a dedicated test site or a local test runner**, never a production, shared or live control-plane site. Record the command and the failing output. The test is evidence, not a fix: keep it in the report or an untracked scratch file, never on a branch. If the scenario cannot be reproduced in a test, label it `proven by trace only`.
- When the finding is in a UI, reproduce it in real Chrome through Playwright (the API answered in the script, or a test site), and take and read the screenshot. For the Jarvis SPAs use `tools/ui-browser-check/` from the claude-tool repo.
- Remove findings that **match a known decision or an open issue** from §2: list them as "already known" with the reference, not as new findings.

## Model assignment
Opus is used where the sweep's quality is decided: **imagining the scenarios** and **refuting false findings**. Reading the code paths is Sonnet's job.

| Role | Model · effort |
|---|---|
| Feature model (§2) | **Opus 5.5 · high** |
| Scenario matrix (§3) | **Opus 5.5 · high** (the controller can do it when it already runs on Opus) |
| Tracers (§4) | **the latest Sonnet · high**, one per subsystem, in parallel |
| Adversarial verify (§5) | **Opus 5.5 · high** |
| Writing a failing test or check script | **the latest Sonnet · high** (it is code) |
| Running browser check scripts and reading the screenshots | **Haiku** |
| Bookkeeping, de-dup, coverage table | controller, or Haiku |

No Fable. Total agents stay within the tier budget (T3: at most ~10). If the matrix needs more tracers than that, split the feature and sweep it in two runs; do not add agents.

## 6. Synthesize and the coverage gate
- De-dup across tracers. Group findings that share **one root cause** into one finding with its scenarios listed.
- **Rank by likelihood × damage**: High (data loss or corruption, a security or tenant leak, a crash on a common path, stuck state with no recovery), Medium (a wrong result or crash on a plausible path, a misleading error), Low (rare and harmless, cosmetic). Low findings are folded into one "also noted" line.
- **Act-now ≤3.** Name at most three findings to act on now. Everything else goes into "noted, not now". Sorting is not deciding.
- **Coverage gate.** The sweep is complete only when **every scenario in the matrix has a verdict** and **every axis has at least one traced scenario** (or a stated reason it does not apply). An unverdicted scenario or an untouched axis is shown as **not covered**, never skipped in silence.

## Report
Present it in the conversation, act-now items first, and offer to save it to `docs/superpowers/reviews/YYYY-MM-DD-scenario-sweep-<feature>.md` (local, untracked) or to the job's analysis folder.

1. **Act now (≤3)** — each with the scenario, the trace, the proof (test command + failing output, or `proven by trace only`) and the fix direction.
2. **Findings** — ranked, each: `F-<n> · severity · scenarios S-… · file:line · what happens · proof · fix direction`.
3. **Feature model** — the summary from §2, marked `owner-reviewed` or `not owner-reviewed`.
4. **Coverage table** — axis × verdict counts (HANDLED / UNHANDLED / PARTIAL / UNKNOWN), plus the cells left out and why.
5. **Unknowns** — each with the exact check that would settle it (a test on a test site, a click-test, a question for the owner).
6. **Already known** — findings matching an existing issue or decision, with the reference.
7. **Appendix** — refuted findings with the one-line reason, and the full scenario list with verdicts.

End with a one-line hand-off: which act-now items to take into `/plan-check` or a plan.

## Guardrails
- **Proof or it is not a finding.** Every UNHANDLED claim carries a step-by-step trace with `file:line`, and a High one carries a failing test or an explicit `proven by trace only`. A plausible guess is an UNKNOWN, never a finding.
- **Facts before scenarios.** The model is checked before the matrix; a right finding on a wrong model is the most costly mistake this sweep can make.
- **Tests only on test sites.** Never run a suite or a reproduction against a production, shared or live control-plane site. Follow the project's `CLAUDE.md` for which sites are safe.
- **No fixes, no branches, no merges.** The proof tests stay out of any code PR. Fixes go through the normal pipeline.
- **Do not raise again** what is already decided or filed; list it under "already known".
- **Stay inside the budget.** The tier caps the matrix size and the agent count. Split a feature that does not fit instead of growing the run.
- **No finding-inflation.** At most three act-now items; Low findings folded into one line.
