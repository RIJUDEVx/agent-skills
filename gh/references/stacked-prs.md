# Stacked pull requests (`gh stack`)

`gh stack` is an official `gh` extension (github/gh-stack), not a core command;
run `gh stack <command> --help` before relying on flags, since it is early and
subject to change. It chains branches into a stack of PRs, each with its own
number and URL, where every PR's base is the one below it.

- `gh stack init [branches...] [-b <trunk>]` starts a stack (or adopts existing
  branches, bottom to top) based on the default branch.
- `gh stack add [-A] [-m "<message>"] [branch]` adds a layer on top. `-A` stages
  all changes; `-m` commits staged changes and can auto-generate a branch name.
- `gh stack submit [--auto] [--open]` pushes every branch, creates missing PRs,
  and retargets existing PRs at their new bases. In a non-TTY context the editor
  is skipped: titles are auto-generated and new PRs are drafts unless `--open`
  is passed. Pass `--auto` explicitly to be independent of whether a TTY is
  present.
- `gh stack sync [--prune]` fetches, cascade-rebases the branches onto updated
  parents, pushes with `--force-with-lease --atomic`, and syncs PR state.
  `--prune` deletes local branches for merged PRs. A local/remote divergence
  aborts in non-interactive contexts, so do not expect it to resolve itself.
- `gh stack view [--short|--json]` shows branches and PR status; `--json` is the
  machine-readable form to use from scripts. `gh stack checkout <stack-number|pr-number|pr-url|branch>`
  switches stacks (a bare number is a stack number first, then a PR number).
- `gh stack modify` is an interactive TUI to drop, fold, insert, reorder, or
  rename layers; run `gh stack submit` afterward to push the result.
  `gh stack unstack [<stack-number>] [--local]` removes local tracking and
  unstacks on GitHub (`--local` only removes tracking). Queued or auto-merge PRs
  are left stacked by GitHub.

