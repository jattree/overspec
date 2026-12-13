<p align="center">
  <img src="assets/readme/hero.svg" width="100%" alt="OverSpec, your Spectrum universe: classic Spectrum games, colour editions and Spectrum Next games, picked from one library and played from the sofa. For Windows, Linux and Mac.">
</p>

<p align="center"><a href="https://ko-fi.com/jonoverdoesit"><img src="https://img.shields.io/badge/Support%20JonOverDoesIt-Ko--fi-FF5E5B?logo=kofi&logoColor=white" alt="Support JonOverDoesIt on Ko-fi"></a></p>

<p align="center">
  <a href="https://github.com/jattree/overspec/releases/latest"><b>Download</b></a>
  &nbsp;·&nbsp; <a href="USER-GUIDE.md">User guide</a>
  &nbsp;·&nbsp; <a href="DEV-GUIDE.md">Developer guide</a>
  &nbsp;·&nbsp; <a href="CHANGELOG.md">What changed</a>
  &nbsp;·&nbsp; <a href="COMPATIBILITY.md">What has been tested</a>
  &nbsp;·&nbsp; <a href="https://github.com/jattree/overspec/issues">Tell us something</a>
</p>

![The OverSpec library, with Alien 8 chosen and its gameplay playing behind the shelf](screenshots/library.png)

| | |
|---|---|
| ![A game's details page: its loading screen and more from the same publisher](screenshots/details.png) | ![Atic Atac in its enhanced colour edition](screenshots/game.png) |

OverSpec is a ZX Spectrum emulator built around picking a game and playing it. Your games appear with their cassette
covers, loading screens and details, classic and enhanced colour editions of the same game sit together, and the
whole thing works from a game controller as well as the keyboard and mouse. It plays everything from the 16K
Spectrum to the Spectrum Next.

## Download

Get it from the [Releases page](https://github.com/jattree/overspec/releases/latest).

| System | File | How to install |
|---|---|---|
| Windows 10 or 11 (64-bit) | `overspec-…-windows-x64-setup.exe` | Run it. It installs for your user only, with a Start menu entry and an uninstaller. |
| Windows, no installer | `overspec-…-windows-x64.zip` | Unzip anywhere and run `bin\overspec.exe`. |
| Linux (x86_64) | `overspec-…-linux-x86_64-portable.tar.gz` | Unpack and run `OverSpec/install.sh`, or run `OverSpec/bin/overspec` directly. Needs glibc 2.35 or newer (Ubuntu 22.04, Debian 12, Fedora 36 and later). |
| Mac, Apple Silicon (macOS 13 or later) | `overspec-…-macos-arm64.dmg` | Open it and drag OverSpec to Applications. |
| Mac, Intel (macOS 13 or later) | `overspec-…-macos-x86_64.dmg` | Open it and drag OverSpec to Applications. |

**The newest version is 0.8.20261207.** Next games take less of the computer's time (Warhawk under a third of what it
took), and there is a tool for people patching Next games, described in the [changelog](CHANGELOG.md). Saved positions
from 0.8.20261206 carry over. In 0.8.20261205, F6 began rewinding frame by frame: the game stops, and any frame of the
last 20 seconds or so can be looked at, then played on from or left for live again with nothing lost; and Insert marks
a moment without stopping the game, keeping its picture, the machine and the seconds before it to play again. In
0.8.20261203, every tape could be put on one Spectrum model for a whole run, from the command line or from the `.ini`
beside a game. In 0.8.20261201, AlpineNext came to the emulated Raspberry Pi, over its SPI link to the Next; a game
started through NextZXOS became ready much sooner; an SD card image opens like a game; and 149 NexClash patches come
with OverSpec, each finding your own copy of its game anywhere in your games folder. The [changelog](CHANGELOG.md) has
every version.

- **Windows:** the setup program and the programs it installs are code signed. SmartScreen can still show a notice
  for a download few people have run yet: choose "More info", then "Run anyway".
- **Mac:** the app is signed and notarised by Apple, so it opens like any other.
- **Already have it?** From 0.6.20261118 on Windows, and 0.6.20261116 on Linux and Mac, OverSpec offers new versions
  by itself. On Windows, 0.6.20261117 and older could not make a secure connection once installed, so they never
  found an update and reports you chose to send were not delivered: please install the newest version by hand.

### Mac users: we need your feedback most

The Mac build now passes the same checks as the Linux one, and every game that comes with OverSpec gives the same
machine and picture on every frame on a Mac as on Linux and Windows. Games have been played on it with a controller,
and their sound is right. That is on one Apple Silicon Mac; the Intel build has only been run under Rosetta, never on
a real Intel Mac, and online play against another computer has not been tried on a Mac by us. If you try it, please
tell us how it went, even if everything worked: which Mac, which macOS, whether games play, whether you hear sound,
and which controller you used.
An [issue](https://github.com/jattree/overspec/issues) is the best place.

## What it does

**A library, not a file list.** Original cassette covers, loading screens, game information and related games, with
animated gameplay backdrops and the ability to record your own previews. Classic and enhanced editions of a game are
one entry: choose your version when you press Play.

**Made for the sofa.** A full-screen interface that works entirely from a game controller, with the keyboard and mouse
as alternatives. Tell us how your controller behaves: so far it has been tried with few.

**Play your way.** Controller setup, in-game cheats and options, saved positions, rewind, and carrying on where you
left off. Cassette-art surrounds, three skins, original pixels, Smooth, Scale2x and Scale4x. Two people can play one
game together online.

**Every machine.** The 16K to +3 Spectrums, the Pentagon, the Timex TC2048 and TS2068, and the Spectrum Next as real
Nexts run today, with its blitter, its Raspberry Pi (the real NextPi, run by QEMU from your own copy), its WiFi and its
clock. The display hardware too:
ULAplus, Timex screen modes, Radastan, Gigascreen, multicolour and SPECTRA.

**Every edition.** Spec256, EmuZWin, ZX-Poly and NexClash `.nxc` editions alongside the originals and native Spectrum
Next games, with an updater for `.nxc` patches and their notes.

**Replays.** Record a game as an RZX replay that other Spectrum emulators play, and open anyone's replay like a game:
it plays through, and you can take over from any moment.

**Power underneath.** For people writing Spectrum and Next programs, OverSpec is a development platform too, starting
with a debugger behind F12 that shows your source. The [developer guide](DEV-GUIDE.md) has the rest.

The [user guide](USER-GUIDE.md) covers all of it and where to find each part. It also comes with OverSpec as
`USER-GUIDE.html`.

## Getting started

1. Start OverSpec. The games that came with it are already listed. To add your own, open More, then Settings, and
   choose your games folder, or drop a folder or a game onto the window. Choose the folder the games are in, not a
   whole drive.
2. Browse with the arrow keys, the D-pad or the left stick. Enter or A plays; I or Y shows details; Space or X marks
   a favourite; Start or M opens More. Search has an on-screen keyboard.
3. In a game, Escape or F2 (or the controller's Guide button, or Start and Select together) opens the menu. F1
   returns to the library. F11 toggles full screen.
4. The speaker button at the top turns the sound of gameplay previews off and on.

Your saves and settings are kept in your own data folder, never in the program's folder. Settings > Storage shows
where, and lets you change it.

## Games in the box

OverSpec comes with something to play for every kind of display it supports, each in its own folder with a picture:
Timex, multicolour, ULAplus, ZX-Uno and Radastan, Gigascreen, SPECTRA, Spec256 games in 256 colours, and 149 NexClash
`.nxc` patches. A patch is not a game: it needs your own copy of the game it changes, which OverSpec finds anywhere in
your games folder, under any name.

They are optional. The Windows setup program has a tick box for each folder, and on Linux `install.sh --no-games`
leaves them out. `games/CREDITS.txt` in the package lists every title, whose it is and what is recorded about passing
it on. **If one of them is yours and you would rather it was not here,
[open an issue](https://github.com/jattree/overspec/issues) and it will be removed.**

For everything else, you supply the games. The `.nxc` updater downloads patches, not copies of the games.

<details>
<summary><b>Where to find more for each format</b></summary>

| Format | Where to look |
|---|---|
| 16K, 48K and 128K Spectrum games | [Spectrum Computing](https://spectrumcomputing.co.uk/) and [World of Spectrum](https://worldofspectrum.org/) |
| Spectrum Next | [specnext.com](https://www.specnext.com/) and the Spectrum Next games on [itch.io](https://itch.io/) |
| NexClash `.nxc` patches | [jattree/nxc](https://github.com/jattree/nxc), or the updater inside OverSpec |
| Spec256 (256 colours) | the [Spec256 page at Spectrum Computing](https://spectrumcomputing.co.uk/tool/13/Spec256) |
| ZX-Poly | [raydac/zxpoly](https://github.com/raydac/zxpoly) |
| ULAplus | [Spectrum Computing](https://spectrumcomputing.co.uk/) and [ZX-Art](https://zxart.ee/), searching for ULAplus |
| Timex TC2048 and TS2068 | [timexsinclair.com](https://timexsinclair.com/) and [Spectrum Computing](https://spectrumcomputing.co.uk/) |
| Multicolour (BIFROST, NIRVANA) | [Spectrum Computing](https://spectrumcomputing.co.uk/) |
| Gigascreen and other demos | [Demozoo](https://demozoo.org/) and [ZX-Art](https://zxart.ee/) |
| ZX-Uno and Radastan | [ZX-Art](https://zxart.ee/) |
| SPECTRA | the [SPECTRA interface's software page](https://homepages.plus.net/fruitcake/Sinclair/Spectrum/Spectra/SpectraInterface_Software.htm) |
| Gameplay recordings (RZX) | [RZX Archive](https://www.rzxarchive.co.uk/) |

Those sites say which titles their authors and publishers allow to be downloaded. Please respect that.

</details>

## What has been tested

[COMPATIBILITY.md](COMPATIBILITY.md) has the result for every file OverSpec has been run against: all 42,427 tapes,
disks and snapshots in the 2012 TOSEC Spectrum set, each compared with a reference emulator, plus the colour editions,
patches and Next games. 96.1% match the reference. A run with nobody at the controls does not show that a game plays
to the end, so the few a person has played are listed separately. If a game you care about is marked as a problem,
tell us in an issue.

The Spectrum Next has been measured on a real one as well: the DMA, the CTC, memory contention and changes of timing
part way through a frame keep the time a real Next keeps, and the Raspberry Pi link can run at the pace of the Pi Zero
inside it, measured there.

### Known limits

- The Windows setup program is unsigned.
- Starting Next games through NextZXOS is not available on Windows; they start directly.
- The Kempston mouse follows the pointer over the game but does not capture it.
- The Linux build is for x86_64 only.
- The Intel Mac build has been run only under Rosetta.
- The controller interface has been tried with few real controllers so far.
- Gigascreen and other programs on TR-DOS disks need a TR-DOS ROM file of your own.

### Coming next

- Sound for the video previews of enhanced editions; today only previews made from recordings have sound.
- A signed Windows setup program.

If you know of a game or demo that should work and does not, tell us in an issue.

## If something goes wrong

There are three ways to tell us, and all of them help.

- **Report a problem**, in the in-game menu (F2) and in Settings. Pick what kind of problem it is and OverSpec sends
  it. No account is needed.
- If OverSpec crashes or stops responding, the next start asks whether to send a report.
- [Open an issue](https://github.com/jattree/overspec/issues) on this repository and say what you were doing, which
  game, and which system you are on. If it is easier, contact me directly instead.

## Privacy

**Reports.** No report is ever sent unless you choose to send it, and OverSpec lists what a report holds first. A
crash report holds the OverSpec version, your type of system (for example "windows-x64"), the file name of the last
game started and where the program failed. A problem report holds the same, plus your display settings, how many games
are in your library, how long the last scan took and, if you send it from inside a game, the picture the game is
showing. The library screen is never sent. Reports go to a server run by OverSpec's author, and your internet address
is not stored with them.

**Checking for a new version.** OverSpec asks this GitHub page once a day, while it is open, whether there is a newer
version. That request carries the OverSpec version and nothing else about you or your games. When there is a newer
version it asks before downloading or installing anything. Settings > Updates > New version alerts turns the offer
off, and Daily checks stops the checks.

**Playing online.** In a game, open the menu and choose Play online: one player chooses Host a game and reads out the
six-character code it shows, the other chooses Join a game and enters it. You each need the same game file and the
same version of OverSpec. Spectrum Next games work too, when started with Fast start. From a terminal or a front end
the same is `overspec GAME --host` and `overspec GAME --join CODE`. The connection goes through a relay on Cloudflare
run by OverSpec's author, which can see your IP address. It passes each player's controls, and the checks that keep
both games in step, between the two players; it never receives the game file and does not record the game. Nothing
connects to it unless you host or join an online game.

## The `.nxc` patches

The patches and their setup guide are at [jattree/nxc](https://github.com/jattree/nxc).

## Credits

- NexClash / `.nxc`: Dean Woodyatt and Jon Attree. [NexClash](https://github.com/bleughb/nexclash)
- Spec256: Inigo Ayo and David Goti. EmuZWin: Vladimir Kladov. emuspec256 / C-port foundation: Alberto Conde.
  ZX-Poly: Igor Maznitsa.
- Sinclair ROMs are (c) Amstrad, who allow their distribution with emulators. The Timex ROMs are passed on under the
  same statement, as Fuse does.
- Thanks to the Fuse contributors, ZXDB, Spectrum Computing, RZX Archive and the individual recording authors.

Games, artwork and colour conversions belong to their respective creators and publishers.
