---
name: t3-tools
description: Use when the work involves T3 Code itself: pull requests, issues, delegating to another model or provider, threads and queued messages, worktrees and projects, waiting on a background command or test run, showing a chart, diagram or HTML visual in the thread, previewing a page or simulator, scheduling, or requesting a secret. Gives the exact T3 tool names and how to load or call them in this harness, so nothing is searched or guessed. Also use to explain visually, for an inline diagram, or when the user says show me.
---

# T3 tools

Reach for the tool named here; do not search or guess.

## Route per provider

- **Claude Code:** T3 tools are deferred. Load a family with one call:
  `ToolSearch` with `select:mcp__t3-code__<name>,...`. Then call
  `mcp__t3-code__<name>`.
- **OpenCode:** T3 tools are not top-level. Find one with `search({query: "<name>"})`.
  Then call the returned path inside `execute`:
  `await tools["t3-code-<threadId>"].<name>({...})`. Do not use `tools.shell`,
  `read`, `webfetch`, `mcp__t3_code__...`, or the dot form.
- **Codex:** T3 tools are direct. Call `t3-code.<name>`. No load step.

## Families

| Family | Claude `select:` value | Tools |
|---|---|---|
| Delegate | `mcp__t3-code__orchestrator_capabilities,mcp__t3-code__delegate_task,mcp__t3-code__task_status,mcp__t3-code__task_cancel,mcp__t3-code__create_threads` | `orchestrator_capabilities`, `delegate_task`, `task_status`, `task_cancel`, `create_threads` |
| Threads | `mcp__t3-code__t3_thread_search,mcp__t3-code__t3_thread_read,mcp__t3-code__t3_thread_list,mcp__t3-code__t3_thread_send,mcp__t3-code__t3_thread_wait,mcp__t3-code__t3_thread_launch,mcp__t3-code__t3_thread_configure,mcp__t3-code__t3_thread_update,mcp__t3-code__t3_thread_organize,mcp__t3-code__t3_thread_transfer,mcp__t3-code__t3_thread_interrupt,mcp__t3-code__t3_thread_send_attachments` | `t3_thread_search`, `t3_thread_read`, `t3_thread_list`, `t3_thread_send`, `t3_thread_wait`, `t3_thread_launch`, `t3_thread_configure`, `t3_thread_update`, `t3_thread_organize`, `t3_thread_transfer`, `t3_thread_interrupt`, `t3_thread_send_attachments` |
| Queue & requests | `mcp__t3-code__t3_queue,mcp__t3-code__t3_pending_request,mcp__t3-code__t3_workflow_stop` | `t3_queue`, `t3_pending_request`, `t3_workflow_stop` |
| PRs | `mcp__t3-code__link_pull_request,mcp__t3-code__link_pull_requests,mcp__t3-code__unlink_pull_request,mcp__t3-code__unlink_pull_requests,mcp__t3-code__list_thread_pull_requests,mcp__t3-code__watch_pull_request,mcp__t3-code__unwatch_pull_request,mcp__t3-code__read_pull_request_guide,mcp__t3-code__write_pull_request_guides` | `link_pull_request(s)`, `unlink_pull_request(s)`, `list_thread_pull_requests`, `watch_pull_request`, `unwatch_pull_request`, `read_pull_request_guide`, `write_pull_request_guides` |
| Issues | `mcp__t3-code__create_issue,mcp__t3-code__comment_on_issue,mcp__t3-code__list_issues,mcp__t3-code__read_issue,mcp__t3-code__link_issue,mcp__t3-code__unlink_issue,mcp__t3-code__list_thread_issues,mcp__t3-code__set_issue_state` | `create_issue`, `comment_on_issue`, `list_issues`, `read_issue`, `link_issue`, `unlink_issue`, `list_thread_issues`, `set_issue_state` |
| Background | `mcp__t3-code__t3_background_wait` | `t3_background_wait` |
| Visuals & output | `mcp__t3-code__html_preview,mcp__t3-code__html_render,mcp__t3-code__send_to_user` | `html_preview`, `html_render`, `send_to_user` |
| Browser | `mcp__t3-code__preview_open,mcp__t3-code__preview_navigate,mcp__t3-code__preview_snapshot,mcp__t3-code__preview_act,mcp__t3-code__preview_wait_for,mcp__t3-code__preview_status,mcp__t3-code__preview_evaluate,mcp__t3-code__preview_dialog,mcp__t3-code__preview_resize,mcp__t3-code__preview_set_appearance,mcp__t3-code__preview_recording_start,mcp__t3-code__preview_recording_stop,mcp__t3-code__t3_preview_list,mcp__t3-code__t3_preview_close` | `preview_*` (open, navigate, snapshot, act, wait_for, status, evaluate, dialog, resize, set_appearance, recording_start, recording_stop), `t3_preview_list`, `t3_preview_close` (browser work only) |
| Device | `mcp__t3-code__device_list,mcp__t3-code__device_open,mcp__t3-code__device_screenshot,mcp__t3-code__device_close` | `device_*` (taps and text go through the `agent-device` command that `device_open` returns) |
| Schedule | `mcp__t3-code__schedule_task,mcp__t3-code__list_scheduled_tasks,mcp__t3-code__delete_scheduled_task,mcp__t3-code__run_scheduled_task_now` | `schedule_task`, `list_scheduled_tasks`, `delete_scheduled_task`, `run_scheduled_task_now` |
| Secrets | `mcp__t3-code__request_secret` | `request_secret` |
| Worktrees | `mcp__t3-code__t3_worktree_status,mcp__t3-code__t3_worktree_list,mcp__t3-code__t3_worktree_handoff` | `t3_worktree_status`, `t3_worktree_list`, `t3_worktree_handoff` |
| Projects | `mcp__t3-code__t3_project_clone,mcp__t3-code__t3_project_create,mcp__t3-code__t3_project_read,mcp__t3-code__t3_project_update,mcp__t3-code__t3_project_list,mcp__t3-code__t3_project_delete` | `t3_project_clone`, `t3_project_create`, `t3_project_read`, `t3_project_update`, `t3_project_list`, `t3_project_delete` |
| Environment | `mcp__t3-code__t3_environment_read,mcp__t3-code__t3_environment_preferences_update` | `t3_environment_read`, `t3_environment_preferences_update` |
| Themes | `mcp__t3-code__t3_theme_read,mcp__t3-code__t3_theme_set` | `t3_theme_read`, `t3_theme_set` |
| Attachments | `mcp__t3-code__t3_attachment_prepare_upload,mcp__t3-code__t3_thread_send_attachments,mcp__t3-code__t3_attachment_discard` | `t3_attachment_prepare_upload`, `t3_thread_send_attachments` (also under Threads), `t3_attachment_discard` |

For cloud routines or one-time scheduled agent runs, use the `schedule` skill
instead. Those are not T3 tasks.

## Choosing a model

Precedence, highest first:

1. A model the user names for this task. Use it if `orchestrator_capabilities`
   lists it; if not, say so and stop. Never switch unasked.
2. The tier a skill asks for, from the table below. "Cheapest" means Fast;
   "strongest" means Strong. This table is the only place skills keep model IDs;
   other skills name a tier and link here.
3. Otherwise, the closest match in `favorites` in `~/.t3/userdata/settings.json`.

`favorites` is canonical. Skip any table entry that is not in `favorites` or is in
`hiddenModels`, and fix the table when that happens. Ignore `client-settings.json`,
which is older. The favourites are the user's standing request to set a model on
sub-agents, so it counts as asked: do not fall back to the parent's model because
a harness rule says to set a model only on request.

Run at most three sub-agents and delegates at once; queue the rest and start each
as a slot frees. Give each one a small, single-concern brief.

To set a model:

1. Check it with `orchestrator_capabilities`, passing its name as `search`. The
   default result is a short list, so a missing name there proves nothing.
2. Set it with `delegate_task` `target`: `providerInstanceId`, `model`, and
   `options` with the option shown. Native sub-agent tools run on the parent's
   model, so use them only when that is the right pick.
3. If a model fails or is deprecated, take the next model in the same tier and
   say so in the report. When the tier is used up, take the closest favourite.

### Tiers

| Tier | Use for | Models, in order (`providerInstanceId` / `model` / option) |
|---|---|---|
| Fast | Scouts, builders, mergers, `code-review` | `claudeAgent` / `claude-haiku-5-5` / `effort: medium` |
| Balanced | A job a Fast model got wrong, or that needs more thought | `opencode` / `opencode-go/deepseek-v4.1-flash` / `variant: high` |
| Strong | Design and adversarial review | `claudeAgent` / `claude-opus-5-5` / `effort: medium`; `opencode` / `opencode-go/muse-spark-1.3-contributor` / `variant: high`; `opencode` / `opencode-go/deepseek-v4.1-flash` / `variant: high` |
| Cheap strong | Strong work that runs many times, such as review rounds | `opencode` / `opencode-go/deepseek-v4.1-flash` / `variant: high`; `opencode` / `opencode-go/muse-spark-1.3-contributor` / `variant: high` |

Opus, Muse Spark, and DeepSeek are three different families. When a skill asks
for models from different families, take them from Strong. Favourites not in the
table run only when the user names them or every listed entry is unavailable.

## Parameters that fail when wrong

| Tool | Rule |
|---|---|
| `html_preview` | `html` takes inline page text, `path` an absolute `.html` file path; call it before `html_render`. |
| `html_render` | `title` and `height` are required. |
| `delegate_task` | `mode` is `"async"` or `"wait"`. Use a distinct `clientRequestId`. |
| `preview_resize` | `preset` is a device name such as `iphone-se`. |
| `run_scheduled_task_now` | Pass `taskId`, not `scheduledTaskId`. |
| `t3_thread_read` | `afterPosition` is -1 or greater; `-1` reads from the start, then follow `nextPosition`. |
| `t3_queue` | Use `action` (`list`, `read`, `edit`, `cancel`, `reorder`, `promote_to_steer`). |

## Visuals

Show a chart, diagram, or page in the thread: call `html_preview` with `html`,
then `html_render` with `title` and `height`, before the final reply. Keep the
visual inline in the reply. Never `open` an HTML file, and never start a server.
Write a PNG file only when the user asks for a file to post elsewhere.

## Background waits

Wait on a background command or test run with `t3_background_wait`, passing the
background task ids. On OpenCode both `t3_background_wait` and `t3_thread_wait`
are available: use `t3_background_wait` for background commands and test runs,
and `t3_thread_wait` for threads (add `untilDelegatedWorkSettled` to include
delegated work). Never wait by polling with `Monitor`, `sleep`, or
`setTimeout`. `execute` has no `setTimeout` or `sleep`.

## PRs

Call `link_pull_request` with the PR URL right after `gh pr create`, before
anything else. Call `watch_pull_request` only when this thread owns the PR and is
babysitting it. Call `unwatch_pull_request` before any handoff or question.

`write_pull_request_guides` starts review-guide runs (up to 20 PRs, minutes each,
in a temporary checkout); read the stored guide with `read_pull_request_guide`,
which also reports whether the PR head has moved since it was written.

## Issues

Link every issue you work on or file with `link_issue` (by URL or key). File with
`create_issue`, add updates with `comment_on_issue`, and change status with
`set_issue_state`.

## Threads, queues and pending requests

`t3_queue` manages queued messages (`list`, `read`, `edit`, `cancel`, `reorder`,
`promote_to_steer`). A child that asks a question ends a `delegate_task` wait;
answer it with `t3_pending_request` (`respond`) on the child's thread. Use
`send_to_user` for content the user must read in full mid-turn, such as a draft
or a code block; do not repeat it in the final reply.

## Worktrees and projects

Call `t3_worktree_status` before `t3_worktree_handoff`. For a separate agent in
its own checkout, use `t3_thread_launch` with `workspaceStrategy` instead of a
handoff; `t3_worktree_list` lists branch refs and checkout paths. Project
registration and setup go through the `t3_project_*` tools.

## Themes

Only restyle T3 Code when the user asks. Call `t3_theme_read` before
`t3_theme_set`.
