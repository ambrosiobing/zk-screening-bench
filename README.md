# zk-screening-bench

**Embedded screening attestation for nucleic acid synthesis: local execution,
sequence privacy, and zero-knowledge verifiability on microcontroller hardware.**

## Status

Nothing in this volume has run on a board. This table separates what has been
demonstrated from what has been specified and what is still hypothesized, so the state
of the work is unambiguous before the thesis is read.

| Layer | State | What that means here |
| :--- | :--- | :--- |
| **Demonstrated** | nothing executed | No circuit compiled, no proof generated, no verifier deployed, no PPK2 measurement taken. Every energy and timing cell reads `not measured`. See [SOURCE.md](SOURCE.md). |
| **Specified** | designed on paper, reviewable | The screening predicate, the Pedersen commitment and logging protocol, the R1CS screening circuit, and the Cortex-M7 verifier interface are described precisely enough to review for soundness. The cryptographic screening and verification pipeline has not been implemented as a runnable, end-to-end system. |
| **Hypothesized** | expected, unverified | That a `no_std` BLS12-381 pairing verifier fits the STM32H7A3ZI at all, which Chapter 04 names as the open risk of the minimum viable release; and that the prover draws two to three orders of magnitude more energy per proof than the verifier, the prior Chapter 05 records before any measurement. Each is a prior stated so it can be wrong in public, not a result. |

This is a specification published while the standard it speaks to is still open, not a
benchmark. The United States' 2026 National Policy for Nucleic Acid Synthesis Screening
(NSTM-6, 5 November 2026) makes the question timely by naming the category; NIST's
technical standards and evaluation protocols are scheduled for issuance by day 90
(approximately 3 February 2027), and the Policy prescribes neither zero knowledge nor
this construction. Relevance to a regulatory question is not compliance with a standard:
nothing here has been solicited, verified, or endorsed by any authority, and the
technical standard against which such verification would occur has not yet been issued.

## Thesis

Nucleic acid synthesis screening has to satisfy three demands at once: keep the
queried sequence and the hazard database private, run locally when the network is
absent or untrusted, and convince an independent auditor that screening actually
happened against an accredited database release. Existing open-source architectures
achieve at most two.

- **Federated cloud screening (SecureDNA)** preserves sequence privacy and
  provides cryptographic authorization, but requires network connectivity or an
  out-of-band physical token from a centralized service.
- **Local open-source screening (IBBIS `commec`)** runs entirely on-premise with
  no external data transfer, but outputs unverified local logs that an external
  auditor cannot cryptographically validate without inspecting raw sequences or
  taking the operator's word for it.

`zk-screening-bench` investigates whether that gap can be closed by **embedded
screening attestation**. A local prover evaluates the screening predicate against a
committed database version and outputs an attestation triple
$(C_{\mathrm{seq}}, C_{\mathrm{db}}, \pi)$. An independent verifier checks that the
predicate ran faithfully on committed inputs without learning the query sequence or
the database contents.

The question is open in a specific way. The minimum viable predicate decides exact
equality of a packed sequence window against a committed set, which is **materially
weaker** than what operational screening pipelines such as `commec` and SecureDNA decide.
Operational screening systems use substantially richer sequence-analysis methods,
potentially including alignment, homology assessment, mismatch tolerance and
reverse-complement handling, so an exact-match predicate may fail to identify sequence
variations that more sophisticated screening methods are designed to assess, from a
single base substitution or a synonymous codon change to a reading-frame shift. Chapter
01 states this in full. What this volume specifies is the cryptographic attestation layer
around a screening predicate; the adequacy of the predicate itself is a separate axis it
does not claim to have closed.

The construction is deliberately **domain-neutral**. It assumes a screening
predicate, a committed database release, and a party who must be convinced; it
assumes nothing about who that party is or what obliges them. That shape occurs in
proprietary research where the sequence is the asset, in academic core facilities
screening for many groups, in consortia with no common trusted server, and wherever
raw sequence data cannot cross an organisational or national boundary. The primitive
is general because of what it proves and what it hides, not because any particular
number of regulators have asked for it.

**Note on air-gapped and field laboratory settings.** NSTM-6 Tier 2 is a bounded
offline grace window gated on screening software currency, not a regime for
permanently disconnected or field-deployed equipment. The Policy text states that a
unit absent software currency does not synthesize; air-gapped and field-laboratory
settings that cannot receive software updates are excluded from Tier 2 by the
definition of its trigger condition. Whether the primitive specified here is useful
in those settings for purposes outside NSTM-6 compliance is a separate question that
this volume does not answer.

This volume builds directly on the zero-knowledge model checking framework
developed in
[`embedded-zkmc`](https://github.com/ambrosiobing/embedded-zkmc).

## Threat model: who the adversary is

In most uses of zero knowledge the prover wants something from the verifier and the
verifier doubts the prover. Here the prover is the instrument's own operator, who in the
threatening case is the party the regime exists to constrain. That inversion bounds what
the scheme can deliver.

The cheapest attack needs no cryptography. The operator queues a benign 50-nucleotide
window, lets the instrument screen, commit to, log and attest it, and then synthesizes
what they actually wanted, because nothing in the attestation triple references the
chemistry. Against an operator willing to do that, the attestation provides no assurance.

It follows that the Policy's formula, that screening is "enforced by the equipment
itself," is **not** delivered by this construction alone. Enforcement would require a
component with a property this construction does not supply: that synthesis cannot
physically proceed unless a valid, fresh attestation is present. A secure element that
gates the synthesis actuator and signs the device identity, a monotonic counter, the
commitment and the outcome is one way such a property could be realized. This volume
specifies the attestation such a component would carry; it does not specify the
component, and it does not claim enforcement.

Against a **cooperative** operator, one who intends to comply and needs to demonstrate it,
the design could provide a useful audit layer, but only as a property of the whole
construction, and three distinct properties should not be run together. **Soundness** is a
property of the proof system relative to the formally specified relation: no efficient
prover can produce an accepting proof for a false statement except with negligible
probability. This does not by itself establish that the relation faithfully models the
intended screening computation or that the physical instrument executed it. **Privacy** is
a property of the whole protocol, including the commitment scheme and the choice of public
inputs: that the verifier learns neither the query sequence nor the database. **Integrity**
is the binding of the screening order, the logging, and the attestation to one another, and
it presupposes more than a sound proof: an authenticated, tamper-resistant log and a
cryptographic binding of the proof to the concrete order screened, so that the attestation
refers to the order actually run rather than to a substitute. That tamper-resistant log is
itself a trust assumption, not a property the proof supplies: it presupposes a trusted
component that generates the log and protects it against later alteration, and where no
such component is present the integrity claim does not hold. A sound proof system is
necessary for the first and establishes neither of the other two by itself; logging alone,
in particular, supports integrity only when it is authenticated and bound, and never
establishes soundness. Only when all three hold does the design become a compact,
independently checkable record that a screening predicate was evaluated on committed
inputs. Against an **adversarial** operator it is not a safeguard, and no cryptographic
strength changes that, because the gap is between the proof and the chemistry rather than
inside the proof. Chapter 01 develops this, including why hiding must stop at the CLEAR
branch so that Flagged Orders remain reportable; the **Scope and Exclusions** section below
states the same boundaries as standing limits rather than replacing them.

The full threat model, extended to cover the development and verification
process, is in
[security-assurance/THREAT_MODEL.md](security-assurance/THREAT_MODEL.md).
The cryptographic assumptions on which the construction rests are catalogued
in
[security-assurance/CRYPTOGRAPHIC_ASSUMPTIONS.md](security-assurance/CRYPTOGRAPHIC_ASSUMPTIONS.md),
and the verification discipline that governs every layer from source
integrity through hardware validation is in
[security-assurance/VERIFICATION_POLICY.md](security-assurance/VERIFICATION_POLICY.md).

## Why Now

The gap this volume addresses is named, as a category requiring a technical standard,
in current United States policy.

On **5 November 2026** the White House issued National Security Technology Memorandum
6 (NSTM-6), transmitting the *National Policy for Nucleic Acid Synthesis Screening*
pursuant to Executive Order 14292. For benchtop devices the Policy moves the control
point from the order to the equipment, and sets out two tiers of equipment behaviour:

- **Tier 1, Networked Authorization.** The default: a unit in communication with a
  verified Screener synthesizes only against a valid authorization.
- **Tier 2, Bounded offline operation.** A unit that cannot reach a Screener does not
  synthesize, *"except to the limited extent in which NIST verification can be used to
  assure bounded offline operation as adherent to published standards."* Where NIST
  verifies such operation it specifies the technical means, the bounded limits, and
  **the records the equipment shall retain and later reconcile** on restoration of
  connectivity.

Two further provisions matter here. NIST is tasked to *"establish the technical
standards governing Benchtop Equipment, specifically the conditions and technical
means by which synthesis may proceed offline."* And NIST is directed to require that
*"a verified Screener not retain the sequence, order, or Customer data submitted to it
beyond what is necessary to perform the assessment."*

The Policy's own schedule puts the Benchtop Equipment standard at **day 90** and the
obligation on customers to procure only compliant equipment at **day 340**:

| Implementation step | Date | Day |
| :--- | :--- | ---: |
| Release of the Policy | 5 November 2026 | 0 |
| NIST issues Screening and Benchtop Equipment standards | 3 February 2027 | 90 |
| NIST begins verifying Screeners | 13 February 2027 | 100 |
| HHS publishes initial list of Adherent Suppliers | 14 April 2027 | 160 |
| Customers procure all nucleic acids through Adherent Suppliers | 13 July 2027 | 250 |
| Customers procure all Benchtop Equipment through Adherent Suppliers | 11 October 2027 | 340 |

Calendar dates are computed from the stated release date and are this volume's
arithmetic, not the Policy's own text, which gives day numbers.

A device claiming Tier 2 operation needs records that reconcile on reconnection, under
a regime that also requires sequence data not be retained beyond necessity. An
attestation that is succinct, independently checkable, and reveals neither the queried
sequence nor the hazard database answers both at once, and does so by construction
rather than by undertaking.

### How the Policy's requirements map onto this architecture

| Policy requirement | General requirement it instantiates | Realisation here |
| :--- | :--- | :--- |
| Tier 2 bounded offline operation: records retained and reconciled **on restoration of connectivity**; separately, manufacturers synchronise records and screening software **at least quarterly** | Screening must run locally when connectivity is unavailable, prohibited or untrusted, and the result must survive to be checked later | Pre-proof commitment logging of $(t, \texttt{version\_id}, C_{\mathrm{seq}})$, paired with attestations verifiable offline, in any order, by any holder of the verification key |
| A verified Screener not to retain sequence, order or Customer data beyond what the assessment requires | Proprietary sequences and sensitive databases must not cross the verification boundary | Pedersen commitments and a proof revealing only `CLEAR` or `FLAGGED`; the Screener receives no raw sequence, so the data minimisation obligation is satisfied structurally. The 8-year retention duty on each Flagged Order falls on the Supplier (Provider, Manufacturer or Third-Party Vendor), not the Screener, and applies to the attestation triple and reason, not to the raw sequence |
| Sequence of Concern defined at 50 nucleotides or more | A sequence-window encoding compatible with finite-field arithmetic | 2-bit packing admits $k \le 125$ in one scalar field element (the Jubjub scalar order $\ell \approx 2^{252}$ is the binding limit, not the 255-bit base field); a 50-mer is 100 bits with 150 bits to spare |
| NIST to issue Benchtop Equipment standards, including the technical means for offline synthesis, by day 90 | Open, reproducible benchmarks for verification on constrained audit hardware | MIT-licensed reference circuit design and a PPK2 protocol for metering Cortex-M7 energy per proof (not yet executed; see **Status**) |

The middle column is the one that travels. The realisations answer the general
requirement and would still answer it if the Policy were repealed tomorrow.

This volume does not claim to be that standard, to anticipate its contents, or to have
been solicited by anyone drafting it. What it offers is narrower: an open specification
of the primitive and a method for measuring it on commodity hardware, published while the
question is open rather than after it is settled.

**Provenance.** Every quotation and requirement attributed to the Policy above is taken
from [NSTM-6](https://www.whitehouse.gov/wp-content/uploads/2026/11/NSTM-6-NASS-Policy.pdf)
and its attached Policy as read on 2 December 2026, not from any secondary
summary. Claims about regulatory activity in other jurisdictions are deliberately
absent: a draft of this page asserted parallel European proposals, an ISO standard's
contents and a contemporaneous IBBIS report, and those statements were removed because
they had not been read against their sources.

## Why Open Source

- **Auditability:** A cryptographic trust layer for biosecurity compliance cannot
  be a black box. Regulators, laboratories, and independent researchers must be
  able to inspect the circuit design, commitment scheme, and verifier interface.
- **Neutrality:** An MIT-licensed reference primitive avoids vendor lock-in and
  complements existing open-source ecosystems (SecureDNA and IBBIS `commec`).
- **Reproducible method:** Publishing an exact, reproducible method for verification
  latency and energy measurement on commodity embedded hardware is aimed at giving
  standards bodies real numbers rather than estimates once those measurements exist.

## Bench Inventory and Measurement Status

| Component | Role | Instrument | Status |
| :--- | :--- | :--- | :--- |
| Host / Raspberry Pi 4B (`eplepi`) | Local screening and proof generation | PPK2 cannot meter the Pi | not measured |
| NUCLEO-H7A3ZI-Q (STM32H7A3ZI) | Embedded ZK proof verification (280 MHz Cortex-M7) | Nordic PPK2 via UM2408 jumper | not measured |

Every timing and energy cell in this repository either names the instrument and
the measurement date or reads `not measured`. Nothing has run on a board.

## Repository Layout

| Path | What it is | Maintained how | State |
| :--- | :--- | :--- | :--- |
| [README.md](README.md) | This file | by hand | published |
| [BROCHURE.md](BROCHURE.md) | Non-technical overview | by hand | published |
| [SOURCE.md](SOURCE.md) | Provenance and what has been executed | by hand | published |
| [AUTHORING.md](AUTHORING.md) | Bench inventory and honesty conventions | by hand | published |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Contribution notes | by hand | published |
| [CITATION.cff](CITATION.cff) | Citation metadata | by hand | published |
| [lean/](lean/) | Lean 4 formalisation of the screening predicate | by hand | directory present, no development yet |
| [tools/](tools/) | Validation scripts run by CI | by hand | published |
| [.github/workflows/](.github/workflows/) | Continuous integration | by hand | published |
| [CONTENTS.md](CONTENTS.md) | Chapter index with one-line descriptions | generated | published |
| [PITFALLS.md](PITFALLS.md) | Cross-chapter pitfall index, one line per pitfall | generated | 33 pitfalls from 5 chapters |
| [chapters/](chapters/) | Published Markdown chapters, one file per chapter | generated | 5 chapters published |
| `figures/` | Diagrams and measurement plots | by hand | **none yet** |


## Scope and Exclusions

- **The cryptographic screening primitive only.** This repository models screening
  attestation over committed inputs. It does not implement know-your-customer identity
  verification, reporting channels to authorities, multi-year archival retention, or
  physical tamper-resistant enclosures. Those are real obligations in any regime that
  has them; they are not what a proof system supplies.
- **No hazard databases** (real or synthetic) and **no DNA or RNA sequence data.**
- **No external screening API integrations.**
- **No claim of biological safety certification.** A valid proof establishes only that
  the encoded predicate was evaluated faithfully on committed inputs. It does not
  establish that a physical synthesizer synthesized the committed sequence rather than
  an unscreened substitute, nor that the database is biologically complete.
- **No claim of verification by any authority.** Nothing here has been verified by
  NIST or any other body, and the standards against which such verification would
  occur are not due until day 90 of the Policy's schedule.

## Relation to Prior Work

This volume cites [`embedded-zkmc`](https://github.com/ambrosiobing/embedded-zkmc)
as a methodological predecessor for the ZK model checking framework, the
commitment layer, and the bench infrastructure. The screening application is new.
It also distinguishes its position relative to SecureDNA (federated,
cloud-dependent authorization) and IBBIS `commec` (local execution, no ZK
attestation); see SOURCE.md and Chapter 01 for a precise architectural comparison.

## License

MIT. See [CITATION.cff](CITATION.cff) for citation metadata.
