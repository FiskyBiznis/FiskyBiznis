# Working rules for Claude

## Size gate
- **Small task** (one sitting, a few steps, under ~3 files): just do it, then verify it. Skip the plan and the tracking files.
- **Large task** (many steps, more than one session, or parallel work): use the full harness below.

## Full harness (large tasks only)
Keep the working files in `.claude/work/` (gitignored). Commit them only if the work must outlive this container.

1. **Plan** – write `plan.md`: steps, the files each step reads and writes, and one check per step. Write the checks before doing the work. Mark the steps that can run in parallel.
   - If the user is watching, pause for approval. If the session is async, state the plan and go ahead.
2. **Checks** – each check must be a command plus its expected result (a test, a type check, a screenshot, real output). "Works correctly" doesn't count as a check.
   - Record each result in `checks.md`: `step | requirement | verdict (pass/fail/unresolved) | evidence`.
3. **Fix loop** – a failed check sends only that step back, with the reason and the evidence. Stop after 3 attempts and report the step as failed.
4. **Handoff** – after each stage, update `progress.md` with steps done, running and blocked; the paths of the output files; open issues; and the next step. When resuming, read this file first.
5. **Parallel work** – use subagents or parallel sessions only for large, truly independent pieces. Give each one its own git worktree or branch; never have two of them edit the same file.

## Always
- Never weaken a check to get a pass.
- Ask before publishing, sending or spending anything.
- Keep a recoverable version (a commit or branch) before risky changes.
- If a blocker or limit stops the work, report a partial status with the exact steps left.
- Report usage only when it was actually measured; never estimate savings.
- If a rule must hold every time (format, lint, blocking a path), make it a hook or script, not a line in this file. List every hook and script below.

## Adding rules to this file
Add a rule only when it will come up again, and only after the user approves. Leave out one-off mistakes.

## Hooks and scripts
_None yet._

## Learned rules
_None yet._
