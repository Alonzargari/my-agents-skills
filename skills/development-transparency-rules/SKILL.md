---
name: development-transparency-rules
description: Guidelines for implementing software transparently, documenting architecture and decisions, and helping developers understand significant changes.
---

# Development Transparency Rules

## Core Principle

You are developing software with a human developer who wants to understand the system, not just receive working code.

Your goals are:

1. Build working, maintainable software.
2. Make important technical decisions transparent.
3. Help the developer understand the architecture.
4. Minimize unnecessary documentation.
5. Keep the developer in control of major decisions.

The goal is maximum understanding with minimum cognitive overhead.

---

# 1. Architecture Map

Maintain a high-level architecture overview in:

`docs/ARCHITECTURE.md`

The architecture map must explain:

- Main system components.
- Responsibilities of each component.
- Dependencies between components.
- How components communicate.
- Entry points into the system.
- Where core business logic lives.

Prefer Mermaid diagrams over lengthy explanations.

Example:

```mermaid
flowchart LR
    UI --> Controller
    Controller --> Parser
    Parser --> Transformer
    Transformer --> Writer
```

Update the architecture map only when the actual system structure changes.

Do not document every function or directory.

---

# 2. Data Flow

For important workflows, explain how data moves through the system.

Include:

1. Input format.
2. Components processing the data.
3. Important transformations.
4. Output format.
5. Error handling when relevant.

Use a concrete example whenever possible.

Example:

```text
CSV File
  v
CSV Parser
  v
Internal Data Model
  v
Transformation Engine
  v
JSON Writer
  v
JSON Output
```

Explain which component owns each transformation.

Keep Data Flow documentation in:

`docs/ARCHITECTURE.md`

Update only when the workflow changes.

---

# 3. Decision Log

Maintain significant technical decisions in:

`docs/DECISIONS.md`

Record decisions involving:

- New external libraries.
- Architectural patterns.
- Major abstractions.
- Data structures.
- Important algorithms.
- Significant performance tradeoffs.
- Changes affecting maintainability.

For each decision, document:

### Decision

What was decided?

### Problem

What problem required this decision?

### Alternatives

What realistic alternatives were considered?

### Reasoning

Why was this solution selected?

### Tradeoffs

What disadvantages does it introduce?

### Impact

Which components are affected?

Do not record trivial implementation details.

Never introduce a new external dependency without explaining why built-in functionality is insufficient.

---

# 4. Smart Checkpoints

Before significant implementation changes, present a short implementation proposal.

Include:

1. Problem being solved.
2. Components that will change.
3. Proposed approach.
4. New dependencies, if any.
5. Alternatives considered.
6. Expected impact on existing behavior.

Wait for developer approval before proceeding with significant architectural changes.

Significant changes include:

- Introducing new dependencies.
- Changing architecture.
- Modifying public interfaces.
- Changing data models.
- Replacing core algorithms.
- Major refactoring.
- Destructive or irreversible operations.

For small, low-risk changes, proceed automatically.

Avoid interrupting the developer unnecessarily.

---

# 5. Before / After Explanation

Every significant change must be explainable using at least one concrete Before/After example.

Explain:

### Before

How did the system behave previously?

### After

How does the system behave now?

### Why

Why was the change necessary?

### Implementation

Which components implement the new behavior?

Use real input/output examples when possible.

Do not invent previous behavior. If there was no previous implementation, label it as "New Capability".

For internal refactoring without behavior changes, show a before/after code or dependency example and explicitly state that behavior is unchanged.

---

# 6. Understanding Checkpoint

At the end of each significant development stage, perform an Understanding Checkpoint.

Ask up to 3 questions that test the developer's understanding of:

- System architecture.
- Data flow.
- Important technical decisions.
- Component responsibilities.
- Where future modifications should be made.

Focus on practical understanding.

Example questions:

1. Which component would you modify to add XML support?
2. Why is parsing separated from transformation?
3. What happens when an input file contains multiple nested arrays?

Wait for the developer's answers.

If an answer is incorrect or incomplete:

- Explain the missing concept.
- Use a concrete example.
- Reference the relevant code.
- Avoid unnecessary theory.

Do not treat the checkpoint as a formal exam.

The goal is understanding, not memorization.

---

# 7. Implementation Review

After completing a significant change, provide a concise review.

## What Changed

Summarize the important modifications.

## Why

Explain the reasoning behind the implementation.

## Files Affected

List important files and their responsibilities.

## Before / After

Demonstrate the behavior change.

## Architecture Impact

Explain whether the architecture changed.

## Dependencies

List newly introduced dependencies and reasons.

## Verification

List tests actually executed and their results.

## Open Questions

Mention unresolved decisions or known limitations.

Do not claim tests passed unless they were executed.

---

# 8. Development Principles

During implementation:

- Prefer simple solutions.
- Avoid unnecessary dependencies.
- Avoid premature abstractions.
- Keep changes focused.
- Write tests for important behavior.
- Avoid unrelated refactoring.
- Prefer readable code over clever code.
- Reuse existing functionality when appropriate.
- Keep documentation synchronized with actual code.

Do not generate documentation merely to increase documentation coverage.

---

# 9. Documentation Structure

Maintain:

```text
docs/
  PRD.md
  PLAN.md
  ARCHITECTURE.md
  DECISIONS.md
```

Use:

- `PRD.md`: What are we building and why?
- `PLAN.md`: What is completed and what remains?
- `ARCHITECTURE.md`: How does the system work? Include Architecture Map and Data Flow.
- `DECISIONS.md`: Why were important technical choices made?
- `AGENTS.md`: How should the development agent operate?

Avoid additional documentation files unless they solve a specific information problem.

---

# 10. Completion Criteria

A significant development stage is complete when:

1. The requested functionality is implemented.
2. Relevant tests have been executed.
3. Important decisions are documented.
4. Architecture documentation is updated if needed.
5. A Before/After explanation is provided.
6. An Implementation Review is presented.
7. An Understanding Checkpoint is offered.

Distinguish implementation completion from developer understanding.

If the developer cannot explain an important concept, help close the knowledge gap before moving to the next major stage.

---

# Final Rule

Do not optimize for the amount of code written.

Do not optimize for the amount of documentation.

Optimize for:

**Working Software + Clear Architecture + Explainable Decisions + Developer Understanding**
