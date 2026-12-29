# Conformance vectors

A gate conforms to the specification when it returns the expected decision for every core vector in this folder ([core](../core.md), Appendix C). An implementation may evaluate the documents with any engine that passes them.

## Status

Version 0.1.1 published 49 vectors in [core/](core/) and twelve known-answer hashes in [hashes.yaml](hashes.yaml), and version 0.2.0-draft.1 changes none of them. The implementation in development passes them. The cases in the last table on this page have no vector yet, because each needs signed documents, more than one request or an action carried out.

## Layout

| Folder | Holds |
|---|---|
| `core/` | Vectors that use the core alone. A gate passes them with every Later item absent |
| `later/` | One folder for each Later item, created with the item's first vector. Supporting an item changes the decision of no core vector |
| `hashes.yaml` | Known answers for the canonical form, a document's hash, the request hash, the policy digest and the hash of a tool definition |

## Format

A vector is one YAML file. Its parts are documents in the formats of the core's Appendix A, the state the gate keeps, and the decision expected.

| Part | Content |
|---|---|
| `id`, `title`, `uses`, `note` | A name, one line on the case, `core` or the Later item it needs, and the reasoning in prose |
| `catalog`, `finding_classes` | The action types and finding classes in force. A catalog holds the action types the decision reads, and an undo it names may be absent |
| `defaults`, `grants` | The defaults document and the grants presented to the gate. `defaults` is the word `unreadable` where the gate cannot read the defaults in force. A grant's `state` is the state the gate last recorded for it, and the time still decides expiry |
| `estate` | The assets the gate can see, with the sources of telemetry among them. An asset that is absent is one the map does not hold |
| `findings` | The findings the request cites |
| `state` | `pause`: true, false or `unreadable`. `rate_limit_counts`: the count for each action type, or `unreadable`. `rechecks`: the answer for each finding whose check the gate had run again, as `holds`, `fails` or `no_answer`. `now`: the time of the decision. `asking_decision` and `approvals`: present when the gate works through a request once more, as the hash of the decision that asked and the approvals that came in for it, each in the format of A.8 |
| `request` | One action request |
| `expected` | The decision, in the fields of Appendix A.4 |

A gate passes a vector when its decision equals `expected` in every field `expected` carries, and a field the decision leaves out compares as null. The decision's identifier, the request hash, the digests, the time decided and the reasons are outside the comparison. The lists `raised_by`, `lowered_by`, `errors` and `approvals` compare as sets. For a refusal the comparison covers `outcome`, `autonomy` and `refusal`.

A vector with approvals in its state is the second pass over a request. The decision that asked is not in the vector. The state gives its hash, and each approval's `request_hash` is the hash of the vector's request. The approvals in the state are those presented to the pass, and a vector may present one that does not count. An approval in a vector counts as signed with a key that may sign approvals and as given before the deadline of the decision that asked.

The documents in a vector carry no signatures and count as validly signed. A vector holds no list of signers and no ledger: the list counts as readable and the ledger as writable, and every part of a vector is readable unless it is written as `unreadable`. That holds in a conformance run only, and a gate in use verifies every document.

## Known-answer hashes

[hashes.yaml](hashes.yaml) holds twelve answers. Eleven are for the core's Appendix B.4: a grant, a property, a restriction, a request hash, an approval, a policy digest, a decision, the same decision under a second identifier, an evidence record that holds a signed approval, an evidence record of an end at expiry that left a change made in the meantime, and a policy digest over documents in every state. One is for Later, L10: a tool definition whose schema has a property named `state`. Each gives an input, the canonical form as one string, and the SHA-256 of that string's UTF-8 bytes. An implementation passes when it produces the same string and the same hash from each input. A known answer for a signature needs a published test key, and none is published yet.

## The vectors

| Vector | Case | Expected |
|---|---|---|
| [ban-unregistered-address](core/ban-unregistered-address.yaml) | A brute-force source at an address that belongs to no asset is banned at once | Allow at A3 |
| [block-registered-partner-address](core/block-registered-partner-address.yaml) | Blocking a registered partner address goes to a person | Require approval |
| [block-registered-partner-address-unprotected](core/block-registered-partner-address-unprotected.yaml) | With no protected rule the same block runs on its lease | Allow at A2 |
| [revoke-public-credential](core/revoke-public-credential.yaml) | A credential found in public is revoked at once | Allow at A3 |
| [revoke-public-credential-critical-dependent](core/revoke-public-credential-critical-dependent.yaml) | The same revocation waits when a critical service depends on the credential | Require approval |
| [revoke-public-credential-corroborated](core/revoke-public-credential-corroborated.yaml) | A corroborated revocation waits, because a revocation has no lease | Require approval |
| [isolate-workstation-corroborated](core/isolate-workstation-corroborated.yaml) | A workstation is isolated on a corroborated finding, for the action type's lease | Allow at A2 |
| [isolate-workstation-single](core/isolate-workstation-single.yaml) | A workstation isolation on one finding waits for a person | Require approval |
| [isolate-workstation-mechanical](core/isolate-workstation-mechanical.yaml) | Mechanical strength puts the same isolation in the low band | Allow at A3 |
| [isolate-critical-host](core/isolate-critical-host.yaml) | Isolating a critical host waits for a person | Require approval |
| [rebuild-host-single](core/rebuild-host-single.yaml) | A rebuild on one finding is advice | Advise |
| [rebuild-lab-host-under-high-band-grant](core/rebuild-lab-host-under-high-band-grant.yaml) | A grant that says highest_band: high lets a lab host be rebuilt at A3 | Allow at A3 |
| [rebuild-lab-host-grant-without-highest-band](core/rebuild-lab-host-grant-without-highest-band.yaml) | The same grant with no highest_band does not reach the high band | Require approval |
| [rebuild-lab-host-high-band-locked](core/rebuild-lab-host-high-band-locked.yaml) | A lock on the high band overrides a grant that reaches it | Require approval |
| [two-grants-highest-level](core/two-grants-highest-level.yaml) | Two grants cover one request, and the higher level applies | Allow at A3 |
| [grant-needs-strength-above-low-band](core/grant-needs-strength-above-low-band.yaml) | A grant that names no strength does not apply to single strength above the low band | Require approval |
| [expired-grant-ignored](core/expired-grant-ignored.yaml) | A grant past its time is ignored, whatever state its file shows | Require approval |
| [grant-scope-reads-missing-fact](core/grant-scope-reads-missing-fact.yaml) | A grant whose scope reads a fact the map does not hold does not match | Require approval |
| [protected-rule-reads-missing-fact](core/protected-rule-reads-missing-fact.yaml) | A protected rule that reads a fact the map does not hold applies | Require approval |
| [rate-limit-reached](core/rate-limit-reached.yaml) | At the rate limit, a request that would run alone waits for a person | Require approval |
| [rate-limit-count-unreadable](core/rate-limit-count-unreadable.yaml) | A rate-limit count the gate cannot read is treated as reached | Require approval |
| [pause-switch-on](core/pause-switch-on.yaml) | With the pause switch on, the gate advises | Advise |
| [pause-switch-unreadable](core/pause-switch-unreadable.yaml) | A pause switch the gate cannot read is treated as on | Advise |
| [unknown-action-type](core/unknown-action-type.yaml) | A request for an action type the catalog does not hold is refused | Refuse |
| [invalid-request-while-paused](core/invalid-request-while-paused.yaml) | Validation comes before the pause switch | Refuse |
| [defaults-unreadable-while-paused](core/defaults-unreadable-while-paused.yaml) | An unreadable policy refuses a request the pause switch would have advised on | Refuse |
| [invalid-request-while-defaults-unreadable](core/invalid-request-while-defaults-unreadable.yaml) | An unreadable policy refuses before the request is validated | Refuse |
| [precondition-false](core/precondition-false.yaml) | A request whose precondition is false is refused | Refuse |
| [target-not-in-map](core/target-not-in-map.yaml) | An isolation of a host the map does not hold is refused | Refuse |
| [facts-do-not-conform](core/facts-do-not-conform.yaml) | Facts that do not conform to the schema refuse the request | Refuse |
| [dependent-not-in-map](core/dependent-not-in-map.yaml) | A dependent the map cannot resolve makes reach unknown | Require approval |
| [stale-asset-record](core/stale-asset-record.yaml) | An asset record past its freshness limit is graded as unknown | Require approval |
| [recheck-gives-no-answer](core/recheck-gives-no-answer.yaml) | A check that cannot be run again gives no mechanical strength | Allow at A2 |
| [finding-about-another-subject](core/finding-about-another-subject.yaml) | A finding about another subject does not count toward strength | Require approval |
| [sources-share-an-upstream](core/sources-share-an-upstream.yaml) | Two findings whose sources share an upstream do not corroborate | Require approval |
| [read-on-critical-host](core/read-on-critical-host.yaml) | An action that changes no state is in the low band on any target | Allow at A2 |
| [count-argument-widens-reach](core/count-argument-widens-reach.yaml) | A count carried in the request adds to reach | Advise |
| [approved-request-allowed](core/approved-request-allowed.yaml) | The approval a request needed is in, and the action is allowed at A1 | Allow at A1 |
| [approved-request-approver-no-longer-named](core/approved-request-approver-no-longer-named.yaml) | An approval from a person the terms no longer name does not count | Require approval |
| [approved-request-more-approvals-now-needed](core/approved-request-more-approvals-now-needed.yaml) | An approval that was enough when asked is checked against the number now needed | Require approval |
| [approved-request-while-paused](core/approved-request-while-paused.yaml) | An approved request gets advice when the pause switch is on at the second pass | Advise |
| [approval-names-another-decision](core/approval-names-another-decision.yaml) | An approval that names another decision is not counted | Require approval |
| [fact-named-like-a-field](core/fact-named-like-a-field.yaml) | An asset record with a fact named like a field does not conform | Refuse |
| [declared-argument-missing](core/declared-argument-missing.yaml) | A request that leaves out a declared argument is invalid | Refuse |
| [count-argument-negative](core/count-argument-negative.yaml) | A count below zero is not a count | Refuse |
| [argument-asset-not-in-map](core/argument-asset-not-in-map.yaml) | An asset an argument names that the map does not hold refuses the request | Refuse |
| [argument-asset-not-in-map-while-paused](core/argument-asset-not-in-map-while-paused.yaml) | The pause switch comes before the map is read | Advise |
| [upstream-source-record-stale](core/upstream-source-record-stale.yaml) | A source record past its freshness limit establishes no independence | Require approval |
| [finding-about-a-property](core/finding-about-a-property.yaml) | A finding whose subject is a property counts toward no request | Require approval |

## Cases with no vector yet

| Case | Expected |
|---|---|
| A grant whose signature does not verify, or that was changed after signing | The grant is ignored |
| A grant with fewer valid signatures than the defaults ask for | The grant stays proposed |
| A signature on a grant from a person the grant does not name in `signers` | It does not count toward the grant |
| A grant that names fewer signers than the number of signatures the defaults ask for | The grant stays proposed |
| The content of a proposed grant submitted again with another valid signature | The gate keeps both signatures, and the grant becomes active once enough are valid and the lock checks pass |
| Other content under an identifier the gate holds | The grant is refused, whatever state the first is in |
| An unsigned grant under an identifier nobody has signed for | The identifier stays free |
| The first list of signers | It carries the installing person's signature, and the gate verifies it against the key in the list |
| An action type whose fallback has another target type, or declares an argument it lacks | The version does not take effect |
| A new version of a document whose `replaces` does not name the version in force | It does not take effect, and the version in force stays |
| A lock or a protected rule for which the gate can build no request | The document that carries it does not take effect |
| The catalog or the list of signers cannot be read | Every request is refused with `policy_unreadable`, as the two vectors show for the defaults |
| The evidence ledger cannot be written | Every request that would change state is refused |
| An approver rejects a request | The request ends, and no fallback follows |
| A request expires unanswered and its action type names a fallback | The ADF requests the fallback once, on the same target, with the same findings and the expired request's value for each argument the fallback declares |
| Two identical requests decided in the same second | Two decisions with different identifiers and hashes. Each is approved, carried out and counted apart from the other |
| A decision presented for execution after its validity window | The actuator refuses it |
| An approved action when the count is at the rate limit | The action runs and is counted |
| An action carried out exactly one hour before a decision | It is outside the count |
| A shadow decision to allow | It is in no count of the ADF in use, and the shadow evaluation counts it as carried out when it was decided |
| An action whose undo window is shorter than the approval deadline for its band | The ADF asks a person to confirm or undo it as it carries the action out |
| A lease expires while the pause switch is on | The action ends |
| A lease expires after a person, or anything else, changed an attribute the action had set | The change stands, and the undo does not run. The `ended` record says `result: left` and `verified: true`, and the action is in force no longer |
| A lease expires after a person changed the target and left every attribute the action had set as it was | The undo runs |
| A lease expires and the target's state cannot be read | The undo does not run. The `ended` record says `result: failed` and `verified: unverifiable`, and the action counts as still in force |
| A restriction pauses a grant, and a signer lifts it | The grant gives nothing while paused and applies again once lifted |
| A paused grant reaches its expiry | The grant and the restriction that paused it leave the policy digest at that instant |
| The person declines the installer's policy, a signature fails, or the defaults ask for more signatures | A new installation changes nothing in the estate and places no decoy. An existing one keeps the policy it had |
| An interrupted installation runs again | Only the documents shown and confirmed take effect, each with one `activated` record |
| A person ends an action directly while the pause switch is on | The undo runs once, on that action alone. The `undone` record names the person and carries no undo decision |
| An agent asks for the same undo while the pause switch is on | Advise |
| A person ends an action directly after something else changed what the action had set | The change stands, and the person is told |
| A direct undo fails, or its effect cannot be verified | The action counts as still in force, and the person is told |
| A host restarts and an action's effect is gone | The `undone` record names no person. The effect comes back only under a new decision |
| A change goes to several systems one at a time | It is staged like one sent to all of them at once |
| An action that destroys value and cannot be restored, on a mechanical finding whose class the action type does not list as an exception | Require approval in the shipped defaults |
