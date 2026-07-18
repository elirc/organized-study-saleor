# Testing Strategy

## Test Layers Seen In This Repo

| Layer | Evidence | What it is good for |
| --- | --- | --- |
| Domain/unit-ish tests | `saleor/product/tests/`, `saleor/discount/tests/` | business rules and helpers |
| GraphQL mutation/query tests | `saleor/graphql/*/tests/` | contract and permission behavior |
| Benchmark/query-count tests | [CONTRIBUTING.md](../../CONTRIBUTING.md#L230-L257) | query regression detection |
| E2E tests | [.github/workflows/e2e.yml](../../.github/workflows/e2e.yml#L60-L62) | broad integration confidence |

## Fixtures And Isolation

The root pytest plugin registry in [conftest.py](../../conftest.py#L25-L50) is central. It loads fixtures from many apps so tests can compose realistic data with less mocking.

## What Not To Test

- Django internals
- third-party library behavior
- every field on every mutation response if a smaller assertion proves the contract

