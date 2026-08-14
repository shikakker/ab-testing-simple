# A/B testing example — completion plan

1. Document the experiment hypothesis, variants and success metric.
2. Verify middleware assignment behavior and persistence semantics.
3. Make variant allocation deterministic for a returning visitor.
4. Document cookie lifetime, scope and privacy implications.
5. Add unit tests for assignment and edge cases.
6. Add integration tests proving each variant route renders correctly.
7. Prevent experiment logic from affecting static assets or unrelated routes.
8. Add observable/debuggable variant metadata for local development without exposing sensitive data.
9. Add lint, type-check and production-build CI.
10. Update README with exact local run steps and a diagram of request -> middleware -> variant flow.

Completion means assignment is deterministic and test-covered, middleware scope is explicit, and the repository works as a clear portfolio-quality demonstration of a real A/B routing pattern.