<div align="center">

# Masscode

**From clear intent to proven code, with any model.**

The open source AI development lifecycle, governed by a rule enforced decision graph.

[Website](https://masscoreai.github.io/Masscode/) · [Graph language](https://masscoreai.github.io/Masscode/graph-language.html) · [Ontology course](https://masscoreai.github.io/Masscode/ontology-course.html)

> **Coming after the holidays:** the code, released here under GPL-3.0, and a managed version for teams.

</div>

<p align="center">
  <img src="site/shots/hero-dark.webp" alt="The Masscode cockpit: every project with its progress, reviews waiting, parked tasks and spend against budget." width="900">
</p>

## What Masscode is

Most of what software costs is decided before the first line of code. Masscode puts its effort there, then proves the code kept those promises.

It turns what you want to build into clear requirements and decisions, then has coding agents deliver the work under rules a program can check. Every objective, requirement, decision, task and test is a typed fact in one project graph. Rules check that graph when work is defined and again when code lands, so what was agreed stays agreed. No model gets to decide whether a rule holds.

## Why teams pick it

**Decisions you can defend.** Masscode starts with why the project exists, then the features that serve it, then requirements with measures and non goals. Decisions come one at a time, each briefed by an advisor that researches current sources and draws the diagram you need. After you answer, a second pass sets the answer against your earlier ones, and a contradiction becomes a follow up question. A decision reopens by itself when a measurement crosses one of its assumptions.

**A project graph that enforces its own rules.** Every accepted decision emits a constraint that a program checks. A rule that rests on an unapproved term answers *unknown*, and unknown never counts as a pass. Every gate is a signed commit in your repository, with readable decision records and an evidence bundle for each merge. Compliance profiles such as NIST 800-53, ITSG-33, ISO 27001, PIPEDA and Law 25 switch on the rules they imply.

**When something goes wrong, it stops and tells you why.** Each task runs in a sealed sandbox that may only write to its own folders. A separate agent writes the tests, programs run the checks, and a reviewer reads the change before you approve it. Anything unusual parks the task with the reason and your options. It never guesses its way forward.

**Any model, any environment, nothing locked in.** The engine runs on one machine under Docker, in your private cloud or fully offline, so regulated data stays in the jurisdiction you choose. Pick a model for each role: Claude, OpenAI, GitHub Copilot, or a local model through LM Studio, Ollama or vLLM. A role you keep local never falls back to the cloud. It waits instead. Secrets go to a broker, and no agent or model ever sees them.

**Fewer tokens, predictable spend.** Agents get small, fenced tasks with only the context they need: a map of the code instead of the whole repository, and a slice of the graph instead of the whole project. Routine work runs on local models, every call is priced and attributed to a project, a task and a cause, and at a project's cost cap new tasks wait until you raise it.

## How it runs

Six stages, each ending at a gate you approve.

| | Stage | What happens |
|---|---|---|
| 01 | **Onboard** | A few questions set the project type, review level, models and cost limits. |
| 02 | **Define** | Objectives, then features, then requirements with measures. |
| 03 | **Decide** | Architecture, data, security, testing and design. |
| 04 | **Break down** | Tasks grouped into waves by a solver. |
| 05 | **Deliver** | Implementation, tests, checks and review for each task. |
| 06 | **Prove** | Each merge carries its evidence into the graph. |

## Built on open standards

The graph language is a small owned core, with a thin link to standards that other people maintain: RDF and SHACL for statements and checks, PROV-O for provenance, SKOS for vocabularies, Dublin Core, SPDX 3 for packages and licences, OSCAL for control catalogues and DPV for personal data. Read how it works in the [graph language page](https://masscoreai.github.io/Masscode/graph-language.html), or learn it hands on in the [ontology course](https://masscoreai.github.io/Masscode/ontology-course.html).

## Availability

| Edition | What you get | When |
|---|---|---|
| **Community edition** | The complete engine: cockpit, orchestrator, graph, verifier and sandboxes. Free and open source under GPL-3.0. Runs on your own machine with Docker, fully offline if you need it. | The code is published in this repository after the holidays. |
| **Managed edition for teams** | The same engine, rules and gates, hosted and operated for you, with one place for a team's projects, review queues and cost caps. | After the holidays, together with the code. |

The installers for macOS and Windows will be published with the first public release. Until then this repository holds the [website](site/) and this page. Star the repository to follow the release.

## Where the idea comes from

Masscode is inspired by **VOLTS**, a paper that lets a small 4-bit language model produce plans that are valid by construction. VOLTS does not generate a plan and hope. A symbolic validator sits inside the decoding loop and checks every candidate step against the current state before the model may take it, so a step that would break the rules is never emitted. Cheap, fast models become dependable because a deterministic checker stands next to them at every step.

Masscode applies the same principle to building software. A model proposes, and a program that cannot be argued with disposes: every decision is checked as a rule, every task is fenced, and an answer a rule cannot decide is *unknown*, never a pass. That is why Masscode can use small, local models for routine work and keep frontier models for the reviews that need them.

- Paper: *VOLTS: Validated Output through Logit Tree Search for Reliable PDDL Planning with Small Language Models*, 39th Canadian Conference on Artificial Intelligence (Canadian AI 2026), Proceedings of Machine Learning Research, vol. 318.
- [Project page](https://r3ck0.github.io/Volts/) and [repository](https://github.com/R3CK0/Volts), with the full paper PDF.

If you build on this idea, please cite the paper:

```bibtex
@inproceedings{volts2026,
  title     = {VOLTS: Validated Output through Logit Tree Search for Reliable PDDL Planning with Small Language Models},
  booktitle = {Proceedings of the 39th Canadian Conference on Artificial Intelligence},
  series    = {Proceedings of Machine Learning Research},
  volume    = {318},
  year      = {2026}
}
```

## License

Masscode is free software, released under the [GNU General Public License v3.0](LICENSE).
