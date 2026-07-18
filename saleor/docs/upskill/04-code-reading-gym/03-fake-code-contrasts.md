# Fake Code Contrasts

## 1. Coupling API Shape To DB Shape

```python
# Illustrative fake code: not from this repo.
product.attributes = input["attributes"]
product.save()
```

Better shape: clean and normalize input first like [saleor/graphql/product/mutations/product/product_create.py](../../saleor/graphql/product/mutations/product/product_create.py#L153-L167).

## 2. Missing Permission Filter

```python
# Illustrative fake code: not from this repo.
def resolve_private_note(root, info):
    return root.note
```

Better shape: use `PermissionsField` like [saleor/graphql/core/fields.py](../../saleor/graphql/core/fields.py#L43-L65).

## 3. N+1 Query Loop

```python
# Illustrative fake code: not from this repo.
for product in products:
    print(product.channel_listings.first())
```

Better shape: dataloader batching like [saleor/graphql/product/dataloaders/products.py](../../saleor/graphql/product/dataloaders/products.py#L99-L138).

## 4. Side Effects In Unreliable Place

```python
# Illustrative fake code: not from this repo.
def mutate(...):
    requests.post(webhook_url, payload)
    save_model()
```

Better shape: persist state, then queue work as in [saleor/app/tasks.py](../../saleor/app/tasks.py#L21-L63).

## 5. Swallowing Errors

```python
# Illustrative fake code: not from this repo.
try:
    install()
except Exception:
    pass
```

Better shape: persist failure status/messages like [saleor/app/tasks.py](../../saleor/app/tasks.py#L37-L63).

## 6. Casual Public Contract Change

```python
# Illustrative fake code: not from this repo.
description = "Field"
```

Better shape: follow versioned GraphQL descriptions like [saleor/graphql/checkout/mutations/checkout_create.py](../../saleor/graphql/checkout/mutations/checkout_create.py#L145-L205).

## 7. Unsafe Concurrent Update

```python
# Illustrative fake code: not from this repo.
checkout.quantity += 1
checkout.save()
```

Better shape: lock or use atomic DB operations depending on the case; checkout line mutation path shows row locking in [saleor/checkout/utils.py](../../saleor/checkout/utils.py#L200-L216).

## 8. Doing Expensive Reindex Inline

```python
# Illustrative fake code: not from this repo.
product.rebuild_search_vector()
product.save()
```

Better shape: mark dirty on write path, rebuild later as in [saleor/graphql/product/mutations/product/product_create.py](../../saleor/graphql/product/mutations/product/product_create.py#L170-L177) and [saleor/product/search.py](../../saleor/product/search.py#L52-L75).

