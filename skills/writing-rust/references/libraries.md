# Published libraries

These rules apply to a crate that other projects depend on. Do not apply them to a private crate in
an application workspace.

## API

- Follow the [Rust API Guidelines checklist](https://rust-lang.github.io/api-guidelines/checklist.html).
- Implement the common traits that make sense: `Debug`, `Clone`, `PartialEq`, `Eq`, `Hash`,
  `Default`, `Send`, `Sync`.
- Keep struct fields private, unless the struct is plain data that will not change.
- Mark an enum or a struct `#[non_exhaustive]` if you expect new variants or fields.
- Each type of a dependency in a public signature becomes part of your API.
- Keep features additive. Enabling a feature must not remove or change an item.
- Accept `impl AsRef<Path>` or `impl Into<String>` only if callers benefit.

## Errors

- Return an error type of your crate. Do not return `anyhow::Error` or `Box<dyn Error>`.
- Implement `std::error::Error`, `Display` and `source`. `thiserror` is a good way to do that.
- Write a concise lowercase message without a full stop.
- Let a caller identify the cases that need different handling. Hide the other details.
- Do not panic on a bad argument, unless the documentation has a `# Panics` section.

## Documentation

- Document each public item. Start with one short summary sentence.
- Add `# Errors`, `# Panics` and `# Safety` where they apply.
- Give an example that compiles and runs as a doctest. Use `?` in the example and not `unwrap`.

## Compatibility

- Set `rust-version` and test it in CI.
- Run `cargo semver-checks` before a release. It does not find each breaking change, so also read
  the public API diff.
