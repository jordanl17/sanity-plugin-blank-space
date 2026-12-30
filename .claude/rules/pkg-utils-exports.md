---
paths:
  - 'packages/*/package.json'
  - 'packages/*/package.config.ts'
---

# Package Exports & Build

Each publishable package's exports map requires: `source`, `default`, and `./package.json`. Packages are ESM only: no `require` condition, `main` or `module`. `pkg-utils build` rewrites the map to this shape.

- `source` - raw TypeScript entry for local dev
- `default` - ESM build output

Also required: `sideEffects: false` and `publishConfig.exports` (mirrors `exports` without `source`).

## Build tools

- **`sanity-plugin-blank-space`**: Built with `pkg-utils build --strict --check --clean`. `--strict` runs api-extractor, which requires `browserslist` and `package.config.ts`.
