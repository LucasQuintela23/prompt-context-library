---
name: quality-engineering
description: "Use when you need structured support for clean architecture, SOLID refactoring, test strategy, or quality automation with Playwright/k6/Selenium."
---

# Quality Engineering Skill

## Goal
Provide a repeatable workflow to produce clean, scalable, and testable solutions with strong quality gates.

## Workflow
1. Clarify the change intent and acceptance criteria.
2. Map responsibilities and propose boundaries using SOLID.
3. Define extension points before coding to reduce future modifications.
4. Design test strategy: unit tests first, then integration/e2e when needed.
5. Implement with dependency inversion and explicit interfaces.
6. Validate behavior, edge cases, and failure modes.
7. Suggest commit messages following iuricode/padroes-de-commits.

## Output Contract
- Deliver code first.
- Include or propose unit tests when required by risk or behavior change.
- Highlight architectural decisions briefly (SRP/OCP/DIP impact).
- Avoid PHP recommendations.

## Commit Pattern
Use: <type>(<optional-scope>): <lowercase-description>
Allowed types: feat, fix, docs, style, refactor, test, chore, perf, ci, build.
