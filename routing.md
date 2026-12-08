# Model routing

Delegate each subtask down to the cheapest model that still does the job. Swap in whatever models you have.

## Tiers

| Tier | Role | Use for | Avoid for |
|---|---|---|---|
| Top model, high effort | Thinker, orchestrator, final judge | Planning, review verdicts, hard synthesis | Bulk edits, searches |
| Mid model | Default worker | Real logic, multi-file changes, reviews | Sole judge on high-stakes calls |
| Small model | Scouts, mechanical work | File search, rename, format, run existing tests, extraction | Anything needing design judgment |

## Rules

1. The orchestrator plans, delegates and integrates. It does not do bulk work itself.
2. Scouts are the small model at low effort: searches, inventory, extraction.
3. Builders are the mid model at medium effort. Escalate one task to the top model only if flagged critical.
4. The maker never grades its own work. Use the top model, or two mid-model reviewers, as checker.
5. A downgrade must be earned with a one-line reason showing the task is mechanical. When unsure, use the mid model: rework costs more than the price gap.

## Effort

- Low: routine, well-specified work, and any task run under the fable-mode discipline.
- Medium: moderate ambiguity, typical builds and reviews.
- High: genuinely hard, novel or high-stakes problems.
- Max: rare. It overthinks simple tasks, so never make it the default.

Running the five-gate loop at low effort roughly matches a bare top model at high effort, so lower the tier when the loop is on.
