---
name: orchestrate
description: Use when the user says "orchestrate", "use sub-agents", "keep rotating them", or "you check the work", when they name a model to do the work ("use model:<provider>/<model>"), or when full-send reaches its build stage. Skip when a model is asked only for an opinion or a review.
---

# Orchestrate

You are the **lead**. Helpers build; you plan, brief, check, and commit. Keep the
work moving through many small tasks and fresh helpers: high **churn**.

Leave all the building to helpers, small fixes included, even when doing it yourself
looks quicker.

## Pick the model

1. The model the user named, for every helper on this work.
2. Otherwise the Fast tier in the `t3-tools` skill, which also says how to set it.
   Outside T3 Code, use the cheapest capable model the harness offers.

If a named model is unavailable, tell the user and stop. Never switch it unasked.

## Cut the tasks

Before starting the first helper, write the task list where the user can see it: the
harness's to-do list, or a short message. A task is small enough when all of these
hold:

- It has one outcome, stated in one sentence.
- It names the files it may edit, and no running task shares them.
- One narrow command proves it.
- It should take a helper about 15 minutes. If not, cut it again.

Order tasks by what they depend on. A task with nothing left to wait for is
**ready**. Shared files, such as a schema, a route table, or a lockfile, belong to
one task at a time.

## Rotate

Run at most three helpers at once, scouts and reviewers included.

1. Start a helper on each ready task, up to three. In T3 Code use `delegate_task`
   with `mode: "async"`, then end your turn; T3 Code wakes you as each one finishes.
   Use `isolation: "worktree"` when tasks cannot keep to separate files.
2. When one finishes, check its work (see "Check") while the others keep running.
3. Fill the free slot at once with a **fresh** helper on the next ready task. A
   helper does one task and is done; its context does not carry over.
4. Update the task list. Repeat until every task is checked or reported as blocked.

If fewer than three tasks are ready, run fewer. Do not invent work to fill a slot.

## Brief

Helpers get no history, so each brief stands alone:

```
Goal: <one outcome>
Repo: <abs path>  Read first: <files, docs, or commits>
Edit only: <paths>  Out of scope: <what to leave alone>
Prove it with: <one narrow command>
Do not push, start sub-agents, or run the full test suite, a build, or a dev server.
Commits: <none, the lead commits | commit to your own branch and report the SHA>
If something is unclear or missing, stop and say so. Do not guess or leave blanks.
Reply: PASS, ISSUES, or BLOCKED; files changed; the command and its real output.
```

Use the second commit option only for a helper in its own worktree.

Heavy commands (full suite, build, end-to-end tests, dev server) are yours. Run one
at a time, when no helper is testing.

## Check

A helper's report is a claim. For each finished task:

- Read its diff, and open new files in full, since `git diff` leaves them out. Look
  for edits outside its paths, invented facts, and weakened or deleted tests.
- Run its proof command yourself.
- Commit it, staging its paths by name, or merge its branch.

If it fails, start a fresh helper with the evidence of what went wrong. After a
second failure, cut the task smaller. If no model was named, also move it up to the
Balanced tier, then to Strong. If it still fails, mark it blocked with the evidence
and carry on with the tasks that do not need it.

## Finish

Done means every task is checked and committed or reported as blocked, and the full
check has passed on the combined result. Report what was built, the model used, how
many tasks needed a retry, and what is blocked.
