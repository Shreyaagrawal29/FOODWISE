# FOODWISE — Engineering Best Practices

## 1. Purpose

This document defines the development standards and engineering practices for FOODWISE.

The goal is to keep the project:

- Easy to understand.
- Easy to maintain.
- Secure and reliable.
- Well-tested.
- Consistent across files and components.
- Easier to extend as new features are introduced.

These practices apply to all project contributors and AI coding assistants.

---

## 2. Code Quality

Follow these principles while writing code:

1. Write simple and readable code.
2. Use meaningful variable, function, class, and component names.
3. Avoid unnecessary complexity.
4. Avoid duplicating the same logic in multiple places.
5. Keep functions and components focused on a clear responsibility.
6. Handle errors instead of silently ignoring them.
7. Add comments only when they clarify non-obvious logic.
8. Prefer maintainable solutions over unnecessarily clever implementations.

**Example:**

Prefer:

```javascript
const userBudget = 200;
```

Instead of:

```javascript
const x = 200;
```

Names should communicate the purpose of the code.

---

## 3. Project Structure and Modules

- Organize files according to their responsibilities.
- Keep frontend components separate from backend logic.
- Keep API handling separate from business logic.
- Keep AI recommendation functionality modular.
- Avoid putting the entire application into one large file.
- Reuse common components and utilities where appropriate.
- Avoid creating unnecessary folders or abstractions.

The final folder structure should follow the approved architecture and technology stack.

---

## 4. Naming Conventions

Use consistent naming throughout the project.

| Item | Suggested convention | Example |
|---|---|---|
| React components | PascalCase | `FoodCard.jsx` |
| JavaScript variables | camelCase | `userBudget` |
| JavaScript functions | camelCase | `getRecommendations()` |
| Constants | UPPER_SNAKE_CASE | `MAX_BUDGET` |
| Python modules | snake_case | `recommendation_service.py` |
| Python functions | snake_case | `get_recommendations()` |
| Python classes | PascalCase | `RecommendationService` |
| CSS classes | kebab-case | `food-card` |
| API paths | lowercase, resource-oriented | `/api/recommendations` |

Follow the conventions of the selected language and framework when they differ from these examples.

---

## 5. Frontend Development Practices

The preferred frontend direction is React, potentially using Vite. Final approval is pending.

Frontend code should follow these practices:

- Build reusable components.
- Keep components focused on one responsibility.
- Use clear and predictable state management.
- Avoid unnecessary re-rendering.
- Keep API communication separate from presentation logic where appropriate.
- Use responsive layouts for different screen sizes.
- Maintain consistent styling.
- Provide accessible labels and meaningful interface elements.
- Validate user input before submitting requests.

### Interface States

Every major user-facing operation should consider:

| State | Expected behaviour |
|---|---|
| Loading | Clearly indicate that the application is processing the request |
| Success | Display the requested information |
| Empty | Explain when no suitable food options are available |
| Error | Display a useful error message |
| Retry | Allow safe retries when appropriate |

The interface should never leave users confused about whether a request is still processing or has failed.

---

## 6. Backend and API Practices

Backend technology is pending final approval.

Regardless of the selected framework:

- Validate incoming requests on the server.
- Use clear and consistent API response structures.
- Keep business logic separate from API route handling.
- Handle expected and unexpected errors appropriately.
- Use suitable HTTP status codes.
- Apply authentication and authorization checks where required.
- Avoid exposing internal error details to users.
- Keep sensitive configuration outside source code.
- Document important API contracts.

### API Design

API endpoints should have clear responsibilities.

Example:

`POST /api/recommendations`

This endpoint is intended to receive user requirements and request food recommendations.

The final API contract must be documented and tested before being treated as implemented.

---

## 7. Database Practices

The database technology is pending evaluation.

Follow these general practices:

- Use meaningful field and collection/table names.
- Define appropriate identifiers.
- Validate data before storing it.
- Maintain data consistency.
- Avoid unnecessary duplicate records.
- Use appropriate indexes when needed.
- Protect personal user information.
- Use transactions when multiple related changes must succeed or fail together.
- Avoid storing unnecessary user data.

Database schemas should follow the approved data model.

---

## 8. AI and Recommendation Practices

AI is an important part of FOODWISE, so recommendations must be useful, understandable, and reliable.

Follow these principles:

1. Respect explicit user constraints such as budget and available time.
2. Do not invent food items, restaurant details, prices, or availability.
3. Use reliable food data sources.
4. Validate AI-generated outputs before displaying them.
5. Provide understandable explanations for recommendations where possible.
6. Handle AI service failures gracefully.
7. Consider recommendation fairness and avoid systematically favouring particular options without justification.
8. Protect user information when sending data to external AI services.
9. Collect and use feedback responsibly.
10. Monitor recommendation quality as the application evolves.

**Important:** AI suggestions must support the recommendation process, not override important user requirements.

---

## 9. Security and Privacy

Security should be considered throughout development.

- Never hardcode API keys, passwords, or access tokens.
- Store secrets using environment variables or an appropriate secrets-management solution.
- Never commit `.env` files or credentials.
- Validate and sanitize user inputs.
- Protect endpoints that require authentication.
- Apply authorization checks on protected operations.
- Use secure communication for deployed services.
- Avoid logging passwords, tokens, or sensitive personal information.
- Collect only the user data required for the application's functionality.
- Follow applicable privacy and data protection requirements.

Security-related functionality must be tested before release.

---

## 10. Testing and Verification

Testing should be performed throughout development rather than only at the end.

### Types of Testing

| Testing type | Purpose |
|---|---|
| Unit testing | Verify individual functions and components |
| Integration testing | Verify communication between application components |
| API testing | Verify endpoint behaviour and responses |
| Validation testing | Check valid and invalid user inputs |
| UI testing | Verify important user interactions |
| End-to-end testing | Verify complete user journeys |

### FOODWISE Testing Examples

The following scenarios should be considered:

- A user submits valid food preferences.
- A user enters a budget of ₹200.
- A user enters an invalid or negative budget.
- No food options match the user's constraints.
- The AI service becomes unavailable.
- Food data cannot be retrieved.
- A user submits feedback.
- An unauthorized user attempts to access a protected endpoint.

### Verification Rule

For each important requirement, test:

1. Expected successful behaviour.
2. Invalid input behaviour.
3. Failure behaviour.
4. Access restrictions, where relevant.

Do not claim a feature works unless it has been verified.

---

## 11. Git and GitHub Practices

Git and GitHub are used for version control.

Follow these practices:

- Commit related changes together.
- Use meaningful commit messages.
- Review changes before committing.
- Check `git status` regularly.
- Avoid committing unnecessary generated files.
- Never commit secrets or local environment files.
- Keep the main branch stable.
- Use branches for larger independent features when appropriate.
- Never force-push or perform destructive Git operations without approval.

### Example Commit Messages

```text
feat: add food recommendation interface
fix: handle invalid budget input
docs: update architecture documentation
test: add recommendation API tests
refactor: simplify food filtering logic
```

---

## 12. AI-Assisted Development

AI tools may be used to support development, debugging, documentation, and learning.

However:

- Understand generated code before accepting it.
- Verify that suggestions match project requirements.
- Check dependencies before adding them.
- Do not blindly copy code without understanding it.
- Test AI-generated implementations.
- Review security implications.
- Avoid allowing AI tools to silently change approved architecture or technology decisions.
- Update documentation when an approved decision changes.

**Core principle:** AI should improve development productivity without replacing engineering understanding and verification.

---

## 13. Documentation Practices

Keep documentation consistent with the actual project.

Update the relevant documents when:

- Requirements change.
- New technologies are approved.
- Architecture changes.
- New features are implemented.
- Important technical decisions are made.
- Testing or deployment practices change.

Important decisions should be recorded in `docs/DECISIONS.md`.

Development progress should be recorded in `docs/PROGRESS.md`.

---

## 14. Verification Commands

The final frontend, backend, and testing technologies have not yet been approved.

Therefore, verified lint, test, and build commands will be added after the development environment is configured.

Do not report commands as working until they have actually been executed successfully.

### Current Verification

- Documentation files are being prepared.
- Application implementation has not started.
- Application tests have not yet been configured.

---

## 15. Core Engineering Principle

**Build FOODWISE with clarity, consistency, security, and reliability.**

Write code that other developers can understand, test, maintain, and improve.