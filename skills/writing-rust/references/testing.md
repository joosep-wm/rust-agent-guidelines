# Testing

## What to test

- Test observable behaviour through the narrowest stable interface.
- Test the failure paths of each boundary: truncated, malformed, oversized and missing input.
- For a bug fix, write the test first and see it fail. If the fix exists already, revert it for a
  moment and see the test fail.
- Do not test a constant, a derived trait, the standard library or removed code.
- Do not calculate the expected value with the code under test. Write the literal value.

## How to write a test

- Name the behaviour: `a_truncated_packet_is_rejected`.
- Compare the full value with `assert_eq!` and not each field.
- Pass the time, the random seed and the bytes as arguments. Do not mock your own types.
- Use a real temporary directory, a loopback socket on port 0 or an in-memory database before you
  use a mock.
- Do not sleep to wait for another thread. Wait for a message with a timeout that only a failure
  reaches.
- Do not change environment variables or the current directory. Tests in one binary share them.
- `unwrap` is correct in a test.

## Where to put a test

- Put a test of private logic in `#[cfg(test)] mod tests` in the same file.
- Put a test of the public interface in `tests/`. Each file there becomes a separate binary, so
  prefer few files.
- An end-to-end test of a binary must build it first. A test that uses an old binary, or skips when
  the binary is absent, passes without proof. In `tests/`, `env!("CARGO_BIN_EXE_<name>")` gives the
  current binary.

## Extra tools and when to use them

| Condition | Tool |
|---|---|
| A parser, a codec, a round trip or an invariant | `proptest`. Commit `proptest-regressions/`. |
| Large structured or text output | `insta`, or golden files |
| Two programs share a format | One set of golden vectors that both test suites read |
| The tests pass but you doubt them | `cargo mutants --in-diff <diff>` |
| You look for code without tests | `cargo llvm-cov --show-missing-lines` |
| Untrusted input reaches a parser | `cargo fuzz`, with a time limit |
| The suite is slow or tests hang | `cargo nextest run`, and `cargo test --doc` for doctests |

Limits:

- Coverage shows that a line ran. It does not show that a test checks the result.
- `cargo mutants --in-diff` finds nothing in a diff that changes only tests.
- `nextest` does not run doctests. A `harness = false` target must support its list protocol.

## Snapshots and golden files

- Read each changed line, and explain the change in the report.
- Do not run `cargo insta accept` or set `INSTA_UPDATE` to accept changes without that review.
- Write the regeneration command next to the files.
