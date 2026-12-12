# Threat Model

This document consolidates the adversary model that the chapters develop in
context and extends it to cover the development and verification process
itself. The [README](../README.md) carries a summary of the
application-level threat model; this is the full version.

## 1. Application-Level Adversary

In most uses of zero knowledge the prover wants something from the verifier
and the verifier doubts the prover. Here the prover is the instrument's own
operator, who in the threatening case is the party the regime exists to
constrain. That inversion bounds what the scheme can deliver.

**The cheapest attack needs no cryptography.** The operator queues a benign
50-nucleotide window, lets the instrument screen, commit to, log and attest
it, and then synthesizes what they actually wanted, because nothing in the
attestation triple references the chemistry. Against an operator willing to
do that, the attestation provides no assurance. Chapter 01 develops this in
full.

**What the construction does and does not deliver:**

| Property | Definition | Delivered by this construction? |
| :--- | :--- | :--- |
| **Soundness** | No efficient prover can produce an accepting proof for a false statement except with negligible probability | Yes, under the Groth16 GGM+RO model and honest setup (see [CRYPTOGRAPHIC_ASSUMPTIONS.md](CRYPTOGRAPHIC_ASSUMPTIONS.md), assumptions 2 and 4) |
| **Privacy** | The verifier learns neither the query sequence nor the database from the commitments or the proof | Yes, under the perfectly hiding Pedersen scheme (assumption 6) |
| **Integrity** | The attestation is bound to the screening order actually run, via an authenticated tamper-resistant log | Not by itself. Requires a trusted component that generates the log and protects it against later alteration. Where no such component is present, the integrity claim does not hold |
| **Enforcement** | Synthesis cannot physically proceed unless a valid, fresh attestation is present | No. Would require a secure element gating the synthesis actuator, which this volume does not specify |

A sound proof system is necessary for soundness and establishes neither
integrity nor enforcement by itself. Only when all three of soundness,
privacy, and integrity hold does the design become a compact, independently
checkable record that a screening predicate was evaluated on committed
inputs.

## 2. Verification Process Integrity

The verification discipline documented in
[VERIFICATION_POLICY.md](VERIFICATION_POLICY.md) treats the development
process itself as an attack surface with five layers: source integrity,
dependency provenance, cryptographic correctness, formal specification, and
build and hardware validation. Each is described in that document with its
tooling, its criterion for being called implemented, and its current status.

**Source integrity.** Every source file that enters the published tree or the
firmware binary must be auditable against its specification. Static analysis
checks for memory safety violations, unsafe operations, and incorrect error
handling. No source code exists yet; the layer is specified, not enforced.

**Dependency provenance.** Every external crate and library carries a known
vulnerability surface. As of Friday 12 December 2026, no dependency manifest
exists in this repository because no code exists.

**Cryptographic correctness.** The cryptographic implementation must be
verified independently of the proof system's own output. Property-based
tests with independent test vectors (not produced by the same library that
implements the scheme) check that commitment openings, proof generation, and
verification behave correctly, including adversarial edge cases. A passing
test suite is evidence for the tested cases; it is not a proof of
cryptographic soundness (see
[CRYPTOGRAPHIC_ASSUMPTIONS.md](CRYPTOGRAPHIC_ASSUMPTIONS.md), assumption 2).

**Formal specification.** The Lean 4 development under `lean/` is intended
to formalize the screening predicate and the commitment-layer invariants. A
successful Lean build establishes that the formalisation type-checks, not
that the formalisation correctly captures the intended system. That
distinction is recorded in [lean/STATUS.md](../lean/STATUS.md).

**Build and hardware chain.** The firmware binary that runs on the Cortex-M7
must correspond to the reviewed source. Reproducible builds, pinned
toolchains, firmware artifact hashes, and a software bill of materials
(SBOM) establish that correspondence. On the hardware side, independent
proof acceptance and rejection tests on the physical board verify that the
verifier accepts valid proofs and rejects invalid ones. PPK2 measurement
provenance records which instrument, which firmware build, and which date
produced each energy figure.

## 3. Repository and Supply-Chain Surface

The published tree is guarded by CI checks
([.github/workflows/checks.yml](../.github/workflows/checks.yml)) that
enforce structural invariants: no authoring source committed, no PDF or
HTML, no journal or correspondence, no sequence data, file-type allowlisting,
size ceilings, relative-link resolution, and attribution scanning over the
tree and the full git history.

These guards are structural, not semantic. They verify the shape of the
repository, not the correctness of its content. The semantic verification
layers described in section 2 and in
[VERIFICATION_POLICY.md](VERIFICATION_POLICY.md) are what check the content
itself.

When the repository carries source code and CI workflows beyond the current
structural guards, additional repository-integrity checks (secret scanning,
workflow-level security analysis, supply-chain scoring) will be added to CI.

---

[Security Assurance index](README.md)
