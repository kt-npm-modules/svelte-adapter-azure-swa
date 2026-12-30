# Changelog

## 3.0.3

### Patch Changes

- a4be023: dependabot: dependency updates for PR #358
- ac78e35: dependabot: dependency updates for PR #361
- 43bd30b: dependabot: dependency updates for PR #365
- 20eea5b: dependabot: dependency updates for PR #366
- abd39ef: dependabot: dependency updates for PR #367

## 3.0.2

### Patch Changes

- 4f91679: dependabot: dependency updates for PR #345
- 5c3d8a0: dependabot: dependency updates for PR #347
- 8ad1f81: dependabot: dependency updates for PR #350
- 5be9e7d: dependabot: dependency updates for PR #352
- ad6a13e: dependabot: dependency updates for PR #355
- e36c3be: dependabot: dependency updates for PR #356

## 3.0.1

### Patch Changes

- 78e8958: dependabot: dependency updates for PR #343

## 3.0.0

### Major Changes

- da817fc: Migrate the adapter to **SvelteKit 3** for Azure Static Web Apps. Adapter 3.x
  supports SvelteKit 3 only; applications remaining on SvelteKit 2 should stay on
  the adapter 2.x line.
  
  ### Breaking changes
  
  - Require `@sveltejs/kit@^3.1.0`, Node.js `>=22.17.0` and the
    `@azure/functions@^4.16.5` peer. The generated Azure SWA API configuration
    targets `node:22` and the Azure Functions v4 Node programming model.
  - Configure the adapter in the SvelteKit 3 Vite plugin, for example
    `sveltekit({ adapter: adapter() })` in `vite.config.ts`, instead of
    `kit.adapter` in `svelte.config.js`.
  - `serverRolldown` receives a deep clone of the server bundling configuration
    and **must explicitly return** a configuration object. Mutating without
    returning now fails the build. Adapter-owned entrypoints/aliases must be
    preserved, and the adapter controls the final output settings.
  - `sentryRewriteSourcesFactory` now accepts a single repository-root path
    (absolute or cwd-relative). Use its returned callback with Sentry's
    `sourcemaps.rewriteSources`. It resolves source paths using Sentry's native
    `context.mapDir`, without output-directory scanning or caching. Replace the
    previous output-directory array and `prefixDir`/`log` options. A Sentry
    build plugin supplying `context.mapDir` is required (tested with Sentry
    SvelteKit 11.8.0).
  
  ### Build and deployment
  
  - Use SvelteKit 3's generated server instance and instrumentation lifecycle
    in the Azure Functions HTTP renderer, with native Node.js Web APIs.
  - Remove the adapter's secondary client rebundling pass. Copy SvelteKit's
    generated client/prerendered output and native client source maps; retain
    Rolldown server bundling with source maps.
  - Update the independent demo and CI coverage for SvelteKit 3, including
    local SWA CLI and deployed Azure E2E tests and Sentry event ingestion.
  
  For installation, prebuilt Azure deployment (including Function dependency
  installation), custom API directory ownership, and the Sentry/PostgreSQL
  workaround, see the updated README.

### Patch Changes

- 30d85c2: dependabot: dependency updates for PR #330
- 3f56bda: dependabot: dependency updates for PR #333

## 2.0.3

### Patch Changes

- e32c87d: chore: update deps
- 58412b7: dependabot: dependency updates for PR #321
- c59a867: dependabot: dependency updates for PR #322
- e2d0f04: dependabot: dependency updates for PR #324
- 105c391: dependabot: dependency updates for PR #326
- 9d48cb9: dependabot: dependency updates for PR #327

## 2.0.2

### Patch Changes

- f5353b7: FIX: Bug in adapter server roldown options.output protection
- f5353b7: chore: update vitest deps to 5.x
- ca04dbc: dependabot: dependency updates for PR #299

## 2.0.1

### Patch Changes

- 8751ac5: Fix server bundling for CommonJS dependencies by configuring Rolldown for the Node.js platform.
  
  Thanks @sukeshpabolu for identifying and reporting the issue.

## 2.0.0

### Major Changes

- dde2dc9: Drop Node 20 support. Node 20 reached end-of-life on 2026-04-30 and is no longer supported by `azure-functions-core-tools` v4.13+. Node 22 is now the minimum required version.

### Patch Changes

- 95b759e: dependabot: directory '/', update @playwright/test
- 95b759e: dependabot: directory '/', update @sentry/sveltekit
- 95b759e: dependabot: directory '/', update @sveltejs/kit
- 95b759e: dependabot: directory '/', update playwright
- 95b759e: dependabot: directory '/', update rolldown
- 95b759e: dependabot: directory '/', update vite
- 95b759e: dependabot: directory '/', update @inlang/paraglide-js
- 95b759e: dependabot: dependency updates for PR #265

## 1.1.2

### Patch Changes

- 0590860: dependabot: directory '/', update @sentry/sveltekit
- 0590860: dependabot: directory '/', update @sveltejs/kit
- 0590860: dependabot: directory '/', update @sveltejs/vite-plugin-svelte
- 0590860: dependabot: directory '/', update @types/node
- 0590860: dependabot: directory '/', update @vitest/browser-playwright
- 0590860: dependabot: directory '/', update @vitest/browser
- 0590860: dependabot: directory '/', update @vitest/coverage-v8
- 0590860: dependabot: directory '/', update rolldown
- 0590860: dependabot: directory '/', update svelte-check
- 0590860: dependabot: directory '/', update typescript-eslint
- 0590860: dependabot: directory '/', update vite
- 0590860: dependabot: directory '/', update vitest-browser-svelte
- 0590860: dependabot: directory '/', update vitest
- 6f5e5a7: dependabot: directory '/', update @azure/functions
- 6f5e5a7: dependabot: directory '/', update @inlang/paraglide-js
- 6f5e5a7: dependabot: directory '/', update @sentry/sveltekit
- 6f5e5a7: dependabot: directory '/', update @sveltejs/kit
- 6f5e5a7: dependabot: directory '/', update @types/node
- 6f5e5a7: dependabot: directory '/', update eslint
- 6f5e5a7: dependabot: directory '/', update prettier
- 6f5e5a7: dependabot: directory '/', update rolldown
- 6f5e5a7: dependabot: directory '/', update set-cookie-parser
- 6f5e5a7: dependabot: directory '/', update svelte
- 6f5e5a7: dependabot: directory '/', update typescript-eslint
- 6f5e5a7: dependabot: directory '/', update vite
- 3c23eaf: dependabot: directory '/', update vitest-browser-svelte from 2.2.1 to 3.0.0
- 159e319: dependabot: directory '/', update @azure/static-web-apps-cli
- 159e319: dependabot: directory '/', update @changesets/cli
- 159e319: dependabot: directory '/', update @fontsource/fira-mono
- 159e319: dependabot: directory '/', update @sentry/sveltekit
- 159e319: dependabot: directory '/', update @sveltejs/kit
- 159e319: dependabot: directory '/', update @tailwindcss/vite
- 159e319: dependabot: directory '/', update eslint-plugin-svelte
- 159e319: dependabot: directory '/', update prettier-plugin-tailwindcss
- 159e319: dependabot: directory '/', update prettier
- 159e319: dependabot: directory '/', update rolldown
- 159e319: dependabot: directory '/', update svelte-check
- 159e319: dependabot: directory '/', update svelte
- 159e319: dependabot: directory '/', update tailwindcss
- 159e319: dependabot: directory '/', update typescript-eslint
- 159e319: dependabot: directory '/', update vite
- 3aa72e0: dependabot: directory '/', update @inlang/paraglide-js
- 3aa72e0: dependabot: directory '/', update @playwright/test
- 3aa72e0: dependabot: directory '/', update @sentry/sveltekit
- 3aa72e0: dependabot: directory '/', update @types/node
- 3aa72e0: dependabot: directory '/', update es-toolkit
- 3aa72e0: dependabot: directory '/', update eslint
- 3aa72e0: dependabot: directory '/', update globals
- 3aa72e0: dependabot: directory '/', update playwright
- 3aa72e0: dependabot: directory '/', update svelte-check
- 3aa72e0: dependabot: directory '/', update svelte

## 1.1.1

### Patch Changes

- f5b9da5: Migrate tsconfig.json to nodenext usage
- f5b9da5: Switch Vitest coverage provider from Istanbul to V8. Replaces the `@vitest/coverage-istanbul` devDependency with `@vitest/coverage-v8`. The `./coverage-test` output directory and the `text` / `html` / `clover` / `json` / `lcov` reporter set are unchanged, so any downstream tooling continues to find the same artifacts.
- e134e51: Support TypeScript 6, ship `CHANGELOG.md` in the published tarball, tighten type-check scripts.

  - **TypeScript 6.0.3.** `devDependencies.typescript` bumped from `^5.9.3` to `^6.0.3`. Type-check now passes cleanly under the new compiler. Six TS6-surfaced JSDoc/control-flow issues in `src/emulator/index.js`, `src/server/entry/entry.js`, `src/swa-config/index.js`, and `src/utils.js` are fixed at the source — no diagnostic-suppression comments were added.
  - **Ship `CHANGELOG.md` in the tarball.** `package.json` `files` is now `["src", "CHANGELOG.md"]` (npm does not auto-include `CHANGELOG.md` the way it does `README` and `LICENSE`).
  - **`check` script tightened.** `scripts.check` now runs `tsc --project tsconfig.json --noEmit`. The redundant CLI `--skipLibCheck` flag was dropped; `skipLibCheck: true` is now sourced from `tsconfig.json` directly.

  No public API changes. No engines change.

- 179467a: dependabot: directory '/', update @inlang/paraglide-js
- 179467a: dependabot: directory '/', update @sentry/sveltekit
- 179467a: dependabot: directory '/', update @sveltejs/kit
- 179467a: dependabot: directory '/', update @vitest/browser-playwright
- 179467a: dependabot: directory '/', update @vitest/browser
- 179467a: dependabot: directory '/', update @vitest/coverage-v8
- 179467a: dependabot: directory '/', update eslint-plugin-svelte
- 179467a: dependabot: directory '/', update eslint
- 179467a: dependabot: directory '/', update monocart-coverage-reports
- 179467a: dependabot: directory '/', update prettier-plugin-svelte
- 179467a: dependabot: directory '/', update svelte-check
- 179467a: dependabot: directory '/', update svelte
- 179467a: dependabot: directory '/', update tinyglobby
- 179467a: dependabot: directory '/', update typescript-eslint
- 179467a: dependabot: directory '/', update vite
- 179467a: dependabot: directory '/', update vitest
- 96e6f8f: dependabot: directory '/', update rolldown
- 4c4516b: dependabot: directory '/', update typescript from 5.9.3 to 6.0.3
- 63668ba: dependabot: directory '/', update @sveltejs/kit
- 63668ba: dependabot: directory '/', update @types/node
- 63668ba: dependabot: directory '/', update svelte-check
- 63668ba: dependabot: directory '/', update svelte
- 5a87bd3: dependabot: directory '/', update @sentry/sveltekit
- 5a87bd3: dependabot: directory '/', update @sveltejs/kit
- 5a87bd3: dependabot: directory '/', update @tailwindcss/typography
- 5a87bd3: dependabot: directory '/', update prettier
- 5a87bd3: dependabot: directory '/', update typescript-eslint
- f977f2f: dependabot: directory '/', update @inlang/paraglide-js
- f977f2f: dependabot: directory '/', update @playwright/test
- f977f2f: dependabot: directory '/', update @sentry/sveltekit
- f977f2f: dependabot: directory '/', update @sveltejs/kit
- f977f2f: dependabot: directory '/', update @tailwindcss/vite
- f977f2f: dependabot: directory '/', update @types/node
- f977f2f: dependabot: directory '/', update @vitest/browser-playwright
- f977f2f: dependabot: directory '/', update @vitest/browser
- f977f2f: dependabot: directory '/', update @vitest/coverage-v8
- f977f2f: dependabot: directory '/', update es-toolkit
- f977f2f: dependabot: directory '/', update eslint
- f977f2f: dependabot: directory '/', update playwright
- f977f2f: dependabot: directory '/', update prettier-plugin-svelte
- f977f2f: dependabot: directory '/', update rolldown
- f977f2f: dependabot: directory '/', update tailwindcss
- f977f2f: dependabot: directory '/', update typescript-eslint
- f977f2f: dependabot: directory '/', update vitest
- bfcd93d: dependabot: directory '/', update @azure/functions
- bfcd93d: dependabot: directory '/', update @inlang/paraglide-js
- bfcd93d: dependabot: directory '/', update @playwright/test
- bfcd93d: dependabot: directory '/', update @sentry/sveltekit
- bfcd93d: dependabot: directory '/', update @sveltejs/kit
- bfcd93d: dependabot: directory '/', update es-toolkit
- bfcd93d: dependabot: directory '/', update globals
- bfcd93d: dependabot: directory '/', update playwright
- bfcd93d: dependabot: directory '/', update rolldown
- bfcd93d: dependabot: directory '/', update svelte-check
- bfcd93d: dependabot: directory '/', update svelte
- bfcd93d: dependabot: directory '/', update typescript-eslint
- bfcd93d: dependabot: directory '/', update vite
- 800b3af: dependabot: directory '/', update @types/node from 25.9.3 to 26.0.0
- 48bce26: dependabot: directory '/', update @inlang/paraglide-js
- 48bce26: dependabot: directory '/', update @sentry/sveltekit
- 48bce26: dependabot: directory '/', update @sveltejs/kit
- 48bce26: dependabot: directory '/', update @tailwindcss/vite
- 48bce26: dependabot: directory '/', update @types/node
- 48bce26: dependabot: directory '/', update azure-functions-core-tools
- 48bce26: dependabot: directory '/', update es-toolkit
- 48bce26: dependabot: directory '/', update eslint-plugin-svelte
- 48bce26: dependabot: directory '/', update eslint
- 48bce26: dependabot: directory '/', update prettier
- 48bce26: dependabot: directory '/', update rolldown
- 48bce26: dependabot: directory '/', update set-cookie-parser
- 48bce26: dependabot: directory '/', update svelte-check
- 48bce26: dependabot: directory '/', update tailwindcss
- 48bce26: dependabot: directory '/', update typescript-eslint
- 48bce26: dependabot: directory '/', update vite
- 48bce26: dependabot: directory '/', update vitest-browser-svelte

## 1.1.0

### Minor Changes

- f4231b9: Normalize Azure Static Web Apps forwarded origin headers from `x-ms-original-url`.

  When Azure SWA routes a public request to the managed SvelteKit function, the adapter already uses `x-ms-original-url` to construct the SvelteKit `Request.url`. The adapter now also uses that same trusted URL to normalize downstream origin headers, so `Host`, `X-Forwarded-Host`, and `X-Forwarded-Proto` match the public request instead of the internal Azure Functions hop.

  If `x-ms-original-url` is absent or invalid, the adapter preserves the previous fallback behavior.

- f4231b9: Normalize the public-origin headers (`Host`, `X-Forwarded-Host`, `X-Forwarded-Proto`) on every SvelteKit request when Azure SWA's `x-ms-original-url` is present.

  Azure Static Web Apps proxies to the managed Azure Functions backend, so the inbound `host` describes the internal `*.azurewebsites.net` hop and `x-forwarded-host` / `x-forwarded-proto` may be missing, stale, or client-spoofed — while `Request.url` is already constructed from the trusted `x-ms-original-url`. This change makes the downstream `Request.headers` self-consistent with `Request.url`: when `x-ms-original-url` is present and parses as a valid absolute URL, the adapter unconditionally sets the three origin headers from that URL, overwriting any inbound values. Absent or invalid `x-ms-original-url` falls back to existing behavior with no normalization and no new error path.

  No public adapter API changes. `preserveAuthorization` and the `Authorization` strip behavior are unaffected. See the README section "Public-origin header normalization" for details.

- f4231b9: Strip Azure Static Web Apps injected `Authorization` headers by default before constructing the SvelteKit request.

  Azure SWA overwrites or injects its own internal bearer token on managed Function requests, including requests where the client did not send `Authorization`. Exposing that platform token to SvelteKit can break auth/session libraries that treat `Authorization` as client-provided bearer auth.

  A new `preserveAuthorization` adapter option is available as an escape hatch. It defaults to `false`; set it to `true` to keep forwarding the raw `Authorization` header unchanged.

### Patch Changes

- 47dffc6: Fix client bundling path handling and CI setup.

  Client entry discovery now uses `tinyglobby` with normalized glob patterns, improving path handling across platforms, especially on Windows. The client bundling input paths are also resolved directly instead of being built relative to the adapter module URL.

  The CI setup now declares the Azure Functions Core Tools requirement explicitly, avoiding reliance on tools that may or may not be preinstalled on the GitHub Actions runner image.

  Contributed by [@SukeshP1995](https://github.com/SukeshP1995).

- a3a25e5: dependabot: directory '/', update @playwright/test
- a3a25e5: dependabot: directory '/', update @sentry/sveltekit
- a3a25e5: dependabot: directory '/', update @tailwindcss/vite
- a3a25e5: dependabot: directory '/', update @types/node
- a3a25e5: dependabot: directory '/', update @vitest/browser-playwright
- a3a25e5: dependabot: directory '/', update @vitest/browser
- a3a25e5: dependabot: directory '/', update @vitest/coverage-istanbul
- a3a25e5: dependabot: directory '/', update playwright
- a3a25e5: dependabot: directory '/', update prettier-plugin-svelte
- a3a25e5: dependabot: directory '/', update tailwindcss
- a3a25e5: dependabot: directory '/', update typescript-eslint
- a3a25e5: dependabot: directory '/', update vite
- a3a25e5: dependabot: directory '/', update vitest
- efb94aa: dependabot: directory '/', update @azure/functions
- efb94aa: dependabot: directory '/', update @inlang/paraglide-js
- efb94aa: dependabot: directory '/', update @sveltejs/kit
- efb94aa: dependabot: directory '/', update @types/node
- efb94aa: dependabot: directory '/', update eslint
- efb94aa: dependabot: directory '/', update rolldown
- efb94aa: dependabot: directory '/', update svelte
- efb94aa: dependabot: directory '/', update typescript-eslint
- efb94aa: dependabot: directory '/', update vite
- 4cad5be: dependabot: directory '/', update @azure/functions
- 4cad5be: dependabot: directory '/', update @sentry/sveltekit
- 4cad5be: dependabot: directory '/', update @sveltejs/kit
- 4cad5be: dependabot: directory '/', update @vitest/browser-playwright
- 4cad5be: dependabot: directory '/', update @vitest/browser
- 4cad5be: dependabot: directory '/', update @vitest/coverage-istanbul
- 4cad5be: dependabot: directory '/', update es-toolkit
- 4cad5be: dependabot: directory '/', update eslint-plugin-svelte
- 4cad5be: dependabot: directory '/', update rolldown
- 4cad5be: dependabot: directory '/', update svelte
- 4cad5be: dependabot: directory '/', update typescript-eslint
- 4cad5be: dependabot: directory '/', update vite
- 4cad5be: dependabot: directory '/', update vitest
- 037c687: dependabot: directory '/', update prettier-plugin-svelte

## 1.0.0

### Major Changes

- a181abb: FEATURE: Rolldown replaces Rollup in the adapter.

  BREAKING: `options.serverRollup` is replaced with `options.serverRolldown`.
  - Contributed by [@sukeshpabolu](https://github.com/sukeshpabolu).

### Patch Changes

- a181abb: FIX: Restore empty form POST handling in Azure Static Web Apps cloud runtime
  - Updated the historical empty POST workaround for the current Azure request shape.
  - Fixed a case where Azure could drop `content-type` for empty form submissions, causing SvelteKit form actions to fail with `415 Unsupported Media Type`.
  - Scoped the workaround to browser navigation form POST requests so generic POST handling remains unchanged.

- 17f92ef: dependabot: directory '/', update svelte from 5.55.0 to 5.55.1
- 5ab4343: dependabot: directory '/', update typescript-eslint from 8.57.2 to 8.58.0
- 78a87a0: dependabot: directory '/', update @sentry/sveltekit from 10.46.0 to 10.47.0
- 78a87a0: dependabot: directory '/', update svelte-check from 4.4.5 to 4.4.6
- 9725dff: dependabot: directory '/', update @playwright/test from 1.58.2 to 1.59.0
- 9725dff: dependabot: directory '/', update playwright from 1.58.2 to 1.59.0
- b80dbe8: dependabot: directory '/', update @playwright/test from 1.59.0 to 1.59.1
- b80dbe8: dependabot: directory '/', update playwright from 1.59.0 to 1.59.1
- f9ce48d: dependabot: directory '/', update @eslint/compat from 2.0.3 to 2.0.4
- f9ce48d: dependabot: directory '/', update @sveltejs/kit from 2.55.0 to 2.56.1
- f9ce48d: dependabot: directory '/', update eslint from 10.1.0 to 10.2.0
- f9ce48d: dependabot: directory '/', update vite from 8.0.3 to 8.0.5
- 37969a0: dependabot: directory '/', update @inlang/paraglide-js from 2.15.1 to 2.15.2
- 37969a0: dependabot: directory '/', update @sveltejs/kit from 2.56.1 to 2.57.0
- 37969a0: dependabot: directory '/', update @vitest/browser-playwright from 4.1.2 to 4.1.3
- 37969a0: dependabot: directory '/', update @vitest/browser from 4.1.2 to 4.1.3
- 37969a0: dependabot: directory '/', update @vitest/coverage-istanbul from 4.1.2 to 4.1.3
- 37969a0: dependabot: directory '/', update svelte from 5.55.1 to 5.55.2
- 37969a0: dependabot: directory '/', update vite from 8.0.5 to 8.0.7
- 37969a0: dependabot: directory '/', update vitest from 4.1.2 to 4.1.3
- d0dbba8: dependabot: directory '/', update @eslint/compat
- d0dbba8: dependabot: directory '/', update @inlang/paraglide-js
- d0dbba8: dependabot: directory '/', update @sentry/sveltekit
- d0dbba8: dependabot: directory '/', update @sveltejs/kit
- d0dbba8: dependabot: directory '/', update @types/node
- d0dbba8: dependabot: directory '/', update @vitest/browser-playwright
- d0dbba8: dependabot: directory '/', update @vitest/browser
- d0dbba8: dependabot: directory '/', update @vitest/coverage-istanbul
- d0dbba8: dependabot: directory '/', update globals
- d0dbba8: dependabot: directory '/', update prettier
- d0dbba8: dependabot: directory '/', update svelte
- d0dbba8: dependabot: directory '/', update typescript-eslint
- d0dbba8: dependabot: directory '/', update vite
- d0dbba8: dependabot: directory '/', update vitest-browser-svelte
- d0dbba8: dependabot: directory '/', update vitest
- 8be3a9f: dependabot: directory '/', update @azure/functions
- 8be3a9f: dependabot: directory '/', update @azure/static-web-apps-cli
- 8be3a9f: dependabot: directory '/', update @changesets/cli
- 8be3a9f: dependabot: directory '/', update @sentry/sveltekit
- 8be3a9f: dependabot: directory '/', update @tailwindcss/vite
- 8be3a9f: dependabot: directory '/', update @vitest/browser-playwright
- 8be3a9f: dependabot: directory '/', update @vitest/browser
- 8be3a9f: dependabot: directory '/', update @vitest/coverage-istanbul
- 8be3a9f: dependabot: directory '/', update eslint
- 8be3a9f: dependabot: directory '/', update monocart-coverage-reports
- 8be3a9f: dependabot: directory '/', update tailwindcss
- 8be3a9f: dependabot: directory '/', update typescript-eslint
- 8be3a9f: dependabot: directory '/', update vite
- 8be3a9f: dependabot: directory '/', update vitest
- 551ead8: dependabot: directory '/', update @azure/functions
- 551ead8: dependabot: directory '/', update @inlang/paraglide-js
- 551ead8: dependabot: directory '/', update @sentry/sveltekit
- 551ead8: dependabot: directory '/', update @sveltejs/kit
- 551ead8: dependabot: directory '/', update es-toolkit
- 551ead8: dependabot: directory '/', update eslint-plugin-svelte
- 551ead8: dependabot: directory '/', update prettier-plugin-tailwindcss
- 551ead8: dependabot: directory '/', update svelte
- 551ead8: dependabot: directory '/', update typescript-eslint
- 551ead8: dependabot: directory '/', update vite
- 2e8d050: dependabot: directory '/', update @inlang/paraglide-js
- 2e8d050: dependabot: directory '/', update @sentry/sveltekit
- 2e8d050: dependabot: directory '/', update @sveltejs/kit
- 2e8d050: dependabot: directory '/', update @sveltejs/vite-plugin-svelte
- 2e8d050: dependabot: directory '/', update es-toolkit
- 2e8d050: dependabot: directory '/', update eslint
- 2e8d050: dependabot: directory '/', update globals
- 2e8d050: dependabot: directory '/', update svelte-check
- 2e8d050: dependabot: directory '/', update typescript-eslint
- 3de6566: Replace lodash with es-toolkit
  - Contributed by [@sukeshpabolu](https://github.com/sukeshpabolu).

- 425fe42: Update dependencies

## 1.0.0-rc.3

### Patch Changes

- 551ead8: dependabot: directory '/', update @azure/functions
- 551ead8: dependabot: directory '/', update @inlang/paraglide-js
- 551ead8: dependabot: directory '/', update @sentry/sveltekit
- 551ead8: dependabot: directory '/', update @sveltejs/kit
- 551ead8: dependabot: directory '/', update es-toolkit
- 551ead8: dependabot: directory '/', update eslint-plugin-svelte
- 551ead8: dependabot: directory '/', update prettier-plugin-tailwindcss
- 551ead8: dependabot: directory '/', update svelte
- 551ead8: dependabot: directory '/', update typescript-eslint
- 551ead8: dependabot: directory '/', update vite

## 1.0.0-rc.2

### Patch Changes

- b80dbe8: dependabot: directory '/', update @playwright/test from 1.59.0 to 1.59.1
- b80dbe8: dependabot: directory '/', update playwright from 1.59.0 to 1.59.1
- f9ce48d: dependabot: directory '/', update @eslint/compat from 2.0.3 to 2.0.4
- f9ce48d: dependabot: directory '/', update @sveltejs/kit from 2.55.0 to 2.56.1
- f9ce48d: dependabot: directory '/', update eslint from 10.1.0 to 10.2.0
- f9ce48d: dependabot: directory '/', update vite from 8.0.3 to 8.0.5
- 37969a0: dependabot: directory '/', update @inlang/paraglide-js from 2.15.1 to 2.15.2
- 37969a0: dependabot: directory '/', update @sveltejs/kit from 2.56.1 to 2.57.0
- 37969a0: dependabot: directory '/', update @vitest/browser-playwright from 4.1.2 to 4.1.3
- 37969a0: dependabot: directory '/', update @vitest/browser from 4.1.2 to 4.1.3
- 37969a0: dependabot: directory '/', update @vitest/coverage-istanbul from 4.1.2 to 4.1.3
- 37969a0: dependabot: directory '/', update svelte from 5.55.1 to 5.55.2
- 37969a0: dependabot: directory '/', update vite from 8.0.5 to 8.0.7
- 37969a0: dependabot: directory '/', update vitest from 4.1.2 to 4.1.3
- d0dbba8: dependabot: directory '/', update @eslint/compat
- d0dbba8: dependabot: directory '/', update @inlang/paraglide-js
- d0dbba8: dependabot: directory '/', update @sentry/sveltekit
- d0dbba8: dependabot: directory '/', update @sveltejs/kit
- d0dbba8: dependabot: directory '/', update @types/node
- d0dbba8: dependabot: directory '/', update @vitest/browser-playwright
- d0dbba8: dependabot: directory '/', update @vitest/browser
- d0dbba8: dependabot: directory '/', update @vitest/coverage-istanbul
- d0dbba8: dependabot: directory '/', update globals
- d0dbba8: dependabot: directory '/', update prettier
- d0dbba8: dependabot: directory '/', update svelte
- d0dbba8: dependabot: directory '/', update typescript-eslint
- d0dbba8: dependabot: directory '/', update vite
- d0dbba8: dependabot: directory '/', update vitest-browser-svelte
- d0dbba8: dependabot: directory '/', update vitest
- 8be3a9f: dependabot: directory '/', update @azure/functions
- 8be3a9f: dependabot: directory '/', update @azure/static-web-apps-cli
- 8be3a9f: dependabot: directory '/', update @changesets/cli
- 8be3a9f: dependabot: directory '/', update @sentry/sveltekit
- 8be3a9f: dependabot: directory '/', update @tailwindcss/vite
- 8be3a9f: dependabot: directory '/', update @vitest/browser-playwright
- 8be3a9f: dependabot: directory '/', update @vitest/browser
- 8be3a9f: dependabot: directory '/', update @vitest/coverage-istanbul
- 8be3a9f: dependabot: directory '/', update eslint
- 8be3a9f: dependabot: directory '/', update monocart-coverage-reports
- 8be3a9f: dependabot: directory '/', update tailwindcss
- 8be3a9f: dependabot: directory '/', update typescript-eslint
- 8be3a9f: dependabot: directory '/', update vite
- 8be3a9f: dependabot: directory '/', update vitest
- 3de6566: Replace lodash with es-toolkit
  - Contributed by [@sukeshpabolu](https://github.com/sukeshpabolu).

- 425fe42: Update dependencies

## 1.0.0-rc.1

### Patch Changes

- 5ab4343: dependabot: directory '/', update typescript-eslint from 8.57.2 to 8.58.0
- 78a87a0: dependabot: directory '/', update @sentry/sveltekit from 10.46.0 to 10.47.0
- 78a87a0: dependabot: directory '/', update svelte-check from 4.4.5 to 4.4.6
- 9725dff: dependabot: directory '/', update @playwright/test from 1.58.2 to 1.59.0
- 9725dff: dependabot: directory '/', update playwright from 1.58.2 to 1.59.0

## 1.0.0-rc.0

### Major Changes

- a181abb: FEATURE: Rolldown replaces Rollup in the adapter.

  BREAKING: `options.serverRollup` is replaced with `options.serverRolldown`.
  - Contributed by [@sukeshpabolu](https://github.com/sukeshpabolu).

### Patch Changes

- a181abb: FIX: Restore empty form POST handling in Azure Static Web Apps cloud runtime
  - Updated the historical empty POST workaround for the current Azure request shape.
  - Fixed a case where Azure could drop `content-type` for empty form submissions, causing SvelteKit form actions to fail with `415 Unsupported Media Type`.
  - Scoped the workaround to browser navigation form POST requests so generic POST handling remains unchanged.

- 17f92ef: dependabot: directory '/', update svelte from 5.55.0 to 5.55.1

## 0.24.0

### Minor Changes

- 457b95f: FEATURE: Added support for `node:22` and make it the default.
  - Contributed by [@sukeshpabolu](https://github.com/sukeshpabolu).

### Patch Changes

- 457b95f: FEATURE: Added support for the HTTP `PATCH` method.
  - Adapted from the [upstream](https://github.com/geoffrich/svelte-adapter-azure-swa) project.

## 0.23.13

### Patch Changes

- b0ac982: dependabot: directory '/', update @azure/cosmos
- b0ac982: dependabot: directory '/', update @eslint/compat
- b0ac982: dependabot: directory '/', update @inlang/paraglide-js
- b0ac982: dependabot: directory '/', update @playwright/test
- b0ac982: dependabot: directory '/', update @sentry/sveltekit
- b0ac982: dependabot: directory '/', update @types/node
- b0ac982: dependabot: directory '/', update globals
- b0ac982: dependabot: directory '/', update playwright
- b0ac982: dependabot: directory '/', update rollup
- b0ac982: dependabot: directory '/', update svelte-check
- b0ac982: dependabot: directory '/', update svelte
- b0ac982: dependabot: directory '/', update typescript-eslint

## 0.23.12

### Patch Changes

- 3206778: dependabot: directory '/', update globals
- 3206778: dependabot: directory '/', update typescript-eslint
- 1545f20: dependabot: directory '/', update @azure/functions
- 1545f20: dependabot: directory '/', update @eslint/compat
- 1545f20: dependabot: directory '/', update @inlang/paraglide-js
- 1545f20: dependabot: directory '/', update @sveltejs/kit
- 1545f20: dependabot: directory '/', update @sveltejs/vite-plugin-svelte
- 1545f20: dependabot: directory '/', update @types/node
- 1545f20: dependabot: directory '/', update eslint-plugin-svelte
- 1545f20: dependabot: directory '/', update rollup
- 1545f20: dependabot: directory '/', update typescript-eslint
- 1545f20: dependabot: directory '/', update vite
- 3182c02: dependabot: directory '/', update @inlang/paraglide-js
- 3182c02: dependabot: directory '/', update @sentry/sveltekit
- 3182c02: dependabot: directory '/', update @sveltejs/adapter-node
- 3182c02: dependabot: directory '/', update @sveltejs/kit
- 3182c02: dependabot: directory '/', update @types/node
- 3182c02: dependabot: directory '/', update @vitest/browser-playwright
- 3182c02: dependabot: directory '/', update @vitest/browser
- 3182c02: dependabot: directory '/', update @vitest/coverage-istanbul
- 3182c02: dependabot: directory '/', update prettier
- 3182c02: dependabot: directory '/', update set-cookie-parser
- 3182c02: dependabot: directory '/', update svelte
- 3182c02: dependabot: directory '/', update typescript-eslint
- 3182c02: dependabot: directory '/', update vitest
- 52f988e: dependabot: directory '/', update @inlang/paraglide-js
- 52f988e: dependabot: directory '/', update @playwright/test
- 52f988e: dependabot: directory '/', update @sentry/sveltekit
- 52f988e: dependabot: directory '/', update @sveltejs/adapter-node
- 52f988e: dependabot: directory '/', update @sveltejs/kit
- 52f988e: dependabot: directory '/', update @types/node
- 52f988e: dependabot: directory '/', update @vitest/browser-playwright
- 52f988e: dependabot: directory '/', update @vitest/browser
- 52f988e: dependabot: directory '/', update @vitest/coverage-istanbul
- 52f988e: dependabot: directory '/', update globals
- 52f988e: dependabot: directory '/', update lodash
- 52f988e: dependabot: directory '/', update playwright
- 52f988e: dependabot: directory '/', update prettier
- 52f988e: dependabot: directory '/', update rollup
- 52f988e: dependabot: directory '/', update svelte
- 52f988e: dependabot: directory '/', update typescript-eslint
- 52f988e: dependabot: directory '/', update vitest-browser-svelte
- 52f988e: dependabot: directory '/', update vitest
- 188fb23: dependabot: directory '/', update svelte

## 0.23.11

### Patch Changes

- 9526305: dependabot: directory '/', update @sentry/sveltekit
- 9526305: dependabot: directory '/', update rollup
- 9526305: dependabot: directory '/', update svelte-check
- cc2ae0f: dependabot: directory '/', update @inlang/paraglide-js
- cc2ae0f: dependabot: directory '/', update svelte
- cc2ae0f: dependabot: directory '/', update typescript-eslint

## 0.23.10

### Patch Changes

- 59846ac: Update outdated packages, fix tests

## 0.23.9

### Patch Changes

- 16df9a7: dependabot: directory '/', update @eslint/js
- 16df9a7: dependabot: directory '/', update @rollup/plugin-node-resolve
- 16df9a7: dependabot: directory '/', update @sentry/sveltekit
- 16df9a7: dependabot: directory '/', update @sveltejs/adapter-node
- 16df9a7: dependabot: directory '/', update @sveltejs/kit
- 16df9a7: dependabot: directory '/', update @tailwindcss/vite
- 16df9a7: dependabot: directory '/', update @types/node
- 16df9a7: dependabot: directory '/', update eslint
- 16df9a7: dependabot: directory '/', update rollup
- 16df9a7: dependabot: directory '/', update svelte
- 16df9a7: dependabot: directory '/', update tailwindcss
- 16df9a7: dependabot: directory '/', update typescript-eslint
- 16df9a7: dependabot: directory '/', update typescript
- 16df9a7: dependabot: directory '/', update vite
- 9105330: dependabot: directory '/', update @azure/cosmos
- 9105330: dependabot: directory '/', update @playwright/test
- 9105330: dependabot: directory '/', update @rollup/plugin-node-resolve
- 9105330: dependabot: directory '/', update @sentry/sveltekit
- 9105330: dependabot: directory '/', update @sveltejs/kit
- 9105330: dependabot: directory '/', update @types/node
- 9105330: dependabot: directory '/', update playwright
- 9105330: dependabot: directory '/', update svelte-check
- 9105330: dependabot: directory '/', update svelte
- 9105330: dependabot: directory '/', update typescript-eslint
- c0f42c2: dependabot: directory '/', update @eslint/js
- c0f42c2: dependabot: directory '/', update @playwright/test
- c0f42c2: dependabot: directory '/', update @rollup/plugin-commonjs
- c0f42c2: dependabot: directory '/', update @sentry/sveltekit
- c0f42c2: dependabot: directory '/', update @sveltejs/adapter-node
- c0f42c2: dependabot: directory '/', update @sveltejs/kit
- c0f42c2: dependabot: directory '/', update @types/node
- c0f42c2: dependabot: directory '/', update eslint-plugin-svelte
- c0f42c2: dependabot: directory '/', update eslint
- c0f42c2: dependabot: directory '/', update playwright
- c0f42c2: dependabot: directory '/', update prettier-plugin-tailwindcss
- c0f42c2: dependabot: directory '/', update rollup
- c0f42c2: dependabot: directory '/', update svelte
- c0f42c2: dependabot: directory '/', update typescript-eslint
- c0f42c2: dependabot: directory '/', update vite

## 0.23.8

### Patch Changes

- f172a1b: dependabot: directory '/', update @azure/cosmos
- f172a1b: dependabot: directory '/', update @eslint/js
- f172a1b: dependabot: directory '/', update @sentry/sveltekit
- f172a1b: dependabot: directory '/', update @sveltejs/kit
- f172a1b: dependabot: directory '/', update @sveltejs/vite-plugin-svelte
- f172a1b: dependabot: directory '/', update @tailwindcss/vite
- f172a1b: dependabot: directory '/', update @types/node
- f172a1b: dependabot: directory '/', update eslint-plugin-svelte
- f172a1b: dependabot: directory '/', update eslint
- f172a1b: dependabot: directory '/', update rollup-plugin-sourcemaps2
- f172a1b: dependabot: directory '/', update rollup
- f172a1b: dependabot: directory '/', update svelte
- f172a1b: dependabot: directory '/', update tailwindcss
- f172a1b: dependabot: directory '/', update typescript-eslint
- f172a1b: dependabot: directory '/', update vite
- ad3ede8: dependabot: directory '/', update @azure/functions
- ad3ede8: dependabot: directory '/', update @changesets/cli
- ad3ede8: dependabot: directory '/', update @inlang/paraglide-js
- ad3ede8: dependabot: directory '/', update @sentry/sveltekit
- ad3ede8: dependabot: directory '/', update @sveltejs/adapter-node
- ad3ede8: dependabot: directory '/', update @sveltejs/kit
- ad3ede8: dependabot: directory '/', update @sveltejs/vite-plugin-svelte
- ad3ede8: dependabot: directory '/', update @types/node
- ad3ede8: dependabot: directory '/', update eslint-plugin-svelte
- ad3ede8: dependabot: directory '/', update globals
- ad3ede8: dependabot: directory '/', update svelte
- ad3ede8: dependabot: directory '/', update typescript-eslint
- ad3ede8: dependabot: directory '/', update vite
- c94e939: dependabot: directory '/', update @azure/static-web-apps-cli
- c94e939: dependabot: directory '/', update @eslint/compat
- c94e939: dependabot: directory '/', update @eslint/js
- c94e939: dependabot: directory '/', update @fontsource/fira-mono
- c94e939: dependabot: directory '/', update @inlang/paraglide-js
- c94e939: dependabot: directory '/', update @playwright/test
- c94e939: dependabot: directory '/', update @sentry/sveltekit
- c94e939: dependabot: directory '/', update @sveltejs/kit
- c94e939: dependabot: directory '/', update @sveltejs/vite-plugin-svelte
- c94e939: dependabot: directory '/', update @types/node
- c94e939: dependabot: directory '/', update eslint-plugin-svelte
- c94e939: dependabot: directory '/', update eslint
- c94e939: dependabot: directory '/', update playwright
- c94e939: dependabot: directory '/', update rollup
- c94e939: dependabot: directory '/', update svelte-check
- c94e939: dependabot: directory '/', update svelte
- c94e939: dependabot: directory '/', update typescript-eslint
- c94e939: dependabot: directory '/', update vite
- a405010: dependabot: directory '/', update @types/node

## 0.23.7

### Patch Changes

- 050ae08: dependabot: directory '/', update @playwright/test
- 050ae08: dependabot: directory '/', update @sentry/sveltekit
- 050ae08: dependabot: directory '/', update @sveltejs/kit
- 050ae08: dependabot: directory '/', update playwright
- 050ae08: dependabot: directory '/', update rollup
- 050ae08: dependabot: directory '/', update svelte-check
- 050ae08: dependabot: directory '/', update svelte
- 050ae08: dependabot: directory '/', update typescript
- 3b52f30: dependabot: directory '/', update @eslint/compat
- 3b52f30: dependabot: directory '/', update @eslint/js
- 3b52f30: dependabot: directory '/', update @sentry/sveltekit
- 3b52f30: dependabot: directory '/', update @sveltejs/adapter-auto
- 3b52f30: dependabot: directory '/', update @sveltejs/adapter-node
- 3b52f30: dependabot: directory '/', update @sveltejs/kit
- 3b52f30: dependabot: directory '/', update @sveltejs/vite-plugin-svelte
- 3b52f30: dependabot: directory '/', update @types/node
- 3b52f30: dependabot: directory '/', update eslint
- 3b52f30: dependabot: directory '/', update svelte
- 3b52f30: dependabot: directory '/', update typescript-eslint
- 3b52f30: dependabot: directory '/', update typescript
- 3b52f30: dependabot: directory '/', update vite
- 3b52f30: dependabot: directory '/', update vitest-browser-svelte
- aa78139: dependabot: directory '/', update @changesets/cli
- aa78139: dependabot: directory '/', update @sentry/sveltekit
- aa78139: dependabot: directory '/', update @sveltejs/adapter-auto
- aa78139: dependabot: directory '/', update @sveltejs/adapter-node
- aa78139: dependabot: directory '/', update @sveltejs/kit
- aa78139: dependabot: directory '/', update @sveltejs/vite-plugin-svelte
- aa78139: dependabot: directory '/', update @tailwindcss/vite
- aa78139: dependabot: directory '/', update @types/node
- aa78139: dependabot: directory '/', update svelte
- aa78139: dependabot: directory '/', update tailwindcss
- aa78139: dependabot: directory '/', update typescript-eslint
- aa78139: dependabot: directory '/', update vite
- 9795654: dependabot: directory '/', update @eslint/js
- 9795654: dependabot: directory '/', update @playwright/test
- 9795654: dependabot: directory '/', update @sveltejs/kit
- 9795654: dependabot: directory '/', update @sveltejs/vite-plugin-svelte
- 9795654: dependabot: directory '/', update eslint
- 9795654: dependabot: directory '/', update playwright
- 9795654: dependabot: directory '/', update rollup
- 9795654: dependabot: directory '/', update svelte
- 9795654: dependabot: directory '/', update typescript-eslint
- 9795654: dependabot: directory '/', update vite
- b6b9289: dependabot: directory '/', update @sentry/sveltekit
- b6b9289: dependabot: directory '/', update @sveltejs/kit
- b6b9289: dependabot: directory '/', update rollup
- b6b9289: dependabot: directory '/', update svelte
- b6b9289: dependabot: directory '/', update typescript-eslint

## 0.23.6

### Patch Changes

- 041150f: dependabot: directory '/', update @sentry/sveltekit
- 3f6f331: dependabot: directory '/', update @sveltejs/kit
- 3f6f331: dependabot: directory '/', update @types/node
- 3f6f331: dependabot: directory '/', update eslint-config-prettier
- 3f6f331: dependabot: directory '/', update svelte-check
- 3f6f331: dependabot: directory '/', update svelte
- 3605e12: dependabot: directory '/', update @azure/cosmos
- 3605e12: dependabot: directory '/', update @eslint/js
- 3605e12: dependabot: directory '/', update @sentry/sveltekit
- 3605e12: dependabot: directory '/', update @sveltejs/kit
- 3605e12: dependabot: directory '/', update @types/node
- 3605e12: dependabot: directory '/', update eslint
- 3605e12: dependabot: directory '/', update rollup
- 3605e12: dependabot: directory '/', update svelte
- 3605e12: dependabot: directory '/', update typescript-eslint
- 3605e12: dependabot: directory '/', update vite

## 0.23.5

### Patch Changes

- caaefb3: dependabot: directory '/', update @eslint/js
- caaefb3: dependabot: directory '/', update @types/node
- caaefb3: dependabot: directory '/', update eslint-plugin-svelte
- caaefb3: dependabot: directory '/', update eslint
- caaefb3: dependabot: directory '/', update svelte
- 6b1df14: dependabot: directory '/', update @azure/functions
- 6b1df14: dependabot: directory '/', update @playwright/test
- 6b1df14: dependabot: directory '/', update @sentry/sveltekit
- 6b1df14: dependabot: directory '/', update @sveltejs/kit
- 6b1df14: dependabot: directory '/', update @sveltejs/vite-plugin-svelte
- 6b1df14: dependabot: directory '/', update @types/node
- 6b1df14: dependabot: directory '/', update @vitest/coverage-istanbul
- 6b1df14: dependabot: directory '/', update eslint-plugin-svelte
- 6b1df14: dependabot: directory '/', update rollup
- 6b1df14: dependabot: directory '/', update svelte
- 6b1df14: dependabot: directory '/', update typescript-eslint
- 6b1df14: dependabot: directory '/', update vitest
- 6b17612: dependabot: directory '/', update @eslint/compat
- 6b17612: dependabot: directory '/', update @eslint/js
- 6b17612: dependabot: directory '/', update @rollup/plugin-commonjs
- 6b17612: dependabot: directory '/', update @sentry/sveltekit
- 6b17612: dependabot: directory '/', update @sveltejs/kit
- 6b17612: dependabot: directory '/', update @types/node
- 6b17612: dependabot: directory '/', update eslint
- 6b17612: dependabot: directory '/', update svelte
- 371fc7c: dependabot: directory '/', update @changesets/cli
- 371fc7c: dependabot: directory '/', update @playwright/test
- 371fc7c: dependabot: directory '/', update @rollup/plugin-commonjs
- 371fc7c: dependabot: directory '/', update @sentry/sveltekit
- 371fc7c: dependabot: directory '/', update @sveltejs/kit
- 371fc7c: dependabot: directory '/', update @types/node
- 371fc7c: dependabot: directory '/', update @vitest/coverage-istanbul
- 371fc7c: dependabot: directory '/', update eslint-plugin-svelte
- 371fc7c: dependabot: directory '/', update rollup
- 371fc7c: dependabot: directory '/', update svelte-check
- 371fc7c: dependabot: directory '/', update svelte
- 371fc7c: dependabot: directory '/', update typescript-eslint
- 371fc7c: dependabot: directory '/', update vitest

## 0.23.4

### Patch Changes

- 181d605: dependabot: directory '/', update @eslint/js
- 181d605: dependabot: directory '/', update @sveltejs/kit
- 181d605: dependabot: directory '/', update @types/node
- 181d605: dependabot: directory '/', update eslint-plugin-svelte
- 181d605: dependabot: directory '/', update eslint
- 181d605: dependabot: directory '/', update rollup
- 181d605: dependabot: directory '/', update svelte
- 82f7c2e: dependabot: directory '/', update @azure/functions
- 82f7c2e: dependabot: directory '/', update @sentry/sveltekit
- 82f7c2e: dependabot: directory '/', update @types/node
- 82f7c2e: dependabot: directory '/', update eslint-plugin-svelte
- 82f7c2e: dependabot: directory '/', update globals
- 82f7c2e: dependabot: directory '/', update rollup
- 82f7c2e: dependabot: directory '/', update svelte
- 93a3069: dependabot: directory '/', update @sentry/sveltekit
- 93a3069: dependabot: directory '/', update @types/node
- 93a3069: dependabot: directory '/', update svelte
- 93a3069: dependabot: directory '/', update typescript-eslint

## 0.23.3

### Patch Changes

- a90cd2d: dependabot: directory '/', update @sentry/sveltekit
- a90cd2d: dependabot: directory '/', update @types/node
- a90cd2d: dependabot: directory '/', update eslint-config-prettier

## 0.23.2

### Patch Changes

- 2f13249: Add prefixDir option to the sentryRewriteSourcesFactory util function. If monorepo is used, user can provide the prefix dir location, which will be joined (`path.join`) during rewriting of source paths for sentry.

## 0.23.1

### Patch Changes

- 3b08ff6: Utilities for re-writing sourcemaps for Sentry, cause it does not resolve source paths properly
- 628bdec: Resolved issue with multiple functions in the custom api, https://github.com/kt-npm-modules/svelte-adapter-azure-swa/issues/92
- 4244151: dependabot: directory '/', update @types/node
- b9965af: dependabot: directory '/', update @types/node
- 32b248c: dependabot: directory '/', update @types/node
- 32b248c: dependabot: directory '/', update rollup
- e7255b4: Rework options, add `options.serverRollup` to override/adjust rolup options for server bundling

## 0.23.0

### Minor Changes

- d3e8a8e: Rework bundling as ES module & `options.external`.
  - `options.external`
    - default: `['fsevents', '@azure/functions']`
    - other externals, if `apiDir` is not provided, will be automatically added to the generated Azure Functions `package.json`
    - if `apiDir` is provided, the user must take care of defining dependencies in the corresponding `package.json`

### Patch Changes

- 449ca6a: dependabot: directory '/', update @changesets/cli
- 449ca6a: dependabot: directory '/', update @vitest/coverage-istanbul
- 449ca6a: dependabot: directory '/', update typescript-eslint
- 449ca6a: dependabot: directory '/', update vite
- 449ca6a: dependabot: directory '/', update vitest

## 0.22.6

### Patch Changes

- f6906cc: Issues with using undici classes, revert back to original with type errors in vscode. Check and lint work just fine.

## 0.22.5

### Patch Changes

- 73eef6a: Added emulation of the platform for authenticated and non-authenticated user.

  `platform.clientPrincipal`, just as `platform.user` is set to null if user is not authenticated to align with Azure HttpUser typing.

## 0.22.4

### Patch Changes

- 9232b6d: Minor fixes:
  - Externalize @babel/preset-typescript & @babel/preset-typescript/package.json
  - Fix issue with output of `staticwebapp.config.json`, if `staticDir` is customized
  - Clean up flags for `apiDir` & `staticDir`, default is `true`

## 0.22.3

### Patch Changes

- 157db71: Remove esbuild, update rollup settings for Azure Function to build without issues. Multiple chunks are generated for the Azure Functions - this fixes the issue with size of file and size of sourcemaps. Sentry seem to work, not ideally, but close.

## 0.22.2

### Patch Changes

- e1c942e: Remove esbuild, update rollup settings for azure function to build without issues

## 0.22.1

### Patch Changes

- d0b24de: Add esbuild to re-bundle the intermediate function generated by the rollup, because rollup is not able to bundle @sentry/sveltekit. You will get warnings during the rollup step for now.

## 0.22.0

### Minor Changes

- 9529b17: Migrate to rollup, fix issue with generated sourcemaps for the client.

  The adapter was migrated to the `rollup` under the hood, instead of the `esbuild`. The [same issue as for the `adapter-node`](https://github.com/sveltejs/kit/issues/10040) was taken into account and resolved.

### Patch Changes

- b8a95c3: dependabot: directory '/', update @types/node
- dcbd420: dependabot: directory '/', update @types/node
- 514f43f: dependabot: directory '/', update @azure/static-web-apps-cli
- 514f43f: dependabot: directory '/', update vite
- 878b22c: dependabot: directory '/', update typescript-eslint
- 2a42c70: dependabot: directory '/', update @sveltejs/kit
- 92c7486: dependabot: directory '/', update @eslint/compat
- c0b67f5: dependabot: directory '/tests/demo', update svelte-check

## 0.21.14

### Patch Changes

- a0e3cfb: dependabot: directory '/', update @vitest/coverage-istanbul
- a0e3cfb: dependabot: directory '/', update vitest
- 31b7020: dependabot: directory '/', update svelte
- d1f8dc1: dependabot: directory '/', update esbuild
- 7216c3e: dependabot: directory /demo, update svelte-check
- b502cd8: dependabot: update @changesets/cli
- bed92a1: dependabot: update @changesets/cli
- 9ed7464: dependabot: update @changesets/cli
- a5ed849: dependabot: update @playwright/test
- b502cd8: dependabot: update @sveltejs/kit
- 745993b: dependabot: update @types/node
- 745993b: dependabot: update svelte
- b502cd8: dependabot: update svelte
- bed92a1: dependabot: update svelte
- a5ed849: dependabot: update svelte
- 9ed7464: dependabot: update vite
- a5ed849: dependabot: update vite

## 0.21.13

### Patch Changes

- 6393f33: dependabot: update svelte
- ac0f108: dependabot: update svelte
- a6bc6a0: dependabot: update svelte
- 6393f33: dependabot: update typescript
- 5109268: dependabot: update @sveltejs/kit
- 5109268: dependabot: update svelte
- ab6a75c: dependabot: update svelte
- ab6a75c: dependabot: update vite

## 0.21.12

### Patch Changes

- 6057007: Checking azure close

## 0.21.11

### Patch Changes

- 52201cd: dependabot: bump esbuild from 0.25.1 to 0.25.2 in the all group across 1 directory
- af85e3a: dependabot: bump the all group across 2 directories with 2 updates
- 3978831: dependabot: bump the all group across 2 directories with 3 updates
- 23b1c0a: dependabot: bump @types/node from 22.13.13 to 22.13.14 in the all group across 1 directory
- c3c3885: dependabot: update @azure/static-web-apps-cli
- c3c3885: dependabot: update @sveltejs/adapter-auto
- 47c7c6b: dependabot: update @sveltejs/kit
- c3c3885: dependabot: update @sveltejs/kit
- c3c3885: dependabot: update @types/node
- 05e5e1d: dependabot: update vite

## 0.21.10

### Patch Changes

- 9d4c800: Update all usages of node to node:20/node20

## 0.21.9

### Patch Changes

- 2256f09: dependabot: bump the all group across 2 directories with 2 updates

## 0.21.8

### Patch Changes

- a796400: dependabot: bump @types/node from 22.13.11 to 22.13.12 in the all group across 1 directory

## 0.21.7

### Patch Changes

- c22a5a5: dependabot(deps-dev): bump the development-dependencies group across 2 directories with 1 update

## 0.21.6

### Patch Changes

- a3560e3: dependabot(deps-dev): bump the development-dependencies group across 2 directories with 3 updates

## 0.21.5

### Patch Changes

- eadb239: dependabot(deps-dev): bump @sveltejs/adapter-auto from 4.0.0 to 5.0.0 in /demo in the development-dependencies group across 1 directory

## 0.21.4

### Patch Changes

- 27d74e9: dependabot(deps-dev): bump the development-dependencies group across 2 directories with 2 updates

## 0.21.3

### Patch Changes

- 070f870: dependabot(deps-dev): bump the development-dependencies group across 2 directories with 3 updates

## 0.21.2

### Patch Changes

- 93209c0: dependabot(deps-dev): bump the development-dependencies group across 2 directories with 1 update

## 0.21.1

### Patch Changes

- a85148b: Rename to -experimental to use in npm

## [0.21.0](https://www.github.com/geoffrich/svelte-adapter-azure-swa/compare/v0.20.1...v0.21.0) (2025-03-04)

This is a breaking change if you are deploying your own Azure functions alongside the Static Web App (`apiDir`) - see [the release notes](https://github.com/geoffrich/svelte-adapter-azure-swa/releases/tag/v0.21.0) for a migration guide.

### Features

- switch to Azure Functions v4 ([#177](https://www.github.com/geoffrich/svelte-adapter-azure-swa/issues/177)) ([96e6067](https://www.github.com/geoffrich/svelte-adapter-azure-swa/commit/96e6067c50926c8328a5f78969ce74c304aaba75))

### [0.20.1](https://www.github.com/geoffrich/svelte-adapter-azure-swa/compare/v0.20.0...v0.20.1) (2024-07-13)

### Bug Fixes

- work around SWA issue with empty form bodies ([#179](https://www.github.com/geoffrich/svelte-adapter-azure-swa/issues/179)) ([d14aae1](https://www.github.com/geoffrich/svelte-adapter-azure-swa/commit/d14aae1bd35a68ed6836db6277753f2e3619de1b))

## [0.20.0](https://www.github.com/geoffrich/svelte-adapter-azure-swa/compare/v0.19.1...v0.20.0) (2024-01-01)

### Features

- require SvelteKit 2 and Node 18 ([c77c842](https://www.github.com/geoffrich/svelte-adapter-azure-swa/commit/c77c842659297a687239b33ba52546285d7b26d3))

### [0.19.1](https://www.github.com/geoffrich/svelte-adapter-azure-swa/compare/v0.19.0...v0.19.1) (2023-11-20)

### Bug Fixes

- do not rewrite /api and /data-api requests to SvelteKit ([#162](https://www.github.com/geoffrich/svelte-adapter-azure-swa/issues/162)) ([aa36771](https://www.github.com/geoffrich/svelte-adapter-azure-swa/commit/aa3677133d404cf7bb396ea3f4c41ea026598ce7))
- do not throw on parsing client principal ([#160](https://www.github.com/geoffrich/svelte-adapter-azure-swa/issues/160)) ([0fe3eaa](https://www.github.com/geoffrich/svelte-adapter-azure-swa/commit/0fe3eaa593e3f58044b230957e190cb3011ea4d5))

## [0.19.0](https://www.github.com/geoffrich/svelte-adapter-azure-swa/compare/v0.18.0...v0.19.0) (2023-08-17)

### Features

- add `loader` to `esbuildOptions` ([#153](https://www.github.com/geoffrich/svelte-adapter-azure-swa/issues/153)) ([f1f4ec6](https://www.github.com/geoffrich/svelte-adapter-azure-swa/commit/f1f4ec6800a3d90e8002207c0609939fa1ccc049))

## [0.18.0](https://www.github.com/geoffrich/svelte-adapter-azure-swa/compare/v0.17.0...v0.18.0) (2023-08-03)

### Features

- add `keepNames` to `esbuildOptions` ([#150](https://www.github.com/geoffrich/svelte-adapter-azure-swa/issues/150)) ([dbe44ba](https://www.github.com/geoffrich/svelte-adapter-azure-swa/commit/dbe44ba4d239a4bc1db238b909fd8a5f55b5baf4))

## [0.17.0](https://www.github.com/geoffrich/svelte-adapter-azure-swa/compare/v0.16.0...v0.17.0) (2023-07-02)

### Features

- allow overriding `platform.apiRuntime` ([#144](https://www.github.com/geoffrich/svelte-adapter-azure-swa/issues/144)) ([fd8241a](https://www.github.com/geoffrich/svelte-adapter-azure-swa/commit/fd8241a7a02846d846fc291cb4c74a966d00db14))
- throw error if /api routes defined ([#142](https://www.github.com/geoffrich/svelte-adapter-azure-swa/issues/142)) ([036cf64](https://www.github.com/geoffrich/svelte-adapter-azure-swa/commit/036cf64fbedc3f4ec95271be03f75ada66eb7f2e))

## [0.16.0](https://www.github.com/geoffrich/svelte-adapter-azure-swa/compare/v0.15.0...v0.16.0) (2023-05-12)

### Features

- add `staticDir` setting ([#117](https://www.github.com/geoffrich/svelte-adapter-azure-swa/issues/117)) ([4f2ff41](https://www.github.com/geoffrich/svelte-adapter-azure-swa/commit/4f2ff41a8355ce070fc96f7d9c709806a74a2341))

## [0.15.0](https://www.github.com/geoffrich/svelte-adapter-azure-swa/compare/v0.14.0...v0.15.0) (2023-03-18)

### Features

- add context to the platform object ([#127](https://www.github.com/geoffrich/svelte-adapter-azure-swa/issues/127)) ([e597d0c](https://www.github.com/geoffrich/svelte-adapter-azure-swa/commit/e597d0cbd54a0e486a6bedc93d6b8071bb25f2b8))

### Bug Fixes

- await server init ([#128](https://www.github.com/geoffrich/svelte-adapter-azure-swa/issues/128)) ([4900a35](https://www.github.com/geoffrich/svelte-adapter-azure-swa/commit/4900a351ee78fcecf3050cf0a28696548646cd1a))

## [0.14.0](https://www.github.com/geoffrich/svelte-adapter-azure-swa/compare/v0.13.0...v0.14.0) (2023-03-15)

### Features

- expose client principal through platform ([#107](https://www.github.com/geoffrich/svelte-adapter-azure-swa/issues/107)) ([e41f89c](https://www.github.com/geoffrich/svelte-adapter-azure-swa/commit/e41f89cde57858b76df61a7ba6316f5ac0a4498d))

### Bug Fixes

- binary body is incorrectly parsed as UTF-8 ([#123](https://www.github.com/geoffrich/svelte-adapter-azure-swa/issues/123)) ([4869959](https://www.github.com/geoffrich/svelte-adapter-azure-swa/commit/48699595be4cabe355f070250780492bba5a1fdb))

## [0.13.0](https://www.github.com/geoffrich/svelte-adapter-azure-swa/compare/v0.12.0...v0.13.0) (2023-01-23)

### Features

- bump deps to SvelteKit 1.0 ([d050933](https://www.github.com/geoffrich/svelte-adapter-azure-swa/commit/d050933b237530b6064351fe619c6f36bbee66d2))

## [0.12.0](https://www.github.com/geoffrich/svelte-adapter-azure-swa/compare/v0.11.0...v0.12.0) (2022-11-21)

### Features

- auto-create required function files ([#92](https://www.github.com/geoffrich/svelte-adapter-azure-swa/issues/92)) ([c682164](https://www.github.com/geoffrich/svelte-adapter-azure-swa/commit/c682164dfcc35045fbb66cc1ea31f3a8e253a411))
- implement getClientAddress ([#71](https://www.github.com/geoffrich/svelte-adapter-azure-swa/issues/71)) ([56b5380](https://www.github.com/geoffrich/svelte-adapter-azure-swa/commit/56b5380c8ebb29c2678bb83ea3cbf9189dd09ee6))

## [0.11.0](https://www.github.com/geoffrich/svelte-adapter-azure-swa/compare/v0.10.0...v0.11.0) (2022-10-18)

### Features

- generate sourcemaps ([#75](https://www.github.com/geoffrich/svelte-adapter-azure-swa/issues/75)) ([90e19bd](https://www.github.com/geoffrich/svelte-adapter-azure-swa/commit/90e19bdbec8dbc7833d54246bf61bbf3d9c93d89))

### Bug Fixes

- copy over necessary files ([#84](https://www.github.com/geoffrich/svelte-adapter-azure-swa/issues/84)) ([f503556](https://www.github.com/geoffrich/svelte-adapter-azure-swa/commit/f5035567c923f1583fd2c3c9330e7668c9334239))
- handle multiple Set-Cookie headers ([#74](https://www.github.com/geoffrich/svelte-adapter-azure-swa/issues/74)) ([5a6a64f](https://www.github.com/geoffrich/svelte-adapter-azure-swa/commit/5a6a64f42349aad0da2d61b11e63189130eaf1dd))

## [0.10.0](https://www.github.com/geoffrich/svelte-adapter-azure-swa/compare/v0.9.0...v0.10.0) (2022-08-23)

### Features

- initialize `env` ([#58](https://www.github.com/geoffrich/svelte-adapter-azure-swa/issues/58)) ([88df929](https://www.github.com/geoffrich/svelte-adapter-azure-swa/commit/88df929f215e588e94fbaa984e78f98e0b3a4278))

## [0.9.0](https://www.github.com/geoffrich/svelte-adapter-azure-swa/compare/v0.8.0...v0.9.0) (2022-08-17)

### Features

- add `esbuildOptions` to config ([#51](https://www.github.com/geoffrich/svelte-adapter-azure-swa/issues/51)) ([c076f04](https://www.github.com/geoffrich/svelte-adapter-azure-swa/commit/c076f0485b1d14c778111eb74ab4eea87ca8c2b2))

## [0.8.0](https://www.github.com/geoffrich/svelte-adapter-azure-swa/compare/v0.7.0...v0.8.0) (2022-07-25)

### Features

- remove call to writeStatic ([0d88a6f](https://www.github.com/geoffrich/svelte-adapter-azure-swa/commit/0d88a6f2ee6e8a039bc3fc8ae799b40131d3d147))

## [0.7.0](https://www.github.com/geoffrich/svelte-adapter-azure-swa/compare/v0.6.1...v0.7.0) (2022-06-11)

### Features

- handle polyfill breaking change ([51baba9](https://www.github.com/geoffrich/svelte-adapter-azure-swa/commit/51baba98416687b0a1436e644ec67dd3d18fcf92))
- target node 16 ([4b1b68f](https://www.github.com/geoffrich/svelte-adapter-azure-swa/commit/4b1b68fb87f4a4fb534d69a65f8940a1f83c0de9))
- throw error if API package.json does not exist ([fd60cb2](https://www.github.com/geoffrich/svelte-adapter-azure-swa/commit/fd60cb276e2c847a46fe5f02cf9f42c9be723c7b))
- update immutable directory ([b729d3b](https://www.github.com/geoffrich/svelte-adapter-azure-swa/commit/b729d3bea0ba32d955fc3d1a60f3fd61ebbbbcc6))

### Bug Fixes

- update types to support ESNext ([4cd7535](https://www.github.com/geoffrich/svelte-adapter-azure-swa/commit/4cd7535fb1c162f19bb5df71fea70302a6402562))

### [0.6.1](https://www.github.com/geoffrich/svelte-adapter-azure-swa/compare/v0.6.0...v0.6.1) (2022-03-11)

### Bug Fixes

- prevent file not found error when index not prerendered ([#39](https://www.github.com/geoffrich/svelte-adapter-azure-swa/issues/39)) ([0e7960a](https://www.github.com/geoffrich/svelte-adapter-azure-swa/commit/0e7960ac8f8dd2f4df8bb14afb627c79f7c68714))

## [0.6.0](https://www.github.com/geoffrich/svelte-adapter-azure-swa/compare/v0.5.0...v0.6.0) (2022-03-09)

### Features

- support SvelteKit 1.0.0-next.292 ([db1ffc6](https://www.github.com/geoffrich/svelte-adapter-azure-swa/commit/db1ffc65ed362708627819cb7e627b268d007e8a))

## [0.5.0](https://www.github.com/geoffrich/svelte-adapter-azure-swa/compare/v0.4.0...v0.5.0) (2022-02-26)

### Features

- support SvelteKit 1.0.0-next.287 ([#33](https://www.github.com/geoffrich/svelte-adapter-azure-swa/issues/33)) ([b79ab95](https://www.github.com/geoffrich/svelte-adapter-azure-swa/commit/b79ab95e20f9be2c231b5492cfc975b19222f935))

### Bug Fixes

- allow returning binary responses from endpoints ([#32](https://www.github.com/geoffrich/svelte-adapter-azure-swa/issues/32)) ([e0070cb](https://www.github.com/geoffrich/svelte-adapter-azure-swa/commit/e0070cb802539c46235cd81edfe949a3de8e9edd))

## [0.4.0](https://www.github.com/geoffrich/svelte-adapter-azure-swa/compare/v0.3.0...v0.4.0) (2022-02-03)

### Features

- add customStaticWebAppConfig option ([#28](https://www.github.com/geoffrich/svelte-adapter-azure-swa/issues/28)) ([70702ff](https://www.github.com/geoffrich/svelte-adapter-azure-swa/commit/70702ff00842b6ddf53a6a44a1c6dc56c6e3371b))
- add immutable cache headers to hashed assets ([66e4cc4](https://www.github.com/geoffrich/svelte-adapter-azure-swa/commit/66e4cc4f520dabeb57050db805073dd98b482c2e))
- support SvelteKit 1.0.0-next.234 ([#29](https://www.github.com/geoffrich/svelte-adapter-azure-swa/issues/29)) ([61c374d](https://www.github.com/geoffrich/svelte-adapter-azure-swa/commit/61c374d7deb2ce0af2a503b6cdaaab9aa762b3c3))

## [0.3.0](https://www.github.com/geoffrich/svelte-adapter-azure-swa/compare/v0.2.0...v0.3.0) (2022-01-07)

### Features

- add debug setting to log request info ([581bdf3](https://www.github.com/geoffrich/svelte-adapter-azure-swa/commit/581bdf3b2955b0906f6c18fe0c1ef0cba925c8d0))
- allow index.html to be dynamic ([1a089e1](https://www.github.com/geoffrich/svelte-adapter-azure-swa/commit/1a089e1e51797ea906263bdbdf50b41a05d3fd8d))

## [0.2.0](https://www.github.com/geoffrich/svelte-adapter-azure-swa/compare/v0.1.0...v0.2.0) (2022-01-05)

### Features

- support SK next-208 ([2a8a5f9](https://www.github.com/geoffrich/svelte-adapter-azure-swa/commit/2a8a5f9726dc7204050788b6c6d806636c762d18))

## 0.1.0 (2021-12-23)

### Features

- initial commit ([5f4492b](https://www.github.com/geoffrich/svelte-adapter-azure-swa/commit/5f4492b9f73b2871c9a62c5f19f11a45b8bffece))

### Bug Fixes

- transpile output for Node 12 ([edb7153](https://www.github.com/geoffrich/svelte-adapter-azure-swa/commit/edb715336c7891381b0e3f90e247f398cd16692e))
