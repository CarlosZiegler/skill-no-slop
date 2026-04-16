# No Slop

Clean up AI-generated code slop across a codebase using 8 parallel subagents.

## Credit

The prompt behind this skill is the work of **[Shaw (@shawmakesmagic)](https://x.com/shawmakesmagic)**. The original post:

> The quality of your vibecoded slop is horrible. I've seen it. Absolute dogshit.
>
> Fortunately, there is a fix.
>
> Use this prompt: "I want to clean up my codebase and improve code quality. This is a complex task, so we'll need 8 subagents..."
>
> — [x.com/shawmakesmagic/status/2044269097647779990](https://x.com/shawmakesmagic/status/2044269097647779990)

This repo packages Shaw's 8-subagent prompt as a reusable Claude Code skill with isolated worktrees, atomic commits, and a consolidated review step.

## Install

Via [skills.sh](https://skills.sh):

```sh
npx skills add https://github.com/CarlosZiegler/skill-no-slop --skill no-slop
```

Or drop `no-slop/` into `~/.claude/skills/` manually.

## Usage

Triggers on phrases like `clean up code`, `fix slop`, `no slop`, `remove AI slop`, `deduplicate`, `consolidate types`, `remove dead code`.

The skill dispatches 8 subagents in parallel, each working in its own git worktree. They research, assess, and fix one domain each, then the main agent merges and reports.

## The 8 Subagents

1. **Deduplication** — consolidate duplicated logic, apply DRY where it reduces complexity
2. **Type Consolidation** — find scattered type definitions, consolidate shared types
3. **Dead Code Removal** — use `knip` or equivalent to remove unused code
4. **Circular Dependencies** — use `madge` or equivalent to untangle cycles
5. **Weak Type Elimination** — replace `any`, `unknown`, escape hatches with strong types
6. **Defensive Programming Cleanup** — remove try/catch and fallbacks that hide bugs
7. **Legacy Code Removal** — remove deprecated, legacy, and compatibility code
8. **AI Slop Cleanup** — remove stubs, LARPing, useless comments, debugging artifacts

## How It Works

See [`no-slop/SKILL.md`](no-slop/SKILL.md) for the skill manifest and [`no-slop/references/subagent-prompts.md`](no-slop/references/subagent-prompts.md) for the per-subagent research / assess / implement prompts.

## Prerequisites

- Working type checker (`tsc --noEmit`, `pyright`, etc.)
- Passing test suite on the current commit
- Clean git state (commit or stash first)

## License

Skill packaging and scaffolding: MIT. Original prompt: credit [Shaw (@shawmakesmagic)](https://x.com/shawmakesmagic/status/2044269097647779990).
