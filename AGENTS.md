# Repository instructions for coding agents

## Scope

- This is an Atari800 emulator fork focused on AI control and a800mon-compatible
  Remote Monitor integration.
- Keep emulator and documentation changes here; do not add game binaries, ROMs,
  extracted game assets, or unrelated reverse-engineering artifacts.
- Preserve the separate AI JSON and Remote Monitor protocols and their existing
  socket defaults unless a task explicitly changes them.

## Build and checks

- Fresh-checkout build: `autoreconf -fi && ./configure && make -j2`.
- Focused emulator build: `make -C src -j2`.
- Before submitting source changes, run `git diff --check` and the relevant
  socket smoke tests described in `DOC/AI.md` and `DOC/REMOTE_MONITOR.md`.
- For headless tests, use SDL dummy video/audio drivers and unique temporary
  socket paths. Terminate only the emulator process started by the test and
  remove only its own temporary sockets.

## Implementation guidance

- Keep socket parsing and emulator-state access on the emulator thread; avoid
  mutating CPU, memory, PIA, GTIA, ANTIC, or POKEY state from socket threads.
- Treat AI JSON and a800mon binary RPC as separate transports. Keep their
  framing, responses, and error behavior documented independently.
- Preserve portability and the upstream C dialect/build targets. Follow
  adjacent Atari800 style and guard POSIX-only socket code with the existing
  feature macros.
- Make targeted changes; avoid broad formatting churn in upstream code.
- Never commit ROMs, game executables, save states, screenshots, or socket files.

## Documentation

- Update `README.md` for user-facing quickstart or interface changes.
- Keep the AI JSON API reference in `DOC/AI.md`.
- Keep Remote Monitor setup and its wire protocol in `DOC/REMOTE_MONITOR.md`
  and `DOC/REMOTE_MONITOR_PROTOCOL.md`.
- Ensure examples match the commands actually handled by `src/ai_interface.c`.
