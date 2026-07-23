# AGENTS.md

## What this repo is

A single-file Claude Code agent skill (`SKILL.md`) that builds UTM-tagged campaign URLs through an interactive guess-then-correct workflow. There is no build step, no scripts, and no generated content; the skill file is the product.

## Hard rules

1. Never remove the correction pause from the workflow. The skill's entire value is that the agent presents guesses and waits before emitting a final URL; any edit that lets the agent finalize on the first pass breaks the contract.
2. Keep the guess heuristics table and the conventions list in sync. If a convention changes (e.g. separator style, which params are omit-by-default), update both the table examples and the conventions bullets in the same commit.
3. `utm_term` and `utm_content` stay omit-by-default. Do not add guidance that emits all five params reflexively.
4. The frontmatter `description` must describe only when to use the skill (triggering phrases), never summarize the workflow — agents shortcut to the description and skip the body if it contains process.

## Conventions

- Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:`). Semantic Versioning. Keep a Changelog.
- GitHub Actions pinned to commit SHAs, not moving tags.
- Do not commit generated junk.
