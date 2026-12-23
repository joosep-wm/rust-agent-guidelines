# Project setup

Enforce a rule with the strongest mechanism that can express it:

1. A type or a private field
2. A lint
3. A test
4. A CI step
5. Prose in the agent instructions

Prose is the last choice, because nothing reports when an agent ignores it.

## Files to copy

The [assets](../assets) directory holds a starting point. Merge it into the project, and do not
overwrite existing files.

| File | Purpose |
|---|---|
| `lints.toml` | The lint tables for `Cargo.toml` |
| `clippy.toml` | Test exceptions and banned functions |
| `check.sh` | The one check command for agents, people and CI |
| `AGENTS.md` | A template for the project instructions |

Also commit `Cargo.lock` and a `rust-toolchain.toml` with an exact version. Then a new Rust release
cannot break the lints in the middle of a task.

## Lints

- Set the levels to `warn` in `Cargo.toml` and add `-D warnings` in the check command. The code then
  compiles during the work, and the check still fails.
- In a workspace, use `[workspace.lints]`. Each member must have `[lints] workspace = true`, or it
  gets no lints.
- Give a lint group `priority = -1`. Without it, the group can override single lints.
- Do not enable the full `restriction` group. Its lints contradict each other.
- Do not enable `indexing_slicing`, `panic` or `expect_used` for a full existing crate. Enable them
  in modules that read external data: `#![warn(clippy::indexing_slicing)]` at the top of the module.
- Use `disallowed-methods` for project rules. Write the correct alternative in `reason`, because the
  agent reads it in the error. The ban on `std::thread::sleep` in `clippy.toml` is optional, because a
  paced loop needs a sleep.
- Enable the `cast_*` exceptions in `lints.toml` only for numeric code. Most float conversions have no
  alternative to `as`.
- `allow-unwrap-in-tests` does not cover each helper in `tests/`. Put
  `#![expect(clippy::unwrap_used, reason = "test helpers")]` at the top of a file that gets hits.

To add a lint to an existing crate, count the hits first. Fix them in a separate change.

## Agent instructions

- Keep `AGENTS.md` near 100 lines. Link to documents for the details.
- Include the commands, the consequences of a failure, and the rules that a lint cannot express.
- Do not include a file list, a status that becomes old, or a rule that a lint enforces.
- Add a rule when an agent makes the same mistake again. Remove a rule when a lint replaces it.
- In a repository with several projects, put an `AGENTS.md` in each project directory and link it from
  the root file.
- Claude Code does not read `AGENTS.md` beside a `CLAUDE.md`. Put `@AGENTS.md` in that `CLAUDE.md`.

## CI

Run `check.sh` in CI, so the local result and the CI result agree. If the project has no CI, run it in
a `pre-push` hook. A hook is weaker, because `--no-verify` skips it.

## Optional tools

| Tool | Use it if |
|---|---|
| `cargo deny check` | Dependencies change. Run the advisory check on a schedule too. |
| `cargo shear` | You remove code or dependencies. |
| `cargo semver-checks` | You publish the crate. |
| `just` | The project has several commands with arguments. One script needs no `just`. |

Do not add a tool that nobody runs. Each tool needs an owner, a command and a place in the loop.
