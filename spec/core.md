# Agentic Defensive Framework: reference specification, core

Version 0.2.0, 30 December 2026

This version records what building the first implementation has changed so far. The words MUST, SHOULD and MAY mark requirements, recommendations and options. The diagrams illustrate the text, and the text governs.

The specification has two parts. This document is the core: what an ADF needs to ban a brute-force source, revoke a leaked credential, isolate a workstation, isolate a critical host and rebuild a host under its owner's authority, with a pause switch and a rate limit as brakes. [Later](later.md) holds twelve additions. Each builds on the core and changes none of it, and an implementation of the core is complete without them.

The specification answers a need others have named. In May 2024 a paper commissioned by the UK NCSC from CETaS at the Alan Turing Institute concluded that "some permissions specification that allows organisations to clearly designate controls and constraints for autonomous capabilities within their systems" is a vital enabler, and that a human- and machine-readable specification for controlling autonomous systems "remains an open area of research". Since then at least five open-source projects have each built their own (section 15). This document proposes a format they could share.

## 1. Definition and scope

An **agentic defensive framework (ADF)** is a system that:

1. holds a current map of an estate;
2. accepts security properties that the estate's owners declare;
3. runs coordinated agents that turn each violated or unverified property into bounded tasks with a checkable finish;
4. carries out defensive actions under authority the owners granted in advance;
5. records the evidence for every decision.

"Framework" carries three requirements. An ADF installs with one command. It works through adapters, so it does not depend on one vendor's security tools or one model provider. Its interfaces (properties, findings, actions, grants, evidence records) are open formats that other tools can read and write.

One person is enough to own an ADF. Every requirement in this core can be met by one person running a single small estate, such as one website and the systems behind it. How many people sign a change or approve a request is a setting, shipped as one (section 8.3).

The specification covers the defensive system. It does not specify models, prompts or detection content.

The threats in scope are set out in the [threat model](../docs/threat-model.md): agents directed by an adversary, someone else's agents that reach the estate with no hostile intent, and the organization's own agents acting outside their mandate, whether they coordinate through an orchestrator or through a channel they built themselves.

## 2. Terms

| Term | Meaning |
|---|---|
| Estate | Everything an organization owns or operates and must defend: hosts, services, identities, data, code, cloud accounts and the connections between them |
| Estate map | The ADF's model of the estate, kept current |
| Security property | A statement about the estate that the owners want kept true, with a way to check it |
| Finding | A structured record that a property is violated or that an event needs attention |
| Task | A unit of work with a finish that can be checked |
| Action type | A kind of defensive action the ADF can take, declared in the action catalog |
| Reversibility profile | How completely, how fast and until when an action can be undone, and what stays lost (section 7.2) |
| Regret | What the organization loses because the ADF acted (section 7.4) |
| Reach | What an action touches, directly and through dependencies (section 7.3) |
| Grant | A standing permission, signed in advance, that lets agents take named action types in a scope at an autonomy level until a stated time |
| Lock | A ceiling the owners set on autonomy for a cell, a band, an action type or a scope. No grant raises a level above it |
| Signer | A person whose key may sign the documents that set the ADF's rules. The ADF holds no signer's private key |
| Approver | A person the defaults name to decide requests at A1. An approver signs each answer with a key in the list of signers |
| Restriction | A tightening that takes effect with no signature: a pause, a revocation, a lock, a protected target or a lower rate limit. Only a signer lifts one (section 8.6) |
| Gate | The deterministic component that decides whether an action request is allowed |
| Lease | The time an action type gives its actions, counted from the moment an action is carried out. An action ends at expiry unless a person confirms it |
| Rate limit | The number of actions of one type in an hour after which each further one needs a person's approval |
| Evidence record | The record of one decision: what, why, on whose authority, with what result |

## 3. Design principles

Each principle puts one home-side advantage to work or protects the estate from the ADF itself.

1. **Map before acting.** The defender knows the estate and the intruder has to discover it. The ADF's first job is to make that knowledge complete and current. A system that cannot map an estate MUST NOT act on it.
2. **Decide in advance.** The defender has time before an attack. Decisions about what agents may do are made then, by accountable people, and executed later at machine speed. Elastic's first recommendation against attack frameworks is the same: choose beforehand which high-confidence detections start containment.
3. **Weigh regret.** What governs an action is what the organization loses if the action is wrong, or right and still costly, set against what it loses by waiting. Reversibility lowers the first loss and is one input among several. When two actions do the same job, the ADF takes the one with less regret.
4. **Low-regret actions buy time for high-regret decisions.** When a decision needs a person and the attack will not wait, the ADF holds the situation with an action it can undo cheaply and escalates.
5. **Use what the intruder reads.** An intruding agent takes in text from the systems it explores. The defender wrote those systems and can place content there. Later, item L11, gives the rules.
6. **Detect behavior.** The intruder's tools are public and can be run in a lab. The ADF watches for what the tools do.
7. **Treat the ADF as a target.** It holds authority and reads content an attacker can write. Agents that read untrusted content hold no authority to act.
8. **Record everything.** Every action has an owner on paper: the grant that allowed it or the person who approved it.
9. **Prefer plain automation.** A script or a rule that does the job is cheaper and more predictable than an agent. Agents take the work that needs reasoning.

## 4. Architecture

An ADF has five planes. A plane is a set of components with one job and one level of trust.

| Plane | Holds | Trust |
|---|---|---|
| Knowledge | Estate map, property registry, findings, evidence ledger | Readable by all planes; the ledger is append-only |
| Sensing | Read-only connectors to telemetry and authorized self-testing | Read-only on the estate |
| Reasoning | The agents, grouped by role | No credentials that change the estate |
| Authority | The gate, the action catalog, the grants, the list of signers, the approval service, the credential broker, the pause switch | No model inside. Changed only under a signature from a key the ADF does not hold |
| Actuation | Adapters that carry out typed actions on real tools | Holds a credential only for the duration of one approved action |

Agents in the reasoning plane fall into two zones:

- **Readers** take in untrusted content: logs, alerts, email, files, web pages, anything an attacker can influence. Readers emit findings in a fixed schema and nothing else.
- **Planners** take in findings and the estate map and emit action requests in a fixed schema. Planners never see raw untrusted content.

A request flows in one direction: reader, finding, planner, action request, gate, actuator, verification, evidence record.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../docs/diagrams/architecture-dark.png">
  <img alt="The sensing plane reads the estate. A reader agent turns raw content into findings in the knowledge plane. A planner agent takes findings and the estate map and sends an action request to the gate in the authority plane. The gate holds no model, follows rules the owner signed, and writes every decision to the evidence ledger. The actuation plane carries out one allowed action with a credential for that action only." src="../docs/diagrams/architecture-light.png">
</picture>

## 5. The estate map and security properties

### 5.1 Estate map

The map MUST record, for each asset: what it is, who owns it, how critical it is to the organization, what it depends on and what depends on it, which identities can reach it, and when each fact was last confirmed. It MUST list the automated agents the organization runs, with their identities and privileges, and every store that more than one automated workload can write to. It MUST also hold, as an asset, each outside address the organization depends on, such as a partner's gateway or its own VPN egress, and each source of telemetry a finding can rest on, with the sources that feed it. Facts carry their source and age, and a fact older than its stated freshness limit is treated as unknown.

The map is the basis for two computations the gate needs: the reach of an action and the criticality of what it touches.

The map also supplies derived facts that conditions read as attributes of an asset: how many assets depend on it, which workloads can write to it, how many of those workloads share a credential. A condition cannot compute these itself (Appendix B.1).

### 5.2 Security properties

A property MUST have an identifier, a statement, a scope expressed as a selection over the estate map, a check, an owner, and a verification interval. The check is a condition on one asset. The verifier evaluates it for each asset the scope selects, and the property holds when it is true for all of them. Examples:

- No management interface is reachable from the internet.
- Every non-human identity has a named owner and an expiry date.
- A vulnerability known to be exploited is patched or mitigated on critical services within the interval the owner set.
- No workstation identity can reach an administrator role in fewer than three steps.
- No two agent workloads share a credential that can write to a shared store.

The verifier keeps a result for each asset. A property is violated when its check is false for any asset the scope selects. It is unverified when no check is false and the verifier could not decide the scope or the check for some asset, or could not read the map to list the assets. It is true when the check is true for every asset selected. A scope that selects nothing, in a map the verifier could read, counts as true, and the report gives the number selected.

A property that has not been verified within its interval is reported as unverified. Unverified is a third state beside true and violated, and the ADF MUST NOT report it as true.

### 5.3 From property to task

A violated or unverified property produces a finding for each asset whose check failed or could not be made, or one for the property when the assets could not be listed. That one finding has the property itself as its subject, written `property:` and the property's identifier, and it names no asset. A finding produces a task whose finish is the property's own check passing. An attack has a goal that announces itself when reached. This step gives defensive work the same kind of checkable finish.

## 6. Findings

A finding MUST carry: an identifier, a class from the catalog, its subject, the assets involved, the property affected or none for a finding that rests on an event, what produced it, the sources it rests on, and the time. The subject and the assets are identifiers the gate resolves against the estate map. An identity is an asset like any other. One kind of subject is outside the map: a property, in the finding that says its assets could not be listed (section 5.3). The gate resolves no such subject. No action targets a property, so that finding counts toward no request's strength.

A finding rests on observed behavior. It MUST NOT depend on inferring hostile intent, because the source of an agentic intrusion may have none ([threat model](../docs/threat-model.md)).

Findings carry identifiers and values from fixed lists. Free text from untrusted sources is attached by reference for people to read and MUST NOT be placed into a planner's instructions.

Every finding belongs to a finding class registered in the catalog. The class fixes which producers may raise it and marks the deterministic ones: a rule or a check with no model in the chain.

The gate computes a strength for each request from the findings the request cites. No agent reports it. A finding counts when its subject is the request's target, or the asset the target resolves to, its class lists that kind of subject, and its class lists what produced it. A finding about any other subject does not count, whether or not the map holds that subject, and neither does a cited finding the gate cannot read. Neither is an error. The request has the strongest strength that applies.

| Strength | The request has it when |
|---|---|
| Mechanical | A finding that counts came from a producer its class marks deterministic, and the gate had the check run again for this request and it held |
| Corroborated | Two findings that count rest on sources that are disjoint and share no upstream source in the estate map |
| Single | Anything else, including a request that cites one finding a model produced and a request that cites none |

Running a check again is work for the sensing plane. The gate asks for the check on the finding's subject and gets one of three answers: it holds, it does not hold, or no answer. Only the first gives mechanical strength.

Two sources share an upstream when the map shows one feeding the other, or a third source feeding both, directly or through other sources. What feeds a source is what the map records as its dependencies (Appendix A.5). A source the map does not hold counts as sharing an upstream with every other source, and so does a source whose record is past its freshness limit, because what feeds it is then unknown. The rule holds wherever such a source appears, named by a finding or reached through the record of a source a finding names. A finding that rests on one, directly or through what feeds its sources, corroborates no other finding.

## 7. Defensive actions

### 7.1 Action types

Every action the ADF can take is declared in the action catalog. The ADF cannot take an action that is not in the catalog. An action type MUST declare:

| Field | Content |
|---|---|
| Verb and target type | What is done to what. Reuse the 20 actions and the targets of OASIS OpenC2 where they fit |
| Arguments | The name and type of each argument: an asset, an address, a count or a duration. A request carries every argument its action type declares and no other, each with a value of the declared type. A count is a whole number, zero or more |
| Function | The defensive function it serves, using the D3FEND tactics, with the D3FEND technique identifier where one exists |
| Preconditions | Conditions on the target that the gate checks by reading the estate map. A request with a precondition that is false or cannot be read is refused |
| Effect | The state change, in one sentence |
| Changes state | Whether the action changes the estate. A read does not |
| Reversibility | The declared profile: restore, the undo procedure and its effort, the undo window |
| Preparation | Steps that improve the profile when done first. Each names the fact that confirms it and the restore value it gives |
| Disruption | Who is affected while the action is in force: nobody, a party outside the organization, one person or process, or a service others use |
| Destroys value | Whether the action removes something worth keeping. The catalog MAY name finding classes for which it does not: a credential published in public, a file matching a known-malicious hash |
| Loss and residue | What stops working while the action is in force, and what stays lost after a perfect undo, such as evidence destroyed |
| Reach rule | How to count what the action touches: the target alone, or the target with everything that depends on it. The action type MAY name a count argument that the gate adds (section 7.3) |
| Lock | Optional: the highest autonomy level any grant may give this action type |
| Verification | A condition on the target that the gate checks after the action, or a stated reason why the effect cannot be confirmed. Elastic gives the reason: an Entra ID access token usually stays valid for 60 to 90 minutes after an account is disabled, so a revocation that was acknowledged may not stop the next request |
| Lease | How long an action of this type stays in force without a person's confirmation, or none. An action type whose restore is none declares none |
| Rate limit | The number of actions of this type in any one hour after which each further one needs a person's approval (section 8.5). Every action type that changes state declares one |
| Fallback | Optional: the action type the ADF requests on the same target when an approval for this one gets no answer (section 8.8). It has the same target type and declares no argument this type lacks |
| On ADF failure | Whether the action is held or released if the ADF stops |

The lease, the rate limit and the fallback have this one home. No grant and no request carries its own.

### 7.2 Reversibility profile

Reversibility belongs to one action on one target with the preparation actually done. The gate computes it for each request as a profile with six parts.

| Part | Values |
|---|---|
| Restore | Exact, partial or none: whether the earlier state can be brought back |
| Persistence | Whether the effect lasts until something undoes it, or ends by itself: a killed process can be started again, an isolated host stays isolated |
| Undo effort | An automatic call, a manual procedure, or coordination with another team or an outside party |
| Undo window | How long after the action the undo still works, or no limit |
| Loss while in force | What stops working until the action is undone |
| Residue | What stays lost after a perfect undo: evidence, a warning to the intruder, a notice sent outside the organization, business that did not happen |

Four rules apply:

1. **Preparation changes the profile.** A verified snapshot before a configuration change, or a verified forensic image before a rebuild, improves the restore value. The action type names the fact that confirms each preparation and the restore value it gives, and the gate MUST confirm the preparation by reading that fact. A preparation only improves: the gate takes the best restore value among the declared one and those of the preparations it confirmed. A fact it cannot read confirms nothing and is no error.
2. **An untested undo counts for less.** An undo counts as exercised on a target when the action type lists the target's asset type as tested, or `ip_address` for an address that belongs to no asset. For any other target, and for one whose type the map cannot give, the gate MUST treat restore as one step worse: exact becomes partial, partial becomes none, and none stays none. The gate applies preparation first and this rule second.
3. **Undo expires.** Snapshots age out and soft-deleted items are purged. The evidence record carries the undo window, and the ADF MUST ask a person to confirm or undo the action while at least the approval deadline for the action's regret band remains before the window closes. When the window is shorter than that deadline, the ADF asks as it carries the action out.
4. **An undo is an action.** The action type that undoes another is declared in the catalog and graded on its own profile. It can carry more regret than the action it reverses: re-enabling an account hands access back, and releasing a host reconnects it. A request to undo is decided like any other request. Two ends of an action are not requests: the end at its lease's expiry, which the decision that allowed the action already covers, and an end that a person carries out directly (section 8.4).

An undo is strongest when it is produced with the action. Shirudo's build step generates and signs the unload directive together with the mitigation it removes, and unloading checks that the two match.

No standard carries a reversibility profile today. OpenC2 has `cancel`, `restore` and a `duration` for effects that expire. D3FEND models restoration as a separate tactic and has no reversibility property. The NCSC's Recoverability scale grades restore and undo effort together from 0 to 4 and is the one graded scheme found.

Three documented cases show the range. A faulty Microsoft Defender rule deleted application shortcuts in January 2023, and the corrected rule did not restore them. Resetting the Kerberos KRBTGT password invalidates every ticket in a domain and has to be done twice, with CISA advising at least 10 hours between resets in large environments. Powering down or rebuilding a host loses what NIST calls volatile data, which exists only on the live system.

### 7.3 Reach

Reach is the set of assets an action affects. The action type's reach rule says how to count them: the target alone, or the target and every asset that depends on it, directly or through other assets, each counted once. The gate computes reach as that count and the highest criticality among the assets counted. Where the action type names a count argument, such as how many mailboxes a purge covers, the gate adds the number in the request to the count: a purge of 40 mailboxes on one mail service has a count of 41. An asset that another argument names says where or how the action is carried out, and it is outside reach.

When the map cannot resolve the target or one of its dependents, reach is unknown, and unknown reach MUST be treated as the widest, with criticality 3. A target or a dependent whose record is past its freshness limit resolves to that asset with its type, criticality and dependents unknown, so reach is unknown then too. No grant applies to a request whose reach is unknown. The NCSC table ranks unknown scope and unknown criticality below its top levels. This specification ranks unknown at the top, because an agent acts on what the map tells it.

Some action types act on something outside the estate, such as the source address of repeated login failures. Their target type is an address. The gate checks the address against the map: one that belongs to an asset is graded as that asset, and one that a map the gate could read assigns to no asset is a single target of criticality 0 with no tags, owner or dependents. An address that two assets carry cannot be resolved. An outside address the organization depends on is in the map as an asset for this reason (section 5.1). A block on a partner's gateway is graded by the gateway's criticality, and a protected rule can send it to a person.

### 7.4 Regret

Regret is what the organization loses because the ADF acted. It has two sources: the finding was wrong and the action hit something legitimate, or the finding was right and the action still cost something. Waiting has a regret of its own, which is what the intruder gains while a person decides. [The authority model](../docs/authority-model.md) gives the reasoning and worked cases.

Reversibility is one input to regret. It turns a permanent loss into a temporary one, and its weight depends on how likely the action is to be wrong and on what the changed thing is worth. An automatic block on a brute-force source is visible to the attacker and stays automatic. A credential found in public is revoked at once although revocation cannot be undone. A host that runs a critical service is isolated with care although isolation can be undone in seconds.

The gate computes a regret band for each request from these inputs:

| Input | Source |
|---|---|
| Reversibility profile | Section 7.2 |
| Reach and criticality | Section 7.3 |
| Value destroyed | The action type and the finding: a leaked credential or a known-malicious file has none |
| Strength | The findings the request cites (section 6): mechanical, corroborated or single |

The gate applies these rules in order and takes the first that matches. The three thresholds are parameters with shipped values: a short lease is 15 minutes or less, small reach is a count of one, and wide reach is a count above 25.

| Order | Band | The request matches when any of these holds |
|---|---|---|
| 1 | High | The action changes state, and any of these holds. The residue includes a notice sent outside the organization, the value `outside_notice`, and no other residue value meets this test. Something of criticality 3 is within reach, or reach is unknown. Undo needs coordination. Restore is none and the action destroys value. Reach is wide |
| 2 | Low | The action changes no state. Or restore is exact, undo is automatic, the disruption is none, an outside party, or one person or process, reach is small, nothing within reach is above criticality 1, and the action type's lease is short. Or the action destroys nothing of value, the strength is mechanical, and nothing within reach is above criticality 1 |
| 3 | Moderate | Everything else |

An action type with no lease is graded as staying in force indefinitely, so the second low-band test never applies to it. An action whose disruption is declared as one person is graded as disrupting a service when the target has dependents in the estate map, or the map cannot say. Any other declared disruption stands, and the decision carries the graded value. Restore is the value after preparation and after the rule for an untested undo (section 7.2). An action destroys value when its type says so, unless a finding that counts (section 6) belongs to a class the type lists as an exception.

An exception covers everything the action destroys, and the gate cannot test whether it should. A signer lists a class only when its findings show that all of it is worthless, or when the owner accepts losing the rest, and `loss_while_in_force` then says what that is. A leaked credential is worthless in itself. An attempt with a decoy login condemns the intruder's session and says nothing about other people's sessions from the same address.

An organization MAY redraw the band boundaries. The boundaries in force MUST be recorded with the grants.

**Least regret that does the job.** When two action types achieve the same effect on a target, the planner MUST request the one in the lower band: quarantine before deletion, disabling before removal, isolation before shutdown, rate limiting before blocking. The rule binds the planner. The gate cannot test it, because the catalog does not say which action types do the same job, and the evidence record shows the choice the planner made.

The five dimensions the UK NCSC scores for a defensive action map onto these inputs:

| NCSC dimension | Input in this specification |
|---|---|
| Potency | The action type's verb and effect |
| Scope | Reach, as a count |
| Criticality | Highest criticality within reach |
| Rollout confidence | The action type's record in shadow mode and in rehearsal (Later, L1) |
| Recoverability | The restore and undo effort parts of the reversibility profile |

The NCSC table has no rule for combining the five scores and no threshold that turns a score into an approval requirement. The bands above and the defaults in section 8.3 supply both.

The NCSC names an open problem: proving that an action labelled low risk is low risk. This specification narrows it. Reach and criticality come from the estate map, reversibility comes from tested undos, and rollout confidence comes from a recorded history. Each can be audited.

## 8. Authority

### 8.1 Grants

A grant is written and signed before it is needed, by a person accountable for the estate. It does one thing: it lets agents take named action types, in a scope, at an autonomy level, until a stated time. Its fields are an identifier, a state, its signers and their signatures, an expiry, a scope, the action types and the level. Two more are optional: the finding strength it requires and the highest regret band it reaches. Appendix A.2 gives the format.

A grant raises what agents may do and never lowers it. Everything else that shapes an action has one home. The lease, the rate limit and the fallback belong to the action type (section 7.1). The approvers and their deadline belong to the defaults, by regret band (section 8.3). Locks and protected targets do the lowering (section 8.3).

A grant has a state: proposed, active, paused, expired or revoked. The gate keeps the state, and no signature covers it. A grant is proposed until it carries enough valid signatures and the policy with the grant in it passes the lock checks of Appendix C, and it is then active. One valid signature is enough, unless the defaults ask for more (section 8.3). A grant names its signers, the people accountable for it, and only their signatures count toward it. A grant that names fewer signers than the number of signatures the defaults ask for stays proposed. The list is part of the signed content, so adding a person takes a new grant under a new identifier. The gate first holds a grant when it receives one with a valid signature, and from then the identifier belongs to that content. A signer adds a signature by submitting the same content again: the gate keeps every valid signature it has received for the grant and checks the grant again against the policy then in force. A grant with other content under an identifier the gate holds is refused, whatever state the first is in. An unsigned grant reserves nothing, and submitting the content of a revoked or an expired grant again changes nothing. A grant is paused while a restriction pauses it, revoked once a restriction revokes it (section 8.6), and expired from the time it names. Expiry needs no record: a grant gives nothing from that instant, whatever state the gate last recorded for it. Signing is what activates a grant, so a state written into a file changes nothing. A signature covers the grant's content, and a grant changed after signing no longer verifies and is ignored.

Writing a grant is where risk is weighed against reward. The first question is the low-regret test from Johns Hopkins APL's IACD program: would this action disrupt operations even if the finding behind it were wrong? An action that passes is a candidate for a standing grant. For each action type and scope, the owners then compare two losses: what acting costs when the action is wrong or has side effects, and what waiting for a person costs at the attacker's pace. Google's Threat Intelligence Group logged the ARTEX framework acting in bursts of roughly 2 to 25 seconds, and Microsoft reports multiple instances where the time from first targeting to privileged access was under three hours. The grant records the owners' answer, and the gate applies it without weighing anything again.

Leaving an action to approval is one of the answers the owners can give, and it has a cost: the action waits, and an unanswered request expires.

### 8.2 Autonomy levels

| Level | The ADF may |
|---|---|
| A0, advise | Describe the finding and recommend an action |
| A1, prepare | Stage the action with its evidence and undo for one-step approval |
| A2, act on a lease | Carry out an action that changes no state, or one whose type declares a lease, notify, and end it at expiry unless a person confirms |
| A3, act and hold | Also carry out an action whose type declares no lease, which stays in force until a person or a verified condition ends it |

Autonomy is set for each action type in each scope. An ADF has no single autonomy level. An action allowed at A3 whose type declares a lease still carries it (section 8.4).

The CETaS paper, a study with 31 participants, asked practitioners what autonomy they would accept for each D3FEND tactic, on the UK Ministry of Defence's five-level scale. They accepted the most for detection, put isolation and deception mostly at conditional autonomy, and kept eviction mostly at pre-set tasks an operator starts. The defaults in section 8.3 produce the same order for a stated reason: eviction and restoration hold most of the high-regret actions.

### 8.3 Defaults by regret band

An ADF ships with these defaults. They apply wherever no grant says otherwise.

| Regret band | Finding checked mechanically | Finding corroborated | Finding from one source |
|---|---|---|---|
| Low | A3 | A2 | A2 |
| Moderate | A2 | A2 | A1 |
| High | A1 | A1 | A0 |

No band is closed to automation, and the specification ships with no band locked. A grant MAY raise any cell for its action types in its scope. When several grants cover a request, the highest level any of them gives applies, and nothing in a grant lowers a level. An action that changes state and has nothing to end at expiry cannot run at A2. When its type declares no lease, or a restore of none, the level A2 is forbidden for every request of that type: the action runs at A3 where a rule gives A3 and nothing forbids it, and otherwise at A1 or below. The declared values decide, before preparation and the rule for an untested undo.

The burden rises with the band. A grant names the highest regret band it reaches, and a grant that names none reaches the moderate band. It gives its level to a request in the high band only when it says `highest_band: high`. A signer SHOULD state, when activating such a grant, what can be lost and why the loss is accepted, and the evidence ledger keeps the statement with the record of the activation.

The defaults document also names who approves a request at A1, how many approvals it needs, and by when, for each regret band (Appendix A.3). Approval terms have this one home. The shipped defaults ask for one approval in every band. An approver is a person in the list of signers, and one person can be both signer and approver.

The same document holds the number of signatures a signed document needs to take effect: a grant, the defaults with their locks, the action catalog, a property or the list of signers. It ships as one. An organization with more people raises either number there. The document also says how long a decision to allow stays valid for execution, shipped as five minutes.

A defaults document is complete. It carries every field, and the one in force replaces the one before it with nothing merged.

An organization MAY lock a cell, a band, an action type or a scope, so that no grant can raise it above the locked level, and MAY list protected targets, on which no action runs above A1 whatever its band. A lock is also the way to set a level below the shipped default. Existing projects differ on the top of the range, and locks let an organization take either position. AiSOC and Wazuh-Autopilot fix their highest class as never automatic. Vigil keeps a separate switch for irreversible acts that a person may turn on. kodeblue kills a process without asking when checks on the process itself pass.

### 8.4 Leases

An action type declares its lease, and every action of that type carries it, however the action came to run: allowed at A2 or A3, or approved at A1. The lease runs from the moment the action is carried out. At expiry the action ends in the way its action type declares, and the evidence ledger records it. A person can confirm the action, which keeps it in force with no expiry, extend the lease by a stated time, or end it early. An action whose type declares no lease stays in force until a person or a verified condition ends it.

The end at expiry belongs to the action. The decision that allowed the action covers it, so it needs no approval and no decision of its own, it runs while the pause switch is on, and it is not counted against a rate limit.

A person the owner has given control of the ADF MAY end an action early by acting directly. The ADF takes this only through a channel that no agent can use, and the channel establishes who the person is. Where one owner runs the ADF on one host, administrator access to that host is enough. A direct end is not a request: the gate makes no decision, the pause switch does not stop it, and it is not counted against a rate limit. It covers one recorded action in force and runs only the undo that the action's type declares, on the same target. Anything wider is a request, whoever asks. The ADF undoes only its own change. When the target no longer holds the state the ADF left it in, it changes nothing and tells the person. The `undone` record names the person and carries no undo decision (Appendix A.9). When the undo fails, or its effect cannot be verified or recorded, the action still counts as in force and the ADF tells the person. An undo that an agent asks for before expiry is a request like any other (section 7.2).

An effect can also vanish by itself, as when a host restarts. The ADF records an `undone` that names no person once it has read the target and found the effect gone. Putting the effect back is a new request.

At expiry the undo runs only if the target is still in the state the ADF left it in: every attribute the action changed, which its record lists under `state_before`, still holds the value the action gave it. Any other value is a change made in the meantime, and it stands, whether a person made it or something else did, because the ADF sees only that the state differs. No undo runs, the record of the end says that the ADF left the target as it found it, and for the ADF the action has ended: it is in force no longer, and no notice is required. A person who wants an action kept as the ADF made it confirms it before the lease ends. When the ADF cannot read the target's state at expiry, the undo does not run either, and the end has failed. When the end fails or its effect cannot be verified, the ADF records that, treats the action as still in force and notifies the approvers the defaults name for the action's regret band.

### 8.5 Rate limits and the pause switch

An action type that changes state declares a rate limit: the number of actions of that type, across the estate, that the ADF may carry out in any one hour before each further one needs a person. It is one number. The gate keeps a count for each action type: the actions carried out in the hour that ends at the decision, however each came to run, and the decisions to allow that are still valid and not yet carried out. An action carried out exactly one hour earlier is outside the count, a decision is counted once, and the request being decided is not in it. An action type with no rate limit has no count, and this rule never applies to it. When the count has reached the limit, every further request for that action type gets at most A1, whichever grant would have allowed it, and the ADF notifies the approvers the defaults name. An action a person approves runs although the count is at the limit, and it is counted. A rate limit bounds what a compromised ADF, or one that is simply wrong, can do before a person looks. A shadow decision is in none of these counts. A shadow evaluation keeps counts of its own, in which each shadow decision to allow counts as an action carried out when it was decided.

A pause switch drops every action type to A0 at once. Lifting the pause carries out nothing that was asked for while it was on. Each such request needs a new decision. Actions already in force keep their leases and end at expiry (section 8.4).

### 8.6 Tightening and loosening

Making the ADF more cautious and making it less cautious need different authority.

- Any person in the list of signers, and any ADF component, MAY tighten: pause or revoke a grant, add a lock or a protected target, lower a rate limit, engage the pause switch. Each of these is a restriction (Appendix A.11). A restriction needs no signature, takes effect at once and is written to the evidence ledger with who set it.
- Only a signer MAY loosen: activate a grant, remove a lock or a protection, raise a rate limit, lift the pause. A signer loosens by signing a document, a new version of one, or a lift that names one restriction and ends it. A revoked grant does not return, and a signer who wants it again signs a new one.
- The ADF MAY lower its own autonomy on evidence and MUST NOT raise it.

The gate decides on the signed documents in force together with the restrictions in force.

Four of the five existing projects read for this specification enforce this asymmetry in some form.

### 8.7 The gate

The gate is deterministic code with no model in it. For each action request it MUST, in the order Appendix B.3 fixes:

1. validate the request against the schema and the catalog, and refuse anything else;
2. read the pause switch, and advise when it is on;
3. resolve the target in the estate map, compute the request's strength, the reach, the reversibility profile and the regret band, and refuse when these facts do not conform to the schema;
4. check the action's preconditions by reading the estate map, without relying on what the requesting agent reported, and refuse when one is false or cannot be read;
5. collect what raises the level: the default cell, and every active grant that covers the action type, the target, the strength and the regret band;
6. collect what lowers it: locks, protected targets and a rate limit that has been reached;
7. decide on the highest level that something raises and nothing lowers: allow at that level, require the approvals the defaults name for the band, or advise;
8. write the decision to the evidence ledger before anything is carried out.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../docs/diagrams/gate-dark.png">
  <img alt="The gate reads policy, validates the request, checks the pause switch, reads facts and checks preconditions. Any failure refuses, and a pause gives advice only. It then takes the highest level that a default or a grant raises and nothing lowers. A3 or A2 allows, A1 asks for approval, and A0 advises. A signed approval sends the request through the whole path again." src="../docs/diagrams/gate-light.png">
</picture>

A decision to allow authorizes one execution on the named target within a validity window, and the actuator MUST refuse it afterward. The length of the window is a setting in the defaults document, shipped as five minutes. Shirudo's threat model shows what happens otherwise: with no expiry on signed directives, "every directive ever published is root's to apply at any time".

Above the low band, a grant applies only to a request whose strength is corroborated or mechanical, unless the grant names another strength.

Six further rules apply to every decision:

- **Approvals bind to the request.** An approval names the decision that asked for it, and through that decision one action type with one set of arguments on one target. When the approvals that decision needs are in, the gate works through the same request once more, with the policy and the facts as they are then (Appendix B.3). The action runs at A1 if the level is still A1 or above and the approvals meet the terms the defaults then give for the band then computed. An approval serves that one pass and no other. A pass that ends in advice or a refusal ends the request, and one execution consumes an allow.
- **Agents do not approve.** An approval is a person's decision, signed with a key the ADF does not hold. No agent and no ADF component can approve a request. A person who asked for an action may approve it.
- **The decision is checked again at execution.** Grants, rate limits, locks, restrictions and the pause switch are read when the action runs as well as when it was requested.
- **Unreadable means stricter.** When the gate cannot read an input (the map, a grant, a rate-limit count, the pause switch), it takes the more cautious outcome.
- **Facts are checked against a schema.** On every request, the facts about the target, the requester and the request are validated against a declared schema before any rule is evaluated. A request whose facts do not conform is refused.
- **An error means stricter.** When evaluating a rule raises an error, a lock or a protection counts as applying, and a grant counts as absent. A policy engine may skip a rule that fails, including one that forbids, so the gate MUST look for evaluation errors itself and MUST NOT rely on the engine's answer alone. When the gate cannot tell which rule an error belongs to, it refuses the request.

### 8.8 When approval does not arrive

A request at A1 goes to the approvers the defaults name for its regret band and expires at their deadline, counted from the decision. A rejection from any of them ends the request: the action does not run and no fallback follows. A request that reaches its deadline with fewer approvals than the band needs, and no rejection, has expired unanswered. The action does not run, which is how Microsoft Defender and Splunk SOAR treat unanswered requests today.

An action type MAY name a fallback: the lowest-regret action type that holds the situation. When a request for the action type expires unanswered, the ADF requests the fallback on the same target and notifies the approvers. The fallback is a request like any other. It names the same target and cites the same findings, and for each argument the fallback's type declares it carries the value the expired request gave. A fallback's type has the target type of the type that names it, and every argument it declares is one that type declares with the same type. The gate checks this whenever an action type takes effect, and a version that would break it on either side does not take effect. The gate grades the fallback and decides it on its own action type, and the ADF does not follow a fallback's own fallback. With no fallback named, the ADF waits.

## 9. Evidence records

The gate writes a record of every decision before anything is carried out. What follows a decision is written as further records that name it: an approval or a rejection, the action carried out with its result and verification, a confirmation or an extension, the end at expiry, an undo. A restriction and a lift are records too, and so is each signed document as it takes effect. In shadow mode the gate writes the decision, marked as shadow, and no record says the action was carried out. A shadow decision's policy digest covers the documents the shadow evaluation used, proposed ones among them (Appendix B.4).

Together the records for one decision hold: the action request, in the fields the decision repeats from it (Appendix A.4); the identifiers of the findings behind it, and through each finding its property; the grants or the approvers; the strength, reach, criticality, reversibility profile and regret band the gate computed; the state before the action; the result and its verification; the undo handle and its expiry; the agent, model, harness version and settings; who or what made the request; a digest of the policy in force and, where the gate compiles it into another form, a digest of the compiled policy set; whether the result was verified or left unverified; the cost in tokens and time. A decision made when the policy could not be read carries no digest and says why.

The record SHOULD extend the Remediation Activity event of the Open Cybersecurity Schema Framework (OCSF, class 7001), which already carries the D3FEND tactic and a command identifier. This specification adds what that event lacks: the grant, the computed reversibility profile and regret band, the undo handle and the agent's model and harness.

Records are written to an append-only ledger. Each carries the hash of the record before it and a signature from a key the ADF holds for this one purpose. That key signs records and nothing else, and it is in no list of signers. ADF components can add records and cannot change or delete them. The chain of hashes shows a record that was changed or removed. Records cut from the end show only against a copy of the latest hash kept elsewhere, which the copy in section 10 provides. The ledger SHOULD live where no action in the catalog can reach it. Shirudo is one worked example: it records each load and unload in a register backed by the host's TPM, which an operator verifies offline.

## 10. Protecting the ADF

The ADF can fail in two ways: an attacker steers it, or it errs with no attacker involved. The same controls answer both.

The first three follow a principle from a 2025 paper on securing LLM agents: once an agent has taken in untrusted input, "it must be constrained so that it is impossible for that input to trigger any consequential actions." The split between readers and planners is the dual-model pattern Simon Willison described in 2023. Google DeepMind's CaMeL measured the price of a design in this family: 77% of benchmark tasks completed with a security guarantee, against 84% with no defense.

1. **Readers hold nothing.** A reader has no credential that changes the estate. Its only output is schema-valid findings.
2. **Planners see no raw content.** Text an attacker could have written reaches people by reference and never reaches a planner's instructions.
3. **No model in the gate.**
4. **No standing credentials.** The broker issues a credential for one allowed action on one target, valid no longer than the decision it serves. Google's readiness checklist asks for the same thing: "task-specific, short-lived, token-based authorizations at the time of execution".
5. **The ADF cannot change its own rules.** Grants, the defaults with their locks, the action catalog, the properties and the list of signers take effect only under a signature from a key the ADF does not hold, and so does the lifting of a restriction. That key is the protection. A person keeps it, and no agent or ADF component can use it.
6. **A copy can leave the ADF.** The owner MAY name a destination that no action in the catalog can reach, and the ADF then sends a copy of every evidence record there as it is written. The destination is a setting in the defaults document (Appendix A.3).
7. **Stopping is safe.** Revoking the ADF's access leaves the estate running. Each action in force then follows its declared on-failure behavior.
8. **Changes that reach many systems are staged.** A change that would reach more than one system at once, such as a new version of the ADF or a detection rule, runs in shadow mode on a small scope before it runs everywhere. The whole rollout counts, so a change sent to a hundred hosts one at a time is staged too. In shadow mode the ADF records what it would have done and carries nothing out. For a change that reaches a single system, the stage is an option its owner MAY use. CrowdStrike's outage of July 2024 and Cloudflare's of July 2019 both began with detection content sent everywhere in one step.
9. **Corroboration for consequential actions.** By default, one reader, one log source or one alert is not enough for an action above the low band.
10. **No coordination through a store an intruder can write.** The ADF's agents exchange findings and requests through the knowledge plane and nowhere else.

## 11. Functions and roles

The ADF covers seven functions, taken from the MITRE D3FEND tactics. An implementation states which it covers.

| Function | The ADF's work | Typical regret |
|---|---|---|
| Model | Build and maintain the estate map | Low |
| Harden | Find, validate and fix weaknesses; prepare tested changes | Moderate, usually with a person merging |
| Detect | Verify properties; write and test detections; raise findings | Low for one system; high for a rule pushed everywhere at once |
| Isolate | Separate a host, account or workload from the rest | Low to moderate; high on critical services |
| Deceive | Place and tend decoys (Later, L11) | Low |
| Evict | Remove an intruder's access and footholds | Moderate to high |
| Restore | Return systems to a known good state | Moderate to high |

Roles are groupings of agents and skills by function. The specification does not fix their number or names.

## 12. Installation and first run

An ADF MUST install with one command and MUST be read-only until a signer puts a policy in force. The installer creates read credentials only. It writes the first list of signers, which holds the public key of the person installing. That person signs the list with the matching private key, which stays with them and never enters the ADF. The action catalog, the defaults and the properties arrive as proposals. None takes effect until a signer signs it, so the ADF can carry out no action before then.

The installer MAY show the person installing the starting policy and take one confirmation for all of it. The confirmation signs exactly the documents shown, with that person's key. Before it asks, the installer MUST say which actions the ADF may then carry out without a person, the lease and rate limit of each, what each can destroy for good, and what stays in force if the ADF stops.

The ADF acts under the policy once every document in it is signed and in force. If the person declines, a signature fails or the defaults ask for more signatures, a new installation changes nothing in the estate and an existing one keeps the policy it had. Whatever else the installer changes in the estate, such as placing a decoy, waits for the same moment.

The first run builds the estate map and proposes properties for the owner to edit and sign. It MAY start shadow mode, which evaluates the proposed documents and carries nothing out. No period in shadow mode is required before a signed policy takes effect, and a rollout to several systems is still staged (section 10, rule 8). An organization that signs nothing yet gets a map and a list of the proposed properties its estate violates on the first day, before it has granted any authority.

## 13. Profiles

An implementation declares the profile it meets. Each profile includes the ones before it. A profile says which functions the implementation has working action types for (section 11). It gives no authority: signed policy and the gate decide what runs, and at which level, in every profile.

| Profile | Functions it adds | What the implementation can carry out |
|---|---|---|
| Map | Model, Detect | Nothing that changes the estate |
| Harden | Harden | Actions a person approved, at A1 |
| Hold | Isolate | Also actions at A2 and A3, with leases and rate limits |
| Respond | Evict, Restore | The same, for eviction and restoration |

An implementation MAY also support a function that a later profile adds before it meets the profiles in between, such as Isolate without Harden. It then names, beside the profile it declares, each action type it can carry out on a real estate, whether it can carry out an approved action, and which actions cannot be undone. An example is "Map, with address blocking on Linux". What it has only tested is named as such. Deceive belongs to Later, L11, and an implementation that supports it says so in the same way.

An ADF is read-only when no action that changes the estate is enabled. An owner who wants a ceiling, such as nothing above A1, sets it with a lock (section 8.3).

## 14. Measures

An implementation SHOULD report these measures.

| Measure | Definition |
|---|---|
| Time to hold | From the first event that violates a security property to the moment the property is verified true again |
| Self-inflicted downtime | Service-minutes lost to the ADF's own actions, weighted by how critical the service is |
| Wrong-action rate | The share of actions taken on a finding that proved false |
| Reversal rate | The share of actions later undone as mistakes |
| Irreversible actions | The count of actions whose restore is none, and the share that had a person's approval |
| Evidence completeness | The share of actions with a complete record: finding, authority, state before, result, verification, undo |
| Cost | Tokens and time for each property held |
| Settings sensitivity | How much the measures above move when the harness settings change and the model stays fixed |

A measure whose denominator is zero is reported as not available. An action whose result was left unverified is counted apart from the verified ones in every rate. Time to hold ends at a verified check, and a property still unverified has none. Wrong-action rate and reversal rate need a label for each action, from a person or from the range that staged the event, and actions without a label are reported as a count. Service-minutes come from a measurement of the service that the ADF does not produce.

## 15. Relation to existing work

| Work | What it provides | How this specification uses it |
|---|---|---|
| OASIS OpenC2 | A language for commanding defensive tools: actions, targets, actuators | The vocabulary between the gate and the actuators |
| OASIS CACAO v2.0 | A format for security playbooks, with manual steps, step owners and signatures | A way to exchange multi-step plans |
| OCSF Remediation Activity | An event format for an executed defensive action | The base of the evidence record |
| JHU/APL IACD | The low-regret test for automating an action | The first question when writing a grant |
| CETaS, "Authorised bounds for autonomous agents" | The call for a permissions specification; survey data on acceptable autonomy per D3FEND tactic | The motivation, and a check on the defaults |
| Beurer-Kellner et al., "Design Patterns for Securing LLM Agents against Prompt Injections"; Willison's dual-model pattern; CaMeL | Structural ways to keep untrusted input from triggering actions | Section 10 |
| OWASP, guidance on agentic applications | Tool access control, just-in-time access, forensic logging; the threat of overwhelming the people who approve | Sections 8 and 10 |
| Model Context Protocol tool annotations | Hints a tool can declare: read-only, destructive, idempotent, open-world | A starting point for actuator adapters. The protocol says clients must not rely on hints from untrusted servers, so the action catalog is the authority |
| Cedar | An open-source policy language with permit and forbid rules and a schema validator | The syntax of conditions (Appendix B.1). The signed documents of Appendix A are the canonical form |
| MITRE D3FEND | A taxonomy of defensive techniques | The seven functions |
| UK NCSC, "One does not simply defend agentically" | Five risk dimensions for a defensive action | Section 7.4 |
| OpenAI, Defense Factory | A continuous loop that finds, validates and fixes vulnerabilities | A model for the Harden function |
| Google Cloud and Mandiant, "The Defender's Advantage: Applying Agentic Systems" | An operating model of six functions and a readiness checklist | Requirements for the organization around an ADF |
| Shirudo (OpenAI and Cisco) | An open-source runtime that loads and unloads signed mitigations on running Linux systems, with a TPM-backed record | An actuator for the Harden and Isolate functions on Linux hosts, with a prebuilt undo. It supplies the mechanism and leaves open who may deploy what, for how long, and on how many systems, which is what grants, leases and rate limits decide |
| DARPA AIxCC systems | Open-source systems that find and patch vulnerabilities | Components for the Harden function |
| OpenAI `codex-security`; Anthropic's reference harness | Open skills for finding, validating and fixing vulnerabilities | Components for the Harden function |
| AiSOC | An open defensive agent system with a contract per action, checked at dispatch: impact class, approval requirement, reversal class | The nearest existing implementation of sections 7 and 8, with fixed values per action type |
| kodeblue | Per-host agents with a root-owned policy read by a helper outside the agent | An existing form of the gate in section 8.7 |
| Vigil; Wazuh-Autopilot; aegis | Approval queues, autonomy levels that only people raise, two-person rules, timed revert | Existing forms of sections 8.2 and 8.4, and of earned autonomy (Later, L1) |

The projects in the last three rows were assessed from their documentation and source. None was run.

## 16. Open questions

0. **Fit with existing projects.** A reading of five projects' policy source found that the defaults, action types, grants and the Later additions can express most of what they enforce ([existing systems](../docs/existing-systems.md)). The check that remains is mechanical: translate each project's shipped policy into Appendix A's format and compare decisions on the same requests. Arbitrary programs in a policy language, as aegis allows, are outside what a grant can say.

1. **On-failure behavior.** When the ADF stops while a host is isolated, releasing the host may free an intruder and holding it extends an outage. The specification makes each action type declare the answer in advance. Whether a safe general default exists is open.
2. **Strength.** Grants and defaults depend on the three strengths. Whether a mechanical or a corroborated finding proves wrong less often than a single one, and by how much, is for the evaluation to measure.
2a. **Band boundaries.** The three bands are a first cut. Range tests should show how often actions in each band turn out wrong, and move the boundaries.
3. **Corroboration.** Two sources that look independent may share an upstream input. The estate map records what feeds each source (section 5.1). How complete that record can be kept is open.
4. **Grant complexity.** A table of grants can grow until nobody understands it. The specification needs a small default set that an organization with no security team can adopt as written.
5. **Decoys and the organization's own agents.** Registration in the estate map helps tools that consult the map (Later, L11). Agents that do not consult it will still read the decoys.
6. **Approval load.** OWASP names a threat it calls overwhelming the human in the loop: enough requests and people approve without reading. Rate limits cap actions. Nothing here yet caps or batches approval requests.
7. **Cost.** Continuous verification by agents costs tokens every day. The cheapest mix of scripts, rules and agents for each function is unmeasured.

## Appendix A. Document formats

The formats are YAML 1.2 with its core schema. A document uses maps, lists, strings, integers, booleans and null, with no floating-point numbers, anchors, tags or repeated keys. Times and durations are strings (Appendix B.5). The examples show every field a core document of that kind may carry, and the Later part lists the fields its items add. Values are illustrations, and a hash, a key or a signature cut short with `...` stands for the full value. Every document carries `kind` and `spec`. The `spec` field names the version of the specification as `adf/0.1`, and every release of version 0.1 uses that value. Conditions in `scope`, `protected`, `preconditions`, `verification` and `check` are written in the syntax Appendix B.1 defines.

Action types, finding classes, grants, properties, the defaults and the list of signers are signed documents, and each carries `signatures` (Appendix B.4). Each except a grant also carries `replaces`: the hash of the version it takes the place of, or null for the first. The gate accepts a new version only when `replaces` names the version in force, so an earlier version cannot be brought back. A grant is never replaced. A signer revokes it and signs another under a new identifier, and the gate refuses a grant that puts other content under an identifier it holds (section 8.1).

### A.1 Action type

```yaml
kind: action_type
spec: adf/0.1
id: isolate_host
verb: contain                # an OpenC2 action
target: host                 # the type prefix a request's target carries (B.5): host, identity, service, store, ip_address
arguments: {}                # the name and type of each argument: asset | address | count | duration; a request carries every one
function: isolate            # a D3FEND tactic
technique: Network Isolation # the D3FEND technique, where one exists
preconditions:               # conditions on the target; a false or unreadable one refuses the request
  - resource.isolation_supported
effect: The host can reach only the management network.
changes_state: true          # false for an action that only reads
reversibility:
  restore: exact             # exact | partial | none
  persistence: until_undone  # until_undone | ends_by_itself
  undo: release_host         # the action type that undoes this one, or null
  undo_effort: automatic     # automatic | procedure | coordination
  undo_window: none          # how long after the action the undo still works: a duration, or none for no limit
  tested_on: [workstation, server]   # the asset types (A.5) the undo has been exercised on; ip_address for an address in no asset
preparation: []              # each entry: {confirmed_by: a fact on the target, restore: the value it gives}
disruption: one              # none | outside | one | service
destroys_value: false
no_value_for: []             # finding classes for which the action destroys nothing of value
loss_while_in_force: Every service the host provides is unreachable.
residue: []                  # evidence | warning | outside_notice | lost_business
reach: dependents            # target | dependents
reach_count: null            # optional: the count argument the gate adds to reach
verification: resource.isolated   # a condition on the target after the action, or null
unverifiable: null           # the reason, when verification is null
lease: 1h                    # a duration, or none; the only lease an action of this type carries
rate_limit: 20               # actions of this type in any one hour before each further one needs approval
fallback: null               # optional: the action type requested when an approval gets no answer; same target type, no argument this type lacks
on_adf_failure: hold         # hold | release
lock: A2                     # optional: no grant may give more
replaces: null
signatures:
  - {signer: person:owner, signature: "-----BEGIN SSH SIGNATURE----- ..."}
```

An argument's value follows its declared type: an asset is an identifier with a type prefix, whichever prefix, an address is written with `ip_address:`, a count is a whole number of zero or more, and a duration is written as Appendix B.5 writes one.

### A.2 Grant

```yaml
kind: grant
spec: adf/0.1
id: isolate-workstations
state: active                # kept by the gate: proposed | active | paused | expired | revoked
signers: [person:owner]      # the people accountable for the grant; a signature counts only from one of them
signatures:                  # each covers the canonical form, Appendix B.4
  - {signer: person:owner, signature: "-----BEGIN SSH SIGNATURE----- ..."}
expires: 2027-06-30T00:00:00Z   # the grant is in force before this time
scope: resource.type == "workstation" && resource.criticality <= 1
action_types: [isolate_host, revoke_sessions]
level: A2                    # A1 | A2 | A3
minimum_strength: single     # optional: mechanical | corroborated | single
highest_band: moderate       # optional: low | moderate | high; moderate when absent
```

### A.3 Defaults, approval terms, locks and protected targets

The shipped defaults, for one owner:

```yaml
kind: defaults
spec: adf/0.1
signatures_needed: 1         # the signatures a signed document needs to take effect, Appendix B.4
decision_valid_for: 5m       # how long a decision to allow may wait for execution
bands:                       # thresholds for the rules in section 7.4
  short_lease: 15m           # a lease is short at or below this
  small_reach: 1             # reach is small at or below this count
  wide_reach: 25             # reach is wide above this count
matrix:                      # regret band, then strength
  low:      {mechanical: A3, corroborated: A2, single: A2}
  moderate: {mechanical: A2, corroborated: A2, single: A1}
  high:     {mechanical: A1, corroborated: A1, single: A0}
approval:                    # who approves a request at A1, by regret band
  low:      {approvers: [person:owner], needed: 1, deadline: 30m}
  moderate: {approvers: [person:owner], needed: 1, deadline: 30m}
  high:     {approvers: [person:owner], needed: 1, deadline: 1h}
record_copy: null            # optional: the address of a destination outside the ADF's reach for a copy of every evidence record
locks: []                    # nothing ships locked
protected: []
replaces: null
signatures:
  - {signer: person:owner, signature: "-----BEGIN SSH SIGNATURE----- ..."}
```

A team changes the same document. This one asks for two signatures on every change and two approvals in the high band, and adds locks and protected targets of its own. Its entries are illustrations, and none of them ships:

```yaml
kind: defaults
spec: adf/0.1
signatures_needed: 2
decision_valid_for: 5m
bands: {short_lease: 15m, small_reach: 1, wide_reach: 25}
matrix:
  low:      {mechanical: A3, corroborated: A2, single: A2}
  moderate: {mechanical: A2, corroborated: A2, single: A1}
  high:     {mechanical: A1, corroborated: A1, single: A0}
approval:
  low:      {approvers: [person:analyst-1, person:analyst-2], needed: 1, deadline: 30m}
  moderate: {approvers: [person:analyst-1, person:analyst-2], needed: 1, deadline: 30m}
  high:     {approvers: [person:security-lead, person:it-operations-lead], needed: 2, deadline: 1h}
record_copy: null
locks:                       # a lock names any of a band, a strength, action types and a scope, and applies to a request that meets all of them
  - id: high-band            # this team keeps every high-band action for a person
    band: high
    highest: A1
  - id: finance-isolation
    scope: resource.tags.contains("finance")
    action_types: [isolate_host]
    highest: A1
protected:
  - resource.criticality == 3
  - resource.tags.contains("domain-controller")
replaces: sha256:4be1...90c2   # the shipped defaults this version takes the place of
signatures:
  - {signer: person:security-lead, signature: "-----BEGIN SSH SIGNATURE----- ..."}
  - {signer: person:it-operations-lead, signature: "-----BEGIN SSH SIGNATURE----- ..."}
```

### A.4 Gate decision

```yaml
kind: decision
spec: adf/0.1
id: d-48211                  # given by the gate to this decision and to no other
request_hash: sha256:91c4...07bd
action_type: isolate_host
target: host:ws-0412
arguments: {}
findings: [f-2291, f-2293]
requested_by: agent:responder-1
decided: 2026-12-08T14:40:00Z
shadow: false                # true when the gate records the decision and nothing may be carried out
computed:                    # null for refuse, and when the pause switch stopped the gate
  target: host:ws-0412       # the asset the target resolves to; null when the map cannot resolve it, and for an address in no asset
  strength: corroborated
  reach: {count: 1, highest_criticality: 1}   # {count: unknown, highest_criticality: 3} when reach is unknown
  reversibility: {restore: exact, persistence: until_undone, undo_effort: automatic, undo_window: none, residue: []}
                             # restore as computed, the rest as the action type declares it, none for an undo window with no limit; the loss while in force stays on the action type
  disruption: one            # the graded value, section 7.4
  destroys_value: false
  band: moderate
raised_by:                   # the default cell and every grant that applies, each with the level it gives; empty when the gate stopped before step 5
  - {grant: isolate-workstations, level: A2}
  - {default: moderate.corroborated, level: A2}
lowered_by: []               # every lowering rule that applies, with the highest level it leaves:
                             #   {lock: high-band, highest: A1}
                             #   {action_type_lock: isolate_host, highest: A2}
                             #   {restriction: r-0031, highest: A1}
                             #   {protected: 'resource.criticality == 3', highest: A1}
                             #   {rate_limit: isolate_host, highest: A1}
                             #   {pause_switch: true, highest: A0}
                             #   {nothing_to_end: revoke_credential, forbids: A2}
errors: []                   # a rule whose condition could not be evaluated, or an input that could not be read:
                             #   {grant: isolate-managed, error: missing_fact}     missing_fact | stale_fact | evaluation
                             #   {lock: finance-isolation, error: stale_fact}
                             #   {protected: 'resource.handles_card_data', error: missing_fact}
                             #   {input: pause_switch, error: unreadable}          pause_switch | rate_limit_count
outcome: allow               # allow | require_approval | advise | refuse
autonomy: A2                 # null for refuse
refusal: null                # for refuse: invalid_request | unknown_action_type | facts | precondition | policy_unreadable | ledger | error
lease: 1h                    # the action type's lease, counted from execution, for allow and require_approval; null for advise and refuse, and when the type declares no lease
approval: null               # for require_approval: {approvers, needed, deadline, expires}, the terms the defaults give for the band, with expires the time decided plus the deadline
approvals: []                # for an allow that rests on approvals: the hash of each approval that counted; empty on every other decision
valid_until: 2026-12-08T14:45:00Z   # for allow: the actuator refuses the decision from this time
policy_digest: sha256:0d77...a1c3     # the signed documents and restrictions in force, Appendix B.4
compiled_digest: sha256:b3e0...5f12   # the compiled policy set, where the gate compiles one
reasons: [a grant covers this action type on this target, the count for the rate limit was 1 of 20 before this decision]
```

A gap in the estate map shows in `computed`, and a check that gave no answer shows in the strength. Neither is an entry in `errors`.

A decision carries every field above, null or empty where it does not apply. The identifier is inside the canonical form, so two decisions alike in every other field have different hashes. An approval, an execution and the count for a rate limit each refer to one decision.

The decision repeats the request. Its `action_type`, `target`, `arguments`, `findings` and `requested_by` are the request's own values, null where a malformed request carried none, and `request_hash` binds the first four (Appendix B.4). This is how the ledger holds a request, and no record holds the request document beside it. The request's `requested` is the time its requester states. The gate checks that it is a time and reads nothing else from it, and no decision or record repeats it: the times in the ledger are the gate's own.

### A.5 Estate map: asset

```yaml
kind: asset
spec: adf/0.1
id: host:ws-0412
type: workstation            # workstation | server | service | identity | agent | store | network | data | source | outside_address
owner: person:owner
address: 10.20.4.12          # optional: what the gate matches an address in a request against
criticality: 1               # 0 to 3, Appendix B.2; null when unknown, which is treated as 3
depends_on: [service:idp, network:office-lan]
dependents: []
reachable_by: [identity:a.rivera, identity:svc-backup]
tags: [finance, laptop]
shared_writable: false       # true for a store more than one automated workload can write
source: source:inventory     # where the fields above come from
confirmed: 2026-12-12T13:00:00Z   # when they were last confirmed
fresh_for: 7d                # past this, each field above counts as a fact the map does not hold
facts:                       # a condition reads a fact by name: resource.isolation_supported; each entry keeps its own limit
  - {name: isolation_supported, value: true, source: source:edr, confirmed: 2026-12-12T13:05:00Z, fresh_for: 24h}
```

An outside address the organization depends on is an asset of its own (section 5.1):

```yaml
kind: asset
spec: adf/0.1
id: gateway:partner-billing
type: outside_address        # someone else operates it, and the organization depends on it
owner: person:owner
address: 198.51.100.7
criticality: 2
depends_on: []
dependents: [service:billing]
reachable_by: []
tags: [partner]
shared_writable: false
source: source:inventory
confirmed: 2026-12-12T13:00:00Z
fresh_for: 7d
facts: []
```

A source of telemetry is an asset of type `source`, and its `depends_on` lists what feeds it.

One asset depends on another when either record says so: the first lists the second in `depends_on`, or the second lists the first in `dependents`. The `source` field says where a record came from. It is no dependency, and it plays no part in reach or in strength.

A fact's name is none of the field names above, and no two facts on one asset share a name. A record that breaks either rule does not conform, and a request whose facts come from it is refused (Appendix B.3, step 3).

### A.6 Security property

```yaml
kind: property
spec: adf/0.1
id: no-shared-agent-credentials
statement: No two agent workloads share a credential that can write to a shared store.
scope: resource.type == "store" && resource.shared_writable
check: resource.agent_writers_sharing_a_credential == 0   # a fact the estate map derives
owner: person:owner
verify_every: 1h
severity: high
finding_class: property.violated
replaces: null
signatures:
  - {signer: person:owner, signature: "-----BEGIN SSH SIGNATURE----- ..."}
```

### A.7 Finding class and finding

```yaml
kind: finding_class
spec: adf/0.1
id: auth.bruteforce
subject: [ip_address]        # the type prefixes a finding of this class may carry on its subject; property for a finding about a property itself
producers:                   # only these may raise it
  - {id: rule:failed-logins-threshold, deterministic: true}   # true for a rule or a check with no model in the chain
replaces: null
signatures:
  - {signer: person:owner, signature: "-----BEGIN SSH SIGNATURE----- ..."}
```

```yaml
kind: finding
spec: adf/0.1
id: f-2291
class: auth.bruteforce
subject: ip_address:203.0.113.40
assets: [service:ssh-gateway]
property: null               # the property affected; null for a finding that rests on an event
produced_by: rule:failed-logins-threshold   # a producer the class lists
sources: [source:ssh-auth-log]
observed: 2026-12-12T14:31:07Z
evidence_ref: sha256:7c1e...42aa   # free text stays behind a reference to stored content
```

A finding class that a property names (A.6) lists `property` among its subjects, for the finding raised when the property's assets could not be listed (section 5.3). That finding's subject is `property:` and the property's identifier, its `assets` is empty and its `property` field names the same property.

### A.8 Action request and approval

```yaml
kind: action_request
spec: adf/0.1
action_type: block_ip
target: ip_address:203.0.113.40
arguments: {where: service:ssh-gateway}
findings: [f-2291]
requested_by: agent:responder-1
requested: 2026-12-12T14:31:09Z   # the time the requester states; the gate checks that it is a time, and no record repeats it (A.4)
```

```yaml
kind: approval
spec: adf/0.1
decision: sha256:8e2b...44d0     # the decision that asked for approval
request_hash: sha256:91c4...07bd
approver: person:owner
answer: approve              # approve | reject
decided: 2026-12-12T14:36:40Z
signature: "-----BEGIN SSH SIGNATURE----- ..."
```

### A.9 Evidence record

```yaml
kind: evidence
spec: adf/0.1
sequence: 48212
previous: sha256:5a90...c3e1   # hash of the record before this one; null in the first record
event: carried_out           # see the table below
decision: sha256:8e2b...44d0  # hash of the A.4 decision the record belongs to; null where the table says so
state_before: {blocked: false}
result: applied              # applied | failed
verified: true               # true | false | unverifiable, as the paragraph below the table defines it
undo: {action_type: unblock_ip, window_until: null}
lease_until: 2026-12-12T14:41:10Z   # null when the action type declares no lease
agent: {id: agent:responder-1, model: the model in force, harness: the harness and its version, settings_digest: sha256:77aa...10fe}
cost: {tokens: 1840, seconds: 3}
recorded: 2026-12-12T14:31:10Z
signature: "-----BEGIN SSH SIGNATURE----- ..."   # by the ledger key, Appendix B.4
```

Every record carries `kind`, `spec`, `sequence`, `previous`, `event`, `decision`, `recorded` and `signature`, and the fields its event adds. It carries no other field. A document a record holds is held whole in `document`, with its own signatures:

```yaml
kind: evidence
spec: adf/0.1
sequence: 48209
previous: sha256:c07d...19ab
event: approved
decision: sha256:8e2b...44d0  # the decision that asked
document:                    # the approval of A.8, whole
  kind: approval
  spec: adf/0.1
  decision: sha256:8e2b...44d0
  request_hash: sha256:91c4...07bd
  approver: person:owner
  answer: approve
  decided: 2026-12-12T14:36:40Z
  signature: "-----BEGIN SSH SIGNATURE----- ..."
recorded: 2026-12-12T14:36:41Z
signature: "-----BEGIN SSH SIGNATURE----- ..."
```

| Event | `decision` names | The record adds |
|---|---|---|
| `decided` | The decision in `document` | `document`: the decision of A.4. `agent` and `cost`: who reached it and at what cost |
| `approved`, `rejected` | The decision that asked | `document`: the approval of A.8 |
| `expired` | The decision that asked | Nothing. The request reached its deadline unanswered |
| `carried_out` | The decision that allowed the action | `state_before`, `result`, `verified`, `undo`, `lease_until`, `agent` and `cost`, as in the first example |
| `confirmed`, `extended` | The decision that allowed the action | `by`: the person. `lease_until`: the new end of the lease, null once confirmed |
| `ended` | The decision that allowed the action | The end at the lease's expiry. `result`: `applied`, `failed`, or `left` when the target had been changed in the meantime and no undo ran. `verified`, as the paragraph below this table defines it |
| `undone` | The decision that allowed the action | An end at any other time. `by`: the person who ended the action, or null. `undo_decision`: the hash of the decision that allowed the undo, or null when a person ended it. `result` and `verified` |
| `restricted` | Nothing, and is null | `document`: the restriction of A.11 |
| `lifted` | Nothing, and is null | `document`: the lift of A.11 |
| `activated` | Nothing, and is null | `document`: the signed document that took effect, a grant or a version of any other kind. `statement`: what the signer said can be lost and why the loss is accepted, for a grant that reaches the high band (section 8.3), or null |

`verified` is `true` when the verification condition holds after the event and `false` when it does not. It is `unverifiable` when the action type states a reason in place of a condition, or when the condition could not be evaluated (Appendix B.1). For an action carried out, the condition is its action type's. For an end, it is the condition of the action type that undoes the action. In an `ended` record with `left`, no undo ran and `verified` is `true`: the ADF read the target and found a state other than the one it had left (section 8.4), and that read is the confirmation. The field then says nothing about whether the action's effect remains. When the target's state could not be read at expiry, the result is `failed` and `verified` is `unverifiable`.

### A.10 List of signers

```yaml
kind: signers
spec: adf/0.1
people:
  - id: person:owner
    key: ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAI...   # the public key; the private key never enters the ADF
    signs: [rules, approvals]    # rules | approvals
replaces: null
signatures:
  - {signer: person:owner, signature: "-----BEGIN SSH SIGNATURE----- ..."}
```

### A.11 Restriction and lift

A restriction tightens and carries no signature (section 8.6):

```yaml
kind: restriction
spec: adf/0.1
id: r-0031
restricts: {grant: isolate-workstations, effect: pause}
                             # one of:
                             #   {pause_switch: true}
                             #   {grant: an identifier, effect: pause | revoke}
                             #   {lock: a lock as in A.3}
                             #   {protected: a condition}
                             #   {rate_limit: {action_type: block_ip, limit: 5}}, below the declared limit
set_by: component:verifier   # a person in the list of signers, or an ADF component
set: 2026-12-12T15:02:11Z
```

A lift is signed and ends one restriction:

```yaml
kind: lift
spec: adf/0.1
lifts: sha256:1f0c...77ae    # the hash of the restriction; a revocation cannot be lifted
signed: 2026-12-12T16:20:00Z
signatures:
  - {signer: person:owner, signature: "-----BEGIN SSH SIGNATURE----- ..."}
```

## Appendix B. Definitions an implementation needs

### B.1 Conditions

Scopes, protected-target rules, preconditions, verifications and property checks are conditions, written in a restricted subset of the condition syntax of the Cedar policy language. A condition is a boolean expression with no loops, no user-defined functions and no side effects, so it always finishes and cannot change the estate. The YAML document that carries a condition is the canonical, signed form. An implementation passes the condition to its engine unchanged, or evaluates the same subset by other means.

A condition reads one name, `resource`: the asset under evaluation, which is the target of a request or the asset a property check examines. Its attributes are the fields of A.5 and the facts the estate map holds for it. A fact never carries the name of a field, so each name reads one thing. A target that is an address belonging to no asset has the type `ip_address`, that address, criticality 0, no tags and no facts. For a target the map cannot resolve, every fact is one the map does not hold.

The subset has comparison, `&&`, `||`, `!`, `has`, `like`, the set tests `contains`, `containsAll` and `containsAny`, and `ip()` with `isInRange()` for address blocks. It leaves out `principal`, `action` and `context`. A document names action types in a list, and the band, the strength and the autonomy level under evaluation belong to the gate.

A condition cannot iterate and cannot call a function an organization wrote. Anything that would need either is a fact the estate map supplies as an attribute of the asset: how many assets depend on it, which workloads can write to it, how many of those share a credential. A property check is a condition on one asset, and the verifier evaluates it once for each asset the scope selects.

`resource has name` tests whether the map holds that fact within its freshness limit, and is false otherwise. It reads no value, so it never fails, and a condition can use it to guard a fact that some assets lack.

A condition that fails to evaluate, or that reads a fact the map does not hold or holds past its freshness limit, is treated as matching for a protection or a lock, as not matching for a grant, as false for a precondition, and as unverified for a property check or a verification.

### B.2 Scales

| Criticality | Meaning |
|---|---|
| 0 | Not relevant to the business |
| 1 | Relevant, and nothing critical depends on it |
| 2 | Supports a critical service |
| 3 | A critical service. Unknown criticality is treated as 3 |

Strength is ordered single, corroborated, mechanical. Bands are ordered low, moderate, high. Levels are ordered A0 to A3. Restore is ordered none, partial, exact.

### B.3 Order of evaluation

The gate reads the policy before it reads a request: the catalog, the defaults with their locks and the list of signers. When one of them cannot be read, the gate refuses every request with `policy_unreadable`. That refusal comes before step 1 and whether the pause switch is on or off, so such a request is neither validated nor advised on.

For one request the gate then works in this order:

1. Request invalid, action type absent from the catalog, a target whose type prefix is not the action type's target, an argument the action type does not declare, a declared argument that is missing, or an argument whose value is not of its declared type: refuse. This step reads the request and the catalog and nothing else.
2. Pause switch on, or unreadable: the gate stops here. The level is A0 and the outcome is advise. The decision carries no computed values and no raising rule, and it names the pause switch as what lowered the level.
3. Facts. Resolve the target and build the facts for the target, the requester and the request: the strength, the reach, the reversibility profile and the band the gate computed, and the count it keeps for the action type's rate limit. Check them against the schema: each value has the type Appendix A gives and lies within its scale (B.2, B.5). Facts that do not conform: refuse. An asset an argument names that the map does not hold or cannot give: refuse. Any other value the gate cannot read is no failure of the schema, and Appendix B.6 says how each is treated.
4. Preconditions. One that is false or cannot be read: refuse.
5. What raises. Each of these gives a level and every level below it:
   - the default cell for the computed band and strength;
   - every active grant that lists the action type, whose scope the target meets, whose strength requirement the request meets and whose highest band is at or above the computed band. A grant that names no strength requires corroborated or mechanical strength above the low band. A grant that names no highest band reaches the moderate band. No grant applies when reach is unknown.
6. What lowers. Each of these forbids every level above the one it names:
   - a lock on the cell, the band, the action type or a scope, the action type's own lock, and a lock a restriction added: above the locked level;
   - a protected rule the target matches: above A1;
   - the action type's rate limit, once the count has reached it: above A1.

   One more forbids a single level, A2, for every request of an action type that changes state and has nothing to end at expiry, because the type declares no lease or a restore of none.
7. The level is the highest of A3, A2 and A1 that at least one raising rule gives and no lowering rule forbids. With none, the level is A0.
8. Level A0: advise. Level A1: require as many approvals as the defaults ask for the band, from the approvers they name, by their deadline. Otherwise allow, and the action carries its type's lease.

Grants only raise, and whatever lowers overrides every grant. The order in which grants are read therefore does not matter, and no grant is more specific than another. The decision names the default cell, every grant that applies and every lowering rule that applies, whether or not it settled the level. It names the default cell even when the cell gives A0.

When approvals from as many approvers as the asking decision needs have come in before its deadline, the gate works through the same order once more, with the policy and the facts as they are then. An approval counts on this pass when it approves, names the decision that asked and carries that decision's request hash, was given before that decision's deadline, verifies (B.4), and comes from an approver the defaults now name for the band now computed. With a level of A1 or above and approvals counting from as many approvers as those terms need, the gate allows the action at A1, and the decision names the approvals that counted. In every other case step 8 decides the pass as it decides any request: at A1 the gate asks again under the terms now in force, as a new decision with its own deadline, and no approval of the earlier decision counts toward it.

The terms of an action come from one place each, whichever rule gave the level: the lease, the rate limit and the fallback from the action type, and the approvers and the deadline from the defaults for the computed band.

A refusal carries no computed values and no raising or lowering rule, at whichever step it comes, and it names its cause in `refusal`: `unknown_action_type` at step 1 for a well-formed request whose action type the catalog does not hold, `invalid_request` for every other cause at step 1, `facts` at step 3, `precondition` at step 4, `policy_unreadable` before step 1, when the catalog, the defaults, the locks or the list of signers cannot be read, `ledger` when the ledger cannot be written, and `error` for an error the gate cannot tie to one rule.

### B.4 Hashes and signatures

A document's canonical form is the document as JSON, serialized under RFC 8785, without the fields `state`, `signatures` and `signature` at its root. The same names deeper in a document stay: an approval held in an evidence record keeps its signature there, and a map inside a document may carry a key named `state`. A map, a list, a string, an integer, a boolean and null in YAML become the same in JSON. A document's hash is SHA-256 over the canonical form, written as `sha256:` and 64 lowercase hexadecimal digits. A request hash is the hash of a JSON object with exactly four fields from the request: `action_type`, `target`, `arguments` and `findings`, each as the request carries it.

Action types, finding classes, grants, properties, the defaults with their locks, the list of signers and lifts are signed. A signature is an OpenSSH signature with the namespace `adf`, made over the bytes of the canonical form and kept in its armored text form. Each entry in `signatures` names the signer and holds one signature. The gate verifies it against the key the list of signers gives for that person.

A document takes effect when it carries as many valid signatures as the defaults in force ask for, which is one as shipped. The signatures come from different people whose keys may sign rules. For a grant, each of them is also a person the grant names in `signers`. A new version of the defaults or of the list of signers is checked the same way, against the list and the number in force before it. The first list of signers is the one the installer writes. It holds the key of the person installing and carries that person's signature, which the gate verifies against the key in the list itself. Until a defaults document is in force, the number of signatures a document needs is one. The signers keep their private keys, and the ADF holds none of them. The gate ignores a document whose signatures do not verify, and the version in force before it stays in force.

An approval is signed the same way, in its `signature` field, by an approver the defaults name whose key may sign approvals.

An evidence record is signed with the ledger key, which the ADF holds and uses for nothing else. The signature is made over the record's canonical form, and `previous` is the hash of the record before it. A document the record holds sits below the root, so its signatures are part of what is signed and hashed.

The policy digest in a decision is the hash of a JSON list: the hashes of the signed documents in force and of the restrictions in force at the time decided, sorted as strings. What is in force is fixed for each kind:

| Document | In the digest |
|---|---|
| Action type, finding class, property, defaults, list of signers | The version in force. A version that was replaced is out, and so is one that has not taken effect |
| Grant | While it is active or paused. A proposed, an expired or a revoked grant is out, an expired one from the instant its `expires` names |
| Restriction | From the moment it is set until a lift ends it. A restriction on a grant is out once that grant is: at once for a revocation, and at the grant's expiry for a pause |
| Lift | Never. It ends a restriction and stays in the ledger |

A shadow decision's digest is computed the same way over what the shadow evaluation used: each proposed document it evaluated, and beside them the documents and restrictions in force. The decision's `shadow: true` marks it as a digest that includes proposals.

A compiled policy set carries no signature. The gate derives it from the signed documents whenever they change and records its digest in every decision.

### B.5 Time and names

Times are RFC 3339 in UTC, to the second, such as `2026-12-12T14:31:07Z`. A time marks an instant. A grant is in force before its `expires` and expired from it, a request has expired from its deadline, and a decision is refused from its `valid_until`. Durations are a whole number and a unit: `s`, `m`, `h` or `d`.

Identifiers are lowercase letters, digits, `.`, `-` and `_`. One that names a thing in the estate, a person, a producer or a property as the subject of a finding carries a type prefix and a colon: `host:ws-0412`, `person:owner`, `rule:failed-logins-threshold`, `property:no-shared-agent-credentials`. The prefix is part of the name. The gate reads one thing from it, the match that step 1 of B.3 makes between a target's prefix and its action type's target, and an asset's type is the `type` field of its record. An address is written with the prefix `ip_address:` and the address in its usual text form, IPv4 in dotted form or IPv6 as RFC 5952 writes it, so the part after the prefix may itself hold colons. A hash is written `sha256:` and its digits.

### B.6 When an input cannot be read

| Input | Outcome |
|---|---|
| Pause switch | Treated as on. The decision records the error |
| Catalog, defaults, locks or the list of signers | Refuse every request, before step 1 of Appendix B.3 and with the pause switch on or off |
| A grant | That grant is ignored |
| A new version of a document that does not verify or fails the lock checks | It does not take effect, and the version in force stays |
| A document that uses a field the implementation does not support | Treated as unreadable, by its kind |
| Estate map, for the target or one of its dependents | Reach unknown and criticality 3. No grant applies |
| Estate map, for an asset an argument names | Refuse the request, at step 3 of Appendix B.3 |
| A fact older than its freshness limit | Treated as unknown |
| Rate-limit count | Treated as reached. The decision records the error |
| The answer to a check the gate asked to have run again | The finding gives no mechanical strength |
| A finding the request cites | It does not count toward strength |
| A source the map does not hold, or holds past its freshness limit | It shares an upstream with every other source |
| Evidence ledger not writable | Refuse every request that would change state |
| A fact a condition reads, missing or stale | A lock or a protection whose condition reads it applies. A grant that reads it does not match. A precondition that reads it refuses the request. A property check or a verification that reads it reports unverified. The decision records the error for a lock, a protection or a grant |
| Facts or a request that do not conform to the schema | Refuse the request |
| An asset record with a fact named like a field, or with two facts of one name | The record does not conform. Refuse a request whose facts come from it |
| An error while evaluating a rule | A lock or a protection counts as applying. A grant counts as absent. The decision records the error |
| An error the gate cannot tie to one rule | Refuse the request |
| The policy, so that no digest can be computed | The decision's digest is null, and its `refusal` is `policy_unreadable` |

## Appendix C. Conformance

An implementation of the gate conforms when it returns the expected decision for every core test vector published with this specification. A vector is a catalog with its finding classes, defaults, grants, an estate snapshot, the findings the request cites, the state the gate keeps, one request and the decision expected. The state is the pause switch, the rate-limit counts, the answers to the checks the gate had run again, the time and, for a request the gate works through once more, the approvals in hand. Each grant in a vector carries the state the gate last recorded for it. An implementation may evaluate the documents with any engine that passes the vectors.

The core vectors use only this document, and a gate MUST pass them with every Later item absent. Each item an implementation supports adds vectors of its own, and supporting an item MUST NOT change the decision of any core vector.

The vectors come from the examples in this document and the worked cases in the authority model, and the [conformance folder](conformance/) holds them, with a README that defines a vector's format key by key. The shipped policies of the five projects in the existing-systems document, translated into these formats, are to follow.

### Lock checks

A grant becomes active, and any other signed document takes effect, only after the gate has checked the policy that would result:

1. every lock, protected rule and rate limit in the signed documents and the restrictions in force is present in the policy the gate will evaluate;
2. that policy validates against the schema;
3. for each lock and each protected rule, requests built to fall under it get no level above the one it allows. A lock or a protected rule for which the gate can build no such request fails the check.

When a check fails, the policy in force stays as it was and the document that failed does not take effect. A grant that failed stays proposed.
