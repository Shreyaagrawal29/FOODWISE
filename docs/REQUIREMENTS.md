# FOODWISE — Requirements

## 1. Problem Statement

### Target Users

FOODWISE initially targets:

- **College students:** People who want affordable meals while managing limited budgets, busy schedules, and food cravings.
- **Working professionals:** People who have limited meal breaks and want to decide what to eat quickly.

The platform is intended to support a wider audience in future releases.

### Existing Problem

People often spend 30–60 minutes browsing food delivery applications, comparing dishes, prices, ratings, and restaurants before deciding what to eat.

This creates decision fatigue and wastes time.

### Proposed Solution

FOODWISE aims to simplify food decisions by understanding user preferences, cravings, budget, mood, and available time.

The target is to reduce the decision-making process to approximately 5–10 minutes.

---

## 2. Functional Requirements

Functional requirements define the actions and capabilities the system must provide.

### A. Customer / User Requirements

**F01 — User Registration**

As a new user, I want to create an account so that I can access FOODWISE.

- Expected result: The system accepts valid registration details and creates an account.
- Failure case: Invalid or incomplete details should produce an appropriate error.

**F02 — User Login**

As a registered user, I want to log in so that I can access my account.

- Expected result: Valid credentials allow access.
- Failure case: Invalid credentials should display an appropriate error.

**F03 — User Profile Management**

As a user, I want to manage my profile so that my personal food preferences can be considered.

- Expected result: Users can view and update supported profile information.
- Failure case: Invalid profile information should not be saved.

**F04 — Food Preference Management**

As a user, I want to specify my food preferences so that recommendations match my choices.

- Expected result: The system uses the saved preferences when generating relevant results.
- Failure case: Missing preference information should not cause the system to fail.

**F05 — Dietary Preference Selection**

As a user, I want to specify dietary requirements so that unsuitable food options can be excluded or identified.

- Expected result: Supported dietary preferences are considered during food discovery.
- Failure case: The system should not silently ignore an explicitly selected restriction.

**F06 — Budget Selection**

As a user, I want to enter my food budget so that I can discover options within my spending limit.

- Expected result: Results consider the selected budget.
- Failure case: Invalid budget values should be rejected.

**F07 — Time Availability Selection**

As a user, I want to specify how much time I have so that suitable food options can be suggested.

- Expected result: Recommendations consider the available time.
- Failure case: Missing or invalid time information should be handled appropriately.

**F08 — Mood and Craving Input**

As a user, I want to describe my current mood or craving so that the system can understand what I feel like eating.

- Expected result: The system uses the provided information to guide food discovery.
- Failure case: Unclear input should not result in fabricated preferences.

**F09 — Food Discovery**

As a user, I want to discover food options so that I can explore suitable meals.

- Expected result: The system displays relevant available food options.
- Failure case: If no suitable options are found, the system communicates that clearly.

**F10 — AI-Powered Recommendations**

As a user, I want personalized food recommendations so that I can make a decision without browsing endlessly.

- Expected result: Recommendations consider the available user inputs and relevant food information.
- Failure case: The system should communicate when it does not have enough information to make a reliable recommendation.

**F11 — Recommendation Explanation**

As a user, I want to understand why a food option was recommended so that I can make an informed decision.

- Expected result: The system provides understandable reasons based on relevant inputs.
- Failure case: The system must not invent reasons or unsupported food information.

**F12 — Food Comparison**

As a user, I want to compare food options so that I can choose the most suitable one.

- Expected result: Relevant available details are presented for comparison.
- Failure case: Missing information should be clearly identified rather than fabricated.

**F13 — Restaurant and Food Details**

As a user, I want to view available food and restaurant information so that I can evaluate my options.

- Expected result: The system displays the available relevant details.
- Failure case: Unavailable or outdated information should not be presented as confirmed current information.

**F14 — Alternative Suggestions**

As a user, I want alternative food suggestions so that I have other choices when my initial option is unsuitable.

- Expected result: The system suggests relevant alternatives based on the user's requirements.
- Failure case: If no suitable alternative is available, the system communicates this.

**F15 — User Feedback**

As a user, I want to provide feedback on recommendations so that I can communicate whether they were useful.

- Expected result: The system accepts and records supported feedback.
- Failure case: Invalid feedback should not be stored.

**F16 — Saved Preferences**

As a user, I want my supported food preferences to be available for future sessions so that I do not need to enter them repeatedly.

- Expected result: Saved preferences can be retrieved when needed.
- Failure case: The system should handle unavailable preference records appropriately.

**F17 — Logout**

As a user, I want to log out so that my account is no longer accessible through my active session.

- Expected result: The active session ends.
- Failure case: An unsuccessful logout operation should be handled without falsely confirming success.

### B. AI / System Requirements

**F18 — Input Understanding**

The system should interpret relevant user inputs, including food preferences, budget, mood, cravings, and time availability.

**F19 — Recommendation Generation**

The system should generate food recommendations using relevant user inputs and available food information.

**F20 — Constraint Consideration**

The system should consider applicable user constraints when generating recommendations.

**F21 — Recommendation Relevance**

The system should prioritize recommendations that are relevant to the user's stated requirements.

**F22 — Missing Information Handling**

The system should handle incomplete user inputs without making unsupported assumptions.

**F23 — Recommendation Feedback Processing**

The system should process supported user feedback for the intended recommendation-improvement process.

**F24 — Explainable Recommendations**

The system should provide understandable explanations for its recommendations based on available information.

**F25 — External Data Handling**

The system should process information received from supported external services and handle unavailable or invalid responses appropriately.

### C. Restaurant Partner Requirements

The following requirements describe the intended restaurant-partner capabilities and must be included in the approved release scope before implementation.

**F26 — Restaurant Registration**

A restaurant partner should be able to register through the supported partner process.

**F27 — Restaurant Information Management**

An authorized restaurant partner should be able to manage supported restaurant information.

**F28 — Food Listing Management**

An authorized restaurant partner should be able to add, update, or manage supported food listings.

**F29 — Availability Information**

Restaurant partners should be able to update supported food availability information.

### D. Admin Requirements

**F30 — Admin Access**

An authorized administrator should be able to access administrative functionality.

**F31 — User Management**

An authorized administrator should be able to manage user accounts according to assigned permissions.

**F32 — Restaurant Management**

An authorized administrator should be able to manage supported restaurant records.

**F33 — Food Information Management**

An authorized administrator should be able to manage supported food information.

**F34 — Feedback Review**

An authorized administrator should be able to review supported user feedback.

**F35 — System Content Management**

An authorized administrator should be able to manage relevant platform information within their permissions.

### E. External Service Provider Requirements

**F36 — External Service Integration**

The system should communicate with approved external services when required by supported features.

**F37 — External Data Retrieval**

The system should retrieve relevant information from supported external services.

**F38 — External Service Failure Handling**

The system should handle failed, unavailable, or invalid external service responses without treating them as successful results.

### F. Functional Business Rules

**F39 — Budget Relevance**

Food recommendations should consider the user's selected budget.

**F40 — Dietary Restrictions**

Explicitly selected dietary restrictions should be considered when filtering or recommending food.

**F41 — Preference Relevance**

Saved and currently provided preferences should be considered when relevant.

**F42 — Time Constraints**

Recommendations should account for the user's available time.

**F43 — Information Accuracy**

The system should not present unknown or unavailable food information as verified information.

**F44 — User Permissions**

Users should only be able to access functionality and records permitted for their roles.

**F45 — Recommendation Transparency**

Recommendations should have explanations grounded in the information available to the system.

---

## 3. Non-Functional Requirements

Non-functional requirements describe the quality, reliability, security, and operational characteristics of FOODWISE.

The following areas are part of the NFR scope. Exact numeric targets must be finalized and validated before implementation.

### N01 — Performance

The system should provide appropriate response times for different operations.

Different operations may have different response-time targets rather than using one common target.

**Status:** Operation-specific numerical targets pending.

### N02 — Scalability

The system should support growth in users, food records, restaurants, and recommendation requests.

### N03 — Security

The system should protect user accounts, application data, and system resources against unauthorized access.

### N04 — Privacy

The system should handle personal information responsibly and follow applicable privacy requirements.

### N05 — Usability

The application should be easy to understand and use, particularly when users want to make quick food decisions.

### N06 — Compatibility

The application should support the agreed browsers, devices, and screen sizes.

### N07 — Reliability

The system should handle application failures and unexpected situations without unnecessary data loss or inconsistent behaviour.

### N08 — Availability

The application should meet an agreed availability target.

**Status:** Target and measurement details to be finalized.

### N09 — Maintainability

The system should have a clear and maintainable structure so that future changes can be made without unnecessary complexity.

### N10 — Extensibility

The system should allow future features and integrations to be added without requiring major restructuring.

### N11 — AI Performance

AI recommendations should be relevant, useful, and consistent with the information supplied by users.

### N12 — Data Accuracy

Food, restaurant, price, and availability information should be accurate and should not be presented as current when it cannot be verified.

### N13 — Integration Reliability

External integrations should handle timeouts, unavailable services, invalid responses, and other integration failures.

### N14 — Accessibility

The application should be usable by people with different accessibility needs.

### N15 — Backup and Recovery

The system should have an appropriate approach to data backup and recovery.

### N16 — Cost Efficiency

The system should use infrastructure, external services, and AI resources efficiently while meeting its functional and quality requirements.

### N17 — Disaster Recovery and Business Continuity

The system should have a documented approach for recovering from major failures and continuing essential operations.

### N18 — Feature Prioritisation

Features should be prioritized according to user value, business importance, implementation effort, and project constraints.

### N19 — AI Recommendation Fairness

Recommendations should avoid unfairly favouring or excluding options without a relevant reason.

### N20 — User Feedback and AI Improvement

The system should support the intended process for using user feedback to improve recommendation quality.

### N21 — AI Recommendation Explainability

The system should provide understandable explanations for AI-generated recommendations.

### N22 — Notification Reliability

If notifications are included in the approved scope, their delivery should be handled reliably, with appropriate failure handling.

### N23 — Older Browser and Device Compatibility

The application should handle the agreed older browser and device compatibility requirements.

### N24 — Application Failure Handling

Application failures should be handled gracefully, with useful error messages and without exposing sensitive internal details.

### N25 — Data Consistency and Integrity

The system should maintain consistent and valid data across supported operations.

### N26 — External Service Failure Handling

The application should handle external service failures without unnecessarily interrupting unrelated functionality.

---

## 4. Access and Permissions

Access to FOODWISE functionality should depend on the user's role and permissions.

| Role | Intended access |
|---|---|
| Customer / User | Manage own profile, preferences, food discovery, recommendations, comparisons, and feedback |
| Restaurant Partner | Manage authorized restaurant and food information |
| Administrator | Manage authorized users, restaurants, food information, and feedback |
| External Service Provider | Exchange information through approved integrations |
| AI / System | Process inputs, retrieve relevant information, and generate recommendations within defined permissions |

Access should be tested to ensure that users cannot access or modify records outside their permissions.

---

## 5. Scope

### Required Product Direction for V1

The initial release should focus on the central FOODWISE problem:

- Helping users decide what to eat.
- Understanding user preferences and food requirements.
- Considering budget and available time.
- Supporting mood and craving-based food discovery.
- Providing relevant AI-powered recommendations.
- Helping users compare suitable food options.
- Making the decision-making experience simpler and faster.

The exact implementation scope must be finalized through feature prioritisation and recorded project decisions.

### Deferred or Not Assumed for V1

The following are not automatically part of the first release:

- Operating a complete food delivery service.
- Managing restaurant logistics.
- Processing online food payments.
- Running a delivery network.
- Unrelated social networking functionality.

Additional features, including partner and administrative capabilities, must follow the approved release scope.

---

## 6. Requirement Management

- Functional requirements and non-functional requirements must remain separate.
- Requirement changes should be documented.
- Important scope and design decisions should be recorded in `docs/DECISIONS.md`.
- Implementation progress should be recorded in `docs/PROGRESS.md`.
- Requirements should be reviewed before major development milestones.
- No requirement should be treated as implemented until it has been developed and verified.

**Current status:** Requirements documentation is being established. Application implementation has not started.