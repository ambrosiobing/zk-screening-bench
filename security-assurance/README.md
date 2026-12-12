# Security Assurance

This directory records the verification discipline of the volume: what
cryptographic assumptions the construction rests on, what threat model it
operates under, and what verification each claim requires before it can move
from *specified* to *implemented* or *measured*.

The honesty conventions in [AUTHORING.md](../AUTHORING.md) already separate
what has been demonstrated, specified, and hypothesized. The documents here
extend that separation to the security properties themselves, so that a
reviewer can audit each assumption and each control independently.

## Documents

| Document | Status | Scope |
| :--- | :--- | :--- |
| [CRYPTOGRAPHIC_ASSUMPTIONS.md](CRYPTOGRAPHIC_ASSUMPTIONS.md) | Present | Every cryptographic hardness assumption and trust assumption the construction carries |
| [THREAT_MODEL.md](THREAT_MODEL.md) | Present | The adversary model, the attack surface, and the properties the construction does and does not deliver |
| [VERIFICATION_POLICY.md](VERIFICATION_POLICY.md) | Present | The verification layers, the tooling each layer requires, and the criterion for calling a layer implemented |
| CRATE_AND_LICENSE_AUDIT.md | Created when the first Cargo.toml is committed | Dependency provenance, pinning, and audit policy for every external crate and library |
| FIRMWARE_PROVENANCE.md | Created when the first firmware binary is built | Reproducible build requirements, artifact hashes, and toolchain pinning |
| MEASUREMENT_PROTOCOL.md | Created when the first PPK2 session runs | Hardware-in-the-loop acceptance criteria, PPK2 measurement provenance, and independent proof acceptance and rejection tests |

The three deferred documents will be written alongside the artifact each one
governs.
