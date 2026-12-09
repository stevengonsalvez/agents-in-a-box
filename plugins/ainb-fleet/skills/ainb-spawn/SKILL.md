---
name: ainb-fleet:ainb-spawn
description: |
  Spawn a coding-agent session correctly with `ainb run`: always into a git
  worktree, never bare into a plain checkout. Use whenever you are about to
  start a Claude/Codex/Gemini/Copilot session in a terminal. Prefer
  `--remote-repo owner/repo`, which clones and fetches for you, over
  hand-cloning a repo and passing the copy as `--repo`. Guards the invocations
  that silently produce a `(broken)` workspace row, two agents sharing one
  working tree, a `--parent` flag that never fires, or a teardown that cancels
  itself and leaks the session.
version: "0.1.0"
user-invocable: true
triggers:
  - ainb-fleet:ainb-spawn
  - ainb spawn
  - spawn a coding agent
  - run claude in a worktree
  - start an agent session
allowed-tools:
  - Bash
---

# ainb spawn, start a session correctly

One command, one decision: where the repo comes from. Getting it wrong shares a
working tree between two agents, nests a worktree inside a worktree, or leaves a
hand-made clone nobody cleans up.

## The three legal shapes

Remote repo (prefer this, no local checkout needed):

```bash
ainb run \
  --remote-repo shotclubhouse/shotclubhouse \
  --worktree --create-branch fix/issue-101 \
  --tool claude \
  --dangerously-skip-permissions \
  -p "$(cat /tmp/task-101.md)"
```

Fresh session off a local repo root. `ainb run` passes no base, so the new
branch is cut from that repo's LOCAL default branch: `main`, else `master`. Only
when neither `main` nor `master` exists does it use the checked-out branch, as a
last resort. Commits on a feature branch and uncommitted work are therefore NOT
carried into the new worktree. For work that exists only on this box (e.g. an
unpushed branch, uncommitted edits), run the agent in the worktree that already
holds it (shape 3) instead.

One exception to the base rule: if `--create-branch` names a LOCAL branch that
already exists, ainb reuses it as-is. No new branch is cut and nothing is
re-based on the default branch, so the worktree starts wherever that branch
already is. That branch must not be checked out in another worktree: git
refuses with `'<branch>' is already used by worktree at <path>` or, depending
on the git version, `'<branch>' is already checked out at <path>`.

```bash
ainb run \
  --repo /absolute/path/to/repo-root \
  --worktree --create-branch fix/issue-101 \
  --tool claude \
  --dangerously-skip-permissions \
  -p "$(cat /tmp/task-101.md)"
```

Existing task worktree (isolation already done, do not nest another):

```bash
ainb run --repo /absolute/path/to/existing/worktree --tool claude -p "$(cat task.md)"
```

Which local shape? One command decides it (`.git` is a *file* in a real worktree,
a *directory* in a normal clone):

```bash
test -f "$P/.git" && echo "worktree: pass bare" || echo "repo root: add --worktree --create-branch"
```

## `--remote-repo`, and why it beats cloning yourself

Accepts a GitHub `owner/repo` shorthand, which becomes
`https://github.com/owner/repo.git`, or an `https://` or SSH
(`git@host:owner/repo`) URL, used as the clone URL. ainb keeps ONE shared clone per repo
at `~/.agents-in-a-box/repos/<host>/<owner>/<repo>`, the same root the TUI
clones into, and adds a real git worktree off it per session:

```
--remote-repo shotclubhouse/shotclubhouse
        │
        ▼
┌────────────────────────────────────────┐  exists  ┌─────────────┐
│ ~/.agents-in-a-box/repos/              │─────────▶│ fetch       │
│   github.com/shotclubhouse/            │          └─────────────┘
│   shotclubhouse                        │  missing ┌─────────────┐
└────────────────────────────────────────┘─────────▶│ clone       │
        │                                           └─────────────┘
        ▼  git worktree add
~/.agents-in-a-box/worktrees/by-name/<repo>--<branch>--<shortid>
```

The clone happens once. A later run tries a fetch first, but a failed fetch only
logs a warning and the run carries on with whatever is cached. A fetch does NOT
mean a fresh base: see the first trap below.

`git clone` into `/tmp` and passing that as `--repo` gives the same repo a
second on-disk root that ainb does not manage. Nothing prunes it, and the
workspace list keys its groups on the source repo path, so it renders as two
identically-named rows.

Five traps:

- **A warm cache cuts the branch from a stale base.** `ainb run` passes no base,
  so the new branch is cut from the cache's LOCAL default branch (`main`, else
  `master`, else the cache's checked-out branch if neither exists).
  `git fetch --all --prune` only moves `origin/*`; it never advances that local
  branch. A cold clone is current, but every spawn after the first starts at
  whatever commit that local branch had when the cache was cloned. Plain git
  reproduces it: after upstream moved on, a worktree cut from local `main` sat 1
  commit behind the remote default branch. Do not trust the cache's `origin/HEAD`
  for the comparison: it is a symref set at clone time, and after an upstream
  default-branch rename it dangles or points at the old name. Ask the remote
  which branch is its HEAD instead, then compare against that branch's tracking
  ref. Run this one line in the worktree (`$WT` is the path `ainb run` prints as
  `Created worktree at:`). Each step is chained with `&&`, so an unreachable
  remote, an empty `DEF`, or a failed fetch stops it before anything moves. It
  prints how many commits the branch is behind, checks the branch is an ancestor
  of the fetched tip, then moves it there:

  ```bash
  DEF=$(git ls-remote --symref origin HEAD | awk '/^ref:/{sub("refs/heads/","",$2); print $2}') && [ -n "$DEF" ] && git fetch origin --prune && git rev-list --count HEAD..origin/"$DEF" && git merge-base --is-ancestor HEAD origin/"$DEF" && git merge --ff-only origin/"$DEF"
  ```

  Make it the first line of the task prompt, since the agent starts working as
  soon as `ainb run` returns. The ancestry check is the guard that no task
  commits exist yet. Tested in plain git: equal to the tip or behind it exits 0
  (the branch advances to the tip); AHEAD of the tip or diverged from it exits 1
  and leaves the branch alone. Without the check, a branch ahead of the tip would
  pass `--ff-only` as a silent no-op. **If it refuses (non-zero exit), stop and
  report; do not reset.** To check without moving, drop ONLY the final
  `git merge` clause and keep the `--is-ancestor` guard: the exit code then
  predicts whether the refresh would proceed (0 = it would, 1 = it would stop).
  Read the exit code, not the printed count: a branch ahead of the tip prints
  `0` and still exits 1.
- **`--remote-repo` alone does not isolate.** Without `--worktree` or
  `--create-branch` the agent runs in the shared cache checkout itself, the one
  clone every session on that repo shares. ainb prints a no-isolation warning on
  stderr and spawns anyway. Always pass `--worktree --create-branch <branch>`.
- **`--repo` wins.** Pass both and `--remote-repo` is ignored silently, no
  warning. Pass one.
- **A local path is refused, by design.** The error starts
  `--remote-repo needs a remote` and ends `Use --repo for a local checkout.`
  followed by `Got: <your value>`. Path-traversal values are refused too.
- **Owner case forks the clone root.** The path is owner-scoped, so `a/tools` and
  `b/tools` no longer collide, but `Owner/repo` and `owner/repo` clone twice into
  two roots that then render as two workspace rows. Match the case in
  `ainb favorites list`.

## Flags, and why

| Flag | Why |
|---|---|
| `--remote-repo <owner/repo>` | Preferred source. Clones once into `~/.agents-in-a-box/repos/<host>/<owner>/<repo>`, fetches after (the base can still be stale, see traps). Takes GitHub `owner/repo` shorthand or an `https://` or SSH URL, never a path. |
| `--repo <abs-path>` | A local checkout you must reuse: repo root, or an existing task worktree. Absolute, always. |
| `--create-branch <branch>` | Implies `--worktree` and names the branch. Prefer over bare `--worktree`, which invents `ainb/session-<shortid>`. |
| `--worktree` | Isolation. Lands at `~/.agents-in-a-box/worktrees/by-name/<repo>--<branch>--<shortid>`. |
| `--tool claude\|codex\|gemini\|copilot` | Which CLI to launch (default `claude`). |
| `--model <id>` | Passed through to the provider unchanged. Optional. |
| `--dangerously-skip-permissions` | Unattended runs only. |
| `-p "<task>"` | Initial prompt, sent once the input box is ready. |
| `--name <handle>` | Optional stable tmux handle. Legal: it changes the session/tmux name only, never `workspace_name`, and fleet routes on the tmux name. Prefer the minted name unless you want something to type at. |
| `--parent <session-id>` | Routes the child's completions to your inbox. Needs *your own* session id, which you must resolve (see below), not an env var. |

## Parent linkage, resolve your own id

There is **no `$AINB_SESSION_ID`**. ainb exports only `AINB_PARENT_SESSION` into
a session, and that holds the *parent's* id, not the session's own. Resolve
yours from the tmux session name:

```bash
MY_TMUX=$(tmux display-message -p '#{session_name}' 2>/dev/null)
MY_ID=$(ainb list --format json \
        | jq -r --arg t "$MY_TMUX" '.[] | select(.tmux_session_name == $t) | .session_id')

ainb run --repo "$REPO" --worktree --create-branch "$BRANCH" --tool claude \
  ${MY_ID:+--parent "$MY_ID"} -p "$(cat "$TASK_FILE")"
```

Empty `MY_ID` (not inside an ainb session) omits the flag and spawns unparented,
which is fine. The `${...:+...}` guard is not cosmetic: an unresolved id fails
two different ways, and only one of them is loud.

## Traps

| Trap | What happens | Do instead |
|---|---|---|
| `--repo <repo-root>` or `--remote-repo` with no `--worktree` / `--create-branch` | Agent runs in the repo's own working tree (for `--remote-repo`, the shared cache checkout); two agents stomp each other. The TUI used to render that row as `(broken)`; it now names it after the owning repo, so nothing in `ainb list` flags the mistake. | Add `--worktree --create-branch <branch>` |
| `--parent ""` (quoted, empty or whitespace-only) | Accepted by the parser, then trimmed and dropped by `ainb run`. The child spawns UNPARENTED, no warning, and its completions never reach your inbox. | `${MY_ID:+--parent "$MY_ID"}` so an empty id emits no flag |
| `--parent $MY_ID` unquoted with `MY_ID` unset (e.g. `"$AINB_SESSION_ID"`, which ainb never exports) | The token vanishes before clap sees it, so clap consumes the NEXT token as the parent id. Next token starts with `-`, or `--parent` was last: clap aborts with `error: a value is required for '--parent <PARENT>'`, exit 2, nothing spawns. Next token is a bare word (path, branch): clap swallows it as the parent id and the flag it belonged to is lost, corrupting the spawn. | Resolve `MY_ID` from the tmux name (above), then `${MY_ID:+--parent "$MY_ID"}` |
| `ainb kill <id>` / `ainb git cleanup` without `--force` | Both prompt `[y/N]` on stdin with no tty check. From a tool call the read returns empty, they print `Cancelled.` and exit 0, so the session leaks while you believe it is gone. | Always `--force` |
| `rm -rf <dir>` right after a bare `ainb kill` | Deletes the checkout out from under a still-live agent. | `--force`, then confirm via `ainb list` before deleting |
| `tmux new-session ... claude -p` for repo coding | No worktree, no session record, invisible to every fleet verb. | Use `ainb run` |

## Verify

```bash
ainb list --format json | jq -r '.[] | "\(.session_id)\t\(.workspace_name)\t\(.worktree_path)"'
ainb status <id>              # one-shot state
ainb logs <id> --lines 80     # recent output, -f to follow
ainb kill <id> --force        # teardown, exact id only; --force is mandatory here
ainb git cleanup --dry-run    # preview the worktree prune
ainb git cleanup --force      # perform it
```

`workspace_name == "(broken)"` means ainb could not resolve the session root to
a git repository at all: no ancestor directory holds a usable `.git`, and the
directory name carries no `<repo>--<branch>--<shortid>` hint to fall back on.
Kill it and respawn with `--worktree --create-branch`.

A plain checkout, or a subdirectory of one, is **not** broken. It resolves to the
repository that owns it and is labelled with that repository's name. It is only
unisolated, and `ainb list` will not tell you that, so a real-looking
`workspace_name` is not proof you passed the isolation flags.

## Note: subdirectory sessions carry the owning repo's name

Point `--repo` at a subdirectory of a checkout and the TUI workspace row shows
the **owning repository's** name, not the subdirectory's. That is intended (the
workspace row is the grouping key and the repo owns the group), but it reads as a
rename to anyone who remembers the old labels. Not a bug, and not a sign the
wrong path was passed.

## See also

- [`/ainb-fleet:standup`](../standup/SKILL.md) to confirm the session joined the fleet.
- `/coding-agent` (toolkit skill) for choosing between `ainb run`, a Task subagent, and raw tmux.
