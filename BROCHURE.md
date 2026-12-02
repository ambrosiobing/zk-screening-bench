# zk-screening-bench: Non-Technical Overview

## The Problem

Benchtop DNA synthesizers are bringing nucleic acid synthesis directly into
academic laboratories, biotech facilities, and field settings. To prevent misuse,
synthesis orders must be screened against databases of regulated biological hazards.

Today, laboratories have two open-source options, and both leave a critical gap:

1. **Cloud-connected screening (SecureDNA)** protects the privacy of the customer's
   DNA sequence, but requires an internet connection or a physical token authorized
   by an external server.
2. **Local screening (IBBIS `commec`)** runs entirely inside the laboratory with no
   internet connection, but produces only a local log file. An outside auditor cannot
   prove that the screening check actually ran without inspecting sensitive sequence
   data or trusting the laboratory's word.

## What This Repository Provides

`zk-screening-bench` is an open-source research volume demonstrating **embedded
screening attestation**:

- The laboratory runs the screening check **locally.**
- A **zero-knowledge proof** is generated alongside the result.
- An auditor verifies the proof on inexpensive embedded hardware, confirming that the
  check ran against an accredited hazard database **without ever seeing the DNA
  sequence or the database.**

## Where This Applies

The need is not tied to one country or one rulebook. The same shape appears wherever
screening must happen locally and still be trusted afterwards: proprietary research
where the sequence itself is the valuable thing, university core facilities screening
on behalf of many research groups, multi-site consortia with no shared trusted server,
and any arrangement where raw sequence data cannot cross an institutional or national
boundary.

**A note on air-gapped and field laboratory settings.** NSTM-6 Tier 2 is a bounded
offline grace window for a machine that cannot temporarily reach its screening service,
gated on screening software remaining current. It is not a regime for permanently
disconnected equipment. Equipment that cannot receive screening software updates does
not qualify for Tier 2 under the Policy's own definition of when the window applies.

## Why Now

On **5 November 2026** the White House issued the *National Policy for Nucleic Acid
Synthesis Screening* (NSTM-6), which conditions federal research funding on buying
synthetic nucleic acids and benchtop equipment only from suppliers that screen, and
which moves the control point for benchtop devices from the order to the machine.

The Policy creates two tiers of device behaviour. Tier 1 is the normal case: the
machine checks with a verified screening service before synthesizing. **Tier 2 is
bounded offline operation**, for a machine that cannot reach that service. A Tier 2
machine may synthesize only within limits that NIST verifies, and must keep records
that it reconciles when it reconnects. The Policy also directs that a screening
service must not keep sequence or customer data beyond what the check requires.

NIST is given **90 days** from the Policy's release to issue the benchtop equipment
standards, including the technical means for offline synthesis. That falls in early
February 2027. Customers must be buying only compliant benchtop equipment by day 340,
in October 2027.

So there is a standard being written, right now, for machines that screen offline and
must later prove they did, without hoarding sequence data. A zero-knowledge
attestation answers that description by construction. `zk-screening-bench` publishes
an open specification of the primitive and real measurements of what it costs on
inexpensive hardware, while the question is still open.

This project is not that standard, does not anticipate its contents, and was not
requested by anyone drafting it.

## Why Open Source

Biosecurity compliance infrastructure must be trusted by laboratories, device
manufacturers, and regulators simultaneously. Publishing the specification, circuit,
verifier firmware, and power measurements under the MIT license ensures that anyone
can audit the mathematics, reproduce the hardware benchmarks, and integrate the
primitive without proprietary lock-in.

## Scope and Boundaries

This project builds the cryptographic verification layer only. It contains **no
biological sequences** and **no hazard databases.**

A cryptographic proof confirms that a software check ran honestly on the inputs it
committed to. It does not vet the customer, report anything to any authority, keep
archival records, or stop someone from physically loading a different sequence into the
machine. Those are real requirements and they need customer vetting, tamper-resistant
hardware, accredited database governance and institutional oversight. This work is
designed to sit alongside all of that, never to replace any of it.

Nothing here has been verified by NIST or any other authority, and nothing in it has
yet been run on a board.
