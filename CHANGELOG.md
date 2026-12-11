# Changelog

All notable changes to Try patina for Windows are documented here. The format follows
[Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/), and the project uses
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.0.11] - 2026-12-11

### Changed

- On Windows on Arm, Try patina says where patina comes from there: its arm64 image,
  installed beside Windows on a Snapdragon X Elite laptop or a ThinkPad X13s. It only
  said that it cannot run (patina's ARM test round of December 2026).

## [0.0.10] - 2026-11-16

### Added

- A start page opens before patina starts, once it is installed: it starts patina by
  itself after ten seconds, and waits when you touch it. There you choose how much
  memory and how many processors patina gets, open the data folder, or install patina
  again, with its installer, or remove it. Those three were only in the icon's menu,
  and only once patina ran, which took a start and most of a minute.
- "This PC's own processor (experimental)" on the start page gives patina the host's
  processor as `TRY_PATINA_CPU=host` does, without a variable in Windows' environment.

## [0.0.9] - 2026-11-15

Faster on stock QEMU, and the setup says that patina is slower here than on a PC.

### Changed

- patina runs faster on QEMU 11.1 and later: the guest no longer pays for a flush of
  the processor's branch predictor each time it reaches the display, the disk or the
  sound (`-accel whpx,ssd=off`). That turns off one mitigation between Windows and the
  virtual machine; the README says what.
- A new machine's disk copies only what patina writes out of the downloaded disk, not
  the 64k around each write, so the first start and installs in patina wait less for
  the disk. Machines that exist keep their disk; "Start over" makes a new one.
- The setup window, and the dialog before the installer opens, say that patina runs
  without a graphics card here and is slower than on a PC, and that patina's image on
  a PC is the way to full speed.

### Added

- `TRY_PATINA_CPU=host` in Windows' environment gives patina the host's processor
  instead of the safe model, from QEMU 11.1: a switch to try, not yet the default. A
  start that fails with it falls back to the safe model.

## [0.0.8] - 2026-11-04

The Windows key reaches patina, and the setup window points at what it still needs.

### Changed

- The Windows key reaches patina while the pointer is over its window, so patina's
  Meta shortcuts work (Meta+Space searches, Meta alone opens the start menu): QEMU's
  window takes the keyboard on hover (`grab-on-hover`). Windows kept the key before,
  and a press whose release it kept left Meta down in patina, so a later Return opened
  a terminal. Alt+Tab and Windows' own shortcuts work again once the pointer leaves the
  window, or after Ctrl+Alt+G.
- patina's download shows in one progress dialog from start to end: a dialog per part
  closed and opened again with an empty bar, and the minute of checking and joining
  the 4 GB at the end showed nothing at all, as if the launcher hung.
- The setup window marks the answer that is missing or wrong, brings it into view and
  puts the cursor in it, instead of only a line in its footer, possibly under a page
  scrolled away; the password field says it needs at least 8 characters before you
  type. A ticked box shows a tick, and a card clicked with the mouse no longer gets a
  second, violet ring round its green one.
- The setup window and the last dialog before patina starts say that patina asks for
  your password before it changes the system, in place of "sudo asks for it", a word
  Windows does not use.

## [0.0.7] - 2026-11-03

patina's window opens large and no longer freezes after the start.

### Changed

- TryPatina.exe is built without stripping its symbol tables, about 14 MB instead of
  10: Microsoft Defender's machine-learning guesses took the stripped file for
  Trojan:Win32/Bearfoos.A!ml, a known false alarm for stripped Go programs. The README
  says how to report such a detection.

### Fixed

- patina's window froze about a minute after it started, more than once in a row: the
  launcher connected to QEMU's machine protocol ten seconds after the start, which on
  this machine is the kernel's first seconds, after the firmware and GRUB's menu, and
  stock QEMU on the Windows Hypervisor Platform can hang for good there. It now waits 45
  seconds. A QEMU that hangs all the same, and so never answers, is ended and started
  again, up to three times, instead of the launcher quitting with an error. The
  launcher's log says when QEMU ended without a shutdown.
- QEMU's window opened small, at the size of the firmware's first picture, and resizing
  it often froze QEMU: patina took the window's size as its resolution and changed it
  with every resize. patina now runs at 1920x1080 on standard VGA, which the window
  only scales, and the window opens at about four fifths of the screen, centred.

## [0.0.6-alpha] - 2026-11-03

A shorter setup window.

### Changed

- The setup window shows each answer as a compact row, a radio or a box with its name
  and what it brings, so it needs much less scrolling; only the themes keep their
  picture from the installer, their palette over their wallpaper.

### Fixed

- The setup window in German is titled "Probiere patina auf Windows", and no browser
  translates it: Edge's translator turned its title into "Probier mal Patina" and its
  words, already German, into others ("Dein-Name").

## [0.0.5-alpha] - 2026-11-03

Starting over after an unfinished installation sets patina up from its disk.

### Fixed

- After an installation with the installer that did not finish, "Start over" (it said
  "Start over with an empty disk") ran the installer again instead of setting patina up
  from its ready-made disk, and nothing else led there: "Install patina again…" in the
  icon's menu is only there while patina runs. Starting over now sets patina up anew
  the default way. The dialog's question is short enough for its one line.

## [0.0.4-alpha] - 2026-11-03

patina from its ready-made disk, set up in a window of the launcher's own instead
of the installer, for patina 0.1.0-alpha.5 and later.

### Added

- A setup window instead of patina's installer: one page in patina's look asks for your
  name, login name and password, the language, keyboard and time zone (taken from
  Windows), and what patina's installer asks on a PC (the apps, more apps, the AI agent
  and the theme), with the installer's own words and pictures. The launcher then
  downloads patina's ready-made disk (`patina-amd64.qcow2`, from patina 0.1.0-alpha.5
  on) and starts it; its first start sets up your account and its apps. The installer
  no longer runs in the virtual machine, where it had to fetch Plasma through QEMU's
  network for half an hour and lost the connection twice in a row.
- "Install with patina's installer…" in the icon's menu installs from patina's ISO
  with the installer, as before; the launcher takes that route by itself for a release
  without the disk.
- `serial.log` in the data folder: what patina's first start reports.

### Changed

- A restart of patina ends QEMU, and the launcher starts it again.

### Fixed

- The QEMU window froze ("Not responding") at times: stock QEMU on the Windows
  Hypervisor Platform hangs for good when its machine protocol is connected to in the
  guest's first seconds, which the launcher did at once. It now waits ten seconds. A
  QEMU that hangs after patina shut down, as stock QEMU also does there, is ended
  fifteen seconds later. Both were found by Try Omarchy for Windows.

## [0.0.3-alpha] - 2026-11-02

Copy and paste works with the QEMU winget installs, and QEMU's machine protocol is out
of patina's reach.

### Fixed

- The README says that QEMU's Machine → Quit (Ctrl+Alt+Q) turns patina off at once,
  like "Turn off now…"; it read as if nothing in the window could.
- The README says that logging in automatically starts Plasma (X11), where copy and
  paste works, with patina's images after 0.1.0-alpha.4, and how to switch an earlier
  installation over.
- Copy and paste between Windows and patina: QEMU 11.1, the one winget installs,
  shares the Windows clipboard with its window only when asked, and the launcher did
  not ask. It does now (`-display gtk,clipboard=on`), and the setup offers to update an
  older QEMU, whose window has no clipboard at all.
- patina starts on a PC without a sound device (no speakers or headphones attached):
  QEMU stopped at once there, because DirectSound found nothing to play on. The
  launcher now starts it again without sound.
- The setup no longer fails with a bare "404 Not Found" while patina's latest release
  has no image: its images are attached a quarter of an hour after it is published,
  once they passed their boot test, or not at all when it failed. The launcher then
  installs the newest release before it that has one.
- On a PC with 4 GB of memory the setup downloaded the image and opened an installer
  that refused to go on: the machine gets at most three quarters of the PC's memory,
  less than the 3 GB patina's installer asks for. The setup now says so before the
  download.
- A download stopped before a new patina release came out no longer ends in "does
  not match its checksum": the launcher continued the old image's part with the new
  image. It now starts over by itself when a continued download does not match.
- The note before the installer says to press Enter at patina's boot menu, which
  waits without a timeout; the window stayed at the menu otherwise.

### Security

- QEMU's machine protocol (QMP), which the launcher drives, listens on 127.0.0.2
  instead of 127.0.0.1. QEMU's user network takes connections from patina to
  10.0.2.2 to the PC's 127.0.0.1, so a program in patina could take over QEMU, and
  with it files in Windows, whenever the launcher was not connected to it (after the
  launcher was ended in Task Manager, for instance).

## [0.0.2-alpha] - 2026-10-29

The second alpha, for the image of patina 0.1.0-alpha.4.

### Added

- When the last install did not finish, as far as the launcher can tell, it offers to
  start the disk as it is ("patina is installed: start it"), next to starting the
  installer again or over with an empty disk. An installer closed or restarted without
  the launcher noticing no longer leaves only a reinstall.

## [0.0.1-alpha] - 2026-10-29

The first alpha, for testers with a Windows PC.

### Added

- `TryPatina.exe`: sets up stock QEMU with winget, downloads the latest patina image
  and checks it against its `SHA256SUMS`, runs patina's installer on a virtual disk
  and starts the installed patina from then on, on the Windows Hypervisor Platform,
  with emulation as the slow fallback.
- Copy and paste of text between Windows and patina, through QEMU's vdagent and
  spice-vdagent in patina's X11 session (patina's `devices/try-patina-windows/`).
- An icon in the notification area: shut patina down, turn it off, open the data
  folder, install patina again, remove it, and a note when a newer launcher is out.

[Unreleased]: https://github.com/patina-os/win-emulator/compare/v0.0.11...HEAD
[0.0.11]: https://github.com/patina-os/win-emulator/releases/tag/v0.0.11
[0.0.10]: https://github.com/patina-os/win-emulator/releases/tag/v0.0.10
[0.0.9]: https://github.com/patina-os/win-emulator/releases/tag/v0.0.9
[0.0.8]: https://github.com/patina-os/win-emulator/releases/tag/v0.0.8
[0.0.7]: https://github.com/patina-os/win-emulator/releases/tag/v0.0.7
[0.0.6-alpha]: https://github.com/patina-os/win-emulator/releases/tag/v0.0.6-alpha
[0.0.5-alpha]: https://github.com/patina-os/win-emulator/releases/tag/v0.0.5-alpha
[0.0.4-alpha]: https://github.com/patina-os/win-emulator/releases/tag/v0.0.4-alpha
[0.0.3-alpha]: https://github.com/patina-os/win-emulator/releases/tag/v0.0.3-alpha
[0.0.2-alpha]: https://github.com/patina-os/win-emulator/releases/tag/v0.0.2-alpha
[0.0.1-alpha]: https://github.com/patina-os/win-emulator/releases/tag/v0.0.1-alpha
