# Artefact Guide

Use the smallest set of documents that gives the project adequate clarity and traceability. This is a toolkit, not a mandatory paperwork checklist.

| Artefact | What it records |
|---|---|
| PROJECT.md | Problem, owner, scope, constraints and success measures |
| DESIGN.md | System context, current/target design, boundaries and trade-offs |
| CAPABILITIES.md | Capability inventory, evidence, status and gaps |
| BEHAVIOURS.md | Observable behaviour, preconditions, postconditions and failures |
| ARCHITECTURE.md | Components, dependencies, interfaces and flows |
| DATA-MODELS.md | Entities, schemas, identifiers, persistence and versioning |
| API-CONTRACTS.md | Public/internal interfaces, invariants and compatibility |
| TEST-REQUIREMENTS.md | Verification strategy, scenarios and quality attributes |
| ACCEPTANCE.md | Measurable completion and release criteria |
| decisions/ | Decision records and rationale |
| sources/ | Source register, assessments and permitted evidence |
| comparisons/ | Cross-source capability comparisons |
| specifications/ | Implementation-neutral requirements and contracts |
| implementation/ | Work mapping, changes and implementation notes |
| assurance/ | Test results, reviews, provenance and release evidence |

## Evidence status

- **Verified:** directly supported by inspected implementation, executed tests or authoritative records.
- **Inferred:** reasoned from available evidence but not directly demonstrated.
- **Proposed:** a target, recommendation or design not yet implemented or verified.
- **Unknown:** evidence is insufficient.
- **Not applicable:** deliberately excluded with a recorded rationale.

Avoid using “verified” for a claim supported only by an untested design document.
