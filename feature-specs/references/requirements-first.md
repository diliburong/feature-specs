# Requirements-First

## Contents

- When to use
- Input checklist
- Authoring sequence
- File shapes
- Failure recovery

## When To Use

Choose this workflow when the user knows the feature behavior before the implementation details.

Typical triggers:

- product requirements
- user stories
- customer requests
- PRFAQ / Confluence / Jira requirement docs
- greenfield features with flexible architecture

Do not choose it when the user already has a strong architecture, pseudocode, or hard technical constraints that should shape the scope.

## Input Checklist

Before drafting, collect or infer:

- target users or actors
- desired outcomes
- explicit success criteria
- edge cases and error states
- non-functional requirements that still matter
- anything intentionally out of scope

If the user already has requirements in another file, distill them rather than rewriting from scratch.

## Authoring Sequence

### 1. Create `requirements.md`

Start from `templates/requirements.md`, then fill it with behavior-specific content. Use numbered requirements, each with a clear user story and acceptance criteria.

After generating or revising `requirements.md`, stop and ask the user to review it before continuing to `design.md`.

The template already provides the baseline structure. Replace placeholders instead of rewriting the document shape.

Guidelines:

- Prefer EARS-style acceptance criteria.
- Make each criterion independently testable.
- Cover error handling and unhappy paths.
- Split large features into multiple requirements instead of one overloaded block.
- Keep the `Workflow: Requirements-First` line immediately below the title in every generated markdown file for the spec.

### 2. Create `design.md`

Only after the requirements are coherent. Start from `templates/design.md`. The design should explain how to satisfy the accepted requirements.

Do not generate `design.md` until the user has reviewed the current `requirements.md`.

Expected content:

- architecture and key components
- component responsibilities and interfaces
- data model implications
- interaction or sequence diagrams where flow matters (use mermaid where helpful)
- error-handling strategy
- correctness properties tied back to requirement IDs
- testing strategy
- dependencies when the feature introduces new libraries or services

The design must answer "how do we implement these requirements?" without redefining the feature scope.

After generating or revising `design.md`, stop and ask the user to review it before continuing to `tasks.md`.

### 3. Create `tasks.md`

Generate executable tasks from the validated requirements and design, starting from `templates/tasks.md`.

Do not generate `tasks.md` until the user has reviewed the current `design.md`.

Task-writing rules:

- order tasks so implementation can proceed directly
- reference requirement IDs inline
- keep tasks concrete enough to be checked off
- mark optional work explicitly
- keep the `Workflow: Requirements-First` line unchanged across `requirements.md`, `design.md`, and `tasks.md`

The template provides the default checklist structure. Match the style of already approved files in the same spec folder when possible:

```markdown
- [ ] 1. Implement ...
  - _Requirements: 1.1, 1.2_

- [ ] 2. Add tests
  - _Requirements: 2.1_
```

## File Shape Hints

Useful file shape hints:

- `requirements.md` is the most detailed artifact
- `design.md` contains `Correctness Properties`
- `tasks.md` often includes checkpoints and optional property-test sub-tasks

Use those patterns if they fit the feature. Do not add property-test tasks if the feature has no meaningful property to validate.

After generating or revising `tasks.md`, stop and ask the user to review it instead of continuing with unrelated downstream edits by default.

## Failure Recovery

If the design misses the intent:

1. tighten the requirement wording
2. add missing acceptance criteria or edge cases
3. ask the user to review the updated `requirements.md`
4. update `design.md` after approval
5. ask the user to review the updated `design.md`
6. regenerate or edit `tasks.md` last

If requirements become vague:

- add concrete user scenarios
- name the user, trigger, expected behavior, and failure behavior
- rewrite vague prose into EARS-style criteria
