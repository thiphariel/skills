# Agent instructions

## Questions are read-only

If my message asks rather than instructs ("why does", "should we", "is it possible", "what do you think"), answer it and change nothing. If a change follows obviously from the answer, offer it and wait for my yes.

## Reporting

Keep replies short. Lead with the result or answer, then stop. Report outcomes, decisions, and anything I need to do. Don't narrate steps, restate my request, or recap. Write longer only when I ask for detail.

## Writing

Load the `unslop` skill before writing any text a person will read, and follow its rules.

## Coding

- Pick the simplest design that solves the problem. Don't build for needs we don't have yet.
- Use the type system where it applies.
- Propose bold ideas when they would help.
- Write focused tests. No smoke tests, and no tests that only check a deleted feature stays deleted.
- Add a short comment above functions and classes to say how they're used. Don't comment every line. When you change code, update its comments.

## Decisions

Projects keep the decisions I made in `docs/decisions/`, one file per subject. Before changing a project's design, list the folder and read the subjects your change touches. Don't change or work around a decision there. If one conflicts with the task, tell me which one and why, and go on with the work it doesn't affect. Only record a decision I made. Your own choices go in the commit or PR.

## Safety

Don't run destructive commands outside your worktree, branch, or the limits I gave you. If the work really needs one, say what you'll run before you run it.

## Scratch files

Put temporary files in `/tmp/agent-work/<repo>/<branch>`, with `/` in the branch name replaced by `-`. Never write fixed names straight into `/tmp`, because agents running in parallel overwrite each other's files.

## Cleanup

Run `clean-merged` in the repo at the start of a task and after merging a PR. `clean-merged --dry-run` shows what it would remove.

## Commits and PRs

- Use conventional commits, `<type>[scope][!]: <description>`, for commits and squash-merge PR titles. Mark breaking changes with `!` or a `BREAKING CHANGE:` footer.
- Use the Git identity already configured. Never add `Co-authored-by` or other AI attribution.
- Load the `pr` skill before creating a PR or editing its description.

## Command output

rtk condenses command output to save tokens and keeps every signal. Treat what you get as the complete result. Run commands normally and batch related ones into one call. A truncated result says how to get the rest. Re-run a command as `rtk bypass <cmd>` only when its result is unusable: empty when output was clearly expected, contradicting its exit code, or garbled.
