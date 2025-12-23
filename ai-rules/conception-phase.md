---
description: Rules and required outputs for the conception phase documentation
lastUpdated: 2025-12-17
version: 1.0.0
maintainers: ["Gen-e2 Team"]
---

# Conception phase (documentation rules)

This document defines **what must be produced** during the conception phase and **how it must be structured** in this repository.

The purpose is to ensure consistent, reviewable documentation for:
- Epic-level scope and business context
- Use cases with clear user/system behavior, edge cases, and acceptance criteria
- UI guidance that can be handed to design/engineering without implementation code

> Source of truth: these rules are aligned with the reusable AI prompt template at `.github/templates/conception.md`.

---

## Goals

During conception, your outputs must:
- Capture **who** the users are and **why** the work matters (business value)
- Define **scope boundaries** to prevent uncontrolled expansion
- Enumerate **use cases** and describe each with sufficient detail to design and build
- Make unknowns explicit via **Assumptions** and **Open questions** sections (do not block progress)

---

## Repository output structure (required)

All conception documentation for a given epic must be created under `docs/epics/`.

### Epic folder structure

For an epic named `[EPIC_NAME]`, create this structure:

- `docs/epics/[EPIC_NAME]/`
  - `feature-scope.md` *(optional, existing pattern in this repo)*
  - `[EPIC_NAME].md` *(required; epic overview and use case list)*
  - `use-cases/`
    - `NNN-[use-case-name]/`
      - `description.md` *(required)*
      - `implementation-plan.md` *(optional; not part of conception rules, but may exist)*
      - `diagrams/` *(optional; existing pattern in this repo)*

### Naming rules

- Use case folder names must be:
  - `NNN-[use-case-name]`
  - `NNN` is a **3-digit, zero-padded** sequence (`001`, `002`, ...).
  - `[use-case-name]` is **kebab-case** and descriptive (e.g., `create-quote`, `approve-request`).
- Use case `description.md` files are the **only required** per-use-case deliverable for the conception phase.

---

## Inputs and sources (required reading)

When writing or generating conception docs, use:

- Primary context:
  - `docs/business-concept.md`
- Supporting context (scan as needed for evidence):
  - `docs/sources/` (e.g., transcripts, research, competitor analysis, workshop outputs)

If design guidance is required, consult the relevant design rules/tokens if present in `ai-rules/`.

---

## Required outputs and content

### 1) Epic file (required)

**File:** `docs/epics/[EPIC_NAME]/[EPIC_NAME].md`

This file must include the following sections, in this order.

#### A. Overview
- One-paragraph summary of the epic
- Links to the most relevant source documents in `docs/` and `docs/sources/`

#### B. Personas
For each persona, document:
- **Role**
- **Responsibilities**
- **Interaction with the system**
- **Pain points**
- **Needs**
- **Capabilities and limitations**

> Keep personas grounded in the source material. If uncertain, add to Assumptions.

#### C. Scope and boundaries
- In-scope capabilities
- Out-of-scope capabilities
- Constraints (e.g., regulatory, technical, operational)
- Dependencies (teams/systems/data)

#### D. Business value and justification
- Expected outcomes and why it matters
- Any measurable metrics (if available)
- Risks of not doing the work

#### E. Use case list (required)
Provide a **numbered list** of use cases.

Each use case entry must include:
- **Who** (primary actor/persona)
- **When** (trigger/context)
- **Why / value** (benefit)
- Link to the corresponding use case folder `description.md`

#### F. Assumptions (required when applicable)
Add only when you had to infer missing details.

#### G. Open questions (required when applicable)
Add only when the team needs to confirm/decide.

---

### 2) Use case file (required per use case)

**File:** `docs/epics/[EPIC_NAME]/use-cases/NNN-[use-case-name]/description.md`

Each use case `description.md` must include the sections below.

#### A. Use case summary
- Name
- Goal
- Primary actor
- Stakeholders (if relevant)

#### B. Preconditions and postconditions
- Preconditions: what must be true before the scenario begins
- Postconditions: what the system guarantees after completion (success + failure where relevant)

#### C. Main scenario (step-by-step)
Write a clear sequence of:
- **User actions**
- **System responses**

Use numbered steps.

#### D. Mermaid user flow diagram (required)
Include a Mermaid diagram representing the main flow.

Constraints:
- Keep it readable (avoid overly dense graphs)
- Prefer `flowchart LR` or `flowchart TD`

#### E. Edge cases table (required)
Include a table with these columns:
- **ID**
- **Edge case**
- **Impact**
- **Proposed handling**
- **Decision** *(leave blank if the team will decide later)*

Edge case ID rules:
- Use incremental IDs: `EC1`, `EC2`, ...
- **Do not reset IDs** when iterating; append new ones.

#### F. Acceptance criteria (required)
Write acceptance criteria in **Given/When/Then** format.
- Keep criteria testable
- Include success and key failure conditions

#### G. UI design guidance (required)
Provide guidance for the key screens involved.

Rules:
- **Desktop only**
- Include responsive guidance for **1280 / 1440 / 1920** widths
- No mobile/tablet requirements
- No implementation code
- Align with design system/documentation if available in `ai-rules/` (tokens, layout guide, etc.)

Minimum guidance to include:
- Key screen(s) and purpose
- Primary actions vs secondary actions
- Validation and error messaging guidance
- Loading/empty states
- Table/list behavior (if applicable)

#### H. Assumptions (required when applicable)
Add only when missing information required inference.

#### I. Open questions (required when applicable)
Add only when the team must confirm/decide.

---

## Output formatting rules

- Write **Markdown only**.
- Use clear headings (`#`, `##`, `###`) and tables where helpful.
- Link between files using relative links when possible.
- Do **not** include implementation code, API specs, or database schemas in conception outputs.

---

## Quality checklist (before considering conception complete)

- [ ] Epic file exists and includes personas, scope/boundaries, business value, and a complete use case list
- [ ] Every use case has a folder and `description.md`
- [ ] Each use case includes main scenario, Mermaid flow, edge cases, acceptance criteria, and UI guidance
- [ ] Assumptions/Open questions are present where information is uncertain
- [ ] No implementation code included
