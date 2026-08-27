---
name: jujutsu
description: >
  Guides AI agents to use Jujutsu (jj) for robust, safe, and clean version
  control in non-interactive / headless environments. Covers co-habitation
  safety with Git, non-interactive command guards, conflict resolution, and
  common command patterns.
---

# Jujutsu (jj) Version Control System Skill Instruction

This skill guides AI agents to use Jujutsu (jj) for robust, safe, and clean version control in unattended or headless environments. Jujutsu operates differently from Git: there is no staging area, the working copy is itself a live commit, and conflict states are recorded as first-class revisions.

> [!CAUTION]
> **CO-HABITATION POLICY (GIT MUTATION RESTRICTION)**
>
> If a `.jj/` directory exists, this is a Jujutsu repository. Even in a colocated Git environment (`git.colocate = true`), **do not use raw Git mutation commands** (`git add`, `git commit`, `git checkout`, `git switch`, `git reset`, `git restore`, `git clean`, `git branch`, `git tag`, `git push`, `git pull`, `git fetch`, `git merge`, `git rebase`, `git stash`).
>
> While colocated repositories technically permit Git/JJ interoperation, mixing mutation authorities introduces unnecessary state ambiguity and divergence risk. All VCS mutations must go through `jj` commands.
>
> Read-only `git` commands that do not modify worktree files or refs (`git status`, `git diff`, `git log`) are acceptable when necessary, but prefer the equivalent `jj` commands. Subcommands such as `jj --no-pager git push` and `jj --no-pager git fetch` are native `jj` operations, not raw Git invocations.

---

## 1. Headless / Unattended Execution Guards

To prevent terminal hanging (lockups) and interactive prompt blocking in headless agent sessions, strictly adhere to these invariants:

1. **Global `--no-pager` Invariant**:
   In unattended execution, invoke `jj` with `--no-pager` globally:
   ```bash
   jj --no-pager <command>
   ```
   Do not attempt to predict whether a particular command will invoke a pager. Even short commands (e.g., `jj --no-pager bookmark --help` or error messages) can trigger a pager (like `less`) and permanently hang headless agents.

2. **Inline Messages for All Modifications**:
   Always pass messages inline using `-m` or `--message`. Never invoke bare mutation commands that open an interactive editor:
   ```bash
    jj --no-pager describe -m "feat(scope): concise description"   # NOT: jj --no-pager describe
    jj --no-pager squash -m "refactor: squash into parent"         # NOT: jj --no-pager squash
    jj --no-pager commit -m "feat(scope): description"             # Shorthand for describe + new
   ```

3. **Strict Ban on Interactive TUI Commands**:
   In unattended / headless agent sessions, never invoke interactive TUI commands that require interactive terminal input:
    - **Do NOT run `jj --no-pager split`**
    - **Do NOT run `jj --no-pager squash -i`**
    - **Do NOT run `jj --no-pager diffedit`**
    - **Do NOT run `jj --no-pager resolve`** (resolves conflicts via external interactive merge tools)

   Use non-interactive alternatives where applicable: inspect changes with `jj --no-pager diff --git`, edit files directly, target revisions explicitly with `jj --no-pager new` or `jj --no-pager describe`, use `jj --no-pager squash -m` instead of interactive selection, and resolve conflicts manually.

4. **Non-Interactive Signing Policy**:
   If local revision mutation triggers an interactive signing backend (such as Touch ID, GPG prompts, or hardware tokens), use a non-interactive signing policy such as:
   ```bash
    jj --no-pager --config 'signing.behavior="drop"' <command>
   ```
   *Semantic Caveat*: Rewriting a revision with `drop` drops any existing cryptographic signature on that revision. Do not treat this as a waiver to publish unsigned commits when repository policy strictly requires signed commits. For publishing, Jujutsu's `git.sign-on-push` configuration can defer batch signing to push time.

5. **Post-Mutation Verification**:
   After executing history rewrites (`squash`, `abandon`, `rebase`, `restore`), always run `jj --no-pager status` to verify repository sanity and ensure no accidental divergences occurred.

---

## 2. Core Mental Model

Do not translate Git habits mechanically into Jujutsu. Think in terms of a live working-copy commit (`@`), stable change IDs, revsets, and explicit operations.

- **The Working Copy is a Commit (`@`)**:
  In Jujutsu, the working directory is always a live commit. File modifications made on disk are automatically and continuously amended into `@`. There is no index, staging area, or `git add` step.

- **Change IDs vs. Commit IDs**:
  - **Change ID** (e.g., `kntqzsqt`): Represents the *logical change* and remains stable across rebases, edits, and squashes. Use Change IDs when referencing or targeting revisions across operations.
  - **Commit ID** (e.g., `5d39e19d`): Represents the specific *content snapshot hash* and changes whenever content, parentage, or descriptions are updated.

- **Detached HEAD is Normal**:
  Do not attempt to fix "detached HEAD" warnings reported by Git-aware tools or prompts. Jujutsu manages working state directly through the `@` commit.

---

## 3. Revision Progression & Verification

### Neutral Commit Mechanics
Jujutsu provides modular primitives for revision progression. Upper-level governance policies (such as `AgentCommit` or `AgentPlaybook`) determine when descriptions are written and when revisions are sealed:
- `jj --no-pager new`: Spawns a new blank working-copy commit (`@`) on top of the specified or current revision.
- `jj --no-pager describe -m "<msg>"`: Sets or updates the description of the current or targeted revision.
- `jj --no-pager commit -m "<msg>"`: Convenience shorthand that describes the current working copy and immediately advances to a new blank `@` child.

### Repository Verification & Hook Caveat
Jujutsu does **NOT** automatically run Git pre-commit hooks.
- Execute repository-required verification (tests, linters, formatters) explicitly against the working copy:
  ```bash
  go test -v ./...
  npm test
  golangci-lint run
  ```
- **Read-Only `jj run` Verification**: For versions that implement this guard, if using `jj --no-pager run` to run checks across revisions, **always specify `--ignore-changes`**:
  ```bash
  jj --no-pager run --ignore-changes "go test ./..."
  ```
  *Critical*: Without `--ignore-changes`, `jj --no-pager run` will automatically amend any file modifications or artifacts produced by the command into the candidate revision!

---

## 4. Reversibility & Time-Travel (Op Log)

Every operation executed in Jujutsu is recorded in the operation log, making mistakes completely recoverable without data loss.

- **Immediate Undo**: Revert the last repository transaction:
  ```bash
  jj --no-pager undo
  ```
- **Operation History**: Inspect the timeline of repository operations:
  ```bash
  jj --no-pager op log
  ```
- **Time Travel**: Restore the entire repository to a previous point in time:
  ```bash
  jj --no-pager op restore <OPERATION_ID>
  ```
- **File Restoration**: Restore specific paths to parent state (`@-`) or from an explicit revision:
  ```bash
  jj --no-pager restore [paths]
  jj --no-pager restore --from <change_id> [paths]
  ```
  Review changes with `jj --no-pager diff` before restoring, as `restore` discards uncommitted path changes in `@`.

---

## 5. Bookmark & Remote Sync Safety

Jujutsu uses bookmarks to track and publish Git branches.

1. **Clean Workspace Check**: Run `jj --no-pager status` to verify no conflicts or accidental files exist.
2. **Point Bookmark at the Finalized Revision**:
   Before pushing, explicitly point the bookmark at the intended finalized revision using `bookmark set` (which creates or updates):
   - If the current revision was described and finalized, and the workflow subsequently created a blank child via `jj --no-pager new`, the finalized revision is `@-`:
     ```bash
     jj --no-pager bookmark set <name> -r @-
     ```
   - If remaining on the finalized revision without spawning a child, target `@`:
     ```bash
     jj --no-pager bookmark set <name> -r @
     ```
   *Do not use `bookmark move --to @` on a blank child created after finalization.*
3. **Track Remote Bookmarks**: If a remote bookmark exists, track it:
   ```bash
   jj --no-pager bookmark track <name> --remote=origin
   ```
4. **Push Through Jujutsu**:
   ```bash
   jj --no-pager git push --bookmark <name>
   ```
   Do not run raw `git push` or `git pull`.

---

## 6. Non-Blocking Conflict Resolution

Conflicts in Jujutsu do not interrupt or block repository operations. Conflicted states are recorded directly as first-class revisions.

1. Run `jj --no-pager status` to identify files with conflicts.
2. **Do NOT run `jj --no-pager resolve`** in headless environments (it launches interactive merge tools like `vimdiff` or `meld` that will hang).
3. Open the conflicted file and manually resolve the diff by removing the conflict markers (`<<<<<<<`, `%%%%%%%`, `+++++++`, `>>>>>>>`).
4. Run `jj --no-pager status` to verify the conflict is resolved.

---

## 7. Headless Command Reference

| Action | Recommended Headless Command | Invariant / Purpose |
| :--- | :--- | :--- |
| **Check Status** | `jj --no-pager status` | Verify working copy state and conflict markers |
| **Inspect History** | `jj --no-pager log` | View revision graph and Change IDs |
| **Inspect Diff** | `jj --no-pager diff --git` | Inspect changes; `--git` format for standard patch view |
| **Create New Revision** | `jj --no-pager new` | Create a new working-copy revision |
| **Set Description** | `jj --no-pager describe -m "<msg>"` | Always inline message to avoid editor popups |
| **Commit & Advance** | `jj --no-pager commit -m "<msg>"` | Describe current `@` and advance to blank `@` child |
| **Read-Only Run** | `jj --no-pager run --ignore-changes "<cmd>"` | `--ignore-changes` prevents amending command side-effects |
| **Non-Interactive Signing** | `jj --no-pager --config 'signing.behavior="drop"' <cmd>` | Avoid Touch ID/hardware token lockup during local mutations |
| **Restore Files** | `jj --no-pager restore [paths]` | Revert modified paths in `@` to parent state |
| **Undo Operation** | `jj --no-pager undo` | Revert the last repository operation |
| **Set Bookmark** | `jj --no-pager bookmark set <name> -r @-` | Explicitly point bookmark at finalized parent revision |
| **Track Remote** | `jj --no-pager bookmark track <name> --remote=origin` | Track upstream branch before pushing |
| **Push to Remote** | `jj --no-pager git push --bookmark <name>` | Push bookmark to remote repository |
