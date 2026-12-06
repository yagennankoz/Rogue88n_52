# Rogue88n_52 — PC-8801 Rogue 5.2

日本語: [README.md](README.md)

A port of Rogue 5.2 (Berkeley, 1982) for the NEC PC-8801. Disk
version (all-RAM) only. Game rules and numbers follow Rogue 5.2,
based on the reconstructed source by RogueForge,
[rogueforge/rogue5.2](https://github.com/rogueforge/rogue5.2), which
byte-exactly reproduces the 4.1BSD binary on the CSRG Archive CD.

## About this repository

This repository is for binary distribution. The disk image is the
single file `Rogue88n_52.d88`; no source code is included.

For detailed instructions, see [MANUAL.md](MANUAL.md)
(a detailed manual, in Japanese only).

## Requirements and how to start

- A disk image for the PC-8801 series (all-RAM configuration).
  Set it in drive 1 of a real machine or an emulator and boot.
  Booting takes a while (about 20 seconds).
- You are not asked for a name at startup. The name can be changed
  on the options screen (`o`); the default is "rogue".
- If a previous save exists on the disk, you are asked
  `Restore your last game?` at boot.
- Save data, the Top Ten scoreboard and the options are stored
  inside the disk image.

## Features

- 80x25 text screen; save/restore and the Top Ten scoreboard are
  stored in a dedicated area of the disk
- The Rogue 5.2 feature set (items, monsters, traps, options, etc.),
  implemented in full
- Careful running with Ctrl + direction (an addition unique to this
  port)
- The year on the tombstone is read from the machine's calendar
  clock (RTC) and shown with four digits

## Differences from Rogue 5.2 / known limitations

- Careful running with Ctrl + direction is unique to this port.
  Plain running with Shift and running with `f` work as in the
  original.
- The options screen is a list where you pick an item with a letter
  key. Of the original options, flush, step and file are not
  supported. The options are stored on the disk and loaded at the
  next boot.
- Saving uses a single slot with no file name. After the game ends
  or is saved, the machine reboots into a new game.
- The dungeon differs on every boot. For this, each boot writes a
  small boot counter to the game disk; on a write-protected disk the
  same dungeon may be repeated.
- The number of names you can give with `c` or askme is limited
  (about nine with long names).
- `!` (shell escape) does nothing. There is no wizard mode and no
  other UNIX-specific feature such as Ctrl-Z.

See "原作との違い・既知の制限" in [MANUAL.md](MANUAL.md) for details.

## Controls

Press `?` in game for the full list. Main keys:

| Key                   | Action                                                 |
| --------------------- | ------------------------------------------------------ |
| `h j k l` / `y u b n` | Move (numeric keypad also works)                       |
| Shift / Ctrl + move   | Run (Ctrl = careful run)                               |
| `f` + direction       | Run until something is found                           |
| `.` / keypad `5`      | Rest                                                   |
| `0-9` + command       | Count prefix (searching, resting, etc.)                |
| `>` / `<`             | Go down / up stairs (the Amulet is required to ascend) |
| `i` / `I`             | Inventory list / single-item display                   |
| `d` / `t` / `z`       | Drop / throw / zap a wand                              |
| `q` / `r` / `e`       | Quaff / read / eat                                     |
| `w` / `W` / `T`       | Wield weapon / wear armor / take off armor             |
| `P` / `R`             | Put on / remove a ring                                 |
| `s` / `^`             | Search / identify a trap                               |
| `o`                   | Options screen                                         |
| `S` / `Q`             | Save and quit / quit                                   |

## License

The game itself is under the BSD 3-Clause License. The included
`LICENSE` covers only the PC-8801 port (the code and changes added
by this port). The copyright notices and license terms of the
original, the source this port is based on and the libraries used
are collected in `THIRD_PARTY_NOTICES`.
