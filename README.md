<div align="center">

<a href="https://cinagroup.com">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./public/brand/cinagroup-horizontal-white.png" />
    <source media="(prefers-color-scheme: light)" srcset="./public/brand/cinagroup-horizontal.png" />
    <img src="./public/brand/cinagroup-horizontal.png" alt="海内集团 CinaGroup" width="416" />
  </picture>
</a>

# CinaGroup · 海内集团

**Agent workspaces, model gateways, reusable skills, and edge infrastructure.**

Building practical tools with clear access boundaries, observable behavior, and reviewable results.

[Website](https://cinagroup.com) · [中文官网](https://cinagroup.com/zh/) · [GitHub](https://github.com/cinagroup) · [Contact](https://cinagroup.com/contact/)

</div>

## Focus

- **AI and agents** — workspaces, model access, routing, and reusable task capabilities.
- **Cloudflare and the edge** — Workers, D1, R2, and infrastructure that teams can operate and inspect.
- **Backend engineering** — Rust, TypeScript, Go, and developer tools.
- **Web3 experiments** — Solidity and NFT workflows with explicit testnet boundaries.

> 海内存知己，天涯若比邻。 — A bosom friend afar brings a distant land near.

## Projects

| Project       | Scope                                                                                                 | Links                                                                                               |
| ------------- | ----------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| **CinaSeek**  | Early-access agent workspace combining agent chat, private Gadgets, and scoped Gatekeepers.           | [Overview](https://cinagroup.com/cinaseek/) · [Repository](https://github.com/cinagroup/cinaseek)   |
| **CinaToken** | Open-source, self-hosted model gateway for credentials, routing, usage policies, and cost boundaries. | [Overview](https://cinagroup.com/cinatoken/) · [Repository](https://github.com/cinagroup/cinatoken) |
| **CinaSkill** | A `SKILL.md` capability format for packaging task instructions and supporting resources.              | [Overview](https://cinagroup.com/cinaskill/)                                                        |
| **CinaChain** | NFT gallery and mint-flow beta on the **Base Sepolia testnet**.                                       | [Overview](https://cinagroup.com/cinachain/)                                                        |

Project scope and supporting evidence are documented on the linked product pages. See the [public evidence policy](https://cinagroup.com/work/) for how claims and case studies are reviewed.

## Website repository

This repository also powers **[cinagroup.com](https://cinagroup.com)**. It contains the multilingual website, EmDash CMS integration, contact API, content governance checks, and deployment tooling.

<details>
<summary><strong>Development, architecture, commands, and deployment</strong></summary>

### Architecture

| Layer          | Implementation                                                               |
| -------------- | ---------------------------------------------------------------------------- |
| Frontend       | Astro 6, TypeScript, Tailwind CSS 3, and React 19 components                 |
| Content        | EmDash CMS, published page revisions, and preserved Markdown archives        |
| Runtime        | Astro server output on Cloudflare Workers                                    |
| Storage        | D1 for CMS and contact submissions; R2 for media; KV for production sessions |
| Administration | CinaAuth through Cloudflare Access                                           |
| Contact form   | Turnstile verification and D1 persistence                                    |
| Locales        | English, 简体中文, 日本語, 한국어, Русский, Español, Português, Français     |

English uses the root path; other locales use prefixes such as `/zh/` and `/ja/`. Article availability depends on its publication state and available translations.

### Quick start

Use **Node.js 24.19 or newer within the 24.x line** to match the CI runtime family, and an installation that includes npm. The full supported Node.js range is `^22.22.2 || ^24.15.0 || >=26.0.0`, as declared in [package.json](./package.json).

```bash
git clone https://github.com/cinagroup/cinagroup.git
cd cinagroup
npm ci
npm run dev
```

Astro serves the development site at `http://localhost:4321` by default; use the address printed in the terminal if the port is occupied.

Public pages retain code-defined fallback copy when CMS content is missing or unavailable. Local development does not configure a remote CMS administrator or a working contact submission flow. For an intentional local contact integration test, follow the dummy-key and localhost setup in [contact submissions](./docs/contact-submissions.md#turnstile-verification-policy).

### Common commands

Run commands from the repository root after installing dependencies.

| Command                         | Purpose                                                                       |
| ------------------------------- | ----------------------------------------------------------------------------- |
| `npm run dev`                   | Start the Astro development server.                                           |
| `npm run build`                 | Clean `dist/` and build the preview-target Worker and assets.                 |
| `npm run check`                 | Run Astro diagnostics, ESLint, and Prettier checks.                           |
| `npm run check:cloudflare`      | Check generated Cloudflare binding types and TypeScript.                      |
| `npm run test:contact`          | Test contact validation, persistence behavior, and migrations.                |
| `npm run test:blog-i18n`        | Test multilingual blog routes and archive behavior.                           |
| `npm run test:emdash`           | Test CMS, authentication, public responses, and site presentation.            |
| `npm run validate:site-content` | Validate the native website seed and local media.                             |
| `npm run audit:source`          | Audit source content, fact-check records, public evidence, and locale routes. |

To create and inspect a production-target build locally:

```bash
EMDASH_BUILD_TARGET=production npm run build
node scripts/emdash-production.mjs verify-build
```

The environment-variable syntax above is for Bash-compatible shells. A build generates local artifacts; deployment is a separate operation.

Built-content audits use a rendered copy of the compiled production Worker's public responses. After the production build, generate that copy before running the audits:

```bash
node scripts/render-production-audit.mjs
npm run audit:evidence
npm run audit:content
npm run audit:blog
npm run audit:build
```

### Directory guide

```text
.
├── src/
│   ├── components/           # Shared UI and localized page components
│   ├── pages/                # Public pages, locale routes, feeds, and API endpoints
│   ├── emdash/               # CMS integration, access control, and publishing rules
│   ├── content/blog/         # Localized Markdown articles
│   ├── data/post/            # Legacy posts and automated briefing archives
│   ├── data/site/            # Code-defined fallback page copy
│   ├── i18n/                 # Locale routing and translation utilities
│   └── worker.ts             # Cloudflare Worker entry point
├── public/                   # Static assets, brand files, redirects, and headers
├── seed/                     # CMS model, page, menu, and presentation seeds
├── migrations/               # Contact database migrations
├── scripts/                  # Audits, content preparation, backups, and deployment tools
├── tests/                    # Node.js test suites
├── docs/                     # Editorial, CMS, and operations runbooks
├── vendor/                   # Theme integrations and upstream attribution
├── astro.config.ts           # Astro integrations and build-target selection
├── wrangler.jsonc            # Isolated preview Worker resources
└── wrangler.production.jsonc # Production Worker resources
```

### Content and deployment

Website copy, menus, and presentation settings are managed through native EmDash settings and published entries, with source defaults as fallbacks. Use the [website content guide](./docs/emdash-site-content.md) to find the correct collection and locale. Article publication and archive handling follow the [content governance policy](./docs/content-governance.md).

Production runs on **Cloudflare Workers**. The former Pages project is retained as a rollback origin. Preview and production use separate CMS databases and media buckets; build-target selection is configured in [astro.config.ts](./astro.config.ts).

Code deployment uses [GitHub Actions](./.github/workflows/deploy.yml). Pull requests and ordinary pushes to `main` run validation. Production operations are selected through manual workflow dispatch. The workflow also contains a narrowly scoped automatic deployment exception for pushes changing only automated briefing files and their archive manifest; see its path checks for the exact rule.

Follow the [production runbook](./docs/emdash-production.md) for deployment, content initialization, domain cutover, and rollback. Runtime secrets belong in Cloudflare bindings or ignored local `.dev.vars` files. Preserve the CMS encryption key with its database backups.

### Documentation

| Guide                                                   | Use it for                                                                                                      |
| ------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| [Production deployment](./docs/emdash-production.md)    | Release operations, resource isolation, acceptance, and rollback.                                               |
| [Website content](./docs/emdash-site-content.md)        | Editing published pages, menus, settings, and presentation.                                                     |
| [CinaAuth and Access](./docs/emdash-cinaauth-access.md) | Administrator authentication and access boundaries.                                                             |
| [Preview and migration](./docs/emdash-migration.md)     | Isolated preview resources and migration history.                                                               |
| [Content governance](./docs/content-governance.md)      | Editorial review, verification, and archive rules.                                                              |
| [Contact submissions](./docs/contact-submissions.md)    | Turnstile, D1 migrations, notifications, and retention; use the production runbook for current Worker bindings. |
| [Brand assets](./docs/cinabrand.md)                     | Logo usage and brand references.                                                                                |

### Contributing

Open an issue or pull request with the problem, proposed change, and relevant validation. For code changes, run the checks and test suites that cover the affected behavior. For content changes, follow the editorial policy and run the relevant source audits. Use `npm run check:prettier` to check formatting; `npm run fix` rewrites files across the repository.

### License and attribution

The repository includes an [MIT license](./LICENSE.md) with the original onWidget attribution. See [vendor/README.md](./vendor/README.md) and the applicable vendored licenses for upstream theme sources.

</details>

<details>
<summary><strong>GitHub activity</strong></summary>

<div align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=cinagroup&theme=tokyonight" alt="CinaGroup GitHub contribution overview" width="98%" loading="lazy" />
</div>

</details>
