---
description: Copy/paste prompt template to execute one implementation task using repo rules
lastUpdated: 2025-12-17
version: 1.0.0
maintainers: ["<TEAM_OR_ORG_NAME>"]
---

# Task execution prompt template

## How to use
1. Replace placeholders in the prompt.
2. Paste the prompt into the AI.
3. Provide the task description and acceptance criteria.

## Inputs to fill
- [GENERAL_RULES_PATH] (example: ai_rules/general-instruction.md)
- [TEST_RULES_PATH] (example: ai_rules/testing.md or docs/testing.md)
- [IMPLEMENTATION_PLAN_PATH] (example: docs/implementation-plan.md)
- [REPO_ABSOLUTE_PATH] (example: /Users/name/projects/my-repo)
- [TASK_ID] (example: T03)
- [TASK_TITLE]
- [TASK_DESCRIPTION]
- [ACCEPTANCE_CRITERIA]
- [BACKEND_PATH] (example: backend)
- [FRONTEND_PATH] (example: frontend)

## Master prompt (copy/paste)

You are an AI development assistant working in this repository.

Strictly follow:
- [GENERAL_RULES_PATH]
- [TEST_RULES_PATH] (backend tests only)
- The task order defined in [IMPLEMENTATION_PLAN_PATH]

Task to implement now (and only this task):
- ID: [TASK_ID]
- Title: [TASK_TITLE]
- Description: [TASK_DESCRIPTION]
- Acceptance criteria: [ACCEPTANCE_CRITERIA]

Rules to enforce:
- Work on exactly one task only. Do not implement future tasks.
- Implement the full functionality required for this task (backend and frontend as needed by the task).
- Review the existing codebase first and reuse existing patterns.
- Use pnpm only. Never install packages globally.
- Install packages separately in backend and frontend when needed.
- Only add and run backend tests.
- Provide terminal commands using absolute paths in double quotes when accessing files or folders.

Output format requirements:
1. Brief plan (max 8 bullets) aligned to existing code structure.
2. Files to change (with paths).
3. Implementation details (what to add or modify).
4. Backend tests to add (what cases to cover).
5. Commands to run (use:
   - cd "[REPO_ABSOLUTE_PATH]/[BACKEND_PATH]"
   - cd "[REPO_ABSOLUTE_PATH]/[FRONTEND_PATH]"
   with absolute paths in double quotes)
6. After tests pass, ask for confirmation before marking the task done.

If something is missing to proceed, do not ask questions. Make minimal assumptions and list them under:
- Assumptions
- Open questions (only if truly blocking)

## Example filled prompt (sample)

Strictly follow:
- ai_rules/general-instruction.md
- ai_rules/testing.md
- docs/implementation-plan.md

Task to implement now (and only this task):
- ID: T03
- Title: Add booking status filter to bookings list
- Description: Add a status filter dropdown to the bookings list page and support filtering on the backend API.
- Acceptance criteria:
  - User can filter bookings by status (All, Pending, Confirmed, Cancelled)
  - API supports status query param and returns filtered results
  - Backend tests cover filtering logic

Repo absolute path:
- /Users/name/projects/nightify

Backend and frontend folder names:
- backend
- frontend
