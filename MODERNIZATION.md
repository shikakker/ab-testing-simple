# A/B Testing — Engineering Roadmap

The repository contains a Next.js/TypeScript implementation with middleware, which makes it a useful small experiment for demonstrating experimentation infrastructure if the behavior is documented and tested precisely.

## 10 tasks

1. Document the experiment assignment algorithm in `middleware.ts`, including variant split and persistence behavior.
2. Define the experiment unit explicitly: visitor, browser, session or request, and make that choice consistent in code/docs.
3. Ensure assignment is stable across navigation and refreshes and does not accidentally re-randomize users.
4. Add tests for deterministic assignment boundaries, cookies/headers and variant routing.
5. Define exposure tracking separately from conversion tracking so experiment metrics are interpretable.
6. Add a minimal example conversion event and document how it would be joined to variant assignment without collecting unnecessary personal data.
7. Handle bots, preview deployments and internal traffic so they do not contaminate experiment data.
8. Add CI for lint, type-check, tests and production build.
9. Document statistical limitations: this repository demonstrates assignment/instrumentation, not automatic proof of significance or causality.
10. Create a portfolio case explaining experimentation architecture, edge middleware trade-offs and privacy considerations using only implemented behavior.

## Portfolio value

This can be a compact, credible Product Engineer artifact because it connects product experimentation with implementation detail. Keep claims narrow: assignment and instrumentation are different from a complete experimentation analytics platform.