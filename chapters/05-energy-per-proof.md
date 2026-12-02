# Chapter 5. Energy per Proof

> **Topic:** Bench

## Energy per Proof

## Motivation and Measurement Boundary

In air-gapped, field-deployed, or portable audit settings, an independent verifier may operate on battery power or within a constrained energy budget. Latency alone does not capture the operational cost of verification on embedded hardware; energy per verification event, $`E_{\mathrm{verify}}`$ in millijoules, is what determines battery lifetime and thermal envelope.

In accordance with this volume's measurement conventions, the bench boundary is fixed and stated before any number is reported:

- **Metered target:** Only the `NUCLEO-H7A3ZI-Q` verifier (STM32H7A3ZI, 280 MHz Cortex-M7) is metered, using a Nordic Power Profiler Kit II (PPK2) connected across the board's current-measurement header documented in UM2408.
- **Excluded workload:** Proof generation and commitment computation run on the authoring host or Raspberry Pi 4B (`eplepi`). The PPK2 cannot meter a Raspberry Pi supply rail, so prover energy is `not measured` in the current bench configuration. This is an instrument-against-bench-configuration limitation, not a deliberate exclusion: a USB-C power meter or an INA219 shunt monitor on the Pi's supply input could measure it in a later session.

**Prover-to-verifier energy ratio, stated as a prior expectation.** Published Groth16 proving times for circuits of the complexity in Chapter 03 on a Cortex-A72 (the `eplepi` core) range from several seconds to tens of seconds, depending on constraint count and implementation. Verifier times on comparable Cortex-M7 parts at this frequency are expected to be in the hundreds of milliseconds. The energy ratio follows approximately from the ratio of active current (Cortex-A72 at $`\sim 1.5\,\mathrm{W}`$ load versus Cortex-M7 at $`\sim 10`$-$`30\,\mathrm{mW}`$ active) multiplied by the time ratio: on these priors the prover draws roughly two to three orders of magnitude more energy per proof than the verifier. This expectation is recorded before measurement so that it can be wrong in public. Any measured result that inverts it should be treated as evidence of a measurement error rather than a circuit anomaly until the instrumentation is audited.

## Instrumentation and Energy Integration Model

The PPK2 operates in Source Meter Mode, supplying a regulated $`V_{\mathrm{DD}} = 3.30\,\mathrm{V}`$ to the microcontroller supply domain while isolating the on-board debugger. Current samples $`I_k`$ are recorded at the PPK2's native sampling rate of $`f_s = 100\,\mathrm{kS/s}`$, so $`\Delta t = 10\,\mu\mathrm{s}`$, with automatic range switching across its internal measurement ranges.

A dedicated GPIO pin is driven high immediately before entering the Groth16 verification routine and low immediately upon return. This signal feeds a PPK2 digital input, defining the discrete sample window $`[k_{\mathrm{start}}, k_{\mathrm{end}}]`$ of duration:

```math
T_{\mathrm{verify}} = (k_{\mathrm{end}} - k_{\mathrm{start}} + 1)\,\Delta t.
```

From the captured trace, two energy quantities are defined:

```math
\begin{aligned}
E_{\mathrm{total}} &= V_{\mathrm{DD}} \sum_{k=k_{\mathrm{start}}}^{k_{\mathrm{end}}} I_k \,\Delta t, \\
  E_{\mathrm{net}} &= V_{\mathrm{DD}} \sum_{k=k_{\mathrm{start}}}^{k_{\mathrm{end}}} (I_k - I_{\mathrm{idle}})\,\Delta t,
\end{aligned}
```

where $`I_{\mathrm{idle}}`$ is the mean baseline current measured over a $`100\,\mathrm{ms}`$ spin-wait window at the same core clock frequency immediately before verification.

Both are reported. $`E_{\mathrm{total}}`$ is the energy the microcontroller actually drew during the window, which is what a battery sees. $`E_{\mathrm{net}}`$ is the increment attributable to cryptographic execution above active idle, which is what survives comparison with a different part whose idle draw differs. Reporting only one invites the reader to assume it is the other.

## Verification Sub-Stage Attribution

To isolate which operations dominate consumption, the verification pipeline is partitioned into three sequential stages, each bracketed by GPIO edges or DWT checkpoints:

1. **Deserialisation and subgroup validation:** Parsing the curve points in $`(C_{\mathrm{seq}}, C_{\mathrm{db}}, \pi)`$ and verifying prime-order subgroup membership.
2. **Public-input multi-scalar multiplication:** Computing the linear combination of verification-key elements weighted by $`(C_{\mathrm{seq}}, C_{\mathrm{db}}, \mathrm{out})`$. Because the public input arity is fixed, this cost is $`O(1)`$ in the hazard set size $`n`$.
3. **Pairing evaluation:** The Miller loop and final exponentiation for the Groth16 check.

The prior expectation, recorded before measurement so that it can be wrong in public, is that stage 3 dominates and that stage 1 is not negligible on this part because subgroup validation involves scalar multiplication rather than only parsing.

**Auto-ranging hazard for sub-stage attribution.** The PPK2 switches measurement ranges automatically based on the magnitude of the current draw. A range transition that falls inside a GPIO-bracketed sub-stage window introduces a discontinuity in the recorded current trace at the switching moment, which the integration formula treats as a true current step. If stage 1 (low current, mostly register parsing) transitions into stage 3 (high current, pairing arithmetic) during a single bracketed window, the range switch at the boundary inflates the high-current stage's integrated value. Sub-stage figures must therefore be checked for range-transition artefacts by inspecting the raw sample stream alongside the GPIO edges, not by reading only the integrated totals. Any sub-stage claim that rests solely on the integrated PPK2 output without this check should be treated as unreliable.

## Energy Benchmark Results

No bench measurement has been executed. Every cell below is populated once the firmware from Chapter 04 is flashed to the `NUCLEO-H7A3ZI-Q` and metered over $`N \ge 30`$ consecutive verification runs.

|  |  |  |  |
| --- | --- | --- | --- |
| **Metric** | **Instrument / Method** | **Value** | **Date** |
| Supply voltage $`V_{\mathrm{DD}}`$ | PPK2 Source Meter | `not measured` | `not measured` |
| Baseline idle current $`I_{\mathrm{idle}}`$ | PPK2, $`100\,\mathrm{ms}`$ spin window | `not measured` | `not measured` |
| Mean active current $`\bar{I}_{\mathrm{verify}}`$ | PPK2, GPIO-gated window | `not measured` | `not measured` |
| Verification duration $`T_{\mathrm{verify}}`$ | PPK2 logic trace, DWT cycles | `not measured` | `not measured` |
| Total energy per proof $`E_{\mathrm{total}}`$ | PPK2 discrete integral | `not measured` | `not measured` |
| Net energy per proof $`E_{\mathrm{net}}`$ | PPK2 incremental integral | `not measured` | `not measured` |
| Prover energy (host or `eplepi`) | Out of scope, unmetered | `not measured` | `not measured` |

## Pitfalls

These are the threats to validity of this chapter's measurements and the reporting rules that follow from them. Each names the trap and the thing that catches it.

- **A PPK2 range transition inside a bracketed window read as a current step**. The instrument switches measurement ranges automatically on the magnitude of the draw, and a switch falling inside a GPIO-bracketed sub-stage introduces a discontinuity that the integration formula treats as real signal, inflating the high-current stage at a stage boundary. Sub-stage figures have to be checked against the raw sample stream alongside the GPIO edges, and any sub-stage claim resting on the integrated output alone is unreliable.
- **One of the two energy figures reported on its own**. Both are reported, and for different reasons: $`E_{\mathrm{total}}`$ is the energy a battery actually sees over the window, while $`E_{\mathrm{net}}`$ is the increment above active idle that survives comparison with a part whose idle draw differs. Reporting either alone invites the reader to assume it is the other.
- **An energy figure quoted without its clock configuration**. Energy per proof depends on the system clock, the voltage scaling range, the instruction and data cache state and the flash wait states, so every clock-tree parameter is recorded verbatim alongside any populated cell. A figure without that configuration is not reproducible and should not be cited.
- **A sub-stage difference claimed inside the instrument's tolerance**. The PPK2's average-current accuracy is specified within a tolerance that is wide relative to the differences between the three sub-stages, so a claim that one stage costs more than another is a claim about the instrument unless it exceeds that tolerance. The parallel DWT cycle count is the deterministic cross-check on run-to-run variance.
- **A single run reported as a measurement**. One run yields a number and no dispersion, and a mean presented without its spread invites a comparison it cannot support, so every populated cell comes from $`N \ge 30`$ consecutive runs with the spread reported beside it.
- **A result inverting the prover-to-verifier ratio accepted as a finding**. The prior recorded above, before any measurement, is that the prover draws roughly two to three orders of magnitude more energy per proof than the verifier. A measured inversion of that is evidence of a measurement error until the instrumentation has been audited, rather than evidence of a circuit anomaly.
- **Verifier energy summed with an estimated prover figure**. The metered number characterises the auditor's verification step and nothing else, so it must not be added to an unmetered prover estimate, scaled to another part, or presented as end-to-end system energy for a synthesizer.

---

[Previous](04-verifier-on-the-nucleo.md) &nbsp;&nbsp;|&nbsp;&nbsp; [Contents](../CONTENTS.md) &nbsp;&nbsp;|&nbsp;&nbsp; [Next](25-appendix.md)
