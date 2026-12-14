# Conformance vectors

A gate conforms to the specification when it returns the expected decision for every core vector in this folder ([core](../core.md), Appendix C). An implementation may evaluate the documents with any engine that passes them.

## Status

Draft 2 of version 0.1 publishes 35 vectors in [core/](core/) and six known-answer hashes in [hashes.yaml](hashes.yaml). No gate has run them yet. The cases in the last table on this page have no vector yet, because each needs signed documents or more than one request.

## Layout

| Folder | Holds |
|---|---|
| `core/` | Vectors that use the core alone. A gate passes them with every Later item absent |
| `later/` | One folder for each Later item, created with the item's first vector. Supporting an item changes the decision of no core vector |
| `hashes.yaml` | Known answers for the canonical form, a document's hash, the request hash and the policy digest |

## Format

A vector is one YAML file. Its parts are documents in the formats of the core's Appendix A, the state the gate keeps, and the decision expected.

| Part | Content |
|---|---|
| `id`, `title`, `uses`, `note` | A name, one line on the case, `core` or the Later item it needs, and the reasoning in prose |
| `catalog`, `finding_classes` | The action types and finding classes in force. A catalog holds the action types the decision reads, and an undo it names may be absent |
| `defaults`, `grants` | The defaults document and the grants presented to the gate. A grant's `state` is the state the gate last recorded for it, and the time still decides expiry |
| `estate` | The assets the gate can see, with the sources of telemetry among them. An asset that is absent is one the map does not hold |
| `findings` | The findings the request cites |
| `state` | `pause`: true, false or `unreadable`. `rate_limit_counts`: the count for each action type, or `unreadable`. `rechecks`: the answer for each finding whose check the gate had run again, as `holds`, `fails` or `no_answer`. `now`: the time of the decision |
| `request` | One action request |
| `expected` | The decision, in the fields of Appendix A.4 |

A gate passes a vector when its decision equals `expected` in every field `expected` carries. The hashes, the digests, the time decided and the reasons are outside the comparison. The lists `raised_by`, `lowered_by` and `errors` compare as sets. For a refusal the comparison covers `outcome`, `autonomy` and `refusal`.

The documents in a vector carry no signatures and count as validly signed. That holds in a conformance run only, and a gate in use verifies every document.

## Known-answer hashes

[hashes.yaml](hashes.yaml) holds six answers for the core's Appendix B.4: a grant, a property, a restriction, a request hash, an approval and a policy digest. Each gives an input, the canonical form as one string, and the SHA-256 of that string's UTF-8 bytes. An implementation passes when it produces the same string and the same hash from each input. A known answer for a signature needs a published test key, and none is published yet.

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

## Cases with no vector yet

| Case | Expected |
|---|---|
| A grant whose signature does not verify, or that was changed after signing | The grant is ignored |
| A grant with fewer valid signatures than the defaults ask for | The grant stays proposed |
| A new version of a document whose `replaces` does not name the version in force | It does not take effect, and the version in force stays |
| A lock or a protected rule for which the gate can build no request | The document that carries it does not take effect |
| The catalog, the defaults or the list of signers cannot be read | Every request is refused |
| The evidence ledger cannot be written | Every request that would change state is refused |
| The approvals a request needs arrive before its deadline | The gate works through the request again and allows it at A1, and the decision names the approvals |
| An approval that names another decision | It is not counted |
| An approver rejects a request | The request ends, and no fallback follows |
| A request expires unanswered and its action type names a fallback | The ADF requests the fallback once, on the same target |
| A decision presented for execution after its validity window | The actuator refuses it |
| An approved action when the count is at the rate limit | The action runs and is counted |
| An action carried out exactly one hour before a decision | It is outside the count |
| A lease expires while the pause switch is on | The action ends |
| A lease expires after a person changed the target | The change stands, and the undo does not run |
| A restriction pauses a grant, and a signer lifts it | The grant gives nothing while paused and applies again once lifted |
