# Project knowledge

Start with the [shared project instructions](../AGENTS.md) for rules that apply to every change. Keep setup and onboarding instructions in the repository's root README.

## Current documents

- [Database brainstorming](brainstorming/db.md) contains design ideas under consideration. Check for an accepted decision before implementing a proposal.

## Where to write

Use the destinations below as needed. When adding a document, link it under **Current documents** with a short description of when to read it.

### Decisions — `decisions/NNNN-short-title.md`

Write an architecture decision record (ADR) when a choice has lasting consequences and a future contributor might reasonably ask why it was made. For example, record why the team chose stateless commands over command instances with result objects.

- Use the next available four-digit number, starting at `0001`, and a descriptive title.
- Include the date, status, problem, decision, alternatives considered, rationale, and trade-offs.
- Use **Proposed** while the choice is open and **Accepted** once agreed. When a decision changes, write a new ADR, mark the previous one **Superseded**, and link both records to each other. Preserve the original reasoning.

### Architecture — `architecture.md`

Explain how the system currently fits together. Describe component responsibilities, dependency boundaries, and important data flows. Trace a representative operation from entry point to persistence and link to relevant code and ADRs. Update this overview when those boundaries change.

### Conventions — `conventions.md`

Explain how to apply recurring implementation and testing patterns. Include when to use the pattern, where files belong, and a small example or link to a representative implementation and spec. Link to shared rules in `AGENTS.md` to avoid maintaining two copies.

### Domains — `domains/<topic>.md`

Use one file per business area. Define vocabulary, actors, permissions, state transitions, and edge cases that are easy to miss. Link to the specs that demonstrate those rules. Label unresolved questions explicitly.

### Learnings — `learnings.md`

Record non-obvious discoveries likely to save someone a second investigation. Use a searchable symptom as the heading, then explain the cause, fix, and verification steps. Include relevant environment or version constraints. Remove obsolete workarounds.

### Brainstorming — `brainstorming/<topic>.md`

Collect open questions, alternatives, and exploratory designs here. When an idea is adopted, link the note to the accepted ADR or current domain documentation so readers can find the outcome.
