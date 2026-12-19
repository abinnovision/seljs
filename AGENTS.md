# seljs - Development Guide

SEL (Solidity Expression Language) queries EVM smart contracts with [CEL](https://cel.dev/) expressions. User docs live in `README.md` and the package READMEs.

Issues for this repository live in the Linear team **abi software** (`ABIS`), with the label `Area › abinnovision/seljs`.

## Toolchain

`.config/mise.toml` is the only toolchain version pin. Yarn's version comes from `packageManager` in `package.json`. `mise run setup-dev` installs the dependencies and the git hooks.

[hk](https://hk.jdx.dev/) runs the git hooks (`.config/hk.pkl`): formatters and linters on pre-commit, conventional commit format on commit-msg. When a hook fails, fix the cause instead of skipping it.

## Packages

Yarn 4 monorepo with Turbo orchestration. Published packages are under the `@seljs` scope and build with tsdown. Names in parentheses are used for `turbo --filter`:

- `packages/sel-runtime` (`@seljs/runtime`) - expression evaluation, contract execution, multicall batching.
- `packages/sel-env` (`@seljs/env`) - schema builder for contracts and context.
- `packages/sel-checker` (`@seljs/checker`) - parse, type-check and infer types of expressions.
- `packages/sel-schema` (`@seljs/schema`) - schema types and the JSON schema for editor integrations.
- `packages/sel-types` (`@seljs/types`) - Solidity and CEL type system and conversions.
- `packages/sel-common` (`@seljs/common`) - shared utilities and error base classes.
- `packages/sel-cel-lezer` (`@seljs/cel-lezer`) - Lezer grammar for CEL; the parser is generated from `src/cel.grammar`.
- `packages/sel-editor` (`@seljs/editor`) and `packages/sel-editor-react` (`@seljs/editor-react`) - CodeMirror language support and its React component.
- `packages/fixtures` (`@seljs-internal/fixtures`), `packages/e2e` (`@seljs/e2e`) and `packages/tsconfig` (`@seljs-internal/tsconfig`) - private test fixtures, E2E tests and shared TypeScript configs.

## Commands

```bash
yarn build              # Build all packages
yarn check              # Format, lint and typecheck (read-only)
yarn fix                # Fix formatting and linting
yarn test-unit          # Build, then run the unit tests
yarn test-e2e           # Build, then run the E2E tests (needs an RPC, see docker-compose.yml)
```

## Commits and releases

Commits and pull request titles follow [Conventional Commits](https://www.conventionalcommits.org/). tallyrelease (`tallyrelease.yaml`) releases all published packages together with one version.
