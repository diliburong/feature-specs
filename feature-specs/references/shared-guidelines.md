# Shared Guidelines

## Contents

- Source priority
- Folder layout
- Cross-file conventions
- Correctness guidance
- Iteration rules
- Repo-local observations

## Source Priority

1. Prefer the official workflow docs for workflow semantics and invariants.
2. Use repo-local samples to match formatting, section naming, and detail level.
3. If the two disagree, keep the workflow semantics from the docs and only borrow stylistic patterns from the samples.

This repo intentionally writes generated specs to `.docs/specs`. Samples elsewhere in the repo are reference-only.

## Folder Layout

Feature specs live under a fixed output root:

```text
.docs/specs/<slug>/
├── requirements.md
├── design.md
└── tasks.md
```

Record the workflow in a fixed place instead of using a sidecar config file:

```markdown
# <Document Title>

Workflow: Requirements-First
```

or

```markdown
# <Document Title>

Workflow: Design-First
```

Rules:

- Write new or updated generated specs under `.docs/specs`.
- Keep one feature per slug.
- Keep one workflow per spec folder.
- Put the `Workflow:` line immediately below the main title in each generated markdown file.
- Create a new slug instead of changing an existing spec from one workflow to the other.

## Cross-File Conventions

### `requirements.md`

Expected shape:

- Title and short introduction
- Glossary when domain terms matter
- Numbered requirements
- One user story per requirement
- Acceptance criteria in EARS-style phrasing where possible

Use patterns like:

- `WHEN ... THE SYSTEM SHALL ...`
- `IF ... THEN THE SYSTEM SHALL ...`
- `WHILE ... THE SYSTEM SHALL ...`

Acceptance criteria should be specific enough to test directly.

### `design.md`

Typical sections seen in the official docs and local samples:

- Overview
- Architecture
- Components and interfaces
- Data model
- Sequence diagrams
- Error handling
- Correctness properties
- Testing strategy

Use the sections that materially help the feature. Do not add filler sections just to match a template.

### `tasks.md`

Match the local style:

- Start with an overview
- Use numbered checkboxes
- Break major tasks into small sub-tasks
- Cite requirement coverage inline, e.g. `_Requirements: 1.1, 1.2_`
- Mark truly optional work as optional instead of mixing it into required tasks
- Add checkpoint tasks only when they improve execution flow

The task list should be executable in order and easy to scan.

## Traceability Rules

Preserve a clear chain:

1. User story or design constraint
2. Requirement and acceptance criteria
3. Design decision
4. Task
5. Correctness property, if relevant

Good traceability patterns:

- Requirement IDs like `Requirement 1`, `需求 1`, `1.1`, `2.3`
- `Validates: Requirements 1.1, 1.2`
- Task bullets ending with `_Requirements: 3.1, 3.2_`

Do not let `tasks.md` introduce behavior that is absent from `requirements.md` or `design.md`.

## Correctness Guidance

The correctness model is property-oriented. A strong property is a universal statement, not a single example.

Use a correctness property when the feature has:

- ordering or sorting behavior
- data preservation or round-trip persistence
- idempotence
- filtering or visibility invariants
- non-loss / non-duplication guarantees
- safety fallbacks for invalid input

Useful structure:

```markdown
### Property N: Short label

*For any* valid input satisfying preconditions, the system should ...

**Validates: Requirements ...**
```

Keep properties in `design.md` if the repo follows the same pattern as the local examples. If the task plan calls for property tests, tie each test task back to both the property and the validated requirements.

Do not force correctness properties for trivial copy changes or features with no meaningful invariant.

## Iteration Rules

Review checkpoints apply to both workflows:

- Generate or revise only one of `requirements.md`, `design.md`, or `tasks.md` per turn.
- After writing a file, stop and ask the user to review that file.
- Do not continue to the next file until the user approves the current one or requests edits.

When a spec changes:

- For Requirements-First: update requirements first, wait for review, then regenerate/refine design, wait for review, then update tasks.
- For Design-First: update design first, wait for review, then regenerate requirements, wait for review, then update tasks.

If the user wants both workflows for the same project, split them into separate spec folders. A common pattern is:

1. Design-First to validate feasibility
2. Requirements-First to drive broader feature delivery

## Repo-Local Observations

This repository currently includes two concrete todo drag-and-drop samples outside the output root.

Observed patterns worth reusing:

- Use the samples as references, but place generated output in `.docs/specs`.
- `design.md` includes a `Correctness Properties` section.
- `tasks.md` references requirements inline and uses optional starred sub-tasks.
- Heading language follows the prompt language; structure stays stable even when the language changes.

Observed differences that should not be overfit:

- Exact placement of `DndProvider` differs between the two local samples.
- Heading wording varies between Chinese and English.

Copy the structure and traceability discipline, not every incidental implementation detail.
