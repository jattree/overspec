# OverSpec developer guide

OverSpec includes development tools for Spectrum and Spectrum Next programs: a source-level debugger, DeZog
support, automated tests that run without a display, hardware inspection views and an MCP server for AI agents.

This guide explains how to run, debug and test your own programs. For playing games and configuring machines, see
the [user guide](USER-GUIDE.md).

## Contents

1. [Quick start](#quick-start)
2. [The debugger](#the-debugger)
3. [DeZog](#dezog)
4. [Automated tests](#automated-tests)
5. [Picture, sound and profiling](#picture-sound-and-profiling)
6. [Next cores, boards and patches](#next-cores-boards-and-patches)
7. [Serial ports and the Raspberry Pi](#serial-ports-and-the-raspberry-pi)
8. [MCP server](#mcp-server)
9. [Numbers and expressions](#numbers-and-expressions)
10. [ZRCP reference](#zrcp-reference)
11. [Options for programmers](#options-for-programmers)

## Quick start

Assemble your program with a source map, then start it stopped at its first instruction:

```
sjasmplus --sld=game.sld --sym=game.sym game.asm
overspec game.nex --stopped
```

The debugger window opens showing your source, with the program counter on the first instruction. Press S to step
one instruction, N to step over a call, F5 to run, and F12 to close the debugger and let the program run.

OverSpec finds the source map by name: `game.sld` beside `game.nex`. Keep your source files where the source map
says they are. Without a source map, `game.sym` or `game.map` beside the program (sjasmplus `--sym`, or a z88dk map
file) gives the debugger your labels.

`--break-at ADDRESS` sets a breakpoint before anything runs and lets the program run until it reaches it. The
address is a number, `$8000`, or one of your labels, such as `--break-at main`. With `--stopped` or `--break-at` the
program starts from the beginning, not from a resume point, and your resume point for that game is kept.

`.sna`, `.z80`, `.szx`, `.tap`, `.tzx` and the other formats the library plays start the same way. A `.nex` started
from the command line runs directly, without NextZXOS: files it opens are read from its own folder, and files it
writes go to `files/` in your data folder. To run it under NextZXOS from your own SD card image, see
[NextZXOS from your own card](USER-GUIDE.md#nextzxos-from-your-own-card).

To have a running OverSpec load each new build, see [Loading a build from a script](#loading-a-build-from-a-script).

## The debugger

Press F12 in a Spectrum or Next game. The game stops, and beside a smaller picture you see the code, the registers
(those that changed are highlighted), the flags, the Next's memory pages, the stack, memory, the breakpoints and the
I/O watches. With a source map the code view shows your source; without one it shows the disassembly, with labels
and line numbers where it has them.

| Key | Action |
|---|---|
| F5 or C | Run until a breakpoint |
| S or Space | Step one instruction |
| N | Step over a CALL, RST, DJNZ, a repeating block instruction such as LDIR, or HALT |
| O | Step out of the current routine |
| P | Stop |
| B, or click the margin | Toggle a breakpoint on the selected line |
| I | Add or remove an I/O watch (below) |
| Up, Down, Page Up, Page Down | Move the selected line |
| Tab | Switch between source and disassembly |
| M | Point the memory view at HL, SP, IX, DE or PC in turn |
| F12 or Escape | Close the debugger |

A breakpoint set in the disassembly applies only to the memory page that was mapped at that address when you set
it, so the same address in another page does not trigger it. A breakpoint on a source line is set at every address
that line was assembled to, each in its own page. In the Next's ROM a breakpoint triggers in any page.

If you close the debugger while breakpoints or watches are set, the game runs on and the debugger opens again when
one is hit. If the game was paused when you opened the debugger, it is paused again when you close it.

### I/O watches

An I/O watch stops the game when a port, a NextREG or a sound chip register is written or read. The debugger shows
which one, the value, and whether the CPU, the Copper or the DMA made the access. Press I, type the watch and press
Enter; Escape cancels.

| Type | Stops when |
|---|---|
| `nr 15` | NextREG $15 is written |
| `port fe` | Any port whose low byte is $FE is written; give four digits (`port 243b`) for one exact port |
| `ay 7` | Register 7 of any of the sound chips is written |
| `port fe r`, `nr 15 rw` | It is read, or either read or written |
| `nr 15 if value == 3` | It is written with the value 3 |
| `-2`, `-` | Remove watch 2, or all watches |

NextREG and port numbers are hexadecimal with no prefix; the sound chip register is decimal, 0 to 15. The condition
after `if` uses the [MCP expression syntax](#numbers-and-expressions), with `value` as the byte read or written. It
is evaluated at the moment of the access, with the registers as they are then. An access that does not satisfy it
neither stops the game nor hides a breakpoint on the next instruction.

The F12 window cannot set a condition on a breakpoint. Conditional breakpoints are set by an agent over MCP, by
DeZog, or by a ZRCP client.

### Break instructions

With a debugger attached (the F12 window, DeZog, a ZRCP client or an agent), these instructions stop the program just
after they execute:

- **FD 00**, which sjasmplus generates for `BREAK` (with `--zxnext=cspect`).
- **ED FF**.

Both are no-ops on a real Z80 or Next, so the program behaves the same on hardware. With no debugger attached they
are no-ops in OverSpec too. DD 01 is not a break instruction: it executes as LD BC,nn behind a DD prefix that has no
effect, and consumes the two bytes after it, as on hardware.

`--exit-opcode` makes **DD 00** (sjasmplus's `EXIT`) end OverSpec, with register A as the exit status, for tests
that run a program to completion.

### One debugger at a time

OverSpec has one debugger, and one client holds it at a time. The F12 window and an agent on the MCP server share it
and see each other's breakpoints and watches. Otherwise the first client to take it keeps it until it releases it:

| Held by | F12 window | Agent's debugger tools | DeZog on the `--debugger` port | ZRCP client |
|---|---|---|---|---|
| F12 window or agent | Shared | Shared | Connection not answered until they release it; DeZog may time out first | Connected: reading commands work; commands that change, load, reset or step answer `Error.` with the reason |
| DeZog | Does not open; a notice says why | Refused, with the reason | Holds it | As above |
| ZRCP client | Does not open; a notice says why | Refused, with the reason | Connection accepted and closed at once | Holds it; one client at a time |

Each holds the debugger for this long:

- **The F12 window:** while it is open, and after it closes as long as it has breakpoints or watches set or
  OverSpec is running as an MCP server.
- **An agent:** from its first debugger tool until it calls `detach`.
- **DeZog:** while it is connected.
- **A ZRCP client:** only while it needs to. That is while it is in cpu-step mode, has breakpoints, memory
  breakpoints, CPU history or code coverage enabled, or is waiting for a step or run to finish. A connected client
  doing none of these holds nothing.

The debugger is not available during online play or while a replay is being recorded. While the debugger has
stopped a game part way through a frame, the position cannot be saved.

## DeZog

DeZog, the Z80 debugger for Visual Studio Code, can connect to OverSpec in two ways. Both give breakpoints with
conditions and hit counts, stepping, the call stack, registers, memory, loading your program, and on a Next the
sprite and pattern views. They differ in what else DeZog can do:

| | DeZog's protocol | ZRCP |
|---|---|---|
| Start OverSpec with | `--debugger 11000` | `--zrcp 10000` |
| DeZog's `remoteType` | `"cspect"` | `"zrcp"` |
| Reverse debugging | Only through instructions you stepped | Full: OverSpec records every instruction while the program runs |
| Code coverage | No | Yes |
| T-state counts | No | Yes |
| Memory watchpoints (`WPMEM`) | No | Yes |
| Logpoints (`LOGPOINT`) and break reasons | Yes | No |

Use ZRCP for reverse debugging, code coverage, timing and memory watchpoints. Use DeZog's protocol if you rely on
logpoints. Both ports accept connections from this computer only.

A complete `.vscode/launch.json` with both, which you choose between in Visual Studio Code's Run and Debug view:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "dezog",
      "request": "launch",
      "name": "OverSpec over ZRCP",
      "remoteType": "zrcp",
      "zrcp": { "hostname": "localhost", "port": 10000 },
      "history": { "reverseDebugInstructionCount": 100000, "codeCoverageEnabled": true },
      "sjasmplus": [ { "path": "game.sld" } ],
      "load": "game.nex",
      "startAutomatically": false,
      "rootFolder": "${workspaceFolder}"
    },
    {
      "type": "dezog",
      "request": "launch",
      "name": "OverSpec over DeZog's protocol",
      "remoteType": "cspect",
      "cspect": { "hostname": "localhost", "port": 11000 },
      "sjasmplus": [ { "path": "game.sld" } ],
      "load": "game.nex",
      "startAutomatically": false,
      "rootFolder": "${workspaceFolder}"
    }
  ]
}
```

Start OverSpec with the matching option, then start debugging in Visual Studio Code. DeZog loads `game.nex` and,
with `"startAutomatically": false`, stops at its first instruction. With DeZog's protocol you can instead start the
program yourself with `overspec --debugger 11000 game.nex --stopped` and leave `"load"` out of the configuration:
the program waits at its first instruction until DeZog connects.

Over ZRCP, OverSpec reports itself as ZEsarUX 13.0 to `get-version`, because DeZog requires 12.1 or later, and
answers DeZog's commands in the same format as ZEsarUX 13.0. The [ZRCP reference](#zrcp-reference) lists the
commands.

## Automated tests

A scenario is a JSON file of MCP tool calls, each with the answer it expects. OverSpec runs it with no display or
sound, as fast as it can, prints one line of JSON per step, and exits with a status your build can check.

This example tests a small Next program. `hello.asm`:

```
; hello.asm: a Next program that stores 42 in `result` and then waits.
        DEVICE ZXSPECTRUMNEXT
        ORG $8000
start:  di
        ld sp, stack_top
        ld a, 42
        ld (result), a
wait:   jr wait
result: db 0
        ds 32
stack_top:
        SAVENEX OPEN "hello.nex", start, stack_top
        SAVENEX AUTO
        SAVENEX CLOSE
```

`test.json` loads it, reads its labels, runs 50 frames and checks that `result` holds 42 ($2A):

```json
{
  "max_frames": 500,
  "on_failure": {"save": "fail.png", "state": "fail.sav"},
  "steps": [
    {"tool": "load", "args": {"path": "hello.nex"}},
    {"tool": "symbols", "args": {"path": "hello.sym"}},
    {"tool": "run", "args": {"frames": 50}},
    {"tool": "read_memory", "args": {"address": "result", "length": 1},
     "expect": {"text": "2A"}}
  ]
}
```

Assemble and run it:

```
sjasmplus --sld=hello.sld --sym=hello.sym hello.asm
overspec --headless --data-dir test-data --scenario test.json
```

Output, with exit status 0:

```
{"step":1,"tool":"load","ok":true,"frame":0}
{"step":2,"tool":"symbols","ok":true,"frame":1}
{"step":3,"tool":"run","ok":true,"frame":52}
{"step":4,"tool":"read_memory","ok":true,"frame":52}
{"scenario":"passed","steps":4,"failed":0,"frames":52}
```

To see a failure, change the expected text to `"2B"`. Step 4 fails, `why` gives the actual answer, and the exit
status is 1:

```
{"step":4,"tool":"read_memory","ok":false,"frame":52,"why":"text: 2A","picture":"fail.png","state":"fail.sav"}
{"scenario":"failed","steps":4,"failed":1,"frames":52}
```

`on_failure` saved the screen as `fail.png` and the whole machine as `fail.sav` at the moment of the failure. Open
that state to inspect it:

```
overspec hello.nex --state fail.sav
```

The game opens paused exactly there. Press F12 for the debugger, or F10 to let it run. A state belongs to the build
that made it: after rebuilding, run the test again for a new one.

### Scenario format

Paths in a scenario are relative to the scenario file. At the top level:

| Key | Meaning |
|---|---|
| `steps` | The tool calls, in order |
| `max_frames`, `max_seconds` | Stop a run that hangs: 100,000 frames and 600 seconds unless given |
| `on_failure` | `save`: a PNG of the screen; `state`: a `.sav` of the machine. Written at the first step that fails while a game is running, or when the run hangs |

Each step has `tool`, optional `args`, and optional `expect`:

| `expect` key | Passes when |
|---|---|
| `text` | The answer is exactly this |
| `contains` | The answer contains this |
| `ok: false` | The call fails, as it should |
| `image_hash` | A screenshot's PNG has this FNV-1a hash |
| `save` | Always; keeps the screenshot as this file |
| `continue: true` | Carries on past this step when it fails |

A step can call any tool of the [MCP server](#mcp-server): `load`, `run`, `keys`, `joystick`, `read_memory`,
`write_memory`, `registers`, `nextreg`, `screenshot`, `symbols`, `breakpoint`, `continue`, `step`, `save_state`,
`load_state` and the rest.

Exit status: 0 when every step passes; 1 when an answer differs from its `expect`; 2 when a tool fails, the run
exceeds `max_frames` or `max_seconds`, or it ends before its steps are done; 3 when the scenario cannot be read or a
step is malformed.

`--data-dir` is required with `--headless`, so a test run never touches your settings, and it leaves out your games
and the bundled ones. `--headless` and `--scenario` work only on the command line.

### Other test tools

- `--record-rzx FILE` with `--headless` and a scenario records what the scenario plays as an RZX replay (Spectrum
  games only).
- `--control tcp:PORT` lets a test harness save and restore the machine while it runs. Send `save NAME`,
  `load NAME`, `pause` or `resume` as lines of text; each is answered `ok`, or `error` and the reason, between two
  frames. Saves go in the data folder's `states/`.
- `--exit-opcode` ends OverSpec at DD 00 with A as the exit status (see [Break instructions](#break-instructions)).

## Picture, sound and profiling

The **Developer view** (Picture & sound, Developer view) marks where the Copper and the DMA wrote, where interrupts
occurred and where each sprite is; hides layers and mutes sound sources; and shows the palettes, sprite patterns,
tile shapes, every NextREG and the sound state in place of the picture. The user guide has
[the details](USER-GUIDE.md#the-developer-view). `--show`, `--hide`, `--mute`, `--page` and `--native` set it from
the command line.

For Next programs:

- `--profile FILE` writes the time spent at each instruction address when OverSpec exits.
- `--history FILE` writes the last 4,096 instructions executed, with their registers, when OverSpec exits.
- `--sound-export PREFIX` records the sound from start to exit. Each sound chip's register writes go to
  `PREFIX-ay1.psg`, `PREFIX-ay2.psg` and `PREFIX-ay3.psg`, and each source to its own WAV: `PREFIX-beeper.wav`,
  `PREFIX-dacs.wav`, `PREFIX-ay1.wav`, `PREFIX-ay2.wav` and `PREFIX-ay3.wav`, with the full mix in `PREFIX-mix.wav`.
  The source files add up to the mix: a source muted in the Developer view is silent in both. Sound from the Pi is
  in the mix only.
- `--sound-log FILE` writes the last 8,192 sound register writes when OverSpec exits. Each entry has its frame, the
  value written, the instruction that wrote it (with its label or source line when a source map or symbols are
  beside the program), and whether the CPU, the Copper or the DMA wrote it. A write made by a debugger or an agent
  is marked as coming from outside the machine.
- `--nex-info FILE` prints a `.nex` file's header and exits.

For Spectrum programs, `--record-rzx FILE` records an RZX replay of the game named on the command line, from its
start until OverSpec exits; useful for reproducing a bug.

## Next cores, boards and patches

**Cores.** The Next follows core 3.03.03 by default, as supplied with System/Next 26.11. `--next-core 3.02.05`
runs the previous core, where memory reads at 28 MHz wait an extra clock and the DMA has no blitter. A saved
position keeps the core it was saved with.

**The 4 MB board.** `--next-board 5` emulates the issue 5 board of the Kickstarter 3 machines. A program reaches the
second 2 MB through the blitter's physical addresses, and NextZXOS through its configuration mode's memory window.
NextREG $0F reads 3 on this board. Replays can't be recorded on it, and online games use the 2 MB board.

**NexClash patch loading screens.** A patch can name a loading screen: the game's own, from the tape, or one the
patch carries. A `.tap` and a `.tzx` of the same tape hold the screen at different offsets, so a patch that
accepts both gives its location in each. A real Next shows the screen while it builds the game. OverSpec builds the
game at once, then shows the screen for two seconds with `Patching` and its row of dots on the last line, so you
can check the screen is right before trying the patch on a Next.

## Serial ports and the Raspberry Pi

### Serial ports

The Next has two UARTs: one wired to the WiFi module (ESP) and one to the Raspberry Pi header. A Next program can
route either UART to one of the two joystick connectors instead, so a connection can be attached at four places:
`--uart-esp`, `--uart-pi`, `--uart-joy-left` and `--uart-joy-right`. Each takes one of:

| Value | Connection |
|---|---|
| `tcp:PORT` | OverSpec listens on PORT (1024 to 65535), for one client at a time, from this computer only |
| `connect:HOST:PORT` | OverSpec connects to a program listening there, and reconnects if the connection drops |
| `pty` | A pseudo-terminal, whose name OverSpec prints; not on Windows |

Bytes pass through unchanged, at the baud rate the Next program has set. For example,
`overspec game.nex --uart-esp tcp:11300` puts the WiFi UART on port 11300, where a terminal program or a bridge to
a real module (such as socat to a USB serial adapter) can connect. Serial connections are off during online play. A
Next replay records what arrived through them, so playing it back needs nothing connected.

### A program in place of the Pi

On a Next with a Raspberry Pi, the Pi can read and write the Next's memory, NextREGs and CPU registers, and stop,
step and start the CPU, over an SPI link that the Next program enables with NextREG $A0 bit 1. With

```
overspec game.nex --pi-spi tcp:11400
```

a program of yours on this computer can take the Pi's place by connecting to port 11400. Each SPI transaction is
sent as a two-byte length (1 to 4096) followed by that many bytes. The reply is a length and the bytes received,
one for each byte sent, or a length of 0 when the Next has the link turned off. The bytes are the Pi's debug
commands, $A0 to $AE.

A transaction takes the Next's time, as on hardware: eight SPI clock periods a byte at the SPI clock, 2 MHz unless
`--pi-spi-hz` or the program sets another. Data written lands part way down a frame, and the reply is sent when the
last byte has been transferred.

Control messages are sent in place of a length. All numbers are little-endian.

| Send | Followed by | Reply |
|---|---|---|
| `$8001` | Clock in Hz (4 bytes) | `$8001` and the clock in force, at once |
| `$8002` | Microseconds (4 bytes) | `$8002` and the same 4 bytes, once that much of the Next's time has passed: the Pi was busy computing |
| `$8006` | Microseconds (4 bytes) | As `$8002`, for time the Pi sleeps; [`--pi-speed`](#measured-pi-zero-timing) does not multiply it |
| `$8005` | 4 bytes, ignored | `$8005` and the Next's time in microseconds (8 bytes), at once |
| `$8003` | Sample count, 1 to 1024 (4 bytes), then the samples | `$8003` and the number of samples waiting to be played |
| `$8004` | Sample rate in Hz (4 bytes) | `$8004` and the rate in force |

A `$8002` or `$8006` wait is at most 10 seconds, after any `--pi-speed` multiplier; send a longer one in parts. After
each reply, OverSpec briefly waits for the next message, so a program that sends its next message at once stays in
step with the Next's clock. `$8005` gives the Next's time, which counts forward only, so the program can keep time by the emulated
machine rather than by this computer's clock.

### Pi sound

A program on the `--pi-spi` link sends sound with `$8003`: samples as left and right, 16-bit signed, played at the
rate set with `$8004` (44,100 Hz unless set). Send a little ahead of time and pace yourself with `$8002`. The Next
program decides whether the Pi's sound is heard, with NextREG $A2 (the Pi's I2S input). The Next's own sound is not
sent to the Pi.

The Next's NextPi software, running in QEMU with its serial port listening, can also connect:

```
overspec --uart-pi connect:127.0.0.1:5555 --pi-sound connect:127.0.0.1:5556 --nextpi-sound
```

`--pi-sound` takes NextPi's sound stream from a second port: each piece of sound is the letters `MZPI`, a WAV header
and the samples.
`--nextpi-sound` makes OverSpec send NextPi one setup command each time the serial connection reaches its `SUP>`
prompt, so that NextPi writes its sound to that port; nothing on NextPi's card is changed. OverSpec does not start
QEMU or supply NextPi.

### Measured Pi Zero timing

Without `--pi-speed`, a program standing in for the Pi runs at your computer's speed, so a Next program that relies
on it runs more smoothly in OverSpec than on a real Next. `--pi-speed real` applies figures measured on the Pi Zero
inside a real Next:

| Parameter | `real` | Meaning |
|---|---|---|
| HZ | 10,000,000 | The fastest SPI clock. A faster `$8001` request is capped, and the reply gives the clock in force. On the Pi Zero, writes worked up to 10 MHz but reads failed above 4 MHz; OverSpec does not corrupt reads, so request the clocks you would use on hardware. |
| TIMES | 35 | The multiplier applied to each `$8002` time |
| EACH | 104 | Microseconds each transfer costs before its first byte |
| PERIODS | 13 | SPI clock periods per byte; the Pi's SPI driver leaves a gap after each byte |

At 3 MHz a byte takes 13 periods, about 4.3 microseconds, so the link moves about 230,000 bytes a second
(3,000,000 ÷ 13). A 512-byte transfer costs about 104 + 512 × 4.33 = 2,320 microseconds; the Pi Zero measured
2,378. Because of the fixed cost per transfer, a few large transfers are much cheaper than many small ones.

The multiplier applies only to the times your program reports with `$8002`. Report its own computing time for each
request, measured on your computer, and leave out time spent on transfers, which OverSpec already charges. Report
sleeps with `$8006`; they are not multiplied. The value 35 came from one program: its work for each frame took 6.7
ms on the Pi Zero and 0.19 to 0.24 ms on a 2024 laptop that was also busy with other work, a ratio of 28 to 35. The
right multiplier depends on your program and your computer. Time your program on both and give the ratio yourself:

- `--pi-speed 3500000,6` sets HZ and TIMES, with 8 periods a byte and no cost per transfer.
- `--pi-speed 3500000,6,150,12` also sets EACH and PERIODS.

A complete invocation:

```
overspec game.nex --pi-spi tcp:11400 --pi-speed real
```

## MCP server

With `--mcp`, OverSpec is an MCP server that an AI agent drives over standard input and output. For Claude Code:

```
claude mcp add overspec -- /path/to/overspec --mcp
```

The agent can load games, take screenshots, press keys and run frames; read and change memory, registers, NextREGs,
sprites, palettes and the Copper; and press the Next's NMI and Drive buttons (`nmi`). Its `load` can hold the game at
its first instruction (`stopped`) or run it to a breakpoint set before anything runs (`break_at`).

It uses the same debugger as the F12 window: source maps, breakpoints on lines such as `file.asm:120`, conditional
breakpoints such as `b[score] > 10 && a != 0`, the call stack, the source around the program counter, and I/O
watches on ports, NextREGs and sound chip registers. The F12 window and the agent see each other's breakpoints and
watches.

The `sound` tool reports a Next's sound state: what the three sound chips, the DACs and the beeper hold, with each
channel's tone as a note; the latest sound writes, each with the instruction and source line that made it; and
files of the sound, as `--sound-export` writes them.

## Numbers and expressions

The F12 window, the MCP server and ZRCP each read numbers and conditions in their own way. ZRCP follows ZEsarUX, so
that DeZog and existing scripts work unchanged.

| Where | Numbers |
|---|---|
| F12 watch targets | `nr` and `port`: hexadecimal with no prefix (`nr 15` is $15). `ay`: decimal |
| F12 watch conditions and MCP | `255`, `$FF`, `#FF`, `0xFF`, `%1111`, `0b1111`; a label stands for its address |
| ZRCP commands | `255`, `0FFH`, `0xFF`, `$FF`, `#FF`, `1111%` |
| ZRCP breakpoint conditions | `255`, `0FFH`, `0xFF` |

Conditions in the F12 window's watches and in MCP breakpoints use C syntax:

- **Operators:** `==`, `!=`, `<`, `<=`, `>`, `>=`, `&&`, `||`, `!`, `+`, `-`, `*`, `/`, `%`, `&`, `|`, `^`, `~`,
  `<<` and `>>`, with C's precedence; parentheses group.
- **Registers:** `a f b c d e h l i r ixh ixl iyh iyl af bc de hl ix iy sp pc`, and `a'` to `hl'` for the second
  set, in any case.
- **Memory:** `b[address]` is a byte, `w[address]` a little-endian word, and `nr[n]` a NextREG as the CPU would read
  it.

ZRCP conditions use ZEsarUX's syntax, with `=`, `<>`, `AND`, `OR` and `XOR`: see
[Breakpoint conditions](#breakpoint-conditions). The usual mistake is copying one into the other: `&&` and `==` are
not ZRCP, and `AND` and `=` are not MCP.

## ZRCP reference

With `--zrcp 10000`, OverSpec accepts ZEsarUX remote command protocol (ZRCP) connections on that port: lines of text
in, answers out. 10000 is ZEsarUX's own port. OverSpec accepts connections from this computer only, one at a time.

### Loading a build from a script

A build script can tell a running OverSpec to load what it has just built:

```
printf 'smartload "/home/you/game/game.nex"\nquit\n' | nc localhost 10000
```

`smartload FILE` replaces the running game with FILE, started from the beginning. OverSpec changes games only
between frames, so the current frame finishes first. Then:

- If the client has not entered cpu-step mode, as in this script, the new program runs.
- If the client has entered cpu-step mode (`enter-cpu-step`, as DeZog does), the machine stops at the program's
  first instruction and waits for `cpu-step` or `run`.
- If the load fails, the command answers with an error and the previous game carries on as it was.

`quit` closes the connection, and the program keeps running. `snapshot-load` works the same for a snapshot or an
OverSpec save, and `hard-reset-cpu` and `reset-cpu` restart the current game from its file in the same way.

### Commands

| Command | Action |
|---|---|
| `smartload FILE`, `snapshot-load FILE` | Load and start a program, or a snapshot or OverSpec save of the game running |
| `snapshot-save FILE` | Save the machine: `.sav` (OverSpec's own, Spectrum or Next) or `.z80` (Spectrum) |
| `enter-cpu-step`, `exit-cpu-step` | Stop the machine for stepping, or let it run |
| `cpu-step`, `cpu-step-over`, `run [N]` | Step, step over, or run until something stops it (or for N instructions) |
| `get-registers`, `set-register DE=3344H` | Read the registers, or set one |
| `read-memory ADDR LEN`, `write-memory ADDR BYTES...`, `hexdump ADDR LEN` | Memory |
| `disassemble [ADDR] [LINES]` | Disassembly, from PC when no address is given |
| `set-breakpoint N CONDITION`, `enable-breakpoint N`, `disable-breakpoint N` | Breakpoints 1 to 100 |
| `set-membreakpoint ADDR TYPE [COUNT]` | Stop after memory is read (1), written (2) or either (3); 0 removes it |
| `cpu-history ...`, `cpu-code-coverage ...` | The instructions executed, and where code ran |
| `tbblue-get-register N`, `tbblue-set-register N V` | A NextREG |
| `tbblue-get-sprite`, `-pattern`, `-palette`, `-clipwindow`; `tbblue-set-sprite`, `-pattern`, `-palette` | A Next's sprites, patterns, palettes and clip windows |
| `load-binary FILE ADDR LEN`, `save-binary FILE ADDR LEN` | Load a file into memory, or save memory to a file |
| `save-screen FILE` | Save the screen as `.scr` or `.png` |
| `hard-reset-cpu`, `reset-cpu`, `generate-nmi` | Restart the game from its file (both resets); press a Next's NMI button |
| `exit-emulator`, `quit` | Exit OverSpec; close the connection |

`help` lists every command, and `help COMMAND` describes one. Errors begin `Error.`, or use ZEsarUX's own wording
(`ERROR loading file`, `ERROR: index out of range`, `Error changing register`); DeZog recognises all of them.

On a Next, T-states are counted at 3.5 MHz whatever CPU speed the program has set, so a T-state count divided by
`get-cpu-frequency` (3,500,000) gives elapsed time.

Commands that change the machine (registers, memory, ports, loading, resetting) and commands that step are refused
while another client holds the debugger (see [One debugger at a time](#one-debugger-at-a-time)), during online play,
and while a replay is being recorded. Commands that only read work whenever a game is running.

### Breakpoint conditions

A ZRCP breakpoint is a condition, evaluated before each instruction; the machine stops where it is true.

| Condition | Stops |
|---|---|
| `PC=8005H` | At $8005 |
| `PC=8005H AND SEG3=20` | At $8005 with page 20 in the Next's slot 3 |
| `SP>=FF00H` | Once the stack is back up to $FF00, for example at the end of a call being stepped over |
| `PC=PEEKW(SP-2) AND SP>=FF00H` | On the way out of a routine |
| `A=10 AND FZ=1` | Where A is 10 and the zero flag is set |
| `PEEK(5C3AH)&0FH=3` | Where the low four bits of a byte are 3 |

Variables: the registers (A to L, AF to HL, IX, IY and their halves, SP, PC, I, R, and the second set with `'`), the
flags (FS, FZ, FH, FP, FV, FN, FC), IFF1 and IFF2, OPCODE1 to OPCODE4, SEG0 to SEG7 (the Next's slots; a ROM is
numbered from 8000H), RAM and ROM (on a 128K), TSTATES and TSTATESP. Functions: PEEK, PEEKW, FPEEK, NOT, ABS, BYTE and
WORD. Values are 64-bit and wrap.

As in ZEsarUX, `&`, `|` and `^` bind tighter than comparisons, so `HL&FFH=0` means `(HL&FFH)=0`. From loosest to
tightest: `OR` and `XOR`; `AND`; comparisons; `|` and `^`; `&`; `+` and `-`; `*` and `/`.

A condition that is `PC=` a number, alone or followed by `AND` and other terms, costs nothing until the program
counter reaches that address. Any other condition is evaluated before every instruction, which slows emulation.

`set-breakpointpasscount N COUNT` makes breakpoint N stop the COUNTth time it is hit, and every COUNTth time after.
`set-breakpointaction N prints TEXT` (or `printe EXPRESSION`, or `printregs`) prints instead of stopping: the text
goes to OverSpec's standard output and to the client as a `log>` line, which DeZog displays.

### Files ZRCP writes

Any program on this computer can connect to the port, as with ZEsarUX. To limit what a connection can do, OverSpec
writes only files of the type each command produces, chosen by extension, and does not follow a symbolic link at
the file's name:

- `snapshot-save`: `.sav` and `.z80`
- `save-screen`: `.scr` and `.png`
- `save-binary`: `.bin`, `.raw`, `.dat`, `.obj`, `.mem`, `.scr`, `.chr` and `.spr`

It never writes scripts or settings files. Enable the port only when you need it, on a computer you do not share.

## Options for programmers

`--mcp`, `--headless` and `--scenario` work only on the command line. The rest also work in `overspec.ini` beside
OverSpec, as the user guide's [Options and the command line](USER-GUIDE.md#options-and-the-command-line) explains.
An options file beside a game cannot set any option that opens a port or writes files.

| Option | Effect |
|---|---|
| `--debugger PORT` | Accept DeZog on PORT (1024 to 65535) with DeZog's own protocol |
| `--zrcp PORT` | Accept ZRCP clients on PORT (1024 to 65535) |
| `--stopped` | Stop the named program at its first instruction in the debugger; with `--debugger`, until DeZog connects |
| `--break-at ADDRESS` | Set a breakpoint before the named program runs: a number, `$8000` or a label |
| `--mcp` | Run as an MCP server on standard input and output |
| `--headless`, `--scenario FILE` | Run with no display; run a scenario |
| `--data-dir FOLDER` | Use FOLDER for settings and saves; required with `--headless` |
| `--state FILE.sav` | Open the named game as that save left it, paused |
| `--control tcp:PORT` | Accept a test harness's `save`, `load`, `pause` and `resume` commands |
| `--exit-opcode` | Exit at DD 00, with A as the exit status |
| `--profile FILE`, `--history FILE` | Write a Next program's time at each address, or its last 4,096 instructions |
| `--sound-export PREFIX`, `--sound-log FILE` | Write a Next program's sound as files, or its last sound writes |
| `--nex-info FILE` | Print a `.nex` file's header |
| `--record-rzx FILE` | Record an RZX replay of the named Spectrum game |
| `--next-core VERSION`, `--next-board ISSUE` | The Next's core (`3.03.03` or `3.02.05`) and board (`2` or `5`) |
| `--show`, `--hide`, `--mute`, `--page`, `--native` | The Developer view |
| `--uart-esp`, `--uart-pi`, `--uart-joy-left`, `--uart-joy-right` | Connect the Next's UARTs |
| `--pi-spi`, `--pi-spi-hz`, `--pi-sound`, `--nextpi-sound`, `--pi-speed` | The Raspberry Pi's link, its sound and its timing |
| `--ui-script FILE`, `--ui-capture MS FILE` | Drive the interface from a script, or capture it after MS milliseconds and exit |
