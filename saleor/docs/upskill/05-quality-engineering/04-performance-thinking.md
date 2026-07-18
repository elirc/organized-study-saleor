# Performance Thinking

## Measure First

This repo already treats query count as worth measuring in CI; see [.github/workflows/tests-and-linters.yml](../../.github/workflows/tests-and-linters.yml#L62-L88) and benchmark guidance in [CONTRIBUTING.md](../../CONTRIBUTING.md#L230-L257).

## Performance Domains

- GraphQL request cost
- ORM query count
- search indexing batch size
- webhook fanout query reuse
- worker throughput

## Likely Hotspots

- large checkout mutations: [saleor/graphql/checkout/mutations/checkout_create.py](../../saleor/graphql/checkout/mutations/checkout_create.py#L341-L560)
- product dataloaders and channel listing lookups: [saleor/graphql/product/dataloaders/products.py](../../saleor/graphql/product/dataloaders/products.py#L99-L138)
- webhook payload generation: [saleor/webhook/transport/asynchronous/transport.py](../../saleor/webhook/transport/asynchronous/transport.py#L123-L147)
- search vector rebuilds: [saleor/product/search.py](../../saleor/product/search.py#L52-L75)

## Common Smells

- N+1 ORM loops
- serial network work in request path
- reindexing synchronously during writes
- unbounded batch sizes

