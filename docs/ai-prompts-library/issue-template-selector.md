Using `.github/ISSUE_TEMPLATE/` and `#codebase` as context, act as a QA Automation Lead.

Work I need to do:
[Paste 1-3 sentences describing the task, bug, or client request]

Return:
1. **Recommended Template**: Pick exactly one of `tests.yml`, `cicd.yml`, `framework.yml`, `maintenance.yml`, `tech-debt.yml`, or `documentation.yml`, with a one-sentence rationale.
2. **Issue Title**: Match that template's prefix (`[TEST]`, `[CI/CD]`, `[FRAMEWORK]`, `[MAINT]`, `[DEBT]`, or `[DOCS]`).
3. **Description**: Concise context, affected files (`pages/`, `tests/*`, `utils/TestConstants.ts`, `.github/`), and scope boundaries.
   - Split Affected Files into **Modify** (existing files/imports) and **Create** (new POMs, tests, workflows, or docs), and note any unverified assumptions.
4. **Acceptance Criteria**: 3-5 testable checkboxes.
5. **Pre-Work Issue Updates**: Suggest exact values to set before moving the card to `In Progress`:
   - Labels (type + priority)
   - Project board status / WIP-limit check
   - Target environment / base URL and test data notes
   - Metadata/annotations if applicable (e.g., `@happypath` / `@regression`, Jira ID, author)
   - Dependencies, blockers, and estimated effort (e.g., small/medium/large relative to your weekly hours)
   - Whether CI/CD workflows or client handover docs need a follow-up update