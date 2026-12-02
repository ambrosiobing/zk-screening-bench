# Chapter 4. Verifier on the Nucleo

> **Topic:** Embedded

## Verifier on the Nucleo

## Target Hardware Platform

To demonstrate that an independent auditor or regulator can validate a screening attestation on low-cost, self-contained hardware, the proof verifier targets an STMicroelectronics `NUCLEO-H7A3ZI-Q` development board carrying an STM32H7A3ZI microcontroller (280 MHz ARM Cortex-M7 core).

Nothing specified in this chapter has been built or measured. The board has been acquired, the UM2408 wiring procedure has been read, and the target part has been confirmed in silicon, but no pairing implementation has been compiled for this target, and no verification has been executed on the board.

This platform satisfies two experimental requirements:

1. **Isolated power measurement:** The Nucleo board exposes the microcontroller's supply rail via its current-measurement jumper, documented in UM2408, allowing a Nordic Power Profiler Kit II (PPK2) to meter the STM32H7A3ZI core domain independently of the on-board ST-LINK debugger.
2. **Deterministic execution:** Running bare-metal (`no_std`) firmware without an operating system or network stack eliminates background scheduling jitter during cryptographic verification.

The choice of an auditor-side device that costs tens rather than thousands of currency units is part of the argument and not an accident of what was on the bench. An attestation scheme whose verification requires a workstation concentrates the ability to audit in whoever owns workstations.

## Firmware Architecture and Verification Pipeline

Proof generation and proof verification are strictly separated across the bench hardware:

1. **Off-board proving (authoring host or Raspberry Pi 4B `eplepi`):** The prover compiles the R1CS screening circuit (Chapter 03), executes the trusted setup to produce the proving key $`\mathrm{pk}`$ and verification key $`\mathrm{vk}`$, evaluates $`\mathrm{screen}(x, \mathbf{d})`$, and generates the Groth16 proof $`\pi`$.
2. **Static key provisioning:** The serialised verification key $`\mathrm{vk}`$ is embedded directly into the Cortex-M7 firmware image at compile time, modelling an auditor device provisioned with the verification key for an accredited screening circuit.
3. **On-board verification (`NUCLEO-H7A3ZI-Q`):** The firmware deserialises the attestation payload $`(C_{\mathrm{seq}}, C_{\mathrm{db}}, \mathrm{out}, \pi)`$, verifies subgroup membership of the curve points, computes the public-input multi-scalar multiplication, and evaluates the pairing check.

For isolated energy benchmarking, the test attestation vector is compiled into flash alongside $`\mathrm{vk}`$ so that UART or USB framing overhead does not contaminate the current trace. A subsequent integration configuration accepts $`(C_{\mathrm{seq}}, C_{\mathrm{db}}, \mathrm{out}, \pi)`$ over a serial interface from the host.

**A pairing implementation is the open risk in this chapter.** The predecessor volume \[[1](#references)\] records that the NUCLEO-H7A3ZI-Q has no pairing build, and porting a `no_std` pairing implementation to it is real work. That work is the substance of this chapter rather than a detail of it, and if any part of the minimum viable release slips, this is the part that slips. Nothing here should be read as reporting that a pairing verifier already runs on this board.

## Bench Wiring and Measurement Protocol

Energy per verification is measured using the Nordic PPK2 connected across the current-measurement jumper on the `NUCLEO-H7A3ZI-Q`:

**IDD header isolation must be verified on the board before any current figure is trusted.** UM2408 describes removing the IDD jumper cap and connecting an external supply across the header to isolate the MCU supply domain from the ST-LINK regulator, so that the PPK2 meters only the STM32H7A3ZI core domain. Whether this isolation is actually achieved depends on whether a secondary current path exists through any other shared ground or supply trace on the populated Nucleo board. This should be verified with a multimeter before the first PPK2 session, and the isolation check should be recorded in the bench log alongside the first measurement. If a secondary path exists, the instrument reads the sum of two domains and every sub-stage figure is wrong. Expect this check to take approximately one hour the first time it is performed with the UM2408 schematic.

- **Supply configuration:** The jumper cap is removed. The PPK2 operates in Source Meter Mode, supplying regulated $`3.3\,\mathrm{V}`$ directly to the microcontroller side of the header while sampling instantaneous current.
- **Window synchronisation:** Prior to calling the Groth16 verification routine, the firmware drives a dedicated GPIO pin high, executes the verifier, and drives the pin low immediately upon return. This digital signal is routed to a PPK2 logic input so that post-processing integrates current strictly over the verification window, excluding reset, clock tree initialisation, and idle loops.
- **Cycle counting:** In parallel with PPK2 current logging, the ARM Data Watchpoint and Trace (DWT) cycle counter records the CPU cycle count of the verification function. Two independent instruments measuring the same interval is what makes a disagreement visible; a single number has nothing to disagree with.

## Verification Latency and Resource Status

All hardware execution metrics remain unpopulated in this initial specification and will be recorded once the circuit in Chapter 03 is compiled to the `thumbv7em-none-eabihf` target and executed on the bench.

|  |  |  |
| --- | --- | --- |
| **Metric** | **Instrument / Method** | **Measured Value** |
| Verifier flash footprint | Cargo `size` (`thumbv7em-none-eabihf`) | `not measured` |
| Peak verifier SRAM usage | Stack and static allocation analysis | `not measured` |
| Verification cycle count | Cortex-M7 DWT cycle counter | `not measured` |
| Verification wall-clock latency | DWT cycles at 280 MHz, PPK2 GPIO window | `not measured` |
| Verifier energy per proof | Nordic PPK2 via the UM2408 jumper | `not measured` |
| Prover energy (host or `eplepi`) | PPK2 cannot meter a Pi supply rail; INA219 or USB-C meter could | `not measured` |

## Minimum Viable Release Gate

In accordance with this volume's authoring conventions, the minimum viable release is complete when:

1. Chapters 01, 03 and 04 are published with green continuous integration checks;
2. A valid Groth16 proof generated on the host verifies on the `NUCLEO-H7A3ZI-Q`; and
3. At least one energy-per-proof cell in Table the table above is replaced with a real measurement naming the PPK2 and the measurement date.

Condition 2 is the one that can fail for reasons outside the author's control, because it depends on a pairing implementation fitting the part's flash and SRAM. If it fails, the honest outcome is a chapter reporting the footprint that did not fit and the reason, which is a result. A chapter reporting that the measurement is pending indefinitely is not.

## Pitfalls

- **The IDD header assumed to isolate the microcontroller supply domain**. UM2408 describes removing the jumper cap and supplying the header externally, but whether isolation is achieved depends on whether a secondary current path exists through some other shared ground or supply trace on the populated board. If one does, the instrument reads the sum of two domains and every sub-stage figure is wrong. The check is a multimeter on the board before the first PPK2 session, recorded in the bench log alongside the first measurement, and it takes about an hour the first time with the UM2408 schematic open.
- **Serial framing left inside the metered window**. UART or USB transport of the attestation payload draws current that has nothing to do with Groth16 verification, which is why the energy configuration compiles the test attestation vector into flash alongside the verification key and leaves the serial path to a separate integration configuration.
- **A single instrument trusted on a number it alone produces**. The ARM DWT cycle counter records the same interval the PPK2 logic input brackets, and two independent instruments measuring one interval is what makes a disagreement visible. One number has nothing to disagree with.
- **This chapter read as reporting a working verifier**. No pairing implementation has been compiled for this target and no verification has run on the board; the part has been confirmed in silicon and the UM2408 wiring procedure has been read, and that is the whole of it. Porting a `no_std` pairing implementation is the substance of this chapter, and it is the part of the minimum viable release that slips first if any part slips.
- **A footprint that does not fit treated as a non-result**. Release condition two depends on a pairing implementation fitting the part's flash and SRAM, which is outside the author's control. A chapter reporting the footprint that did not fit, and the reason, is a result; a chapter reporting a measurement pending indefinitely is not.
- **The verification key treated as configuration**. It is serialised into the firmware image at compile time, so replacing the key of a compromised or superseded circuit is a reflash of every auditor device rather than an update pushed to one.

<a id="references"></a>

## References

1. J. A. Pagaran. Embedded zero-knowledge model checking. <https://github.com/ambrosiobing/embedded-zkmc>, Wednesday 2 December 2026.

---

[Previous](03-the-screening-circuit.md) &nbsp;&nbsp;|&nbsp;&nbsp; [Contents](../CONTENTS.md) &nbsp;&nbsp;|&nbsp;&nbsp; [Next](05-energy-per-proof.md)
