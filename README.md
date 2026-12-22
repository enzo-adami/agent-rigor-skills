# agent-rigor-skills

These skills help coding and operations agents check effects before claiming them, separate observation from cause, stop looping, maintain shared files safely, and state their blind spots.

| Skill | What it does |
|---|---|
| `anti-theatre` | Do not show success, "updated" or "done" signals before the effect is observed; show pending, failed or unknown states instead. |
| `verify-before-conclude` | One verification lifecycle: check the target before acting, the deciding source before judging, and a fresh oracle before saying done. Keeps VERIFIED, INFERRED and UNKNOWN apart. Detailed phases are in `references/`. |
| `snapshot-not-cause` | A current state does not explain history. Check logs and change history before saying "never broken" or attributing a cause. |
| `anti-loop` | For long or multi-step tasks: fix the observable outcome, count progress against the outcome rather than the tool, pivot once, then deliver or hand over. |
| `constraint-report` | End non-trivial analyses with a short block naming what was maximized, what was not examined, and the weakest evidence. |
| `safe-file-write` | Inspect, act, verify when editing, copying or moving files: targeted edits, checksums, diffs, no blind overwrites. |
| [`maintenance-hygiene`](skills/maintenance-hygiene/SKILL.md) | Preview cleanup, protect paused work, and verify quarantine and restore without guessing how much space was freed. |

## Install

Each skill is a folder with a `SKILL.md` file (and optional `references/`). `SKILL.md` is a shared format, so the same folder works in all three agents. Copy the skill folders you want.

- Claude Code: into `~/.claude/skills/` (all projects) or `<project>/.claude/skills/` (one project).
- Codex: into `~/.codex/skills/` (recent versions also read `~/.agents/skills/`).
- Hermes Agent: into `~/.hermes/skills/` (a named profile reads `~/.hermes/profiles/<name>/skills/`), or add the clone's `skills/` folder to `skills.external_dirs` in Hermes' config.

For example:

```bash
cp -R skills/anti-loop ~/.claude/skills/
```

The skills refer to each other by name (for example `verify-before-conclude` mentions `snapshot-not-cause`), so installing the whole set is the simplest option.

A few rules mention native receipts that Hermes Agent produces (a `verified` flag on file writes, verification recipes). The skills say how to read those rules on other agents.

## Contributing

Issues and pull requests are welcome. What helps most is a case where a skill misfires in your agent: it triggers when it should not, misses a case, or makes the agent slower for nothing. An excerpt of the transcript, with anything private removed, is the best evidence.

## License

[MIT](LICENSE)
