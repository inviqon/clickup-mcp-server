---
paths:
  - "src/tools/**"
  - "src/format/**"
  - "src/clickup/**"
---

# Reliability rules for tools

The nine rules from `docs/RELIABILITY.md`, which names the test that enforces
each one. A change that touches a rule keeps or adds its test.

1. Parse every API response with zod; an unexpected shape raises a clear error.
2. Omit a missing value. Never `N/A`, a default or a guess (`omitEmpty`,
   `bulletList` in `src/format/common.ts`).
3. Copy ids verbatim from API responses; never construct one.
4. Surface ambiguity: return every candidate, never silently pick the first.
5. An empty result says so and names the filter that produced it.
6. Errors never look like empty results: 401, 403, 404 and 429 each get a
   distinct message with a concrete next step.
7. Echo resolved dates in ISO form with the offset.
8. Announce truncation and say how to get the rest.
9. Every input schema is strict: an unknown argument fails.
