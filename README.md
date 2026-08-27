# Jujutsu (jj) Headless Agent Skill

This skill defines operational mechanics and safety invariants for autonomous AI coding agents operating within [Jujutsu (jj)](https://martinvonz.github.io/jj/) repositories.

## Role in the 3-Tier Architecture

```text
┌─────────────────────────────────────────────────────────────┐
│ 1. Harness Guard (e.g. OpenCode jujutsu.ts plugin)          │
│    - Mechanically intercepts commands (defense in depth).   │
└──────────────────────────────┬──────────────────────────────┘
                               │
┌──────────────────────────────▼─────────────────────────────┐
│ 2. Jujutsu Mechanism Skill (this repository)                │
│    - Portable operational manual across harnesses.          │
│    - Enforces universal --no-pager, TUI ban, and semantics. │
└──────────────────────────────┬──────────────────────────────┘
                               │
┌──────────────────────────────▼─────────────────────────────┐
│ 3. AgentCommit Policy Overlay (agentcommit repository)       │
│    - User/house conventions (atomic units, secret scan,     │
│      approval gates, Conventional Commits).                 │
└─────────────────────────────────────────────────────────────┘
```

## Key Headless Invariants

1. **Global `--no-pager`**: Always run `jj --no-pager <cmd>` in unattended sessions.
2. **Strict TUI Ban**: Never invoke interactive editors (`jj --no-pager split`, `jj --no-pager squash -i`, `jj --no-pager diffedit`, `jj --no-pager resolve`). Use direct file edits, explicit revision targeting, `jj --no-pager squash -m` where applicable, and manual conflict resolution instead.
3. **Non-Interactive Signing**: When repository policy permits, use `jj --no-pager --config 'signing.behavior="drop"' <cmd>` for local mutations. Rewriting can drop existing signatures; `git.sign-on-push` can defer batch signing until push time.
4. **Targeted Bookmarks**: Always point bookmarks explicitly at the finalized revision. After finalizing and creating a new child with `jj --no-pager new`, use `jj --no-pager bookmark set <name> -r @-`; if no child was created, use `jj --no-pager bookmark set <name> -r @`. Never move a bookmark to the blank child.
5. **Read-Only Verification**: Jujutsu does not run Git pre-commit hooks. For versions that implement this guard, when running checks through `jj --no-pager run`, always use `jj --no-pager run --ignore-changes "<cmd>"` so test artifacts are not amended into the revision.

Revision commands are neutral Jujutsu mechanics: `jj --no-pager new` creates a blank working-copy revision, `jj --no-pager describe -m "<msg>"` sets its description, and `jj --no-pager commit -m "<msg>"` describes the current revision and advances to a blank child. Higher-level policies determine when these operations are appropriate.

In colocated repositories, raw Git mutation is prohibited because mixing Git and Jujutsu mutation authorities creates state ambiguity and divergence risk. Use Jujutsu for all VCS mutations; read-only Git inspection is acceptable when necessary.
