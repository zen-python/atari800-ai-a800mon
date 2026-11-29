# Atari800-AI

Atari800-AI is an Atari 8-bit emulator fork built for programmatic control,
experimentation, and automated testing. It combines the existing AI JSON
socket API with the a800mon-compatible binary Remote Monitor. Both interfaces
can be enabled together and operate on the emulator thread.

## Quick start

Build from a fresh Git checkout (requires Autoconf, Automake, and the
libraries selected by configure):

```sh
autoreconf -fi
./configure
make -j2
```

Run a program with both local control sockets enabled:

```sh
SDL_VIDEODRIVER=dummy SDL_AUDIODRIVER=dummy \
  ./src/atari800 \
  -ai -ai-socket /tmp/atari800_ai.sock \
  -remote-monitor -remote-monitor-socket-path /tmp/atari.sock \
  -xl -run /path/to/program.xex
```

On a desktop, omit the dummy SDL environment variables to use the normal
window and audio backend. To use only one interface, omit the other interface's
flags. `-ai` creates `/tmp/atari800_ai.sock` by default; `-remote-monitor`
uses `/tmp/atari.sock` by default on Linux.

## Interfaces

- **AI JSON API** — frame control, keyboard/joystick/paddle input, screenshots,
  screen capture, memory access, CPU/chip state, debug-port access, and
  save/load state. See [DOC/AI.md](DOC/AI.md) for the command reference and
  Python client examples.
- **a800mon Remote Monitor** — pause/continue, instruction/frame stepping,
  CPU state, memory and display-list inspection, and other monitor commands.
  See [DOC/REMOTE_MONITOR.md](DOC/REMOTE_MONITOR.md) and the complete
  [binary protocol reference](DOC/REMOTE_MONITOR_PROTOCOL.md).

The interfaces use separate Unix-domain sockets and separate wire protocols:
the AI endpoint is length-prefixed JSON; the Remote Monitor endpoint is
little-endian binary RPC. The AI socket is serviced while running as well as
paused; a800mon pause/continue does not disable AI control.

## Notes

- Socket interfaces are local IPC, not authenticated network services. Use
  filesystem permissions and trusted local clients.
- No Atari ROMs, game images, or other copyrighted software are bundled.
- The emulator retains the upstream Atari800 license; see [COPYING](COPYING).

## Project documentation

- [AI API, examples, and command reference](DOC/AI.md)
- [Remote Monitor setup](DOC/REMOTE_MONITOR.md)
- [Remote Monitor wire protocol](DOC/REMOTE_MONITOR_PROTOCOL.md)
- [Upstream Atari800 documentation](DOC/README)
