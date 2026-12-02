# Dorky 5.3

A chess engine by Matthew McKnight. Dorky speaks both **UCI** and
**WinBoard/XBoard (CECP)**, so it installs into essentially any modern chess GUI.

Dorky is a bitboard engine with a parallel PVS/alpha-beta search, a full
positional evaluation, opening-book support, and **Syzygy** and Nalimov endgame
tablebases.

**New in 5.3:** a fix for a root-search bug present since the first version,
internal iterative reduction, a new late-move-reduction scheme, and stronger
king-safety and space evaluation. About **+95 Elo** stronger than 5.2 in
self-play, and the first Dorky to beat Crafty.
See [CHANGELOG.md](CHANGELOG.md) for the full list.

---

## Download

Get the latest build from the
**[Releases page](https://github.com/matt-dot-net/dorky-release/releases/latest)**.

| Platform | Asset |
| --- | --- |
| Windows x64 | `dorky-5.3-win-x64.zip` |
| Linux x64 | `dorky-5.3-linux-x64.tar.gz` |

Each archive unpacks to a single `dorky-5.3/` folder containing the engine, its
configuration file, and this documentation. The Windows archive also includes an
opening book; the Linux one does not — see [Opening book](#opening-book).

### Verifying your download

`SHA256SUMS.txt` is published with every release.

```sh
sha256sum -c SHA256SUMS.txt
```

On Windows:

```powershell
Get-FileHash dorky-5.3-win-x64.zip -Algorithm SHA256
```

Compare the result against the matching line in `SHA256SUMS.txt`. If it does not
match, do not use the file — download it again from the Releases page.

---

## Requirements

- 64-bit x86 processor with **BMI2** — Intel **Haswell (2013)** or newer, AMD
  **Excavator (2015)** or newer, including all Ryzen/Zen parts.

> **This is a higher bar than 5.0**, which needed only POPCNT. Since 5.1 Dorky uses the
> `PEXT` instruction for sliding-piece attacks and has no runtime fallback, so on a
> pre-Haswell Intel or pre-Excavator AMD chip it will fail immediately with an
> illegal-instruction crash. If 5.0 ran and a later version does not, this is why. On Linux,
> check with `grep -o bmi2 /proc/cpuinfo | head -1`; on Windows, `coreinfo -f`
> lists BMI2. AMD Zen 1 and Zen 2 have the instruction but implement it in
> microcode, where it is slower than the software path — those parts run correctly
> but do not gain from it.

**Windows x64** — nothing to install. The build is statically linked and depends
only on `KERNEL32.dll`, so there is no Visual C++ Redistributable to chase down.

**Linux x64** — needs **glibc 2.38 or newer** and **libstdc++ with GLIBCXX_3.4.32**
(GCC 13.2+). That means Ubuntu 23.10 or newer, Fedora 39+, or Debian 13. It will
**not** run on Ubuntu 22.04 LTS or Debian 12, which ship older glibc. Check yours
with `ldd --version`.

There is no 32-bit build.

---

## Quick start

Unpack the archive into a folder of its own and keep the files together — the
engine reads `Dorky.ini` and `book.bin` from **its own folder**.

### Windows

1. Unzip somewhere permanent, e.g. `C:\Engines\Dorky-5.3\`.
2. In your GUI, add a new engine and point it at `Dorky.exe`.
3. Choose **UCI** or **WinBoard/XBoard** — both work. UCI is recommended.

### Linux

```sh
tar xzf dorky-5.3-linux-x64.tar.gz
cd dorky-5.3
chmod +x Dorky
./Dorky
```

Then add `Dorky` as an engine in your GUI.

The engine starts in an interactive console mode and switches protocol on the
first `uci` or `xboard` command it receives; a GUI sends one automatically. If
you launch it by hand you get a prompt — type `help` for the command list, or
`quit` to exit.

---

## What's in the package

| File | Purpose |
| --- | --- |
| `Dorky.exe` / `Dorky` | The engine |
| `Dorky.ini` | Startup configuration — threads, table sizes, tablebase paths |
| `book.bin` | Opening book — **Windows archive only** |
| `README.md` | This file |
| `LICENSE-fathom.txt` | MIT licence for the vendored Fathom Syzygy prober |

---

## Configuration — `Dorky.ini`

Most GUIs set threads and hash themselves through the protocol, and **those
values win**. `Dorky.ini` only supplies the startup defaults.

Three things about this file are worth knowing before you edit it.

**1. It does not support comments.** Every line is scanned for settings. Putting
`#` or `;` in front of a line does **not** disable it — the setting still
applies. To turn something off, delete the whole line.

**2. Sizes round *down* to a power of two.** Setting `transposition_table=200`
gives you 128MB, not 200MB. Use 16, 32, 64, 128, 256, 512, 1024 and so on.

**3. If the file is missing, the defaults are much smaller** — 16MB hash and 8MB
pawn table, rather than the 256/64 shipped here. Deleting `Dorky.ini` makes the
engine quietly weaker, so keep it beside the executable.

The shipped defaults are 1 thread, 256MB hash, 64MB pawn table, and no
tablebases.

---

## UCI options

| Option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Hash` | spin, MB | 256 | Transposition table, 1–65536. Rounds down to a power of two. |
| `Pawn Hash` | spin, MB | 64 | Pawn-evaluation table, 1–4096. Also rounds down. |
| `Threads` | spin | 1 | Search threads, 1–256. **Raise this for multi-core play** — it is not auto-detected. |
| `Ponder` | check | false | Pondering is driven by the GUI's `go ponder`. |
| `OwnBook` | check | **true** if a book loaded, else `false` | Use `book.bin`. Turn it **off** when testing with a fixed opening suite. Defaults to `false` on Linux, which ships no book. |
| `Show Hashfull` | check | false | Report transposition-table occupancy as `info hashfull` (per mille). Off by default; enable it only if your GUI displays it. |
| `Clear Hash` | button | — | Empty the transposition table. |
| `NalimovPath` | string | empty | Nalimov tablebase folder. |
| `SyzygyPath` | string | empty | Syzygy folders; `;`-separated on Windows, `:`-separated on Linux. |

The `Hash` and `Pawn Hash` defaults above are the ones `Dorky.ini` supplies. With
no `Dorky.ini` present they drop to 16 and 8.

---

## WinBoard / XBoard

Protocol version 2 is supported directly. Dorky advertises
`egt="nalimov,syzygy"` and accepts both forms of the CECP tablebase command:

```text
egtpath syzygy C:\egtb\syzygy
egtpath nalimov C:\egtb\nalimov
```

---

## Endgame tablebases

Syzygy is the preferred format, and complete sets through seven pieces are
supported. Configure it by any of:

- the UCI `SyzygyPath` option,
- XBoard's `egtpath syzygy` command, or
- the first tablebase line in `Dorky.ini`.

Nalimov DTM tables are still supported alongside. When both are configured
Syzygy is probed first, and Nalimov is used where Syzygy has no table or the
probe is not eligible. Configuration order does not matter.

At the root Dorky orders the moves by Fathom's tablebase rank, which accounts for
the fifty-move rule, and inside the tables it scores a proven win by its
distance, so the search prefers the faster conversion. It does **not** simply
play the minimum-DTZ move: it keeps the moves that preserve the tablebase result
and lets the ordinary search choose among them. This follows Fathom's own
recommendation, since minimising distance-to-zeroing optimises for resetting the
fifty-move counter rather than for mating.

---

## Opening book

`book.bin` ships **with the Windows build only** and is used automatically when
present. Turn it off with the UCI `OwnBook` option if you want the engine to play
from move one — which is what you usually want when testing with a fixed opening
suite.

**The Linux archive ships no book.** Dorky simply plays from move one; there is no
error and nothing to configure. Most GUIs supply their own opening book, which
works normally on both platforms. See *Creating your own book* below for the
current limitation.

At startup the engine prints which version built the book, e.g.
`Book created by Version: 5.3`. If that does not match the engine you are
running, it also prints a warning; the book still loads, but books created by
versions before 4.0 are not compatible.

**A `book.bin` is not portable between Windows and Linux.** The book's footer
stores its cluster length in a C `long`, which is 4 bytes on Windows and 8 on
Linux, so each platform rejects the other's book with `Opening book has invalid
metadata alignment` and starts with no book at all. Do not copy a book between
the two.

### Inspecting the book

Run these at the console prompt.

**`book info`** — size and position count of the current `book.bin`:

```text
book.bin
   Bytes:       7293696
   Positions:   227928
```

**`book probe`** — every book move for the *current* position, with the results
it was built from and the weights actually used to choose. Use `setboard <fen>`
first to inspect a position other than the start:

```text
Book Move: e4 won:1353 lost:1110 learned:0
Book Move: d4 won:941  lost:833  learned:0
Book Move: Nf3 won:290 lost:210  learned:0
...
book moves:  e4(1.001000) d4(1.000716) Nf3(1.000192) c4(1.000146) ...
```

`learned` is the adjustment Dorky has made from its own games (see below).

**`book test`** — runs a self-test against the current `book.bin`.

### Creating your own book

```text
book create <path-to-file.pgn>
```

> **Windows only in 5.3.** Book creation does not currently work on the Linux
> build, which is why the Linux archive ships without a book. A book built on
> Windows cannot be copied over to fix it — see the portability note above. This
> is a known bug and is not fixed in this release.

This replaces `book.bin` in the engine's folder, so **keep a copy of the shipped
book first** if you want it back. Progress prints one dot per 10,000 moves.

For each position Dorky records how often a move was played and how often it led
to a win, draw or loss. A move is kept only if its win count is more than **half**
its loss count, which filters out moves that mostly lost while still admitting
sound but unfashionable lines. A larger, higher-quality PGN database gives a
better book — the quality of the games matters more than the raw count.

### Book learning

As Dorky plays it adjusts move frequencies, lightly from post-book search scores
and more heavily from game results — that is the `learned` column in
`book probe`. Learning writes back to `book.bin`.

Learning is **disabled under UCI**, because the protocol never reports a game
result, so there is nothing to learn from. It is active under WinBoard/XBoard.
If you are running rating-list style testing and want the book to stay fixed,
either use UCI or disable the book with `OwnBook`.

---

## Useful console commands

Launch the engine directly and type these at the prompt. `help` lists them all;
a command with parameters prints its usage when given none.

| Command | Description |
| --- | --- |
| `setboard <fen>` | Set up a position |
| `print` | Show the board |
| `go` | Search and move |
| `eval` | Show the evaluation of the current position |
| `st <seconds>` | Fixed search time, in **seconds** |
| `depth <n>` | Fixed search depth |
| `analyze` / `exit` | Enter / leave infinite analysis |
| `hash <TT> <PAWN>` | Set table sizes in MB |
| `ht` | Show hash table info |
| `cores <n>` | Set search threads |
| `book …` | Opening-book commands — see below |
| `egtpath <nalimov\|syzygy> <path>` | Point the engine at tablebases |
| `egtbprobe` | Probe the current position's tablebase result |
| `bench <epdfile> <depth>` | Fixed-depth search over an EPD suite |
| `perft <depth>` | Move generator verification |
| `undo` | Take back the last move |
| `quit` | Exit |

---

## Known limitations

- `Dorky.ini` has no comment syntax (see above).
- UCI `go` supports every limit except `searchmoves` and `mate`.
- Book learning is off under UCI, by design.
- `bench` and `epdtest` do not consult tablebases; use `egtbprobe` to check
  tablebase configuration.
- Requires BMI2 (see [Requirements](#requirements)); there is no build for older
  or 32-bit processors.

---

## Reporting a problem

Please open an issue at
<https://github.com/matt-dot-net/dorky-release/issues> and include:

- the engine version string (`id name` under UCI, or the banner at startup),
- your OS and CPU,
- the GUI and protocol you used,
- the position (FEN) or a PGN of the game,
- your `Dorky.ini`, and the hash/threads settings if the GUI set them.

A PGN with the engine's own output is by far the most useful thing you can
attach.

---

## Credits

- **Eugene Nalimov** — the endgame tablebase decoder is Nalimov's code, used
  with his permission.
- **Ronald de Man, basil00, and Jon Dart** — Syzygy probing uses the MIT-licensed
  Fathom library; see `LICENSE-fathom.txt`.
- **Dr. Robert Hyatt** — Dorky's parallel search follows Hyatt's Dynamic Tree
  Splitting, and its lockless hashing his approach. The largest single influence
  on this engine.
- **H.G. Muller and Tim Mann** — for WinBoard/XBoard.
- **Tom Kerrigan** — for TSCP.

---

## Licence

Copyright © Matthew McKnight. All rights reserved.

Dorky is **freeware**. You may download and use it at no cost, and you may
redistribute the **unmodified** package freely — including on rating lists,
engine collections, and GUI bundles.

You may not modify, disassemble, reverse-engineer, or sell it, or distribute
altered copies. The source is not currently public.

Provided **as is**, without warranty of any kind.

The vendored Fathom component is MIT-licensed and its notice is included in
`LICENSE-fathom.txt`; that licence governs that component.
