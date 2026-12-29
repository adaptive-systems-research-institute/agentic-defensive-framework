# Agentic Defensive Framework: reference specification, Later

Version 0.2.0-draft.1, 29 December 2026

The [core](core.md) is complete without this document. A gate that implements the core passes the core conformance vectors with none of these items present, and an implementation states which items it supports. Section and appendix numbers below refer to the core.

Each item is an addition to the core. It adds a document kind or an optional field, and it leaves the meaning of every core field and the order of evaluation in Appendix B.3 as they are. Where an item affects a decision, it does so through the core's own rules: an optional field on a grant narrows the requests the grant applies to, and a lock that an item adds or narrows lowers like any other lock. When the gate cannot evaluate a test an item adds, a grant does not apply and a lock applies. The lease, the rate limit, the fallback and the approval terms keep their one home each (sections 7.1 and 8.3), and no item gives a grant its own.

An implementation treats a document that uses a field from an item it does not support as unreadable (Appendix B.6). A document kind an item adds is in the policy digest while it is in force, as any signed document is (Appendix B.4).

The core asks for nothing that one person cannot supply. An item here may assume more: several signers, an on-call rota, or a system beside the ADF.

| Item | Adds |
|---|---|
| L1 Earned autonomy | A document kind: the promotion record |
| L2 Hold after a person's reversal | `expires` on a lock; `after_human_reversal` in the defaults document |
| L3 Conditions of time | `conditions` on a grant; `working_hours` in the defaults document |
| L4 Request origin | `origin` on an action request and on a decision; `origins` on a grant |
| L5 Confidence floor | `confidence` on a finding; `minimum_confidence` on a grant |
| L6 Intruder position | `position` on a finding class; `scoped` on a finding; `visibility` on an action type; `positions` on a grant and on a lock |
| L7 Policy layers | A document kind: the layer |
| L8 Grants proposed by agents | A document kind: the grant proposal |
| L9 Dispositions | Action types for closing a finding, suppressing a detection and adding to an allow list; `keeps_expiry` and `closes` on an action type |
| L10 Pinned tool definitions | A document kind: the tool pin |
| L11 Decoys | `decoy` on an asset; action types for placing and removing a decoy |
| L12 Finding classes | `finding_classes` on a grant |

## L1. Earned autonomy

The owners MAY make an action type earn its level. The action type enters the catalog with a lock at A1 (section 7.1) and runs in shadow mode, where the ADF records what it would have done and people decide. A signer MAY sign a version of the action type with the lock removed, or activate a grant for it, when its shadow record meets a threshold set in advance and its undo has been exercised on a copy of the target. A promotion record states the evidence: the number of decisions compared, the rate of agreement with people, and the model and harness in force. It names what rests on that evidence: the grants, by identifier, and the version of the action type that was signed with the lock removed, by hash, where there is one. AiSOC and Vigil both work this way. OpenAI describes the same path for its own defensive loop: "small batches and human review", with steps removed "as the results earned trust".

```yaml
kind: promotion
spec: adf/0.1
id: promote-isolate-host
action_type: isolate_host
supports:                    # what rests on this record
  grants: [isolate-workstations]
  unlocked_version: null     # the hash of the version of the action type signed with its lock removed, or null
threshold: {decisions: 200, agreement_percent: 95}
measured: {decisions: 240, agreement_percent: 97}   # shadow decisions that matched what people decided
undo_exercised_on: [workstation]
model: the model in force
harness: the harness and its version
settings_digest: sha256:77aa...10fe
checked_every: 7d
replaces: null
signatures:
  - {signer: person:owner, signature: "-----BEGIN SSH SIGNATURE----- ..."}
```

The ADF checks that evidence on the schedule the record names. When agreement falls below the threshold, it locks the action type at A1 again and pauses the grants the record supports. It does the same after a wrong action, a failed undo, or a change to the model, the harness version or the harness settings. Both steps are restrictions (section 8.6), so the ADF sets them alone and only a signer lifts them. The institute's Harness Leaderboard study found that one harness setting moved an agent's results more than the spread between products, so a settings change is treated as a change to the ADF.

## L2. Hold after a person's reversal

When a person undoes or rejects an action, the ADF MUST add a lock on that action type for that target, at the level and for the period the owners set in the defaults document. The item is in use once the defaults document carries `after_human_reversal`, and the setting has no shipped value.

```yaml
after_human_reversal: {hold_at: A1, for: 7d}   # in the defaults document; the values are illustrations
```

The lock is a restriction the ADF sets (section 8.6). It carries an expiry and lowers like any other lock until then. It ends at its expiry with no signer, because the owners set the period in a signed document, and from then it is out of the policy digest. Ending it sooner is loosening and takes a signer's lift.

```yaml
kind: restriction
spec: adf/0.1
id: r-0044
restricts:
  lock:
    id: reversal-ws-0412-isolate
    scope: resource.id == "host:ws-0412"
    action_types: [isolate_host]
    highest: A1
    expires: 2026-12-19T15:40:00Z
set_by: component:gate
set: 2026-12-12T15:40:00Z
```

## L3. Conditions of time

A grant MAY carry `conditions`, a list drawn from `working_hours`, `someone_on_call` and `no_change_freeze`. The grant applies only while every listed condition holds. The gate reads each one when it decides and again at execution.

Working hours come from the defaults document: a time zone by its IANA name, the days, and a start and an end on those days. A time counts as inside from the start up to the end, and the end itself is outside.

```yaml
working_hours: {zone: Europe/Madrid, days: [mon, tue, wed, thu, fri], from: "09:00", to: "18:00"}   # in the defaults document
```

The on-call state and the freeze state are facts a registered source supplies to the gate, each with a freshness limit like any other fact. A condition the gate cannot read, or whose fact is past its limit, counts as not met.

## L4. Request origin

An action request MAY carry `origin`: `person_started`, `unattended_agent`, `operator_playbook` or `rule`. The interface that receives the request sets the origin, and an agent cannot claim `person_started` for a request it started. A grant MAY carry `origins`, and it then applies only to a request whose origin is listed. A request with no origin does not meet the field.

The gate copies the origin into its decision. The evidence record of the decision therefore carries it, and so does the hash an approval names. The request hash of Appendix B.4 stays as it is.

## L5. Confidence floor

A finding MAY carry `confidence`, a whole number from 0 to 100 that its producer reports. A grant MAY carry `minimum_confidence`, and it then applies only when every finding that counts (section 6) is at or above that value. A finding with no confidence does not meet a floor, and neither does a request with no finding that counts. The floor narrows a grant. The strength the gate computes still has to meet the grant's requirement, because a reported number is the producer's own estimate.

## L6. Intruder position

A finding class MAY declare where it places the intruder: `outside`, `foothold` or `established`. A finding MAY be marked `scoped` once a person or a deterministic producer has established the extent of the intruder's access. The mark names who set it, and a mark a model set does not count. An action type MAY declare its `visibility`: whether an intruder can observe the action. The field informs the people who write locks, and the gate does not read it.

Position prices visibility. When the intruder is outside, an action it can observe costs the defender nothing. When the intruder holds a foothold or is established, a visible action that removes only part of its access has a cost, because the intruder can change methods and the defender can lose sight of it. A joint advisory from six national agencies lists that among common response mistakes. The core leaves position out of the decision, because the attack frameworks observed so far give up stealth for speed. This item leaves the regret band as the core computes it. Position reaches a decision through the two fields below and in no other way.

A request's position is the deepest one that any finding that counts (section 6) places the intruder at, in the order outside, foothold, established. When such a finding's class declares no position, or no finding counts, the position is unknown.

A grant MAY carry `positions`, and it then applies only when the request's position is listed. A lock MAY carry `positions`, and it then applies when the request's position is listed and at least one finding that gives that position is not marked scoped. With the position unknown, the grant does not apply and the lock applies. An organization that wants observable actions held for a person while an intruder's access is unmapped writes that lock for its observable action types.

```yaml
locks:
  - id: unmapped-intruder
    positions: [foothold, established]
    action_types: [isolate_host, revoke_sessions]   # the observable ones
    highest: A1
```

## L7. Policy layers

A layer is a signed document for part of an organization: a business unit, a site or one host. It names a scope, its own signers, and locks and protected rules for that scope. Locks and protections only lower, so a layer tightens what it inherits and cannot loosen it. A grant signed by a layer's signers applies only to targets inside the layer's scope, and every lock in the organization-wide documents applies to it.

A layer names its parent: another layer, or none for a layer directly under the organization. It takes effect under the signatures of the parent's signers, or of the organization's signers when it has no parent. A target is inside a layer when it meets that layer's scope and the scope of every layer above it. Where two layers' scopes both enclose a new one, the parent it names is the one whose signers sign it. A layer's own signers cannot create it or widen its scope.

```yaml
kind: layer
spec: adf/0.1
id: site-madrid
parent: null                  # the layer this one sits inside, by identifier; null directly under the organization
scope: resource.tags.contains("site-madrid")
signers: [person:site-lead]   # may sign grants for targets inside the scope
locks:
  - {id: madrid-servers, scope: 'resource.type == "server"', highest: A1}
protected: []
replaces: null
signatures:                   # by the parent's signers; the organization's when parent is null
  - {signer: person:owner, signature: "-----BEGIN SSH SIGNATURE----- ..."}
```

## L8. Grants proposed by agents

An agent MAY propose a grant. A proposal is its own document kind: it carries the grant in the proposed state, the agent that wrote it and the earlier findings that justify it, which the agent MUST cite. A proposal changes no decision and stays outside the policy the gate evaluates. Only a signer makes the grant active, by signing it, under the lock checks of Appendix C. A proposal reserves no identifier: the gate first holds a grant when a signer submits it signed (section 8.1), so two proposals may carry one grant identifier, and the first to be signed takes it.

```yaml
kind: grant_proposal
spec: adf/0.1
id: proposal-0012
proposed_by: agent:planner-2
findings: [f-2291, f-2304, f-2318]   # the earlier findings that justify it
grant:
  kind: grant
  spec: adf/0.1
  id: block-ssh-bruteforce
  signers: [person:owner]
  expires: 2027-06-30T00:00:00Z
  scope: resource.type == "ip_address"
  action_types: [block_ip]
  level: A3
```

## L9. Dispositions

Closing a finding, suppressing a detection and adding something to an allow list each decide what the ADF stops looking at. Under this item each is an action type in the catalog, graded and recorded like any other.

- The action types for a suppression and an allow-list entry MUST declare a lease and `keeps_expiry: true`, so each entry carries an expiry. A person's confirmation of such an action extends its lease by the lease's own length and leaves an expiry in place.
- Only an outcome a person confirmed MAY suppress future findings of the same kind. An ADF that learns to ignore a pattern from its own earlier verdicts can be taught to ignore an attack.
- A closing action type MAY declare `closes`, the finding classes it closes, and then closes no other. The owners keep a class from being closed by agents by giving the action type that closes it a lock of its own (section 7.1).

## L10. Pinned tool definitions

An actuator adapter records a hash of each tool's definition in a tool pin, a signed document that names the adapter, the tool and the hash. The hash covers one JSON object with exactly three members, named as the Model Context Protocol names them: `name`, `description` and `inputSchema`, with `description` null when the tool gives none. The object is serialized under RFC 8785 with nothing left out, so a schema property named `state` or `signature` stays, and the hash is written as Appendix B.4 writes one. The adapter checks the pin when it loads the tool and again before each use. A tool whose definition differs from its pin is withdrawn: the adapter carries out nothing through it until a person reviews the change and a signer signs a new pin.

```yaml
kind: tool_pin
spec: adf/0.1
id: pin-edr-isolate
adapter: adapter:edr
tool: isolate_endpoint
definition_hash: sha256:9d41...e0b3
replaces: null
signatures:
  - {signer: person:owner, signature: "-----BEGIN SSH SIGNATURE----- ..."}
```

## L11. Decoys and content for intruding agents

An ADF MAY place decoy assets, credentials that report their own use, and text written for an intruding agent to read. A decoy is an asset marked `decoy: true`, placing and removing one are action types in the catalog, and contact with a decoy reaches the sensing plane as a finding. These rules apply:

1. Decoys exist only on systems the organization owns. A system it operates and does not own takes none.
2. Nothing the ADF places may run on, connect into or alter a system the organization does not own. Content that stalls, misleads or exposes an intruding agent on the defender's own systems is in scope. Content that makes the intruder's agent run commands on the intruder's machine is out of scope, although published research has demonstrated it. The US Department of Justice draws the line at computers an organization does not own or operate, and the legal reading that favors decoys on one's own systems has not been tested in court. An organization SHOULD take legal advice before deploying content aimed at intruding agents.
3. Every decoy is registered in the estate map, so the organization's own agents and tools can recognize and skip it.
4. Placing and removing a decoy are action types like any other, declared and recorded. Placing declares a lease, and the decoy is removed at expiry unless a person confirms it. Removing declares none, and the ADF does not put back a decoy that was removed. A decoy that the installer places under the owner's confirmation (core, section 12) is the owner's own act. It needs no request and no lease, and it stays until the owner removes it.
5. Decoys sit on the paths an intruder must take. A 2026 study found that an attacking agent ignored every decoy it did not need, and that one of the defender's own agents took the bait.

## L12. Finding classes

A grant MAY carry `finding_classes`, a list of finding classes from the catalog (section 6). The grant then applies only to a request in which every finding cited belongs to a listed class. A request that cites no finding, or a finding the gate cannot read, does not meet the field. A rule that answers one detection becomes a grant this way. kodeblue's containment rules are of that kind: each names the detection that starts it.

```yaml
kind: grant
spec: adf/0.1
id: block-ssh-bruteforce
state: active
signers: [person:owner]
signatures:
  - {signer: person:owner, signature: "-----BEGIN SSH SIGNATURE----- ..."}
expires: 2027-06-30T00:00:00Z
scope: resource.type == "ip_address"
action_types: [block_ip]
level: A3
finding_classes: [auth.bruteforce]
```
