# Lean 4 formalisation

## What this directory is for

The screening predicate and its soundness condition, stated formally enough that a
kernel checks them rather than a reader taking the prose on trust.

The target statement is the soundness of the attestation: if an attestation
$(C_{\mathrm{seq}}, C_{\mathrm{db}}, \pi)$ verifies, then there exist openings of both
commitments on which the screening predicate evaluated to the claimed outcome. The
useful form of that theorem is one whose statement does not mention the prover at all,
so that an adversarial or faulty prover costs completeness and never soundness.

## What exists here now

**No Lean development exists in this directory yet.** There is no `lakefile`, no
`.lean` source, and no build. [STATUS.md](STATUS.md) records that state and is the
file to read for the current position.

This is stated plainly rather than left to be inferred from an empty directory,
because an empty directory with a README describing an intention reads, to a hurried
visitor, as a development that merely failed to load.

## The intended shape

When it is written, the development follows the same constraints as the Lean work in
[`embedded-zkmc`](https://github.com/ambrosiobing/embedded-zkmc):

- Pinned to a named toolchain, not a floating `stable`.
- No Mathlib dependency unless a specific theorem forces it, and if one does, the
  commit that takes the dependency says which theorem forced it.
- No placeholder proof in any position. The workflow refuses a placeholder and proves
  that refusal against a planted positive first, because a check that cannot fail is
  not a check.

## What a green build would and would not establish

A kernel accepting every line establishes that the proofs elaborate. It does not
establish that the theorems say anything useful: a theorem can compile and prove
nothing by taking the content of its conclusion as a hypothesis, which is a defect
that occurred once in the predecessor volume and was caught by review rather than by
the build. A green build is a check on form and not on meaning.
