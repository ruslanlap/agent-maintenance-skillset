# Agent Maintenance Skillset Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Publish a portable repository of five evidence-first maintenance skills and install them in the active Hermes profile.

**Architecture:** Content-only repository with one portable `SKILL.md` per workflow, a README, and MIT license. Skill files are independent and can be authored in parallel; integration, validation, GitHub publication, and Hermes installation are performed centrally.

**Tech Stack:** Markdown, YAML frontmatter, Git, GitHub CLI, Hermes skill loader.

**Spec:** `docs/superpowers/specs/2026-10-20-agent-maintenance-skills-design.md`

## Global Constraints

- Public repository: `ruslanlap/agent-maintenance-skillset`.
- Keep all skills vendor-neutral and usable without GPT-6 or Codex.
- Require evidence before code/config deletion or behavior change.
- Preserve production behavior, safeguards, kill switches, SDK fallbacks, and local overrides.
- Never modify live configurations or services; changes remain proposed/reviewable.
- Do not claim measured effectiveness; testing on real tasks is a later phase.
- Each skill includes one concise, clearly illustrative example; fictional figures are labeled and make no performance claims.
- Hermes gets the same five skills installed in the active profile after repo publication.

---

### Task 1: Repository README and license

**Files:**
- Create: `README.md`
- Create: `LICENSE`

**Interfaces:**
- README links to exactly these skill directories: `dead-code-cleanup`, `stale-feature-flags`, `flaky-test-triage`, `ci-cost-optimizer`, `agent-instruction-audit`.
- Name repository `agent-maintenance-skillset`.

- [ ] Write README with purpose, inspiration attribution/link, skill index, vendor-neutral portability statement, install instructions for Codex and Hermes, and a clear note that effectiveness has not yet been benchmarked.
- [ ] Add standard MIT license naming Ruslan Lapin and 2026.
- [ ] Check links/paths against the five task names.

### Task 2: Dead-code cleanup skill

**Files:**
- Create: `skills/dead-code-cleanup/SKILL.md`

**Interfaces:** Standalone portable Agent Skills frontmatter with `name` and `description`.

- [ ] Explain triggers and non-triggers, evidence gathering (references, history, telemetry/profiling when available), indirect usage checks, risk handling, small reviewable changes, validation, and reporting.
- [ ] Require human review for uncertain or safety-sensitive removals; preserve operational fallback paths.
- [ ] Keep instructions useful without proprietary tools or production access.

### Task 3: Stale-feature-flags skill

**Files:**
- Create: `skills/stale-feature-flags/SKILL.md`

**Interfaces:** Standalone portable Agent Skills frontmatter with `name` and `description`.

- [ ] Trace aliases, wrappers, dynamic names, schemas, cross-service consumers, and dependencies between flags.
- [ ] Require live configuration verification when available; preserve kill switches, SDK fallbacks, local overrides, and operational safeguards.
- [ ] Do not change live config; report evidence and propose small reviewable cleanup changes.

### Task 4: Flaky-test-triage skill

**Files:**
- Create: `skills/flaky-test-triage/SKILL.md`

**Interfaces:** Standalone portable Agent Skills frontmatter with `name` and `description`.

- [ ] Use recent CI runs/reproduction evidence to identify flaky tests.
- [ ] Focus on clear, low-risk fixes; preserve test assertions/coverage and avoid broad rewrites.
- [ ] Report tests/runs examined, root cause confidence, exact validation, and remaining uncertainty.

### Task 5: CI-cost-optimizer skill

**Files:**
- Create: `skills/ci-cost-optimizer/SKILL.md`

**Interfaces:** Standalone portable Agent Skills frontmatter with `name` and `description`.

- [ ] Analyze CI history and rank ideas by estimated savings per day with assumptions stated.
- [ ] Prefer changes supported by measured evidence; retain necessary test coverage and platform matrix.
- [ ] After approved changes, compare before/after runtime and report regressions/limitations.

### Task 6: Agent-instruction-audit skill

**Files:**
- Create: `skills/agent-instruction-audit/SKILL.md`

**Interfaces:** Standalone portable Agent Skills frontmatter with `name` and `description`.

- [ ] Select one instruction plausibly associated with misdirection or wasted work.
- [ ] Compare equivalent fresh-context runs from the same repo snapshot/model/task, changing only that instruction.
- [ ] Report quality, behavior, tool calls, tokens/runtime/cost where measurable; do not overclaim from a single case.

### Task 7: Validate, publish, and install

**Files:**
- Modify only files created in Tasks 1–6 if validation finds a defect.

**Interfaces:** Public remote `https://github.com/ruslanlap/agent-maintenance-skillset.git`; install the same five skill directories into the active Hermes profile.

- [ ] Parse every SKILL.md frontmatter and verify required fields and unique names.
- [ ] Check safety requirements and README paths; scan for secrets/internal paths.
- [ ] Commit and push on `main`; verify remote HEAD equals local HEAD and repo metadata/default branch.
- [ ] Install each skill into the active Hermes profile; load each by exact name and verify content is available.

## Self-review

- Coverage: all five skills, README/license, validation, public publication, and Hermes installation are represented.
- Dependencies: README index names align with five skill directories; publication follows validation; installation follows publication.
- Safety: production changes are disallowed; GitHub publication is explicitly authorized; no release or live system changes are included.
- Scope: no runtime code, CI, benchmarks, or release machinery in v1.
