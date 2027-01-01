# Catalog Template Instructions

- Keep `recipes/` empty in this template repository; reusable synthetic samples belong under `examples/`.
- Do not add GitHub Actions workflows or automated deployment triggers; user catalogs created from this template default to zero CI.
- All examples and fixtures must be 100% synthetic. Never commit real hostnames, domains, IP addresses, credentials, keys, or host runtime locks.
- Verify recipe syntax and security rules with:
  - `keel catalog doctor .`
  - `keel recipe lint . --include-examples`
  - `keel recipe test . --include-examples`
