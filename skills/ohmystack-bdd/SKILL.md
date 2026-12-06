---
name: ohmystack-bdd
description: Use when developing software features, implementing requirements, writing acceptance criteria, or clarifying what code should do. Apply EARS patterns to write clear requirements before coding, then optionally derive Gherkin scenarios for tests. Triggers on feature requests, implement X, add functionality, write tests, clarify requirements, or any coding task that benefits from structured specs.
---

# EARS-Driven Coding

Apply structured requirements (EARS) before writing code. This reduces ambiguity, improves testability, and produces cleaner implementations.

## Core Workflow

When receiving a feature request or coding task, follow this sequence:

1. **Clarify the requirement using EARS**
2. **Optionally expand into Gherkin scenarios** (especially for complex or user-facing behavior)
3. **Implement the code** against the clarified requirements
4. **Write tests** that map directly to the EARS rules or Gherkin scenarios

Do not jump straight into code when the request is ambiguous or underspecified.

## EARS Patterns (use these)

Rewrite vague requests into one or more of these patterns. See `references/ears-patterns.md` for detailed examples of each.

| Pattern | Template | Use when |
|---------|----------|----------|
| Ubiquitous | The system shall [response] | Always active, no condition |
| Event-driven | When [trigger], the system shall [response] | Response to a specific event |
| State-driven | While [state], the system shall [response] | Behavior that applies during a state |
| Optional feature | Where [feature is enabled], the system shall [response] | Conditional on a feature flag or config |
| Unwanted behaviour | If [undesired condition], then the system shall [response] | Error handling or mitigation |

**Rules:**
- Always name the system (or component) and use "shall".
- Keep each requirement focused on one behavior.
- Prefer concrete, testable language over vague words (e.g. "fast", "user-friendly").
- Combine patterns only when necessary (e.g. While + When).

## From EARS to Gherkin (optional but recommended)

For user-facing or complex logic, derive concrete scenarios:

```
EARS (rule):
When the user applies a valid discount code, the checkout shall show the discounted total.

Gherkin (scenario):
Scenario: Apply valid 10% discount
  Given a cart totaling 100.00
  When the user applies code "SAVE10"
  Then the order total shows 90.00
```

Write at least one happy-path scenario and one edge/error case when the behavior has meaningful variants.

## Implementation Guidance

- Treat the EARS statements as the source of truth for what the code must satisfy.
- Prefer small, focused functions/modules that map cleanly to individual EARS requirements.
- When writing tests, name them after the EARS rule or Gherkin scenario they verify.
- If the original request was vague, surface the rewritten EARS version to the user for confirmation before coding large changes.

## Anti-patterns to avoid

- Writing code from a vague sentence without clarifying the trigger, system, and expected response.
- Creating Gherkin scenarios that restate the requirement without adding concrete data or steps.
- Over-constraining simple internal logic with full EARS + Gherkin when a single clear function is enough.
