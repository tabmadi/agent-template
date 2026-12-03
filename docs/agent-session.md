# Agent session

Every session of a coding agent runs this procedure, per [ADR-0800](adr/0800-agent-workflow.md). `AGENTS.md` names any step of this repo that runs before the board.

## Start

1. Run `tabflow next`. It prints the issue in In progress, each Waiting issue that can resume, and the top issue of Ready.
2. Take that issue, or the issue that the owner names. `tabflow show <ref>` prints it with its checkpoints and its open Todoist tasks. A ref is `#3` in this repo, or `owner/repo#3`.
3. Read only the ADRs and docs that the issue links to.
4. Run `tabflow start <ref>`.

When Ready is empty, do not invent work. Propose the next tasks to the owner, and file each one with `tabflow propose <repo> <title> <brief file> [labels]`. It goes to Inbox. The brief holds the goal, the acceptance criteria, the links, and the modes. The owner approves a task by moving it to Ready, or with `tabflow ready <ref>` in a session.

## Work

1. Do the work that the acceptance criteria ask for.
2. Run `just check` until it passes.
3. Commit with a Conventional Commits title only. Do not push.
4. Prepare each outward action in the mode that [the register of outward actions](reference/outward-actions.md) gives it.
5. In Confirm mode, show the exact content, target, and command. Wait for a yes.
6. In Handoff mode, write the package as a comment on the issue. File each step of the owner with `tabflow ask <ref> <text> [when]`. Attach each file of 5 MB or less to that Todoist task with `tabflow attach`, and put a larger file in `out/handoff/<issue number>/`.

## End

1. Add a checkpoint with `tabflow checkpoint <ref> <file>`: the state, the next step, and what blocks it.
2. Move what you learned into the ADR or doc that it belongs to.
3. Run `tabflow done <ref> <commit hashes>` when the acceptance criteria are met.
4. When the issue waits for the owner or for someone outside, file the action of the owner with `tabflow ask <ref> <text> [when]`. It moves the issue to Waiting. A wait for a reply gets the date of the next check.
5. Tell the owner what is done, and what waits for them.
