# Pilot lessons — early adoption

These observations informed 0.1.0. They are not a complete audit, proof of general reliability or permission to expose private project details.

- A long AI conversation can terminate unexpectedly. Event-driven persistence makes recovery possible without relying on a final handoff.
- The first engineering pilot demonstrated repeated Git-backed checkpoint writes and recovery after session termination. Some recent unpersisted details were recovered using provider history; durable-only recovery remains a separate test.
- Checkpoint size repeatedly increased during complex work, including after an initial consolidation. Compactness must be evaluated at each material event and especially at milestone closure. Durable knowledge accumulates; working state does not become an execution log. Preserve exact evidence links and unresolved archival obligations.
- Live reconciliation revealed newer operational state than the last checkpoint. A checkpoint is not a command, and code head is not deployment state.
- Explicit refs prevent a documentation branch from being mistaken for current implementation.
- A second research/engineering project adapted the same three-document structure, distinguishing project collaboration knowledge from scientific state. Initialization and read-back were verified; later-session and cross-provider tests remain pending.
- Silent bootstrap improves the experience without removing technical checks. Self-contained handoffs reduce repetitive human relay.
- Documentation authority is project-local, narrow and revocable. Recorded past authorization must not create new permission.
- Read-back and archived test reports do not prove actual execution or independent acceptance. Preserve verification provenance and limitations.
- No new runtime or memory infrastructure was required for either initial implementation. Future complexity requires evidence of need.

Public case studies must be sanitized and separately approved. No private operational records or credentials belong in this upstream repository.
