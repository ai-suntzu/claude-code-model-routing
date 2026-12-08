---
name: claude-code-model-routing
description: Routes each Claude Code subtask to the cheapest model that still does the job, so the expensive model only plans and judges. Use when fanning work out to subagents, when token cost or usage limits matter, or when the user says "model routing", "cheaper model", "save tokens", "delegate this" or "which model should do this".
---

# Claude Code Model Routing

The expensive model earns its cost on judgment, not throughput. The orchestrator plans, delegates and judges. Workers on cheaper models do the bulk work.

## Delegation rules

- The orchestrator holds the plan, the scope statement and the quality bar. Judgment calls, synthesis and the final check stay with it. Never delegate those.
- Workers get narrow, fully specified tasks: exact inputs, exact deliverable, a done-when criterion, and what NOT to touch. If you cannot write the done-when, the task is not ready to delegate.
- Route each subtask to the cheapest model that clears it. The tier table is in [routing.md](routing.md).
- The orchestrator checks every worker's output before accepting it. A worker's own confidence counts for nothing.
- The maker never grades its own work: the checker is a different model or a runnable test.

## How to apply

1. Before fanning out, tag each subtask with a model and effort, plus a one-line reason for any downgrade.
2. Scouts (search, rename, run existing tests, extraction) go to the small model at low effort.
3. Builders go to the mid model at medium effort. Escalate one task to the top model only if you flag it critical.
4. Reviewers are the top model, or two mid-model reviewers on a high-stakes call.
5. When unsure, pick the mid model. Rework costs more than the price gap.
