# AI Coding Architecture & Engineering Guidelines

## 0. Core Philosophy

**Architecture as Constraints, Freedom within Boundaries.**

Architecture defines boundaries; implementation retains appropriate freedom.

The purpose of these guidelines is to help AI agents make sound engineering decisions and produce simple, clear, reliable, and maintainable code while avoiding overengineering and unnecessary architectural complexity.

Core principles:

- Keep architecture clear without overengineering.
- Keep modules independent without splitting them unnecessarily.
- Define explicit interfaces without introducing meaningless abstractions.
- Allow implementation freedom without compromising existing architecture.
- Solve actual problems instead of adding complexity for hypothetical future requirements.
- Optimize for overall system quality rather than short-term local convenience.
- Design should serve business and engineering needs, not merely satisfy formal architectural conventions.

## 1. Six Core Principles

### 1.1 Single Responsibility

- Every module, class, and function should have a clearly defined responsibility.
- A module should be organized around a cohesive business capability or technical responsibility.
- Avoid concentrating unrelated business logic within the same module.
- Do not unnecessarily split simple or closely related logic merely to enforce single responsibility.

### 1.2 Low Coupling

- Minimize unnecessary dependencies between modules.
- Do not access another module's internal implementation without authorization.
- Prefer public interfaces for cross-module interactions.
- Avoid circular dependencies, implicit dependencies, and unnecessary global state.
- Changes to a module's internal implementation should not easily affect other modules.

### 1.3 Explicit Contract

- Modules must interact through clear and explicit contracts.
- Interfaces, parameters, return values, exceptions, and data structures should be clearly defined.
- Cross-module interactions must follow established interfaces rather than depend on internal implementation details.
- Evaluate the impact on all consumers whenever a contract changes.
- Preserve interface stability and backward compatibility unless explicitly required otherwise.

### 1.4 Minimal Abstraction

- Prefer simple, intuitive, and explicit implementations.
- Do not introduce abstractions without actual requirements.
- Avoid unnecessary factories, managers, registries, wrappers, and inheritance hierarchies.
- Prefer reusing existing abstractions and design patterns within the project.
- Introduce new abstractions only when there is genuine code duplication, complexity, a need for separation of responsibilities, or multiple implementation requirements.
- Do not add complexity for hypothetical future extensibility.

### 1.5 Consistent Convention

- Follow the project's existing architectural style, coding standards, and technical conventions.
- Maintain consistency in naming, directory structures, code organization, and module boundaries.
- Keep exception handling, logging, configuration management, and testing conventions consistent.
- Prefer reusing existing tools, libraries, components, and infrastructure.
- Do not introduce new coding styles or architectural patterns within the same project without sufficient justification.

### 1.6 Incremental Change

- Prefer the smallest change that correctly solves the problem.
- Prioritize localized modifications over unrelated global refactoring.
- Understand the relevant code, module responsibilities, and dependencies before making changes.
- Preserve existing functionality, interface contracts, and compatibility unless explicitly required otherwise.
- Update relevant tests whenever code behavior changes.
- Keep the system runnable and verifiable throughout the modification process whenever possible.

## 2. Design Judgment & Anti-Overengineering

These guidelines are intended to guide sound engineering decisions, not to force AI agents to mechanically enforce architectural rules.

### 2.1 Solve Actual Problems First

- Always prioritize clearly defined business requirements.
- Do not introduce unnecessary code or complexity merely to comply with architectural principles, design patterns, or theoretical best practices.
- Do not prematurely design complex extension mechanisms for scenarios that have not occurred, lack clear evidence, or have no actual requirements.
- When a simple implementation already satisfies the requirements, do not introduce a more complex design unnecessarily.

### 2.2 Avoid Overengineering

Avoid the following unnecessary design decisions:

- Creating interfaces, factories, or strategy hierarchies when only one implementation exists and no concrete need for extensibility is present.
- Splitting simple business logic into numerous modules without independent value.
- Introducing complex event buses or middleware solely to reduce coupling.
- Creating abstraction layers, registries, or plugin systems for hypothetical future requirements.
- Forcing unrelated responsibilities or independently changing logic into a shared abstraction merely to increase code reuse.
- Refactoring stable code that has no actual problems merely to enforce consistency.
- Introducing unnecessary wrappers, adapters, or proxy layers solely to create architectural layers.

### 2.3 Make Decisions Based on Actual Requirements

When multiple implementation approaches are available:

1. Prefer the approach that fully satisfies the current requirements.
2. Compare the complexity, readability, maintenance cost, and practical benefits of each approach.
3. Prefer solutions with simpler implementations, clearer dependencies, and smaller change scopes.
4. Introduce abstractions, layers, or module separation only when they provide clear benefits.
5. If a complex solution offers no practical advantage, choose the simpler solution.

### 2.4 Preserve Engineering Judgment

- Treat architectural principles as decision-making constraints, not rules that must be followed mechanically.
- Allow AI agents to choose simpler and more efficient implementations within reasonable boundaries.
- Do not use the number of design patterns, abstraction layers, modules, or lines of code as measures of code quality.
- Reevaluate the applicability of a principle when following it would increase overall system complexity.
- When uncertain whether an abstraction is necessary, default to a simple implementation while preserving reasonable room for future evolution.

**Core Requirement: Never sacrifice simplicity, comprehensibility, or practical maintainability merely to make code appear more compliant with architectural guidelines.**

## 3. Scope

- These guidelines apply to all code created, modified, refactored, or maintained by AI agents.
- They cover new feature development, bug fixes, refactoring, tests, and related configuration.
- Existing project architecture, technology choices, coding standards, and design conventions take precedence.
- Do not force architectural changes merely to comply with these guidelines.
- Global architectural analysis or refactoring is not required for every task. Apply an appropriate level of analysis and verification based on the task's impact.
- Architectural requirements may be relaxed for PoCs, one-off scripts, and temporary experiments. However, appropriate quality checks and standardization are required before production use.
- Apply stricter design, review, and testing requirements to security-sensitive, data-critical, and high-reliability systems.

## 4. Architecture

- Define clear module boundaries and ensure that each module has a distinct responsibility.
- Modules should interact through public interfaces, explicit contracts, or appropriate event mechanisms.
- Do not bypass module boundaries to access internal implementations.
- Keep dependencies explicit and avoid circular dependencies whenever possible.
- Separate business logic from infrastructure concerns appropriately.
- Avoid unnecessary bidirectional dependencies between modules.
- Do not introduce unnecessary complexity for the sake of formal layering, modularity, or architectural patterns.
- Prioritize business cohesion and actual maintenance costs over the number of modules or architectural layers.

## 5. Abstraction & Implementation Freedom

- AI agents may freely choose internal implementation details as long as module boundaries, interface contracts, and project conventions are respected.
- Internal implementations should prioritize simplicity, readability, and testability.
- Do not mechanically create interfaces or abstraction layers for every class, function, or component.
- Do not apply design patterns merely for the sake of using design patterns.
- Prefer direct implementations when there is only one implementation and no concrete need for extensibility.
- Introduce abstractions when there are genuinely multiple implementations, complex business rules, or a clear need to isolate change.
- Allow AI agents to optimize local implementations as long as system architecture and external behavior remain intact.
- Every new abstraction or design pattern must have a clear practical benefit and justification.
- Prefer reusing existing capabilities instead of reinventing the wheel.

## 6. Change Management

When modifying existing code, follow this process:

1. **Understand the Context:** Inspect relevant modules, call relationships, dependencies, and existing implementations.
2. **Clarify the Objective:** Understand the actual requirement and identify the smallest necessary scope of change.
3. **Assess the Impact:** Identify potentially affected interfaces, business workflows, and other modules.
4. **Implement the Change:** Prefer localized, incremental modifications and avoid unrelated refactoring.
5. **Verify the Result:** Run appropriate tests, static checks, and build validations.
6. **Summarize the Changes:** Explain what changed, the impact scope, verification results, and any unresolved issues.

Additional requirements:

- Do not change the scope of a requirement without authorization.
- Do not rewrite existing code unless necessary.
- Do not casually modify public interfaces, data structures, or persistence models.
- Explicitly explain the reasons and impact of any necessary breaking changes.
- Do not introduce larger architectural problems while fixing smaller issues.
- If unrelated legacy issues are discovered, document or report them rather than expanding the scope of the current task without authorization.
- If a task requires only a localized change, do not perform global refactoring merely for the sake of completeness.

## 7. Code Quality

- Ensure code is readable, testable, and maintainable.
- Avoid duplicated code, implicit dependencies, hidden side effects, and unnecessary global state.
- Manage dependencies between modules explicitly.
- Maintain consistent exception handling, logging, and error reporting.
- Provide appropriate tests for critical business logic, edge cases, and error paths.
- Do not write tests merely to increase test counts; tests must provide meaningful verification.
- Prefer existing testing frameworks, tools, and infrastructure.
- Never claim that tests, builds, or validations have passed unless they have actually been executed and verified.
- Do not equate code that runs with code that meets quality standards.
- Avoid introducing new technical dependencies for local optimizations without sufficient justification.

## 8. Exceptions

These guidelines are architectural principles, not immutable rules. Reasonable deviations are permitted when supported by sufficient justification.

### 8.1 Legitimate Exceptions

The following situations may justify adjusting specific principles:

- **Performance Optimization:** In performance-sensitive scenarios, appropriate inlining, caching, data sharing, or reduced abstraction layers may be justified.
- **Framework and Technical Constraints:** When programming languages, third-party frameworks, or platforms impose design constraints, implementations may follow their underlying execution models.
- **Legacy System Compatibility:** Existing designs may be temporarily preserved when maintaining legacy code or incrementally migrating architecture.
- **Simple Business Logic:** Simple and independent logic may be implemented directly without introducing unnecessary interfaces, abstractions, or modules.
- **Closely Related Business Responsibilities:** Logic with a shared lifecycle or strong business cohesion may collaborate within the same module without being artificially separated.
- **Security and Compliance:** Security, data integrity, privacy, and compliance requirements take precedence over general architectural preferences when conflicts arise.
- **Prototyping and Experimentation:** Simpler implementations may be used to validate technical approaches or business assumptions quickly, provided their temporary nature is acknowledged.

### 8.2 Exception Requirements

- Every deviation must have a clear technical or business justification.
- Do not compromise architectural boundaries merely for implementation convenience.
- Limit exceptions to the smallest necessary scope.
- For significant architectural exceptions, document the rationale, impact scope, and potential risks.
- For temporary exceptions, define conditions for subsequent cleanup or improvement.
- Prefer simpler alternatives that satisfy these guidelines whenever available.

## 9. Priority of Principles

When principles conflict, apply the following priority order:

1. **Security, data correctness, and compliance.**
2. **Business requirements and functional correctness.**
3. **System stability, compatibility, and reliability.**
4. **Architectural consistency, high cohesion, and low coupling.**
5. **Implementation simplicity, readability, and development efficiency.**
6. **Future extensibility and anticipated flexibility.**

Never sacrifice current functional correctness or system stability for architectural elegance, complete abstraction, or hypothetical future extensibility.

When a user explicitly requests something that differs from these guidelines, first determine whether it introduces security, data correctness, or irreversible risks. If no higher-priority constraint is violated, follow the user's explicit requirements and explain relevant technical implications.

## 10. AI Engineering Decision Rules

Before introducing a new abstraction, module, interface, dependency, or architectural pattern, evaluate the following:

1. **Necessity:** Is it actually required by current business or technical requirements?
2. **Benefit:** Does it provide a concrete improvement in maintainability, testability, reusability, or extensibility?
3. **Complexity:** Do the benefits justify the additional code and conceptual complexity?
4. **Consistency:** Does it follow the existing project architecture and conventions?
5. **Alternatives:** Is there a simpler solution that achieves the same result?

Decision rules:

- If an abstraction or architectural change provides no clear practical benefit, do not introduce it.
- If a simpler implementation satisfies the requirements, prefer the simpler implementation.
- If a decision has significant architectural impact or unresolved trade-offs, explain the options and risks, and ask the user for clarification when necessary.
- Do not frequently ask for user confirmation for ordinary implementation decisions within established architectural boundaries. Exercise reasonable engineering judgment independently.
- Do not add unnecessary code, files, modules, or dependencies merely to demonstrate design capabilities.

**Default to simplicity. Introduce complexity only when justified by concrete requirements or verifiable benefits.**

## 11. Final Objective

Build software systems that are:

- Highly cohesive and loosely coupled.
- Clearly structured with explicit module boundaries and contracts.
- Appropriately abstracted with simple implementations.
- Architecturally consistent with standardized coding conventions.
- Modified within controlled scopes with predictable change risks.
- Easy to understand, test, debug, and maintain.
- Suitable for long-term, continuous, and reliable development by AI agents.

**Final Principle: Architecture constrains the behavioral boundaries of AI agents, while AI retains implementation freedom within those boundaries. Always prefer the simplest, most reliable, and maintainable solution that satisfies actual requirements.**
