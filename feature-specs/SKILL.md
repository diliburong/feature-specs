---
name: feature-specs
description: Use when creating feature specs under `.docs/specs` (choosing between Requirements-First and Design-First workflows), or revising existing specs within their established workflow. Generate spec folders with `requirements.md`, `design.md`, `tasks.md`, EARS-style acceptance criteria, and correctness properties from a feature idea, existing requirements, or technical design.
---

# Feature Specs

## Overview

Create or refine feature spec folders under `.docs/specs`. Treat the official workflow docs as the source of truth, and only reuse formatting from files already approved inside the current target spec folder.

## Choose The Workflow

- Use Requirements-First when the starting point is desired behavior, user stories, product scope, or imported requirements.
- Use Design-First when the starting point is architecture, pseudocode, hard technical constraints, non-functional requirements, or an existing design artifact.
- Do not switch a spec folder from one workflow to the other in place. If the approach changes, create a new spec folder and carry over the relevant content.

## Load References

Always read `references/shared-guidelines.md` first.

For the current spec, read the matching workflow reference:

- `references/requirements-first.md`
- `references/design-first.md`

For the next file you are about to generate or revise, load the matching template:

- `templates/requirements.md`
- `templates/design.md`
- `templates/tasks.md`

If the project needs both workflows, create multiple specs and apply one workflow per spec.

## Operating Procedure

1. Inspect `.docs/specs` to see whether you are editing an existing spec or creating a new one.
2. Decide the workflow from the user's starting artifact, then load the matching reference and the template for the next file.
3. For a new spec, create `.docs/specs/<slug>/` and prepare only the next document required by the chosen workflow. Do not pre-generate the other spec files.
4. Start from the matching template, fill it with feature-specific content, and trim sections only when genuinely irrelevant.
5. Preserve traceability: requirements are numbered and testable, design cites requirements it validates, tasks cite requirement or property IDs.
6. Record `Workflow: Requirements-First` or `Workflow: Design-First` immediately below the main title in each generated markdown file.
7. Use the same language as the user's input for all document content. If the user describes the feature in Chinese, generate Chinese documents with Chinese titles and content. If in English, generate English documents. EARS keywords (WHEN/THE SYSTEM SHALL) always remain in English.
8. Generate at most one spec document per turn, then stop and ask the user to review before moving to the next.
9. When upstream intent changes, update downstream artifacts in workflow order with a review checkpoint after each file.
10. Before finishing, verify the workflow marker, headings, requirement numbering, and task references all agree.

## Output Rules

- Keep requirements behavioral, design technical, and tasks executable.
- Include correctness properties only for meaningful invariants worth property-based testing.
- Prefer short, concrete user stories and explicit acceptance criteria over broad prose.
