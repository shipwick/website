# shipwick.com

The website and documentation of [Shipwick](https://github.com/shipwick/shipwick),
built with [VitePress](https://vitepress.dev) and served by Cloudflare Pages.

## Running it

You need the Node version that [.node-version](.node-version) names. It no
longer brings corepack, which fetches the Yarn that `package.json` pins:

```bash
npm install -g corepack && corepack enable    # once
yarn install
yarn dev          # http://localhost:5173
yarn build        # → src/.vitepress/dist; fails on dead links
yarn preview      # serves what was built
```

## Layout

| Path | |
|---|---|
| `src/index.md` | The home page |
| `src/docs/` | The documentation: `getting-started/`, `concepts/`, `tasks/`, `reference/` |
| `src/.vitepress/config.ts` | Navigation, sidebar, site metadata |
| `src/.vitepress/theme/` | The default theme with Shipwick's colors and the home page's styles |
| `src/public/` | Copied as is: icons, images, and Cloudflare's `_headers`, `_redirects` and `_routes.json` |
| `functions/_middleware.js` | `get.shipwick.com` ([below](#getshipwickcom)) |

A new page needs an entry in the sidebar in `config.ts`. After a release of
Shipwick, the `version` at the top of that file moves to it.

## Writing

The documentation describes what the released version does. The code and the
`README.md` and `docs/` of the main repository are the authority: a command,
flag, default or number that cannot be found there does not belong here.
Plain language, second person, present tense; no marketing.

## get.shipwick.com

`curl -fsSL https://get.shipwick.com | sh` must receive the installer, not a web
page, and `irm https://get.shipwick.com/windows | iex` the Windows installer of
the CLI. `get.shipwick.com` is a custom domain of the same Pages project as the
site; there, `functions/_middleware.js` redirects `/` to `scripts/install.sh`
on `main` of the main repository and `/windows` to `scripts/install.ps1`. A
browser is sent to the installation guide instead. The installers are never
copied here. `_routes.json` limits the function to `/` and `/windows`, so that
ordinary page views do not invoke it.

## Deployment

Cloudflare Pages, connected to this repository:

| Setting | Value |
|---|---|
| Framework preset | VitePress |
| Build command | `yarn build` |
| Build output directory | `src/.vitepress/dist` |
| Node.js | from `.node-version` |
| Custom domains | `shipwick.com`, `get.shipwick.com` |

Every push to `main` is deployed; pull requests get preview URLs. The *CI*
workflow runs the same build on both, so that a pull request with a dead link fails
before it is merged.

## Problems

A mistake in the documentation belongs in this repository's issues; a problem
with Shipwick itself, in
[shipwick/shipwick](https://github.com/shipwick/shipwick/issues).

## Security

Report vulnerabilities privately, as the
[security policy](https://github.com/shipwick/.github/blob/main/SECURITY.md)
describes. That includes what `get.shipwick.com` answers.

## License

[Apache License 2.0](LICENSE).
