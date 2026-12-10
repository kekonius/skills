# Rename `ship` to `land`

Decided 2026-12-10.

## Context

Claude Code gained a built-in `/ship` (and `/steward`). A user skill with the same name is no longer loaded: Claude Code reports "Not loaded: your /ship" and offers only renaming the skill or turning the built-in off. The two do different jobs. The built-in commits, pushes, opens a PR, reviews it, and watches it, and never merges. This repo's skill verifies, merges once CI is green, closes the issues, ticks the backlog, and deletes the branch.

## Decision

The skill is renamed `land`, because what it does is land the branch on the base branch. Every hand-off (`implement`, `implement-spec`, `contract-change`), the router, the READMEs, and `plugin.json` now name `land`. Turning the built-in off was rejected: it would need a settings change on every machine that installs the plugin, and a hand-off calling the Skill tool with "ship" would stay ambiguous.

ADRs 0001 and 0002 keep the name `ship` as written; read it as `land`.

## Consequences

- `/ship` now runs the built-in, which never merges. Type `/land` to merge.
- "Ship" stays a trigger word in `land`'s description, so asking in prose to ship a branch still reaches it.
