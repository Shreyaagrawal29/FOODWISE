# Instructions for Coding Assistants — FOODWISE

## 1. Understand the Project First

Before making any changes, read:

1. `README.md`
2. `AI_CONTEXT.md`
3. `docs/PROGRESS.md`
4. `docs/REQUIREMENTS.md`
5. Relevant design documents, depending on the task.

Inspect the existing project files before editing anything.

If project instructions conflict or important information is missing, explain the issue and ask for clarification instead of making assumptions.

## 2. Plan Before Implementation

- Plan substantial changes before editing files.
- Stay within the scope of the requested task.
- Break complex tasks into smaller, understandable steps.
- Explain the intended changes before implementation when the task is significant.
- Do not implement unrelated features.

## 3. Preserve Existing Project Decisions

- Follow the approved requirements and architecture.
- Preserve existing coding conventions.
- Do not change the technology stack without explicit approval.
- Do not install additional dependencies without approval.
- Do not replace existing implementations unnecessarily.
- Record important technical decisions in `docs/DECISIONS.md`.

## 4. Code Quality Guidelines

- Write clean, readable, and maintainable code.
- Use meaningful variable, function, and component names.
- Avoid unnecessary complexity and duplicated logic.
- Follow the coding standards documented in `docs/BEST_PRACTICES.md`.
- Handle errors appropriately.
- Consider performance, security, accessibility, and scalability.
- Add comments when they clarify non-obvious logic.

## 5. Security and Privacy

- Never expose API keys, passwords, tokens, or other secrets.
- Do not include personal or sensitive user information in examples or commits.
- Use environment variables for sensitive configuration when appropriate.
- Validate and sanitize user inputs.
- Follow secure authentication and data-handling practices when those features are implemented.
- Never commit `.env` files or credentials.

## 6. Testing and Verification

- Run relevant tests and checks after implementation.
- Verify that existing functionality has not been unnecessarily broken.
- Do not claim that a feature works unless it has been tested.
- Report tests that were not run and explain why.
- Add or update tests when required by the task.

**Project-specific checks:** To be added after the development stack and testing tools are finalized.

## 7. Documentation Maintenance

When project requirements, architecture, or implementation decisions change:

- Update the relevant documentation.
- Record significant decisions in `docs/DECISIONS.md`.
- Update development status in `docs/PROGRESS.md`.
- Update `AI_CONTEXT.md` when the project's priorities or current stage change.

## 8. Git and Repository Safety

- Use meaningful and descriptive commit messages.
- Review `git status` before committing.
- Do not commit generated files, unnecessary build artifacts, secrets, or local environment files.
- Never force-push without explicit approval.
- Never perform destructive Git operations without explicit approval.
- Preserve unrelated changes made by the project owner.

## 9. Communication and Reporting

After completing a task, report:

1. What was changed.
2. Which files were created or modified.
3. Why the changes were necessary.
4. Which tests or checks were performed.
5. What remains untested or incomplete.
6. Whether documentation or project decisions need updating.

Explain important technical concepts clearly so the project owner can understand and defend implementation decisions.

## 10. Core Rule

**Do not guess, silently change decisions, or implement features beyond the approved FOODWISE scope.**

Understand first, plan carefully, implement incrementally, test, and document.