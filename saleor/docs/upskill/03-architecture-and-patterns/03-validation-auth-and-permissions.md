# Validation, Auth, And Permissions

## Validation Layers

| Layer | Example |
| --- | --- |
| Input parsing | [saleor/graphql/views.py](../../saleor/graphql/views.py#L172-L219) |
| GraphQL mutation cleaning | [saleor/graphql/product/mutations/product/product_create.py](../../saleor/graphql/product/mutations/product/product_create.py#L139-L150) |
| Domain checks | [saleor/graphql/checkout/mutations/checkout_create.py](../../saleor/graphql/checkout/mutations/checkout_create.py#L251-L295) |
| Model/DB constraints | e.g. unique slugs in [saleor/product/models.py](../../saleor/product/models.py#L179-L180) |

## Authentication

- JWT request loading: [saleor/core/auth_backend.py](../../saleor/core/auth_backend.py#L125-L170)
- Refresh token cookie handling: [saleor/core/middleware.py](../../saleor/core/middleware.py#L18-L39)

## Authorization

- Field-level permissions: [saleor/graphql/core/fields.py](../../saleor/graphql/core/fields.py#L43-L65)
- Decorator-based permissions: [saleor/graphql/decorators.py](../../saleor/graphql/decorators.py#L70-L114)
- Mutation `Meta.permissions`: [saleor/graphql/product/mutations/product/product_create.py](../../saleor/graphql/product/mutations/product/product_create.py#L129-L138)

## What A Junior Might Miss

- Authentication and authorization are separate.
- Metadata may have different permission rules than the main object action.
- App and staff access paths sometimes differ.

## What A Senior Checks

- Is every sensitive field filtered by permission or ownership?
- Are token revocation semantics preserved?
- Are we leaking private metadata or cross-channel data?

