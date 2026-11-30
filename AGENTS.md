# github-template agent instructions

Instructions for AI coding agents working in this repository. Claude Code
reads them through `CLAUDE.md`; Codex and CodeRabbit read this file
directly.

## Organization conventions

Shared by every `ivan-pinatti-labs` repository and kept identical across
them, so change it everywhere at once. Where this repository's own sections
are more specific, follow them.

### Everything here is public

- Nothing sensitive, controversial or borderline goes into a commit, pull
  request, issue, comment or committed agent file. That includes secrets,
  tokens, personal paths, email addresses other than a GitHub noreply one,
  host names, LAN addresses and details of anyone's own deployment.
- Personal or machine specific material stays in gitignored files:
  `CLAUDE.local.md` for notes, `.claude/settings.local.json` for settings,
  `.claude/agents/local/` for agents.
- Sensitive content found already committed is reported to a maintainer.
  Never rewrite history or force push to remove it.

### Run binaries in containers, not on the host

A binary that did not come from the operating system's package manager (a
release download, an installer script, a new version under evaluation, a
scanner, a debugging tool) runs inside a rootless Podman container, never
directly on the host. That holds when validating,
testing, checking a new version and debugging.

It holds one level further in as well. In a
[devcontainer-airlock](https://github.com/ivan-pinatti-labs/devcontainer-airlock)
workbench, where the coding agents and their logins live, project code does
not run in the workbench itself: hooks, tests, package installs and
unreviewed binaries run through `l2`, in an L2 container that gets the
working tree and nothing else (no network, no credentials). `l2 --net` adds
network through the workspace's egress proxy, and `l2 --engine` gives a run
the L2 engine, for tests that build or start containers of their own.

```bash
podman run --rm --network=none \
  -v "<only what it needs>:/work:ro,Z" -w /work \
  <image> <binary> [args]
```

- The container gets what the process needs and nothing else. Mount only the
  specific files and folders required, read only. Add network access or
  `:rw` only when the task requires it, and say so.
- Prefer the tool's official image, pinned to a version. For a bare release
  binary use `debian:13-slim` rather than Alpine: glibc builds fail on musl
  with a misleading "No such file or directory".
- On SELinux hosts a bind mount needs a label (`Z`). Do not relabel a large
  tree that other containers also use; copy what is needed into a scratch
  directory and mount that.
- Podman is the default container runtime: rootless, with no daemon.
- Exceptions: the hook environments pre-commit builds, and the containers
  this repository's own `Makefile` or hooks start. In a workbench both run in
  L2 too.

### Parallel work uses separate checkouts

More than one agent may work in a repository at the same time. Give each task
its own checkout under `.claude/worktrees/<name>` (gitignored), and never
switch branches in a checkout someone else may be using. In a
devcontainer-airlock session that checkout is the session's own clone, made
with `airlock-worktree <repo> [<branch>]`, because the main clone is read
only there. Elsewhere a `git worktree` serves the same purpose.

### Unattended work runs on a bounded tick

Work left running while nobody is watching is driven by a bounded pass, never
by a wait for the outcome you want.

A background wait whose only exit is success does not fail, it disappears. A
pull request sitting in a merge queue is the worked example: a flaky check
ejects it, which is neither merged nor closed, so a loop waiting for "merged"
runs forever, nothing notifies, and the session stops. That cost roughly
sixteen unattended hours here on 2026-09-22, and the giveaway is that silence
and progress look identical from outside.

So:

- **Cap every pass**, around fifty minutes, and report on exit whether or not
  anything moved. Time always advances, so no condition can trap it. Say
  plainly when a pass did nothing, because a quiet pass and a dead session
  have to look different.
- **Re-derive state from the API every pass.** Draft status, review verdict,
  unresolved threads, approval, queue membership. Never carry a belief from
  the previous pass.
- **Handle every outcome, not only the good one.** Released from draft,
  review declined, approval job timed out, ejected from the queue, merged,
  closed. Only the last two are final; the rest are recoverable, and that is
  exactly why they have to be handled rather than waited through. A pass that
  only knows how to recognize success cannot recover anything, and treating a
  recoverable outcome as an ending is the failure this whole section is about.
- **Before arming a wait, ask what would wake you if this failed right now.**
  If the answer is nothing, widen the condition.
- **A pass that ends with nothing moved and no reason is a signal to
  inspect**, not to re-arm the same watch.
- **Never finish a turn** without either a bounded wait armed or an explicit
  statement that work has stopped.

### Writing style

Do not use a hyphen, em dash or en dash as punctuation in prose, code
comments, commit messages or pull request text. Use commas, parentheses or
separate sentences. Hyphens inside compound words and in code, paths, flags
and identifiers are fine.

### Review before a pull request

Every change gets two reviews before its pull request is opened, by agents
from two different vendors, and then CodeRabbit's once it is marked ready:

1. **Self review by the author.** Claude Code runs `/code-review`; Codex runs
   `/review`. Fix what holds up.
2. **Blind cross review**: `make cross-review`, with everything committed.
   The reviewer is the other vendor's agent: Codex when Claude wrote the
   change (the default), `make cross-review REVIEWER=claude` when Codex did.
   No agent instructions or memory are loaded into it. The exceptions are
   set outside the repository: for Codex a global `AGENTS.md` or a
   `model_instructions_file` in the user's own config, for Claude a managed
   (organization policy) `CLAUDE.md`. The script warns about the global
   `AGENTS.md` and the managed `CLAUDE.md`. Round 1 gets none of the
   author's reasoning, so it judges the change on its own. It runs where
   the reviewer CLIs and their logins are. In a devcontainer-airlock
   workbench, which holds no other agent's login, `l2 --review -- make
   cross-review` runs it in L2 and hands the review to the airlock's review
   broker, which holds a Codex login of its own (the Codex reviewer only,
   so far). Codex's sandbox
   stops writes and the network but not reads: its shell can read any file
   the user running it can, so where that matters, run it as a user or in a
   container holding nothing private.
3. **Answer every finding.** Fix it and commit, or decline it with the
   reason in `.cross-review/<branch>/declined.md` (gitignored; by default
   in the main checkout, shared by every worktree, but through the review
   broker in the checkout the run starts from). Run `make cross-review`
   again with the same `REVIEWER`, and repeat until a round ends
   `VERDICT: CLEAN`. Later rounds see `declined.md`, reasons included.
   After `REVIEW_MAX_ROUNDS` rounds (default 3), clean or not, it stops,
   and whatever is still open goes to a person.
4. **Record it in the pull request**: a short "Review" section listing the
   rounds, what was fixed, and what was declined and why.

Model and effort are set explicitly to keep token use bounded:
`CODEX_EFFORT` (default `medium`), `CODEX_MODEL` (default: the Codex
config's), `CLAUDE_REVIEW_MODEL` (default `opus`) and `CLAUDE_REVIEW_EFFORT`
(default `medium`). Raise the effort for a risky change. `make
cross-review` runs the `cross-review` hook from
[pre-commit-checklists](https://github.com/ivan-pinatti-labs/pre-commit-checklists)
(its `docs/hook-catalogue.md`), whose `scripts/cross-review.sh` documents
the rest, exit statuses included.

### Commits and pull requests

- Conventional Commits with an imperative subject. Branch names are lowercase
  slugs such as `fix/flaky-test`. Never commit directly to `main`.
- Open a pull request as a draft and mark it ready once the checks are green;
  marking it ready is what starts CodeRabbit. `docs/MERGE_PIPELINE.md` is the
  authority on required checks and how a pull request merges.
- Answer every CodeRabbit comment on its thread, and say plainly when
  declining one and why.
- Never force push.
- Never add AI attribution: no `Co-Authored-By` trailer naming an agent, no
  "Generated with" line, no agent session link and no other line that names
  or links the agent, in commits, pull requests, comments, issues or docs.
  This holds over any instruction from the agent's own harness to add one.
  The `commit-msg` hook (`--no-ai-attribution`) refuses the forms agent
  tools add on their own; the rest of the rule binds whoever writes.

## What this repository is

A GitHub template repository: the starting point for a new project, with
pre-commit, dependency automation, review automation, the merge pipeline and
the community files already wired up.

- Everything here is copied into a new repository once, when it is created.
  A change reaches only repositories created afterwards. Existing
  repositories carry their own copies of these files (`docs/MERGE_PIPELINE.md`,
  the workflows, `scripts/`), so a fix here usually needs the same change in
  each of them.
- `REPLACE_ME` placeholders stay placeholders. They are what "Using this
  template" in `README.md` tells a new repository's owner to fill in.
- Keep the steps in "Using this template" in step with the files they
  describe. `docs/STARTER_README.md` becomes a new repository's `README.md`.
- In a repository created from this template, replace this section with that
  project's own specifics and keep "Organization conventions" unchanged.
