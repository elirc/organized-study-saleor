# Side Effects, Async, And Reliability

## Side Effect Map

- Checkout events: [saleor/checkout/actions.py](../../saleor/checkout/actions.py#L41-L74)
- App install external call: [saleor/app/tasks.py](../../saleor/app/tasks.py#L21-L63)
- Webhook delivery fanout: [saleor/webhook/transport/asynchronous/transport.py](../../saleor/webhook/transport/asynchronous/transport.py#L85-L147)
- Search indexing updates: [saleor/product/search.py](../../saleor/product/search.py#L32-L75)

## Important Concepts

- Idempotency: can a task safely retry?
- Failure visibility: where does error state persist?
- Backpressure: what happens when events pile up?
- Consistency window: when is data intentionally stale?

## Repo-Specific Observations

- `install_app_task` persists failure state on the job row in [saleor/app/tasks.py](../../saleor/app/tasks.py#L37-L63).
- Webhook payload generation shares dataloaders to reduce query load in [saleor/webhook/transport/asynchronous/transport.py](../../saleor/webhook/transport/asynchronous/transport.py#L123-L139).
- Search uses dirty flags instead of immediate recompute in [saleor/product/models.py](../../saleor/product/models.py#L182-L185).

## Possible Risk

The gift card dirty-marking migration task in [saleor/giftcard/migrations/tasks/saleor3_22.py](../../saleor/giftcard/migrations/tasks/saleor3_22.py#L8-L10) is simpler than the stricter lock-and-batch migration guidance in this repo’s top-level instructions. Treat that as "investigate before copying."

