---
name: Testing Guardrails
description: Rules that apply only when Claude is editing test files
paths:
  - "tests/**"
  - "**/*.test.*"
  - "**/*.spec.*"
  - "__tests__/**"
---

<!-- =============================================================
     TIER 2 — ADD WHEN NEEDED
     Same principle as api.md — these rules only load when Claude
     is working on test files. They prevent common testing mistakes
     like mocking everything, writing brittle assertions, or
     creating tests that pass but don't actually verify anything.
     ============================================================= -->

# Testing Rules

## Structure
- Use describe/it (or describe/test) pattern for all tests
- Group related tests in a describe block named after the function/module
- One assertion concept per test — test names should describe the behavior

## Naming
- Test files mirror source: `src/utils/foo.ts` → `tests/utils/foo.test.ts`
- Test names describe behavior: "should return null when user not found"
- Never use "test 1", "test 2" or other meaningless names

## Mocking
- Mock external services (APIs, databases, file system) — never real connections in unit tests
- Never mock the module under test — that defeats the purpose
- Prefer dependency injection over module mocking where possible

## Assertions
- Be specific: `toBe(42)` not `toBeTruthy()`
- Test error cases, not just happy paths
- Test edge cases: empty arrays, null values, boundary numbers

## What NOT to Test
- Don't test framework internals or third-party library behavior
- Don't test private implementation details — test public interfaces
- Don't write tests just for coverage numbers — every test should catch a real bug
