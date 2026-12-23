# Applications: binaries, services and device controllers

## Error type

- Use one application error type, such as `anyhow::Error`, in the outer layers.
- Use a specific enum only where a caller handles the variants in different ways.
- Add context that names the operation and its object: `.with_context(|| format!("read {path:?}"))`.

## Decide what a crash does

Write the answers in the project instructions. An agent cannot find them in the code.

1. What happens outside the process when it stops? A web worker restarts. A machine can continue
   to move.
2. Which failures may stop the process, and in which phase? A bad configuration at startup can
   stop it. The same failure during operation maybe cannot.
3. Does a panic in a worker stop the process or only the thread? If it must stop the process, set
   `panic = "abort"` in the `dev` and `release` profiles. Cargo ignores this setting for tests.

"Let it crash" is a valid policy for bugs. It is not a valid policy for a bad download or an
unplugged device.

## Optional functions must not stop the main function

A map tile, a log line, a cache or a second device is optional. Handle its failure where it occurs:
report it, drop the item and continue.

- **Decode before you store.** If you cache a bad download first, each restart reads it again and
  fails again. A check of the first bytes does not prove that a file is valid.
- **Skip a device that does not open.** Do not fail the full list.
- **Give the log writer its own failure path.** A log error that goes to the same log is lost or
  recurses. Write it to stderr with `writeln!` and ignore that result, because `eprintln!` panics
  on a closed stderr.
- **In a panic hook, write the file first** and stderr after it.

## Loops with a deadline

A control loop, a render loop or an event loop must not wait for something without a limit.

- Do not resolve a host name in the loop. `to_socket_addrs` and `UdpSocket::send_to` with a host
  name block on DNS. Resolve on a worker and give the loop a `SocketAddr`.
- Do not do disk, network or device I/O in the loop. Use a worker and a channel.
- Use a slot that keeps only the newest value for live data, such as video or sensor state. A queue
  adds delay.
- Use a monotonic clock for age and timeouts. Wall time can jump.

## Commands to machines

- Start disarmed. Arm only after the input is in its neutral position.
- Select an input source with an enum. An invalid configuration selects no input, and never a
  different device.
- Send a command with an age or a sequence number, and let the receiver reject an old command.
- Let the receiver stop the machine when commands stop. The sender cannot do that after a crash.
- At shutdown, send the stop command first. Close video, audio and files after it.

## Structure

- Keep the logic in functions that take the time and the input as arguments and return the output:

  ```rust
  fn tick(&mut self, now: Instant, input: &Input, datagrams: &[Vec<u8>]) -> Vec<u8>
  ```

  Tests then need no socket, clock or mock.
- Keep `main` as a short sequence: startup, loop, shutdown.
- Split a module when it holds two subjects that change for different reasons. The number of lines
  is a signal and not the reason.

## Ports from another language

- Record golden vectors from the original program and compare the outputs.
- Keep the behaviour of the original at the boundary: wire formats, files and units.
- Write idiomatic Rust inside the boundary. Do not copy the structure of the original.
- Name the condition that ends the compatibility code, such as the removal of the original.
