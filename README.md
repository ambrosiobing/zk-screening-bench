# zk-screening-bench

**Embedded screening attestation for nucleic acid synthesis: local execution,
sequence privacy, and zero-knowledge verifiability on microcontroller hardware.**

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

`zk-screening-bench` addresses the gap between them: **embedded screening
attestation**. A local prover evaluates the screening predicate against a committed
database version and outputs an attestation triple
$(C_{\mathrm{seq}}, C_{\mathrm{db}}, \pi)$. An independent verifier checks that the
predicate ran faithfully on committed inputs without learning the query sequence or
the database contents.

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
| A verified Screener not to retain sequence, order or Customer data beyond what the assessment requires | Proprietary sequences and sensitive databases must not cross the verification boundary | Pedersen commitments and a proof revealing only `CLEAR` or `FLAGGED`; the Screener receives no raw sequence, so the data minimisation obligation is satisfied structurally. The 8-year retention duty on each Flagged Order falls on the operator, not the Screener, and applies to the attestation triple and reason, not to the raw sequence |
| Sequence of Concern defined at 50 nucleotides or more | A sequence-window encoding compatible with finite-field arithmetic | 2-bit packing admits $k \le 125$ in one scalar field element (the BabyJubjub scalar order $\ell \approx 2^{251}$ is the binding limit, not the 254-bit base field); a 50-mer is 100 bits with 150 bits to spare |
| NIST to issue Benchtop Equipment standards, including the technical means for offline synthesis, by day 90 | Open, reproducible benchmarks for verification on constrained audit hardware | MIT-licensed reference circuit and Cortex-M7 energy-per-proof figures metered with a PPK2 |

The middle column is the one that travels. The realisations answer the general
requirement and would still answer it if the Policy were repealed tomorrow.

This volume does not claim to be that standard, to anticipate its contents, or to have
been solicited by anyone drafting it. What it offers is narrower: an open specification
of the primitive and measured figures for it on commodity hardware, published while the
question is open rather than after it is settled.

**Provenance.** Every quotation and requirement attributed to the Policy above is taken
from NSTM-6 and its attached Policy as read on 2 December 2026, not from any secondary
summary. Claims about regulatory activity in other jurisdictions are deliberately
absent: a draft of this page asserted parallel European proposals, an ISO standard's
contents and a contemporaneous IBBIS report, and those statements were removed because
they had not been read against their sources.

## Why Open Source

- **Auditability:** A cryptographic trust layer for biosecurity compliance cannot
  be a black box. Regulators, laboratories, and independent researchers must be
  able to inspect the circuit, commitment scheme, and verifier firmware.
- **Neutrality:** An MIT-licensed reference primitive avoids vendor lock-in and
  complements existing open-source ecosystems (SecureDNA and IBBIS `commec`).
- **Reproducible benchmarks:** Publishing exact verification latency and energy
  measurements on commodity embedded hardware gives standards bodies real numbers
  rather than estimates.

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
