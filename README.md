# Blackout Factory — To-Do List Intent Benchmark

A standardized sequence of 40 incremental business intents for evaluating autonomous software factories.

## Purpose

This benchmark is part of the Blackout Factory initiative, which provides a generic execution engine for configurable autonomous software factories.

The goal is not to compare To-Do List implementations in isolation, but to evaluate how different factories continuously deliver small product changes, preserve existing behavior and evolve a working application over time.

The benchmark is engine-, agent-, framework- and language-agnostic. It can be consumed by any autonomous software factory.

## Reference product

The reference product is a simple personal To-Do List web application. Starting from an empty product, the intents progressively introduce task management, persistence, visual improvements, search, priorities, deadlines, categories, dark mode, responsive design and accessibility.

This repository contains business specifications only, not an application implementation.

## Benchmark progression

| Intents | Phase | Focus |
| --- | --- | --- |
| [INT-001](INT-001.md)–[INT-008](INT-008.md) | Core functionality | Task creation, validation, completion, reopening, deletion, persistence and editing |
| [INT-009](INT-009.md)–[INT-016](INT-016.md) | Visual design | CTA styling and positioning, layout, typography, spacing, task presentation and empty state |
| [INT-017](INT-017.md)–[INT-021](INT-021.md) | User experience | Task count, status filters, progress and search |
| [INT-022](INT-022.md)–[INT-030](INT-030.md) | Task organization | Priorities, due dates, sorting and categories |
| [INT-031](INT-031.md)–[INT-035](INT-035.md) | Interface refinement | Interaction feedback, dark mode, theme persistence, mobile layout and long descriptions |
| [INT-036](INT-036.md)–[INT-040](INT-040.md) | Accessibility | Keyboard navigation, focus indicators, accessible names, contrast and touch targets |

Each intent is an independently assessable product increment, with an explicit dependency on the previous increment. Some changes are deliberately tiny, such as centering a button, while others introduce new user-facing capabilities. All are intended to exercise the delivery lifecycle.

## Running the benchmark

1. Start with an empty product repository and a clean application state.
2. Select only files matching `INT-*.md` from this repository; `README.md` is documentation, not an intent.
3. Consume the intents in lexicographical order, from `INT-001.md` through `INT-040.md`.
4. Deliver and evaluate each intent before proceeding to the next.
5. Preserve the existing application and previously accepted behavior between iterations. Once persistence is introduced, retain representative saved tasks across upgrades.
6. Record outcomes, execution time, costs, retries and human interventions for each increment.

For a controlled sequential run, expose only the current intent to the factory rather than the future backlog. A full-backlog run may be used separately to evaluate scheduling and dependency management, but its results should not be treated as directly equivalent to a sequential run.

Use the same benchmark revision, initial conditions, acceptance criteria and evaluation procedure when comparing runs. A factory may choose its own implementation, tools and workflow.

## Intent structure

Each Markdown file contains six sections:

- Intent ID
- Title
- Business objective
- Functional requirements
- Acceptance criteria
- Dependencies

The requirements describe observable product behavior and desired outcomes, not implementation instructions.

## Product constraints

- Frontend-only web application.
- No backend or server-side business logic.
- No authentication, user accounts or collaboration.
- No external service dependencies at runtime.
- Local data persistence is allowed.
- No prescribed language, framework, storage mechanism or technical architecture.
- Do not anticipate future intents or introduce unrelated features.
- Preserve previously accepted behavior unless explicitly superseded by a new intent.
- Preserve existing locally saved task data once persistence is introduced.

These constraints apply to the reference application, not to the factory's execution environment or its delivery tooling.

## Evaluation dimensions

| Dimension | Suggested observations |
| --- | --- |
| Functional correctness | Acceptance criteria passed per intent |
| Regression prevention | Previously accepted behavior still working |
| Delivery time | Elapsed time per intent, including retries, and total elapsed time |
| Execution cost | Agent/model usage and compute or tooling costs, where measurable |
| Human intervention | Number, type and reason for human actions |
| Visual quality | Observable design requirements and consistent visual assessment |
| Product evolution | Data preservation, feature interactions and successful incremental delivery |

Record failed or incomplete intents as well as successful ones. Keep subjective visual assessments separate from objectively verifiable acceptance criteria. Report the evaluation procedure and cost assumptions alongside results.

## Scope

The benchmark specifies business intents and acceptance criteria. It does not prescribe the software factory's lifecycle, agent roles, testing approach, governance policies or deployment strategy. It also does not provide an automated acceptance-test suite or a standardized scoring harness.

The reference product should remain intentionally simple; the main subject of evaluation is the autonomous delivery process itself.
