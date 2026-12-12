# Chapter 3. The Screening Circuit

> **Topic:** ZK Circuit

## The Screening Circuit

## The Simplified Screening Predicate

Full nucleic acid synthesis screening evaluates a query sequence against a large database of regulated $`k`$-mers and alignment profiles. The minimum viable circuit in this chapter does not implement full-genome screening; it implements the core cryptographic primitive from which full screening is built: **committed $`k`$-mer set non-membership** (and its complement, membership).

Let $`\mathbb{F}_q`$ be the scalar field of the proving system. Given a packed query $`k`$-mer $`x \in \mathbb{F}_q`$ and a hazard set $`\mathbf{d} = (d_1, \dots, d_n) \in \mathbb{F}_q^n`$, define the screening predicate:

```math
\mathrm{screen}(x, \mathbf{d}) =
  \begin{cases}
    \mathrm{CLEAR} & \text{if } \forall i \in \{1, \dots, n\},\; x \neq d_i, \\
    \mathrm{FLAGGED} & \text{if } \exists i \in \{1, \dots, n\},\; x = d_i.
  \end{cases}
```

The circuit takes public inputs $`(C_{\mathrm{seq}}, C_{\mathrm{db}}, \mathrm{out})`$, where $`\mathrm{out} \in \{0, 1\}`$ encodes $`\mathrm{CLEAR} = 0`$ and $`\mathrm{FLAGGED} = 1`$. The prover supplies private witness $`(x, r_{\mathrm{seq}}, \mathbf{d}, r_{\mathrm{db}})`$ along with auxiliary field witnesses, and proves that:

1. $`C_{\mathrm{seq}} = \mathrm{Commit}(x, r_{\mathrm{seq}})`$,
2. $`C_{\mathrm{db}} = \mathrm{Commit}(\mathbf{d}, r_{\mathrm{db}})`$, and
3. $`\mathrm{screen}(x, \mathbf{d})`$ equals the claimed public outcome $`\mathrm{out}`$.

Under the 2-bit base encoding of Chapter 02, which admits any $`k \le 125`$ in one field element (the corrected bound: Chapter 02 explains why the Jubjub scalar order $`\ell \approx 2^{252}`$ tightens the limit by one below the $`k \le 126`$ figure an earlier draft carried), a single $`x \in \mathbb{F}_q`$ directly represents a 50-nucleotide candidate window at $`100`$ bits without multi-limb decomposition. The 50-nucleotide figure is the threshold at which a sequence becomes a Sequence of Concern under the 2026 National Policy, so the primitive's natural word size and the screening threshold in force coincide, which is convenient rather than designed.

## R1CS Arithmetic Circuit

To express $`\mathrm{screen}(x, \mathbf{d})`$ as a Rank-1 Constraint System (R1CS) over $`\mathbb{F}_q`$, we decompose the relation into three sub-circuits.

**1. Commitment opening.** The Pedersen commitments $`C_{\mathrm{seq}}`$ and $`C_{\mathrm{db}}`$ are instantiated over a SNARK-friendly embedded curve whose base field equals the SNARK scalar field $`\mathbb{F}_q`$. With the proof system fixed to BLS12-381 (Proof System Selection, later in this chapter), that curve is Jubjub, whose base field is the BLS12-381 scalar field; the BN254-native BabyJubjub does not qualify here, since its base field is the BN254 scalar field. Inside the circuit, scalar multiplication by the bit decompositions of $`x, r_{\mathrm{seq}}, d_1, \dots, d_n, r_{\mathrm{db}}`$ verifies that the private openings match the public curve points $`C_{\mathrm{seq}}`$ and $`C_{\mathrm{db}}`$.

**2. Vanishing product.** Define the product of differences:

```math
P(x, \mathbf{d}) = \prod_{i=1}^{n} (x - d_i) \in \mathbb{F}_q.
```

Because $`\mathbb{F}_q`$ is a field, $`P(x, \mathbf{d}) = 0`$ if and only if $`x = d_i`$ for at least one $`i \in \{1, \dots, n\}`$. Computing $`P`$ iteratively via $`p_1 = x - d_1`$ and $`p_i = p_{i-1} \cdot (x - d_i)`$ for $`i = 2, \dots, n`$ requires exactly $`n - 1`$ R1CS multiplication constraints.

**3. Outcome enforcement.** To assert $`P \neq 0`$ when $`\mathrm{out} = 0`$ ($`\mathrm{CLEAR}`$) and $`P = 0`$ when $`\mathrm{out} = 1`$ ($`\mathrm{FLAGGED}`$), the prover supplies an auxiliary witness $`w \in \mathbb{F}_q`$ set to $`P^{-1}`$ if $`P \neq 0`$ and $`0`$ otherwise. The circuit enforces three constraints:

```math
\begin{aligned}
\mathrm{out} \cdot (1 - \mathrm{out}) &= 0, \\
  (1 - \mathrm{out}) \cdot (P \cdot w - 1) &= 0, \\
  \mathrm{out} \cdot P &= 0.
\end{aligned}
```

If $`\mathrm{out} = 0`$, the second constraint forces $`P \cdot w = 1`$, which is satisfiable if and only if $`P \neq 0`$ (non-membership). If $`\mathrm{out} = 1`$, the third constraint forces $`P = 0`$ (membership).

## Proof System Selection

For the embedded verifier on the `NUCLEO-H7A3ZI-Q` (STM32H7A3ZI, 280 MHz Cortex-M7), we target **Groth16** \[[1](#references)\] over **BLS12-381** \[[2](#references)\] in preference to BN254. The preference is driven by two considerations beyond hardware constraints, explained below, followed by the hardware constraints themselves:

**BN254 security in a regulatory document.** The extended tower number field sieve (exTNFS) of Kim and Barbulescu \[[3](#references)\], and the later re-estimation of pairing key sizes by Barbulescu and Duquesne \[[5](#references)\], pushed BN254's concrete security level from the originally claimed 128 bits down to roughly 100 bits. A document submitted in support of a regulatory compliance claim should not carry a curve whose security category is contested in the literature. The same sieve has since been fully costed against both curves \[[4](#references)\]: about $`2^{120.4}`$ scalar instructions for BLS12-381 against about $`2^{95.4}`$ for BN254, roughly $`16.8`$ and $`39.0`$ bits below generic Pollard's rho. BLS12-381 therefore keeps a 25-bit separation and is the better of the two by a wide margin, and the figure is a costed estimate under stated number-theoretic and architectural hypotheses with no full-size run executed, not a demonstrated break.

**Shared curve with the predecessor.** The predecessor volume (`embedded-zkmc`) specifies BLS12-381 Groth16 verification on the `eplepi` Raspberry Pi 4B using the `blst` library in `no_std` configuration, as a listing rather than as a run: its own README states that none of its listings has been compiled or executed by the author, the single exception being four tutorial scripts under `py_ecc`. Using the same curve means its serialisation conventions and arithmetic carry over here rather than being rebuilt, which removes one class of integration error at the firmware bring-up stage, and once that prover does run its outputs are byte-for-byte valid inputs to this verifier without transcoding.

The hardware constraints that motivate Groth16 over other systems remain:

- **Constant proof size:** A Groth16 proof consists of three group elements ($`2`$ in $`\mathbb{G}_1`$, $`1`$ in $`\mathbb{G}_2`$), independent of the hazard set size $`n`$.
- **Constant verification work:** Verification requires a fixed multi-scalar multiplication over the public inputs $`(C_{\mathrm{seq}}, C_{\mathrm{db}}, \mathrm{out})`$ and a constant number of elliptic-curve pairings, independent of $`n`$.
- **Trusted setup, which is a cost and not a trade-off settled here.** Groth16 requires a circuit-specific trusted setup. An earlier draft of this chapter justified accepting it “in exchange for minimal microcontroller verification energy,” which was a results claim with no measurement behind it and is removed. No energy figure for any proof system on this part exists yet (Chapter 05), so the comparison that sentence asserted could not have been made.

**What the trusted setup costs in this particular setting, stated rather than waved past.** Three consequences bear on a regulatory deployment and none is addressed by a ceremony being “public”:

- **Retained setup randomness forges CLEAR.** A party holding the discarded trapdoor can produce a valid proof that a genuinely flagged sequence screened clear, against the real $`C_{\mathrm{db}}`$, undetectably and retroactively. In an application whose entire purpose is an auditable record, that is the worst available failure, and no ceremony participants are named anywhere in this volume.
- **The setup is bound to one circuit, hence to one $`n`$.** The hazard-set size is baked into the constraint system, so any change to the committed set's length requires a new circuit and a new ceremony, and each ceremony is a fresh opportunity for the first consequence. A list that the Policy expects to carry “expedited and provisional addition and removal of sequences” is a poor fit for a size-frozen circuit.
- **Key rotation is a physical operation.** Chapter 04 burns the verification key into the auditor device's flash, so replacing a compromised setup means reflashing every auditor device in the field.

Taken together these argue for adopting the Merkle construction of §subsec:scaling-beyond-mvp immediately rather than later, since it is size independent, and for evaluating a transparent-setup system (a STARK, or a universal-setup scheme such as PLONK) on measured embedded cost before Groth16 hardens into the choice. That evaluation has not been done.

## Complexity and Measurement Status

A central architectural property of this design is that **verifier cost is independent of $`n`$**. Increasing the hazard set size increases prover work on the host or Raspberry Pi 4B, while the Cortex-M7 verifier always checks the same fixed-size public input vector.

|  |  |  |
| --- | --- | --- |
| **Metric** | **Asymptotic Scaling** | **Measured Value** |
| R1CS multiplications (vanishing product) | $`n - 1`$ | derived, not measured |
| R1CS constraints (outcome enforcement) | $`3`$ | derived, not measured |
| R1CS constraints (Pedersen openings) | $`O(n)`$ scalar multiplications, the dominant term | `not measured` |
| Proof size ($`\pi`$) | $`3`$ curve points, $`O(1)`$ | derived, not measured |
| Prover time (host / `eplepi`) | $`O(n \log n)`$ | `not measured` |
| Verifier time (`NUCLEO-H7A3ZI-Q`) | $`O(1)`$ in $`n`$ | `not measured` (Chapter 04) |

## Scaling Beyond the MVP

The $`O(n)`$ vector commitment and vanishing product are sufficient for the MVP primitive and for benchmarking the $`O(1)`$ Cortex-M7 verifier. Scaling to production hazard databases (millions of $`k`$-mers) requires replacing the flat vector with a sorted, ZK-friendly Merkle tree (for example, Poseidon) whose root $`\rho`$ is committed in $`C_{\mathrm{db}} = \mathrm{Commit}(\rho, r_{\mathrm{db}})`$. Non-membership of $`x`$ is then proven in $`O(\log N)`$ constraints by exhibiting two leaves $`(d_{\mathrm{lo}}, d_{\mathrm{hi}})`$ with $`d_{\mathrm{lo}} < x < d_{\mathrm{hi}}`$ and their Merkle authentication paths to $`\rho`$. Because the public inputs $`(C_{\mathrm{seq}}, C_{\mathrm{db}}, \mathrm{out})`$ remain unchanged, the embedded verifier interface in Chapter 04 does not change when upgrading the circuit.

**The adjacency has to be constrained, and saying “adjacent” does not constrain it.** An earlier statement of this plan called $`(d_{\mathrm{lo}}, d_{\mathrm{hi}})`$ “two adjacent leaves” and left it there. That is a soundness hole rather than an informality. Ordering alone gives the prover any two leaves straddling $`x`$, and a straddling pair that is not consecutive proves nothing: between a low leaf and a high leaf several positions away there is room for a leaf equal to $`x`$, so a prover holding a flagged $`x`$ exhibits a wide pair and obtains a valid non-membership proof.

Consecutiveness must therefore be enforced inside the circuit, not described outside it. The index of each leaf is a witness, both indices are range-checked against the tree size, and the circuit asserts $`i_{\mathrm{hi}} = i_{\mathrm{lo}} + 1`$ alongside the two authentication paths and the two inequalities. The boundary cases need their own treatment: an $`x`$ below the smallest leaf or above the largest has no straddling pair at all, so the tree is padded with sentinel leaves at $`-\infty`$ and $`+\infty`$, or the circuit admits an explicit first-or-last branch. Sortedness itself is a property of the committed tree that the circuit cannot check from one path pair, so it belongs to whatever process publishes $`C_{\mathrm{db}}`$, and that process is named nowhere yet (§subsec:encoding).

## Pitfalls

- **Adjacency described outside the circuit instead of constrained inside it**. Ordering alone lets the prover exhibit any two leaves straddling $`x`$, and a straddling pair that is not consecutive leaves room between them for a leaf equal to $`x`$, so a prover holding a flagged window obtains a valid non-membership proof. Both leaf indices have to be witnesses, range-checked against the tree size, with $`i_{\mathrm{hi}} = i_{\mathrm{lo}} + 1`$ asserted in the circuit alongside the two authentication paths.
- **The boundary cases of the straddling pair left unhandled**. A query below the smallest leaf or above the largest has no straddling pair at all, so the tree needs sentinel leaves at $`-\infty`$ and $`+\infty`$ or the circuit needs an explicit first-or-last branch. A construction exercised only on interior queries passes every test without once reaching the case that has no witness.
- **Sortedness assumed to be checked by the circuit**. One authentication path pair shows two leaves and their positions and says nothing about the order of the rest of the tree, so sortedness is a property of whatever process publishes $`C_{\mathrm{db}}`$. That process is named nowhere in this volume, which makes it a gap in the specification and not a detail of an implementation.
- **Setup randomness assumed to be gone because the ceremony was public**. A party retaining the trapdoor can produce a valid proof that a genuinely flagged sequence screened clear, against the real $`C_{\mathrm{db}}`$, undetectably and retroactively, which in an application whose whole purpose is an auditable record is the worst available failure. No ceremony participants are named anywhere in this volume.
- **The trusted setup treated as a one-time cost**. It is bound to one circuit and therefore to one hazard-set size $`n`$, so a list the Policy expects to carry expedited and provisional addition and removal of sequences forces a new circuit and a fresh ceremony at every size change, and each ceremony is a fresh opportunity for the preceding pitfall. Chapter 04 burns the verification key into flash, so rotation is a reflash of every auditor device in the field, and the size-independent Merkle construction of §subsec:scaling-beyond-mvp is better adopted at the start than retrofitted.
- **BN254 cited at its originally claimed 128-bit security**. The extended tower number field sieve and the later re-estimation of pairing key sizes put its concrete level at roughly 100 bits, and a document submitted in support of a regulatory compliance claim should not rest on a curve whose security category is contested in the literature. The same sieve costed against both curves leaves BLS12-381 about 25 bits ahead of BN254 \[[4](#references)\], and BLS12-381 is also the curve the predecessor volume specifies for its prover, so once that prover runs its outputs are byte-for-byte valid inputs here.
- **The vanishing product read as the circuit's dominant cost**. Its $`n - 1`$ multiplication constraints are cheap next to the Pedersen opening checks, whose $`O(n)`$ in-circuit scalar multiplications are the dominant term in Table the table above. Every entry in that table is derived or `not measured`, so that ordering is a statement about constraint counts and not a measurement of proving time.

<a id="references"></a>

## References

1. J. Groth. On the size of pairing-based non-interactive arguments. In *Advances in Cryptology-EUROCRYPT 2016*, LNCS 9666, pp. 305-326. Springer, 2016. <https://doi.org/10.1007/978-3-662-49896-5_11>.
2. S. Bowe. BLS12-381: New zk-SNARK elliptic curve construction. Electric Coin Company, 11 March 2017. <https://electriccoin.co/blog/new-snark-curve/>.
3. T. Kim and R. Barbulescu. Extended tower number field sieve: a new complexity for the medium prime case. In *Advances in Cryptology-CRYPTO 2016, Part I*, LNCS 9814, pp. 543-571. Springer, 2016. <https://doi.org/10.1007/978-3-662-53018-4_20>.
4. G. Botrel. Twisted Towers: fully costed special tower NFS attacks on BLS12-381 and BN254. IACR ePrint 2026/2831, 8 November 2026, revised 2 December 2026. <https://eprint.iacr.org/2026/2831>.
5. R. Barbulescu and S. Duquesne. Updating key size estimations for pairings. Journal of Cryptology **32**(4):1298-1336, 2019. <https://doi.org/10.1007/s00145-018-9280-5>.

---

[Previous](02-the-commitment-layer.md) &nbsp;&nbsp;|&nbsp;&nbsp; [Contents](../CONTENTS.md) &nbsp;&nbsp;|&nbsp;&nbsp; [Next](04-verifier-on-the-nucleo.md)
