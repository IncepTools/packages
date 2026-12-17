<div align="center">

<img src="https://raw.githubusercontent.com/IncepTools/brand/main/logo/mark-1024.png#gh-light-mode-only" alt="" width="76">
<img src="https://raw.githubusercontent.com/IncepTools/brand/main/logo/mark-dark-1024.png#gh-dark-mode-only" alt="" width="76">

# IncepTools packages

**A TypeScript monorepo of backend building blocks.**

Shared configuration, reusable packages and runnable examples, managed with
Turborepo and Yarn workspaces.

[![license](https://img.shields.io/github/license/IncepTools/packages?color=0F141A)](LICENSE)
[![npm](https://img.shields.io/npm/v/@inceptools/db.svg?label=%40inceptools%2Fdb)](https://www.npmjs.com/package/@inceptools/db)
[![downloads](https://img.shields.io/npm/dm/@inceptools/db.svg?color=0F141A)](https://www.npmjs.com/package/@inceptools/db)

[Packages](#packages) · [Getting started](#getting-started) · [Layout](#repository-layout) · [Contributing](#contributing)

</div>

---

## Packages

### [`@inceptools/db`](packages/db)

One adapter across MongoDB, SQL (via Sequelize) and Redis, so an application
talks to storage through a single interface instead of three.

- **Unified interface** — the same calls regardless of the engine behind them.
- **Multiple connections** — several databases, of different kinds, at once.
- **Typed** — full TypeScript types with inference, not `any` at the boundary.
- **Migrations** — built in for MongoDB and SQL.
- **Logging** — configurable across every operation.

```sh
npm install @inceptools/db
# or
yarn add @inceptools/db
```

## Getting started

Requires **Node.js 18+** and **Yarn 1.22** (the repository pins
`yarn@1.22.22` via `packageManager`).

```sh
git clone https://github.com/IncepTools/packages.git
cd packages
yarn install
yarn build
```

| Script | What it does |
|---|---|
| `yarn build` | Build every workspace through Turborepo. |
| `yarn dev` | Watch mode across workspaces. |
| `yarn lint` | ESLint over the monorepo. |
| `yarn format` | Prettier write. |
| `yarn publish` | Publish changed packages. |

Turborepo caches by task and input hash, so a second `yarn build` with nothing
changed is close to instant.

## Repository layout

```
packages/
└── db              @inceptools/db — the database adapter
configs/
├── eslint          shared ESLint configuration
└── tsconfig        shared TypeScript configuration
examples/
└── express         a runnable Express integration
```

Workspaces are declared as `packages/*`, `configs/*` and `examples/*`, so a new
directory in any of the three is picked up without further configuration.

## Contributing

Issues and pull requests are welcome. For anything substantial, open an issue
first so we can agree the shape before you write it.

Working on a package:

```sh
yarn install
yarn build          # or: yarn dev, to watch
yarn lint
```

Please keep changes focused, add types rather than widening them, and update
the package's own README alongside the code.

The organization-wide [code of conduct](https://github.com/IncepTools/.github/blob/main/CODE_OF_CONDUCT.md),
[contributing guide](https://github.com/IncepTools/.github/blob/main/CONTRIBUTING.md)
and [security policy](https://github.com/IncepTools/.github/blob/main/SECURITY.md) apply here.

## Security

Please do not open a public issue for a vulnerability — use GitHub's private
vulnerability reporting on this repository. See the
[security policy](https://github.com/IncepTools/.github/blob/main/SECURITY.md).

## License

MIT — see [LICENSE](LICENSE).

---

<div align="center">

<a href="https://github.com/DataDack">
<img src="https://raw.githubusercontent.com/IncepTools/brand/main/sponsor/sponsored-by-datadack-900.png#gh-light-mode-only" alt="Sponsored by DataDack" height="56">
<img src="https://raw.githubusercontent.com/IncepTools/brand/main/sponsor/sponsored-by-datadack-dark-900.png#gh-dark-mode-only" alt="Sponsored by DataDack" height="56">
</a>

<sub>

An <a href="https://github.com/IncepTools">IncepTools</a> project &middot; <a href="https://www.datadack.com">datadack.com</a> &middot; <a href="https://github.com/DataDack">github.com/DataDack</a>

</sub>
</div>
