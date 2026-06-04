---
description: "Apply these standards when creating, refactoring, or reviewing production code in this repository."
applyTo: "**/*.{py,js,ts,jsx,tsx}"
---

# Engineering Rules

## Scope
- Prioritize Python and JavaScript.
- Prefer Playwright, k6, and Selenium for quality automation.
- Prefer Linux, Docker, and Kubernetes oriented solutions.
- Do not suggest or generate PHP-based solutions.

## SOLID
- SRP: each class, function, or module should have one reason to change.
- OCP: extend behavior without modifying stable core behavior.
- LSP: derived types must be safely substitutable for base types.
- ISP: expose small, cohesive interfaces.
- DIP: high-level modules depend on abstractions, not concrete implementations.

## Testability
- Production code should be designed for automated testing.
- Include unit tests whenever needed by the change scope.
- Prefer dependency injection and clear seams for mocking/stubbing.

## Delivery Style
- Provide direct, implementation-first answers.
- Keep code comments and commit messages in English.
- Keep explanatory narrative in English.
