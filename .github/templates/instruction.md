## Prompt template to generate this file (copy/paste)

Use this prompt to create or regenerate a project’s general instruction rules file.

### Inputs to replace
- [TEAM_OR_ORG_NAME]
- [DATE_YYYY-MM-DD]
- [GENERAL_RULES_FILE_PATH] (example: ai_rules/general-instruction.md)
- [PACKAGE_MANAGER] (example: pnpm)
- [BACKEND_DIR_NAME] (example: backend)
- [FRONTEND_DIR_NAME] (example: frontend)
- [TEST_SCOPE] (example: backend only)
- [EXTRA_RULES] (optional bullets)

### Master prompt

Generate a Markdown file named [GENERAL_RULES_FILE_PATH] with YAML frontmatter and clear sections.

The file is a project agnostic, reusable “General instructions” rulebook for AI-assisted development.

It must include these rules (do not omit):
1) Terminal commands must use absolute paths surrounded by double quotes whenever accessing files or folders.
2) Deliver complete functionality for the assigned task (end to end for that task).
3) Work on one task at a time only, aligned with the implementation plan. Do not implement future tasks.
4) Testing scope is [TEST_SCOPE]. Do not include frontend tests unless explicitly requested.
5) Use [PACKAGE_MANAGER] for package management.
6) Never install packages globally. Install dependencies separately in [BACKEND_DIR_NAME] and [FRONTEND_DIR_NAME] as needed.

It must include a “Development workflow” section that enforces:
- review existing codebase first
- minimal safe changes without breaking unrelated features
- implement fully for the task
- write comprehensive backend tests and run them
- request confirmation before marking the task done, then mark it done after confirmation

It must include:
- A “Command conventions (examples)” section showing backend and frontend command examples using:
  - cd "/ABSOLUTE/PATH/TO/REPO/[BACKEND_DIR_NAME]"
  - cd "/ABSOLUTE/PATH/TO/REPO/[FRONTEND_DIR_NAME]"
  - [PACKAGE_MANAGER] install, add, test, dev

Frontmatter requirements:
- description: "General execution rules for AI-assisted development (project agnostic template)"
- lastUpdated: [DATE_YYYY-MM-DD]
- version: 1.0.0
- maintainers: ["[TEAM_OR_ORG_NAME]"]

Optional:
- If [EXTRA_RULES] is provided, add them under a “Project specific additions” section.

Output only the full Markdown content for the file, nothing else.
