# Security Checklist

## Repo-Specific Risk Areas

| Risk | Anchor | What to check |
| --- | --- | --- |
| Authorization gaps | [saleor/graphql/core/fields.py](../../saleor/graphql/core/fields.py#L43-L65) | sensitive fields use permission-aware wrappers |
| JWT misuse | [saleor/core/auth_backend.py](../../saleor/core/auth_backend.py#L125-L170) | token type, revocation key, inactive users |
| Refresh token cookie config | [saleor/core/middleware.py](../../saleor/core/middleware.py#L31-L38) | `httponly`, `secure`, `samesite` |
| Query abuse | [saleor/graphql/views.py](../../saleor/graphql/views.py#L429-L451) | complexity and batch limits |
| External manifest/webhook URLs | [saleor/graphql/app/mutations/app_install.py](../../saleor/graphql/app/mutations/app_install.py#L63-L76) | input validation and safe fetching |
| Private metadata exposure | [saleor/graphql/checkout/mutations/checkout_create.py](../../saleor/graphql/checkout/mutations/checkout_create.py#L353-L367) | explicit permission checks |

## Pre-Merge Checklist

- Did I add or expose any field without matching permission enforcement?
- Did I change token, cookie, or auth behavior?
- Did I add network calls to a synchronous request path?
- Did I weaken validation on URLs, manifests, or webhook input?
- Did I introduce a cross-channel or cross-user data access path?

