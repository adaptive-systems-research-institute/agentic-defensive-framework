# Changelog

Changes to the specification, newest first. Documents written to a version carry it in their `spec` field, as `adf/0.1`.

## 0.1.0-draft.2, 13 December 2026

Answers to the questions that planning the first implementation raised. Documents still carry `adf/0.1`.

- **Order of evaluation.** Validation comes before the pause switch, and the pause switch ends the evaluation when it is on. A precondition that is false or cannot be read refuses the request. `advise` is an outcome of its own. No grant applies when reach is unknown. The rule that keeps an action with nothing to end away from A2 covers only actions that change state.
- **Strength.** The gate computes it for a request, from the findings whose subject is the target. A finding class marks its deterministic producers, and mechanical strength needs the check run again. The estate map holds each source of telemetry with what feeds it.
- **Regret band.** The high-band tests apply only to an action that changes state. The three thresholds are stated as comparisons. Preparation, the rule for an untested undo and the rule for value destroyed are each defined.
- **Reach.** The reach rule is the target alone or the target with its dependents. A count argument adds to it, and an asset another argument names is outside it. An address two assets carry cannot be resolved. A record past its freshness limit makes reach unknown.
- **Rate limit.** It is the number of actions in an hour after which each further one needs a person's approval. An approved action runs at the limit and is counted. The count covers the last hour and the decisions still valid.
- **Leases.** A lease runs from execution. The end at expiry belongs to the action: it needs no approval, runs while the pause switch is on and is not counted.
- **Approval.** An approval names the decision that asked for it. A rejection ends a request. Approvers are people in the list of signers. A decision to allow stays valid for a time the defaults set, shipped as five minutes.
- **Tightening and loosening.** A restriction and a lift are document kinds. The gate keeps a grant's state. Every signed document except a grant names the version it replaces.
- **Hashes and signatures.** The canonical form, what a signature covers, the form of a signature entry, the list of signers as a document, the policy digest and the ledger key are defined.
- **Evidence.** One record for each event, each naming its decision.
- **Formats.** YAML 1.2 with no floating-point numbers, times to the second in UTC, and typed identifiers. An action type gains `arguments`, `changes_state`, `preparation`, `no_value_for`, `reach_count` and `unverifiable`, and its preconditions and verification are conditions. An asset gains `source`, `confirmed` and `fresh_for`. A lock gains `id`. The defaults gain `decision_valid_for`. A decision gains `advise`, `refusal`, the levels in `raised_by` and `lowered_by`, a fixed form for `errors`, and the full set of computed values. A request's target carries its action type's target as a type prefix.
- **Properties, profiles and measures.** A property keeps a result for each asset. Profiles are defined by the functions an implementation covers. The measures say how to treat a zero denominator, an unverified result and a missing label.
- **Later.** Examples for the promotion record, the layer, the grant proposal and the tool pin. L3 defines working hours. L4 has the receiving interface set the origin. L5 and L6 cover requests that cite several findings. L9 adds `keeps_expiry` and `closes`. L10 defines the hash. L11 says which decoy action carries a lease.
- **Conformance.** 35 vectors, six known-answer hashes for the canonical form, and a list of the cases that have none yet.
- **Documents.** The authority model names the strength its examples assume. The threat model and the existing-systems translations follow the formats above.

## 0.1.0-draft, 12 December 2026

The first draft.

- **Core.** Definition and scope, the estate map and security properties, findings, typed actions with a reversibility profile, regret bands, grants, autonomy levels, defaults, leases, rate limits, the pause switch, the gate, evidence records, protections for the ADF itself, installation, profiles and measures.
- **Later.** Twelve additions, each a document kind or an optional field on top of the core.
- **Appendices.** Document formats, the definitions an implementation needs, and conformance with its lock checks.
- **Conformance.** One vector and a list of the first cases.
- **Documents.** The thesis, the threat model, the authority model, a reading of five existing systems, and the references.
