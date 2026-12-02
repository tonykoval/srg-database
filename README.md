# SRG Library

The **[SRG Library](library.html)** (https://tonykoval.github.io/srg-database/) covers every parameter set of
A. E. Brouwer's table of strongly regular graphs up to v = 1300: status, comments and references from Brouwer's table,
known graphs with the source of every count (Brouwer, Spence, Ihringer, the literature, public repositories, deposits),
constructions, nonexistence reasons, published deposits, references and download links. Third-party data are linked,
never rehosted.

Pages: [library.html](library.html) (overview, map and table), [families.html](families.html),
[stats.html](stats.html), [references.html](references.html), [downloads.html](downloads.html),
[about.html](about.html). `index.html` redirects to `library.html`.

The earlier v ≤ 100 table (May 2026) and the page on automorphisms of order 3 were removed from the site on
2 Dec 2026; they are in the git history of this repository.

## Contents

- `library.html` and the pages above, `assets/` (shared CSS / JS), `data/library/` (the Library's data, rebuilt by
  `build_library.py`; curated inputs in `data/library/sources/`).
- `build_library.py` — rebuilds `data/library/` (standard library only):
  `MSYS_NO_PATHCONV=1 wsl python3 -I /mnt/c/Users/akova/IdeaProjects/srg-database/build_library.py`, then
  `tools/validate_library.py [--online]`.
- [`catalogs/`](catalogs/) — graphs constructed in May 2026 by cascading Godsil–McKay switching for
  (50,21,8,9), (49,24,11,12) and (57,24,11,9), graph6. **Correction of 7 Nov 2026:** the (57,24,11,9) graphs are not
  new — all are block graphs of Steiner triple systems S(2,3,19), classified by Kaski and Östergård (Math. Comp. 73
  (2004), doi:10.1090/S0025-5718-04-01626-6); the (49,24,11,12) count is 535,728.
- [`paper/`](paper/) and [`docs/`](docs/) — the May 2026 draft on the switching construction and its notes (the
  novelty argument for (57,24,11,9) is withdrawn, see the correction above).

## Provenance

Source of truth for the parameter table:
[A. E. Brouwer, *Parameters of strongly regular graphs*](https://aeb.win.tue.nl/graphs/srg/). Method and tooling of
the author's own results live in the [orbit-gen](https://github.com/tonykoval/orbit-gen) repository.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
