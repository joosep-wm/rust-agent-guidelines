# Unsafe code and FFI

- Do not add `unsafe` for speed without a benchmark, or to avoid a borrow error.
- First look for a safe API in the standard library or in a maintained crate.
- Keep each `unsafe` block small. Put it in a safe function that no safe caller can misuse. If a
  caller can cause undefined behaviour, the function must be `unsafe fn`.
- Write a `// SAFETY:` comment above each block. Name the requirement of the called function and the
  fact that meets it:

  ```rust
  // SAFETY: `fd` is open for the life of `self`, and `buf` is writable for `buf.len()` bytes.
  let n = unsafe { libc::read(self.fd, buf.as_mut_ptr().cast(), buf.len()) };
  ```

- Write a `# Safety` section for each `unsafe fn`.
- Check the return value of each FFI call. Read `io::Error::last_os_error()` immediately.
- Do not let a pointer live longer than its owner. `CString::new(s)?.as_ptr()` dangles after the
  statement.
- A panic that reaches an `extern "C"` boundary aborts the process. Handle it in the callback.
- Do not write `unsafe impl Send` or `unsafe impl Sync` without a proof in the comment.

Run Miri if the change touches `unsafe` code or an invariant that it needs:

```sh
cargo +nightly miri test -p <crate> <filter>
```

Miri needs a nightly toolchain. It does not support most FFI, and it checks only the paths that the
tests execute.
