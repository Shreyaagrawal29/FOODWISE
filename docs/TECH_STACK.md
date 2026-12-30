# FOODWISE — Technology Stack

## 1. Purpose

This document evaluates the technologies that may be used to build FOODWISE.

The goal is to select technologies that support:

- A responsive and user-friendly interface.
- Reliable backend functionality.
- Structured food and restaurant data.
- AI-powered food recommendations.
- Secure user information handling.
- Maintainable and scalable development.

**Current status:** Technology evaluation is in progress. No technology should be treated as finally approved until the decision is recorded in `docs/DECISIONS.md`.

---

## 2. Technology Evaluation

### A. Frontend

**Requirement:** Build a responsive interface that allows users to enter food preferences, explore recommendations, and compare food options.

**Current developer familiarity:** HTML, CSS, JavaScript, and React.

| Technology | Advantages | Trade-offs |
|---|---|---|
| HTML, CSS, and JavaScript | Familiar fundamentals and direct control over the interface | Requires more manual structure as the application grows |
| React | Familiar component-based development, reusable UI, and a large ecosystem | Requires understanding of component state and application structure |
| React with Vite | Familiar React development with a lightweight build setup and fast development experience | Requires separate decisions for routing and other application features |

**Evaluation criteria:**
- Ease of development.
- Developer familiarity.
- Component reusability.
- Responsive design support.
- Maintainability.
- Integration with backend services.

**Preferred direction:** React, potentially using Vite.

**Decision status:** Preferred direction, pending final stack approval.

Next.js and Vue.js are not included as preferred options because they are not currently part of the developer's familiar frontend stack. They can be reconsidered only if a specific project requirement justifies them.

### B. Backend

**Requirement:** Handle application logic, user requests, food discovery, data access, and AI integration.

| Technology | Advantages | Trade-offs |
|---|---|---|
| Node.js with Express | JavaScript across frontend and backend, lightweight and flexible | Requires careful application structure and dependency management |
| Node.js with NestJS | Structured architecture and TypeScript support | More framework concepts and setup |
| Python with FastAPI | Strong Python ecosystem, API development, and AI integration support | May require maintaining a separate language ecosystem from the frontend |

**Evaluation criteria:**
- API development experience.
- AI integration support.
- Performance.
- Maintainability.
- Testing and documentation support.

**Decision:** Pending evaluation.

### C. Database

**Requirement:** Store and retrieve user information, preferences, food records, restaurant information, and other application data.

| Technology | Advantages | Trade-offs |
|---|---|---|
| PostgreSQL | Relational data model, transactions, strong data integrity | Requires relational schema design |
| MongoDB | Flexible document model and adaptable schemas | Relationships and consistency require careful design |
| MySQL | Established relational database with broad ecosystem support | Relational schema design is still required |

**Evaluation criteria:**
- Data relationships.
- Data consistency.
- Query requirements.
- Scalability.
- Hosting and operational cost.

**Decision:** Pending data-model evaluation.

### D. AI and Recommendation Layer

**Requirement:** Understand user inputs and generate relevant food recommendations.

| Approach | Advantages | Trade-offs |
|---|---|---|
| Rule-based recommendations | Predictable, easy to test, and useful for hard constraints | Limited understanding of natural-language inputs |
| LLM-based recommendations | Can interpret natural language and explain suggestions | Requires reliable context and output validation |
| Hybrid recommendation system | Combines structured filtering with AI-based interpretation | More components and integration complexity |

**Evaluation criteria:**
- Recommendation relevance.
- Ability to understand user inputs.
- Cost and latency.
- Explainability.
- Reliability and fairness.
- Ability to respect hard user constraints.

**Decision:** Pending experimentation.

### E. Additional Tools and Services

| Area | Potential options | Purpose | Decision |
|---|---|---|---|
| Authentication | Managed authentication service or custom authentication | Secure user access | Pending |
| Food data | Approved food or restaurant APIs, curated datasets, or partner-provided data | Retrieve food information | Pending |
| AI provider | Hosted LLM API or suitable local model | Generate recommendations | Pending |
| Deployment | Cloud hosting platforms | Make the application accessible | Pending |
| Version control | Git and GitHub | Track code and collaboration | GitHub repository created |
| Testing | Tools appropriate to the selected stack | Verify application behaviour | Pending |

Additional tools should only be introduced when they solve a clearly identified requirement.

---

## 3. Selection Principles

Technology choices should be based on:

1. **Project requirements:** The technology must solve an actual FOODWISE requirement.
2. **Developer familiarity:** Prefer tools that can be understood and maintained effectively.
3. **Simplicity:** Avoid unnecessary frameworks and dependencies.
4. **Performance:** Support acceptable response times and efficient resource usage.
5. **Scalability:** Allow the application to grow when needed.
6. **Security:** Support safe handling of application data.
7. **Integration:** Work well with the other selected technologies.
8. **Cost:** Consider development, hosting, API usage, and maintenance costs.
9. **Community and documentation:** Prefer well-documented technologies with useful community support.

---

## 4. Technology Decision Status

| Layer | Status |
|---|---|
| Frontend | React preferred; final approval pending |
| Backend | Pending |
| Database | Pending |
| AI recommendation approach | Pending |
| Authentication | Pending |
| Food data sources | Pending |
| Deployment | Pending |
| Testing tools | Pending |

A technology becomes approved only after its selection and reasoning are recorded in `docs/DECISIONS.md`.

---

## 5. Evidence and Validation

Technology choices should be supported by evidence rather than assumptions.

For important decisions:

- Review official documentation.
- Compare relevant alternatives.
- Build small experiments when necessary.
- Evaluate integration compatibility.
- Consider performance and cost.
- Record the outcome and any limitations.

**Current evidence:** The repository and documentation structure have been created. Application-level technology experiments have not yet been performed.

---

## 6. When to Reconsider a Technology

A selected technology may need to be reconsidered if:

- It cannot satisfy an important requirement.
- It introduces unnecessary complexity.
- Its performance is insufficient.
- Its cost becomes unsuitable.
- It creates significant integration problems.
- A better-supported alternative becomes available.

Any change to an approved technology must be discussed and recorded in `docs/DECISIONS.md`.

---

## 7. Final Principle

**Choose technologies to solve FOODWISE's actual problems, not simply because they are popular.**

The final stack should be simple enough to build and maintain, while supporting the product's long-term direction.