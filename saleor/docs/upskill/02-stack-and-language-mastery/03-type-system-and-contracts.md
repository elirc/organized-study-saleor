# Type System And Contracts

## Contracts In This Repo

| Contract type | Where defined |
| --- | --- |
| GraphQL schema contract | [saleor/graphql/api.py](../../saleor/graphql/api.py#L92-L145) and per-domain `schema.py` |
| Django model contract | e.g. [saleor/product/models.py](../../saleor/product/models.py#L174-L245) |
| Permission contract | [saleor/graphql/core/fields.py](../../saleor/graphql/core/fields.py#L43-L65), [saleor/graphql/decorators.py](../../saleor/graphql/decorators.py#L70-L114) |
| Async payload contract | webhook subscription payload generation in [saleor/webhook/transport/asynchronous/transport.py](../../saleor/webhook/transport/asynchronous/transport.py#L123-L147) |

## Python Typing Here

Saleor uses modern type hints, but not everywhere. Examples:

- typed context managers in [saleor/core/tracing.py](../../saleor/core/tracing.py#L10-L16)
- typed generics in dataloaders like [saleor/graphql/product/dataloaders/products.py](../../saleor/graphql/product/dataloaders/products.py#L30-L36)

What juniors should know:

- Type hints improve editor help and review clarity.
- Runtime enforcement is still selective unless code explicitly validates.

## Sharp Edges

- `cleaned_input` dictionaries can temporarily weaken type clarity.
- Legacy/deprecated compatibility paths can blur contract expectations.

## Drill

Open [saleor/graphql/product/mutations/product/product_create.py](../../saleor/graphql/product/mutations/product/product_create.py#L123-L201) and list:

1. GraphQL contract
2. internal cleaned-input contract
3. persisted model contract
4. event contract

