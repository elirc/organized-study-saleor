# Senior Build Projects

## Project 1: Checkout Mutation Decomposition RFC And Refactor
Problem statement: checkout creation is a high-value, orchestration-heavy path.
Product value: safer future changes and easier debugging.
Likely files: [saleor/graphql/checkout/mutations/checkout_create.py](../../saleor/graphql/checkout/mutations/checkout_create.py#L211-L560), checkout helpers.
Migration plan: no schema migration; preserve API contract.
Test plan: mutation regression tests plus permission and concurrency-focused coverage.
Security plan: verify metadata and app/staff permission behavior unchanged.
Performance plan: no extra queries, preserve lock order.
Rollout/rollback: small helper extraction commits.

## Project 2: Standardize Search Dirty-Migration Pattern
Problem statement: contributors need one safest reference pattern.
Likely files: migration task examples and contributor docs.
Open question: which existing migrations should be updated vs just documented?

## Project 3: Webhook Delivery Debuggability Improvement
Problem statement: async integration failures are expensive to triage.
Likely files: webhook observability and transport modules.
Security plan: avoid leaking secrets into logs.

## Project 4: Auth Boundary Review And Hardening Pass
Problem statement: token flows are critical and easy to regress.
Likely files: [saleor/core/auth_backend.py](../../saleor/core/auth_backend.py#L125-L170), [saleor/core/middleware.py](../../saleor/core/middleware.py#L18-L39), account auth mutations.

## Project 5: GraphQL Query-Cost Contributor Experience Upgrade
Problem statement: it is easy to add expensive fields accidentally.
Likely files: query-cost docs, schema contributor guidance, maybe tests.

