# Neo4j fork

This is the Neo4j fork of [booqoffsky/neo4j-python-migrations](https://github.com/booqoffsky/neo4j-python-migrations),
used by `components/console-neostore` in `neo-technology/neo4j-cloud`.

`main` mirrors upstream. Our changes live on the `neo4j-patches` branch, pinned by console-neostore
at a commit SHA through a `[tool.uv.sources]` git dependency.

## Changes

- `Executor.migrate` calls `on_apply` **after** the migration transaction commits and its record is
  written, so a callback firing means the migration is actually applied. Upstream calls it inside the
  transaction, before commit.

## Syncing with upstream

```bash
git fetch origin
git checkout main && git merge --ff-only origin/main && git push origin main
git checkout neo4j-patches && git rebase main && git push --force-with-lease origin neo4j-patches
```

Then bump the pinned `rev` in `components/console-neostore/pyproject.toml`.
