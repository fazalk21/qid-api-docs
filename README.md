# **_qid_** Cloud API Docs (ReadMe)

Documentation for the **_qid_** Cloud API, structured for [ReadMe](https://docs.readme.com/) bi-directional Git sync.

## Project layout

```
docs/                    # Guides (sidebar categories + pages)
reference/               # OpenAPI spec + API Reference pages
  openapi.yaml
  qid Cloud API/         # Generated endpoint pages (from bi-sync)
```

## Preview locally

```bash
pnpm install
pnpm dev
```

Open **http://localhost:4523** — it hot-reloads when you edit files.

Other commands:

```bash
pnpm lint          # validate frontmatter, links, structure
pnpm lint:fix      # auto-fix what the linter can
pnpm oas:sync      # generate API reference pages from openapi.yaml
pnpm oas:validate  # validate openapi.yaml
```

## Publish to ReadMe

This repo is connected via **Git bi-directional sync**. Push changes to GitHub and ReadMe will sync automatically.

See [ReadMe documentation structure](https://docs.readme.com/main/docs/documentation-structure) and [bi-directional sync](https://docs.readme.com/main/docs/bi-directional-sync).

## Environments

| Environment | API base URL | Guest check-in URL |
| --- | --- | --- |
| Production | `https://api.qidpro.xyz` | `https://collect.oneqid.com/request/:requestId` |
| Staging | `https://staging.qidpro.xyz` | `https://devcollect.oneqid.com/request/:requestId` |
