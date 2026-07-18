# Risk Register

| Risk | Evidence | File anchors | Impact | Likelihood | Suggested test | Suggested fix | Confidence |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Checkout flow change accidentally breaks lock order | explicit lock-order comment | [saleor/checkout/utils.py](../../saleor/checkout/utils.py#L200-L216) | High | Medium | concurrent checkout edit tests | preserve/helperize lock order | High |
| Permission leak on sensitive GraphQL field | permission system is wrapper/decorator based | [saleor/graphql/core/fields.py](../../saleor/graphql/core/fields.py#L43-L65) | High | Medium | field access tests | use `PermissionsField` consistently | High |
| Stale search after write | dirty flag + deferred rebuild | [saleor/product/models.py](../../saleor/product/models.py#L182-L185), [saleor/product/search.py](../../saleor/product/search.py#L52-L75) | Medium | Medium | write-then-reindex tests | ensure dirty marking and jobs run | High |
| Replica read confusion after write | primary/replica config | [saleor/settings.py](../../saleor/settings.py#L123-L153) | Medium | Medium | targeted stale-read tests | contributor docs / explicit writer contexts | Medium |
| App install failures hard to triage if message mapping regresses | async job state mapping | [saleor/app/tasks.py](../../saleor/app/tasks.py#L37-L63) | Medium | Medium | failure-state tests | preserve message/status persistence | High |
| Gift card migration task copied without safer batching pattern | simple task example | [saleor/giftcard/migrations/tasks/saleor3_22.py](../../saleor/giftcard/migrations/tasks/saleor3_22.py#L8-L10) | Medium | Low | migration-task tests | document safer reference | Medium |

