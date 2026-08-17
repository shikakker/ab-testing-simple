# Completion plan

1. Verify provenance/template origin first: this compact Next.js/TypeScript project implements bucket assignment through middleware and dynamic `[bucket]` pages and may derive from a Vercel/example repository. Identify upstream and custom deltas before portfolio claims.
2. Document the actual assignment algorithm in `lib/ab-testing.ts`, `lib/buckets.ts` and `middleware.ts`: source of identity, randomization/hash method, cookie behavior, route rewrite and experiment scope.
3. Test allocation correctness statistically and deterministically where applicable: valid buckets only, approximate configured distribution, stable repeat assignment and no cross-experiment cookie collision.
4. Define privacy behavior. Avoid fingerprinting or unnecessary persistent identifiers; set experiment cookies with appropriate SameSite/Secure/Max-Age attributes and document what analytics data is or is not collected.
5. Handle bots/crawlers, prefetching and cache/CDN behavior deliberately so automated traffic and cached variants do not contaminate experiment assignment or expose the wrong bucket.
6. Add edge-case tests for missing/invalid cookies, unknown bucket routes, direct access to variant URLs, query strings and experiment reset/expiration.
7. Separate experimentation mechanics from presentation pages. Keep `home` and `marketing` variants small and clearly labeled as demonstration content rather than a real measured conversion experiment.
8. Add an optional local/debug indicator that exposes assigned bucket only in development, making verification easy without leaking experiment internals into production UI.
9. Verify the project on a documented supported Next/Node version and add CI for lint/typecheck/build plus unit tests around assignment/middleware behavior.
10. Rewrite README with architecture/request-flow diagram, cookie and caching model, local verification steps, limitations and upstream attribution. Do not claim statistically significant business impact because the repository contains mechanics, not evidence of a production experiment dataset.
