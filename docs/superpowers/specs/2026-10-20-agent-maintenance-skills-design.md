# Agent Maintenance Skills — Design Specification

## Purpose

Create a public, vendor-neutral collection of agent skills for evidence-based software maintenance, inspired by [OpenAI's GPT-6 software-maintenance workflow](https://developers.openai.com/blog/maintaining-software-with-the-gpt-6-family). Install the collection into the maintainer's current Hermes profile after publishing.

## Initial collection

Each skill lives at `skills/<skill-name>/SKILL.md` and follows portable Agent Skills frontmatter (`name`, `description`) plus concise, actionable procedures:

1. `dead-code-cleanup` — identify unused code and require evidence before removal.
2. `stale-feature-flags` — trace indirect dependencies, verify live configuration when available, preserve kill switches and operational safeguards, never modify live config.
3. `flaky-test-triage` — focus on reproducible, simple fixes; retain coverage and avoid broad rewrites.
4. `ci-cost-optimizer` — rank proposals by measured CI history and expected savings; verify after change.
5. `agent-instruction-audit` — isolate one suspect instruction and compare equivalent runs with/without it; report quality and resource differences.

## Repository shape

- `README.md`: purpose, skill index, inspiration/attribution, install instructions for Codex and Hermes, portability note.
- `skills/<name>/SKILL.md`: five independent portable skills, each with a concise illustrative example.
- `LICENSE`: MIT for original repository-authored material.
- Avoid runtime code, dependencies, CI matrix, release automation, evaluation claims, and vendor-specific requirements in v1.

## Safety and quality

- Evidence before deletion or behavior change; separate verified facts from hypotheses.
- Preserve production behavior, safety mechanisms, kill switches, SDK fallbacks, and local overrides unless an authorized human explicitly approves a change.
- Live systems/configuration are read-only; proposed modifications go through small reviewable diffs or draft PRs.
- Findings include evidence, uncertainty, expected impact, and validation/rollback considerations where applicable.
- Skills must be understandable and usable without GPT-6 or Codex; no claim of measured effectiveness until later tests.
- Validate YAML frontmatter and required fields for all five skills; inspect each for actionable triggers, safety gates, and coherent standalone use.

## Delivery

Publish as `ruslanlap/agent-maintenance-skillset` with a credential-free HTTPS origin. Install the five skills into the active Hermes profile from the repository after publish, then confirm Hermes can load each skill. Testing against real maintenance tasks is a later phase, not a v1 success claim.
