# Rust agent guidelines

Rust guidelines for coding agents, packaged as one [Agent Skill](https://agentskills.io/specification).
They work with Claude Code, Codex, Pi and OMP.

The skill contains a short core, [SKILL.md](skills/writing-rust/SKILL.md). It links to references for
applications, libraries, testing, unsafe code and project setup. An agent loads only the reference that
the task needs.

## Install

| Harness | Command |
|---|---|
| Claude Code | `claude plugin marketplace add joosep-wm/rust-agent-guidelines`<br>`claude plugin install rust-agent-guidelines@rust-agent-guidelines` |
| Codex | `codex plugin marketplace add joosep-wm/rust-agent-guidelines`<br>`codex plugin add rust-agent-guidelines@rust-agent-guidelines` |
| Pi | `pi install git:github.com/joosep-wm/rust-agent-guidelines` |
| OMP | `omp plugin marketplace add joosep-wm/rust-agent-guidelines`<br>`omp plugin install rust-agent-guidelines@rust-agent-guidelines` |

Then add this line to the `AGENTS.md` of each Rust project:

```
Before you write or review Rust, load the `writing-rust` skill.
```

Claude Code does not read `AGENTS.md` beside a `CLAUDE.md`. In that case, add `@AGENTS.md` to the
`CLAUDE.md`.

## Set up a project

Ask the agent: "Use the writing-rust skill to set up the lints, the check script and the AGENTS.md of
this project." The files are in [assets](skills/writing-rust/assets).

## Principles

- **Enforce before you explain.** A type, a lint or a test is better than a sentence.
- **Separate applications from libraries.** Much public Rust advice is only for published crates.
- **Give each tool a condition.** The default loop is only `rustfmt`, `clippy` and the tests.
- **Stay short.** Each line uses context in each session that loads it.

## Sources

The text is original. These sources influenced it:

- [Microsoft Pragmatic Rust Guidelines](https://microsoft.github.io/rust-guidelines/): panics, lint
  overrides, and the failures that are typical for agents
- [Rust API Guidelines](https://rust-lang.github.io/api-guidelines/): published libraries
- [Apollo Rust Best Practices](https://github.com/apollographql/rust-best-practices): ownership and
  error types
- [OpenAI, Harness engineering](https://openai.com/index/harness-engineering/): short instructions and
  mechanical enforcement
- The lints and agent files of [Zed](https://github.com/zed-industries/zed),
  [Codex](https://github.com/openai/codex) and [cargo-mutants](https://github.com/sourcefrog/cargo-mutants)

The sources disagree in some places. This repository makes these choices:

| Subject | Choice | Reason |
|---|---|---|
| `unwrap` | Not in production code | It does not name the invariant that failed. |
| `expect` | Only for an invariant of the program | Apollo's skill forbids it. Microsoft permits a panic for a bug. |
| `clippy::pedantic` | On, with exceptions | Microsoft does the same. An agent can fix most extra hits at a low cost. Numeric code can turn off the `cast_*` lints. |
| `redundant_clone` | Not in the default lints | Zed and Codex deny it, but it is in the unstable `nursery` group. |
| Traits for mocks | Avoid them in applications | Microsoft recommends mockable I/O for libraries. |

## Contribute

- Propose a rule only if an agent made the mistake in a real project.
- If a lint can enforce the rule, add the lint and not the sentence.
- Keep `SKILL.md` under 200 lines.
