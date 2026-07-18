# Writing Tests Here

## Recipes

### Happy path

Anchor: [saleor/graphql/checkout/tests/mutations/test_checkout_create.py](../../saleor/graphql/checkout/tests/mutations/test_checkout_create.py#L106-L132)

### Validation failure

Anchor: [saleor/graphql/checkout/tests/mutations/test_checkout_create.py](../../saleor/graphql/checkout/tests/mutations/test_checkout_create.py#L162-L184)

### Permission failure

Look in `saleor/graphql/*/tests/` for `assert_no_permission` usage; import helper from [saleor/graphql/tests/utils](../../saleor/graphql/tests/utils.py) if needed.

### Async side effect

Anchor: [saleor/graphql/checkout/tests/mutations/test_checkout_create.py](../../saleor/graphql/checkout/tests/mutations/test_checkout_create.py#L72-L104)

### Migration/schema behavior

Use targeted migration tests or inspect migration task modules such as [saleor/giftcard/migrations/tasks/saleor3_22.py](../../saleor/giftcard/migrations/tasks/saleor3_22.py#L8-L10).

## Commands

Inferred from [pyproject.toml](../../pyproject.toml#L156-L161) and [CONTRIBUTING.md](../../CONTRIBUTING.md#L175-L214):

```bash
uv run pytest --reuse-db saleor/graphql/checkout/tests/mutations/test_checkout_create.py -n0
uv run pytest --reuse-db saleor/graphql/app/tests/mutations/test_app_install.py -n0
```

