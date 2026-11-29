# Atari800-AI JSON interface

The AI interface exposes emulator control over a local Unix-domain socket. It is
intended for automation, test harnesses, and agents that need to observe and
control Atari software. It is separate from the a800mon-compatible binary Remote
Monitor; both can be enabled simultaneously.

## Start the emulator

```sh
SDL_VIDEODRIVER=dummy SDL_AUDIODRIVER=dummy \
  ./src/atari800 -ai -ai-socket /tmp/atari800_ai.sock \
  -remote-monitor -remote-monitor-socket-path /tmp/atari.sock \
  -xl -run /path/to/program.xex
```

Omit the dummy SDL variables for a normal desktop session. `-ai` defaults to
`/tmp/atari800_ai.sock`; `-ai-socket PATH` changes it. `-remote-monitor` enables
the second interface, documented in [REMOTE_MONITOR.md](REMOTE_MONITOR.md).

The AI listener accepts one client at a time. A client connection pauses the
emulator until it sends a `run` command. The Unix socket is local IPC and is not
authenticated; do not expose it to untrusted users.

## Framing

Each direction uses a decimal byte length followed by a newline and exactly that
many UTF-8 JSON bytes:

```text
<length>\n<json-object>
```

Keep one socket connection open and send one request at a time. Responses are
ordered but have no request IDs. A finite `run` response is deferred until its
frames finish. `{"cmd":"run","frames":0}` runs continuously; issue `pause`
to stop it. While the emulator is running, the AI socket is polled every frame.

## Python client

```python
import json
import socket

class AtariAI:
    def __init__(self, path="/tmp/atari800_ai.sock"):
        self.sock = socket.socket(socket.AF_UNIX, socket.SOCK_STREAM)
        self.sock.connect(path)

    def _read_exact(self, count):
        data = bytearray()
        while len(data) < count:
            chunk = self.sock.recv(count - len(data))
            if not chunk:
                raise ConnectionError("Atari800 closed the AI socket")
            data.extend(chunk)
        return bytes(data)

    def send(self, **fields):
        payload = json.dumps(fields, separators=(",", ":")).encode("utf-8")
        self.sock.sendall(str(len(payload)).encode("ascii") + b"\n" + payload)

    def receive(self):
        size = int(self._read_line())
        return json.loads(self._read_exact(size))

    def command(self, **fields):
        self.send(**fields)
        return self.receive()

    def _read_line(self):
        data = bytearray()
        while True:
            byte = self.sock.recv(1)
            if not byte:
                raise ConnectionError("Atari800 closed the AI socket")
            if byte == b"\n":
                return bytes(data)
            data.extend(byte)

    def close(self):
        self.sock.close()

ai = AtariAI()
print(ai.command(cmd="ping"))
print(ai.command(cmd="peek", addr=0x02E0, len=4))
ai.command(cmd="joystick", port=0, direction="right", fire=False)
print(ai.command(cmd="run", frames=60))
print(ai.command(cmd="screen_ascii"))
ai.close()
```

A finite `run` returns after the requested frames. For continuous interactive
control, send `run` with `frames=0` without waiting for a response, then send
input commands and read their responses in order. The zero-frame run itself has
no completion response; send `pause` when a stable inspection is needed:

```python
ai.send(cmd="run", frames=0)  # no response for this request
ai.send(cmd="joystick", port=0, direction="right", fire=True)
print(ai.receive())            # joystick acknowledgement
ai.send(cmd="pause")
print(ai.receive())            # pause acknowledgement
```

## Commands

### Control

| `cmd` | Fields | Behavior |
|---|---|---|
| `ping` | — | Returns `{"status":"ok","msg":"pong"}`. |
| `load` | `path` | Load a program/image with the Atari loader. |
| `run` | `frames` (default 1) | Run a finite number of frames, then respond; `0` runs until paused. |
| `pause` | — | Pause and respond. |
| `reset` | — | Cold-start the emulated Atari. |
| `step` | `instructions` | Not implemented by the JSON endpoint; returns an error directing callers to a800mon `STEP`. |

### Input

| `cmd` | Fields | Behavior |
|---|---|---|
| `key` | `code`, optional `shift` | Press an Atari `AKEY_*` key code. |
| `key_release` | — | Release keyboard input. |
| `joystick` | `port`, `direction`, optional `fire` | Directions: `up`, `down`, `left`, `right`, `ul`, `ur`, `ll`, `lr`, `center`. Ports are 0–3. `fire: true` presses the trigger. |
| `paddle` | `port`, `value` | Set a paddle value; ports 0–7. |
| `consol` | `start`, `select`, `option` | `false` presses that console key; `true` releases it. |

### Screen and memory

| `cmd` | Fields | Behavior |
|---|---|---|
| `screenshot` | optional `path` | Save a PNG; default path is under `/tmp`. |
| `screen_ascii` | — | Return an approximate 40×24 ASCII view. |
| `screen_raw` | — | Return the rendered 384×240 byte buffer as base64. |
| `peek` | `addr`, optional `len` | Read up to 256 bytes from emulated memory. |
| `poke` | `addr`, `data` | Write a JSON array of bytes directly to memory. This bypasses normal memory write attributes; use carefully. |
| `dump` | `start`, `end`, `path` | Write an inclusive memory range to a host file. |

Example memory/screenshot commands:

```python
print(ai.command(cmd="peek", addr=0xD000, len=16))
ai.command(cmd="poke", addr=0x0600, data=[0xEA, 0xEA])
print(ai.command(cmd="screenshot", path="/tmp/frame.png"))
```

### State and chip inspection

| `cmd` | Behavior |
|---|---|
| `cpu` | CPU registers and status flags. |
| `cpu_set` | Set any supplied `pc`, `a`, `x`, `y`, or `sp` fields. |
| `antic` | ANTIC registers and beam position. |
| `gtia` | Player/missile, color, priority, and trigger registers. |
| `pokey` | Audio, keyboard, and paddle state. |
| `pia` | PORTA/PORTB and PIA control/input state. |
| `save_state` | Save state to `path`. |
| `load_state` | Restore state from `path`. |

Example:

```python
print(ai.command(cmd="cpu"))
print(ai.command(cmd="antic"))
print(ai.command(cmd="pokey"))
print(ai.command(cmd="screen_ascii"))
```

### Debug port

- `debug_enable` with optional `addr` (default `$D7FF`) starts recording bytes
  written to that address.
- `debug_read` returns and clears the captured byte list and printable text.

## a800mon Remote Monitor

For instruction stepping, CPU-state inspection and monitor commands, use the
binary Remote Monitor on its own socket. The upstream client is
[a800mon](https://github.com/a800mon/a800mon); install its Python frontend with
`pip install --user -e /path/to/a800mon`, then connect it to this emulator:

```sh
py800mon -s /tmp/atari.sock rpc ping
py800mon -s /tmp/atari.sock cpu get
py800mon -s /tmp/atari.sock mem read 0x02E0 4
py800mon -s /tmp/atari.sock monitor
```

The protocol uses command 1 for PING, 5 for CPU_STATE, 6 for PAUSE, 7 for
CONTINUE, and 8 for STEP. See [REMOTE_MONITOR_PROTOCOL.md](REMOTE_MONITOR_PROTOCOL.md)
for framing, payload layouts, and the full command table. A monitor
PAUSE/CONTINUE cycle does not disable the AI socket; AI commands continue to be
polled when the emulated machine is running. This small client demonstrates the separate
binary framing (command byte, 16-bit little-endian payload length):

```python
import socket
import struct

def recv_exact(sock, size):
    data = bytearray()
    while len(data) < size:
        part = sock.recv(size - len(data))
        if not part:
            raise ConnectionError("Remote Monitor disconnected")
        data.extend(part)
    return bytes(data)

def rpc(sock, command, payload=b""):
    sock.sendall(struct.pack("<BH", command, len(payload)) + payload)
    status, size = struct.unpack("<BH", recv_exact(sock, 3))
    data = recv_exact(sock, size)
    if status:
        raise RuntimeError(data.decode("utf-8", errors="replace"))
    return data

monitor = socket.socket(socket.AF_UNIX, socket.SOCK_STREAM)
monitor.connect("/tmp/atari.sock")
assert rpc(monitor, 1) == b"PONG"       # PING
cpu_state = rpc(monitor, 5)              # CPU_STATE (11-byte payload)
rpc(monitor, 6)                           # PAUSE
rpc(monitor, 7)                           # CONTINUE
monitor.close()
```

## Implementation scope

This API does not currently implement breakpoint, disk-insert/eject/status, or
instruction-step JSON commands. The a800mon interface provides monitor stepping
and low-level debugger operations. Unsupported JSON commands return an
`Unknown command` error (except `step`, which returns a specific message).
