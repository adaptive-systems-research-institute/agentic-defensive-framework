# Agentic Defensive Framework (ADF)

An agentic defensive framework is a system of coordinated agents that keeps declared security properties true across an organization's systems, under authority its owner granted in advance. This repository holds the reference specification for that category and the documents behind it. The Adaptive Systems Research Institute publishes it.

## The thesis in short

**A defender cannot win at the attacker's pace. It can win on ground it owns, with the decisions made before the fight.**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/diagrams/thesis-dark.png">
  <img alt="An attack framework brings many agents that act in bursts of seconds. A defender who automates everything breaks its own services. A defender who keeps a person in every decision loses to the head start. A defender who decides in advance acts at once where a wrong action costs little and leaves the rest to a person. That answer rests on six advantages of defending home ground." src="docs/diagrams/thesis-light.png">
</picture>

- **Attackers gained mass and tempo.** Attack frameworks run many agents in parallel, in bursts of seconds, for hours. They rarely bring new ways in.
- **A defender cannot copy them.** A failed exploit costs the attacker nothing, and a wrong containment takes down the defender's own service. In one open benchmark, two frontier models contained the threat in every episode and took a wrong containment action in 82.5% and 97.5% of them. Asking a person about every action gives the attacker the head start instead.
- **The defender owns the ground.** It can know every asset, prepare for years, write what an intruding agent reads, see it act many times, issue every credential the intruder needs, and rebuild systems so that what the intruder learned goes stale.
- **Decide in advance.** The owner signs what agents may do alone, what expires by itself and what waits for a person. A gate with no model in it applies those rules at machine speed.

Whether this holds an estate against an attack framework is still open. The research behind the thesis found no published test of an open ADF against an open attack framework on a live multi-host range. [The thesis](docs/thesis.md) gives the full argument, the sources and [what is established so far](docs/thesis.md#8-what-is-established).

## What an ADF is

An ADF holds a current map of an estate, accepts the security properties its owner declares, and runs agents that turn each violated property into bounded tasks with a checkable finish. It carries out defensive actions under authority granted in advance and records the evidence for every decision.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/diagrams/architecture-dark.png">
  <img alt="The sensing plane reads the estate. A reader agent turns raw content into findings in the knowledge plane. A planner agent takes findings and the estate map and sends an action request to the gate in the authority plane. The gate holds no model, follows rules the owner signed, and writes every decision to the evidence ledger. The actuation plane carries out one allowed action with a credential for that action only." src="docs/diagrams/architecture-light.png">
</picture>

Agents that read untrusted content hold no authority, and agents that plan never see it. [Section 4 of the core](spec/core.md#4-architecture) defines the five planes.

## What an agent may do alone

The specification centers on one question: what may a defensive agent do without asking a person?

- Every action the system can take is a declared type, with its undo, its lease and its rate limit.
- A deterministic gate with no model in it grades each request by regret: what the organization loses if the action is wrong, or right and still costly.
- Defaults by regret band say what runs alone, what runs for a limited time and what waits for a person. A signed grant raises a level for named action types in a scope. A lock, a protected target or a reached rate limit lowers it.
- The rules change only under a signature from a key the system does not hold, and every decision goes to an append-only record.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/diagrams/regret-dark.png">
  <img alt="Reversibility, reach and criticality, value destroyed and the strength of the finding give a regret band. The band and the strength give a default level. Low regret on a mechanical finding is act and hold. Low regret otherwise and moderate regret on a mechanical or corroborated finding is act on a lease. Moderate regret on one source, and high regret on a mechanical or corroborated finding, is prepare for approval. High regret on one source is advise." src="docs/diagrams/regret-light.png">
</picture>

These are the shipped defaults, with examples from the conformance vectors. The [authority model](docs/authority-model.md) explains why regret decides and reversibility is one input.

One person can own an ADF. Every requirement in the core can be met by one person running a single small estate, and how many people sign a change or approve a request is a setting.

## Status

Version 0.2.0. It records what building the first implementation has changed so far. That implementation is in development, and the formats and rules can still change with it. 49 conformance vectors and twelve known-answer hashes are published, and the implementation in development passes them. No schema is published.

## Reading order

| Order | Document | What it holds |
|---|---|---|
| 1 | [docs/thesis.md](docs/thesis.md) | The argument: the defender as the side that cannot win a symmetric fight, the six home-side advantages, the evidence for each and the objections |
| 2 | [docs/threat-model.md](docs/threat-model.md) | What an ADF defends against: who sets agents in motion, how they coordinate, how much a person directs them |
| 3 | [spec/core.md](spec/core.md) | The core of the specification: architecture, security properties, typed actions, regret bands, grants, the gate, evidence records, document formats and conformance |
| 4 | [spec/later.md](spec/later.md) | Twelve additions to the core, each a document kind or an optional field |
| 5 | [docs/authority-model.md](docs/authority-model.md) | Why regret governs what an agent may do alone, with reversibility as one input, and the worked cases |
| 6 | [docs/existing-systems.md](docs/existing-systems.md) | Five open-source defensive agent systems read from source and mapped onto the specification |
| 7 | [docs/references.md](docs/references.md) | Every source the documents rely on, the claims taken from each, and how each was checked |

[spec/conformance](spec/conformance/) holds the conformance vectors and lists the cases that have none yet. [spec/schemas](spec/schemas/) is the place for a schema of each document kind.

The [diagrams](docs/diagrams/) are SVG files. After editing one, run `node scripts/render-diagrams.mjs` to export its PNGs.

[VERSION](VERSION) holds the version, and [CHANGELOG.md](CHANGELOG.md) records what each version changed.

## Implementations

[Homefield](https://github.com/adaptive-systems-research-institute/homefield) is an implementation in development, by the institute.

## Contact

To reach the institute, use the [contact form](https://adaptivesystems.institute/contact/) on its site.

## License

Apache-2.0. See [LICENSE](LICENSE).
