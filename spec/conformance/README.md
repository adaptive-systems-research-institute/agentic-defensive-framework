# Conformance vectors

A gate conforms to the specification when it returns the expected decision for every core vector in this folder ([core](../core.md), Appendix C). An implementation may evaluate the documents with any engine that passes them.

## Status

Version 0.1 publishes one vector: [core/block-registered-partner-address.yaml](core/block-registered-partner-address.yaml). It shows the format. No gate has run it yet. The cases listed below are the first set, and their vectors are written alongside the first gate.

## Layout

| Folder | Holds |
|---|---|
| `core/` | Vectors that use the core alone. A gate passes them with every Later item absent |
| `later/` | One folder for each Later item, created with the item's first vector. Supporting an item changes the decision of no core vector |

## Format

A vector is one YAML file. Its parts are documents in the formats of the core's Appendix A, the state the gate keeps, and the decision expected.

| Part | Content |
|---|---|
| `id`, `title`, `uses`, `note` | A name, one line on the case, `core` or the Later item it needs, and the reasoning in prose |
| `catalog`, `finding_classes` | The action types and finding classes in force, in the formats of Appendix A |
| `defaults`, `grants` | The defaults document and the grants in force |
| `estate` | The assets the gate can see |
| `findings` | The findings the request cites |
| `state` | The pause switch, the rate-limit count for each action type, and the time |
| `request` | One action request |
| `expected` | The decision: what the gate computed, what raised and what lowered the level, the outcome, the level and the approval terms |

The cases about signatures carry signed documents. In every other vector the documents count as validly signed.

## The first core cases

| Case | Expected |
|---|---|
| Ban a brute-force source at an address that belongs to no asset, on a mechanical finding | Allow at A3. The ban carries the action type's lease |
| Block a registered partner address that a protected rule covers | Require approval |
| Revoke a credential found in public, on a mechanical finding, when nothing critical depends on it | Allow at A3 |
| The same revocation when something critical depends on the credential | Require approval |
| The same revocation on a corroborated finding | Require approval, because a revocation has no lease and cannot run at A2 |
| Isolate a workstation on a corroborated finding | Allow at A2, on the action type's lease |
| Isolate a workstation on a finding from one source | Require approval |
| Isolate a critical host | Require approval |
| Rebuild a host on a finding from one source | Advise |
| Rebuild a host under a grant that says `highest_band: high` and gives A3 | Allow at A3 |
| The same grant with no `highest_band` | The grant does not apply. Require approval |
| A grant covers a request that a lock also covers | The lock's level |
| Two grants cover one request | The higher level, whatever their order. The decision names both |
| The action type's rate limit has been reached | Require approval, whichever grant would have allowed the request |
| The pause switch is on | Advise |
| A request at A1 | The decision names the approvers, the number of approvals and the deadline the defaults give for the band |
| An input cannot be read, for each row of Appendix B.6 | The stricter outcome in that row |
| A protected rule reads a fact the map does not hold | The rule applies. Require approval |
| The facts do not conform to the schema | Refuse |
| A grant is expired, or its signature does not verify | The grant is ignored |
| A grant carries fewer valid signatures than the defaults ask for | The grant is ignored |
