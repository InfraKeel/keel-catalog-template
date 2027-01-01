# keel-catalog-template

English · [简体中文](README.zh-CN.md) · [Apache-2.0](LICENSE)

Starter template for maintaining a standalone catalog of reusable application deployment recipes for [InfraKeel](https://github.com/InfraKeel/InfraKeel) (`keel`).

This template provides an opinionated starting layout, author guidelines, and three synthetic reference examples. It is **not** a centralized app store: once you initialize or copy a catalog, your repository evolves independently without needing to pull or sync upstream template commits, and contains **zero CI workflows** by default.

## Layout

- `catalog.toml` — Catalog identity and schema declaration (`keel.catalog.v1`).
- `recipes/` — Empty directory for your own reusable application recipes (`recipes/<id>/recipe.toml`).
- `examples/` — Three synthetic reference recipes (`compose-web`, `systemd-daemon`, `apt-package`) plus walkthroughs for zero-account local directories and independent catalog evolution. Examples are excluded from active installation lists by default (`include_examples = false`).

## First-Use Paths

### Path A: Zero-Account Local Directory (No GitHub Required)

```sh
mkdir my-local-catalog
keel catalog init ./my-local-catalog
keel recipe init ./my-local-catalog/recipes/my-service --driver systemd
keel catalog doctor ./my-local-catalog
keel recipe lint ./my-local-catalog
keel recipe test ./my-local-catalog
```

### Path B: Independent Evolution from This Template

```sh
gh repo create <owner>/<catalog-repo> --template InfraKeel/keel-catalog-template --private --clone
cd <catalog-repo>
# Edit `catalog_id` and `title` in catalog.toml, then add recipes under `recipes/<id>/recipe.toml`.
keel catalog doctor .
keel schema export --out-dir ./schemas
```

### Offline Packaging & Air-Gapped Target Path

```sh
# On a workstation with your catalog checkout:
keel bundle pack --catalog . --recipe <recipe-id> --out ./<recipe-id>.keel.tar.gz
keel bundle verify ./<recipe-id>.keel.tar.gz

# Copy `<recipe-id>.keel.tar.gz` and the `keel` binary to an offline Ubuntu 24.04 target:
keel bundle install ./<recipe-id>.keel.tar.gz --json
```

## Recipe Authoring Contract

- Keep recipes host-agnostic: declare artifact sources, typed `inputs`, native file templates, persistent data boundaries, declarative health checks (`http`, `tcp`, `systemd_unit`, `file_exists`), and rollback tiers (`reversible`, `group_restore_only`, `forward_fix_only`).
- Do **not** store host-specific IP addresses, live domain names, secrets, decryption keys, or `host.lock` files in a recipe catalog. Host-specific parameters belong in `/etc/keel/host.toml` on the target host or in off-host encrypted backups.
- Shell scripts, implicit network execution, template loops, command health probes, and privilege escalation hooks are intentionally excluded from recipe v1.

