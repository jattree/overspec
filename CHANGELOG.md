# OverSpec changes

## 0.8.20261207

Campaigns: a patched Next game checked against the original's own play.
Next games take less of the computer's time.

Saves and resume points from 0.8.20261206 remain compatible.

- **Faster Next games.** A loop that waits for a raster line, or for a byte
  in memory that an interrupt clears, now runs straight to the next event
  that can end it, with the same picture, sound and machine state at every
  frame. Without the speed limit, Warhawk runs about 3.5 times as fast and
  Angry Bloaters about 1.5 times. Other Next games gain 10 to 30 percent
  from less work between instructions and a quicker layer mix.

### For programmers

- **Campaigns.** `tools/campaign_runner.py`, which comes with OverSpec and
  needs Python 3.9 or later, records the inputs a classic RZX replay reads at
  the original game's input routine and feeds them, in order, to the patched
  Next game when it polls. Rules on the patched game's code say where it must
  get to and what it must never meet. The first time each is met, OverSpec
  keeps the picture and a lead-up that plays to that frame again, with a
  gallery and a report saying pass or fail, and where an input no longer
  matched. Over MCP the tool is `campaign_slice`, and `load` takes
  `paused: true` to start a game before its first frame.

## 0.8.20261206

Who wrote a mirrored or rotated tile's pixel, put right.

Saves and resume points from 0.8.20261205 remain compatible.

### For programmers

- **Who wrote it** names the right shape byte for a pixel of a mirrored or
  rotated tile. It named the byte at the same place in the tile as drawn
  unturned.

## 0.8.20261205

Rewind by the frame, marked moments, and who wrote every byte a Next draws.

Saves and resume points from 0.8.20261204 remain compatible.

- **Rewind, frame by frame.** F6 now stops the game and shows it five seconds
  ago, with a bar under the picture, and keeps the game as it was. Left and
  Right step a frame (hold to keep going), Shift a second, F6 five seconds
  further, Home and End the oldest and newest frames, about 20 seconds back.
  Enter or F10 plays on from the frame shown; Escape or Backspace goes back to
  live with nothing lost. Every frame is the one that was shown, made again
  from what you pressed then. A controller steps with the pad and shoulders,
  A plays from here and B goes back. Rewind 5 seconds in the game's menu opens
  it too.
- **Mark a moment.** Insert (Command-D on a Mac; a controller's Share, Capture
  or touchpad button) keeps the moment without stopping the game, in the data
  folder's `marks`: the picture, a strip of the frames before it, a text of
  the game, its checksum, a patch's choices and the frame, the machine then,
  and its lead-up. Dropping the lead-up on OverSpec plays the seconds before
  the mark again, exactly, and stops on it.

### For programmers

- **Who wrote it.** With the Next's pixel inspector on, each pixel also says
  who last wrote the bytes behind it, its sprite attribute and its palette
  entry: the frame and T state, and the instruction and its RAM page, the
  Copper, the DMA and the instruction that started it, the NEX loader or
  esxDOS. A copy keeps where its byte came from: RAM, a ROM, a port, the SD
  card (with the file and place in it) or a file. Rewound, it describes the
  frame shown. The MCP server's `wrote` tool asks about any byte.
- **Animation sheet.** Click sprites with the inspector on, then choose
  Animation sheet in the Developer view and play: every distinct pose is
  kept once, in the colours shown and lined up, and saved as one PNG with the
  frame each was first seen. The MCP server's `animation` tool does the same.
- **Over MCP:** `mark` and `rewind` do what Insert and F6 do.

## 0.8.20261204

For Next programmers: a pixel inspector, graphics saved as PNG files, memory
read by page, and watchpoints that log.

Saves and resume points from 0.8.20261203 remain compatible.

### For programmers

- **Pixel inspector.** In Picture & sound, Developer view, Pixel inspector:
  point at the picture to see where a pixel's colour came from: the layer
  shown and the layer order, each layer's palette entry, the sprite and the
  pixel in its pattern, the tile and its attribute, or the byte of Layer 2
  or of the screen. It records each frame as it is drawn, so split screens
  and Copper effects are described exactly, and it works while the game is
  paused. `--inspect` turns it on, and the MCP server's `pixel` tool asks it.
- **Graphics as PNG.** Developer view, Save graphics as PNG writes the sprite
  patterns, the tile shapes and the Layer 2 picture to the pictures folder
  as PNGs of palette entries, with the game's palette and its transparent
  colour. The MCP server's `export` tool writes each of them.
- **Memory by page over MCP.** `read_memory` and `write_memory` take a Next
  RAM page by its own number, or the whole Layer 2 picture, and can read to
  or write from a file.
- **Watchpoints that log.** Over MCP, `watch` and `watch_io` with `log: 1`
  record every access instead of stopping: the frame, the instruction and its
  page, whether the CPU, the Copper or the DMA made it, and the byte.
  `watch_log` reads them back or writes them to a file.

## 0.8.20261203

Every tape in a run can be put on one Spectrum model, from the command line,
a game's `.ini`, ZRCP or the MCP server.

Saves and resume points from 0.8.20261201 remain compatible.

### Spectrum

- **One model for every tape.** `--machine NAME` runs every tape on the
  model named, whatever its file name says: `16k`, `48k`, `128k`, `P2`,
  `P2A40`, `P340`, `Pentagon`, `TC2048` or `TS2068`. `machine=NAME` in the
  `.ini` beside a game started from the command line does the same. A
  snapshot, a disk or a cartridge keeps its own model. A place left in a
  tape game on another model is kept, and the game starts afresh.

### For programmers

- **Choose the model over ZRCP.** `get-machines` lists the models, and
  `set-machine NAME` (or `sm`) runs every tape on one from then on. A game
  running from a tape restarts on it.
- **Choose the model over MCP.** The `settings` tool takes `machine`, with
  the same names, and `status` gives the model running.

## 0.8.20261201

AlpineNext runs on the emulated Raspberry Pi, with its SPI link to the Next.
Games started through NextZXOS are ready much sooner, and an SD card image
can be opened like a game. 149 NexClash patches come with OverSpec, and each
finds your copy of its game anywhere in your games folder.

Saves and resume points from 0.8.20261129 remain compatible.

### Spectrum Next

- **AlpineNext on the Raspberry Pi.** The emulated Pi boots AlpineNext from
  its official card image, with its SPI link to the Next. Pi speed on the Pi
  page, or `--pi-speed`, holds the Next and the Pi to a real Pi Zero's pace.
- **Faster start through NextZXOS.** A game started through NextZXOS is
  ready as soon as its program begins. Bubble Bobble starts in 12 seconds
  where it took 54.
- **Open an SD card image directly.** Opening a card image, or dropping one
  on the window, boots NextZXOS from it. The card chosen in the settings is
  left as it was.
- **Boot ROM from the FPGA core.** The boot ROM chooser accepts the core's
  `bootrom.vhd` file.
- **Sound and frame timing.** The Next's sound chips run from the Next's own
  1.75 MHz clock, and its frame rate is 49.36 Hz with the +3's timing.
- **Faster writes to the SD card.** NextZXOS no longer waits for a timeout
  after each sector it writes.
- **Joypad buttons.** A Next joypad's A, B, C and Start buttons are on the
  comma, full stop, slash and backslash keys, and a controller's Start is
  the pad's Start.
- **A patch's own menu.** A NexClash patch whose build has no room for its
  menu shows the menu first, then starts the game as chosen. The choice is
  kept for next time. Patches for R-Type 1.1 and 1.2 open, known bad dumps
  are refused with the patch's own message, and a colours option that
  starts switched on is shown that way.

### NexClash patches

- **149 patches.** The patches that come with OverSpec are now the 149
  published for 147 games, each in its current version.
- **Your copy of the game, wherever it is.** A patch plays from your own copy
  of its game anywhere in your games folder, under any name. It no longer has
  to sit beside the patch.
- **Play says what a patch needs.** With no copy of the game, Play names the
  file the patch was made for and lets you choose it. Before, it showed one
  line at the bottom of the window.

### Library

- **Search from the keyboard.** The / key that opens Search is no longer
  typed into the search box the first time it is pressed.

### For programmers

- **Record and render Next replays.** `--record-next-replay FILE` records a
  Next game from start-up. `overspec-next-preview FILE --render SOUND.wav`
  renders a replay as frames and sound for a video.
- **Answer a patch's menu on the command line.** `--patch-options LIST`
  builds a patch with the named options switched on.
- **`--cold`** starts a game from its beginning, with no resume point read
  or written.
- **Guides.** The user guide and the developer guide are rewritten.

## 0.8.20261129

OverSpec now emulates Spectrum Next core 3.03.03, including its blitter, and
the Kickstarter 3 board's 4 MB of memory. Next timing and the Raspberry Pi
link's pace were measured on a real Next and the Pi Zero inside it.

Spectrum games can now be recorded as RZX replays, and existing Spectrum
replays can be opened directly from the library.

Saves and resume points from 0.7.20261122 remain compatible.

### Spectrum Next

- **Core 3.03.03 and blitter support.** The default Next core is now 3.03.03,
  as supplied with System/Next 26.11. DMA blitter operations include
  rectangles, fills, transparent colour and Layer 2 addressing by X and Y.
  Use `--next-core 3.02.05` for the previous core. Saved states keep their
  core version.
- **4 MB board support.** Use `--next-board 5` to emulate an issue 5 board
  with 4 MB of memory, as fitted to the Kickstarter 3 Next.
- **Hardware timing measured on a real Next.** Test programs run on a real
  Next were used to check DMA prescaling, CTC counter reads, memory
  contention, and changes to display rate or timing part way through a
  frame. OverSpec now follows those measurements.
- **Z80N instruction flags corrected.** ADD HL,A and its DE and BC forms now
  clear carry. LDWS sets flags as ADD D,1 does.
- **NMI and Drive buttons.** F7 and F8 press the Next's case buttons. When
  running through NextZXOS, NMI opens its menu. Both buttons are also on the
  Next machine page, alongside display rate and SD card speed settings.
- **Intermittent WiFi connection failures fixed.** Connections could fail
  immediately on about every other attempt, even when the network was
  working. GetIt installations now complete, and a failed connection reports
  a reason.
- **NexClash patch loading fixes.** Patches without room for their start-up
  menu now run without it. Loading screens appear while a patch is prepared,
  and are read from the correct place in both TAP and TZX copies of a game.
- **Descriptions for game options.** Patches can explain what their gameplay
  switches change. The descriptions appear beneath the switches in Game
  options.

### Spectrum

- **Record RZX replays.** Use Record replay in Picture & sound to record a
  Spectrum game. From the command line, `--record-rzx FILE` records the named
  game from start-up. The files play in other Spectrum emulators that
  support RZX.
- **Open RZX replays directly.** Open a Spectrum RZX file like a game to play
  it with picture and sound. Take over at any point, or carry on playing when
  the recording ends. Replays have their own category in the library's Show
  menu. Recordings that cannot be played, such as encrypted ones, say why.
- **Optional game identification.** Turn on Game details online in Updates to
  identify unrecognised games through ZXInfo. Only each file's MD5 fingerprint
  is sent. Matched games get names and artwork in the library. It is off by
  default.

### For programmers

- **Developer guide.** DEV-GUIDE.html brings together the documentation for
  the debugger, DeZog, the MCP server, tests without a display and the other
  development tools.
- **I/O watches.** Stop on reads or writes of ports, NextREGs and sound chip
  registers, optionally only for a given value. The debugger says whether the
  access came from the CPU, the Copper or the DMA.
- **Sound logging and export.** `--sound-log FILE` records sound register
  writes and the instructions that made them, with labels or source lines
  when symbols or a source map are available. `--sound-export PREFIX` exports
  each chip's register writes as PSG files and each sound source as a WAV.
- **Start paused or at a breakpoint.** `--stopped` pauses before the first
  instruction. `--break-at ADDRESS` sets a breakpoint before anything runs.
  Put a SYM or MAP file beside the program to load its labels.
- **Inspect failed tests.** A test scenario can keep the screen and the whole
  machine state at its first failure. Open that state with
  `GAME --state FILE` to inspect it, paused; F12 opens the debugger.
  `--control tcp:PORT` lets a test harness save and restore the machine while
  it runs.
- **Pi Zero timing model.** `--pi-speed real` runs a program standing in for
  the Raspberry Pi at the pace of the Pi Zero inside a real Next, as measured
  on one: the SPI link runs at 10 MHz at most, each byte costs 13 clock
  periods, each transfer costs 104 microseconds, and the computing time the
  program reports for each request is multiplied by 35, as a Pi Zero computes
  about that much slower than a recent laptop. Time the program sleeps is not
  multiplied. The program can also read the Next's own time over the link, to
  keep time by the emulated machine. See README.txt for details.

### Other fixes and compatibility

- Invalid start-up options now show an error dialog when OverSpec is
  launched from a file manager or launcher.
- Mac and Windows builds now go through the same tests as Linux. Across our
  test library, all three produce identical machine states and pictures on
  every frame of each game's first 20 seconds.
- Saved positions and rewind now restore the sound chips exactly. Since
  0.7.20261122, a rising envelope could come back in a different form that
  sounded the same.
- On macOS 26 and later, the application icon now uses the system's shape
  instead of appearing inside a grey box.
- The games that come with OverSpec are found whatever folder it was started
  from. On a Mac started from a terminal, OverSpec could take the home
  folder's Library for its games folder.
- Online play needs both players on this version.
- Next replays recorded with earlier versions may diverge where the hardware
  timing has changed.

## 0.7.20261122

The Spectrum Next runs much closer to the real machine and gains its Raspberry
Pi, WiFi and clock, and OverSpec has a debugger of its own. A user guide now
comes with OverSpec (USER-GUIDE.html).

Spectrum Next.

- **Timing as the real machine keeps it.** The Copper, the DMA, sprites, line
  interrupts and memory contention follow the Next's own timing, down to the
  point along a line where a program's change shows. Colour and register
  changes made part way along a line now appear where they should, and
  programs that time themselves against the screen run as they do on a Next.
- **Timex hi-res shows correctly.** Pictures in the Timex hi-res mode had their
  pixels in the wrong order. They now match the real machine, and the rarer
  screen modes show what a Next shows.
- **The Raspberry Pi.** With QEMU and your own copy of NextPi, OverSpec runs the
  real NextPi behind the Next, so programs that use the Pi work and its sound
  plays through the Next. Open More, Settings, NextZXOS, Pi and WiFi.
- **WiFi.** Next programs can reach the network through this computer:
  terminals, file fetchers, network games, and NextZXOS's own .http. It is off
  until you turn it on, in the same place.
- **The clock.** The Next knows the date and time.
- **More of the Next.** Its picture follows the timing and 60 Hz settings a
  program or NextZXOS asks for, its sound chips are YMs unless a program asks
  for AYs, and .snx snapshots open on the Next.
- **Every pixel.** In Picture & sound, Developer view, Picture: whole display
  shows the Next's whole picture: all of its border and both halves of every
  pixel in its high-resolution modes.
- **Faster.** The Next runs 7 to 23% faster.
- Saved places and resume points for Next games from earlier versions cannot
  be restored by this one: the Next's saves now hold more of the machine.
  Spectrum and Spec256 saves are not affected.

For programmers.

- **A debugger in OverSpec.** Press F12 in a Spectrum or Next game to see its
  code, registers, stack, memory and breakpoints beside the picture. Put the
  source map sjasmplus writes (--sld) beside your program and you step through
  your own source; breakpoints stay with the memory page they were set in, so
  two routines at one address in different pages are kept apart, and they can
  have conditions.
- **The Developer view** marks where the Copper wrote, where the DMA moved bytes,
  interrupts and sprites; it hides layers, mutes sound sources one at a time,
  and shows the palettes, sprite patterns, tiles and NextREGs.
- **The Next's serial ports** can be connected to programs on this computer, and
  a program of yours can stand in for the Raspberry Pi on its debug link.
- **Tests without a screen.** OverSpec can run a list of steps with no display
  and report each one, for build servers.

Under the surface.

- Damaged saves, disks and snapshots are refused rather than loaded wrongly.
- Online play needs both players on this version, as with every release.
- Replays recorded with earlier versions may not play back where this version's
  picture differs.

## 0.6.20261126 (beta)

Spectrum Next programs can keep their own files, and more Next loading
screens show.

Spectrum Next.

- **Loading screens of newer NEX files show.** Files in the V1.3 format
  could start with a black screen where their title picture should be: IK+
  was one. The wide Layer 2 pictures, tile screens, their palettes and a
  Copper effect carried in the file are now read as the Next's own loader
  reads them.
- **Programs can manage their own files.** A Next program started directly
  can now make and remove folders, and delete, rename and shorten files, as
  well as write them. All of it happens in your saves folder: the game's own
  files are never changed.
- A program that lists a folder and deletes each file as it goes is given
  every file.

For programmers.

- A break instruction in your program (FD 00, which sjasmplus's BREAK makes,
  or DD 01 or ED FF) stops it there while a debugger is attached.
- A debugger that disconnects and connects again straight away is served,
  not refused, and can end its session and start another on the same
  connection.
- dezogif_ng's protocol conformance suite and its session checks pass
  against OverSpec.

Classic Spectrums.

- An interrupt arriving straight after LD A,I or LD A,R now finds the parity
  flag clear, as on the real machines' processor.

Under the surface.

- The build treats compiler warnings as errors on Linux.
- Online play needs both players on this version, as with every release.

## 0.6.20261125 (beta)

DeZog itself now works with the debugger, and online play sends half as much.

For programmers.

- **DeZog can load and debug a program.** The last two builds answered
  DeZog's protocol but had only been tried with test programs written from
  its description. DeZog itself (3.7.4) could not load anything: it uses an
  older message for that, which OverSpec did not have. It now attaches, loads
  a `.nex` or a 48K or 128K `.sna`, and debugs it: stepping, source
  breakpoints, registers, memory, the call stack, pause, and on a Next the
  sprite and pattern views. Checked by running DeZog itself against a Next,
  a 48K and a 128K machine.
- Stepping out of a routine, which DeZog does one instruction at a time, is
  about ten times quicker.
- DeZog 3.7 does not use watchpoints over this kind of connection. OverSpec
  has them for other debuggers that speak the same protocol.

Online play.

- The controls are read once for every two frames, which halves what goes
  through the meeting point. A press can wait up to one frame longer before
  it counts; a key tapped and let go between two readings is still seen.
- Online play needs both players on this version, as with every release.

Under the surface.

- Loading a file no longer assumes memory was there to copy it into.

## 0.6.20261124 (beta)

Spectrum Next timing closer to the real machine.

- **Contended memory on the Next now costs what it does on the real core.**
  OverSpec had given Next programs the 128K's rules. The Next, in the timing
  NextZXOS runs in, slows only real memory accesses in the screen's banks, and
  by a different pattern. Programs running at 3.5 MHz from that memory ran a
  few percent slow; they now keep the real machine's time. Measured against
  the Next core running on an FPGA board: the same count to within one part
  in 250,000. Programs at 7 MHz and faster, which is most Next games, are not
  affected.
- Online play needs both players on this version, as with every release.

For programmers.

- The debugger answers DeZog's sprite views: sprites, patterns, the two
  sprite palettes and the clip window.
- Memory moved by DMA trips a watchpoint.

## 0.6.20261123 (beta)

For programmers.

- **The debugger works with Spectrum Next programs.** Started with
  `--debugger PORT`, OverSpec lets DeZog and tools like it attach to a Next
  program as they could to a classic one: breakpoints, stepping, registers,
  memory by address and by 8K page, the memory slots and Next registers.
- **Watchpoints**, on classic and Next programs: stop when a byte is read or
  written.
- A replay cannot be recorded while a debugger is attached, and a debugger
  cannot attach while one is being recorded.

Tested with test clients written from DeZog's published protocol, and
answering the same as JNext; not yet with DeZog itself. See the README that
comes with OverSpec.

## 0.6.20261122 (beta)

Games can save, and online play no longer needs matching settings.

- **Games started directly can save.** A Next game on Fast start, or a
  ZX-Uno style program on the classic machine, could read the files beside
  it but never write one, so a game that keeps high scores, options or a
  key layout in a file lost them every time. What a game writes is now kept
  in a folder of its own inside OverSpec's data folder and read back from
  there. The game's own folder is never changed. Found with Cosmic Carnival
  and BUD. Not used while playing online or in a replay, where both sides
  must read the same files.
- **Online: the host sets the game up.** The player who hosts chooses the
  machine a game runs on, and the player who joins gets the same one for
  that game. A joiner whose own choice was different, or whose Next games
  start through NextZXOS, no longer has to change anything first, and is
  told when the host's setup is in use. Their own choices are back when the
  online game ends, and were never saved over. Before this, two players with
  different choices were refused with "The two machines start differently".
  A patch's own menu is shared like the rest of the game: either player's
  keys work on it, and both see the same choices.

## 0.6.20261121 (beta)

A patch you have updated plays again.

- **A game whose file has changed can be played again.** With "Prepare Next /
  .nxc games on Play" switched on, a game whose file changed after OverSpec
  had prepared it (a patch you updated, for one) was refused with "prepare
  it again", and nothing in OverSpec could do that. Play now prepares it
  afresh. The card OverSpec made for the old file is kept, untouched, beside
  the new one, so nothing saved on it is lost. If that game is the one
  running, OverSpec asks you to leave it first.
- **A patch can name its colours line.** The .nxc format gained an optional
  name for the menu line that used to read "Enhanced colours", for a patch
  whose colour option is something else, such as painted backgrounds.
  OverSpec shows it. The first patch to use it is 3D Stock Car Championship.

## 0.6.20261120 (beta)

A big library opens at once.

- **A big library no longer rescans on every start.** OverSpec looked
  through the whole games folder each time it started, which is quick for a
  few hundred games and slow for tens of thousands. It now keeps the list
  the last scan made. When that scan took long enough to notice, the next
  start opens from the kept list at once, and More > Refresh library scans
  again when you have added or removed games. A small folder is still
  scanned on every start, so new games simply appear. Asked for by a user
  with 38,000 games.

## 0.6.20261119 (beta)

Online play gets a menu and Spectrum Next games.

- **Play online from the menu.** In a game, Menu > Play online. Host a game
  shows your code; Join a game takes the other player's code, typed or
  picked out with a controller. When the other player arrives the menus
  close and the game starts again for both.
- **Online: Spectrum Next games can be hosted.** 0.6.20261118 refused to
  host a Next game unless its Start mode had been set to Fast start by
  hand, even when it was already starting that way. It now refuses only a
  game that is really running through NextZXOS.
- **Online: keys wait while the game loads.** For the first five seconds of
  a shared game neither player's keys count, so a key pressed too soon no
  longer lands in the middle of the Spectrum typing LOAD "".

## 0.6.20261118 (beta)

Online play for two, faster tape loading, and two Windows fixes.

- **Two players online (first version, from the command line).** One player
  starts `overspec GAME --host` and gets a six-letter code; the other starts
  `overspec GAME --join CODE` with the same game file and the same OverSpec.
  Both machines begin the game afresh and then run the same frames on both
  players' keys and joysticks, so either player can press anything. Key
  presses travel through a small meeting point run by OverSpec's author on
  Cloudflare; the game itself is never sent. Rewind, loading a save and
  restart are off while a game is shared, and it stops with a message if the
  two machines ever differ. Windows and Linux copies have been checked to
  compute identical machines; nobody has yet played it between two homes,
and it has no menu entry yet.
- **More tapes load at once.** OverSpec loads a block instantly when a
  program reads it with the Spectrum's own loader. It used to do so only
  when the block was exactly the length asked for. It now reads whatever the
  loader would have read, stops where the loader would have stopped, and
  lets the tape play on from there, so a block with a stray byte after it, a
  block the program is skipping, and ordinary blocks stored in a tape file
  pulse by pulse all load at once. So does a block shorter than what the
  program asked for, which many games rely on and ignore the error (Sir
  Fred, Minder, Iron Lord). Across the TOSEC set this cuts the time spent in
  the Spectrum's loader at cassette speed by nearly three quarters, and some
  tapes that used to stop part way now load: Critical Mass, Fairlight,
  Kung-Fu Master, International Rugby, Turrican II and The NeverEnding
  Story among them.
- **Windows: update checks and reports now get through.** An installed
  Windows copy could not make a secure connection: its web library looked
  for a list of trusted certificates in a place that exists only on the
  machine that built it. So on Windows the daily check for a new version
  never found one, and a crash or problem report you chose to send was not
  delivered. OverSpec now trusts the certificates Windows trusts. Because
  of this, a Windows copy older than this one will not offer this update:
  install it by hand once. Every Windows build from 0.6.20261114 to
  0.6.20261117 is affected. Nobody reported it; it was found while testing
  online play between a Windows and a Linux machine.
- **Windows: disk timing no longer runs out after ten minutes.** On Windows
  the disk controllers counted time in a number that overflowed after about
  ten minutes of play. From then on a TR-DOS disk's index mark read as
  always present, and a disk read begun at the wrong instant could be cut
  short. Time is now counted the same way on every system. Found while
  checking that a Windows and a Linux machine stay identical for online
  play; nobody reported it.
- **Save picture.** In a game, Menu > Picture & sound > Save picture saves
  what the game is showing as a PNG, three times its size so the pixels stay
  sharp, in the pictures folder beside your saves and settings.

## 0.6.20261117 (beta)

Three tape fixes, found by running the whole TOSEC set again after each one.

- **Tapes: data arrives the right way up.** A Spectrum writes each bit as a
  low pulse and then a high one, and a few loaders read those levels instead
  of the edges between them. A tape file records only pulse lengths, so
  whether a block came out upright depended on how many pulses its lead-in
  tone had. Blocks that would have played upside down are now turned over.
  Basil the Great Mouse Detective loads on all six of its tapes, and Lone
  Wolf III side B now reaches its title.
- **Tapes: the silence between blocks behaves as it does on a real deck.**
  A pause on a tape is now the low level after its first millisecond, and a
  tape that stops part way through a pause lets the rest of it pass in real
  time instead of skipping it. Sam Stoat Safebreaker (Speedlock 1) looks at
  the tape in that silence before it starts reading, and now loads. Skipping
  the silence also moved the next tone against the program, which Speedlock 2
  is sensitive to: Head over Heels loaded only by luck, and no longer depends
  on it. A few tapes now wait out a pause that used to be skipped.
- **Known:** P.H.M. Pegasus (Electronic Arts tape) decrypts itself with
  whatever an unattached port returns at the moment loading ends, which
  depends on where the picture is being drawn. It loaded in 0.6.20261116 and
  may not in this build. The Dro Soft release loads. One cracked tape of
  Beach-Head II has a sync pulse right on its loader's limit and is in the
  same position. A resume point saved by
  an older build while a tape was in the last millisecond of a pause hears
  that pause once more.

## 0.6.20261116 (beta)

- **Record and share replays of Spectrum Next games.** While a Next game is
  running, Pause > Picture & sound > Record Next replay records what you play,
  for up to an hour. Rewind while recording and the replay continues from
  where you rewound to, so a mistake does not end the take. The replay then
  plays as that game's preview in the library. Export replay saves it as an
  `.rzx` file someone else can bring in with Import replay, provided they
  have the same game: the file holds your key presses and the machine's
  memory at the start, as a classic Spectrum RZX does, and not the game file.
  Every replay is checked frame by frame, picture and sound, before it is
  kept. Games started through NextZXOS can be recorded but not shared.
- **OverSpec tells you about new versions.** Once a day, while it is open, it
  asks its GitHub page whether there is a newer build. When there is, it asks
  what to do: update now, later, or skip that version. Update now downloads
  the package for your system, checks it against the size and SHA-256 listed
  for the release, and installs it: on Windows it starts the setup program, on
  Linux it updates a copy installed with `install.sh`, and on a Mac it opens
  the disk image. A copy that was only unzipped is sent to the download page
  instead. Nothing is downloaded or installed without a yes, and it never asks
  while a game is on screen. The check sends nothing but the request itself,
  which carries the OverSpec version; it can be turned off in Settings >
  Updates > New version alerts.
- **The update check now sees test builds.** Earlier builds looked for
  GitHub's "latest" release, which leaves out builds marked as pre-releases,
  as every OverSpec build so far is. Settings > Updates always answered that
  there was no public release.
- **Settings and saves on Windows** (reported in issue 2): OverSpec could
  not create or use its settings folder when it was started from the top of
  a drive, or installed on a different drive from that folder. Nothing could
  be saved, and choosing another folder answered "OverSpec cannot write to
  that folder". Fixed. A `--data-dir` folder written with backslashes is
  now created too.
- **Compatibility, from a run of 42,427 Spectrum files.** Every file in the
  2012 TOSEC Spectrum set was run and compared with another emulator. Three
  faults that came out of it are fixed:
  - Games that write to port $FF by accident no longer get a garbled
    picture (Hawk Storm, Full Throttle II, World Cup Challenge, Pulsator and
    about thirty more). Only a Timex has its screen mode on that port; a
    tape written for a Timex is started on a TC2048 instead.
  - A tape now waits in the silence between two blocks while nothing is
    reading it, as a person at the tape deck would. Combat School, Athena
    and Road Runner load where they used to stop at a black screen.
  - A +3 disk laid out as a CPC's is started from its boot sector (Tintin
    on the Moon).
- **Choosing a folder on Windows** (reported in issue 1): going up from the
  top of a drive now leads to Locations, which lists every drive with its
  name and any network folders in use. A network folder such as
  `\\server\share` can be browsed like any other.
- **Command line, for front ends such as LaunchBox:** `overspec GAME` has
  always started a game. `--fullscreen` starts full screen for that run, and
  `--quit-with-game` closes OverSpec when the game is left, so a front end
  gets control back.

## 0.6.20261115 (beta)

More of the Spectrum's extra display hardware, checked against a test set of
about 1,200 programs gathered for the purpose.

- **A new look, made for a controller:** the library is now a full-screen
  interface with artwork behind it, shelves of cards and a moving highlight.
  Everything can be done with a game controller and no keyboard or mouse:
  browsing, search (with an on-screen keyboard), choosing folders and files,
  NextZXOS setup, the pause menu, a Spectrum keyboard in the game, Spec256
  recolouring with undo, and the questions the player asks. The keyboard and
  mouse still work everywhere, and the hints at the bottom follow whichever
  you last used. It has been tested with simulated controllers; reports from
  real ones are welcome.
- **Cards:** each card shows the cassette front, and the one in focus turns
  to its loading screen.
- **Full screen is remembered** from one run to the next.
- **Previews you can hear:** the gameplay previews in the library now play
  their sound as well as their picture. The speaker button beside More turns
  it off and on, and your choice is remembered.
- **Games in the box:** OverSpec now comes with games, demos and patches for
  every kind of display it plays: Timex, multicolour, ULAplus, the ZX-Uno,
  Gigascreen, SPECTRA, Spec256 games in 256 colours, and NexClash `.nxc`
  patches (a patch needs your own copy of its game). Each has a picture.
  `games/CREDITS.txt` lists whose they are and what is recorded about passing
  each one on; if one is yours and you want it gone, open an issue. They
  are optional: the
  Windows setup program has a tick box for each kind, and on Linux
  `install.sh --no-games` leaves them out. Their saves are kept in your own
  data folder like any other game's.
- **ULAplus:** programs that change the palette while the picture is being
  drawn now look right. The HAM 8x1 picture viewer showed streaks; it is clean.
- **Multicolour and border effects:** the 16K to +3 machines now draw the
  picture as the beam crosses the screen, eight pixels at a time, where before
  a change part way across a line was applied to the whole line.
- **SPECTRA:** new. The SPECTRA interface's 64 colour modes on the 48K machine,
  with its finer attributes, enhanced border and second screen.
- **Timex machines:** new. The Timex TC2048 and the Timex Sinclair 2068 are
  now machines of their own, with the 2068's sound chip, joystick and sixty
  frames a second. Its cartridges (`.dck`) play, its tapes load at once like
  a Spectrum's, and both machines are in the machine list. A tape with TS2068,
  TC2068 or TC2048 in its file name starts on the right one; for any other
  Timex tape, choose the machine from that list.
- **Timex programs started on a Spectrum:** a tape that turns out to be
  written for a Timex, with nothing in its name to say so, now restarts on a
  Timex TC2048 by itself. Hi-Color Hero and River Raid II showed stripes; they
  now show their full colour.
- **Tapes that skip a block:** when a loader chooses not to load one of its
  blocks, the tape no longer plays that block at its real length. Some titles
  sat on a still screen for a minute before starting.
- **Pictures:** screen files can be opened and shown: standard `.scr`,
  Gigascreen `.img` and MultiArtist `.mg1` to `.mg8` (the two pictures are
  mixed), and multicolour `.mlt`, `.mc` and Timex hi-colour and hi-res `.scr`.
  The library can list all of these except plain loading screens, which
  would bury the games; those open from "Browse files and folders". Pictures
  stay out of the list until you tick them in the Show menu, and each says
  what kind of picture it is.
- **ZX-Uno programs that read files:** a Spectrum program that loads its data
  from an SD card through esxDOS now finds the files beside it. Return to
  Holy Tower plays.
- **A tidier library header:** the row of filter buttons is now one Show
  control and a More menu. Show is a list of tick boxes: 16K, 48K, 128K and
  Spectrum Next, with Spec256, ZX-Poly, ULAplus, Radastan, SPECTRA,
  Gigascreen and Timex under 48K and `.nxc` under Next. Tick a machine to tick everything under it, or open it and tick only
  what you want. Each row says how many games you have of that kind, or that
  you have none, and what you tick is remembered. A game is filed under its machine
  when its details, its snapshot or its file name says which one it is for;
  one that says nothing is listed under both 48K and 128K. More holds Open a
  file, Browse files and folders, Refresh library, Settings and About.
- **Games that say what they are:** once you have played a game that uses
  ULAplus, the ZX-Uno's Radastan mode, SPECTRA, Gigascreen or a Timex screen
  mode, the library names it for that and files it under that row of the
  Show menu. OverSpec learns this by watching the game run, so a game you
  have not played yet is still listed as a plain Spectrum game.
- **Fixed: choosing a machine.** Picking 128K, +2, +2A, +3 or Pentagon in the
  machine list did nothing. It now restarts the game on that machine.
- **128K titles:** a tape that says nothing about its machine but uses 128K
  memory now starts on a 128K machine, as do files named with `(128)` or
  `128 Kb`. Several titles that sat on a black screen now run.

## 0.6.20261114 (early test build)

This build answers a report from someone whose first run went badly. Each
point they raised is listed here.

From that report

- **"It indexed my whole hard drive."** A whole disk, a system folder or your
  entire home folder is no longer accepted as a games folder. You are asked to
  choose the folder your games are in.
- **"It claimed millions of games."** A scan now stops at 300,000 files and
  says the folder holds too much, and the library says when not everything is
  shown.
- **"It was slow."** Starting with a large library is far quicker: a library
  of 70,000 files that took about two minutes to open now takes about a second.
- **"It crashed."** We could not make this crash happen ourselves. The limits
  above remove the likeliest cause, and this build can now tell us when it
  fails (see Reports, below).
- **"The file requester ignores my system's display and accessibility
  settings."** Choosing a games folder and opening a game now use your
  system's own dialog: the Windows one, the macOS one, or zenity or kdialog on
  Linux. OverSpec's own file list is still there under Files. The rest of
  OverSpec's screens are still drawn by OverSpec and do not yet follow system
  accessibility settings.

Reports (new)

- If OverSpec crashes or stops responding, the next start asks whether to send
  a report. Nothing is sent unless you say yes. The report holds the OverSpec
  version, your type of system, the name of the last game started and where
  the program failed.
- **Report a problem**, in the in-game menu and in Settings, for a wrong
  picture, wrong sound, controls, or something slow or stuck. It shows what
  will be sent before you choose: the version, your type of system, the game's
  file name, your display settings, how many games are in your library, how
  long the last scan took and, from inside a game, the picture the game is
  showing. The library screen is never sent.
- Reports go to a server run by OverSpec's author. No account is needed and
  your internet address is not kept with them.

Also fixed

- Dropping a different folder on the window while a version picker was open
  could crash.
- **Windows:** choosing the top of a drive in the system dialog is refused as
  a whole disk, as it should be.
- **macOS:** separate Intel and Apple Silicon packages, with architecture checks
  for every bundled executable and library and dependencies built for macOS 13.
- **macOS:** the package declares the minimum macOS version required by its
  actual programs and libraries, instead of always claiming macOS 12.
- **macOS:** fonts, themes and preparation scripts are packaged as resources,
  so the app's signature survives a copy that does not preserve extended attributes.
- Quitting after a failed save now offers Cancel, Retry, or Quit without saving
  before closing the game. The previous save stays intact.
- Moving a games folder: a prepared Next launch whose path could not be saved
  is retried on the next library refresh, before moving the game's saves.
- A second resume point set aside no longer replaces the first.
- **Linux:** an update that fails part way through copying leaves the
  installed program as it was.

## 0.6.20261113 (early test build)

Fixed

- **Windows:** games in folders with accented or non-Latin names now open.
- **Linux:** updating no longer removes a saves folder kept inside the program
  folder, and the applications menu entry works when the install path has a
  space in it.
- A controller button held while opening the library no longer stays pressed
  when you go back to the game.
- Your place in a game saved by an older version is now kept beside the new
  one, not written over. You are told if your place could not be saved.
- Renaming or moving your games folder: saves now follow reliably, and Next
  games set up to start through NextZXOS keep working.
- Colours painted on one Spec256 game no longer show up in another.
- A game's start mode (NextZXOS or Fast) no longer changes when you launch a
  different game.
- An interrupted save to a Next game's SD card no longer loses the saves
  before it.
- Damaged tape files, damaged save files and badly behaved Next programs can
  no longer crash the player.

## 0.6.20261112 (early test build)

The first public test build, for Windows and Linux.
