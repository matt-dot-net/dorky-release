# Changelog

All notable changes to released versions of Dorky.

## 5.1

**About +105 Elo stronger than 5.0** — measured directly on the shipping binary
against tagged `v5.0` over 5,427 games at 10+0.1 and 60+0.6, one core, matched
UCI, `UHO_4060_v4.epd` openings, 256 MB hash / 64 MB pawn hash. The dominant
change is a full tapered evaluation.

### ⚠ Raised hardware requirement

- **A BMI2-capable CPU is now required** — Intel Haswell (2013) or newer, AMD
  Excavator (2015) or newer. 5.1 uses the `PEXT` instruction for sliding-piece
  attacks with no runtime fallback, so older chips that ran 5.0 will fail on 5.1
  with an illegal-instruction crash. See [README.md](README.md#requirements).

### Added

- **Singular extensions.**
- **Mate-distance pruning.**
- **Greek-gift sacrifice and fishing-pole/trojan trap evaluation**, shipped with
  a redesigned and retuned outpost term.
- **`Show Currmove` UCI option**, off by default — see *Changed*.

### Changed

- **Full tapered middlegame/endgame evaluation.** Independently tuned MG and EG
  values across the whole evaluator, interpolated over a 24-step material phase,
  replacing the previous partial term-by-term phase handling. This is the single
  largest strength change in the release.
- **Mobility reworked and retuned**, with a minor-supporting-piece term and a
  centralised mobility area.
- **Logarithmic LMR reduction schedule** — `log(depth) x log(moveCount)`.
- **BMI2 `PEXT` sliding-piece attacks**, worth about −5.19% search time.
- **`currmove` is no longer emitted by default.** Dorky was doing per-move work
  on every move under UCI. GUIs that displayed the current root move will show
  nothing there unless you enable `Show Currmove`.

### Fixed

- **Castling out of check is no longer generated.** The legality test checked the
  squares the king crosses and lands on, but never the square it starts on, so
  quiescence's checking-move generator could produce — and search — a castle that
  escaped check and delivered one simultaneously. It never reached the board, so
  this cost search accuracy rather than legality. Present since the project's
  first commit in 2015. Measured over 2,584 games it produced no detectable
  change in playing strength; it ships as a correctness fix.
- **Aspiration-window corruption** from invented near-mate constants, now using
  `MATE_THRESHOLD`.
- An SMP `nodes_searched` race.
- Two defects in the heavy-piece xray evaluation, one of which indexed the slider
  tables with empty occupancy.

### Known limitations

- `Dorky.ini` still has no comment syntax — a `#` or `;` does not disable a line.
  Delete the line instead. 5.0 said this would be fixed here; it was not.
- **The Linux archive ships no opening book, and `book create` does not work on
  the Linux build.** A `book.bin` is also not portable between the two platforms —
  the footer stores its cluster length in a C `long`, 4 bytes on Windows and 8 on
  Linux, so each rejects the other's book and starts with none. Copying the
  Windows book across does not work around it. The 5.0 Linux tarball shipped a
  Windows-built book that never loaded; 5.1 ships none rather than one that
  silently does nothing. Linux users can use their GUI's book instead.
- The Linux build requires glibc 2.38 or newer.
- Book learning is disabled under UCI, because the protocol never reports a
  game result.
- Drawish material signatures are not scaled, and won pawnless endgames convert
  slowly. Both are open problems deferred past this release.

---

## 5.0

The headline additions are a native UCI implementation and Syzygy tablebase
support. Dorky is measurably stronger than 4.8 in testing, and this release also
closes the crash and time-forfeit problems present in that version.

### Added

- **UCI protocol.** Dorky now speaks UCI natively alongside WinBoard/XBoard,
  and switches on the first `uci` or `xboard` command it receives. Supports
  `position` (`startpos` and `fen` with a move list), every `go` limit except
  `searchmoves` and `mate`, plus `stop`, `ponderhit`, `ucinewgame` and
  `isready`.
- **Syzygy endgame tablebases.** WDL probing during search, with complete sets
  supported through seven pieces. Configure with the `SyzygyPath` UCI option,
  XBoard's `egtpath syzygy`, or `Dorky.ini`. Syzygy is probed first and Nalimov
  is used where Syzygy has no table.
- **`Show Hashfull` option** to report transposition-table occupancy in `info`
  lines. Off by default.
- **`egtbprobe` console command**, which probes the current position and prints
  the backend, result code, score and WDL class — useful for confirming a
  tablebase path is configured correctly.

### Changed

- **Evaluation retuned** against labelled positions from real games. This is
  the single largest strength change in the release.
- **Quiescence search now uses the transposition table**, which reduces the
  search tree noticeably at longer time controls.
- Opening books now record the engine version that built them, and a mismatch
  is reported at startup.

### Fixed

- **XBoard `new` now clears the transposition and pawn tables.** Previously only
  UCI's `ucinewgame` did, so under XBoard a match played in one process carried
  a fully populated table between games and the games were not independent.
- **Board and principal-variation corruption**, the cause of crashes in 4.8.
  Closed after thousands of games with no recurrence.
- **Time-forfeit and time-management failures** present in 4.8.
- **A parallel-search hang** that could occur at some thread counts when workers
  were respawned.
- **A redundant search iteration after a mate was already proven**, which cost
  significant time in positions with forced mates.
- **Opening-book and PGN robustness**: UTF-16 PGN files, very long lines, and
  long version strings are all handled correctly.
- Castling rights are now checked inside the tablebase probe itself rather than
  relying on every caller to check first.

### Known limitations

- `Dorky.ini` has no comment syntax — a `#` or `;` does not disable a line.
  Delete the line instead. This is fixed in the next release.
- The Linux build requires glibc 2.38 or newer.
- Book learning is disabled under UCI, because the protocol never reports a
  game result.

---

## 4.8 and earlier

Not documented here.
