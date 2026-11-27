# Engineering Handoff

`engineering-handoff` is a Codex skill for resuming engineering work. It reads the current Git state, task decisions, and verification records to explain what is ready, which checks still apply, and what to do next.

## Install for Codex

Run this from the project where you want to use the skill.

```sh
npx skills add rallyivelt-eng/engineering-handoff --skill engineering-handoff --agent codex
```

To install from a local checkout, pass the source directory instead.

```sh
npx skills add "/absolute/path/to/engineering-handoff" --skill engineering-handoff --agent codex
```

Both commands install the skill into the current project's `.agents/skills/` directory. Installation requires Node.js 22.20 or later and npm. The skill uses Git and the project files and check records available to Codex. It also works in projects without the Engineering Harness CLI.

## Use it

Open the project in Codex and try:

> $engineering-handoff Help me resume the checkout refactor. Use the implementation plan and available test reports. Tell me which results apply to the current checkout and what I should do next. Keep this read-only.

The handoff summarizes the goal and candidate, the results of required checks, and the next step or blocker. It keeps historical, failed, skipped, and unverified checks visible. For example, if the Git commit stays the same but a test input has changed, the previous pass becomes historical evidence for that input.

## License

[MIT](LICENSE). The license notice is included in the installed skill directory.
