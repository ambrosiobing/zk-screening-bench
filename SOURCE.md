# Source and Provenance

## What has been executed

Nothing has run on a board. As of the first publication of this volume:

- No screening circuit has been compiled to any proof system.
- No Groth16 proof has been generated for any input.
- No proof verifier has been deployed to the NUCLEO-H7A3ZI-Q or any other board.
- No PPK2 measurement has been taken for this application.
- The Lean 4 development under `lean/` has not yet compiled under CI.
- No energy figure in this volume has a numerical value.

Every table cell that would carry a number reads `not measured` and names the
instrument that would fill it. That convention is enforced, not aspirational.

## What this volume builds on

This volume cites
[`embedded-zkmc`](https://github.com/ambrosiobing/embedded-zkmc)
(ambrosiobing/embedded-zkmc) as a methodological predecessor for three things:

1. The zero-knowledge model checking framework (following Berrang, Giacobbe, Swales,
   and Yang, arXiv:2605.00487v2).
2. The Pedersen commitment layer.
3. The bench infrastructure and honesty conventions.

The screening application, the screening circuit, the commitment-layer database
envelope, and the embedded verifier firmware are new to this volume.

## Position relative to prior work

**SecureDNA** (Esvelt group, MIT) is the reference implementation of privacy-
preserving synthesis screening. Its architecture distributes a keyed hazard database
across federated servers and splits customer queries using Shamir secret sharing.
Even its air-gapped benchtop workflow requires an out-of-band physical hardware
token to carry authorization from the external service into the facility. SecureDNA
does not occupy the position this volume addresses.

**IBBIS `commec`** (International Biosecurity and Biosafety Initiative for Science)
provides an open-source, locally installed screening pipeline with no external data
transfer. Its output is an unverified local log. An external auditor cannot
cryptographically verify that screening ran against an accredited database version
without trusting the laboratory's assertion. `commec` does not produce a zero-
knowledge attestation.

**`zkmcu`** provides Groth16 (BN254), BLS12-381, and STARK verifiers on
Cortex-M33 and RISC-V Hazard3 targets. It demonstrates general microcontroller ZK
verification; it does not implement a screening verifier or a biosecurity
attestation scheme. It is the prior art for ZK verification on microcontrollers and
is cited as such.

**`ZPiE`** provides Groth16 verification on ARM11 (Raspberry Pi Zero). It is cited
as prior art for ZK verification on constrained ARM hardware.

This volume's novelty position, after a literature search completed on Wednesday
2 December 2026, is stated as follows. Each claim is given its strongest honest form
and its limitation.

**Claim A: First formal ZK screening attestation specification framed as a model
checking problem.** Prior art partially undermines this. `zkSecureDNA` (Neil Perry,
Stanford, MIT/Apache-2.0) applies SP1 zkVM with a Groth16 wrapper to nucleic acid
screening, and disclaims firstness itself. Its approach is a zkVM execution proof
rather than a hand-designed R1CS circuit; the model-checking framing (committing
inputs before the circuit, proving the predicate under those commitments) is new
here, but the category claim "first ZK screening attestation" cannot be made.

**Claim B: First ZK screening verifier on Cortex-M7.** No contradicting work was
found. This claim is true in a narrow sense: no published work runs a ZK screening
verifier specifically on Cortex-M7. It is also near-tautological in that sense:
Cortex-M7 is specific enough that absence of prior work does not establish
significance. The claim should not appear in a submission without being qualified to
say what property of Cortex-M7 is generalisable (the memory model, the energy
budget, the availability of hardware floating-point and cache) rather than the
platform name alone.

**Claim C: First energy measurement of a ZK verifier for a screening application on
embedded hardware.** This is the strongest claim and the only one that requires a
measurement to be valid. SecureDNA's paper claims firmware embeddability but
publishes no embedded energy figure. `zkSecureDNA` publishes no embedded target.
`zkmcu` measures ZK verification on microcontrollers but not on a screening
application. Once a measurement exists, this claim stands with the qualifier
"screening application" and must name the instrument and date.

**Claim D: First open-source locally executable screening attestation scheme.**
Prior art refutes this. SecureDNA's own paper claims firmware embeddability; its
benchtop workflow uses local hardware even if network-dependent at authorization
time. `commec` is open-source and locally executable, though without ZK attestation.
The correct characterisation is that this volume is the first open-source ZK
attestation layer for a locally executable screening predicate, with the ZK qualifier
being the distinguishing component.

## Policy source

The policy claims in README.md, BROCHURE.md and Chapter 01 are taken from one primary
document, read in full on Wednesday 2 December 2026:

> National Security Technology Memorandum 6 (NSTM-6), *Implementing the National Policy
> for Nucleic Acid Synthesis Screening in Accordance with Executive Order 14292*,
> The White House, 5 November 2026, transmitting the *National Policy for Nucleic Acid
> Synthesis Screening* (November 2026).

Specific provisions relied on, with their location in that document: the two tiers of
Benchtop Equipment behaviour and the definition of Tier 2 bounded offline operation
(section "Screening of Synthesis Performed on Benchtop Equipment"); NIST's tasking to
establish benchtop technical standards including the means for offline synthesis
(Roles and Responsibilities, NIST, item j); the direction that a verified Screener not
retain sequence, order or Customer data beyond assessment necessity (same section, item
c); the manufacturer obligation to maintain tamper-resistant records and synchronise at
least quarterly (Obligations of Manufacturers, item 3); the 50-nucleotide threshold
(Scope and Covered Entities, and the definition of Sequence of Concern); and the
implementation schedule (Table 1).

**What is deliberately not claimed.** An earlier draft of this volume asserted parallel
European regulatory proposals, the contents of ISO 20688-2, and a contemporaneous IBBIS
benchtop landscape report. Those statements were removed because they had not been read
against their sources. The generality of the construction is argued from what it proves
and hides, not from a count of regulators who want it.

## Authoring conventions

Every claim in this volume follows the honesty conventions in AUTHORING.md. A
sentence that says a check ran names the CI run. A sentence that says a measurement
was taken names the instrument and the date. No sentence says "not yet" to describe
a thing the volume plans but has not done; it says "not measured" and names the
instrument.

## License

MIT. See CITATION.cff for citation metadata.
