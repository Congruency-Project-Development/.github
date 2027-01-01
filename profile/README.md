# Congruency Projects

Congruency Projects is the software development arm of Mind Collective SRL. Gary Bridgeman runs it from Brussels.

The projects share one concern: continuity. People and AI systems both lose context. The aim is to build systems that keep a record a person can check, and that make decisions explicit without hiding how a result was produced.

## Applications

| Project | Purpose | Status |
| --- | --- | --- |
| **ExoLog** | A memory log for people who cannot replay their past, including those with aphantasia or SDAM | Working beta, not yet open to the public. AI features will be off when the beta opens. See [exolog.app](https://exolog.app) |
| **Territory** | An oral-first language learning app designed around dyslexia. The learner's own errors shape the next session. The first version teaches French to English speakers | Personal prototype |
| **Personal assistant** | A local-first assistant for one person, with memory the user can inspect | Architecture planning. No implementation yet |
| **Agent Payment Inspector** | An offline checker for x402 payments. It is a free tool that checks whether the documents from one x402 payment agree with each other | First public version released |

## Development method: one human in the loop

These systems are built by one person working with AI agents. The method is **Congruency Governance**. Congruency means that distinct parts can work together without ruling each other out. It is required before work moves forward, but it does not authorise the work.

The method builds on Interpretable Context Methodology (ICM) by Jake Van Clief and David McDermott, which uses folders and plain text files to guide an AI agent through each stage of a task ([paper](https://arxiv.org/abs/2603.16021)). Congruency Governance adds separate planning, building and review assignments, assurance levels and release rules. It is an independent adaptation and is not endorsed by the authors.

Each task has one bounded Work Packet that records its scope, evidence and next action. The human and the agents review different things.

| Who | Question | What they review |
| --- | --- | --- |
| Agent reviewer | Does this exact revision meet its specification? | Tests, criteria, evidence and regressions |
| Human | Should this exist, and should it be released? | Purpose, scope, risk, unresolved findings and release |

Neither replaces the other. Human approval does not turn a failed check into a pass. An agent's acceptance does not authorise a release.

An agent never reviews work it produced. This separates roles. It is not external assurance, because one person administers the whole system. Work that needs external assurance needs an outside assessor.

Separate Builder, Reviewer and Verifier pilots test whether review evidence can be signed and checked. They use synthetic tasks.

## Principles

**People decide.** Merges, releases and material product decisions stay with the owner. Agents propose, build and check within a stated scope.

**State lives in the repository.** Goals, decisions and progress are written down where they can be inspected. Chat history is not the record.

**Abstention over invention.** A system should say when it lacks evidence. It should not fill the gap.

**Private by default.** Personal data stays private unless its owner chooses otherwise. Documentation states what the operator can and cannot see.

**Claims match what is built.** Planned features are labelled as planned. A passing test is evidence for what it tests and nothing more.

## Repository status

Most repositories are private. They contain working software, prototypes and specifications at different stages. Treat everything as work in progress unless its own README says otherwise.

Each repository states its own licence. Where there is no licence file, no permission to reuse the contents has been granted.

## Contact

For ExoLog, write to hello@exolog.app.
