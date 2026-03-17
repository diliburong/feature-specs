# Shared Guidelines

## Contents

- Source priority
- Folder layout
- Templates
- Cross-file conventions
- Correctness guidance
- Iteration rules
- Current-spec consistency

## Source Priority

1. Prefer the official workflow docs for workflow semantics and invariants.
2. Use `templates/requirements.md`, `templates/design.md`, and `templates/tasks.md` for document shape, baseline headings, and section order.
3. If the current `.docs/specs/<slug>/` folder already contains approved files, keep formatting, section naming, and terminology consistent with those files.
4. If templates or existing local files disagree with the official workflow docs, keep the workflow semantics from the docs and only borrow stylistic patterns from the template or approved local files.

This repo intentionally writes generated specs to `.docs/specs`. Do not inspect unrelated sample spec folders unless the user explicitly asks.

## Folder Layout

Feature specs live under a fixed output root:

```text
.docs/specs/<slug>/
├── requirements.md
├── design.md
└── tasks.md
```

Record the workflow in every generated markdown file:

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

## Templates

Use the built-in templates as the default starting point:

- `templates/requirements.md`
- `templates/design.md`
- `templates/tasks.md`

Rules:

- Start each generated file from the matching template instead of drafting the structure from scratch.
- Replace placeholders with feature-specific content before presenting the file to the user.
- Remove sections only when they are not materially useful for the current feature.
- Keep section ordering stable unless the user explicitly asks for a different structure.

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

Typical sections from the official workflow docs:

- Overview
- Architecture
- Components and interfaces
- Data model
- Sequence diagrams
- Error handling
- Correctness properties
- Testing strategy
- Dependencies

Use mermaid diagrams (`graph`, `sequenceDiagram`, etc.) for architecture and sequence flows when they help communicate structure or interactions. Include a Dependencies section when the feature introduces new libraries or services.

When including Correctness Properties, start the section with Kiro's standard explanatory text (in italics) before listing individual properties. Only include this section when the feature has meaningful invariants worth property-based testing.

Use the sections that materially help the feature. Do not add filler sections just to match a template.

### `tasks.md`

Match the style of already approved files in the same spec folder when possible:

- Start with an overview
- Use numbered checkboxes
- Break major tasks into small sub-tasks using nested checkboxes
- Order tasks by dependency: infrastructure and shared types first, then core behavior, then integration, then tests, then final checkpoints
- When a task depends on an earlier task being completed, note the dependency in description or ordering
- Cite requirement coverage inline, e.g. `_Requirements: 1.1, 1.2_`
- Mark truly optional work with `*` after the checkbox, e.g. `- [ ]* 2.2 Optional sub-task`
- Add checkpoint tasks (e.g. `Checkpoint — Ensure all tests pass`) at natural boundaries to verify progress before moving on
- For property-test sub-tasks, include an annotation comment linking back to the spec slug and property, e.g. `// Feature: <slug>, Property N: <short description>`
- End with a notes section when there are cross-cutting concerns, conventions, or caveats worth calling out

The task list should be executable in dependency order and easy to scan.

#### Task Execution

During implementation, update checkbox markers in `tasks.md` to reflect progress:

- `- [ ]` — pending (default when generated)
- `- [-]` — in-progress
- `- [x]` — completed
- `- [~]` — skipped (for optional tasks that were not needed)

Rules:

- Mark a task `- [-]` when work begins; change it to `- [x]` when the task is done.
- To skip an optional task, change `- [ ]*` to `- [~]*` and add a brief reason.
- If a task is already implemented in the codebase, scan the code to verify, then mark it `- [x]` and append "(already exists)".
- Mark checkpoint tasks `- [x]` after verification passes.
- Only update status markers during execution. Do not add new tasks or change task descriptions without going through the normal spec revision flow.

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

Keep properties in `design.md` when the template structure and the current feature both support meaningful invariants. If the task plan calls for property tests, tie each test task back to both the property and the validated requirements.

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

## Current-Spec Consistency

When `.docs/specs/<slug>/` already contains approved files:

- keep heading language aligned with those files
- preserve their requirement numbering scheme
- keep terminology and section names stable unless the user asks to refactor them

When starting a new spec, match the language of the user's input:
- If the user describes the feature in Chinese, use Chinese for all titles, headings, and content
- If the user describes the feature in English, use English throughout
- EARS keywords (WHEN, IF, WHILE, THE SYSTEM SHALL, THEN) always remain in English

Do not search unrelated sample specs elsewhere in the repository by default.
