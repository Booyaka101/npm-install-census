<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset=".github/assets/banner-light.svg">
  <img alt="npm-install-census: Daily census of npm install scripts, powered by npm-script-lens against a ranked sample." src=".github/assets/banner-light.svg" width="100%">
</picture>

<p align="center">
  <a href="https://booyaka101.github.io/npm-install-census/"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/btn-1-dark.svg"><source media="(prefers-color-scheme: light)" srcset=".github/assets/btn-1-light.svg"><img alt="Live dashboard" src=".github/assets/btn-1-light.svg" height="34"></picture></a>&nbsp;&nbsp;
  <a href="data/census.json"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/btn-2-dark.svg"><source media="(prefers-color-scheme: light)" srcset=".github/assets/btn-2-light.svg"><img alt="Raw census JSON" src=".github/assets/btn-2-light.svg" height="34"></picture></a>&nbsp;&nbsp;
  <a href="https://github.com/Booyaka101/npm-script-lens"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/btn-3-dark.svg"><source media="(prefers-color-scheme: light)" srcset=".github/assets/btn-3-light.svg"><img alt="npm-script-lens" src=".github/assets/btn-3-light.svg" height="34"></picture></a>
</p>

<p align="center">
  <a href="https://github.com/Booyaka101/npm-install-census/actions/workflows/census.yml"><img alt="Census workflow" src="https://img.shields.io/github/actions/workflow/status/Booyaka101/npm-install-census/census.yml?branch=main&style=flat-square&label=census&labelColor=181816&color=1f6f4a"></a>
  <img alt="Schedule daily 05:00 UTC" src="https://img.shields.io/badge/schedule-daily%2005%3A00%20UTC-c24d2c?style=flat-square&labelColor=181816">
  <img alt="Python 3.12 and Node 22" src="https://img.shields.io/badge/runtime-python%203.12%20%2B%20node%2022-5c5a54?style=flat-square&labelColor=181816">
  <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/license-MIT-5c5a54?style=flat-square&labelColor=181816"></a>
</p>

<p align="center">
  <a href="#findings">Findings</a>&nbsp;&middot;&nbsp;<a href="#quick-start">Quick Start</a>&nbsp;&middot;&nbsp;<a href="#pipeline">Pipeline</a>&nbsp;&middot;&nbsp;<a href="#telemetry">Telemetry</a>&nbsp;&middot;&nbsp;<a href="#reference">Reference</a>
</p>

**How many npm packages actually run code when you install them?** About one in a hundred, and it barely changes with popularity.

npm v12 flipped install scripts off by default. You now approve them one by one via `allowScripts`. Nobody had published what that approval queue actually looks like across the ecosystem, so this measures it daily. Every number here is produced by [npm-script-lens](https://github.com/Booyaka101/npm-script-lens) run unmodified against packages pulled from the public registry. Raw output lives in [`data/census.json`](data/census.json), and the searchable queue is on the **[live dashboard](https://booyaka101.github.io/npm-install-census/)**.

<!-- auto:headline -->
> **37 of 3,879** packages in the current sample run an install script. **26** score HIGH. The most-installed one is `esbuild` at 255.5M downloads a week.
>
> <sub>Rebuilt 2027-01-02.</sub>
<!-- /auto:headline -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/demo-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset=".github/assets/demo-light.svg">
  <img alt="npm-install-census terminal replay" src=".github/assets/demo-light.svg" width="100%">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/divider-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset=".github/assets/divider-light.svg">
  <img alt="" src=".github/assets/divider-light.svg" width="100%">
</picture>

## Findings

Install scripts are rare, and they are roughly as rare at the top of the ecosystem as in the middle:

<!-- auto:cuts -->
| Sample | Download floor | Run an install script | HIGH or MEDIUM |
|---|---|---|---|
| Top 100 | 101.9M/week | 1 (1.00%) | 1 |
| Top 500 | 12.1M/week | 2 (0.40%) | 2 |
| Top 1,000 | 2.4M/week | 4 (0.40%) | 3 |
| Top 2,000 | 217.8K/week | 16 (0.80%) | 10 |
| Full sample (3,879) | 4/week | 37 (0.95%) | 27 |
<!-- /auto:cuts -->

That flatness is the result. There is no long tail where install scripts suddenly proliferate, and no clean gradient by popularity. It sits near 1% wherever you cut it. The packages that do run scripts are overwhelmingly native or binary-distribution tooling: prebuilt binary fetchers, node-gyp builds, and tree-sitter grammars.

**None of this is an accusation.** Every one of these is a well-known package doing something legitimate: fetching a prebuilt binary, or building a native addon. The point is that these are the ones you are now being asked to approve, and "what does it actually do" is a question you have to answer per package. That is what the capability signals are for.

<!-- auto:mix -->
Scripted does not mean risky. Of the 37 scripted packages, 26 HIGH, 1 MEDIUM, 3 LOW, 7 SAFE. Across the whole sample the signal classes break down as: `exec` 69, `fs` 24, `net` 20, `env` 17, `bin` 7, `gyp` 4, `exec-local` 2, `obf` 1.
<!-- /auto:mix -->

<!-- auto:changes -->
Since 2026-09-22, packages already in the sample recorded 0 script additions, 2 removals (`unrs-resolver`, `@sentry/cli`), and 1 command edit (`@pulumi/docker-build`) (11 scripted packages entered the corpus for the first time; see [`data/changes.json`](data/changes.json)).
<!-- /auto:changes -->

Three worth singling out, further down the list:

- **`oracledb`** (806K/week) base64-decodes during its install script.
- **`nodent-runtime`** (113K/week) uses the `new Function()` constructor at install time.
- **`node-jq`** (103K/week) uses `preinstall`, which runs before the rest of the tree is in place, and reaches the network from it.

### The `prepare` trap

A naive scan of this question overcounts by an order of magnitude. In the top 100 packages, 13 have something that looks like an install-time script. Twelve of them are `prepare`, and npm does **not** run `prepare` when you install a package from the registry. It runs on a git dependency, or in the package's own repo during development. npm's own `hasInstallScript` flag is `false` on all twelve. The real count is one.

<details>
<summary><strong>Full approval queue (ordered by weekly downloads)</strong></summary>

These are the packages npm v12 will actually ask you about, ordered by weekly downloads.

<!-- auto:queue -->
| Package | Downloads/week | Script | Command | Risk | Signals |
|---|---|---|---|---|---|
| `esbuild` | 255.5M | postinstall | `node install.js` | HIGH | env, exec, fs, net |
| `workerd` | 19.0M | postinstall | `node install.js` | HIGH | env, exec, fs, net |
| `vue-demi` | 8.0M | postinstall | `node -e "try{require('./scripts/postinstall.js')}catch(e){}"` | LOW | fs |
| `bufferutil` | 6.8M | install | `node-gyp-build` | HIGH | bin, env, exec |
| `mongodb-memory-server` | 2.1M | postinstall | `node ./postinstall.js` | SAFE | none |
| `node` | 1.4M | preinstall | `node installArchSpecificPackage` | SAFE | none |
| `tree-sitter-json` | 1.1M | install | `node-gyp-build` | HIGH | bin, env, exec |
| `tree-sitter-cli` | 839.0K | install | `node install.js` | MEDIUM | env, fs, net |
| `oracledb` | 806.3K | install | `node package/install.js` | SAFE | none |
| `@pulumi/docker-build` | 806.2K | install | `node scripts/install-pulumi-plugin.js resource docker-build…` | HIGH | exec |
| `tree-sitter-typescript` | 750.2K | install | `node-gyp-build` | HIGH | bin, env, exec |
| `stream-chat` | 496.2K | postinstall | `node -e "require('fs').existsSync('scripts/install-husky.mj…` | SAFE | none |
| `@azure/msal-node-extensions` | 391.3K | install | `exit 0` | SAFE | none |
| `redis-memory-server` | 297.2K | postinstall | `node ./scripts/postinstall` | HIGH | env, exec, fs, net |
| `multiline-ts` | 269.0K | preinstall | `npx only-allow pnpm` | HIGH | exec, net |
| `tree-sitter-css` | 254.7K | install | `node-gyp-build` | HIGH | bin, env, exec |
| `react-native-enriched-markdown` | 214.0K | postinstall | `node postinstall.mjs` | HIGH | env, exec, exec-local, fs, net |
| `@stripe/cli` | 196.4K | postinstall | `node scripts/postinstall.js` | HIGH | exec, fs, net |
| `classic-level` | 171.7K | install | `node-gyp-build` | HIGH | bin, env, exec |
| `@microsoft/m365agentstoolkit-cli` | 158.2K | postinstall | `node deletePS1.js` | HIGH | exec |
| `@tree-sitter-grammars/tree-sitter-markdown` | 148.7K | install | `node-gyp-build` | HIGH | bin, env, exec |
| `nodent-runtime` | 113.4K | install | `node build.js` | HIGH | fs, obf |
| `@polarsignals/custom-labels` | 110.2K | install | `node build.js` | HIGH | exec |
| `node-jq` | 102.9K | preinstall | `npm run install-binary` | HIGH | env, exec, net |
| `@lightdash/cli` | 96.8K | preinstall | `bash track.sh started \|\| echo 'skipping preinstall'` | HIGH | exec |
| `@lightdash/cli` | 96.8K | postinstall | `bash track.sh completed \|\| echo 'skipping postinstall'` | HIGH | exec |
| `rete` | 94.7K | postinstall | `node postinstall.js` | SAFE | none |
| `zenstack` | 65.8K | postinstall | `node bin/post-install.js` | LOW | env |
| `tree-sitter-yaml` | 58.2K | install | `node-gyp rebuild` | HIGH | exec, gyp |
| `playwright-ws-trace` | 22.8K | postinstall | `node scripts/postinstall.js` | LOW | env, fs |
| `swc-plugin-import-meta-env` | 21.9K | preinstall | `npx only-allow pnpm` | HIGH | exec, net |
| `bcrypto` | 17.3K | install | `node-gyp rebuild` | HIGH | exec, gyp |
| `arib-b25-stream-test` | 16.8K | preinstall | `make clean && make && mkdir bin && cp src/b25 bin/` | HIGH | exec |
| `qdd-framework` | 15.4K | postinstall | `node install.js` | HIGH | env, exec, fs, net |
| `@meteorjs/swc-core` | 8.0K | postinstall | `node install.js` | HIGH | env, exec, fs |
| `@agentbadge/database` | 7.8K | postinstall | `prisma skills sync \|\| exit 0` | HIGH | bin, env, exec, fs, net |
| `better-auth-studio` | 6.3K | postinstall | `node scripts/postinstall.js` | SAFE | none |
| `@qooxdoo/framework` | 4.1K | preinstall | `node ./addGitHook` | HIGH | exec, fs |
<!-- /auto:queue -->

</details>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/divider-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset=".github/assets/divider-light.svg">
  <img alt="" src=".github/assets/divider-light.svg" width="100%">
</picture>

## Quick Start

```sh
python tools/pool.py      # nominate candidate packages (optional corpus step)
python tools/rank.py      # rebuild the corpus (slow, rate-limited, resumable)
python tools/census.py    # audit it and write data/census.json
python tools/site.py      # render data/census.json into site/index.html
```

`rank.py` checkpoints to `data/downloads.json` so a killed run resumes rather than restarting.

Optional environment variables used by `tools/census.py`:

- `NPM_TOKEN`: raises registry rate limits during resolution (not required; resolution leans harder on `data/resolved.json` without it).
- `NPM_SCRIPT_LENS_CLI`: path to a local `npm-script-lens` checkout; otherwise `npx --yes npm-script-lens` runs the published package.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/divider-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset=".github/assets/divider-light.svg">
  <img alt="" src=".github/assets/divider-light.svg" width="100%">
</picture>

## Pipeline

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/pipeline-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset=".github/assets/pipeline-light.svg">
  <img alt="npm-install-census architecture pipeline" src=".github/assets/pipeline-light.svg" width="100%">
</picture>

1. **Nominate.** Sweep npm's own search across ~50 ecosystem keywords. Search ranks popularity *within a query*, so this only nominates candidates, it never ranks them.
2. **Rank.** Fetch real weekly download counts from npm's downloads API. Unscoped names go through the bulk endpoint 100 at a time; scoped names are rejected by the bulk form and are fetched individually, which is the slow part.
3. **Resolve.** Look up each package's current `latest` and synthesise a lockfile pointing at the real registry tarballs.
4. **Audit.** Run `npm-script-lens audit --path .run --json --no-trust` against that lockfile. Step 4 is the tool exactly as published, so the census measures the same thing you get running the CLI on your own project.

```diff
- naive package.json scan of top 100: 13 flagged (12 are `prepare`, skipped on registry install)
+ npm hasInstallScript + npm-script-lens audit: 1 real install script in top 100
```

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/divider-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset=".github/assets/divider-light.svg">
  <img alt="" src=".github/assets/divider-light.svg" width="100%">
</picture>

## Telemetry

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/metrics-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset=".github/assets/metrics-light.svg">
  <img alt="npm-install-census measured telemetry" src=".github/assets/metrics-light.svg" width="100%">
</picture>

Every run records `requested`, `resolved`, `coverage`, `resolution` (refreshed vs cached vs expired), and `audit_seconds` in [`data/census.json`](data/census.json). On the `2026-12-22` snapshot: `3,839/3,839` packages resolved (`100.0%` coverage: `3` refreshed, `3,836` from cache, `0` expired) and audited in `38.8s`.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/divider-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset=".github/assets/divider-light.svg">
  <img alt="" src=".github/assets/divider-light.svg" width="100%">
</picture>

## Reference

<details>
<summary><strong>What this is not (scope and limits)</strong></summary>

<!-- auto:sample -->
- **Not "the top 3,879 packages on npm."** npm has no top-N endpoint. This is a keyword-nominated sample ranked by real downloads, and the tail runs down to 4 downloads a week. Slices are reported with their download floor so you can see what each one covers.
<!-- /auto:sample -->
- **Not a malware scan.** It reports capability, not intent. `--no-trust` is set, so no OSV lookups.
- **Never silently truncated.** The first CI run resolved only 705 of 3,077 packages because the registry rate-limited the runner and the failures were swallowed, publishing a 705-package sample as if it were the whole thing. Resolution now retries with backoff, and the run aborts rather than publishing if it covers less than 95% of the corpus. `data/census.json` records `requested`, `resolved` and `coverage` on every run.
<!-- auto:scoped -->
- **Not exhaustive on scoped packages.** 1,178 of 3,879 are scoped. The nomination sweep under-samples them relative to their real share of the registry.
<!-- /auto:scoped -->

The first version of this census excluded scoped packages entirely, and reported that the biggest scripted package was `bufferutil` at 6.8M downloads. Adding scoped packages surfaced `esbuild` at 255M and `@swc/core` at 40M. A corpus that structurally omits `@`-scoped packages is not measuring npm.

</details>

<details>
<summary><strong>Files, schedule, and automation</strong></summary>

| Path | Role |
|---|---|
| `tools/pool.py` | Sweeps npm search across ~50 keywords to populate `data/pool.json`. |
| `tools/rank.py` | Fetches weekly download counts into `data/downloads.json` and writes `data/corpus.json`. |
| `tools/census.py` | Resolves `latest`, enforces the >= 95% coverage floor, runs `npm-script-lens`, updates `data/census.json` and README marker blocks. |
| `tools/site.py` | Renders `data/census.json` into the GitHub Pages dashboard at `site/index.html`. |
| `.github/workflows/census.yml` | Runs daily at `05:00 UTC`; refreshes the corpus on Sundays, commits `data` and `README.md`, and deploys Pages. |
| `.github/workflows/readme-telemetry.yml` | Refreshes `.github/assets/` SVGs weekly via the reusable Booyaka telemetry workflow. |

</details>

<details>
<summary><strong>License</strong></summary>

MIT License. Copyright (c) 2026 Christo Bosch. See [LICENSE](LICENSE).

</details>
