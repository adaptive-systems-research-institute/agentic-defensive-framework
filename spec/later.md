# Agentic Defensive Framework: reference specification, Later

Version 0.1 (draft), 12 December 2026

The [core](core.md) is complete without this document. A gate that implements the core passes the core conformance vectors with none of these items present, and an implementation states which items it supports. Section and appendix numbers below refer to the core.

Each item is an addition to the core. It adds a document kind or an optional field, and it leaves the meaning of every core field and the order of evaluation in Appendix B.3 as they are. Where an item affects a decision, it does so through the core's own rules: an optional field on a grant narrows the requests the grant applies to, and a lock that an item adds or narrows lowers like any other lock. When the gate cannot evaluate a test an item adds, a grant does not apply and a lock applies. The lease, the rate limit, the fallback and the approval terms keep their one home each (sections 7.1 and 8.3), and no item gives a grant its own.

An implementation treats a document that uses a field from an item it does not support as unreadable (Appendix B.6).

The core asks for nothing that one person cannot supply. An item here may assume more: several signers, an on-call rota, or a system beside the ADF.

| Item | Adds |
|---|---|
| L1 Earned autonomy | A document kind: the promotion record |
| L2 Hold after a person's reversal | `expires` on a lock; `after_human_reversal` in the defaults document |
| L3 Conditions of time | `conditions` on a grant |
| L4 Request origin | `origin` on an action request; `origins` on a grant |
| L5 Confidence floor | `confidence` on a finding; `minimum_confidence` on a grant |
| L6 Intruder position | `position` on a finding class; `scoped` on a finding; `visibility` on an action type; `positions` on a grant and on a lock |
| L7 Policy layers | A document kind: the layer |
| L8 Grants proposed by agents | A document kind: the grant proposal |
| L9 Dispositions | Action types for closing a finding, suppressing a detection and adding to an allow list |
| L10 Pinned tool definitions | A document kind: the tool pin |
| L11 Decoys | `decoy` on an asset; action types for placing and removing a decoy |
| L12 Finding classes | `finding_classes` on a grant |

## L1. Earned autonomy

The owners MAY make an action type earn its level. The action type enters the catalog with a lock at A1 (section 7.1) and runs in shadow mode, where the ADF records what it would have done and people decide. A signer MAY remove the lock, or activate a grant for the action type, when its shadow record meets a threshold set in advance and its undo has been exercised on a copy of the target. A promotion record states the evidence: the number of decisions compared, the rate of agreement with people, and the model and harness in force. AiSOC and Vigil both work this way. OpenAI describes the same path for its own defensive loop: "small batches and human review", with steps removed "as the results earned trust".

The ADF checks that evidence on a schedule. When agreement falls below the threshold, it puts the lock back on the action type and pauses the grants the record supports. It does the same after a wrong action, a failed undo, or a change to the model, the harness version or the harness settings. Both steps tighten, so the ADF may take them alone, and only a signer reverses them (section 8.6). The institute's Harness Leaderboard study found that one harness setting moved an agent's results more than the spread between products, so a settings change is treated as a change to the ADF.

## L2. Hold after a person's reversal

When a person undoes or rejects an action, the ADF MUST add a lock on that action type for that target, at the level and for the period the owners set in the defaults document. The lock carries an expiry and lowers like any other until then.

```yaml
after_human_reversal: {hold_at: A1, for: 7d}   # in the defaults document
locks:
  - scope: resource.id == "host:ws-0412"       # the lock the ADF adds after a reversal
    action_types: [isolate_host]
    highest: A1
    expires: 2026-12-19T15:40:00Z
```

## L3. Conditions of time

A grant MAY carry `conditions`, a list drawn from `working_hours`, `someone_on_call` and `no_change_freeze`. The grant applies only while every listed condition holds. The gate keeps the schedule, the on-call state and the freeze state, and reads them when it decides and again at execution. A state it cannot read counts as not met.

## L4. Request origin

An action request MAY carry `origin`: `person_started`, `unattended_agent`, `operator_playbook` or `rule`. A grant MAY carry `origins`, and it then applies only to a request whose origin is listed. The evidence record carries the origin.

## L5. Confidence floor

A finding MAY carry `confidence`, a number from 0 to 1 that its producer reports. A grant MAY carry `minimum_confidence`, and it then applies only to a finding at or above that value. The floor narrows a grant. The strength the gate computes (section 6) still has to meet the grant's requirement, because a reported number is the producer's own estimate.

## L6. Intruder position

A finding class MAY declare where it places the intruder: `outside`, `foothold` or `established`. A finding MAY be marked `scoped` once a person or a registered rule has established the extent of the intruder's access. An action type MAY declare its `visibility`: whether an intruder can observe the action.

Position prices visibility. When the intruder is outside, an action it can observe adds nothing to regret. When the intruder holds a foothold or is established, a visible action that removes only part of its access adds to regret, because the intruder can change methods and the defender can lose sight of it. A joint advisory from six national agencies lists that among common response mistakes. The core leaves position out of the decision, because the attack frameworks observed so far give up stealth for speed.

Two fields put position to use. A grant MAY carry `positions`, and it then applies only when the finding places the intruder at a listed position. A lock MAY carry `positions`, and it then applies only when the finding places the intruder at a listed position and is not marked scoped. An organization that wants observable actions held for a person while an intruder's access is unmapped writes that lock for its observable action types.

```yaml
locks:
  - positions: [foothold, established]
    action_types: [isolate_host, revoke_sessions]   # the observable ones
    highest: A1
```

## L7. Policy layers

A layer is a signed document for part of an organization: a business unit, a site or one host. It names a scope, its own signers, and locks and protected rules for that scope. Locks and protections only lower, so a layer tightens what it inherits and cannot loosen it. A grant signed by a layer's signers applies only to targets inside the layer's scope, and every lock in the organization-wide documents applies to it.

## L8. Grants proposed by agents

An agent MAY propose a grant. A proposal is its own document kind: it carries the grant in the proposed state, the agent that wrote it and the earlier findings that justify it, which the agent MUST cite. A proposal changes no decision. Only a signer makes the grant active, under the lock checks of Appendix C.

## L9. Dispositions

Closing a finding, suppressing a detection and adding something to an allow list each decide what the ADF stops looking at. Under this item each is an action type in the catalog, graded and recorded like any other.

- The action types for a suppression and an allow-list entry MUST declare a lease, so each entry carries an expiry.
- Only an outcome a person confirmed MAY suppress future findings of the same kind. An ADF that learns to ignore a pattern from its own earlier verdicts can be taught to ignore an attack.
- The owners MAY name finding classes that no agent may close, with a lock on the closing action type.

## L10. Pinned tool definitions

An actuator adapter records a hash of each tool's definition in a tool pin, a signed document that names the adapter, the tool and the hash. A tool whose definition differs from its pin is withdrawn until a person reviews the change and signs a new pin.

## L11. Decoys and content for intruding agents

An ADF MAY place decoy assets, credentials that report their own use, and text written for an intruding agent to read. A decoy is an asset marked `decoy: true`, placing and removing one are action types in the catalog, and contact with a decoy reaches the sensing plane as a finding. These rules apply:

1. Decoys exist only on systems the organization owns.
2. Nothing the ADF places may run on, connect into or alter a system the organization does not own. Content that stalls, misleads or exposes an intruding agent on the defender's own systems is in scope. Content that makes the intruder's agent run commands on the intruder's machine is out of scope, although published research has demonstrated it. The US Department of Justice draws the line at computers an organization does not own or operate, and the legal reading that favors decoys on one's own systems has not been tested in court. An organization SHOULD take legal advice before deploying content aimed at intruding agents.
3. Every decoy is registered in the estate map, so the organization's own agents and tools can recognize and skip it.
4. Decoys are action types like any other: declared, leased and recorded.
5. Decoys sit on the paths an intruder must take. A 2026 study found that an attacking agent ignored every decoy it did not need, and that one of the defender's own agents took the bait.

## L12. Finding classes

A grant MAY carry `finding_classes`, a list of finding classes from the catalog (section 6). The grant then applies only to a request in which every finding cited belongs to a listed class. A rule that answers one detection becomes a grant this way. kodeblue's containment rules are of that kind: each names the detection that starts it.

```yaml
kind: grant
id: block-ssh-bruteforce
action_types: [block_ip]
level: A3
finding_classes: [auth.bruteforce]
```
