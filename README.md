# Agent Maintenance Skillset (`agent-maintenance-skillset`)

Portable, evidence-first agent skills for safer software maintenance. Inspired by OpenAI’s [GPT-6 software-maintenance workflow](https://developers.openai.com/blog/maintaining-software-with-the-gpt-6-family); attribution does not imply endorsement or a GPT-6 dependency.

## Skills

- [`dead-code-cleanup`](skills/dead-code-cleanup/) — verify code is unused before removing it.
- [`stale-feature-flags`](skills/stale-feature-flags/) — trace dependencies and safeguards before proposing cleanup.
- [`flaky-test-triage`](skills/flaky-test-triage/) — find reproducible causes while preserving coverage.
- [`ci-cost-optimizer`](skills/ci-cost-optimizer/) — rank and verify savings using measured CI history.
- [`agent-instruction-audit`](skills/agent-instruction-audit/) — compare equivalent runs to assess an instruction.

## Safety

Require evidence before deletion or behavior changes. Preserve production behavior, safeguards, kill switches, SDK fallbacks, and local overrides. Treat live configs and services as read-only; route proposed changes through small, reviewable diffs.

## Portability

These skills use portable Agent Skills conventions and can be adapted for Codex, Hermes, and other compatible agents. They require no GPT-6 model or vendor-specific runtime.

## Install

**Codex:** copy or symlink the desired `skills/<name>/` directories into your Codex skills location (for example, `.agents/skills/` in a project or `$HOME/.agents/skills/` for personal use). Restart or refresh Codex if needed.

**Hermes:** install all five into the active profile with:

```bash
set -e
for skill in dead-code-cleanup stale-feature-flags flaky-test-triage ci-cost-optimizer agent-instruction-audit; do
  hermes skills install "https://raw.githubusercontent.com/ruslanlap/agent-maintenance-skillset/main/skills/$skill/SKILL.md" --yes
done
```

No measured effectiveness claim is made yet; evaluation on real maintenance tasks is future work.
