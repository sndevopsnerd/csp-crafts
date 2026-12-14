---
applicability_contexts:
  - "A CAB or change review covers a change, outage plan or continuity plan that relies on a manual fallback or workaround."
  - "A post-incident review where staff recorded work in spreadsheets, paper or email during an outage and re-entered it afterwards."
  - "Demonstrating the CSP capture and share workflow with a clearly labelled synthetic Craft."
csp_spec: "0.19.0"
description: "SYNTHETIC DEMO, NOT REAL-WORLD VALIDATED (derived from two fictional PIRs): when staff keep working in a manual workaround during an outage, declaring recovery at service restoration leaves re-entry duplicates and gaps unless exit, shared key, owner and acceptance check were defined beforehand."
exclusion_contexts:
  - "Any decision that needs validated, real-world evidence: this Craft is not validated and must not be cited as such."
  - "Outages with no out-of-system work, or fully idempotent re-submission such as queued messages with unique keys."
id: "craft_0d0rkjyaqt8a794dmgetyqmenj"
kinds:
  - "procedure"
name: "synthetic-demo__workaround-exit-reconciliation-review"
provenance:
  -
    action: "created"
    at: "2026-12-14T14:38:05.613Z"
    by: "local/c9ccbef507ce"
    environment:
      csp.client.name: "cli"
      csp.client.version: "0.19.0"
  -
    action: "revised"
    at: "2026-12-14T14:54:10.456Z"
    by: "local/c9ccbef507ce"
    environment:
      csp.client.name: "cli"
      csp.client.version: "0.19.0"
    parent: "sha256:261edbea8ce6aa1065dee364dc1ffe90e8d398c9f31d3870456db0248700f795"
tags:
  - "synthetic-demo"
  - "not-validated"
  - "fictional-source"
  - "business-continuity"
  - "change-review"
  - "incident-review"
---

**SYNTHETIC DEMONSTRATION CRAFT. Not validated against any real incident.** It was derived from two fictional post-incident reviews (a retail ordering outage and an insurance claims outage). They share structure and wording, so treat them as one scenario, not two independent confirmations. The coarse lesson below is standard continuity and failback practice. It is offered as a review checklist, not as a discovery.

## Questions to ask in a CAB or change review

For any plan that relies on a manual workaround:

1. Where is the out-of-system work recorded, and by whom?
2. Does each manual record carry a key the system of record can check? If the system generates the official ID, what bridging key is defined in advance?
3. Who owns confirming every manual record was entered exactly once, and none missed?
4. Is "recovered" defined as service availability, or as verified transaction completeness?
5. Is there a formal acceptance check before the workaround is closed?
6. Has the return to normal been rehearsed, not just the outage mode?

## Unvalidated hypotheses (do not rely on them)

- **H1, success-criterion trap.** [Inference] A workaround judged successful only because work continued hides the exit risk. Both PIRs show recovery declared before reconciliation and no acceptance gate. Neither shows the causal link. Disproved by workarounds with exit criteria that failed the same way, or continuity-only criteria with clean re-entry.
- **H2, decentralized-capture amplifier.** [Inference] Separate local records worsen consolidation beyond the effect of a missing shared key. Both PIRs show decentralization and a missing key together, so the effect cannot be separated. Disproved by central capture without a key failing equally, or keyed decentralized capture reconciling cleanly.

## Evidence limits

- [Fact] Both sources are fictional and unquantified: no counts, durations or costs.
- To justify a production Craft: several real, independent incidents (including outside retail and IT) with recorded workaround acceptance criteria, closure criteria, counted re-entry outcomes, key and owner presence, and contrast cases.
- Created for a controlled CSP workflow demonstration. Share only to a store whose audience understands it is synthetic.
