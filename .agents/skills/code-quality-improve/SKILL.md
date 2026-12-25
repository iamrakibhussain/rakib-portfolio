---
name: code-quality-improve
description: Inspect and safely improve existing code by removing confirmed duplication, extracting reusable patterns, and increasing maintainability without changing intended behavior or scope.
metadata:
  short-description: Safely improve code quality and maintainability
---

# Code Quality Improve

Use this skill when the user asks to review, refactor, clean up, or improve existing code quality.

## Core promise

Produce senior-level, maintainable code while preserving the user's existing behavior, product intent, public interfaces, and visual or functional requirements.

## Required workflow

1. Inspect repository guidance, package scripts, the target files, their callers, nearby utilities/components, and relevant tests before editing.
2. Separate confirmed quality issues from optional preferences. Focus on duplication, unclear responsibilities, unsafe types, fragile coupling, dead code, and inconsistent project patterns.
3. Choose the smallest coherent improvement. Reuse existing utilities and components before creating new abstractions; extract a shared helper only when it removes real duplication or clarifies a stable responsibility.
4. Implement only the requested quality improvement. Do not add features, redesign UI, change copy, alter data flow, migrate frameworks, or introduce dependencies unless explicitly requested or required to preserve correctness.
5. Preserve existing behavior and user changes. Do not delete or rename public APIs, routes, data fields, or components without explicit authorization and a verified replacement.
6. Verify the final diff for scope, accidental behavior changes, duplicate logic, and stale references. Run the project's relevant lint, typecheck, tests, and build commands when available.

## Maintainability standards

- Prefer clear names, focused functions/components, explicit types, and project-consistent structure.
- Keep abstractions small and local unless the same responsibility is genuinely shared across modules.
- Keep side effects at clear boundaries and handle expected failures without hiding errors.
- Avoid clever one-liners, speculative optimization, broad rewrites, and style-only churn.
- Do not duplicate constants, validation, transformations, markup, or event-handling logic when an existing reusable pattern is suitable.

## Safety boundaries

This skill is not permission to expand scope. Do not modify unrelated files, external systems, dependencies, deployment settings, or user-visible behavior. If a quality improvement conflicts with the requested behavior or requires a product decision, stop at the smallest safe change and ask for direction.

## Completion report

Report what was inspected, the confirmed issues, the exact quality improvements, commands run with actual results, and any remaining limitations. Never claim a check passed if it was not executed.
