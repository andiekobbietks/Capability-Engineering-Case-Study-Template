# Capability Engineering Case Study

A reusable, project-level workspace for applying the Capability Engineering Framework (CEF) to an existing product, codebase, service or technical problem.

This repository is a **GitHub template**, not the CEF methodology repository. It gives each investigation its own place for project context, design understanding, capability inventories, evidence, comparisons, decisions, specifications, implementation records and assurance.

**There is no predetermined deliverable.** A case study may result in improvements to an existing system, new features, architectural changes, reusable components, libraries, services, products, operational procedures or documentation. An SDK is one possible outcome when the evidence and engineering justify it, not the default objective.

## Start a case study

1. Use this repository as a template to create a project-specific repository.
2. Complete [PROJECT.md](PROJECT.md) before beginning research.
3. Record the authoritative owned repository and baseline commit.
4. Establish the question, scope, constraints and measurable outcomes.
5. Register external reference sources and assess permissions before inspection or execution.
6. Record the current system as verified, inferred, proposed or unknown.
7. Discover and extract capabilities from permitted evidence.
8. Compare sources and record reuse, adaptation, independent implementation, defer or reject decisions.
9. Turn decisions into requirements, designs, implementation work and tests.
10. Preserve the evidence trail through acceptance and assurance.

See [the workflow](docs/WORKFLOW.md) and [the artefact guide](docs/ARTEFACT-GUIDE.md).

## Core traceability

`reference source → source assessment → evidence → capability → comparison → reuse decision → requirement → design decision → implementation → test → assurance`

Not every project needs every stage. Where a stage is not applicable, record why rather than silently omitting traceability.

## Suggested structure

```text
case-study/
├── PROJECT.md
├── DESIGN.md
├── CAPABILITIES.md
├── BEHAVIOURS.md
├── ARCHITECTURE.md
├── DATA-MODELS.md
├── API-CONTRACTS.md
├── TEST-REQUIREMENTS.md
├── ACCEPTANCE.md
├── decisions/
├── sources/
│   ├── register/
│   ├── assessments/
│   └── evidence/
├── comparisons/
├── specifications/
├── implementation/
├── assurance/
└── docs/
```

Create only the artefacts needed. The structure is a guide, not a paperwork quota.

## Relationship to CEF

CEF holds the canonical methodology, schemas and reusable procedural skills. This template holds the evidence and engineering record for one project. Reference the exact CEF commit or release used by the case study; do not casually copy and independently modify canonical procedures.

CEF repository: https://github.com/andiekobbietks/Capability-Engineering-Framework

## Important distinctions

- A repository being public does not automatically grant permission to copy, execute or redistribute its contents.
- A fork does not grant rights beyond the upstream licence and applicable terms.
- Agent instructions and `SKILL.md` files are procedural guidance, not technical security boundaries.
- Clean-room implementation requires a defined process and evidence; it must not be claimed merely because code was rewritten.
- A completed template is not proof of legal clearance, security, correctness or release readiness.

## Status vocabulary

Use explicit labels: **verified**, **inferred**, **proposed**, **unknown**, and **not applicable**. Keep facts, interpretations and plans distinguishable.

## Licence

Choose and add a licence appropriate to the intended reuse of this template. Do not assume that the licences of investigated source repositories apply to this template or to case-study outputs.
