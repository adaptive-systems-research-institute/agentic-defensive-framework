# Changelog

Changes to the specification, newest first. Documents written to a version carry it in their `spec` field, as `adf/0.1`.

## 0.2.0-draft.1, 29 December 2026

Changes that building the first implementation called for. They shorten the way from installation to a working defender and leave the gate as it is. No document format changes, the vectors and known answers of 0.1.1 stand, and documents carry `adf/0.1`.

- **Staging.** A change runs in shadow mode on a small scope first when its whole rollout would reach more than one system. For a single system the stage is the owner's option.
- **Installation.** The installer may show the starting policy and take one confirmation that signs every document in it. It says first what the ADF may then do without a person and what that can destroy. Nothing in the estate changes until the whole policy is in force.
- **First run.** Shadow mode is an option, and no period in it is required before a signed policy takes effect.
- **Ending an action early.** A person may end one recorded action directly, through a channel no agent can use, with no decision by the gate and with the pause switch on. An undo that an agent asks for is still a request. The `undone` record already had the fields for both.
- **Value exceptions.** A finding class that an action type lists in `no_value_for` covers everything the action destroys. Where it does not, the action type says what else the owner accepts losing. The gate's algorithm is unchanged.
- **Profiles.** The four profiles and their order stand. A profile says what an implementation can do and gives no authority. An implementation may also support a function from a later profile, and names the action types beside the profile it declares.
- **Decoys.** A decoy that the installer places under the owner's confirmation needs no request and no lease.

## 0.1.1, 14 December 2026

Clarifications to 0.1.0. No document format changes, and the vectors and known answers of 0.1.0 stand as published. Documents carry `adf/0.1`.

- **A grant's signers.** Only a signature from a person the grant names in `signers` counts toward it. A grant that names fewer signers than the number of signatures the defaults ask for stays proposed, and adding a person takes a new grant under a new identifier.
- **Unreadable policy.** The gate reads the catalog, the defaults with their locks and the list of signers before it reads a request. When one cannot be read it refuses with `policy_unreadable`, before step 1 and with the pause switch on or off.
- **The request in the ledger.** The decision repeats the request's action type, target, arguments, findings and requester, and its request hash binds the first four. No record holds the request document beside it. The request's `requested` is the requester's own time: the gate checks that it is a time, and no decision or record repeats it. The records hold the findings by identifier.
- **An end that leaves a change.** The state the ADF left is every attribute the action changed, at the value the action gave it. Any other value at expiry is a change, whoever or whatever made it, and it stands: no undo runs and the action is in force no longer. In that `ended` record, with `result: left`, `verified` is `true`: the ADF read the target and found the change. The field says nothing about whether the action's effect remains. When the target's state cannot be read at expiry, the undo does not run and the record says `failed` and `unverifiable`.
- **Verified.** `unverifiable` covers a condition that could not be evaluated as well as an action type that states a reason in place of a condition. An end is checked with the condition of the action type that undoes the action.
- **Refusal codes.** `unknown_action_type` is for a well-formed request whose action type the catalog does not hold, and `invalid_request` for every other cause at step 1.
- **Conformance.** Two vectors and one known answer are added, for 49 vectors and twelve known-answer hashes: an unreadable defaults document with the pause switch on, the same with an invalid request, and an `ended` record that left a change made in the meantime. A vector writes `defaults: unreadable` for defaults the gate cannot read, and its list of signers and ledger count as readable and writable.

## 0.1.0, 14 December 2026

The first release. Its rules, formats and conformance files are those of the third draft, in the entry below. Documents carry `adf/0.1`.

## 0.1.0-draft.3, 14 December 2026

Answers to the questions that the implementation plan left open after draft 2. Documents still carry `adf/0.1`.

- **Decisions.** A decision carries an identifier the gate gives to it and to no other, so two decisions alike in every other field have different hashes. An allow that rests on approvals names each one by hash. A refusal carries no computed values and names its cause by the step it came from.
- **Approvals.** When the approvals are in, the gate works through the request once more and checks them against the terms the defaults then give for the band then computed. Approvals that do not meet those terms carry nothing, and the gate asks again.
- **Arguments.** A request carries every argument its action type declares, each of the declared type, and a count is zero or more. Step 1 reads the request and the catalog only. An asset an argument names is resolved at step 3, after the pause switch.
- **Fallbacks.** A fallback request carries the same target, the same findings and the expired request's value for each argument the fallback declares. A fallback's type has the same target type and declares no argument the first type lacks.
- **Strength.** A source whose record is past its freshness limit shares an upstream with every other source, and so does every source it feeds.
- **Regret band.** Of the residue values, only `outside_notice` meets the first high-band test.
- **Findings about a property.** The finding raised when a property's assets could not be listed has the property as its subject, written `property:` and its identifier. The gate resolves no such subject, and the finding counts toward no request.
- **Estate map.** A fact never carries the name of a field, and no two facts on one asset share a name. A record that breaks either rule does not conform.
- **Grants.** An identifier belongs to the content first submitted under it with a valid signature. The same content submitted again adds signatures, and other content under that identifier is refused. An unsigned grant reserves nothing.
- **Hashes and signatures.** The fields `state`, `signatures` and `signature` are left out at the root of a document only. The first list of signers carries the installing person's signature. One signature is enough until a defaults document is in force.
- **Policy digest.** What is in the digest is fixed for each kind of document and each state of a grant. A shadow decision's digest covers the proposed documents it evaluated.
- **Evidence.** Every event has its fields named. A record holds a document whole in `document`. A new event, `activated`, records each signed document as it takes effect, with the signer's statement for a grant that reaches the high band.
- **Shadow and undo.** A shadow evaluation keeps rate-limit counts of its own. When an undo window is shorter than the approval deadline, the ADF asks a person as it carries the action out.
- **Later.** L1 names the grants and the unlocked version a promotion record supports. L7 gives a layer a parent. L8 proposals reserve no grant identifier. L10 hashes a tool definition as `name`, `description` and `inputSchema`, with nothing left out.
- **Conformance.** 47 vectors and eleven known-answer hashes. A vector's state can carry the approvals in hand for a second pass.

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
