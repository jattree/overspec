# OverSpec developer guide

OverSpec is a player first, and under the library is a development platform for the Spectrum and the Spectrum
Next: a debugger that shows your source, the protocols DeZog and scripts speak, an MCP server for AI agents, runs
with no screen for tests, and ways to take a program's picture, sound and timing apart. This guide is for people
writing Spectrum and Next programs. The [user guide](USER-GUIDE.md) covers playing.

## Contents

- [Running your program](#running-your-program)
- [The debugger](#the-debugger)
- [Break instructions](#break-instructions)
- [DeZog](#dezog)
- [ZRCP: ZEsarUX's remote protocol](#zrcp-zesaruxs-remote-protocol)
- [MCP server](#mcp-server)
- [Tests without a screen](#tests-without-a-screen)
- [Picture, sound and timing](#picture-sound-and-timing)
- [Serial ports and the Raspberry Pi](#serial-ports-and-the-raspberry-pi)
- [Options for programmers](#options-for-programmers)

## Running your program

`overspec game.nex` starts a program, as do `.sna`, `.z80`, `.szx`, `.tap`, `.tzx` and the other files the
library plays. A `.nex` started this way runs directly, with no NextZXOS: when it opens files, it reads the folder
it is in, and what it writes goes to `files/` in your data folder. To run it under NextZXOS from your own SD card
image instead, see the user guide's [NextZXOS from your own card](USER-GUIDE.md#nextzxos-from-your-own-card).

Give the debugger your source: put the `.sld` file that sjasmplus writes with `--sld` beside the program with the
same name (`game.sld` for `game.nex`), and keep your source files where it says. With no `.sld`, a `game.sym` or
`game.map` there (sjasmplus's `--sym`, z88dk's map) gives it your labels.

To have the debugger from the program's first instruction, start OverSpec with `--stopped` and the program: it
opens stopped there. `--break-at ADDRESS` (a number, `$8000`, or one of your labels) sets a breakpoint before
anything has run, and the debugger opens when it is met. A program started either way begins at its beginning, not
where you left it, and your place in it is kept as it was.

A script can have a running OverSpec load what it has just built: see [ZRCP](#zrcp-zesaruxs-remote-protocol).

## The debugger

Start a Spectrum or Next game and press F12. The game stops, and beside a smaller picture you see its code, its
registers (those that changed are highlighted), the flags, the Next's memory pages, the stack, memory, the
breakpoints and the I/O watches. The debugger shows your source where it has a source map, and the disassembly
where it cannot, with labels and source line numbers where it has them.

| Key | Does |
|---|---|
| F5 or C | Run until a breakpoint |
| S or Space | Step |
| N | Step over a call, a restart or a repeating instruction |
| O | Step out of the routine |
| P | Stop |
| B, or click the margin | A breakpoint on the marked line, or off again |
| I | Watch a port, a NextREG or a sound chip register (below) |
| Up, Down, Page Up, Page Down | Move the mark |
| Tab | Source or disassembly |
| M | Memory at HL, SP, IX, DE or PC |
| F12 or Escape | Close |

A breakpoint set in the disassembly keeps the memory page that was paged in there, so a routine at the same address
as another in a different page stops only for its own. One set on a source line is set at every place that line was
assembled, each in its own page. (In the Next's ROM a breakpoint stops in any page.) Close the debugger with
breakpoints set and the game runs on; the debugger opens again when one is met. A pause you had on before is back
when it closes.

An I/O watch stops the game when a port, a NextREG or a sound chip register is written or read, and says which,
with what value, and whether the processor, the Copper or the DMA did it. Press I and type what to watch, then
Enter:

| Typed | Stops when |
|---|---|
| `nr 15` | NextREG $15 is written |
| `port fe` | Any port ending $FE is written; four digits (`port 243b`) for that port alone |
| `ay 7` | Register 7 of any of the sound chips is written |
| `port fe r`, `nr 15 rw` | It is read, or either read or written |
| `nr 15 if value == 3` | It is written with 3; `value` is the byte |
| `-2`, `-` | Watch 2 is taken out, or all of them |

Escape leaves what you are typing and sets nothing. A condition is weighed at the moment of the read or write, with
the registers as they are then, so a write that does not meet it neither stops the game nor hides a breakpoint on
the instruction after it. The watches are listed beside the breakpoints, and like them they keep the debugger on
after you close it, to open again when one is met.

There is one debugger, and one thing has it at a time. The F12 window and an agent on the MCP server share it; while
they have it, DeZog waits to attach and a program on the ZRCP port is refused. While DeZog has it, the others are
refused, and while a program on the ZRCP port has it, DeZog is turned away. It is not available in an online game or
while a replay is being recorded. A position cannot be saved while the debugger
has stopped a game part way through a frame.

## Break instructions

With a debugger attached (F12, DeZog, ZRCP or an agent), these stop your program just after them:

- **FD 00**, which sjasmplus's `BREAK` makes (with `--zxnext=cspect`).
- **ED FF**.

Both do nothing on a real Z80 or Next, so the program runs the same on the machine. With no debugger attached they
do nothing here either. DD 01 is not a break instruction: it is LD BC,nn behind a prefix that changes nothing, and
runs as that, taking the two bytes after it, as on the machine.

`--exit-opcode` makes **DD 00** (sjasmplus's `EXIT`) end OverSpec, with A as its exit status: for tests that run a
program to its end.

## DeZog

Start OverSpec with `--debugger 11000` and DeZog in Visual Studio Code can attach to a Spectrum or Next program over
DeZog's own protocol. In DeZog's `launch.json`:

```json
"remoteType": "cspect",
"cspect": { "hostname": "localhost", "port": 11000 }
```

With `--stopped` as well, the program waits at its first instruction until DeZog attaches. DeZog gets breakpoints,
stepping, registers, memory, loading your program, and on a Next its sprite views; memory moved by the DMA trips a
watchpoint. OverSpec listens on this computer only.

DeZog can also attach over [ZRCP](#zrcp-zesaruxs-remote-protocol), its "zrcp" setting, which brings its reverse
debugging and code coverage with it.

## ZRCP: ZEsarUX's remote protocol

Start OverSpec with `--zrcp 10000` and it speaks ZEsarUX's remote command protocol (ZRCP) on that port: lines of
text in, answers out. ZEsarUX uses 10000. OverSpec listens on this computer only, and takes one program at a time.

### DeZog over ZRCP

In DeZog's `launch.json`:

```json
"remoteType": "zrcp",
"zrcp": { "hostname": "localhost", "port": 10000 },
"load": "game.nex"
```

DeZog loads the program, stops it at its start, and has breakpoints with conditions and hit counts, stepping over
and out, the call stack, memory and registers, the Next's registers, sprites, patterns and palettes, and its two
ZRCP extras: **reverse debugging**, stepping back through the instructions run, and **code coverage**, marking the
lines that have run. OverSpec answers DeZog's commands as ZEsarUX 13.0 does, to the character where DeZog reads
them; `get-version` says 13.0 for that reason.

### Scripts

Any program that can open a socket can drive OverSpec. A build script can have it load what was just built:

```
printf 'smartload "/home/you/game/game.nex"\nquit\n' | nc localhost 10000
```

`smartload` loads and starts anything OverSpec opens, from its beginning. Some of the commands:

| Command | Does |
|---|---|
| `smartload FILE`, `snapshot-load FILE` | Load and start a program, or a snapshot or an OverSpec save of the game running |
| `snapshot-save FILE` | Save the machine: `.sav` (OverSpec's own, a classic Spectrum or a Next) or `.z80` (a classic Spectrum) |
| `enter-cpu-step`, `exit-cpu-step` | Stop the machine for stepping, or let it run |
| `cpu-step`, `cpu-step-over`, `run [N]` | Step, step over, run until something stops it (or N instructions) |
| `get-registers`, `set-register DE=3344H` | The registers, or change one |
| `read-memory ADDR LEN`, `write-memory ADDR BYTES...`, `hexdump ADDR LEN` | Memory |
| `disassemble [ADDR] [LINES]` | Disassembly, from PC when no address is given |
| `set-breakpoint N CONDITION`, `enable-breakpoint N`, `disable-breakpoint N` | Breakpoints, 1 to 100 |
| `set-membreakpoint ADDR TYPE [COUNT]` | Stop after memory is read (1), written (2) or either (3); 0 takes it off |
| `cpu-history ...`, `cpu-code-coverage ...` | The instructions run, and where code ran |
| `tbblue-get-register N`, `tbblue-set-register N V` | A Next register |
| `tbblue-get-sprite`, `-pattern`, `-palette`, `-clipwindow`; `tbblue-set-sprite`, `-pattern`, `-palette` | A Next's sprites, patterns, palettes and clip windows |
| `load-binary FILE ADDR LEN`, `save-binary FILE ADDR LEN` | A file into memory, or memory to a file |
| `save-screen FILE` | The screen as `.scr` or `.png` |
| `hard-reset-cpu`, `reset-cpu`, `generate-nmi` | Start the game again from its file (either reset); press a Next's NMI button |
| `exit-emulator`, `quit` | End OverSpec; end the connection |

`help` lists them all, and `help COMMAND` says what one takes. Numbers are decimal, or hexadecimal with an H after
them (`8000H`), as ZEsarUX writes them; `0x8000` and `$8000` are taken too. An error begins `Error.`, or is
written as ZEsarUX writes it (`ERROR loading file`, `ERROR: index out of range`, `Error changing register`); DeZog
takes them all. On a Next, T states are
counted at 3.5 MHz whatever speed the program has set, so that a count and `get-cpu-frequency` give the time taken.

A load or a reset first finishes the frame the machine stood in, as a game is replaced only between frames, and
the machine stands still in cpu-step mode afterwards whether it worked or not.

While the F12 window, DeZog or an agent has the debugger, the commands that change the machine (registers, memory,
ports, loading, resetting) and those that step say so and do nothing; reading it still works. So do they in an online
game and while a replay is recorded. DeZog's own protocol is turned away while this line has the machine.

### Breakpoint conditions

A breakpoint is a condition, weighed before each instruction. It stops the machine where the condition holds:

| Condition | Stops |
|---|---|
| `PC=8005H` | At $8005 |
| `PC=8005H AND SEG3=20` | At $8005 with page 20 in the Next's slot 3 |
| `SP>=FF00H` | Once the stack is back to $FF00 (the end of a call stepped over) |
| `PC=PEEKW(SP-2) AND SP>=FF00H` | On the way out of a routine |
| `A=10 AND FZ=1` | Where A is 10 and the zero flag is set |
| `PEEK(5C3AH)&0FH=3` | Where a byte's low four bits are 3 |

The registers (A to L, AF to HL, IX, IY, their halves, SP, PC, I, R and the second set with `'`), the flags (FS,
FZ, FH, FP, FV, FN, FC), IFF1 and IFF2, OPCODE1 to OPCODE4, SEG0 to SEG7 (the Next's slots, a ROM from 8000H), RAM
and ROM (a 128K's), TSTATES and TSTATESP can be used, with PEEK, PEEKW, FPEEK, NOT, ABS, BYTE and WORD, and the
operators `= <> < > <= >= + - * / & | ^`, `AND`, `OR` and `XOR`. As in ZEsarUX, `&`, `|` and `^` are weighed before
a comparison: `HL&FFH=0` is `(HL&FFH)=0`. A condition that is `PC=` and a number, alone or with others after `AND`, costs nothing until the PC is there; any
other is weighed before every instruction.

`set-breakpointpasscount N COUNT` makes a breakpoint stop the COUNTth time it is met, and every COUNTth after.
`set-breakpointaction N prints TEXT` (or `printe EXPRESSION`, or `printregs`) says something and runs on instead
of stopping: it is printed on OverSpec's output, and sent on the line as a `log>` line, which DeZog shows.

### What it writes

Anyone on this computer can reach the port, as with ZEsarUX's own. So OverSpec writes a file only of the kind the
command makes, by its name, and never by following a link that stands in the file's place: `snapshot-save` writes `.sav` and `.z80`, `save-screen`
`.scr` and `.png`, and `save-binary` `.bin`, `.raw`, `.dat`, `.obj`, `.mem`, `.scr`, `.chr` and `.spr`. It never
writes a script or a program's settings. Turn the port on only when you want it, on a computer you do not share.

## MCP server

Started with `--mcp`, OverSpec is an MCP server that an AI agent can drive, over its standard input and output. For
Claude Code:

```
claude mcp add overspec -- /path/to/overspec --mcp
```

The agent can load games, capture screenshots, press keys and run frames, and read and change memory, registers,
NextREGs, sprites, palettes and the Copper, and press the Next's NMI and Drive buttons (`nmi`). Its `load` can hold
the game at its first instruction (`stopped`) or run it to a breakpoint set before anything has run (`break_at`).
It has the same debugger as F12: source maps, breakpoints on `file.asm:120`, conditions such as
`b[score] > 10 && a != 0`, the call stack, and the source around the program counter, and it can watch ports,
NextREGs and sound chip registers as the F12 window does. The F12 window and the agent see each other's breakpoints
and watches.

Its `sound` tool is for a Next's sound: what the three chips, the DACs and the beeper hold, with each channel's tone
as a note; the last writes to the sound, each with the instruction and source line that made it; and files of it,
as `--sound-export` writes them.

## Tests without a screen

```
overspec --headless --data-dir FOLDER --scenario test.json
```

runs a list of steps with no display or sound, as fast as it can, and prints a line of JSON for each step saying
whether its answer was the one expected. The exit status is 0 when every step passes, 1 when an answer differs, 2
when a step fails, the run takes too long or ends before its steps are done, and 3 when the scenario cannot be read
or a step is not well formed. `--data-dir` must be given on the command line. The format is in the README that
comes with OverSpec.

A scenario can keep the picture and the whole machine at its first failure, and `overspec GAME --state FILE.sav`
then opens the game there, paused, with the debugger on F12.

`--control tcp:PORT` lets a test harness save and load the machine as it runs, by lines of text: `save NAME`,
`load NAME`, `pause` and `resume`, each answered `ok` or `error` and why, between two frames. The saves are kept in
the data folder's `states/`.

## Picture, sound and timing

The **Developer view** (Picture & sound, Developer view) marks where the Copper and the DMA wrote, where interrupts
came and where each sprite is, leaves layers and sound sources out, and shows the palettes, the sprite patterns, the
tile shapes, every NextREG and the sound in place of the picture. The user guide has
[the details](USER-GUIDE.md#the-developer-view); `--show`, `--hide`, `--mute`, `--page` and `--native` set it from
the command line.

For Next programs:

- `--profile FILE` writes the time spent at each instruction address, and `--history FILE` the last 4,096
  instructions with their registers, as OverSpec ends.
- `--sound-export PREFIX` writes the sound as files from start to end: each sound chip's register writes as
  `PREFIX-ay1.psg`, `-ay2.psg` and `-ay3.psg`, and each source alone as a WAV, `PREFIX-beeper.wav`, `-dacs.wav`,
  `-ay1.wav`, `-ay2.wav` and `-ay3.wav`, with `PREFIX-mix.wav` the whole. The sources' files add up to the whole:
  one you have muted in the Developer view is silent in its own file as it is in the whole. Sound coming in from a
  Pi is in the whole only.
- `--sound-log FILE` writes the last 8,192 writes to the sound as OverSpec ends, each with its frame, the byte as it
  was written, the instruction that made it (with its label or source line when a source map or symbols are beside
  the program), and whether the processor, the Copper or the DMA made it; a write a debugger or an agent made says
  it came from outside the machine.
- `--nex-info FILE` prints what a `.nex` file's header holds.
- `--next-core 3.02.05` runs the core before 3.03.03, and `--next-board 5` the third Kickstarter's 4 MB board.

For Spectrum programs, `--record-rzx FILE` records an RZX replay of the game named on the command line, from its
start until OverSpec ends, for example to reproduce a bug. With `--headless` and a scenario, the scenario's keys and
frames are what is recorded.

## Serial ports and the Raspberry Pi

The Next's two serial ports can be connected to a port on this computer (`tcp:PORT`), to a program that is
listening (`connect:HOST:PORT`), or to a pseudo-terminal (`pty`, not on Windows): `--uart-esp`, `--uart-pi`,
`--uart-joy-left`, `--uart-joy-right`.

The Raspberry Pi's debug link lets a program of yours stand in for the Pi: `--pi-spi tcp:PORT`, `--pi-spi-hz` (2
MHz unless given), the Pi's sound with `--pi-sound`, and `--nextpi-sound` to have NextPi send its sound that way. A
program on this computer is far quicker than a real Pi, so what it drives runs smoother here than on a Next.
`--pi-speed real` gives it the pace of a Pi Zero in a Kickstarter 3, as measured on one: the link no faster than 10
MHz and 224 KB a second at 3 MHz, a tenth of a millisecond for each transfer, and the Pi's own working time taken 35
times over. `--pi-speed HZ,TIMES` sets the clock and the factor yourself, and `HZ,TIMES,EACH,PERIODS` also the
microseconds a transfer costs and the clock periods a byte costs. Without it nothing is slowed. The README that
comes with OverSpec has the link's commands.

## Options for programmers

`--mcp`, `--headless` and `--scenario` work only on the command line. The rest work there or in `overspec.ini` beside
OverSpec, as the user guide's [Options and the command line](USER-GUIDE.md#options-and-the-command-line) says. A file
beside a game cannot ask for any of them that opens a port or writes files.

| Option | Does |
|---|---|
| `--debugger PORT` | DeZog's own protocol, port 1024 to 65535 |
| `--zrcp PORT` | ZEsarUX's remote command protocol (ZRCP), port 1024 to 65535 |
| `--stopped` | The program named waits at its first instruction for the debugger |
| `--break-at ADDRESS` | A breakpoint set before the program named has run: a number, `$8000` or a label |
| `--mcp` | Be an MCP server |
| `--headless`, `--scenario FILE` | Run without a screen; run a scenario |
| `--state FILE.sav` | Open the game named as that save left it, paused |
| `--control tcp:PORT` | A test harness's save, load, pause and resume lines |
| `--exit-opcode` | DD 00 ends OverSpec, with A as its exit status |
| `--profile FILE`, `--history FILE` | A Next program's time at each address, and its last instructions |
| `--sound-export PREFIX`, `--sound-log FILE` | A Next program's sound as files, and its last writes to the sound |
| `--nex-info FILE` | What a `.nex` file's header holds |
| `--record-rzx FILE` | Record an RZX replay of the Spectrum game named |
| `--next-core VERSION`, `--next-board ISSUE` | The Next's core (`3.03.03` or `3.02.05`) and board (`2` or `5`) |
| `--show`, `--hide`, `--mute`, `--page`, `--native` | The Developer view |
| `--uart-esp`, `--uart-pi`, `--uart-joy-left`, `--uart-joy-right` | The Next's serial ports |
| `--pi-spi`, `--pi-spi-hz`, `--pi-sound`, `--nextpi-sound`, `--pi-speed` | The Raspberry Pi's link, its sound and its pace |
| `--ui-script FILE`, `--ui-capture MS FILE` | Drive the interface from a script, or capture it after so many milliseconds and quit |
