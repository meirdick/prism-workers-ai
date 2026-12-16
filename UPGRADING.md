# Upgrading

## 0.4.x → 0.5.0

0.5.0 requires `prism-php/prism: ^0.103`. Prism 0.101 dropped Laravel 11, so 0.5.0 does not install on Laravel 11.

`Prism::text()->using('workers-ai', ...)`, structured output, embeddings, and streaming stay the API.

The `agent()` bridge is not coming back in this package. laravel/ai 1.x removed `PrismGateway`, which the bridge extended. For `agent()` on laravel/ai 1.x, install `meirdick/laravel-cf-workersai`.

If both packages are installed, this package logs one warning and does not register an agent driver. Prism calls keep working.

## 0.3.x → 0.4.x

No manual migration steps. All changes are additive (reasoning extraction, session affinity, prefix-cache metrics, `workersai` alias, default retry).
