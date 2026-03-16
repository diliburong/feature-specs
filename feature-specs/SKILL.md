---
name: feature-specs
description: Use when creating or revising feature specs under `.docs/specs`, choosing between Requirements-First and Design-First workflows, or drafting spec folders with `requirements.md`, `design.md`, `tasks.md`, and correctness properties from a feature idea, existing requirements, or technical design.
---

# Feature Specs

## Overview

Create or refine feature spec folders under `.docs/specs`. Treat the official workflow docs as the source of truth, then use repo-local samples to match the formatting and tone already present in the repository.

This repo intentionally writes generated specs to `.docs/specs`. Sample specs elsewhere in the repo are reference-only.

## Choose The Workflow

- Use Requirements-First when the starting point is desired behavior, user stories, product scope, or imported requirements.
- Use Design-First when the starting point is architecture, pseudocode, hard technical constraints, non-functional requirements, or an existing design artifact.
- Do not switch a spec folder from one workflow to the other in place. If the approach changes, create a new spec folder and carry over the relevant content.
- Do not use this skill for bugfix-only work; bugfix specs follow a separate workflow.

## Load References

Always read `references/shared-guidelines.md` first.

For the current spec, read the matching workflow reference:

- `references/requirements-first.md`
- `references/design-first.md`

If the project needs both workflows, create multiple specs and apply one workflow per spec.

If you need repo-local grounding, inspect the existing todo drag-and-drop sample spec folders: one Requirements-First and one Design-First.

Use those local samples to mirror formatting only. Always write new generated specs to `.docs/specs`. If a sample conflicts with the official docs, prefer the official docs and keep the spec internally consistent.

## Operating Procedure

1. Inspect `.docs/specs` to see whether you are editing an existing spec or creating a new one.
2. Decide the workflow from the user's starting artifact, then load the matching reference.
3. For a new spec, create `.docs/specs/<slug>/` and prepare only the next document required by the chosen workflow. Do not pre-generate the other spec files.
4. Draft documents in workflow order, one file at a time, instead of inventing all three independently.
5. Preserve traceability across files:
   - requirements are numbered and testable
   - design sections and correctness properties cite the requirements they validate
   - tasks cite requirement IDs or property IDs
6. Record the workflow explicitly as `Workflow: Requirements-First` or `Workflow: Design-First` immediately below the main title in each generated markdown file.
7. Reuse the repo's language. If the existing specs are in Chinese, keep the new spec in Chinese unless the user clearly asks for English.
8. After generating or revising any one of `requirements.md`, `design.md`, or `tasks.md`, stop and ask the user to review that file before moving to the next document.
9. Do not generate the next spec document until the user approves the current one or gives revision feedback.
10. When upstream intent changes, update downstream artifacts in order, with a review checkpoint after each affected file, rather than patching only the last file.
11. Before finishing a document handoff, verify the chosen workflow marker, headings, requirement numbering, and task references still agree with the current approved state.

## Output Rules

- Always place generated specs under `.docs/specs`.
- Keep file names and folder shape consistent across spec folders in `.docs/specs`.
- Keep the `Workflow:` line identical across `requirements.md`, `design.md`, and `tasks.md`.
- Prefer short, concrete user stories and explicit acceptance criteria over broad prose.
- Keep requirements behavioral, design technical, and tasks executable.
- Include correctness properties only for meaningful invariants, round-trips, ordering rules, preservation guarantees, or other universal statements worth property-based testing.
- Avoid copying every detail from the local samples if the new feature has a different shape.
- Generate at most one spec document per turn, then pause for user review.
