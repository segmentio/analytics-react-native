# Agent instructions

- In-code comments must be a single line, placed next to the specific line it explains. Don't stack several one-line comments back to back - that's a multi-line comment in practice, not several 1-line ones.

## Overview

Segment Analytics client for React Native, a Yarn 4 monorepo. Core lives in `packages/core`
(`@segment/analytics-react-native`), the storage layer in `packages/sovran`, and destination
plugins in `packages/plugins/*`. Shared example and e2e code is in `examples/`.

## Commands

Run from the repo root with Yarn (see `package.json` and `.github/workflows/ci.yml`):

- Install: `yarn install --immutable`
- Lint: `yarn lint`
- Format check: `yarn format:check` (needs `treefmt`, provided by `devbox`)
- Build: `yarn build`
- Typecheck: `yarn typecheck`
- Test: `yarn test`

CI also validates the PR title with commitlint (conventional commits).

## Releasing

See `RELEASING.md`. Releases are automated with multi-semantic-release.
