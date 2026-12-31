# Case-Study Workflow

This workflow is iterative. Do not treat it as a rigid waterfall or complete stages mechanically when they do not apply.

1. **Frame the problem.** Define the problem, intended outcomes, scope, constraints and success measures.
2. **Establish the baseline.** Identify the owned repository, branch, commit, runtime and current behaviour.
3. **Plan research.** Form research questions and identify candidate reference repositories.
4. **Register and assess sources.** Record identity, ownership, provenance, licence, terms and permitted activities before proceeding.
5. **Gather evidence.** Inspect only what the assessment permits. Pin revisions and preserve precise file, symbol, test or documentation references.
6. **Discover capabilities.** Identify outcomes and behaviours, not merely files, classes or feature names.
7. **Extract and classify.** Record capability boundaries, inputs, outputs, dependencies, failure modes, limitations and confidence.
8. **Compare.** Distinguish equivalent, overlapping, complementary, conflicting and unique capabilities.
9. **Decide.** For each relevant capability choose reuse, adapt, independent implementation, defer or reject, with rationale.
10. **Specify.** Convert selected outcomes into implementation-neutral requirements, contracts and acceptance criteria.
11. **Design and implement.** Apply the decision to the owned project. Keep source-derived knowledge and implementation provenance traceable.
12. **Verify.** Test normal, boundary, failure, recovery and compatibility behaviour.
13. **Assess the outcome.** Decide whether the right result is an improved feature, architecture, component, library, service, product, procedure, documentation or no change.
14. **Productise only if justified.** A reusable package or SDK is optional. Require stable contracts, demonstrated demand, clear boundaries, tests, versioning and support ownership.
15. **Close the case study.** Record results, deviations, residual risks, lessons and follow-on work.

## Decision vocabulary

- **Reuse:** incorporate a source capability where rights and technical suitability are established.
- **Adapt:** modify or integrate a permitted capability.
- **Independent implementation:** implement against a neutral specification without copying restricted expression or implementation.
- **Defer:** insufficient evidence, priority or readiness.
- **Reject:** unsuitable, impermissible or not worth pursuing.

## Evidence discipline

Every material conclusion should be traceable to evidence or explicitly marked as an inference, proposal or unknown. A public repository, a fork, or a passing build alone does not establish permission, correctness or security.
