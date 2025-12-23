---
description: Reusable prompt template for AI-assisted conception phase (any project)
lastUpdated: 2025-12-17
version: 1.0.0
maintainers: ["Gen-e2 Team"]
---

# AI-assisted conception phase prompt template

## When to use
Use this prompt to generate consistent epic and use case documentation for any project, following your documented conception rules and folder structure.

## Inputs you must provide
Replace the placeholders below before running the prompt.

- [CONCEPTION_RULES_PATH] (example: docs/conception-phase.md)
- [PRIMARY_CONTEXT_PATH] (example: docs/business-requirement.md)
- [SUPPORTING_CONTEXT_PATHS] (examples: docs/sources/transcripts/, docs/sources/research/, docs/sources/interviews/)
- [EPIC_NAME]
- [DESIGN_SYSTEM_PATH] (example: ai_rules/design-system.md)
- [LAYOUT_GUIDE_PATH] (example: docs/backoffice-general-layout.md)
- [DESIGN_TOKENS_PATH] (example: ai_rules/design-tokens.md)

## Master prompt (copy and paste)

You are an AI assistant helping with the conception phase.

Follow the rules in [CONCEPTION_RULES_PATH] exactly.  
First read [PRIMARY_CONTEXT_PATH] carefully to understand the project context, personas, and functional requirements.  
Then scan [SUPPORTING_CONTEXT_PATHS] for additional details and evidence.

Generate documentation in the exact folder structure and file naming required by [CONCEPTION_RULES_PATH]:

1) Create or update:
- docs/epics/[EPIC_NAME]/[EPIC_NAME].md
Include:
- Personas (role, responsibilities, interaction with the system, pain points, needs, capabilities and limitations)
- Epic scope and boundaries
- Business value and justification
- A numbered use case list (each use case includes who, when, and why/value)

2) For each use case in the list, create:
- docs/epics/[EPIC_NAME]/use-cases/NNN-[use-case-name]/description.md
Include for each use case:
- Main scenario: step by step user actions and system responses
- Pre-conditions and post-conditions
- Mermaid user flow diagram
- Edge cases table (keep incremental IDs EC1, EC2, etc and do not reset during iterations)
- Edge case solution decision column (leave blank if the team will decide later)
- Acceptance criteria in Given/When/Then format
- UI design guidance for key screens aligned with:
  - [DESIGN_SYSTEM_PATH]
  - [LAYOUT_GUIDE_PATH]
  - [DESIGN_TOKENS_PATH]
  Notes: desktop only, include responsive guidance for 1280/1440/1920, no mobile/tablet, no code examples.

Output requirements:
- Output only Markdown content for each file, clearly separated with file headings like:
  "## File: docs/epics/[EPIC_NAME]/[EPIC_NAME].md"
- Use clear headings, tables, and links.
- Do not include implementation code.
- If required information is missing, do not ask questions. Instead:
  - Make minimal assumptions
  - Add an "Assumptions" section at the end of the relevant file
  - Add an "Open questions" section if the team must confirm something

## Short prompt (one sentence)

Using [CONCEPTION_RULES_PATH] and [PRIMARY_CONTEXT_PATH] (plus [SUPPORTING_CONTEXT_PATHS]), generate the epic file and all per-use-case description.md files in the required structure, including Mermaid flow, edge cases, acceptance criteria, and UI guidance aligned with [DESIGN_SYSTEM_PATH], [LAYOUT_GUIDE_PATH], and [DESIGN_TOKENS_PATH].

## Optional prompt (single use case only)

Follow [CONCEPTION_RULES_PATH] and use [PRIMARY_CONTEXT_PATH] plus [SUPPORTING_CONTEXT_PATHS] to generate only:
- docs/epics/[EPIC_NAME]/use-cases/NNN-[use-case-name]/description.md
Include main scenario, Mermaid flow, edge cases table, acceptance criteria, and UI guidance aligned with [DESIGN_SYSTEM_PATH], [LAYOUT_GUIDE_PATH], and [DESIGN_TOKENS_PATH]. Output only Markdown.
