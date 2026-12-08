<p align="center"><img src="assets/social-preview.png" alt="claude-code-model-routing: route Claude Code subagents to the cheapest model that clears the task." width="100%"></p>

# claude-code-model-routing

**A Claude Code skill that sends each subtask to the cheapest model that still does the job, so Opus only plans and judges while Sonnet and Haiku do the bulk work.**

claude-code-model-routing is a free Claude Code skill for cutting token cost and staying under usage limits. It is a short set of delegation rules plus a three-tier routing table. It started as the delegation half of a personal Fable-mode setup and is now model-agnostic.

## Install (Claude Code)

```bash
# all projects
mkdir -p ~/.claude/skills/claude-code-model-routing
cp SKILL.md routing.md ~/.claude/skills/claude-code-model-routing/

# one project only
mkdir -p .claude/skills/claude-code-model-routing
cp SKILL.md routing.md .claude/skills/claude-code-model-routing/
```

On Windows PowerShell: `New-Item -ItemType Directory -Force $HOME\.claude\skills\claude-code-model-routing`, then copy both files into it. Restart Claude Code, then run `/claude-code-model-routing` or just say "route this to cheaper models".

## The tiers

| Tier | Role | Use for |
|---|---|---|
| Top model, high effort | Thinker, orchestrator, judge | Planning, review verdicts, hard synthesis |
| Mid model | Default worker | Real logic, multi-file changes, reviews |
| Small model | Scouts, mechanical work | Search, rename, run tests, extraction |

Details and the effort scale are in [routing.md](routing.md).

## FAQ

**How do I reduce Claude Code token usage?**
Keep the expensive model on planning and judging, and fan the bulk work out to subagents on cheaper models. This skill is the rule set for that.

**Which Claude model should do which job?**
Top model for planning and final judgment, mid model for real implementation, small model for search and mechanical edits. When unsure, use the mid model.

**Can a cheap model check its own work?**
No. The maker never grades its own work: use a different model or a runnable test.

**Is there a hard saving figure?**
No. Savings depend on how much of your work is mechanical. The rule is to downgrade only when you can say in one line why the task is mechanical.

**Related skills?**
[fable-mode-for-opus](https://github.com/ai-suntzu/fable-mode-for-opus) adds a verify-before-answering loop. [conserve](https://github.com/ai-suntzu/conserve) is a one-command token-budget mode.

## Topics

`claude-code`, `claude-skills`, `subagents`, `model-routing`, `token-optimization`, `claude-opus`, `claude-sonnet`, `claude-haiku`, `agentic-workflows`, `sun-tzu`

## More from AI Suntzu

- [fable-mode-for-opus](https://github.com/ai-suntzu/fable-mode-for-opus): make Opus, Sonnet or Haiku verify before answering.
- [debug-ai](https://github.com/ai-suntzu/debug-ai): find out why a Claude output missed your intent.
- [agentic-crew](https://github.com/ai-suntzu/agentic-crew): the LLM Council with hands, tools and work zones.

## License

MIT. See [LICENSE](LICENSE).
