# Changelog

All notable changes to released versions of Dorky.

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
