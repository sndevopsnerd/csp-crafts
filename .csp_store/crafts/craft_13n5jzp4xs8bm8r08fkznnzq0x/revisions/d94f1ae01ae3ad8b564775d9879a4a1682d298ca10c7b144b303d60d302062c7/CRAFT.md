---
applicability_contexts:
  - "A CAB or change review covers a DNS record change, DNS migration or hostname change."
  - "A CAB or change review covers retiring a service, server or endpoint whose hostname other systems may still call."
csp_spec: "0.19.0"
description: "DEMONSTRATION LESSON, NOT FROM A VERIFIED INCIDENT: changing or retiring a DNS record or hostname breaks any application, job or integration that still references the old name unless its dependents were identified first; five CAB questions test the change record for this."
id: "craft_13n5jzp4xs8bm8r08fkznnzq0x"
kinds:
  - "procedure"
name: "synthetic-demo__dns-old-hostname-dependents-before-change"
provenance:
  -
    action: "created"
    at: "2026-12-14T20:00:56.956Z"
    by: "github.com/sndevopsnerd"
    environment:
      csp.client.name: "cli"
      csp.client.version: "0.19.0"
tags:
  - "cab"
  - "dns"
  - "change-management"
---

# The Old Address Is Still in Someone's Phonebook

**Evidence status:** General operational lesson.

**Provenance:** a general operational lesson written for demonstration purposes. It is not a finding from a verified incident and cites no incident evidence, statistics or financial impact. It does not claim to be novel.

**Lesson:** before changing or retiring a DNS record, identify the applications and services that still depend on the old hostname. A hostname can live on in configuration files, scheduled jobs, certificates, allow-lists, partner integrations and people's bookmarks long after the owning team stopped thinking about it.

## Five CAB review questions

1. Who or what still uses the old hostname?
2. Have dependent applications been identified?
3. Have DNS cache and TTL implications been considered?
4. Is the old destination available for rollback?
5. Who confirms that the migration is complete?

## Applies to

DNS migrations, hostname changes and service retirements.

## Evidence a CAB manager should request

- **Q1-2:** a dependency list naming each consumer and its owner, with the source it came from (for example DNS query logs, CMDB relationships, configuration search, owner attestation). Ask how complete the source is.
- **Q3:** the current TTL, when it will be lowered, and the stated wait before cutover. Caching resolvers and clients can hold the old answer until TTL expiry or longer.
- **Q4:** confirmation that the old destination stays running, and the exact rollback step, until the agreed close date.
- **Q5:** a named confirmer, an observable completion check (for example no remaining queries for the old name over an agreed period) and a date.

Treat "no dependents found" as a claim to test, not an answer: ask how it was established.

## Limitations

- The questions prompt review. They do not find dependents on their own, and a log-based list misses consumers that call rarely (quarterly or annual jobs).
- Not applicable to a record with no consumers, such as a brand-new name never published, or a purely internal test name. Say so in the change record rather than skipping the questions silently.
- Scale the depth of evidence to risk. A low-risk, easily reversed change may need only brief answers.
- Rollback availability (Q4) does not apply when the old destination is being decommissioned for a security or compliance reason. Record that as an accepted risk with an owner.
- This lesson is untested in practice here. Validate it against real change history before relying on it.
