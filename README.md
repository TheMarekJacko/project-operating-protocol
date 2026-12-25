<div align="center">

# POP — Project Operating Protocol

**v0.1.0 · BETA**

### Intelligence should compound, not reset.

An open operating protocol for persistent project intelligence<br>
and continuity of human–AI collaboration.

[Get started](INSTALL.md) · [Read the protocol](PROTOCOL.md) · [Acceptance tests](ACCEPTANCE.md)

</div>

<!-- POP HERO: upload the approved concept as pop-hero.png at repository root; then replace this comment with the image block in the launch package. -->

---

## Your projects outlive your conversations.

An AI conversation can end unexpectedly. A model can change. A context window can run out.

Your project's knowledge, decisions and progress should survive all of them.

POP defines a simple way to preserve project intelligence in existing authoritative sources, reconcile it with current state, and resume work across sessions. It is an operating protocol, not a new memory service.

> **Session is disposable. Project intelligence is persistent.**

## Get started

### 1. Install POP into your project

Send the following message to an AI session in your project:

```text
Install Project Operating Protocol (POP) into this project.

https://github.com/TheMarekJacko/project-operating-protocol

Follow INSTALL.md, adapt POP to the existing authoritative
sources, and obtain approval for the proposed installation
and documentation-write scope.
```

The AI inspects your existing project, prepares a project-specific protocol and checkpoint, and proposes the exact documentation-write permissions it needs. Review and approve the installation. Add the generated permanent instructions to your AI project's settings if your environment cannot do that through an authorized tool.

Start with [INSTALL.md](INSTALL.md). No new runtime or infrastructure is required. The AI needs access to the relevant project sources and approved persistence tools.

### 2. Continue your work

Open a new project session and write:

```text
Let's continue.
```

With a correctly installed and functioning POP implementation, the AI should restore the relevant project context, reconcile current authoritative state, surface blockers or missing evidence, and naturally resume the next authorized action.

## How POP works

```text
Bootstrap → Execute → Checkpoint → Handoff → Resume
                ↑           │
                └───────────┘
```

- **Bootstrap:** recover only the relevant project intelligence and reconcile live state.
- **Execute:** collaborate naturally within approved scope.
- **Checkpoint:** persist material knowledge and working-state changes as part of completion.
- **Handoff:** preserve outstanding context and obligations when ending a session deliberately.
- **Resume:** bootstrap again without depending on the previous conversation.

Checkpoints happen throughout the work, not only when a session is about to end.

## Three small documents. One shared operating contract.

| Artifact | Responsibility |
| --- | --- |
| [PROJECT_OPERATING_PROTOCOL.md](templates/PROJECT_OPERATING_PROTOCOL.md) | Project-specific operating rules, knowledge index, source ownership and authority. |
| [PROJECT_SYSTEM_PROMPT.md](templates/PROJECT_SYSTEM_PROMPT.md) | Permanent AI instructions and the bootstrap entry point. |
| [CURRENT.md](templates/CURRENT.md) | Compact, replaceable resume checkpoint and next authorized action. |

Existing equivalent documents can be reused. Knowledge belongs in its canonical sources; the checkpoint links to them rather than duplicating their contents.

## Principles

**Session is disposable. Project intelligence is persistent.**

**A new session is a new workspace, not a new beginning.**

**Checkpoint is part of completion, not an optional administrative task.**

**Knowledge accumulates. Working state stays compact.**

**Provider memory is an advantage, not a dependency.**

**Continuity should be experienced, not explained.**

**Complexity is a cost, not a feature.**

**Human authority remains explicit.**

## Built for real work

POP emerged from practical engineering and research projects, not from an abstract memory architecture. Early pilots demonstrated repeated Git-backed checkpointing and recovery after session termination. They also exposed important limitations, including checkpoint growth and the distinction between historical reports and current authoritative state.

POP does not require a vector database, RAG infrastructure, a proprietary runtime or a dedicated memory agent. Git-backed Markdown is the initial reference implementation, not a requirement for every storage adapter.

## Documentation

| Document | Purpose |
| --- | --- |
| [PROTOCOL.md](PROTOCOL.md) | Universal normative operating contract. |
| [INSTALL.md](INSTALL.md) | AI-readable installation and upgrade procedure. |
| [templates/](templates/) | Reusable project integration templates. |
| [ACCEPTANCE.md](ACCEPTANCE.md) | Eight validation scenarios and evidence requirements. |
| [PILOT_LESSONS.md](PILOT_LESSONS.md) | Lessons distilled from early adoption. |
| [CHANGELOG.md](CHANGELOG.md) | Protocol evolution. |

## BETA — evolving through practice

POP is in beta. Successful persistence and session recovery have been observed in pilot use, but full cross-provider and long-term reliability validation remain outstanding. Adoption requires project-specific permissions, correct source ownership and a working persistent store. Follow the acceptance contract; do not treat installation as certification.

Projects own their knowledge and authority. This repository owns the common protocol, not the state of individual projects. Adopt a specific upstream revision and review upgrades explicitly.

Public distribution and licensing are separate decisions. The license must be confirmed before treating this repository as open-source licensed.

---

<div align="center">

**Intelligence should compound, not reset.**

Model independent by design · Provider independent by design · Human governed

</div>
