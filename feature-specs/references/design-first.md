# Design-First

## Contents

- When to use
- Choose detail level
- Input checklist
- Authoring sequence
- Failure recovery

## When To Use

Choose this workflow when architecture should constrain the feature scope.

Typical triggers:

- existing architecture or design docs
- pseudocode or algorithms
- strict latency / throughput / compliance targets
- fixed tech stack decisions
- feasibility exploration
- porting external design artifacts into the repo format

Do not choose it when the real uncertainty is user behavior and the architecture is still flexible.

## Choose Detail Level

The workflow distinguishes two design inputs:

### High Level Design

Use when you need full architecture coverage:

- system architecture diagram
- component responsibilities and interactions
- technical patterns
- non-functional properties such as performance, scalability, and security

Best fit:

- complex systems
- team collaboration
- importing or formalizing architecture docs

### Low Level Design

Use when you need implementation-oriented detail:

- algorithmic pseudocode
- interface contracts
- key data structures
- essential non-functional properties

Best fit:

- rapid prototyping
- feasibility checks
- solo development with a known stack

## Input Checklist

Before drafting, collect or infer:

- required tech stack or services
- explicit non-functional constraints
- integration points
- architectural preferences or prohibitions
- existing diagrams, notes, or design docs
- user-visible behaviors that must emerge from the design

If diagrams or external designs exist, incorporate them instead of paraphrasing them away.

## Authoring Sequence

### 1. Create `design.md`

Start from `templates/design.md`. The design should make the implementation constraints explicit before requirements are derived.

After generating or revising `design.md`, stop and ask the user to review it before continuing to `requirements.md`.

Put `Workflow: Design-First` immediately below the main title in every generated markdown file for the spec.

Strong sections include:

- overview
- architecture
- component and interface definitions
- data flow and data model
- sequence diagrams for key flows
- error handling
- dependencies
- correctness properties
- testing strategy

Make trade-offs explicit when they shape scope.

### 2. Derive `requirements.md`

After the design is coherent, derive only the behaviors that the validated design can actually support. Start from `templates/requirements.md`.

Do not generate `requirements.md` until the user has reviewed the current `design.md`.

Rules:

- requirements must reflect the architecture, not wishful scope
- still write them as user stories and EARS-style acceptance criteria
- include edge cases and failure behavior
- keep wording user-visible even when the starting point was technical
- keep the `Workflow: Design-First` line unchanged across `requirements.md`, `design.md`, and `tasks.md`

This is where Design-First gains leverage: the resulting requirements should already be feasible.

After generating or revising `requirements.md`, stop and ask the user to review it before continuing to `tasks.md`.

### 3. Create `tasks.md`

Turn the design and derived requirements into executable work, starting from `templates/tasks.md`.

Do not generate `tasks.md` until the user has reviewed the current `requirements.md`.

Good task breakdowns:

- start with enabling infrastructure and shared types
- move to core feature behavior
- add tests and validation where they matter
- finish with checkpoints or final validation

Keep requirement references inline and preserve optionality markers if the repo already uses them.

After generating or revising `tasks.md`, stop and ask the user to review it instead of continuing with unrelated downstream edits by default.

## Failure Recovery

If derived requirements do not match expectations:

1. update the architecture first
2. clarify missing capabilities or constraints
3. ask the user to review the updated `design.md`
4. regenerate `requirements.md` after approval
5. ask the user to review the updated `requirements.md`
6. update `tasks.md` last

If the design is too generic:

- specify the tech stack
- name interfaces and ownership boundaries
- add measurable non-functional constraints
- document integration points and deployment assumptions

If the user later wants a broader product-facing feature spec, create a separate Requirements-First spec rather than rewriting the Design-First spec into a different workflow.
