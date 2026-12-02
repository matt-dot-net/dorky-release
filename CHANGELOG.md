# Changelog

All notable changes to released versions of Dorky.

## 5.3

**About +95 Elo stronger than 5.2** in self-play — measured directly on the 5.3
engine against tagged `v5.2` over 1,716 games at 2'+1", 12'+8" and 40 moves in 4
minutes, one core, matched UCI, `UHO_4060_v4.epd` openings, 256 MB hash / 64 MB
pawn hash. The first Dorky to beat Crafty: +50 Elo against Crafty 25.6 over 1,283
games at 1'+0.6", and +77 over 263 games at 2'+1".

### Added

- **Internal iterative reduction** — a position with no stored best move is
  searched one ply shallower — together with a transposition-table change that
  keeps a stored best move it would otherwise lose. The largest single gain in
  this release.
- **A new late-move-reduction scheme**, reducing by history, by whether the
  position is on the principal variation, and by how many of a node's moves have
  already caused a cutoff.
- **More time when the score is falling** — up to 1.73× the normal budget for a
  move whose score has dropped.

### Changed

- **King safety and king tropism weigh 1.5× as much.**
- **Space is scored again**, for the first time since 2018.
- **Reverse futility pruning is depth-scaled**, with a smaller margin when the
  position is improving, in place of a flat margin per ply.
- The singular-extension margin, and how principal-variation entries in the
  transposition table are kept, were reworked; neither costs strength.
- The fixed 2×/4×/8× time extensions on a root fail-low are replaced by the
  falling-score budget above.

### Fixed

- **The root search re-searched only the first move after a fail-low.** Every
  release since the first could report, and play, a move it had never compared
  against the others — 27% of fail-low iterations reported the wrong move.
- Futility pruning subtracted a ply twice when estimating reduced depth, and two
  history-update margins mixed internal units with centipawns.
- Helper threads in the parallel search now record history against the move they
  actually searched.

### Known limitations

- `Dorky.ini` still has no comment syntax — a `#` or `;` does not disable a line.
  Delete the line instead.
- **The Linux archive ships no opening book, and `book create` does not work on
  the Linux build.** A `book.bin` is not portable between the two platforms. Linux
  users can use their GUI's book instead.
- **6-man endings with 5-man tables convert slowly** — outside the tables'
  coverage the engine can prefer a slower winning plan.
- **Some mates that begin with a queen sacrifice are found late**, because checks
  that lose material at once are pruned at shallow depth.
- **At repeating time controls** some time still reaches each control unspent; it
  carries into the next session.
- The Linux build requires glibc 2.38 or newer.
- Book learning is disabled under UCI, because the protocol never reports a
  game result.

## 5.2

**About +150 Elo stronger than 5.1** in self-play — measured directly on the 5.2
engine against tagged `v5.1` over 1,564 games at 2'+1", 12'+8" and 40 moves in 4
minutes, one core, matched UCI, `UHO_4060_v4.epd` openings, 256 MB hash / 64 MB
pawn hash. 5.1 was an evaluation release; 5.2 is a search and time-management
release.

### Added

- **Late move pruning**, with a new late-move-reduction scheme — Dorky had no
  move-count pruning at all. The largest single search gain on record.
- **SEE pruning** of captures and quiet moves, **futility pruning**, and
  **ProbCut**.
- **A complete history system** — butterfly, capture and continuation history
  feeding move ordering, reductions, pruning and the quiet SEE threshold, with
  killers scored alongside them. Reverse futility pruning and an "improving"
  signal arrived with it.
- **Stability stop with a savings bank.** When the best move has held for four
  completed iterations, Dorky stops early and banks the unused time for the next
  move that needs it.
- **Obvious moves are played fast** — when no alternative comes within four pawns
  after a quick verification search, the move is played at once.
- **Iteration prediction** — Dorky no longer starts an iteration it cannot
  finish.
- **Drawish material signatures are scaled toward a draw** (a 5.1 known
  limitation).

### Changed

- **The full increment is spent** at long time controls; Dorky used to end games
  holding half its clock.
- **About 7% less time to the same depth**, from node-identical speed work in
  move generation, attack generation and the pawn-hash prefetch.
- **Razoring is off** — measured alone, it was not earning its place.
- The Stonewall king-safety term is removed; tuning had already set it to zero.

### Fixed

- **Syzygy tablebases now work.** Every earlier release integrated them wrongly:
  probes were limited to positions just after a capture or promotion, winning
  scores carried no distance, and the root ranking was discarded. In the
  position that exposed it, 5-man conversions went from 24 plies given away to 2.
- **Root-move races in the parallel search.**
- **A ponder miss no longer throws away the banked time.**
- Mate scores no longer outlive the fifty-move counter through the transposition
  table; root move ordering is no longer disabled in drawn or cursed tablebase
  positions; the root aspiration window no longer widens step by step through
  tablebase scores.
- Quiescence search handles being entered in check, and its delta pruning no
  longer applies when the side to move has a pawn on the seventh rank.
- The final UCI line with tablebases no longer reports a stale bound.
- The panic floor below 3 seconds no longer discards the increment.
- The console no longer stalls a running search while a command is half typed.
- FENs printed with White to move no longer show the move number one too low.

### Known limitations

- `Dorky.ini` still has no comment syntax — a `#` or `;` does not disable a line.
  Delete the line instead.
- **The Linux archive ships no opening book, and `book create` does not work on
  the Linux build.** A `book.bin` is not portable between the two platforms. Linux
  users can use their GUI's book instead.
- **6-man endings with 5-man tables convert slowly** — outside the tables'
  coverage the engine can prefer a slower winning plan.
- **At repeating time controls** (such as 40 moves in 15 minutes) the first moves
  of each session get less time than 5.1 gave them, and some time reaches the
  control unspent; it carries into the next session.
- The Linux build requires glibc 2.38 or newer.
- Book learning is disabled under UCI, because the protocol never reports a
  game result.

---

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
