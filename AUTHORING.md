# Authoring Conventions

## Bench inventory

| Instrument | Role | Capability limit |
| :--- | :--- | :--- |
| Raspberry Pi 4B, `eplepi`, 8 GB, Cortex-A72 | Proof generation and local screening host | PPK2 cannot meter this board; prover energy is not claimed |
| NUCLEO-H7A3ZI-Q, STM32H7A3ZI, 280 MHz Cortex-M7 | Embedded ZK proof verifier | PPK2 meters via UM2408 jumper (IDD header) |
| Nordic Power Profiler Kit II (PPK2) | Current and energy measurement | Source Meter Mode, 100 kS/s, five auto-ranging current ranges; cannot meter the Raspberry Pi |

## What has run on a board

Nothing. No execution has taken place on any board in this volume as of its first
publication. The one exception, if it occurs, will be named here with its date and
the board it ran on.

## Honesty conventions

Every cell in every table either carries:

- A measurement value with the instrument named and the date named, or
- `not measured` with a reason if the limitation is permanent (for example, the PPK2
  cannot meter the Raspberry Pi supply rail).

A dotted line in a figure means absent. A dashed line means modelled. A solid line
means measured. These distinctions are never blurred.

No claim says "planned" or "pending" in a results cell. A planned measurement is an
empty cell or `not measured`. The number goes in when the measurement is taken.

## Two-tree layout

| Tree | Contents | Maintained how |
| :--- | :--- | :--- |
| Private authoring tree (MasterCatalog, local only) | LaTeX section sources, combined PDF, build pipeline, private journal | by hand |
| Public repository (Desktop/zk-screening-bench, GitHub) | Generated Markdown chapters (one file per chapter), hand-maintained framework files, Lean 4, tools | half generated |

The LaTeX sources and any combined document file are never pushed. Only the
individual chapter Markdown files and the hand-maintained framework files are public.

## Generate pipeline

`python prepublish.py` from the private authoring tree runs the full chain: four
pre-compile gates, then `publish.py`, then a second build to a scratch directory
compared byte for byte, then the published-tree checks. It ends with "Safe to
commit" or "Do not commit until the above is fixed."

Stage files by explicit path before handing to the author to push. Never
`git add -A`. The author pushes.

## Attribution

This volume is authored as `ambrosio` with the gmail identity. No session assistant,
no machine name, and no personal name other than the author byline in
`chapters/00-about-this-volume.md` appears anywhere in the repository. The
repository's CI checks enforce this.
