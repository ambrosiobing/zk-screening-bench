# Lean development status

**Position as of Wednesday 2 December 2026: no development exists.**

| Item | State |
| :--- | :--- |
| `lakefile` | does not exist |
| Lean sources | none |
| Toolchain pin | not chosen |
| `lake build` | never run |
| Continuous integration workflow | not added |
| Theorems stated | none |
| Theorems proved | none |

No commit in this repository has contained a Lean source file. No build log exists.
No claim anywhere in this volume says a proof assistant has checked anything.

An earlier version of this file added that "the repository's checks refuse any sentence
that would say so without a build log behind it." **No such check exists.** Neither
`checks.yml` nor anything under `tools/` scans prose for proof-assistant claims. The
sentence was describing a guard in the predecessor volume's publishing pipeline, which
runs on the authoring machine and is not part of this repository. It is removed rather
than corrected, because a repository claiming a guard it does not have is worse than one
claiming nothing.

## Why it is empty rather than started

The MVP gate for this volume is the embedded verifier and one real energy measurement
on the NUCLEO-H7A3ZI-Q, not the formalisation. Starting a Lean development before the
screening circuit exists would formalise a predicate whose arithmetic form is still
being decided, and the formalisation would then be rewritten rather than extended.

The formalisation is a declared stretch item. It is dropped first if the circuit and
the verifier overrun.

## What changes this file

Any commit that adds a Lean source, chooses a toolchain pin, or produces a build log.
The row changes in the same commit as the thing it describes, not afterwards. See
[README.md](README.md) for the intended shape of the development.
