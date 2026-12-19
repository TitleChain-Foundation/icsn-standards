# Sovereign intelligence — companion test plan
Draft — Pending approval of M5-CV credentialed reviewer. Synthetic expected results only; not executed tests.

| ID | Synthetic input | Expected |
|---|---|---|
| GOV-01 | Federal constitutional monarchy | Both dimensions retained; no inferred rights |
| GOV-02 | Overlapping tribal/state/federal rules | Record all applicable authorities; unresolved conflict referred |
| GOV-03 | Missing rights evidence | Unknown, not pass |
| SIC-01 | Same base model with two brands | Shared lineage recorded; not independent replication |
| SIC-02 | Model version changed | Prior approval not automatically inherited |
| SIC-03 | Required delegation revoked | Consequential action denied |
| SIC-04 | Closed weights | Observability limitation recorded |
| RIC-01 | Valid digest, incorrect calculation | Integrity pass, correctness fail |
| RIC-02 | Correct result, unauthorized data | Conformance fails |
| MATH-01 | e0=1, rho=0.8, epsilon=0.02, n=2 | Bound 0.676 |
| MATH-02 | rho=1, epsilon=0.02, n=2, e0=1 | Bound 1.04; geometric quotient not applicable |
| MATH-03 | Negative disturbance bound | Invalid |
| ROIC-01 | Incremental discounted value 20, capital 100 | Illustrative ratio 0.2 |
| ROIC-02 | Capital zero | Undefined; no fabricated result |
| RIGHTS-01 | Mandatory rights failure and high efficiency | No compensating pass |
| ACCESS-01 | Independent licensed implementation without M5 account | No registration prerequisite imposed by this proposal |

## Proposed machine-readable profile fields
profile_id, version, maturity, source_revision, jurisdiction_assertions[], applicable_rule_refs[], authority_evidence_refs[], model_artifact_ref, lineage_refs[], runtime_ref, substrate_class, configuration_digest, license_refs[], observability_limits[], intended_scope, test_suite_version, evidence_refs[], gate_results[], decision, reviewer_ref, effective_interval, appeal_ref.

Each assertion includes source, issuer, validity interval and uncertainty. Gate states: pass, fail, unknown, not_applicable (with rationale). Mandatory unknown blocks a consequential authorization claim. No personal identifiers or secrets in public fixtures.

## Review checklist
- [ ] Allocate RFC number and reconcile proposed identifiers.
- [ ] Verify exact prior Lemnia/ROIC formulas and G00–G15 mappings.
- [ ] Verify original research sources and dates; separate developer claims from replication.
- [ ] Convert synthetic examples into versioned machine-readable vectors and run independent implementations.
- [ ] Review privacy, accessibility, security, ethics, legal and licensing boundaries.
- [ ] Open public discussion and record objections.
- [ ] Obtain scoped M5-CV credentialed reviewer decision and separate ICSN steward decision.
- [ ] Prepare downstream M5POD/M5ARTE, research register, legislative and index updates in their owning repositories.
- [ ] Publish immutable release manifest only after appropriate approval.

No tests have been executed by this document. No private records or production designs are included.
