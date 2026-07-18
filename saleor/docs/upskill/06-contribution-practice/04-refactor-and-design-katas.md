# Refactor And Design Katas

## Kata 1: Identify A Boundary Leak
Use checkout creation and propose what should stay in mutation orchestration vs helper modules.
Self-grade: strong answer preserves permissions and transaction boundaries.

## Kata 2: Propose An Outbox/Eventing Change
Use webhook delivery and discuss when delivery persistence is enough vs when an outbox would help.
Self-grade: strong answer discusses retries and duplication.

## Kata 3: Split A Large Module
Target: [saleor/graphql/checkout/mutations/checkout_create.py](../../saleor/graphql/checkout/mutations/checkout_create.py#L211-L560)
Self-grade: strong answer names seams by invariant, not by arbitrary line count.

## Kata 4: Improve Type Safety
Target: a cleaned-input-heavy mutation.
Self-grade: strong answer avoids overengineering while clarifying contracts.

## Kata 5: Design A Migration
Target: future search indexing change.
Self-grade: strong answer includes post-migrate trigger, batching, rollback, and test plan.

## Kata 6: Reduce N+1
Target: a GraphQL list field that could use a dataloader.
Self-grade: strong answer explains cache scope and evidence gathering.

## Kata 7: Review A Flawed PR
Use [04-review-katas.md](../04-code-reading-gym/04-review-katas.md).
Self-grade: strong answer separates blocking issues from style nits.

