# Verification Policy

## Principle

No claim in this volume rests on trust in any single implementation,
library, or toolchain. Every claim that carries a security, correctness, or
performance assertion must have independently checkable evidence: a test, a
proof, a measurement record, or a reproducible build that a third party can
verify without relying on the same toolchain that produced the claim.

## Verification Layers

Five layers, each naming the property it checks, the tooling it requires,
and the criterion for calling the layer *implemented* rather than
*specified*. As of Friday 12 December 2026, no layer is implemented because
no compilable artifact exists.

### Layer 1: Source Integrity

| Field | Value |
| :--- | :--- |
| **Property** | Every source file is free of memory safety violations, unsafe operations, and incorrect error handling |
| **Tooling** | Semgrep with security-focused rulesets; CodeQL where language support exists |
| **Criterion for implemented** | CI runs the analysis on every pull request and blocks merge on any finding above informational severity |
| **Current status** | Specified. No source code exists in this repository |

### Layer 2: Dependency Provenance

| Field | Value |
| :--- | :--- |
| **Property** | Every external dependency is pinned, audited for known vulnerabilities, and licensed compatibly |
| **Tooling** | OSV-Scanner (known vulnerability database); cargo-audit (Rust advisory database); cargo-deny (license and source policy) |
| **Criterion for implemented** | CI runs all three on every pull request; a Cargo.lock is committed and reviewed; no dependency with an open advisory is merged without a documented exception |
| **Current status** | Specified. No dependency manifest exists |

### Layer 3: Cryptographic Correctness

| Field | Value |
| :--- | :--- |
| **Property** | The commitment scheme, the proof generation, and the verification behave correctly on known inputs, including adversarial edge cases |
| **Tooling** | Property-based tests with independent test vectors; Miri for unsafe Rust verification; independent cryptographic review (not by the author of the implementation) |
| **Criterion for implemented** | A test suite exists that exercises every public interface with vectors drawn from an independent source (a reference implementation, a published test set, or a hand-computed example); an independent reviewer has signed off on the cryptographic design |
| **Current status** | Specified. The cryptographic assumptions are documented in [CRYPTOGRAPHIC_ASSUMPTIONS.md](CRYPTOGRAPHIC_ASSUMPTIONS.md) |

### Layer 4: Formal Specification

| Field | Value |
| :--- | :--- |
| **Property** | The screening predicate and the commitment-layer invariants are formalized in Lean 4 and the formalisation type-checks |
| **Tooling** | Lean 4 with Mathlib; CI builds the Lean project on every push |
| **Criterion for implemented** | The Lean project compiles under CI, and the theorems stated correspond to the properties claimed in the chapters, reviewed by a second reader |
| **Current status** | Specified. [lean/STATUS.md](../lean/STATUS.md) records that no development exists |

### Layer 5: Build and Hardware Validation

| Field | Value |
| :--- | :--- |
| **Property** | The firmware binary corresponds to the reviewed source; the verifier accepts valid proofs and rejects invalid ones on the physical board; energy figures are measured, not derived |
| **Tooling** | Pinned compiler and toolchain (version-locked in CI); reproducible build checks (two independent builds produce the same binary hash); firmware artifact hashes committed alongside each release; PPK2 measurement with named instrument and date |
| **Criterion for implemented** | A firmware binary exists whose hash matches a reproducible build from the committed source; the board passes independent acceptance tests (valid proof accepted, invalid proof rejected, truncated proof rejected); at least one energy figure has a PPK2 measurement record |
| **Current status** | Specified. No firmware binary exists. No PPK2 measurement has been taken for this application |

## CI Stages

When source code and dependencies exist, the CI pipeline will add stages
that mirror the layers above. The existing structural checks (file-type
allowlist, link resolution, attribution scan) remain and run first; the
new stages follow in dependency order, so a vulnerability advisory does
not reach the formal verification stage, and a formal verification failure
does not reach the build.

---

[Security Assurance index](README.md)
