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
to the next line of your source, N to do the same without stopping in the calls that line makes, F5 to run, and F12
to close the debugger and let the program run. Tab switches to the disassembly, where S and N step single
instructions.

OverSpec finds the source map by name: `game.sld` beside `game.nex`. Keep your source files where the source map
says they are. Without a source map, `game.sym` or `game.map` beside the program (sjasmplus `--sym`, or a z88dk map
file) gives the debugger your labels. For a C program, z88dk's map also carries the source lines and the
variables: see [C programs](#c-programs).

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
(those that changed are highlighted), the flags, the Next's memory pages, whether interrupts are on (IFF1 and IFF2)
and whether the CPU is halted, the stack, memory, the breakpoints and the I/O watches. With a source map the code
view shows your source; without one it shows the disassembly, with labels and line numbers where it has them.

A program that executes HALT with interrupts disabled waits there until an NMI or a reset: to the player it looks
like a game that has frozen. The debugger marks it, and while the program runs its status line says where it halted.

| Key | Action |
|---|---|
| F5 or C | Run until a breakpoint |
| S or Space | Step one instruction; in the source view, step to the next source line |
| N | Step over a CALL, RST, DJNZ, a repeating block instruction such as LDIR, or HALT; in the source view, step to the next source line without stopping in the calls the line makes |
| O | Step out of the current routine |
| P | Stop |
| B, or click the margin | Toggle a breakpoint on the selected line |
| I | Add or remove an I/O watch (below) |
| Up, Down, Page Up, Page Down | Move the selected line |
| Tab | Switch between source and disassembly |
| M | Point the memory view at HL, SP, IX, DE or PC in turn; for a C program, its variables come after PC |
| R | Show another machine in the debugger (below), or this one again |
| F12 or Escape | Close the debugger |

A breakpoint set in the disassembly applies only to the memory page that was mapped at that address when you set
it, so the same address in another page does not trigger it. A breakpoint on a source line is set at every address
that line was assembled to, each in its own page. In the Next's ROM a breakpoint triggers in any page.

If you close the debugger while breakpoints or watches are set, the game runs on and the debugger opens again when
one is hit. If the game was paused when you opened the debugger, it is paused again when you close it.

### Stepping by source lines

While the code view shows source, S and N step by line: the program runs until it reaches a different source line.
A line made of several instructions (a macro, or a line of C) is one step. Code without source, such as a ROM
routine or a library, is run through, so a call into it has returned before the step ends. A loop that is a
single line goes round once per step. A breakpoint, a watch or a break instruction on the way stops the step
there.

S follows a call into a routine that has source. N runs the calls a line makes to their return first; `RST $08`
is treated as an esxDOS call, which returns past the byte after it. Press Tab for the disassembly to step single
instructions.

A step over (N, or the `step` tool's `over`) ends when the call returns, and that is also true of a routine that
leaves a value on the stack for its caller, as some compiler helpers do. If the routine calls itself, the step
runs on to the outer call's return.

### C programs

Build with z88dk's debug information and a map file, with either of its compilers:

```
zcc +zxn -clib=sdcc_iy -debug -m main.c -o game -create-app -subtype=nex
overspec game.nex --break-at _main
```

`game.map` beside `game.nex` is read like a source map. It gives the debugger:

- **The C source.** The code view shows your `.c` files, with the program counter's line marked. Keep the files
  where they were compiled, or beside the map.
- **Breakpoints on lines**, such as `main.c:27`, set with B or the `breakpoint` tool.
- **Steps by line.** S goes to the next C line and into your own functions; N stays in the current function. A
  step that leaves a function stops in the middle of the line that called it, where the call returns.
- **Variables.** Press M until the memory view shows them: the variables of the function the program is in, then
  the program's globals and each file's statics. Each has its value, its C type and where it is. Structs, arrays,
  pointers and strings are shown as C writes them: `where = {x = 9, y = 110 'n'}`, `table = {1, 2, 3, 4}`,
  `text = $8E52 "hello"`.

A local variable is found from its function's frame, which a function built with `-debug` sets up as it starts
(in IX or IY with zsdcc, in memory with sccz80). On a function's first line the frame is not set up yet, and
OverSpec works out where it will be, so the arguments already read correctly. A variable the compiler keeps in
registers is shown from those registers; it is only right while the function is using it. A variable the compiler
removed is listed as kept nowhere.

Line numbers come from the map, which records where each line's code begins. Where two lines begin at the same
address, the later one is shown, because the earlier one made no code of its own. Code in banked sections that
share an address range with other banked code is not matched to lines.

### Another machine in the debugger

The same window can debug a machine somewhere else that serves DeZog's protocol: a real Next running the dezogif
stub over its WiFi, another OverSpec started with `--debugger PORT`, or another emulator.

1. On a real Next, load the stub and press the NMI button, so that the stub is listening.
2. Open the program you are working on in OverSpec and press F12, then **R**.
3. Type the machine's address as `HOST:PORT` (`192.168.1.20:11000`, or `localhost:11000`) and press Enter.

The window then shows that machine: its code, registers, memory pages, stack and memory, read over the link and
kept until it runs. Where the picture was, a panel names the machine. The source map and symbols loaded for the
program open in OverSpec are used for it, so the code view shows your source and breakpoints can be set on source
lines.

| Key | For the other machine |
|---|---|
| F5, S, N, O, P | Run, step, step over, step out and stop, as for OverSpec's own: S and N go by source line in the source view |
| M | The memory view, and a C program's variables as the other machine has them |
| B, or click the margin | Toggle a breakpoint (32 at most, by address) |
| L | Load the program open in OverSpec onto it: a `.nex`'s banks, memory map, SP and PC |
| D | Detach: let it go |
| R | Show OverSpec's own machine again; R once more returns to the other, still attached |

A real Next's stub starts with no program's registers, so press **L** first: that puts your program on the Next
with its start address and stack, ready to run or step. OverSpec's own machine stays stopped where it was while
you look at the other, so the same program can be stepped on both and compared. I/O watches, the picture and the
sound are OverSpec's own machine's only. What a stub can and cannot do (breakpoints in RAM only, steps that do not
stop in ROM) is under [Looking into another machine](#looking-into-another-machine), where the agent's `remote`
tool for the same machine is described.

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

A game returns to where it was last left, from the resume point in the data folder's `saves`, in a run with no
display too. A test or a measurement that uses a data folder again should give `--cold`: every game of the run then
starts from its beginning, and resume points are neither read nor written.

### Replay-driven campaigns

A patch can move the frame on which a game polls its controls. A campaign records the ports and values returned at the original game's input routine, then supplies them in order when the enhanced game polls. The source and target can use different addresses. A changed port or a missing input produces a failing verdict with the read number, PC and port. Separate rules check that the game also reaches the expected places.

The runner needs Python 3.9 or later. It comes with OverSpec, in its `tools` folder (on a Mac, `OverSpec.app/Contents/Resources/tools`), and is `review-tools/campaign_runner.py` in a source checkout. It drives the OverSpec it came with; `--overspec PATH`, given before the command, names another. This example takes the controls from a classic NARC RZX and runs the enhanced build. Place a copy of the supplied `narc.json` (in the `campaign` folder beside the runner) beside the game, the symbols and the trace. File paths in the manifest are relative to it. The output folder must be new.

```sh
python3 review-tools/campaign_runner.py record narc.rzx inputs.bin --read-pc '$9c33' --read-pc '$9c34'
python3 review-tools/campaign_runner.py run narc.json campaign-results
python3 review-tools/campaign_runner.py review campaign-results/sector-0/lead-up.json
```

The reader PC is the PC **after decoding the IN instruction**, while the port is being read. Each input record holds the port's low byte, its high byte, then the value. Recording uses a cold, paused RZX and checks that playback reached its end. The target manifest's `startup` steps go through the game's real menus. The first matching read after startup takes record zero. This works for conversions that keep the original sequence of reads. The frame budget catches a game that stops polling. Extra reads fail unless the manifest explicitly requests `allow_eof`, in which case the report counts how many read the live port after the trace ended.

A rule names an instruction with `pc` (an address or symbol) and optionally its 8K `page`. The `when`, `key` and named `fields` expressions use the debugger's registers, memory, symbols and NextREGs. The values are measured just before the instruction. `input_offset` counts matched reads and `input_done` tests whether all have been consumed. With `data_page`, expression reads at addresses below $2000 use that physical 8K page. This can read a renderer's variables while the original game has a different page mapped there.

```json
{"name":"missing-pose","pc":"actor.find","page":24,"when":"b[hl] == $ff",
 "key":"b[nativebank] * 65536 + w[nativeptr]",
 "fields":{"bank":"b[nativebank]","address":"w[nativeptr]"},"expect_keys":[]}
```

Every match counts. The first appearance of each key saves the completed frame, with an optional `delay` in frames for scenery that takes time to draw. `labels` names the keys in the gallery. `capture: false` counts without writing pictures. `expect_keys` requires exactly that set of keys and `expect_hits` checks the total. A `finish: true` rule must be reached within `max_frames`, then `tail_frames` can let the ending draw. A failed artwork assertion still collects the later sectors. `report.json` holds the verdict, counts and event details. `gallery.html` shows the pictures.

Each captured event has a normal OverSpec checkpoint, its short input stream and a `lead-up.json` scenario. The bundle uses the same game file and any symbol file named by the scenario. The `review` command plays the lead-up in the window, checks the captured picture and leaves the machine paused. For an unattended check, run `overspec --headless --cold --data-dir test-data --scenario lead-up.json`. Both use the saved picture's hash. Captures use the Next's whole display once two frames are available from the checkpoint.

Agents can use the same `campaign_slice` MCP tool directly. Load with `paused: true` to start before the first frame. Give `frames` (1–300), `read_pcs`, the trace `path` and a record `offset`, or use `record: true` during classic RZX playback. Inspection without an input trace needs only the rules and frame count. A rule's optional `seen` object maps previously seen decimal keys to their counts. A new key returns at the end of that frame. The reply contains frames advanced, next input offset, per-rule hit counts and the first observations. The machine stays paused between calls.

### Other test tools

- `--record-rzx FILE` with `--headless` and a scenario records what the scenario plays as an RZX replay (Spectrum
  games only). `--record-next-replay FILE` does the same for a Next game, as a Next replay.
- `--control tcp:PORT` lets a test harness save and restore the machine while it runs. Send `save NAME`,
  `load NAME`, `pause` or `resume` as lines of text; each is answered `ok`, or `error` and the reason, between two
  frames. Saves go in the data folder's `states/`.
- `--exit-opcode` ends OverSpec at DD 00 with A as the exit status (see [Break instructions](#break-instructions)).

## Picture, sound and profiling

The **Developer view** (Picture & sound, Developer view) marks where the Copper and the DMA wrote, where interrupts
occurred and where each sprite is; hides layers and mutes sound sources; and shows the palettes, sprite patterns,
tile shapes, every NextREG and the sound state in place of the picture. The user guide has
[the details](USER-GUIDE.md#the-developer-view). Its pixel inspector describes where each pixel's colour came from,
Save graphics as PNG writes the sprite patterns, tile shapes and Layer 2 picture as PNGs of palette entries, and
Animation sheet keeps each pose of the sprites clicked while the inspector is on as one picture.
`--show`, `--hide`, `--mute`, `--page`, `--native` and `--inspect` set it from the command line.

In the local Next debugger (F12), these controls work on the machine you are running.

| Control | What it does |
|---|---|
| Right-click a game pixel with the inspector on | Choose the pattern, attribute, screen byte or palette entry whose CPU writer you want to break on. The breakpoint uses the recorded PC and RAM page. An agent can list the same choices with `writer_break {"x":65,"y":56}` and set one with `"choice":1`. The window also lists recorded writers for other layers at that pixel. In MCP, include `"all":1` both when listing and when selecting one of those writers. Visible writers keep their original numbers. Pause first when inspecting a moving object. |
| G | Browse the 224 CPU-addressable RAM pages as pixels. J accepts a hexadecimal page and offset such as `04:1000`. Left and Right move one byte, Up and Down one row, and Page Up and Page Down one 8K page. The brackets change bytes per row, V cycles 1, 4 and 8 bits per pixel, Z changes zoom and K changes palette. |
| H | Open the instruction profiler. C runs the program and P stops it to refresh the list. Click a hotspot to read the code in the physical page it executed from, even after the program has paged it out. H returns to the list, then to the code view. |
| U | Undo one executed instruction at a debugger stop. U can be repeated within the current video frame. An agent can do the same with `reverse_step`. The debugger records while attached. An edit, input change or access to external storage starts a new history. Replay recording, PSG export and connected Pi or serial devices limit when a step is available. |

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

For Next programs, `--record-next-replay FILE` records a Next replay of the game named on the command line, a `.nex`
or a `.nxc` patch, from its first frame until OverSpec exits, with a window or without a display:

- The game starts directly for that run, whatever the player's setting, because a replay of a start through
  NextZXOS is limited to 30 seconds and tied to this computer's card. The game's saved start setting and resume
  point are left alone.
- A patch whose build carries its menu has the menu in the replay. A patch whose menu runs by itself is recorded
  from the game's own start, built as chosen.
- A restart, or a saved position taken up, starts the recording again from there, so the replay always ends where
  the run did. A rewind takes the recording back with it.
- As OverSpec exits it writes `FILE.part`, plays it back in `overspec-next-preview` to compare every frame's
  picture, sound and machine state, and renames it to `FILE`. With a window, the window closes first. The check
  takes about a fifth of the time played.
- Exit status 0 means `FILE` holds the checked replay; standard error says `Next replay written: FILE, N frames`.
  Status 1 means none was written, and standard error says why (`no Next replay written: ...`): under two seconds
  played, the game never started, or the playback differed. An earlier `FILE` is then left as it was, and a replay
  that failed its check is kept as `FILE.failed`.

The limits are a Next replay's: 60 minutes, at least 100 frames, and an even number of frames (an odd last frame
is dropped). `overspec-next-preview FILE --verify` checks a replay again at any time.

`overspec-next-preview FILE --render SOUND.wav` renders a replay for a video, once through and as fast as it goes:

```
overspec-next-preview game.rzx --render game.wav --render-times game.times |
  ffmpeg -f rawvideo -pix_fmt rgba -s 640x512 -framerate 875000/17727 -i - -i game.wav out.mkv
```

- Every frame's whole display goes to standard output: 640 by 512 pixels of R, G, B, A bytes, the machine's 256
  rows each written twice, the same picture as a `screenshot` with `native`.
- The sound those frames made goes to `SOUND.wav`, stereo at 44,100 Hz. It is the mix `--sound-export` writes, and
  each frame's samples follow the frame before's, so the pictures and the sound keep step exactly.
- `--render-times FILE` lists each frame's number, the sample it begins at and its length in T states at 3.5 MHz.
  A frame of 70,908 T states lasts 893.44 samples (49.36 frames a second, the rate above); a program that changes
  the machine's timing changes that, as a patched 48K game does when its menu hands over to the game (69,888 T
  states, 50.08 frames a second). Use the list where the rate changes within a replay.
- Each frame is checked against the recording as it is rendered. Standard error ends with a line such as
  `rendered: frames=152 width=640 height=512 pixels=rgba samples=135803 rate=44100 t_states=10778016 clock=3500000`;
  the exit status is 1 if the replay differed or a file could not be written.

## Next cores, boards and patches

**Cores.** The Next follows core 3.03.03 by default, as supplied with System/Next 26.11. `--next-core 3.02.05`
runs the previous core, where memory reads at 28 MHz wait an extra clock and the DMA has no blitter. A saved
position keeps the core it was saved with.

**The 4 MB board.** `--next-board 5` emulates the issue 5 board of the Kickstarter 3 machines. A program reaches the
second 2 MB through the blitter's physical addresses, and NextZXOS through its configuration mode's memory window.
NextREG $0F reads 3 on this board. Replays can't be recorded on it, and online games use the 2 MB board.

**A patch's menu answered on the command line.** `--patch-options LIST` builds the `.nxc` named on the command
line with the menu's choices already made, and starts the game with no menu:

```
overspec --patch-options "Enhanced colours,Smooth scrolling" game.nxc
```

- LIST is names between commas, in any case. A line's name switches the line on; `NAME=STATE` puts it in the state
  of that name or number (`Language=English`); a state's own name is enough where only one line has it.
- LIST can instead be one digit for each line of the menu, in the menu's order: 0 is off, a trainer or a toggle
  is on at 1, a set line has its sets from 1, and the fix line is always 1.
- Lines not named stay off, trainers too. An empty LIST builds the game with nothing chosen.
- The lines are set in the order given, as the menu's keys would set them, and the patch's rules apply after
  each: a line that another needs comes on with it. Naming the fix line (often `Original colours`) changes
  nothing, since it is always on.
- Standard error says what is switched on: `OverSpec: patch options: Smooth scrolling=On, Centred view=On`, or
  `patch options: none`.
- A name the menu does not have, a state the line does not have, lines the rules do not allow together, or a
  file that is not a patch ends OverSpec with status 1 before any window opens, and standard error says why
  (`OverSpec: --patch-options: ...`).
- For that run the game starts directly and from its beginning, as with `--record-next-replay`; the saved start
  setting, resume point and the choice kept from the menu are left alone. It works with a window, with
  `--headless`, and for a patch a scenario loads, where the list fits that patch's menu.

**Files on NextZXOS's SD card.** A build can go straight onto the card NextZXOS boots from, and come back off it:

```
overspec --card-add build/game.nex --card-add assets --card-folder /HOME/dev card.img
```

- `--card-add PATH` (as many as you like) names a file or a folder, which goes with everything in it.
  `--card-folder FOLDER` is the card folder they go in, `/HOME` unless given; it must already be on the card.
  They are copied as NextZXOS boots, before it reads the card.
- While NextZXOS runs, the MCP tool `card` does the same and more: `put` (a `path` on this computer, a `card`
  folder), `mkdir` (a new folder's whole `card` path, made at the same moment), `list` (a `card` folder), `get` (a
  `card` file copied to `path`) and `status`. Dropping a file on the
  window offers the same copy.
- A `put` waits until the card is next reset, which NextZXOS does when it boots and when it mounts its cards
  again: **M** then **Y** in the Browser, or `REMOUNT`. NextZXOS has closed its files and forgotten its view of
  the card at that moment, so the change cannot be overwritten from stale data. The file is read from your
  computer then, so the latest build is what lands. Standard error and `status` say what went on:
  `OverSpec: On the card in /HOME: 3 files`.
- Each `put` goes on whole or not at all. FAT16 and FAT32 cards are supported, with long names; a file of the
  same name is replaced. One file can be up to 24 MB, and the private journal that holds every change to the card
  takes about 30 MB in all. The card image is never written.
- `get` and `list` read the card as it stands, without what NextZXOS has not yet written to it.
- Nothing is copied during online play or while a replay is being recorded; what is waiting goes on at the
  first reset after.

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
| `$8007` | Byte count, 0 to 4096 (4 bytes), then that many bytes | None: the bytes are skipped. Use it to pad what you send |
| `$8008` | 4 bytes, ignored | None. OverSpec stops waiting for your next message; a Pi held to its own time (below) runs in real time until it sends another |

A `$8002` or `$8006` wait is at most 10 seconds, after any `--pi-speed` multiplier; send a longer one in parts. After
each reply, OverSpec briefly waits for the next message, so a program that sends its next message at once stays in
step with the Next's clock. `$8005` gives the Next's time, which counts forward only, so the program can keep time by the emulated
machine rather than by this computer's clock.

With `--pi-spi connect:HOST:PORT`, OverSpec connects to a program that is listening, rather than listening itself,
and treats it as a Pi with a clock of its own, such as the one QEMU runs. While it is connected, the Next runs in step
with real time, each frame spread over its own length, so a message is acted on as soon as it arrives. A reply is
held back until real time reaches the end of a long transaction, and OverSpec does not wait for the next message.

With `--pi-speed` as well, a Pi that OverSpec connects to is held to its own time instead. It reports its time with
`$8002`, and after each reply the Next waits for its next message, for up to a quarter of a second of real time, so
the Next goes on only as far as the Pi's time has. `$8008` lets the Next run in real time until the Pi's next
message. [AlpineNext at a real Pi's speed](#alpinenext-at-a-real-pis-speed) describes how OverSpec uses this for
the Pi it runs.

### Pi sound

A program on the `--pi-spi` link sends sound with `$8003`: samples as left and right, 16-bit signed, played at the
rate set with `$8004` (44,100 Hz unless set). Send a little ahead of time and pace yourself with `$8002`. The Next
program decides whether the Pi's sound is heard, with NextREG $A2 (the Pi's I2S input). The Next's own sound is not
sent to the Pi.

The Pi's own system, AlpineNext (or NextPi on older cards), can stand behind the Next as well. The user guide's
[The Raspberry Pi](USER-GUIDE.md#the-raspberry-pi) covers the usual way: choose its card image in the settings,
and OverSpec starts it in QEMU and sets up its sound and its SPI link. To run QEMU yourself instead, with the Pi's
serial ports listening on 5555 and 5556 and its SPI link forwarded to 5557:

```
overspec --uart-pi connect:127.0.0.1:5555 --pi-sound connect:127.0.0.1:5556 --pi-spi connect:127.0.0.1:5557 --nextpi-sound
```

QEMU's side of the SPI link is a USB network adapter on QEMU's user network, closed to everything but the one port
the Pi connects to, 10.0.2.100:5557:
`-netdev user,id=pispi,restrict=on,guestfwd=tcp:10.0.2.100:5557-tcp:127.0.0.1:5557,,server=on,,wait=off,,nodelay=on -device usb-net,netdev=pispi`.
Give the serial ports `nodelay=on` as well (`-serial tcp:127.0.0.1:5555,server=on,wait=off,nodelay=on`): without
it, QEMU holds back the second TCP segment of a message until the first is acknowledged, which takes 40 ms. The
kernel command line needs `dwc_otg.fiq_enable=0 dwc_otg.fiq_fsm_enable=0 dwc_otg.nak_holdoff=0`: the Pi's USB
driver hangs at the first device on QEMU's USB controller when it uses the FIQ, as it does on a real Pi.

`--pi-sound` takes the Pi's sound stream from the second port: each piece of sound is the letters `MZPI`, a WAV
header and the samples. `--nextpi-sound` makes OverSpec send the Pi a setup command each time the serial connection
reaches its `SUP>` prompt (AlpineNext and NextPi both show it). It sends the sound to that port, and starts a small
program of OverSpec's, `pi-guest/overspec-spi.c`, that serves `/dev/spidev0.0` through CUSE (character devices in user space) and passes each SPI
message to the `--pi-spi` link over the USB network adapter, using the protocol above: each chip-select period is
one transaction. It puts the adapter in its RNDIS configuration and pads each message with `$8007` to whole TCP
segments, because QEMU's USB controller passes on a transfer of 1536 bytes or less 64 bytes at a time, a quarter of
a millisecond apart, and only full RNDIS frames are longer than that. AlpineNext's own tools, `nextspi` and `nextspi.py`, then reach the Next unchanged. Nothing on the card
is changed. When the setup is done, OverSpec prints `UART Pi: set up; the Next has the line`. What the Next sends
during the setup waits for it; what it sends before the line to the Pi is up is lost, as over a wire with nothing
at the other end. Started this way, OverSpec neither starts QEMU nor supplies the Pi's system.

The helper is C, built for the Pi Zero (ARMv6, static) by `pi-guest/build.sh` into `desktop/pi_spi_helper.h`, which
OverSpec carries, so building OverSpec needs no ARM compiler. Rebuilding the helper needs Docker able to run ARM
containers. `review-tools/check_fixes.sh` runs the helper on this computer against a stand-in for the link, and
fails when the header was built from an older source.

The helper serves an SPI message in one CUSE request: it reads the transfer list and the bytes to send straight out
of the calling program's memory (`process_vm_readv`) and writes the answer back the same way, where the kernel's way
takes three requests, and it sends a change of clock in the same write as the transfer. It makes one connection and
keeps it: QEMU's forwarded port is a single stream to OverSpec for every connection the Pi makes to it, and hands
what OverSpec sends to whichever of those connections it finds first, so a connection closed and made again can lose
its answers to the old one. QEMU also accepts the Pi's connection whether or not OverSpec is connected, and drops what
the Pi sends meanwhile. So the helper uses the connection only once OverSpec has answered a `$8005` on it, within a
second, and asks again after an answer that has not come in 20 seconds. Until then programs on the Pi get zeros, as
with no Next, and the helper asks again a second later. While an answer is late it sends a segment of `$8007`
padding every 20 ms: QEMU's user network can hold back what OverSpec sent until the Pi sends something more, and
without the padding an answer after a three-segment one waited 20 seconds. Even so, each transaction
costs the emulated Pi about 2 ms besides its bytes, most of it in QEMU's Pi Zero switching between processes and in
its USB network, where a real Pi's costs about 0.1 ms. Small transfers run at about 400 a second; 4 KB transfers at
about 170 KB a second at 2 MHz, about a real Next's rate, or 450 KB a second at 10 MHz.

When OverSpec starts QEMU itself, it reads the kernel (and AlpineNext's initramfs and `cmdline.txt`) and
`bcm2708-rpi-zero.dtb` from the card image's first partition into `pi/` in the data folder. The device tree gets
two changes in place, each keeping its length: the second serial port (`uart1`, the mini UART) is switched on, for
the sound, and the power manager (`brcm,bcm2835-pm`) is renamed so no driver takes it, as QEMU does not model it
and AlpineNext's kernel stops when it probes it. AlpineNext's command line gets `8250.nr_uarts=1`, without which
its kernel makes no port for the mini UART. QEMU takes an SD card only in 512 KB steps, so an image of another size
is reached through `pi/card.qcow2`, a thin overlay made with `qemu-img`; QEMU runs with `-snapshot`, and the card
image is only ever read. Its serial ports listen on 11555 and 11556 and its forwarded SPI port on 11557, all on
this computer only, unless `--pi-spi` is given, in which case the SPI link is left out.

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

### AlpineNext at a real Pi's speed

**Pi speed** on the Pi and WiFi page has two settings for the Pi that OverSpec runs in QEMU. **Fast**, the default,
runs the Pi as fast as QEMU goes and keeps the Next to real time. Each transaction costs the emulated Pi about 2 ms,
but its computing runs at your computer's speed, so a Next program that has the Pi do heavy work runs as well as on
a real Next or better. **Real Next** gives the Next a Pi of a real one's speed, whatever your computer's:

- QEMU runs with `-icount shift=1`, so the Pi's clock counts its instructions, 2 nanoseconds each, the same on any
  computer. A Pi Zero's ARM1176 at 700 MHz takes about that, one instruction with another.
- The helper runs with `--timed`. It measures the program's time between transfers on that clock, less the 55
  microseconds each CUSE request costs the emulated Pi, which a real Pi's spidev does not. It sends that time with
  `$8002` in the same write as the transfer, and every 2 ms while the program computes. After 50 ms with no request
  it sends `$8008`: AlpineNext's tape keys service reads the Next's status ten times a second, and between its reads
  the Next runs in real time.
- The link costs what `--pi-speed real` gives: 10 MHz at most, 104 microseconds a transfer, 13 periods a byte. The
  Pi's time is taken as it is reported.
- After each reply the Next waits for the Pi's next message.

So the Next sees the Pi's time and not QEMU's. When QEMU runs slower than a real Pi, the Next runs slower than real
time, and its sound with it. Under `-icount`, QEMU takes about 100 microseconds of your computer's time for each
access to an emulated device's registers, and the USB network the link runs over makes many, so a program that
talks to the Next all the time runs much slower than real time: the GTA port ran about 7 times slower on a 2024
laptop, while the Next saw it at the pace the Pi's clock gave. Changing the speed restarts the Pi. `--pi-speed` on
the command line selects Real Next too, with its own figures if you give numbers.

Not modelled yet: the Pi's own clock also counts the time each transaction spends in QEMU and OverSpec, about 1 ms,
where a real Pi's spidev returns after 0.1 ms; and the Pi's serial line and sound run in real time, not in step with
the Next. The 2 ns figure is a first estimate, to be measured against a Pi Zero in a Next.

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

`step` with `line: 1` steps to the next source line, and with `over: 1` as well it does not stop in the calls
that line makes. `variables` lists a C program's variables as the F12 window does: those of the current function,
with `all: 1` the globals too, or with `name` a single variable. See [C programs](#c-programs).

The `sound` tool reports a Next's sound state: what the three sound chips, the DACs and the beeper hold, with each
channel's tone as a note; the latest sound writes, each with the instruction and source line that made it; and
files of the sound, as `--sound-export` writes them.

The `card` tool puts files on the SD card NextZXOS is running from and reads them back: see
[Next cores, boards and patches](#next-cores-boards-and-patches).

`settings` with `machine` (`128k`, `P340` and the other names `--machine` takes) runs every tape on that model from
then on, whatever its file name says; a game running from a tape restarts on it, which is refused while the debugger
has the machine stopped or a replay is being recorded. `status` gives the model running.

`settings` with `fast_forward: 1` runs frames as fast as the computer can, without sound, until `fast_forward: 0`,
in a window as well as with `--headless`. Only the pace changes: every frame is the same as at normal speed, so
recordings, replays and rewind are unaffected. It is refused during an online game.

`registers` includes IFF1 and IFF2, and a line for a HALT the CPU is waiting in. When the CPU has halted with
interrupts disabled, `status` says so, and so does a `continue` that runs out of frames, since no breakpoint will
be reached.

On a Next, `read_memory` and `write_memory` also take `page`, a RAM page (8K, 0 to 223) addressed by its own number
whatever the slots hold, with `address` an offset into it that runs on into the following pages; or `layer2: 1`, the
picture Layer 2 shows (48K or 80K from NR $12's bank, as NR $70 sets the resolution), all of it unless `length` says.
Either reads up to 81,920 bytes at once. `path` writes the bytes read to a file, or writes a file's bytes to memory,
instead of hex.

`watch` and `watch_io` with `log: 1` stop nothing. Every access the watch matches is recorded instead, with the frame
and the T state within it, whether the CPU, the Copper or the DMA made it, the instruction that made it (its address
and the page there; an interrupt's stack writes are marked as such), what was read or written and the value.
`watch_log` lists the latest 100, or `count` of them from position `from`; `path` writes all those kept (the latest
262,144) to a tab-separated file, and `clear: 1` empties the log. A logging watch on memory is removed with `log: 1`
as well as `remove: 1`. Logging watches and stopping watches can be set together.

`pixel` tells where a pixel of a Next's picture came from, as the last frame drew it: `x` and `y` in the 320 × 240
picture `screenshot` returns at scale 1. It gives the colour shown, the layer it came from and the layer order, then
each layer at that pixel with its colour and palette entry: the sprite, its pattern and the pixel within it; Layer 2's
byte as a page and offset; the tile, its attribute, its map entry and its shape; and the ULA's byte, bit and attribute.
The first call turns the inspector on and runs one frame to fill it (while rewound, the frame shown is made again
instead, and live stays there to go back to). The inspector records every pixel as the frame
is drawn, with the registers as they were at that moment, so split screens and Copper effects are described exactly,
and later calls answer at once, even while the game is paused or stopped in the debugger. It costs some speed until
`inspect: 0` turns it off. The Developer view's Pixel inspector shows the same for the pixel under the pointer.
`pixel` also says who wrote each layer's bytes, as `wrote` does: the sprite's pattern byte and its attribute 3, Layer
2's byte, the tile map entry and shape byte, the ULA's byte and attribute, and each palette entry.

`mark` marks the frame, as the player's Insert key does: a folder in the data folder's `marks` with `marked.png`,
`strip.png` (the eleven frames before it, every fifth), `mark.txt` (the game, its file's SHA-256, a patch's choices,
the machine, the version and the frame), `marked.sav`, and `lead-up.sav`: the machine three or four seconds before,
followed by what the machine was given on each frame after (the keys by rows, both joysticks, the Next mouse's moves
and buttons) and a hash of each frame's picture. The answer is the folder and the text. `load_state` of a lead-up says
how many frames it holds; the frames run after it are given those inputs, each picture is checked, and the run ends,
paused, on the marked frame, or on the first frame whose picture differs. A lead-up is an ordinary save with its frames
after it, so an older OverSpec refuses it as damaged. `--state` plays one too.

`wrote` tells who last wrote a byte of a Next and where its value came from. While the inspector is on, OverSpec keeps
the last write to every byte of RAM (and of the DivMMC's memory on a machine started through NextZXOS), every sprite
pattern byte, every palette entry and every sprite attribute byte. Ask with `address` (as paged now) or `page` and
`offset`, `pattern` (0 to 16383), `palette` (0 to 7, numbered as NR $43 numbers them) and `entry`, or `sprite` and
`byte` (attribute 0 to 4; 3, the one holding the pattern, by default), with `length` for a run of up to 256. Each answer
gives the frame as `status` counts it and the T state in it, then who wrote: the CPU and the address and page of the
instruction, the Copper and its instruction number, the DMA and the instruction that started it, OverSpec's NEX
loader, esxDOS reading a file for the program, or a debugger. A copy names its source: RAM copied by LDI, LDIR and
their relations, OTIR, OUTINB or the DMA, with the page and offset; a port read by INI or the DMA; a byte of the SD
card, with the card's file and the place in it; or a file, with the place in it. A copy is followed by the write that
first brought the byte in, so a pattern the DMA copied from a buffer names the file NextZXOS read it from, or the
routine that made it. Writes during a start through NextZXOS are marked as the start's. A byte written from a
register (`LD (HL),A` after `LD A,(DE)`) counts as made by that write: copies are followed, registers are not. Writes
are kept from the moment the inspector comes on: `--inspect` keeps them from the first frame, and while they are kept
a game starts from its beginning rather than from a resume point or a kept NextZXOS start. Asked while the inspector
is off, `wrote` turns it on and says so. A state loaded forgets what was kept. A rewind puts the record back as it was
at the point it goes back to: each rewind point keeps the entries as they were before their first change after it,
so a byte written before the point and again since says who wrote it first. That history is at most about 3 million
entries (some 130 MB); past that the oldest points' go first, and `wrote` says a byte with nothing kept may have
been given up for room.

`export` writes a Next's graphics to `path` as a PNG in which each pixel is a palette entry, with the palette the game
displays them in and its transparent entries: `what: sprites` for the 64 8-bit patterns (`bits: 4` for the 128 4-bit
ones), `tiles` for the shapes NR $6F points to (256 or 512, or `count`), or `layer2` for the Layer 2 picture (NR $12's
bank unless `bank` is given, at NR $70's resolution). `offset` adds a palette offset to the patterns' or tiles' entries,
and `second` chooses the first or second palette. The Developer view's Save graphics as PNG writes all of them to the
pictures folder.

`rewind` looks back as F6 does, by the frame: the game stops and shows an earlier frame, made again from the rewind
points and what the machine was given on each frame since (about 24 seconds back). `frames` is how many frames
before live, `step` moves on (positive) or back from the frame shown, and with neither it goes five seconds back,
or five further. Each frame's picture is checked against the one shown at the time: a frame that comes out
otherwise (a network, a Pi or a UART gave the machine something the log does not keep) is said, and stepping stops
there. `screenshot`, `pixel`, `wrote` and the other tools that read the machine describe the frame shown; what
`wrote` says was written is what had been by then. With the inspector on, each frame is made from a rewind point,
where the record can be put back, so a step back takes longer. `live` goes back to live as the machine was, and the
inspector describes the live frame as it was drawn, split screens included; `play`
plays on from the frame shown and gives up the frames after it, paused or running as before, and running frames plays
on from it too. A lead-up being played (`mark`) waits while rewound: `live` goes on with it, `play` ends it. No
debugger attaches while rewound (`break`, DeZog, ZRCP and F12 are refused until `live` or `play`).

`animation` makes a contact sheet of a character's poses. `sprite` chooses a sprite and its group (its anchor and the
sprites relative to it); `sprites` a list of numbers, for a character made of separate anchors. Recording starts at
once and the inspector is turned on: each frame run after it (`run`, `keys`, `joystick`), the chosen sprites' pixels
are taken as the frame drew them, in their final colours, and a pose that differs from every one kept is kept, with
its first frame as `status` counts it. A pose is placed by where the first chosen sprite was drawn in the frame, so
poses of a moving character line up, the same pose seen elsewhere on the screen is the same pose, and the same pixels
placed differently from that sprite (one moved from its anchor) are a pose of their own. `path` then writes the sheet
as a PNG (the poses in rows of eight, at three, two or one times their size, no more than 2,048 pixels either way,
each with its first frame under it) and
answers with each pose's first frame and how many frames it was shown. Up to 256 poses and 3,000 frames are kept.

### Looking into another machine

The `remote` tool makes OverSpec the debugger of a machine somewhere else that serves DeZog's protocol: a real
Next running the dezogif stub over its WiFi (press the Next's NMI button first, so the stub is listening), another
OverSpec started with `--debugger PORT`, or another emulator's debugger port.

| Action | What it does |
|---|---|
| `attach` | Connect to `target`, written `HOST:PORT` with a numeric address or `localhost` (`192.168.1.20:11000`) |
| `status` | What is attached, the protocol version it speaks, whether it is running, its last stop and how many breakpoints are set |
| `registers` | The target's registers and its memory slots |
| `read_memory` | `length` bytes (up to 4,096) from `address`, as the target's processor sees them |
| `disassemble` | `count` instructions from `address`, or from the target's PC when no address is given |
| `stack` | The words on the target's stack, and the calls among them: where each returns to and where it was called from |
| `nextreg` | One Next register of the target |
| `variables` | A C program's variables on the target: the current function's, with `all: 1` the globals too, or the one called `name` |
| `set_register` | Set `register_name` (`pc`, `sp`, `af`, `bc`, `de`, `hl`, `ix` or `iy`) to `value` |
| `write_memory` | Write `bytes` (hex, up to 1,024) at `address` |
| `load` | Put the `.nex` file at `path` on the target: its banks, memory map, SP and PC |
| `breakpoint` | Set a breakpoint at `address`; with `remove: 1` take it out; with nothing, list them (32 at most) |
| `continue` | Let the target run, to the address `to` when given; answers where it stopped, or after `seconds` (5 unless given) that it is still running |
| `step` | Run one instruction; with `line: 1`, run to the next source line |
| `over` | Run one instruction, a call or a repeating instruction to its end; with `line: 1`, run to the next source line without stopping in calls |
| `out` | Run to where the current routine returns |
| `pause` | Stop a target that was let run |
| `detach` | Let the target go |

Addresses can be symbols from the map loaded in this OverSpec, and source lines and C variables come from that map
too: load the program's `.sld` or z88dk `.map` with the `symbols` tool, or open the program in this OverSpec. A
step by lines on a target is made of single-instruction steps, so a long line takes a moment over WiFi; it gives
up after 4,000 instructions without reaching another line. What is read from a stopped target is kept until
it runs or is changed, so reading the same place twice costs one request. A target that is slow, silent or sends
something that is not the protocol is given up on after a few seconds, and the tool says why; OverSpec itself
never waits on it. What is asked of a target is never done to OverSpec's own machine.

**On a real Next.** The dezogif stub, entered with the NMI button, does not hold the registers of the program it
interrupted: every register reads 0, and a run would restart the machine from address 0, so it is refused until a
program has been loaded or `pc` and `sp` have been set. The stub is for a program the debugger starts: `load` a
`.nex` (or write code and set `pc` and `sp`), set breakpoints, then `continue`.

- **Breakpoints.** The stub keeps none of its own. OverSpec has it change the byte at each breakpoint before a
  run and puts the bytes back when the target stops, so memory you read while it is stopped is the program's
  own. A breakpoint must be at an instruction's first byte, in RAM. A run that begins on a breakpoint is stepped
  off it first.
- **Steps.** A step is a run to wherever the instruction can go next, worked out from the instruction, so it
  cannot stop in ROM: a call or restart into ROM runs to its end, `RST $08` is taken to be an esxDOS call, which
  returns past the byte after it, and a conditional jump back to itself (`DJNZ $`) runs until it falls through.
- **Loading.** `load` sends the program's banks and sets the memory map, full speed, SP and PC as the `.nex` loader
  does. It does not send the file's loading screen, palette or Copper program, and it refuses a program that reads
  on from its own file as it runs, which only a start from the card can give it.
- **Pausing.** While the program runs, the stub interrupts it once a frame, with an NMI from a Copper list, to
  listen for a pause. `pause` then stops the program wherever it is, and the answer gives the address its
  registers hold. A program that sets up its own Copper list replaces the stub's, and `pause` has no effect until
  you press the NMI button. The once-a-frame interruption also shows up in timing measurements.
- **Coming back.** After `detach` the stub keeps the program and its registers, so you can attach again and carry
  on. Power-cycle the Next when you have finished: the program you loaded has replaced what was in memory.
- If the line is lost while the target runs, breakpoint bytes may still be in its memory: `status` says so, and
  loading the program again clears them.

These notes were checked against dezogif_ng 2.2.1 (DZRP 2.1) on a real Next, with a C program built by z88dk:
breakpoints, steps by instruction and by source line, the call stack, C variables, run and pause.

Another OverSpec or an emulator that keeps breakpoints itself is given them as they are set, and can stop anywhere.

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
| `snapshot-save FILE` | Save the machine: `.sav` (OverSpec's own, Spectrum or Next) or `.z80` (Spectrum, with all eight banks of a 128K) |
| `get-machines`, `set-machine NAME`, `get-current-machine` | The models, by ZEsarUX's names; run tapes on one from now (a game running from a tape restarts on it); the model running |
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
| `--cold` | Start every game from its beginning; resume points are neither read nor written |
| `--control tcp:PORT` | Accept a test harness's `save`, `load`, `pause` and `resume` commands |
| `--exit-opcode` | Exit at DD 00, with A as the exit status |
| `--profile FILE`, `--history FILE` | Write a Next program's time at each address, or its last 4,096 instructions |
| `--sound-export PREFIX`, `--sound-log FILE` | Write a Next program's sound as files, or its last sound writes |
| `--nex-info FILE` | Print a `.nex` file's header |
| `--record-rzx FILE` | Record an RZX replay of the named Spectrum game |
| `--record-next-replay FILE` | Record a Next replay of the named Next game, checked as OverSpec exits |
| `--patch-options LIST` | Answer the named `.nxc` patch's menu: the game is built as chosen and starts with no menu |
| `--card-add PATH`, `--card-folder FOLDER` | Put a file or folder on NextZXOS's SD card as it boots (`/HOME` unless a folder is given) |
| `--next-core VERSION`, `--next-board ISSUE` | The Next's core (`3.03.03` or `3.02.05`) and board (`2` or `5`) |
| `--show`, `--hide`, `--mute`, `--page`, `--native`, `--inspect` | The Developer view |
| `--uart-esp`, `--uart-pi`, `--uart-joy-left`, `--uart-joy-right` | Connect the Next's UARTs |
| `--pi-spi`, `--pi-spi-hz`, `--pi-sound`, `--nextpi-sound`, `--pi-speed` | The Raspberry Pi's link, its sound and its timing |
| `--ui-script FILE`, `--ui-capture MS FILE` | Drive the interface from a script, or capture it after MS milliseconds and exit |
