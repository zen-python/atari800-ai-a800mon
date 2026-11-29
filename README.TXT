Atari800-AI
============

An Atari 8-bit emulator fork with a local AI JSON API and a800mon-compatible
Remote Monitor. Both interfaces can be used at once.

Build from a Git checkout: autoreconf -fi, ./configure, then make.

Run a program:
  ./src/atari800 -ai -remote-monitor -xl -run /path/to/program.xex

The default local sockets are /tmp/atari800_ai.sock (AI JSON) and
/tmp/atari.sock (Remote Monitor). See README.md and DOC/AI.md for build notes,
Python examples, and the complete API reference. See DOC/REMOTE_MONITOR.md and
DOC/REMOTE_MONITOR_PROTOCOL.md for a800mon usage and binary protocol details.

No Atari ROMs or game software are included. See COPYING for license terms.
