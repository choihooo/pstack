# pstack (fork)

A standalone fork of [pstack](https://github.com/cursor/plugins/tree/main/pstack) by Lauren Tan ([poteto](https://x.com/poteto)), extracted from [`cursor/plugins`](https://github.com/cursor/plugins) with its commit history.

- `pstack/` — source skills, agents, and docs. See [`pstack/README.md`](./pstack/README.md).
- `harness/pstack/claude-code/` — generated copy that Claude Code installs.
- `scripts/generate-pstack-harness-trees.mjs` — regenerates the harness copy after you edit `pstack/`.

## Install in Claude Code

```
/plugin marketplace add choihooo/pstack
/plugin install pstack@pstack
```

## After editing `pstack/`

```bash
node scripts/generate-pstack-harness-trees.mjs
```

Commit the regenerated `harness/` tree with your change.

## Syncing with upstream

```bash
git clone https://github.com/cursor/plugins.git upstream && cd upstream
git filter-repo --path pstack/ --path harness/pstack/ \
  --path scripts/generate-pstack-harness-trees.mjs --path scripts/check-pstack-docs.mjs
# then fetch this filtered clone into your fork and merge
```

## License

MIT. Copyright (c) 2026 Lauren Tan. See [LICENSE](./LICENSE).
