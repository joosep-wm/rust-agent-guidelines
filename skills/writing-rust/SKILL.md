---
name: writing-rust
description: Rust guidelines for coding agents. Use when you write, review, refactor or test Rust code, or set up a Rust crate, its lints or its CI.
---

# Writing Rust

The instructions of the project override this skill. If they conflict, follow the project.

## Before you write

1. Read the project instructions, `Cargo.toml`, `clippy.toml` and `rust-toolchain.toml`.
2. Find the check command of the project. If none exists, use the loop below.
3. Decide whether the crate is an application or a published library. The error, API and
   documentation rules differ.
4. Read the module that you change and its tests. Follow its conventions.

Then read only the reference that the task needs:

| Task | Reference |
|---|---|
| Work on a binary, a service or a device controller | [references/applications.md](references/applications.md) |
| Change the public API of a published crate | [references/libraries.md](references/libraries.md) |
| Add or change tests | [references/testing.md](references/testing.md) |
| Write or change `unsafe` code or FFI | [references/unsafe.md](references/unsafe.md) |
| Set up lints, CI, agent instructions or tools | [references/project-setup.md](references/project-setup.md) |

## The check loop

Run this after each change, and before you say that the work is done:

```sh
cargo fmt --all
cargo clippy --workspace --all-targets --locked -- -D warnings
cargo test --workspace --locked
```

- During the work, run only the affected tests: `cargo test -p <crate> <filter>`.
- Add `--all-features` if the features of the project can be active together.
- If you changed a dependency, run the loop one time without `--locked` and review the
  `Cargo.lock` diff.
- Report the commands that you ran and each failure. Do not claim a check that you did not run.

## Never silence a check

These actions make a check pass and leave the defect. Do them only if the user agrees.

- Add `#[allow]`, or lower a lint level.
- Weaken an assertion, or delete or `#[ignore]` a failing test.
- Accept a changed snapshot or golden file that you did not read.
- Add a sleep or a retry to a flaky test.
- Add an ignore entry to `deny.toml`.

If a lint is wrong at one place, you can add `#[expect]` without a question. Use the narrowest scope,
give the reason, and name each new `#[expect]` in your report:

```rust
#[expect(clippy::cast_possible_truncation, reason = "the protocol limits the length to 255")]
```

`#[expect]` warns when the exception is no longer necessary. `#[allow]` does not.

## Errors and panics

Sort each failure into one of two classes:

- **A bug in this program:** panic. Use `expect` with the invariant that must hold:
  `.expect("the profile parser rejects an empty axis list")`.
- **Anything from outside:** return a `Result`. Network data, files, devices, user input,
  environment variables and other processes are outside. They fail in correct programs.

Then apply these rules:

- Do not use `unwrap` in production code. `expect` names the invariant that failed, and `unwrap` does
  not.
- Do not index or slice external data. Use `get`, `split_first`, `first_chunk` or a parser.
- Do not discard an error with `let _ =` or `.ok()`, unless the loss is correct. A name or a
  one-line comment must show why.
- Keep the source error. `anyhow!("load failed: {e}")` loses the chain, but
  `.context("load the profile")` keeps it.
- Do not invent a fallback value for missing data. Return the error.
- Do not add an error path for a state that the types already exclude.

## Types

Make an invalid state impossible to write, but only where a mistake has a cost.

- **Parse at the boundary.** Convert external data one time into a type that is always valid.
  Do not validate the same value again in inner code.
- **Use an enum for a mode.** Several `bool` or `Option` fields that depend on each other are one
  enum whose variants carry the data.
- **Use an enum for a closed set of names.** A typo in a string compiles, but a typo in a variant
  does not.
- **Use a newtype for a unit or an identifier** if two values of the same primitive type can be
  exchanged by mistake. Do not wrap every primitive.
- **Match exhaustively.** Avoid `_ =>` on your own enums, so a new variant gives a compile error.
- **Do not pass a bare `bool` or `None`** if the call site then reads `open(true, None)`.
- **Convert integers explicitly.** Use `From` for a lossless conversion and `TryFrom` if the value
  can be out of range. `as` truncates or wraps without an error.
- **Use `as` between floats and integers** when `From` does not exist. The standard library has no
  `TryFrom` there. A float to integer `as` saturates, and NaN becomes 0, so check external values first.

## Ownership

- Borrow in parameters: `&str`, `&[T]`, `&Path`. Take ownership only if the function keeps the
  value.
- Do not add `clone()`, `Arc<Mutex<_>>` or `'static` only to satisfy the borrow checker. First
  change who owns the data, or make the borrow shorter.
- A cheap clone on a cold path is fine. Do not add lifetimes to avoid it.
- Measure before you optimize. Use a release build.

## Design

- Write Rust, not a translation of another language. Do not copy class hierarchies, getter and
  setter pairs, or manager objects.
- Use a concrete type first. Use generics when a second type exists. Use `dyn Trait` when the
  type is known only at run time.
- Do not add a trait only to mock something. Pass the data, the time or the bytes as arguments.
- Do not add a feature flag, a builder, a macro or a crate without a present need.
- Keep items private. Use `pub(crate)` before `pub`.
- Keep one path to each item. Do not add re-exports for convenience.
- Before you add a dependency, check the standard library and the current dependencies.
- Check the API of a dependency in its documentation for the version in `Cargo.lock`. Do not
  guess a method name.

## Concurrency

- Do not hold a lock across an `.await`, a blocking call or a callback.
- Do not block in async code. Use the async API or `spawn_blocking`.
- Give each thread or task an owner that stops it and joins it.
- Choose the bound of each channel, and choose what happens when it is full.

## Comments

- Comment on a constraint that the code cannot show: a protocol rule, an ordering dependency, an
  external defect or a measured limit.
- Do not describe what the code does, what it did before, or the task that you received.
- Give the source of each magic value: a name, a unit and a reason.

## Before you finish

- The diff contains only what the task needs.
- No `todo!`, `dbg!`, commented code or unused dependency remains.
- Each bug fix has a test that fails without the fix.
- The documents that describe the changed behaviour are correct.
