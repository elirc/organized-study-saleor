# Review Katas

## Kata 1: "Skip Permission Check For Internal Field"
**Author intent:** expose a helpful private field to staff UI.
**Fake diff summary:**
- added a plain `graphene.String` field for private data
**Files this resembles:**
- [saleor/graphql/core/fields.py](../../saleor/graphql/core/fields.py#L43-L65)
**Your task:** Review this PR.
**Expected findings:**
Blocking:
- private field should use permission-aware field enforcement
Important:
- description should mention permission boundary
Optional:
- add targeted test
**Good review comment example:**
> This field looks sensitive. Can we switch it to `PermissionsField` so the schema description and enforcement stay aligned with the rest of the API?

## Kata 2: "Inline Webhook Send Inside Mutation"
**Author intent:** make event delivery immediate.
**Fake diff summary:** direct HTTP call inside mutation save path.
**Files this resembles:** [saleor/app/tasks.py](../../saleor/app/tasks.py#L21-L63)
**Expected findings:** blocking reliability/regression risk.

## Kata 3: "Remove Dirty Flag And Rebuild Search Immediately"
**Author intent:** fresher search.
**Files this resembles:** [saleor/product/search.py](../../saleor/product/search.py#L52-L75)
**Expected findings:** important write-path latency and scalability concerns.

## Kata 4: "Add Query In Loop For Product Listings"
**Author intent:** quick channel display fix.
**Files this resembles:** [saleor/graphql/product/dataloaders/products.py](../../saleor/graphql/product/dataloaders/products.py#L99-L138)
**Expected findings:** important N+1 issue.

## Kata 5: "Trust JWT Signature Only"
**Author intent:** simplify auth code.
**Files this resembles:** [saleor/core/auth_backend.py](../../saleor/core/auth_backend.py#L140-L153)
**Expected findings:** blocking revocation regression.

## Kata 6: "Create App Installation And Ignore Failure Status"
**Author intent:** reduce task code.
**Files this resembles:** [saleor/app/tasks.py](../../saleor/app/tasks.py#L37-L63)
**Expected findings:** important operator visibility loss.

## Kata 7: "Lock Checkout Lines Before Checkout"
**Author intent:** small refactor.
**Files this resembles:** [saleor/checkout/utils.py](../../saleor/checkout/utils.py#L200-L216)
**Expected findings:** blocking deadlock risk.

## Kata 8: "Expose Private Metadata Without Permission Gate"
**Author intent:** help internal tooling.
**Files this resembles:** [saleor/graphql/checkout/mutations/checkout_create.py](../../saleor/graphql/checkout/mutations/checkout_create.py#L353-L367)
**Expected findings:** blocking authorization issue.

