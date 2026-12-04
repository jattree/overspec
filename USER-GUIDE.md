# OverSpec user guide

OverSpec plays ZX Spectrum games, from the 16K to the Spectrum Next, along with
Spec256, ZX-Poly and NexClash `.nxc` editions. Playing a game never changes its
file.

## Contents

- [Quick reference](#quick-reference)
- [Getting started](#getting-started)
- [The library](#the-library)
- [Playing a game](#playing-a-game)
- [Saved positions and rewind](#saved-positions-and-rewind)
- [Marking a moment](#marking-a-moment)
- [Replays](#replays)
- [Picture and sound](#picture-and-sound)
- [Versions of a game](#versions-of-a-game)
- [Playing online](#playing-online)
- [The Spectrum Next](#the-spectrum-next)
- [Troubleshooting](#troubleshooting)
- [For programmers](#for-programmers)
- [Options and the command line](#options-and-the-command-line)
- [Extra software](#extra-software)
- [Your files, updates and reports](#your-files-updates-and-reports)

## Quick reference

| Task | Where |
|---|---|
| Rewind, and step back frame by frame | F6, or Rewind 5 seconds in the game's menu |
| Fast forward | Hold the key below Escape |
| Save and restore a position | F5 and F9 |
| Mark a moment to look at later | Insert (⌘D on a Mac), see [Marking a moment](#marking-a-moment) |
| Continue where you left off | Player settings, Resume games |
| The Spectrum's keyboard on screen | F3 |
| Joystick and keys | F4, or Controls in the game's menu |
| Share a game with someone online | Play online in the game's menu |
| Cheats and game options | Game options in the game's menu |
| Pixels, upscaling, colour boost | Picture & sound in the game's menu |
| Boot NextZXOS from your own SD card image | More, Settings, NextZXOS |
| AlpineNext (the Next's Raspberry Pi) and WiFi | More, Settings, NextZXOS, Pi and WiFi |
| Copper, DMA and sprite marks, layers, sound sources | Picture & sound, Developer view (Next games) |
| Where a pixel's colour came from | Developer view, Pixel inspector |
| A character's poses as one picture | Developer view, Animation sheet |
| The Next's full 640 × 256 picture | Developer view, Picture: whole display |
| The debugger | F12 in a Spectrum or Next game |
| Options kept in a file | `overspec.ini`, see [Options and the command line](#options-and-the-command-line) |

## Getting started

1. Start OverSpec and choose the folder that contains your games. A whole drive
   and your home folder aren't accepted. You can also drop a folder or a single
   game onto the window.
2. Choose a game with the arrow keys or a controller, and press Enter (or A) to
   play it.
3. During a game, press Escape for its menu, or F1 to go back to the library.

OverSpec reads tapes (`.tap`, `.tzx`), snapshots (`.z80`, `.sna`, `.szx`), disks
(`.dsk`, `.trd`, `.scl`) and Next files (`.nex`, `.snx`), among others. For Beta
disk games, put `trdos.rom` in your games folder or give it with `--trdos`.

When it scans your games folder, OverSpec skips system folders (such as Windows,
Program Files and AppData) and stops after 300,000 files and folders. After the
first scan it opens from the list it made last time, so choose More, Refresh
library after adding or removing games.

If your copy came with a `games` folder, its games, demos and patches appear beside
yours, in one folder for each kind of display: Timex, multicolour, ULAplus, the
ZX-Uno, Gigascreen, SPECTRA, Spec256 and NexClash patches. See `games/CREDITS.txt`
for credits. An update can replace that folder, so keep your own games elsewhere.
To leave these games out, untick them in the Windows setup, or run
`install.sh --no-games` on Linux.

## The library

| Key | Controller | Action |
|---|---|---|
| Arrows | D-pad, left stick | Move |
| Enter | A | Play |
| Escape | B | Back |
| I | Y | The game's details |
| Space | X | Toggle favourite |
| Page Up, Page Down | Shoulder buttons | Jump by letter |
| / | | Search |
| F | Back or Select | Show |
| M | Start | More |

With the mouse, click a game's card to open its details, and double-click to play
it. In the list view, click a row to select it and press Enter to play.

Search has an on-screen keyboard for a controller; with a keyboard, type and press
Enter. **Show** chooses which kinds of game are listed. Favourites and Recent have
their own views. Pictures are hidden unless you tick them in Show.

**More** has:

| Item | Action |
|---|---|
| Open a file... | Play a game outside your games folder |
| Browse files and folders | OverSpec's own file browser |
| Refresh library | Scan your games folder again |
| Full screen | Switch between full screen and a window |
| Settings | Settings, the same as Player settings in a game |
| User guide | This guide, opened in your browser from the copy that came with OverSpec |
| About OverSpec | The version |
| Quit OverSpec | Quit |

On Linux, the system's file dialogs need zenity or kdialog. With a controller,
OverSpec uses its own file browser.

## Playing a game

| Key | Action |
|---|---|
| Escape or F2 | The game's menu (controller: Guide, or Start and Select together) |
| F1 | Back to the library; F1 again returns to the game |
| F3 | The Spectrum's keyboard on screen |
| F4 | Controls |
| F5 | Save a position |
| F6 | [Rewind](#saved-positions-and-rewind), and look back frame by frame |
| The key below Escape (held) | Fast forward |
| F7, F8 | The Next's [NMI and Drive buttons](#the-nmi-and-drive-buttons) (Next games started through NextZXOS) |
| F9 | Restore the saved position |
| F10 | Pause or resume |
| F11 | Full screen |
| F12 | The debugger (Spectrum and Next games) |
| Insert (⌘D on a Mac) | [Mark this moment](#marking-a-moment) (controller: Share, Capture or the touchpad) |

The arrow keys work the joystick, and Tab or right Alt fires. Shift is Caps Shift
and Ctrl is Symbol Shift. Controls chooses the joystick: Kempston, Cursor, Sinclair
1, Sinclair 2 or QAOP. A controller's buttons can be set for each game.

A Next program can read a pad with more buttons than a joystick. Its A, B and C
are the comma, full stop and slash keys, B being fire, and its Start is the
backslash. On a controller they are X, A, B and Start.

On the on-screen keyboard (F3) with a controller, A presses the selected key, X and
Y toggle Caps Shift and Symbol Shift, the shoulder buttons are Space and Enter, and
B closes it.

The game's menu has Resume game, Save position, Restore position, Rewind 5 seconds,
Restart game, Controls, Spectrum keyboard, Picture & sound, Game options, Player
settings, Play online, Full screen and Back to library.

## Saved positions and rewind

F5 saves a position and F9 restores it. Each game has one saved position, and
saving again replaces it. A Next game started through NextZXOS keeps a separate
saved position from the same game started with Fast start.

F6 rewinds: the game stops and shows how it was five seconds ago, with a bar
under the picture. From there you can look at any frame of the last 20 seconds
or so:

| Key | In the rewind bar |
|---|---|
| Left, Right | A frame back or on; hold to keep going |
| Shift with Left or Right | A second back or on |
| F6 | Five seconds further back |
| Home, End | As far back as it goes; the newest frame |
| Enter or F10 | Play from here: the game goes on from this frame, and what came after it is gone |
| Escape or Backspace | Back to live: the game as it was when you pressed F6, nothing lost |

With a controller, the pad steps a frame, the shoulder buttons a second, A plays
from here and B goes back to live. Rewind 5 seconds in the game's menu opens the
bar too.

Every frame is the one that was shown, made again from the keys and joystick
you gave it then, so a moment that went by too fast to see (what hit you, a
frame that flickered) can be looked at frame by frame. With the pixel inspector
on (Developer view), it describes the frame shown, and who wrote each byte as it
stood then. While you watch a replay, or while the debugger is open, F6 rewinds
five seconds and plays on, as before; the debugger does not open while you look
back. A mark's lead-up being played (below) waits too: back at live it goes on to
the marked frame, and playing from an earlier frame ends it.

Hold the key below Escape, left of 1, to fast forward: the game runs as fast as your computer allows, without
sound, until you let go. The game plays exactly as it would at normal speed, only sooner. Fast forward is off during
an online game.

With **Resume games** on (Player settings), a game you have played for more than
about five seconds continues where you left it the next time you start it. The
resume point is written when you start another game or quit OverSpec; F1 only
switches to the library, and the game stays where it is. The resume point is
separate from your F5 position.

**Restart game** starts again from the beginning and forgets the resume point. Your
F5 position is kept.

### What gets restored

Restoring a position, rewinding and resuming all put back the same things:

| | Restored? |
|---|---|
| The game itself: memory, processor and hardware | Yes |
| Changes NextZXOS made to its SD card | Yes |
| Files a Next game started with Fast start writes, such as high scores and settings | No: they stay as the game last wrote them |
| The Next's clock | Set to this computer's current time |
| AlpineNext and WiFi connections | No |

A Next game started with Fast start keeps its own files in `files/` in your data
folder; the game's original files are never changed.

## Marking a moment

Seen something odd while playing? Press Insert (⌘D on a Mac; on a controller, the
Share or Capture button, or a PlayStation pad's touchpad) and play on. The game does
not stop: OverSpec keeps the moment in a folder of its own in `marks/` in your data
folder, and says where in the corner.

| File | What it holds |
|---|---|
| `marked.png` | The frame on the screen |
| `strip.png` | The eleven frames before it, every fifth (about a second), and the marked frame last, read left to right, row by row |
| `mark.txt` | The game, its file and the file's SHA-256 checksum, a NexClash patch's menu choices and the trainers on, the machine, OverSpec's version, the frame and how long the game had run, and a Notes line for what you saw |
| `marked.sav` | The machine at that frame |
| `lead-up.sav` | The machine three or four seconds before, with the keys, joysticks and Next mouse of every frame after |

Drop `lead-up.sav` on OverSpec while the same game runs, and those seconds play again
exactly as they went, and stop on the marked frame; F10 plays on from there. Each
frame's picture is checked against the one kept. If something reached the machine
that a mark does not keep (the other player online, AlpineNext, WiFi, a UART), the
replay stops where it first differs and says so. Drop `marked.sav` to go straight to
the frame. With the game named on the command line, `--state` opens either, except
for a Next game started through NextZXOS: drop the file on it instead.

A mark can be made once the game has started, and not while the debugger has it
stopped part way through a frame. A patch whose menu is inside the game makes its
choices there, where OverSpec cannot see them: `mark.txt` then lists only the
trainers that are on.

## Replays

A replay is a recording of a game being played, which plays back exactly, with
picture and sound. Spectrum and Next replays both use the `.rzx` extension, but
they are recorded, kept and shared differently:

| Replay | Record it with | Watch it | Share it |
|---|---|---|---|
| Spectrum game | Picture & sound, Record replay | Open the `.rzx` like a game | Send the `.rzx` file; it plays in OverSpec and in other emulators that play RZX |
| Next game, Fast start | Picture & sound, Record Next replay | Browse to the game in the library: it plays as the game's preview | Export replay on the game's details page; the other person uses Import replay on the same game and needs the same `.nex` in their library |
| Next game, through NextZXOS | Picture & sound, Record Next replay | Browse to the game in the library | Can't be exported; it stays on this computer |

**Spectrum replays.** Record replay records from that moment as you play; **Stop
replay** ends it and saves it in `replays/` in your data folder. Rewinding,
restoring a position, a cheat, a reset or starting another game ends the recording
and keeps what was recorded. Beside each `.rzx`, OverSpec saves a `.z80` snapshot
of the moment recording began, for tools that take a snapshot and a replay as a
pair, such as NexClash. To share or watch a replay you only need the `.rzx`.

To watch one, drop the `.rzx` on the window, or tick **Replays** in the library's
Show menu to list the ones in your games folder. Your keys do nothing while it
plays. **Take over**, where Record replay was, gives you the controls at that
moment; so do restoring a position and rewinding, and when the replay ends the game
is yours. Restart plays it again from the start. Replays from the RZX Archive and
other emulators play too.

**Next replays.** Record Next replay records a `.nex` game as you play it, for up to
60 minutes, and **Stop Next replay** ends it. OverSpec then checks that the replay
plays back identically before keeping it. Each game keeps one Next replay; importing
one replaces it, and OverSpec asks first.

## Picture and sound

Picture & sound in the game's menu has:

| Item | Action |
|---|---|
| Colour boost | Stronger colours, in steps |
| Display | How often OverSpec redraws the screen: 50 times a second, or fewer (down to 12) for a slow computer. The game itself still runs at full speed |
| Sound | On or off |
| Pixels | Integer size: every original pixel is drawn the same whole number of screen pixels wide and high, so none look uneven. Fit screen: as large as the screen allows |
| Upscaling | Original pixels, Smooth, Scale2x or Scale4x |
| Surround | Fit at 4:3, fill the screen, or the game's artwork around it |
| Display test | A row of 30 marks along the bottom, one lit each second, to check the picture keeps time |
| Machine model | The Spectrum model a game's tape runs on. Changing it restarts the game |
| Next machine | Next games: how the game starts, where there is a choice (changing it restarts the game), the [picture rate](#the-picture-rate-and-timing), the [SD card speed](#the-sd-cards-speed), the [NMI and Drive buttons](#the-nmi-and-drive-buttons) and the [card's files](#the-cards-files) |
| Recolour game | Spec256 games: paint new colours onto the graphics |
| Record preview | Record a short clip of the game for its card in the library. Needs FFmpeg with libx264 |
| Record replay, or Record Next replay; Export replay, Import replay | See [Replays](#replays) |
| Save picture | Save the picture as a 960 × 720 PNG in `pictures/` in your data folder |
| Developer view | Next games: see [The Developer view](#the-developer-view) |

A tape runs on the model Machine model sets for it, or on the one its file name gives, as in `(128K)`, `(+2)`,
`(+3)` or `TS2068`; with neither, OverSpec picks the 48K or 128K from the tape itself. `--machine NAME` runs every
tape on one model whatever its name says. `machine=128k` in the `.ini` beside a game you start from the command line
does the same, so a copy keeps its model under any name; like `--machine`, it lasts until OverSpec is closed, for
every tape you open meanwhile. A snapshot, a +3 or TR-DOS disk and a cartridge always bring their own. A place you
left in a tape game on another model is not taken up then: the game starts afresh, and the place is kept as it was.
Online, the host's model is played.

Display only changes how often you see a new picture. The Next's
[picture rate](#the-picture-rate-and-timing) is different: it changes the emulated
machine's own frame rate, which the game sees.

**Player settings** has Appearance, Preferred version, Fullscreen on play, Resume
games, Picture surround, Upscaling and Start-up ident, and leads to Updates,
NextZXOS, Storage and Report a problem.

## Versions of a game

Some games come in more than one version: the original, a Spec256 edition in 256
colours, a ZX-Poly edition, a Spectrum Next version, or a NexClash `.nxc` patch for
the Next. They are listed as one game, and OverSpec asks which to play. **Preferred
version** in Player settings chooses the one it starts without asking, when that
version is present. Kinds that Show hides are left out of a game's versions.

A NexClash patch holds only the changes to a game, so it needs your own copy of the
release it was made for. OverSpec looks for that file beside the patch, then
anywhere in your games folder, under any name, and remembers where it found it.
With no copy there, Play says which file the patch needs and lets you choose it.
The patches that come with OverSpec work the same way: each plays once your copy
of its game is in your games folder.

To get a newer patch, open Updates, choose **Download patch + notes**, then
**Add to library**: OverSpec finds your matching original and puts the patch beside
it.

In a patched game, **Game options** has switches marked On and Off that change the
game as you play, and Setup items that need a restart, so save a position first. A
patch can include a sentence describing how it changes the way the game plays, or
saying that it doesn't; Game options shows it under the switches.

A patch for a game that fills the Next's memory, such as Hysteria 1.1, has no room
to carry its start-up menu inside the game. OverSpec runs the patch's menu by itself
first, and when you press Enter there it builds the game with what you chose, as the
patch's loader does on a real Next. Started through NextZXOS, the game goes on a
card made for that choice the first time you choose it. A game you return to where
you left it skips the menu and is built as you chose; **Restart game** shows the
menu again. In a run with no one to ask (`--headless`, a scenario, an agent) and in
an online game, such a patch is built with nothing chosen.

Some patches show a loading screen while the game is prepared. OverSpec shows it
for two seconds after you press Enter on the patch's menu, so you can check it
before using the patch on a real Next. It isn't shown in an online game, while a
replay is being recorded, or with the whole display on.

## Playing online

Online play lets two people play the same game on the same emulated machine, each
on their own computer. Both see the same picture, and either player can use the
keyboard or a joystick. It doesn't add a multiplayer mode to a game: for two
players, choose the game's own two-player mode.

Both players need the same game file and the same version of OverSpec, and both
start the game first. Starting the shared game restarts it on both computers and
clears both automatic resume points, so press F5 first if you want to keep your
place.

1. One player opens the game's menu, chooses **Play online**, then **Host a game**,
   and gives the other player the six-character code it shows.
2. The other player chooses **Play online**, then **Join a game**, and types the
   code.

For a Next game, the host must use Fast start (Picture & sound, Next machine,
Start: Fast start); the other player gets the host's setup.

Once joined, both players' controls work in the same game on both screens, after
the first few seconds. Each player's Controls choice applies on their own
computer, so for a game whose two-player mode uses two Sinclair joysticks, one
player chooses Sinclair 1 and the other Sinclair 2. If both choose Kempston, they
both move the same joystick. A player can also set their controller's buttons to
the keys the game gives player two.

Rewind, restoring a position and restarting are off while the game is shared.
**Stop hosting** stops waiting for the other player, and **Leave the online game**
ends it.

The connection goes through a relay on Cloudflare run by OverSpec's author. The
relay can see your IP address. It passes on the controls and the checks that keep
both games in step. It never receives the game file and doesn't record the game.

From the command line: `overspec GAME --host` and `overspec GAME --join CODE`.

## The Spectrum Next

### Starting Next games

Next games can start in two ways:

- **Fast start** (the default): a `.nex` file starts at once, with the registers
  and memory set as NextZXOS sets them for a program it starts. Most games work
  this way.
- **Through NextZXOS**: the Next's own operating system boots from your SD card
  image and starts the game, as on the machine. A program that relies on NextZXOS
  needs this. See [NextZXOS from your own card](#nextzxos-from-your-own-card).

Choose between them in Picture & sound, Next machine, Start. A `.snx` file is a 48K
or 128K snapshot that runs on the Next with the Next's own hardware enabled.

### NextZXOS from your own card

To boot NextZXOS you need two files, which OverSpec doesn't supply:

- **The Next's FPGA boot ROM.** Its official source is the ZX Next FPGA core: download
  [bootrom.vhd](https://gitlab.com/SpectrumNext/ZX_Spectrum_Next_FPGA/-/raw/master/cores/zxnext/src/rom/bootrom.vhd)
  and choose that file. OverSpec reads the ROM out of it. An 8,192-byte `.rom` file
  of the same ROM works too.
- **A raw SD card image:** a byte-for-byte copy of a whole SD card, usually an
  `.img` file of hundreds of megabytes or more. A folder of the card's files, or a
  ZIP of them, won't work. Make one from your own Next's card with a disk imaging
  tool (`dd` on Linux or a Mac, or an imaging program on Windows). The card image
  in System/Next's emulator package doesn't boot this way: it is made for emulators
  that skip the boot ROM, and the Next's own firmware can't read its file system.

Then:

1. Open More, Settings, NextZXOS.
2. Choose the boot ROM and the SD card image.
3. Choose **Boot NextZXOS**, which keeps them and starts it (**Done** keeps them
   without starting).
4. At the welcome screen press Space, then Enter to open the Browser.

F1 switches between NextZXOS and your library.

Once the boot ROM is chosen, opening an SD card image starts NextZXOS from it: drop
the image on the window, choose it in Open a file, or name it on the command line
(`overspec card.img`). OverSpec knows a card image by its partition table and FAT
file system, whatever the file is called. The card in the settings stays as it was,
and each card you open keeps its own changes and its own place.

Your card image is never written to. Changes NextZXOS and its programs make to the
card are kept in `sd/` in your data folder, and saved positions and rewind include
them (see [What gets restored](#what-gets-restored)).

**Prepare games on Play** starts `.nex` and `.nxc` games from the library through
NextZXOS, as on the machine. It needs the NextZXOS 26.11a card image with its
matching boot ROM, and Python 3 and mtools on this computer. It works on Linux and
on a Mac.

The first time, OverSpec makes a card for the game and then runs NextZXOS at full
speed to the moment the game itself begins ("Starting through NextZXOS"), so you
arrive at the game's first screen, as on the machine. That start is kept: the next
time you play the game it begins there at once. With WiFi on, or with something
plugged into one of the Next's serial ports, NextZXOS is started in full each time.

### The NMI and Drive buttons

A real Next has two buttons on its case, NMI and Drive. In a Next game started
through NextZXOS, F7 presses NMI: NextZXOS opens its NMI menu, and a program that
has put its own code in the Multiface memory, such as a debugger's stub, takes
control. F8
presses Drive, for software that responds to DivMMC's button. (On a Next's own
keyboard they are F9 and F10, which here restore a position and pause.)

Both are also in the game's menu: Picture & sound, Next machine. A game started with
Fast start has nothing behind either button. They can't be pressed in an online
game or while a replay is being recorded.

### The picture rate and timing

The Next can run its display at 50 Hz or 60 Hz, and with the 48K's, the 128K and
+3's or the Pentagon's timing. A Next program, or NextZXOS from its settings, can
choose these, and OverSpec follows.

The picture rate is the emulated machine's own frame rate, so changing it changes
what the program sees: a game that times itself by frames runs nearly a fifth
faster at 60 Hz than at 50 Hz, music included. The Pentagon's timing is always 50 Hz.

The Next's processor runs at 3.5 MHz, an eighth of its 28 MHz clock, where a 128K's
runs at 3.5469 MHz. So on the 128K and +3's timing the Next shows 49.4 frames a
second at 50 Hz and 58.2 at 60 Hz (50.1 and 59.2 on the 48K's timing). Its sound
chips run at 1.75 MHz, so the same music plays about 23 cents lower than on a 128K.
That is the Next's own timing, not OverSpec falling behind.

You can change the rate yourself, as the 50/60 Hz key of a real Next does: in the
game's menu, Picture & sound, Next machine, Picture rate. Your choice lasts until
the game restarts or sets a rate of its own. It can't be changed in an online game
or while a replay is being recorded.

### The clock

The Next's clock uses this computer's local time, set when a Next program starts or
a saved position is restored. A program can't set it. There is no clock in an
online game.

### Putting files on NextZXOS's card

While NextZXOS is running you can put files from this computer on its SD card:

1. Drop a file or a folder on OverSpec's window and choose **Copy to the card**.
2. In the NextZXOS Browser press **M** (reMount), then **Y**. The files are then in `HOME` on the card. Typing
   `REMOUNT` in NextBASIC, or starting NextZXOS again, does the same.

To choose the card folder, or to copy files the other way, use [the card's files](#the-cards-files).

OverSpec copies at that moment and not before, because NextZXOS remembers parts of the card while it runs and
would overwrite a change made behind its back. Until then nothing on the card changes, and a file you rebuild in
the meantime is copied as it is at the reMount. A file already on the card with the same name is replaced. Your
card image itself is never altered: like everything NextZXOS writes, the files go in OverSpec's private copy of the
changes, which holds about 30 MB.

### The card's files

**Card files**, on the Next machine page (the game's menu, Picture & sound, Next machine), shows the folders and
files of the card NextZXOS is running from. It opens on `HOME`.

| To | Do this |
|---|---|
| Open a folder | Choose it. **Up**, or Backspace, goes back |
| Copy a file to this computer | Choose it. It goes in `from-card` in your data folder; press **O** to open that folder |
| Put a file or a folder on the card | Drop it on the page, or choose **Add a file** or **Add a folder**. It goes in the card folder being shown |
| Make a folder on the card | Choose **New folder**, type its name and press Enter |

What you put on the card, and a new folder, wait as dropped files do: the page says how many are waiting, and they
go on at the next reMount (**M**, then **Y**, in the NextZXOS Browser). The page then shows them. A new folder goes
inside a folder the card already has, not at the card's top level.

The page shows the card as it stands on this computer. A file NextZXOS has only just written may not be there
until NextZXOS has finished with it.

### The SD card's speed

By default, OverSpec adds no delay to the Next's SD card. To try a program at a
real card's speed, start OverSpec with `--sd-speed slow`, `normal` or `fast` (the
speeds of slow, typical and fast real cards), or `--sd-speed READ,WRITE` in bytes
a second, each from 1,000 to 100,000,000. `unlimited` is the default. The setting
applies to NextZXOS booted from its card; a `.nex` started with Fast start always
reads its files at full speed.

The same setting is in the game's menu: Picture & sound, Next machine, SD card,
which cycles between unlimited, slow, normal and fast. It lasts until you quit
OverSpec, and can't be changed in an online game or while a replay is being
recorded.

### The board and its memory

OverSpec emulates a Next with 2 MB of memory by default. Start it with
`--next-board 5` for the Kickstarter 3 board, which has 4 MB. A saved position
keeps the board it was saved on. Replays can't be recorded on the 4 MB board, and
online games always use 2 MB.

### WiFi

The Next's WiFi module can use this computer's network. Open More, Settings,
NextZXOS, Pi and WiFi, and set **WiFi module** to On, or start OverSpec with
`--esp-wifi`. It is off until you turn it on.

With it on, a Next program can reach other computers on your network and on the
internet, but not this computer itself unless OverSpec is started with
`--esp-wifi-local`. It can open up to five TCP, UDP or SSL connections, look up
names, ping and get the time, and it can open a listening TCP port on this
computer for others to connect to. SSL encrypts the connection, but OverSpec
doesn't verify the server's certificate, which is also the real module's default.
The connections it makes, and those it refuses, are printed in the terminal
OverSpec was started from.

The module is joined to a network called OverSpec and starts at 115,200 baud. It is
silent in an online game. With WiFi on, NextZXOS boots in full each time.

### The Raspberry Pi

Spectrum Next machines with a Raspberry Pi Zero run AlpineNext on it, which Next
programs use for music, file transfers and other work. OverSpec can run the real
AlpineNext behind its Next, using QEMU.

You need QEMU installed (`qemu-system-arm` and `qemu-img`), and AlpineNext's card
image, which OverSpec doesn't supply:

1. Download AlpineNext (about 780 MB) from the official
   [System/Next download page](https://www.specnext.com/latestdistro/).
2. Decompress the `.xz` file (7-Zip on Windows, `xz -d` on Linux or a Mac), and put
   the `.img` file it gives in a folder of its own.

OverSpec reads AlpineNext's kernel and device tree from the card image itself. An
older NextPi card image works the same way.

Open More, Settings, NextZXOS, Pi and WiFi, set **Behind the Next** to AlpineNext,
run by QEMU, and choose the folder in **AlpineNext folder**. AlpineNext starts with
the first Next program you play, takes about a minute from cold, and stops when you
quit OverSpec. **Start the Pi now** and **Stop the Pi** are on the same page, which
shows when it is ready. The card image is never changed. The Next hears the Pi's
sound when the Next program turns it on.

AlpineNext's SPI link to the Next works too, once a Next program turns it on (NextREG
$A0 bit 1). AlpineNext's `nextspi` tool reads and writes the Next's memory, NextREGs
and CPU registers as on a real Next. Large transfers run at about the real Next's
speed, about 170 KB a second at its usual 2 MHz clock; small ones are slower, about
400 a second.

**Pi speed** sets how fast the Pi is. **Fast**, the default, is for playing: the Pi
runs as fast as your computer can run it, so games that use it run as well as on a
real Next or better. **Real Next** is for making and testing programs that use the
Pi: the Next sees a Pi as fast as a real one, even when that means the game runs
slower than real time on your computer. Changing it restarts the Pi.

AlpineNext's WiFi services and its web debugger aren't available under QEMU, because
the emulated Pi's only network connection is its link to OverSpec.

### The Developer view

Open Picture & sound, then Developer view, to look inside the Next's picture and
sound. Nothing in it changes the game or what is saved.

- Marks over the picture, which also appear in saved pictures: where the Copper
  wrote a register (green), where the DMA moved a byte (red), where an interrupt
  was raised (magenta), and a box around each visible sprite (yellow).
- Layers hidden: the ULA, Layer 2, the tilemap or sprites.
- Sound muted: the beeper, the DACs, or each sound chip.
- Pages shown in place of the picture: the palettes, the sprite patterns, the tile
  shapes, every NextREG, and the sound: each chip's registers, a bar for each
  channel as long as its volume (green for a tone, red for noise, yellow for both,
  an outline when the envelope controls it), the four DACs and the beeper.
- **Picture: whole display** in place of **Picture: 320 by 240**: the Next's full
  640 × 256 output, with its whole border and both halves of each pixel in Timex
  hi-res, Layer 2's 640-wide mode and 80-column tilemaps. It is shown at 5:4.
- **Pixel inspector**: point at the picture, and the pixel under the pointer is
  outlined, with a card saying where its colour came from: the layer shown and
  the layer order, then for each layer its colour and palette entry, the sprite
  and the pixel in its pattern, the tile and its attribute, and the byte of
  Layer 2 or of the screen it was drawn from. It describes the frame as it was
  drawn, so it is exact for split screens and Copper effects, and it works
  while the game is paused. The game runs a little slower while it is on.
  While it is on, OverSpec also keeps who last wrote every byte of memory,
  sprite pattern, palette entry and sprite attribute, and the card says it
  for the layer shown: the frame, whether the CPU, the Copper or the DMA
  wrote it, and the instruction that did and its page. For a copy (LDIR and
  the other block moves, OTIR, or the DMA) it gives the place the byte was
  copied from, then the write that first brought it in: the game's file and
  the byte in it, even when NextZXOS read the file from the SD card, or the
  routine that made the byte. Turn the inspector on before you start the
  game, or start OverSpec with `--inspect`: a game then starts from its
  beginning, not where you left it nor from a kept NextZXOS start, so its
  loading is seen.
- **Save graphics as PNG**: the sprite patterns (as 8-bit and as 4-bit
  patterns), the tile shapes and the Layer 2 picture, each saved as a PNG in
  the pictures folder. Each pixel is a palette entry and the palette is the
  game's own, with its transparent colour, so a paint program opens them as
  the game's own graphics.
- **Animation sheet**: every pose a character takes, once, as a picture. With
  the pixel inspector on, click one of the character's sprites in the picture:
  it and the sprites it is built from (its anchor and the sprites relative to
  it) are outlined, and clicking another adds that one's too, so a character
  made of separate sprites can be chosen whole; clicking a chosen one again
  leaves it out. Choose **Animation sheet: record** and play. Each frame, the
  chosen sprites are taken as they were drawn, in the colours shown, and each
  pose that differs from those before is kept, with the frame it was first
  seen: a flash or a palette change is a pose of its own even when the
  sprite's pattern is the same. The poses are lined up by where the first
  chosen sprite was drawn, so a walk cycle stands on one line wherever the
  character walked, and a sprite that moves away from the others makes a
  pose of its own. Choose the row again to save the sheet in the pictures
  folder, the poses in rows of eight, each with its first frame under it.
  A click on a sprite while the inspector is on chooses it and is not given
  to the game's mouse; a click elsewhere is.

## Troubleshooting

| Problem | What to do |
|---|---|
| New games don't appear | More, Refresh library |
| A game continues where you left it, and you wanted a fresh start | Restart game in the game's menu |
| The controls don't work | Check the joystick choice in Controls (F4), and the game's own control menu: many games ask which joystick or keys to use |
| A NexClash patch says it needs your copy of the game | It needs the exact release it was made for: Play names the file and its length. Put it anywhere in your games folder and choose More, Refresh library, or choose the file when asked. Another release of the same game won't do |
| Online play refuses the game | Both players need the same game file and the same version of OverSpec, and a Next game must use Fast start |
| A Next program stops or misbehaves with Fast start | It may need NextZXOS: set up [your own card](#nextzxos-from-your-own-card) and choose Start: NextZXOS in Picture & sound, Next machine |
| The games folder you chose is refused | Choose the folder your games are in, not a whole drive or your home folder |
| A Beta disk game doesn't start | Put `trdos.rom` in your games folder, or give it with `--trdos` |

## For programmers

In a Next game, right-click a pixel with the inspector on to set a breakpoint on the code that wrote it. Under **Other layers at this pixel**, you can choose the original ULA bitmap or attribute writer behind an enhanced sprite. In F12, G shows RAM as pixels, H opens the profiler, and U steps back one instruction within the frame.

OverSpec is a development platform as well as a player. Press F12 in a Spectrum or
Next game for the debugger, which shows your program's source when sjasmplus's
source map is beside it. DeZog in Visual Studio Code can connect with DeZog's own
protocol (`--debugger PORT`) or with ZRCP (`--zrcp PORT`), a build script can have a
running OverSpec load what it has just built, an AI agent can drive it as an MCP
server (`--mcp`), and tests can run without a display. The
[developer guide](DEV-GUIDE.md) covers all of it.

## Options and the command line

`overspec GAME` starts a game. Most options can also be kept in a file, without the
dashes, one to a line:

```
[options]
sd-speed=slow
show=copper,sprites
window-size=1280 720
```

`overspec.ini` beside OverSpec is read for every game. For a game named on the
command line, `overspec.ini` in its folder and the game's own `.ini` beside it
(`beast.ini` for `beast.nex`) are read too. An option with no value is turned on by
itself or with `=1`, and off with `=0`. Later files override earlier ones, and the
command line overrides them all. OverSpec prints the name of each file it reads and
any line it ignores.

`--mcp`, `--scenario` and `--headless` work only on the command line. Files beside
a game may have come with it, so they can't set anything that writes files, opens
the network or a port, runs a script, or lets a program quit OverSpec.

An invalid option, on the command line or in one of these files, stops OverSpec
from starting, and it says which option and where. Started from a terminal, it
prints the error there; started from a launcher or a front end, it shows it in a
dialog. Runs with no one watching (`--headless`, `--scenario`, `--mcp`,
`--ui-script`, `--ui-capture`) never show a dialog.

| Option | Effect |
|---|---|
| `--fullscreen` | Start full screen |
| `--quit-with-game` | Quit OverSpec when the game is left, for front ends |
| `--machine NAME` | Run tapes on this model, whatever their names say: `16k`, `48k`, `128k`, `P2` (+2), `P2A40` (+2A), `P340` (+3), `Pentagon`, `TC2048` or `TS2068`, as ZEsarUX names them |
| `--library FOLDER` | The games folder |
| `--data-dir FOLDER` | Keep saves and settings in this folder, for this run |
| `--trdos ROM` | The TR-DOS ROM for Beta disk games |
| `--scale N` | Window size, 1 to 6 |
| `--window-size W H` | Window size in pixels, from 800 × 562 to 7680 × 4320 |
| `--theme FILE` | A `.theme` file for OverSpec's look |
| `--no-ident` | Skip the start-up ident |
| `--ident` | Show the ident where it would be skipped, if Start-up ident is on |
| `--host`, `--join CODE` | Play online |
| `--esp-wifi` | Turn on the Next's WiFi |
| `--esp-wifi-local` | Turn on the Next's WiFi, and let it reach this computer |
| `--sd-speed SPEED` | The Next's SD card speed: `slow`, `normal`, `fast`, `unlimited` or `READ,WRITE` |
| `--next-core VERSION` | The Next core to emulate: `3.03.03` (the default, as supplied with System/Next 26.11) or `3.02.05` (the previous core) |
| `--next-board ISSUE` | The Next's board: `2` (the default, with 2 MB of memory) or `5` (the Kickstarter 3 board, with 4 MB) |
| `--clock SECONDS` | Start the Next's clock at this many seconds of local time since 1970, for runs that must be repeatable; `0` for no clock |
| `--show copper,dma,sprites,interrupts` | Developer view marks |
| `--hide ula,layer2,tilemap,sprites` | Developer view: layers hidden |
| `--mute beeper,dacs,ay1,ay2,ay3` | Developer view: sound muted (`ay1a` and so on for one channel) |
| `--page N` | Developer view page: 1 palettes, 2 sprite patterns, 3 tile shapes, 4 NextREGs, 5 the sound |
| `--native` | The whole display |
| `--inspect` | Developer view: the pixel inspector on |
| `--debugger`, `--zrcp`, `--mcp`, `--stopped`, `--break-at`, `--headless`, `--scenario` and more | For programmers: see the developer guide's [Options for programmers](DEV-GUIDE.md#options-for-programmers) |
| `--help` | A short summary |

## Extra software

OverSpec runs on its own. A few features need other software on your computer:

| Feature | Needs | Systems |
|---|---|---|
| The system's file dialogs | zenity or kdialog | Linux (Windows and macOS have their own) |
| Record preview | FFmpeg with libx264 | All |
| Prepare games on Play (NextZXOS) | Python 3 and mtools | Linux and Mac |
| AlpineNext behind the Next | QEMU (`qemu-system-arm` and `qemu-img`) | Wherever QEMU is installed |

## Your files, updates and reports

Your saves, settings and pictures are kept in your data folder:

- Linux and macOS: `~/.local/share/overspec`
- Windows: `%APPDATA%\OverSpec`

On any system, `$XDG_DATA_HOME/overspec` is used instead when `XDG_DATA_HOME` is set.

Saved positions are in `saves/`, files a Next game writes in `files/`, NextZXOS's
card changes in `sd/`, files copied off NextZXOS's card in `from-card/`, saved
pictures in `pictures/` and recorded replays in `replays/`.

To use another folder, open Player settings, Storage, browse to it and choose
**Use for saves and settings**. OverSpec uses it from the next start and doesn't
move what is already there: quit OverSpec, copy the old folder's contents across,
then start it again. **Use for games** on the same page changes your games folder.

At most once a day, while it is open, OverSpec checks whether there is a newer
version. If there is, it offers **Update now** or **Open download page**, depending
on how it was installed, with **Later** and **Skip this version**. In Settings,
Updates, **New version alerts** turns the offer off and **Daily checks** stops the
checks.

**Game details online**, on the same Updates page, is off unless you turn it on.
Then, for games in your library that OverSpec can't identify, it sends each file's
MD5 fingerprint to ZXInfo, a public service built on the ZXDB database, a few dozen
an hour. The fingerprint is all that is sent about a game, never the file, its name
or its location (the request identifies OverSpec and its version, as any program's
does). What ZXDB knows about a game (its title, year, publisher and genre) is kept
as that game's details in `catalogue/` in your data folder, and details you entered
yourself are never replaced.

**Report a problem** in Player settings lists what a report contains; choosing the
kind of problem sends it. A report from inside a game includes the game's file name
and a picture of the screen. After a crash or freeze, OverSpec asks at the next
start whether to send a report about it.
