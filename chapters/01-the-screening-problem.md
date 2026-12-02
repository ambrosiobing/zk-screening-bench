# Chapter 1. The Screening Problem

> **Topic:** Policy

## The Screening Problem

## The Gap in Nucleic Acid Synthesis Screening

Nucleic acid synthesis screening determines whether a requested DNA or RNA sequence matches a regulated or hazardous sequence database prior to synthesis. In current biosecurity practice, laboratories and synthesis providers face a structural trade-off between privacy, local autonomy, and external verifiability.

Two open-source reference architectures define the existing boundary:

1. **Federated cloud screening (SecureDNA).** SecureDNA distributes a keyed hazard database across federated servers and splits customer queries using Shamir secret sharing \[[2](#references), [3](#references)\]. No single server observes the full query or the full database, and the service returns a cryptographically authenticated authorization decision. However, the architecture is cloud-dependent. Even its air-gapped benchtop workflow relies on an out-of-band physical hardware token to carry authorization from the external service into the facility.
2. **Local open-source screening (IBBIS Common Mechanism / `commec`).** The International Biosecurity and Biosafety Initiative for Science (IBBIS) provides an open-source screening pipeline and reference database that execute entirely on local infrastructure \[[4](#references), [5](#references)\]. No sequence data leaves the laboratory. However, the output is an unverified local log. An external auditor or regulator cannot verify that screening ran against an accredited database version without trusting the laboratory's assertion or inspecting the raw sequence.

Neither architecture addresses the operational setting in which a laboratory must execute screening *locally*-because network connectivity is temporarily absent, the facility is prohibited from transmitting proprietary sequences off-site, or no common trusted server exists across collaborating institutions-while still producing a *cryptographically verifiable attestation* for an independent auditor. Air-gapped and permanently disconnected environments are out of scope for Tier 2 bounded offline operation under NSTM-6 and are therefore not the primary motivating case; the motivating case is a normally connected device operating during a bounded interval without connectivity.

|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| **Architecture** | **Local** | **Sequence** | **Verifiable** | **NSTM-6 tier** |
|  | **execution** | **privacy** | **attestation** | **it serves** |
| SecureDNA (cloud / token) | No | Yes | Yes (centralized) | Tier 1 |
| IBBIS `commec` | Yes | Yes | No | neither as published |
| **Embedded screening attestation** | **Yes** | **Yes** | **Yes (zero-knowledge)** | **Tier 2** |

## Policy Context: NSTM-6 and Tier 2 Bounded Offline Operation

The operational gap described above is not inferred from the architectures alone. It is named, as a category requiring a technical standard, in current United States policy.

On 5 November 2026 the White House issued National Security Technology Memorandum 6 (NSTM-6) \[[1](#references)\], transmitting the *National Policy for Nucleic Acid Synthesis Screening* pursuant to Executive Order 14292, “Improving the Safety and Security of Biological Research.” The Policy conditions Federal research funding on procurement of synthetic nucleic acids and Benchtop Equipment exclusively from Adherent Suppliers, and applies to orders of 50 or more nucleotides. On full implementation it supersedes the 2024 Framework for Nucleic Acid Synthesis Screening.

For benchtop devices the Policy relocates the control point from the order to the equipment. In its own words, Benchtop Equipment “operates outside the physical and procedural controls of a centralized synthesis facility,” and screening “is therefore enforced by the equipment itself, which initiates synthesis only on receipt of a valid, unexpired authorization from a verified Screener … or during bounded offline operation verified in accordance with published NIST standards.” The Policy then sets out two tiers of equipment behaviour:

- **Tier 1, Networked Authorization.** A unit in communication with a verified Screener initiates synthesis only against a valid authorization for the request presented. This is the default condition for all Benchtop Equipment.
- **Tier 2, Bounded offline operation.** A unit that cannot communicate with a verified Screener does not initiate synthesis, “except to the limited extent in which NIST verification can be used to assure bounded offline operation as adherent to published standards.” Where NIST verifies such operation, it specifies the conditions and technical means by which synthesis may proceed offline, the bounded operating limits, and **the records the equipment shall retain and later reconcile** with the Manufacturer or a verified Screener on restoration of connectivity.

**Tier 2 is a bounded window and not an offline mode.** The Tier 2 paragraph closes with a condition that constrains it far more tightly than the sentences before it suggest:

> “Absent regular and necessary screening software updates, a unit of Benchtop Equipment does not initiate synthesis while unable to communicate with a verified Screener or unable to utilize the most updated screening software.”

A Tier 2 unit therefore synthesises offline only while its screening software remains current, and currency is a property it cannot establish without the connection it is operating without. Tier 2 is a short, NIST-metered grace interval gated on update currency. It is not permission for indefinite disconnection.

An earlier draft of this chapter named air-gapped laboratories and field deployment as the settings Tier 2 serves. Those are precisely the settings the sentence above excludes: a permanently disconnected instrument cannot keep its screening software current and does not qualify for Tier 2 at all. What Tier 2 contemplates is an instrument that is *normally* connected and *temporarily* is not, and what it needs for that interval is a record that reconciles afterwards.

That reading is narrower than the draft's and it remains the position this volume addresses. But it makes the problem a reconciliation problem rather than an autonomy problem, and the distinction is not cosmetic: a scheme designed for indefinite offline operation is designed wrong for the regime that exists.

Three further provisions of the Policy bear directly on the construction in this volume:

1. **NIST is tasked with the offline standard itself.** Among NIST's responsibilities is to “establish the technical standards governing Benchtop Equipment, specifically the conditions and technical means by which synthesis may proceed offline and the bounded operating limits applicable to Tier 2 operation, to include physical security (e.g., tamper resistance) and cybersecurity.”
2. **Data minimisation is required of Screeners.** NIST is directed to “specify the data that a verified Screener may receive, and the limits on its retention and use, including a requirement that a verified Screener not retain the sequence, order, or Customer data submitted to it beyond what is necessary to perform the assessment.” The Policy therefore treats sequence confidentiality as a requirement rather than a courtesy; what it does not supply is a mechanism that enforces it structurally rather than by undertaking.
3. **Tamper-resistant records are a manufacturer obligation.** A Manufacturer will “only supply equipment capable of maintaining tamper-resistant records of authorization issued, requests declined, and synthesis performed,” synchronised at least quarterly.

## A General Primitive, and One Regime That Needs It

The construction in this volume is deliberately domain-neutral. It assumes a screening predicate, a committed database release, and a party that must be convinced the predicate was evaluated; it assumes nothing about who that party is, which jurisdiction they sit in, or what statute obliges them. The settings in which that shape occurs include proprietary research where the sequence is the asset, academic core facilities screening on behalf of many groups, multi-institution consortia with no common trusted server, and any arrangement in which raw sequence data cannot cross an organisational or national boundary. Air-gapped and permanently disconnected settings are excluded from Tier 2 by the software-currency gating condition stated in §subsec:policy-context; whether the primitive is useful in those settings for purposes outside NSTM-6 is a question this volume does not answer.

That generality is a property of the construction rather than a claim about the world: the primitive is general because of what it proves and what it hides, not because any particular number of regulators have asked for it. This volume makes no assertion about regulatory activity in jurisdictions whose instruments it has not read.

What the 2026 National Policy supplies is the sharpest currently available statement of the requirement, in a form specific enough to map onto the architecture line by line.

|  |  |  |
| --- | --- | --- |
| **Policy requirement** | **General requirement** | **Realisation here** |
| Tier 2 bounded offline operation: records retained and reconciled on restoration of connectivity; separately, manufacturers synchronise records and screening software at least quarterly | Screening must execute locally when connectivity is unavailable, prohibited or untrusted, and the result must survive to be checked later | Pre-proof commitment logging of $`(t, \texttt{version\_id}, C_{\mathrm{seq}})`$, paired with attestations verifiable offline, in any order, by any holder of the verification key (Chapter 02) |
| A verified Screener not to retain sequence, order or Customer data beyond what the assessment requires | Proprietary sequences and sensitive hazard databases must not cross the verification boundary | Pedersen commitments $`(C_{\mathrm{seq}}, C_{\mathrm{db}})`$ hide both inputs from a party that needs only the outcome. **This row is the narrowest of the four:** the Policy's minimisation direction binds the *Screener*, which still receives the sequence, and it runs alongside a Supplier duty to retain screening records “including Flagged Orders and associated biological data” for not less than eight years. See §subsec:threat-model on why hiding must therefore stop at the CLEAR branch |
| Sequence of Concern defined at 50 nucleotides or more; screening scoped to orders of 50 or more | A sequence-window encoding compatible with finite-field arithmetic | 2-bit packing admits $`k \le 125`$ in one scalar field element (the Jubjub scalar order $`\ell \approx 2^{252}`$ is the binding limit); a 50-mer is $`100`$ bits with $`150`$ bits to spare (Chapter 02) |
| NIST to issue Benchtop Equipment standards, including the technical means for offline synthesis, by day 90 | Open, reproducible benchmarks for verification on resource-constrained audit hardware | MIT-licensed reference circuit and Cortex-M7 energy-per-proof figures metered with a PPK2 (Chapters 04 and 05) |

## Why Now

The Policy's implementation schedule places the technical standard for Tier 2 operation in the immediate future. Day zero is the date of release, 5 November 2026.

|  |  |  |
| --- | --- | --- |
| **Implementation step** | **Date** | **Day** |
| Release of the Policy | 5 November 2026 | 0 |
| NIST issues Screening standards, Benchtop Equipment standards, and test and evaluation protocols | 3 February 2027 | 90 |
| NIST begins testing and verifying Screeners | 13 February 2027 | 100 |
| HHS publishes initial list of Adherent Suppliers | 14 April 2027 | 160 |
| Customers procure all synthetic nucleic acids through Adherent Suppliers | 13 July 2027 | 250 |
| Customers procure all Benchtop Equipment through Adherent Suppliers | 11 October 2027 | 340 |

The standard that will govern bounded offline operation is therefore due roughly ninety days after the Policy's release, and the obligation on Customers to procure only compliant Benchtop Equipment follows within a year. A device claiming Tier 2 operation will need to retain records that reconcile on reconnection, under a standard that also requires sequence data not be retained beyond necessity. An attestation that is succinct, independently checkable, and reveals neither the queried sequence nor the hazard database satisfies both requirements at once, and does so by construction rather than by assurance.

This volume does not claim to be that standard, to anticipate its contents, or to have been solicited by anyone drafting it. What it offers is narrower and is the thing a standards process can actually use: an open specification of the primitive, and measured verification latency and energy figures for it on commodity Cortex-M7 hardware, published while the question is still open rather than after it is settled.

**Provenance of the policy claims in this section.** Every quotation and every requirement attributed to the Policy in this chapter is taken from the text of NSTM-6 and its attached Policy as read on 2 December 2026. No claim here rests on a secondary summary. Claims about regulatory activity in other jurisdictions are deliberately absent: a draft of this chapter asserted parallel European proposals and a contemporaneous IBBIS benchtop landscape report, and those statements were removed because they had not been read against their sources.

## Embedded Screening Attestation

We define **embedded screening attestation** as a local screening protocol satisfying three properties:

- **Local execution:** The screening predicate is evaluated on local hardware without network connectivity or external authorization servers.
- **Privacy preservation:** Neither the queried sequence $`\mathrm{seq}`$ nor the hazard database $`\mathrm{db}`$ crosses the attestation boundary.
- **Succinct verifiability:** Each screening run outputs a triple $`(C_{\mathrm{seq}}, C_{\mathrm{db}}, \pi)`$, where $`C_{\mathrm{seq}}`$ is a cryptographic commitment to $`\mathrm{seq}`$, $`C_{\mathrm{db}}`$ is a commitment to the accredited database version, and $`\pi`$ is a zero-knowledge proof asserting that the screening predicate evaluated to $`\mathrm{CLEAR}`$ (or $`\mathrm{FLAGGED}`$) on valid openings of both commitments.

An independent auditor or regulator verifies an attestation by checking three conditions:

1. $`C_{\mathrm{db}}`$ matches the published commitment for an accredited database release.
2. $`C_{\mathrm{seq}}`$ matches the pre-synthesis commitment logged by the laboratory.
3. $`\pi`$ verifies against $`(C_{\mathrm{seq}}, C_{\mathrm{db}})`$ under the circuit's public verification key.

## Formulation as Zero-Knowledge Model Checking

This volume builds directly on the zero-knowledge model checking (ZKMC) framework developed in `embedded-zkmc` \[[6](#references)\], following Berrang, Giacobbe, Swales, and Yang (arXiv:2605.00487v2) \[[7](#references)\]. In ZKMC, a prover demonstrates that a hidden transition system satisfies a temporal or logical specification without revealing the system's internal state.

In embedded screening attestation, the correspondence is direct:

- The **hidden system** is the execution trace of the local screening algorithm on the private inputs $`(\mathrm{seq}, \mathrm{db})`$.
- The **specification** is the safety predicate $`\mathrm{screen}(\mathrm{seq}, \mathrm{db}) = \mathrm{CLEAR}`$ (or its complement $`\mathrm{FLAGGED}`$), asserting that no $`k`$-mer of $`\mathrm{seq}`$ appears in $`\mathrm{db}`$.
- The **zero-knowledge proof** $`\pi`$ attests that the execution trace satisfies the specification with respect to the committed inputs $`(C_{\mathrm{seq}}, C_{\mathrm{db}})`$, without opening either commitment.

The commitment layer (Pedersen commitments, inherited from `embedded-zkmc` Chapter z02), the composition properties, and the bench measurement conventions carry over unchanged. The screening circuit and embedded verifier are new.

## Threat Model and Trust Boundaries

**What the proof guarantees.** Under standard cryptographic assumptions (binding and hiding of the commitment scheme, soundness and zero-knowledge of the proof system), a valid attestation $`(C_{\mathrm{seq}}, C_{\mathrm{db}}, \pi)`$ guarantees that the prover possessed openings $`(\mathrm{seq}, r_{\mathrm{seq}})`$ and $`(\mathrm{db}, r_{\mathrm{db}})`$ such that $`\mathrm{screen}(\mathrm{seq}, \mathrm{db})`$ returned the claimed outcome, and that the verifier learns nothing about $`\mathrm{seq}`$ or $`\mathrm{db}`$ beyond the outcome itself.

**What the proof does not guarantee.** A zero-knowledge proof establishes only that the encoded predicate was evaluated faithfully on the committed inputs. It does *not* establish that:

- The physical synthesizer actually synthesized the sequence committed in $`C_{\mathrm{seq}}`$ rather than an unscreened substitute.
- The local hazard database $`\mathrm{db}`$ is biologically complete or free of evasion vectors.
- The laboratory's physical access controls, firmware integrity, or supply-chain custody are uncompromised.

Addressing those threats requires hardware roots of trust, tamper-evident synthesizer enclosures, accredited database governance, and independent physical audits. Embedded screening attestation is the cryptographic trust layer; it is not a standalone certification of biological safety.

**Who the adversary is, and why that inverts the usual assumption.** In most applications of zero knowledge the prover wants something from the verifier and the verifier doubts the prover. Here the prover is the instrument's own operator, who in the threatening case is the party the regime is built to constrain. That inversion is not a detail of the threat model; it bounds what the scheme can deliver at all.

The cheapest attack needs no tooling and no cryptography. The operator queues a benign 50-nucleotide window, lets the instrument screen it, commit to it, log it and attest it, and then runs the synthesis they actually wanted. Nothing in the triple references the chemistry. A variant is just as cheap: screen one window of a long order, since nothing binds the committed windows to cover the order. Against an operator willing to do that, the attestation provides no assurance whatever.

It follows that the Policy's formula for benchtop equipment, that screening is “enforced by the equipment itself,” is **not** delivered by this construction alone. Enforcement requires a secure element that gates the synthesis actuator and signs $`(\text{device identity}, \text{monotonic counter}, C_{\mathrm{seq}}, \mathrm{out}, \text{firmware measurement})`$, with synthesis electromechanically impossible without it. This volume specifies the attestation that such an element would carry; it does not specify the element, and it does not claim enforcement.

**What this is, stated so it cannot be read as more.** Against a *cooperative* operator, one who intends to comply and needs to demonstrate it, this is a sound and useful audit layer: it produces a compact, privacy-preserving, independently checkable record that a screening predicate was evaluated on committed inputs. Against an *adversarial* operator it is not a safeguard, and no amount of cryptographic strength changes that, because the gap is between the proof and the chemistry rather than inside the proof.

**Zero knowledge must stop at the CLEAR branch.** Hiding the query unconditionally conflicts with the regime this volume is positioned within. The Policy requires a verified Screener to report each Flagged Order *with the reason for the determination* to the appropriate federal authorities, and requires Suppliers to retain, for not less than eight years, “all Screening and order records, including Flagged Orders and associated biological data.” An outcome bit backed by commitments nobody can open satisfies neither duty, and “reconcile” in the Tier 2 sentence means matching the instrument's records against the Manufacturer's or Screener's, which an unopenable commitment cannot do.

The construction therefore needs **selective opening** rather than unconditional zero knowledge. Let $`C_{\mathrm{seq}}`$ be accompanied by a verifiable encryption of the queried window under a designated authority's public key, with an in-circuit proof that the ciphertext and the commitment open to the same value. The hiding property then applies to the CLEAR branch, where no report is owed and the laboratory's proprietary sequence is genuinely nobody's business, and the FLAGGED branch opens to the authority that the Policy says must learn the reason. That is SecureDNA's accountability without its connectivity requirement, and it is the only form of this primitive whose safety story survives contact with the reporting duty.

**What the circuit in Chapter 03 actually decides.** It decides exact equality of a packed window against a committed set. Operational screening is homology- and alignment-based, with mismatches, gaps, six reading frames and reverse complements, and the Policy's own definition of a Sequence of Concern expressly includes sequences “designed to evade comparison to known sequences.” A point mutation, a synonymous codon substitution or a frame shift changes the packed field element almost entirely and passes an exact-match test at zero cost. So a CLEAR outcome from this circuit means “this exact window is not literally in the committed set,” and that is **materially weaker** than what `commec` or SecureDNA decide. Chapter 03 calls this a simplification; the honest word is weaker, and the gap is not closed by scaling the set.

## Why Open Source

Biosecurity compliance infrastructure must be trusted simultaneously by laboratories, device manufacturers, and regulators. Releasing this volume, its circuits, and its embedded verifier under the MIT license serves three purposes:

- **Auditability:** A cryptographic trust layer cannot be a black box; independent reviewers must be able to inspect the arithmetic circuit, commitment scheme, and verifier firmware.
- **Neutrality:** An open-source reference primitive avoids vendor lock-in and complements existing public biosecurity ecosystems, including SecureDNA and IBBIS `commec`.
- **Reproducibility:** Publishing exact verification latency and energy measurements on commodity Cortex-M7 hardware allows standards bodies to evaluate offline attestation on measured figures rather than estimates.

## Scope of This Volume

**Delivered in the minimum viable release.**

- **Chapter 01 (this chapter):** Problem statement, architectural positioning against SecureDNA and IBBIS `commec`, policy context, and threat model.
- **Chapter 03:** Reference arithmetic circuit for a simplified $`k`$-mer membership/non-membership predicate over Pedersen commitments. This is the cryptographic primitive from which full sequence screening is constructed, not a full-genome screening engine.
- **Chapter 04:** Deployment of the circuit's verification key to an STM32H7A3ZI (`NUCLEO-H7A3ZI-Q`, 280 MHz Cortex-M7), with verification latency and energy per proof metered via a Nordic Power Profiler Kit II (PPK2).

**Explicitly excluded.**

- **No biological data:** This repository contains no hazard database (real or synthetic), no DNA or RNA sequence data, and no interface to any external screening service.
- **No prover energy claims:** The bench PPK2 meters only the `NUCLEO-H7A3ZI-Q` verifier via its UM2408 current-measurement jumper. Prover energy on the host machine or Raspberry Pi 4B is not measurable with this instrument and is not claimed.

## Pitfalls

- **Tier 2 read as an offline mode rather than as a bounded window**. The tier's own closing sentence makes offline synthesis conditional on screening software currency, which a disconnected unit cannot establish, so air-gapped and field-deployed settings are excluded by the trigger condition rather than served by it. An earlier draft of this chapter named exactly those settings as the ones Tier 2 serves. Reading the paragraph through to its last sentence is what catches it.
- **The tier column of the architecture table read as a certification**. Table the table above records this volume's assessment of which tier each architecture is positioned to serve. Nothing in it has been verified by NIST, this volume's own row included, and the standards against which such verification would occur are not due until day 90 of the Policy's schedule, which is why the caption carries the disclaimer the column cannot.
- **The calendar dates in the schedule table cited as the Policy's own text**. The Policy gives day numbers. Every date in Table the table above is arithmetic from the stated release date of 5 November 2026 and is this volume's, so a citation that attributes a date rather than a day number attributes something the source does not say.
- **A valid attestation read as enforcement**. The cheapest attack on this construction needs no cryptography at all: the operator screens, commits to, logs and attests a benign 50-nucleotide window, then runs the synthesis they actually wanted, because nothing in the triple references the chemistry. The Policy's formula that screening is “enforced by the equipment itself” therefore needs a secure element gating the synthesis actuator, and this volume specifies the payload such an element would carry rather than the element.
- **Unconditional hiding assumed to be the goal**. The Policy requires a verified Screener to report each Flagged Order with the reason for the determination, and requires Suppliers to retain order records including associated biological data for not less than eight years. A commitment nobody can open satisfies neither duty, which is why hiding has to stop at the CLEAR branch and the FLAGGED branch needs selective opening to a designated authority.
- **The word simplification standing in for the word weaker**. The circuit of Chapter 03 decides exact equality of a packed window against a committed set, while operational screening is homology-based across mismatches, gaps, six reading frames and reverse complements. A point mutation or a synonymous codon substitution changes the packed field element almost entirely and passes an exact-match test at no cost, so a CLEAR outcome here is materially weaker than what `commec` or SecureDNA decide, and scaling the committed set does not close that gap.
- **Policy claims taken from a secondary summary**. A draft of this chapter asserted parallel European proposals and a contemporaneous IBBIS benchtop landscape report, and both were removed because neither had been read against its source. Every quotation here is from NSTM-6 and its attached Policy as read on Wednesday 2 December 2026.

<a id="references"></a>

## References

1. The White House. National Security Technology Memorandum 6 (NSTM-6): Implementing the National Policy for Nucleic Acid Synthesis Screening in Accordance with Executive Order 14292. Technical report, The White House, 5 November 2026.
2. SecureDNA Consortium. SecureDNA: privacy-preserving DNA synthesis screening. <https://securedna.org>, accessed Wednesday 2 December 2026.
3. C. Baum, J. Berlips, W. Chen, *et al.* A system capable of verifiably and privately screening global DNA synthesis. National Science Review **13**(14):nwag103, 2026. <https://doi.org/10.1093/nsr/nwag103>.
4. IBBIS. *commec*: Common Mechanism open-source screening pipeline. International Biosecurity and Biosafety Initiative for Science, <https://github.com/ibbis-bio/common-mechanism>, accessed Wednesday 2 December 2026.
5. N. E. Wheeler, S. R. Carter, T. Alexanian, C. Isaac, J. Yassif, and P. Millet. Developing a common global baseline for nucleic acid synthesis screening. Applied Biosafety **29**(2):71-78, 2024. <https://doi.org/10.1089/apb.2023.0034>.
6. J. A. Pagaran. Embedded zero-knowledge model checking. <https://github.com/ambrosiobing/embedded-zkmc>, Wednesday 2 December 2026.
7. P. Berrang, M. Giacobbe, D. Swales, and T. Yang. Zero-knowledge model checking. arXiv:2605.00487v2, 2026.

---

[Previous](00-about-this-volume.md) &nbsp;&nbsp;|&nbsp;&nbsp; [Contents](../CONTENTS.md) &nbsp;&nbsp;|&nbsp;&nbsp; [Next](02-the-commitment-layer.md)
