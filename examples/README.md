# Zero-Account Local Catalog Example

InfraKeel requires **no GitHub account, central registry, or remote Git repository**. Any local directory can serve as a complete recipe catalog:

```sh
mkdir -p /tmp/zero-account-catalog
keel catalog init /tmp/zero-account-catalog
keel recipe init /tmp/zero-account-catalog/recipes/local-app --driver systemd
keel catalog doctor /tmp/zero-account-catalog
keel recipe lint /tmp/zero-account-catalog
keel recipe test /tmp/zero-account-catalog
```

# Independent Catalog Evolution

When you create your own catalog from `keel-catalog-template` (or via `keel catalog init --existing`), your catalog owns its `catalog.toml` and `recipes/` completely:

1. Upgrades to the `keel` CLI binary never mutate your recipe repository on disk.
2. You never need to merge or pull commits from `keel-catalog-template`.
3. If a future `keel` release introduces a new catalog schema version, preview changes non-destructively with `keel catalog migrate . --dry-run` before deciding whether to migrate.
