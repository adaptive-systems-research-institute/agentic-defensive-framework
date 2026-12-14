# Agentic Defensive Framework (ADF)

An agentic defensive framework is a system of coordinated agents that keeps declared security properties true across an organization's systems, under authority its owner granted in advance. This repository holds the reference specification for that category and the documents behind it. The Adaptive Systems Research Institute publishes it.

## What an ADF is

An ADF holds a current map of an estate, accepts the security properties its owner declares, and runs agents that turn each violated property into bounded tasks with a checkable finish. It carries out defensive actions under authority granted in advance and records the evidence for every decision.

The specification centers on one question: what may a defensive agent do without asking a person?

- Every action the system can take is a declared type, with its undo, its lease and its rate limit.
- A deterministic gate with no model in it grades each request by regret: what the organization loses if the action is wrong, or right and still costly.
- Defaults by regret band say what runs alone, what runs for a limited time and what waits for a person. A signed grant raises a level for named action types in a scope. A lock, a protected target or a reached rate limit lowers it.
- The rules change only under a signature from a key the system does not hold, and every decision goes to an append-only record.

One person can own an ADF. Every requirement in the core can be met by one person running a single small estate, and how many people sign a change or approve a request is a setting.

## Status

Version 0.1.0-draft.3. This is a design draft, and no implementation exists yet. The formats and rules will change as the first implementation is built, and version 0.2 will record what building it changed. 47 conformance vectors and eleven known-answer hashes are published, and no gate has run them yet. No schema is published.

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

[VERSION](VERSION) holds the version, and [CHANGELOG.md](CHANGELOG.md) records what each version changed.

## Implementations

[Homefield](https://github.com/adaptive-systems-research-institute/homefield) is an implementation in development, by the institute.

## Contact

To reach the institute, use the [contact form](https://adaptivesystems.institute/contact/) on its site.

## License

Apache-2.0. See [LICENSE](LICENSE).
