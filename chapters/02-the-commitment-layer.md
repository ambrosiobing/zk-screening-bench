# Chapter 2. The Commitment Layer

> **Topic:** Cryptography

## The Commitment Layer

## Role in Embedded Screening Attestation

Before any screening proof is generated, both private inputs-the query sequence $`\mathrm{seq}`$ and the local hazard database $`\mathrm{db}`$-must be bound to public, hiding commitments. Without this step, a prover could swap either input after observing a challenge, or claim to have screened against an accredited database while silently substituting an empty set.

The commitment layer enforces two protocol invariants:

1. **Pre-synthesis binding:** The synthesizer commits to $`\mathrm{seq}`$ and records $`C_{\mathrm{seq}}`$ in an append-only local log *before* the screening proof $`\pi`$ is generated.
2. **Database accreditation binding:** The laboratory commits to its local copy of the hazard database as $`C_{\mathrm{db}}`$, which an external auditor can match against a published commitment for an accredited database release.

Neither $`\mathrm{seq}`$ nor $`\mathrm{db}`$ is ever revealed by these commitments. The proof layer (Chapter 03) takes $`(C_{\mathrm{seq}}, C_{\mathrm{db}})`$ as public inputs and proves that the screening predicate holds on valid openings of both.

## Pedersen Commitment Scheme

Consistent with the commitment infrastructure in `embedded-zkmc` (Chapter z02) \[[1](#references)\], we use Pedersen commitments over a prime-order group $`\mathbb{G}`$ of order $`q`$ in which the discrete logarithm problem is hard, with independent public generators $`G, H \in \mathbb{G}`$ whose discrete logarithm relation $`\log_G H`$ is unknown.

For a scalar message $`m \in \mathbb{F}_q`$ and uniformly sampled blinding factor $`r \xleftarrow{\$} \mathbb{F}_q`$, the commitment is:

```math
\mathrm{Commit}(m, r) = m \cdot G + r \cdot H \in \mathbb{G}.
```

For a vector of $`n`$ field elements $`\mathbf{m} = (m_1, \dots, m_n) \in \mathbb{F}_q^n`$ and independent public generators $`G_1, \dots, G_n, H \in \mathbb{G}`$, the vector Pedersen commitment is:

```math
\mathrm{Commit}(\mathbf{m}, r) = \sum_{i=1}^{n} m_i \cdot G_i + r \cdot H \in \mathbb{G}.
```

**Security properties.**

- **Perfectly hiding:** For any $`m \in \mathbb{F}_q`$, a uniformly random $`r \in \mathbb{F}_q`$ distributes $`\mathrm{Commit}(m, r)`$ uniformly over $`\mathbb{G}`$. Even an unbounded auditor learns nothing about $`m`$ from the commitment alone.
- **Computationally binding:** Finding $`(m, r) \neq (m', r')`$ such that $`\mathrm{Commit}(m, r) = \mathrm{Commit}(m', r')`$ yields $`\log_G H = (m - m')(r' - r)^{-1} \bmod q`$, violating the discrete logarithm assumption.
- **Additively homomorphic:** $`\mathrm{Commit}(m_1, r_1) + \mathrm{Commit}(m_2, r_2) = \mathrm{Commit}(m_1 + m_2, r_1 + r_2)`$, which allows linear relations over committed values to be checked directly inside or alongside the arithmetic circuit.

## Encoding Sequences and Database Releases

**Query $`k`$-mer encoding ($`C_{\mathrm{seq}}`$).** In the minimum viable circuit (Chapter 03), a query is a single $`k`$-mer encoded as a field element $`x`$ via standard 2-bit base packing ($`\mathrm{A} \mapsto 00`$, $`\mathrm{C} \mapsto 01`$, $`\mathrm{G} \mapsto 10`$, $`\mathrm{T} \mapsto 11`$).

**The bound is the scalar order, not the base field, and an earlier draft had this wrong.** That draft claimed any $`k \le 126`$ fits, on the basis that $`252`$ bits sit inside a $`255`$-bit field. The $`255`$-bit figure is the *base* field of the embedded curve. A value that enters a Pedersen commitment as a scalar multiplier is reduced modulo the curve's *subgroup* order $`\ell`$, and for Jubjub $`\ell \approx 2^{252}`$. A $`252`$-bit packing can therefore exceed $`\ell`$, and two distinct $`k`$-mers whose packings differ by $`\ell`$ reduce to the same scalar and commit identically, which breaks binding at exactly the point the scheme relies on it.

The correct statement is $`k \le 125`$, giving at most $`250`$ bits, which is below $`\ell`$ for every input. Any $`k`$ beyond that needs either a second limb or a collision-resistant hash to the scalar field, and the circuit cost of both is real and is not in the figures of Chapter 03.

The threshold that screening practice uses sits well inside the corrected bound. The 2026 National Policy defines a Sequence of Concern as a nucleotide sequence of 50 *pairs* or more and scopes screening to orders of 50 or more nucleotides, consistent with the baseline recommended in the 2023 HHS Screening Framework Guidance. A 50-base window packs into $`100`$ bits, far below $`\ell`$, and needs no multi-limb decomposition.

**Zero is a legal $`k`$-mer, so zero cannot be the padding value.** Under this encoding the all-adenine window packs to the field element $`0`$. A hazard vector padded with zeros in its unused slots therefore contains an entry equal to a legitimate query, and an all-adenine window would be reported $`\mathrm{FLAGGED}`$ against a set that does not contain it. Padding must use a sentinel outside the image of the encoding, which means either reserving a value above $`4^{k}`$ or carrying the window length alongside the packed bases so that a padded slot is distinguishable by construction. The MVP circuit assumes a fully populated vector and must say so rather than silently depending on it.

The synthesizer samples $`r_{\mathrm{seq}} \xleftarrow{\$} \mathbb{F}_q`$ and publishes:

```math
C_{\mathrm{seq}} = \mathrm{Commit}(x, r_{\mathrm{seq}}).
```

**Hazard database commitment ($`C_{\mathrm{db}}`$).** As of December 2026 no standardized cryptographic commitment format for third-party local hazard database releases has been identified: neither SecureDNA nor IBBIS publishes one, and the 2026 National Policy does not prescribe one, though it does direct NIST to establish the technical standards governing Benchtop Equipment. To remain self-contained for the MVP while staying compatible with whatever release tagging a future standard adopts, we define a minimal versioned commitment envelope:

```math
\mathrm{Env}_{\mathrm{db}} = (\texttt{version\_id},\; C_{\mathrm{db}}),
```

where `version_id` is an ASCII release identifier encoding the release version and its validity window, and $`C_{\mathrm{db}}`$ is the Pedersen commitment to the database representation. The envelope is deliberately thin: it carries the version and the commitment and nothing else, so that adopting an external release-tag convention later is a change of what fills `version_id` rather than a change of the attestation interface.

|  |  |  |
| --- | --- | --- |
| **Scale** | **Committed Value** | **Role in This Volume** |
| MVP (Chapter 03) | Small vector of $`n`$ packed $`k`$-mers $`\mathbf{d} = (d_1, \dots, d_n)`$ | Direct vector Pedersen commitment |
| Full-scale (future) | Root $`\rho \in \mathbb{F}_q`$ of a ZK-friendly Merkle tree over $`\mathrm{db}`$ | Scalar Pedersen commitment $`\mathrm{Commit}(\rho, r_{\mathrm{db}})`$ |

Separating the outer envelope $`(\texttt{version\_id}, C_{\mathrm{db}})`$ from the internal database structure means the attestation interface $`(C_{\mathrm{seq}}, C_{\mathrm{db}}, \pi)`$ does not change when scaling from the MVP's fixed-size $`k`$-mer set to a Merkle-accumulated hazard database.

## Pre-Proof Logging Protocol

A single screening run executes in three sequential phases:

1. **Database registration (once per release):** The accrediting body or laboratory computes $`C_{\mathrm{db}} = \mathrm{Commit}(\mathrm{db}, r_{\mathrm{db}})`$ and publishes $`\mathrm{Env}_{\mathrm{db}} = (\texttt{version\_id}, C_{\mathrm{db}})`$.
2. **Query commitment (per synthesis order):** Prior to screening, the synthesizer samples fresh randomness $`r_{\mathrm{seq}} \xleftarrow{\$} \mathbb{F}_q`$, computes $`C_{\mathrm{seq}} = \mathrm{Commit}(\mathrm{seq}, r_{\mathrm{seq}})`$, and appends $`(t, \texttt{version\_id}, C_{\mathrm{seq}})`$ to the local audit log, where $`t`$ is a monotonic sequence counter or timestamp.
3. **Proof generation and attestation:** The local prover executes the screening circuit (Chapter 03) on private witness $`(\mathrm{seq}, r_{\mathrm{seq}}, \mathrm{db}, r_{\mathrm{db}})`$ and public inputs $`(C_{\mathrm{seq}}, C_{\mathrm{db}})`$, outputting the attestation triple $`(C_{\mathrm{seq}}, C_{\mathrm{db}}, \pi)`$.

**Reconciliation after offline operation.** The log this protocol accumulates is what an offline device presents when it is next reachable. Two distinct cadences in the 2026 National Policy bear on it, and they are not the same requirement:

- **On restoration of connectivity.** For Tier 2 bounded offline operation, NIST is to specify “the records the equipment shall retain and later reconcile with the Manufacturer or a verified Screener on restoration of connectivity.” Reconciliation is therefore triggered by reconnection, not by the calendar.
- **At least quarterly.** Separately, and as an obligation on Manufacturers rather than a definition of Tier 2, equipment must be capable of maintaining tamper-resistant records of authorization issued, requests declined, and synthesis performed, and must “synchronize those records and screening software on at least a quarterly basis, or more frequently, as necessary.”

An attestation log suits both because each entry is self-contained: the triple $`(C_{\mathrm{seq}}, C_{\mathrm{db}}, \pi)`$ for a run is checkable on its own, in any order, at any later time, by any party holding the verification key and the published database commitment. Reconciliation of $`m`$ offline runs is $`m`$ independent verifications and needs no interactive session with the device, no replay of the screening computation, and no disclosure of any queried sequence. The Policy's own data-minimisation direction, that a verified Screener not retain sequence or order data beyond what the assessment requires, is then satisfied structurally: there is nothing in the reconciled record to retain.

## Implementation Boundaries

- **Randomness hygiene:** Reusing $`r_{\mathrm{seq}}`$ across two identical queries produces identical commitments $`C_{\mathrm{seq}}`$, leaking query equality to an auditor. Fresh $`r_{\mathrm{seq}}`$ must be drawn from a hardware or OS CSPRNG for every synthesis order.
- **No generator trapdoor:** The generators $`G, H`$ (and $`G_1, \dots, G_n`$) must be derived via a transparent hash-to-curve procedure from a fixed domain-separation tag so that no party knows any discrete logarithm relation among them.
- **Measurement status:** Commitment generation runs on the host or Raspberry Pi 4B (`eplepi`). Prover-side commitment latency and energy are `not measured` on the PPK2 bench and are excluded from the Cortex-M7 verifier energy figures in Chapter 05.

## Pitfalls

- **The 255-bit base field mistaken for the bound on the packing**. A value entering a Pedersen commitment as a scalar multiplier is reduced modulo the curve's subgroup order $`\ell`$, and for Jubjub $`\ell \approx 2^{252}`$ rather than $`2^{255}`$. An earlier draft therefore claimed $`k \le 126`$, under which two distinct $`k`$-mers whose packings differ by $`\ell`$ commit identically and binding fails at exactly the point the scheme relies on it. The corrected bound is $`k \le 125`$, and the question that catches the error is which field a number is reduced in, not which field the curve is defined over.
- **Zero used as the padding value in the hazard vector**. Under 2-bit base packing the all-adenine window encodes to the field element $`0`$, so a vector padded with zeros carries an entry equal to a legitimate query and an all-adenine window is reported $`\mathrm{FLAGGED}`$ against a set that does not contain it. Padding needs a sentinel outside the image of the encoding, or the window length carried alongside the packed bases so that a padded slot is distinguishable by construction, and the MVP circuit assumes a fully populated vector and has to say so rather than depend on it silently.
- **A blinding factor reused across two identical queries**. The commitments are then identical, which tells an auditor that two queries were the same without telling them what either was, and the hiding property was meant to cover exactly that. Fresh $`r_{\mathrm{seq}}`$ from a hardware or operating-system CSPRNG for every synthesis order is the requirement, and repeated $`C_{\mathrm{seq}}`$ values in the audit log are what expose a generator that is not delivering it.
- **Generators produced by an opaque procedure**. Binding rests on no party knowing a discrete logarithm relation among $`G`$, $`H`$ and $`G_1, \dots, G_n`$, and a party who chose those points by any route other than a transparent hash-to-curve from a fixed domain-separation tag may know one. The check is a published derivation procedure that a third party can rerun to the same points; a published list of points is not the same thing.
- **The two record cadences in the Policy conflated into one duty**. Reconciliation of Tier 2 records is triggered by restoration of connectivity, while the at-least-quarterly synchronisation of records and screening software is a separate obligation on Manufacturers and no part of the definition of Tier 2. A design that satisfies the calendar cadence has not thereby satisfied the reconnection trigger.
- **Commitment cost read into the verifier energy figures**. Commitment generation runs on the host or the Raspberry Pi 4B, whose supply rail the PPK2 cannot meter, so prover-side commitment latency and energy are `not measured` and are excluded from every Cortex-M7 figure in Chapter 05 rather than folded into it.

<a id="references"></a>

## References

1. J. A. Pagaran. Embedded zero-knowledge model checking. <https://github.com/ambrosiobing/embedded-zkmc>, Wednesday 2 December 2026.

---

[Previous](01-the-screening-problem.md) &nbsp;&nbsp;|&nbsp;&nbsp; [Contents](../CONTENTS.md) &nbsp;&nbsp;|&nbsp;&nbsp; [Next](03-the-screening-circuit.md)
