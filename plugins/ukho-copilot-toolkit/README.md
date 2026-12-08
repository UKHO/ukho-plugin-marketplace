# UKHO Copilot Toolkit

Run the RPIR (Research, Plan, Implement, Review) lifecycle with coordinator
agents, specialist workers, and supporting skills.

The agents and skills come from the UKHO Copilot Toolkit's distributed RPIR
set. Each phase saves a numbered Markdown record (Research brief,
implementation plan, implementation report, Review report) and you move between
phases manually.

| Asset | Job |
|---|---|
| [rpir-research](skills/rpir-research/SKILL.md) | Start RPIR Research discovery for an objective |
| [rpir-plan](skills/rpir-plan/SKILL.md) | Start RPIR Plan from a Research brief or chosen Review scope |
| [rpir-implement](skills/rpir-implement/SKILL.md) | Start RPIR Implement for an approved Plan |
| [rpir-review](skills/rpir-review/SKILL.md) | Admit an implementation report to independent RPIR Review |
| [rpir-remediate-review](skills/rpir-remediate-review/SKILL.md) | Resume Implement for supported Review corrections |
| [RPIR Research](com.github.copilot/agents/research.agent.md), [Plan](com.github.copilot/agents/plan.agent.md), [Implement](com.github.copilot/agents/implement.agent.md), [Review](com.github.copilot/agents/review.agent.md) | Phase coordinator agents |
| [Other agents](com.github.copilot/agents/) | Investigators, analysts, reviewers, workers, Script Runner, and Stage Assurance, used by the coordinators |
| [Other skills](skills/) | Shared lifecycle, question, ADR, checkpoint, planning, implementation, review, test, and Copilot artifact authoring methods |

The Toolkit's `lifecycle-records` scoped instruction is included as the
[lifecycle records reference](skills/rpir-lifecycle-core/references/lifecycle-records.md)
in `rpir-lifecycle-core`, because plugins can't ship scoped instructions.

## Install

```sh
copilot plugin marketplace add UKHO/ukho-plugin-marketplace
copilot plugin install ukho-copilot-toolkit@ukho-plugin-marketplace
```

## Try it

Select the **RPIR Research** agent first, then run:

> /rpir-research Add input validation to the export command.

The stage skills don't select an agent for you; each one stops if the matching
RPIR coordinator isn't the active agent.

The coordinators write lifecycle records only in your workspace. They make
local Git checkpoints only when an approved Plan allows them, or when you
explicitly grant a bounded checkpoint for a saved Research, Plan or Review
record. The agents request the `fusion` model, which your host might not offer.
