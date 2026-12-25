# Project Operating Protocol (POP)

**Session is disposable. Project intelligence is persistent.**

POP is a model- and provider-independent operating protocol for persistent project intelligence and continuity of human–AI collaboration. It uses existing project repositories, documentation and tools instead of introducing a new runtime or memory service.

**Version:** 0.1.0 — early adoption, 2026-12-25. Private pilot; not a public release or a claim of full cross-provider validation.

## Install into a project

Send the following message to an AI session in the project you want to initialize:

> Install Project Operating Protocol (POP) into this project.
> https://github.com/TheMarekJacko/project-operating-protocol
> Follow INSTALL.md, adapt POP to the existing authoritative sources, and obtain approval for the proposed installation and documentation-write scope.

The installer starts with a read-only audit. It prepares a project-specific protocol, permanent project instructions and a compact checkpoint, then requests approval before creating or changing files. A human installs the resulting permanent instructions in the project's AI environment if that environment cannot be updated through an authorized tool.

After initialization, start a new project session with:

> Let's continue.

The AI retrieves the persistent checkpoint, reconciles authoritative state and resumes the next authorized action. It must surface material exceptions rather than produce a routine onboarding report.

## Package

- [PROTOCOL.md](PROTOCOL.md) — normative operating contract.
- [INSTALL.md](INSTALL.md) — AI-readable installation and upgrade procedure.
- [templates/PROJECT_OPERATING_PROTOCOL.md](templates/PROJECT_OPERATING_PROTOCOL.md) — project adapter.
- [templates/PROJECT_SYSTEM_PROMPT.md](templates/PROJECT_SYSTEM_PROMPT.md) — permanent bootstrap instructions.
- [templates/CURRENT.md](templates/CURRENT.md) — replaceable checkpoint.
- [ACCEPTANCE.md](ACCEPTANCE.md) — validation scenarios and evidence requirements.
- [PILOT_LESSONS.md](PILOT_LESSONS.md) — distilled observations from the first implementations.
- [CHANGELOG.md](CHANGELOG.md) — version history.

Projects own their knowledge and authority. This repository owns the common protocol, not the state of individual projects. Adopt a specific upstream revision; upgrades are explicit, not automatic.

No database, RAG, CLI, new agent or mandatory infrastructure is required. Git-backed Markdown is the initial reference implementation, not a requirement for every possible storage adapter.

**Status:** Software Factory and RSI supplied the initial design evidence. Full acceptance, cross-provider validation, public licensing and public launch remain outstanding. Repository visibility is private.
