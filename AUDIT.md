# ChatOS security audit

Date: 26 December 2026. Commit audited: `b8033b33f40494855dff2f3d934135c5e7b9363e` (v1.0.1), identical to the earlier reviewed `b8033b3`.
Nothing from this repo or its packages was run during the audit.

## Result: GO

No malware, backdoor, data theft or known vulnerability was found. "Clean" means no problem was found by the checks below; it is not a guarantee.

| Verdict | Packages |
|---|---|
| clean | 182 |
| verified origin only (contains compiled code that cannot be source-reviewed) | 120 |
| suspicious | 0 |
| not checked | 0 |

## The app's own code

All first-party files were read.

- No hidden data sending, backdoors, obfuscation or unexpected credential access.
- The server contacts Meta/Instagram. It contacts other services only if you use them: Anthropic (with your key), Cloudflare Workers AI (if you use an AI feature without a key), ntfy.sh (if you set a topic) and webhooks you configure. Nothing is sent to the author.
- Tokens are encrypted at rest, sessions are hashed, and Meta webhooks are signature-checked.

Weaknesses found (design issues, not malware):

1. Anyone who messages the account can guess a test code (`AC-` plus 3 digits, 900 possibilities) and trigger the draft version of an automation. Keep nothing private in drafts.
2. Some contact and inbox pages don't check which brand a record belongs to. This matters only with several brands or brand-limited access.
3. An AI client that connects without naming a permission is offered "Full control" by default. An admin must still approve it.
4. The README's Deploy button points to the original repo, not this fork. Don't use it.

## How packages were checked

| Check | Result |
|---|---|
| Tarball hash against the lockfile | 296 of 296 downloads match. The other 6 entries are bundled inside `@tailwindcss/oxide-wasm32-wasi`; every file matches the registry copy. |
| npm registry signatures | Valid for all 301 distinct package versions |
| Build provenance | Valid for 177 entries, including certificate chain, transparency-log signature and source repo. The other 125 publish none. |
| npm audit data | 0 advisories |
| OSV.dev, full npm database (234,866 records, 226,412 malware; includes GitHub advisories) | 0 match these versions. Known-bad test versions were detected correctly. |
| December 2026 malware records | 1,337 names, none used here |
| Deprecated, aliased or lookalike names | None deprecated or aliased; no December malware name is one letter away from a package here |
| Install scripts | 2 real ones (`esbuild`, `workerd`), both read |
| Published in the last 14 days | 12, all with valid provenance. Changes from the previous version were compared for 7; the other 5 are `workerd` binaries |

## Limits of this audit

- Compiled code was not reviewed. For those packages only the hash, signature, publisher and any provenance were verified. The `typescript`, `lightningcss` and `fsevents` binaries have no provenance, so they rest on npm's signature and the publisher account alone.
- Package source was scanned automatically (about 24,500 files). Hits not explained by a package's purpose were opened, but not every line of every package was read. For repeated hits, representative matches were read.
- Documentation, source maps and text inside binaries were not scanned.
- Libraries that `wrangler` and `miniflare` copy into their own files were not checked individually for known vulnerabilities.
- GitHub's advisory site was not queried directly. Its reviewed advisories were checked through OSV.
- The commit itself is not verified as signed on GitHub.
- New malware can be discovered later. This audit covers only the commit and lockfile above.

## Test results (after the audit was approved)

| Check | Result |
|---|---|
| `npm ci` | Passed; lockfile unchanged; 0 vulnerabilities |
| `npm run typecheck` | Passed |
| `npm run build:server` | Passed (one bundle-size warning) |
| `npm test` | 10 of 10 passed |
| `npm run check:secrets` | Passed |

Password hashing (PBKDF2-SHA256, 100,000 iterations) used about 16 ms of CPU in `workerd`, Cloudflare's own runtime, on this test machine. The Workers Free limit is 10 ms per request, so sign-in, first setup and password changes could fail with error 1102. Cloudflare allows some occasional overrun, without saying how much, so only a real deployment can settle it. No security code was changed.

## Every package

"Provenance" is an addition to the requested columns. Hash, signature and advisory checks passed for every row.

| # | Name | Version | Hash OK | Advisories | Provenance | Install script | Findings | Verdict |
|---|---|---|---|---|---|---|---|---|
| 1 | `@anthropic-ai/sdk` | 1.14.0 | yes | none | verified | none | scan hits explained: IP-like text, child process, env, network, wallet words | clean |
| 2 | `@babel/runtime` | 7.29.15 | yes | none | verified | none | scan hits explained: eval | clean |
| 3 | `@cloudflare/kv-asset-handler` | 0.5.1 | yes | none | verified | none | - | clean |
| 4 | `@cloudflare/unenv-preset` | 2.16.2 | yes | none | verified | none | scan hits explained: child process | clean |
| 5 | `@cloudflare/workerd-darwin-64` | 1.20261217.1 | yes | none | verified | none | compiled code inside, not reviewed; **published in last 14 days** (2026-12-18) | verified origin only |
| 6 | `@cloudflare/workerd-darwin-arm64` | 1.20261217.1 | yes | none | verified | none | compiled code inside, not reviewed; **published in last 14 days** (2026-12-18) | verified origin only |
| 7 | `@cloudflare/workerd-linux-64` | 1.20261217.1 | yes | none | verified | none | compiled code inside, not reviewed; **published in last 14 days** (2026-12-18) | verified origin only |
| 8 | `@cloudflare/workerd-linux-arm64` | 1.20261217.1 | yes | none | verified | none | compiled code inside, not reviewed; **published in last 14 days** (2026-12-18) | verified origin only |
| 9 | `@cloudflare/workerd-windows-64` | 1.20261217.1 | yes | none | verified | none | compiled code inside, not reviewed; **published in last 14 days** (2026-12-18) | verified origin only |
| 10 | `@cloudflare/workers-types` | 5.20261217.1 | yes | none | verified | none | scan hits explained: IP-like text, network; **published in last 14 days** (2026-12-18) | clean |
| 11 | `@cloudflare/workers-utils` | 0.67.1 | yes | none | verified | none | scan hits explained: base64, child process, credential-file names, env, eval, network; compiled code inside, not reviewed; **published in last 14 days** (2026-12-21) | verified origin only |
| 12 | `@cspotcode/source-map-support` | 0.8.1 | yes | none | none | none | scan hits explained: eval, network | clean |
| 13 | `@jridgewell/trace-mapping` | 0.3.9 | yes | none | none | none | - (at `node_modules/@cspotcode/source-map-support/node_modules/@jridgewell/trace-mapping`) | clean |
| 14 | `@emnapi/core` | 2.0.0-beta.2 | yes | none | verified | none | scan hits explained: eval, network | clean |
| 15 | `@emnapi/runtime` | 2.0.0-beta.2 | yes | none | verified | none | scan hits explained: eval | clean |
| 16 | `@emnapi/wasi-threads` | 2.2.0 | yes | none | verified | none | - | clean |
| 17 | `@esbuild/aix-ppc64` | 0.28.2 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 18 | `@esbuild/android-arm` | 0.28.2 | yes | none | verified | none | scan hits explained: env, eval; compiled code inside, not reviewed | verified origin only |
| 19 | `@esbuild/android-arm64` | 0.28.2 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 20 | `@esbuild/android-x64` | 0.28.2 | yes | none | verified | none | scan hits explained: env, eval; compiled code inside, not reviewed | verified origin only |
| 21 | `@esbuild/darwin-arm64` | 0.28.2 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 22 | `@esbuild/darwin-x64` | 0.28.2 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 23 | `@esbuild/freebsd-arm64` | 0.28.2 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 24 | `@esbuild/freebsd-x64` | 0.28.2 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 25 | `@esbuild/linux-arm` | 0.28.2 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 26 | `@esbuild/linux-arm64` | 0.28.2 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 27 | `@esbuild/linux-ia32` | 0.28.2 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 28 | `@esbuild/linux-loong64` | 0.28.2 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 29 | `@esbuild/linux-mips64el` | 0.28.2 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 30 | `@esbuild/linux-ppc64` | 0.28.2 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 31 | `@esbuild/linux-riscv64` | 0.28.2 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 32 | `@esbuild/linux-s390x` | 0.28.2 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 33 | `@esbuild/linux-x64` | 0.28.2 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 34 | `@esbuild/netbsd-arm64` | 0.28.2 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 35 | `@esbuild/netbsd-x64` | 0.28.2 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 36 | `@esbuild/openbsd-arm64` | 0.28.2 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 37 | `@esbuild/openbsd-x64` | 0.28.2 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 38 | `@esbuild/openharmony-arm64` | 0.28.2 | yes | none | verified | none | scan hits explained: env, eval; compiled code inside, not reviewed | verified origin only |
| 39 | `@esbuild/sunos-x64` | 0.28.2 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 40 | `@esbuild/win32-arm64` | 0.28.2 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 41 | `@esbuild/win32-ia32` | 0.28.2 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 42 | `@esbuild/win32-x64` | 0.28.2 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 43 | `@fontsource-variable/inter` | 5.3.0 | yes | none | verified | none | - | clean |
| 44 | `@hono/node-server` | 2.1.13 | yes | none | verified | none | diff from previous version read; scan hits explained: network; **published in last 14 days** (2026-12-15) | clean |
| 45 | `@img/colour` | 1.1.0 | yes | none | verified | none | - | clean |
| 46 | `@img/sharp-darwin-arm64` | 0.35.5 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 47 | `@img/sharp-darwin-x64` | 0.35.5 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 48 | `@img/sharp-freebsd-wasm32` | 0.35.5 | yes | none | verified | none | - | clean |
| 49 | `@img/sharp-libvips-darwin-arm64` | 1.3.4 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 50 | `@img/sharp-libvips-darwin-x64` | 1.3.4 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 51 | `@img/sharp-libvips-linux-arm` | 1.3.4 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 52 | `@img/sharp-libvips-linux-arm64` | 1.3.4 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 53 | `@img/sharp-libvips-linux-ppc64` | 1.3.4 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 54 | `@img/sharp-libvips-linux-riscv64` | 1.3.4 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 55 | `@img/sharp-libvips-linux-s390x` | 1.3.4 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 56 | `@img/sharp-libvips-linux-x64` | 1.3.4 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 57 | `@img/sharp-libvips-linuxmusl-arm64` | 1.3.4 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 58 | `@img/sharp-libvips-linuxmusl-x64` | 1.3.4 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 59 | `@img/sharp-linux-arm` | 0.35.5 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 60 | `@img/sharp-linux-arm64` | 0.35.5 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 61 | `@img/sharp-linux-ppc64` | 0.35.5 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 62 | `@img/sharp-linux-riscv64` | 0.35.5 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 63 | `@img/sharp-linux-s390x` | 0.35.5 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 64 | `@img/sharp-linux-x64` | 0.35.5 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 65 | `@img/sharp-linuxmusl-arm64` | 0.35.5 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 66 | `@img/sharp-linuxmusl-x64` | 0.35.5 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 67 | `@img/sharp-wasm32` | 0.35.5 | yes | none | verified | none | scan hits explained: dynamic require, env, eval, network; compiled code inside, not reviewed | verified origin only |
| 68 | `@emnapi/runtime` | 1.11.3 | yes | none | verified | none | scan hits explained: eval (at `node_modules/@img/sharp-wasm32/node_modules/@emnapi/runtime`) | clean |
| 69 | `@img/sharp-webcontainers-wasm32` | 0.35.5 | yes | none | verified | none | - | clean |
| 70 | `@img/sharp-win32-arm64` | 0.35.5 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 71 | `@img/sharp-win32-ia32` | 0.35.5 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 72 | `@img/sharp-win32-x64` | 0.35.5 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 73 | `@jridgewell/gen-mapping` | 0.3.13 | yes | none | none | none | - | clean |
| 74 | `@jridgewell/remapping` | 2.3.5 | yes | none | none | none | - | clean |
| 75 | `@jridgewell/resolve-uri` | 3.1.3 | yes | none | none | none | - | clean |
| 76 | `@jridgewell/sourcemap-codec` | 1.6.0 | yes | none | none | none | - | clean |
| 77 | `@jridgewell/trace-mapping` | 0.3.31 | yes | none | none | none | - | clean |
| 78 | `@napi-rs/wasm-runtime` | 1.2.6 | yes | none | verified | none | scan hits explained: env, eval | clean |
| 79 | `@opentelemetry/api` | 1.10.0 | yes | none | verified | none | - | clean |
| 80 | `@oxc-project/types` | 0.156.0 | yes | none | verified | none | - | clean |
| 81 | `@poppinss/colors` | 4.1.6 | yes | none | verified | none | - | clean |
| 82 | `@poppinss/dumper` | 0.6.5 | yes | none | verified | none | - | clean |
| 83 | `@poppinss/exception` | 1.2.3 | yes | none | verified | none | - | clean |
| 84 | `@reduxjs/toolkit` | 2.15.0 | yes | none | verified | none | scan hits explained: network, wallet words | clean |
| 85 | `@rolldown/binding-android-arm-eabi` | 1.2.19 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 86 | `@rolldown/binding-android-arm64` | 1.2.19 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 87 | `@rolldown/binding-darwin-arm64` | 1.2.19 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 88 | `@rolldown/binding-darwin-x64` | 1.2.19 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 89 | `@rolldown/binding-freebsd-x64` | 1.2.19 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 90 | `@rolldown/binding-linux-arm-gnueabihf` | 1.2.19 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 91 | `@rolldown/binding-linux-arm64-gnu` | 1.2.19 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 92 | `@rolldown/binding-linux-arm64-musl` | 1.2.19 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 93 | `@rolldown/binding-linux-ppc64-gnu` | 1.2.19 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 94 | `@rolldown/binding-linux-s390x-gnu` | 1.2.19 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 95 | `@rolldown/binding-linux-x64-gnu` | 1.2.19 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 96 | `@rolldown/binding-linux-x64-musl` | 1.2.19 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 97 | `@rolldown/binding-openharmony-arm64` | 1.2.19 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 98 | `@rolldown/binding-wasm32-wasi` | 1.2.19 | yes | none | verified | none | scan hits explained: env, network; compiled code inside, not reviewed | verified origin only |
| 99 | `@rolldown/binding-win32-arm64-msvc` | 1.2.19 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 100 | `@rolldown/binding-win32-x64-msvc` | 1.2.19 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 101 | `@rolldown/pluginutils` | 1.1.1 | yes | none | verified | none | - | clean |
| 102 | `@sindresorhus/is` | 7.2.0 | yes | none | none | none | - | clean |
| 103 | `@speed-highlight/core` | 1.2.24 | yes | none | verified | none | - | clean |
| 104 | `@stablelib/base64` | 1.0.1 | yes | none | none | none | - | clean |
| 105 | `@standard-schema/spec` | 1.1.0 | yes | none | verified | none | - | clean |
| 106 | `@standard-schema/utils` | 0.3.0 | yes | none | verified | none | - | clean |
| 107 | `@tailwindcss/node` | 4.3.5 | yes | none | verified | none | - | clean |
| 108 | `@tailwindcss/oxide` | 4.3.5 | yes | none | verified | none | scan hits explained: child process | clean |
| 109 | `@tailwindcss/oxide-android-arm64` | 4.3.5 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 110 | `@tailwindcss/oxide-darwin-arm64` | 4.3.5 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 111 | `@tailwindcss/oxide-darwin-x64` | 4.3.5 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 112 | `@tailwindcss/oxide-freebsd-x64` | 4.3.5 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 113 | `@tailwindcss/oxide-linux-arm-gnueabihf` | 4.3.5 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 114 | `@tailwindcss/oxide-linux-arm64-gnu` | 4.3.5 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 115 | `@tailwindcss/oxide-linux-arm64-musl` | 4.3.5 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 116 | `@tailwindcss/oxide-linux-x64-gnu` | 4.3.5 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 117 | `@tailwindcss/oxide-linux-x64-musl` | 4.3.5 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 118 | `@tailwindcss/oxide-wasm32-wasi` | 4.3.5 | yes | none | verified | none | scan hits explained: IP-like text, env, eval, network; compiled code inside, not reviewed | verified origin only |
| 119 | `@emnapi/core` | 1.11.3 | bundled, matches registry copy | none | verified | none | - (at `node_modules/@tailwindcss/oxide-wasm32-wasi/node_modules/@emnapi/core`) | clean |
| 120 | `@emnapi/runtime` | 1.11.3 | bundled, matches registry copy | none | verified | none | scan hits explained: eval (at `node_modules/@tailwindcss/oxide-wasm32-wasi/node_modules/@emnapi/runtime`) | clean |
| 121 | `@emnapi/wasi-threads` | 1.2.3 | bundled, matches registry copy | none | verified | none | - (at `node_modules/@tailwindcss/oxide-wasm32-wasi/node_modules/@emnapi/wasi-threads`) | clean |
| 122 | `@napi-rs/wasm-runtime` | 1.2.2 | bundled, matches registry copy | none | verified | none | - (at `node_modules/@tailwindcss/oxide-wasm32-wasi/node_modules/@napi-rs/wasm-runtime`) | clean |
| 123 | `@tybys/wasm-util` | 0.10.3 | bundled, matches registry copy | none | none | none | - (at `node_modules/@tailwindcss/oxide-wasm32-wasi/node_modules/@tybys/wasm-util`) | clean |
| 124 | `tslib` | 2.8.1 | bundled, matches registry copy | none | none | none | - (at `node_modules/@tailwindcss/oxide-wasm32-wasi/node_modules/tslib`) | clean |
| 125 | `@tailwindcss/oxide-win32-arm64-msvc` | 4.3.5 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 126 | `@tailwindcss/oxide-win32-x64-msvc` | 4.3.5 | yes | none | verified | none | compiled code inside, not reviewed | verified origin only |
| 127 | `@tailwindcss/vite` | 4.3.5 | yes | none | verified | none | - | clean |
| 128 | `@tybys/wasm-util` | 0.10.5 | yes | none | none | none | scan hits explained: env, network | clean |
| 129 | `@types/d3-array` | 3.2.2 | yes | none | none | none | - | clean |
| 130 | `@types/d3-color` | 3.1.3 | yes | none | none | none | - | clean |
| 131 | `@types/d3-drag` | 3.0.7 | yes | none | none | none | - | clean |
| 132 | `@types/d3-ease` | 3.0.2 | yes | none | none | none | - | clean |
| 133 | `@types/d3-interpolate` | 3.0.4 | yes | none | none | none | - | clean |
| 134 | `@types/d3-path` | 3.1.1 | yes | none | none | none | - | clean |
| 135 | `@types/d3-scale` | 4.0.9 | yes | none | none | none | - | clean |
| 136 | `@types/d3-selection` | 3.0.13 | yes | none | none | none | - | clean |
| 137 | `@types/d3-shape` | 3.2.0 | yes | none | none | none | - | clean |
| 138 | `@types/d3-time` | 3.0.4 | yes | none | none | none | - | clean |
| 139 | `@types/d3-timer` | 3.0.2 | yes | none | none | none | - | clean |
| 140 | `@types/d3-transition` | 3.0.9 | yes | none | none | none | - | clean |
| 141 | `@types/d3-zoom` | 3.0.9 | yes | none | none | none | - | clean |
| 142 | `@types/node` | 24.19.5 | yes | none | none | none | scan hits explained: IP-like text, child process, dynamic require, env, eval, network | clean |
| 143 | `@types/qrcode` | 1.5.6 | yes | none | none | none | - | clean |
| 144 | `@types/react` | 19.3.3 | yes | none | none | none | - | clean |
| 145 | `@types/react-dom` | 19.3.0 | yes | none | none | none | - | clean |
| 146 | `@types/use-sync-external-store` | 0.0.6 | yes | none | none | none | - | clean |
| 147 | `@types/ws` | 8.5.10 | yes | none | none | none | scan hits explained: network | clean |
| 148 | `@types/yargs` | 17.0.24 | yes | none | none | none | - | clean |
| 149 | `@types/yargs-parser` | 21.0.3 | yes | none | none | none | scan hits explained: env | clean |
| 150 | `@typescript/typescript-aix-ppc64` | 7.0.2 | yes | none | none | none | scan hits explained: eval, network, wallet words; compiled code inside, not reviewed | verified origin only |
| 151 | `@typescript/typescript-darwin-arm64` | 7.0.2 | yes | none | none | none | scan hits explained: eval, network, wallet words; compiled code inside, not reviewed | verified origin only |
| 152 | `@typescript/typescript-darwin-x64` | 7.0.2 | yes | none | none | none | scan hits explained: eval, network, wallet words; compiled code inside, not reviewed | verified origin only |
| 153 | `@typescript/typescript-freebsd-arm64` | 7.0.2 | yes | none | none | none | scan hits explained: eval, network, wallet words; compiled code inside, not reviewed | verified origin only |
| 154 | `@typescript/typescript-freebsd-x64` | 7.0.2 | yes | none | none | none | scan hits explained: eval, network, wallet words; compiled code inside, not reviewed | verified origin only |
| 155 | `@typescript/typescript-linux-arm` | 7.0.2 | yes | none | none | none | scan hits explained: eval, network, wallet words; compiled code inside, not reviewed | verified origin only |
| 156 | `@typescript/typescript-linux-arm64` | 7.0.2 | yes | none | none | none | scan hits explained: eval, network, wallet words; compiled code inside, not reviewed | verified origin only |
| 157 | `@typescript/typescript-linux-loong64` | 7.0.2 | yes | none | none | none | scan hits explained: eval, network, wallet words; compiled code inside, not reviewed | verified origin only |
| 158 | `@typescript/typescript-linux-mips64el` | 7.0.2 | yes | none | none | none | scan hits explained: eval, network, wallet words; compiled code inside, not reviewed | verified origin only |
| 159 | `@typescript/typescript-linux-ppc64` | 7.0.2 | yes | none | none | none | scan hits explained: eval, network, wallet words; compiled code inside, not reviewed | verified origin only |
| 160 | `@typescript/typescript-linux-riscv64` | 7.0.2 | yes | none | none | none | scan hits explained: eval, network, wallet words; compiled code inside, not reviewed | verified origin only |
| 161 | `@typescript/typescript-linux-s390x` | 7.0.2 | yes | none | none | none | scan hits explained: eval, network, wallet words; compiled code inside, not reviewed | verified origin only |
| 162 | `@typescript/typescript-linux-x64` | 7.0.2 | yes | none | none | none | scan hits explained: eval, network, wallet words; compiled code inside, not reviewed | verified origin only |
| 163 | `@typescript/typescript-netbsd-arm64` | 7.0.2 | yes | none | none | none | scan hits explained: eval, network, wallet words; compiled code inside, not reviewed | verified origin only |
| 164 | `@typescript/typescript-netbsd-x64` | 7.0.2 | yes | none | none | none | scan hits explained: eval, network, wallet words; compiled code inside, not reviewed | verified origin only |
| 165 | `@typescript/typescript-openbsd-arm64` | 7.0.2 | yes | none | none | none | scan hits explained: eval, network, wallet words; compiled code inside, not reviewed | verified origin only |
| 166 | `@typescript/typescript-openbsd-x64` | 7.0.2 | yes | none | none | none | scan hits explained: eval, network, wallet words; compiled code inside, not reviewed | verified origin only |
| 167 | `@typescript/typescript-sunos-x64` | 7.0.2 | yes | none | none | none | scan hits explained: eval, network, wallet words; compiled code inside, not reviewed | verified origin only |
| 168 | `@typescript/typescript-win32-arm64` | 7.0.2 | yes | none | none | none | scan hits explained: eval, network, wallet words; compiled code inside, not reviewed | verified origin only |
| 169 | `@typescript/typescript-win32-x64` | 7.0.2 | yes | none | none | none | scan hits explained: eval, network, wallet words; compiled code inside, not reviewed | verified origin only |
| 170 | `@vitejs/plugin-react` | 6.3.0 | yes | none | verified | none | scan hits explained: env | clean |
| 171 | `@xyflow/react` | 13.0.3 | yes | none | verified | none | - | clean |
| 172 | `@xyflow/system` | 1.0.1 | yes | none | verified | none | scan hits explained: wallet words | clean |
| 173 | `ansi-regex` | 5.0.1 | yes | none | none | none | Sept 2025 attack hit a different version | clean |
| 174 | `ansi-styles` | 4.3.0 | yes | none | none | none | Sept 2025 attack hit a different version | clean |
| 175 | `camelcase` | 5.3.1 | yes | none | none | none | - | clean |
| 176 | `chalk` | 5.3.0 | yes | none | none | none | Sept 2025 attack hit 5.6.1, not this version | clean |
| 177 | `classcat` | 5.0.5 | yes | none | none | none | - | clean |
| 178 | `cliui` | 6.0.0 | yes | none | none | none | - | clean |
| 179 | `clsx` | 2.1.1 | yes | none | none | none | - | clean |
| 180 | `color-convert` | 2.0.1 | yes | none | none | none | Sept 2025 attack hit a different version | clean |
| 181 | `color-name` | 1.1.4 | yes | none | none | none | Sept 2025 attack hit a different version | clean |
| 182 | `cookie` | 1.1.1 | yes | none | none | none | - | clean |
| 183 | `csstype` | 3.2.4 | yes | none | none | none | scan hits explained: wallet words | clean |
| 184 | `d3-array` | 3.2.5 | yes | none | verified | none | - | clean |
| 185 | `d3-color` | 3.1.1 | yes | none | verified | none | - | clean |
| 186 | `d3-dispatch` | 3.0.2 | yes | none | verified | none | - | clean |
| 187 | `d3-drag` | 3.0.1 | yes | none | verified | none | - | clean |
| 188 | `d3-ease` | 3.0.2 | yes | none | verified | none | - | clean |
| 189 | `d3-format` | 3.1.3 | yes | none | verified | none | - | clean |
| 190 | `d3-interpolate` | 3.0.2 | yes | none | verified | none | - | clean |
| 191 | `d3-path` | 3.1.1 | yes | none | verified | none | - | clean |
| 192 | `d3-scale` | 4.0.3 | yes | none | verified | none | - | clean |
| 193 | `d3-selection` | 3.0.1 | yes | none | verified | none | - | clean |
| 194 | `d3-shape` | 3.2.1 | yes | none | verified | none | - | clean |
| 195 | `d3-time` | 3.1.1 | yes | none | verified | none | - | clean |
| 196 | `d3-time-format` | 4.1.1 | yes | none | verified | none | - | clean |
| 197 | `d3-timer` | 3.0.2 | yes | none | verified | none | - | clean |
| 198 | `d3-transition` | 3.0.2 | yes | none | verified | none | - | clean |
| 199 | `d3-zoom` | 3.0.1 | yes | none | verified | none | - | clean |
| 200 | `decamelize` | 1.2.0 | yes | none | none | none | - | clean |
| 201 | `decimal.js-light` | 2.5.1 | yes | none | none | none | scan hits explained: eval | clean |
| 202 | `detect-libc` | 2.1.2 | yes | none | verified | none | scan hits explained: child process | clean |
| 203 | `devtools-protocol` | 0.0.1182435 | yes | none | none | none | scan hits explained: eval, network, wallet words | clean |
| 204 | `dijkstrajs` | 1.0.3 | yes | none | none | none | - | clean |
| 205 | `dotenv` | 16.3.1 | yes | none | none | none | scan hits explained: env | clean |
| 206 | `emoji-regex` | 8.0.0 | yes | none | none | none | - | clean |
| 207 | `enhanced-resolve` | 5.27.0 | yes | none | verified | none | - | clean |
| 208 | `error-stack-parser-es` | 1.0.5 | yes | none | none | none | - | clean |
| 209 | `es-toolkit` | 1.53.2 | yes | none | verified | none | scan hits explained: child process, eval, network | clean |
| 210 | `esbuild` | 0.28.2 | yes | none | verified | `node install.js` (read, OK) | JS and install script read; downloads are hash-checked; scan hits explained: child process, env, network | clean |
| 211 | `eventemitter3` | 5.0.4 | yes | none | none | none | - | clean |
| 212 | `fast-sha256` | 1.3.0 | yes | none | none | none | - | clean |
| 213 | `fdir` | 6.5.0 | yes | none | none | none | - | clean |
| 214 | `find-up` | 4.1.0 | yes | none | none | none | - | clean |
| 215 | `fsevents` | 2.3.3 | yes | none | none | `node-gyp rebuild` in registry data only; no such script or build file in tarball | macOS only; compiled code inside, not reviewed | verified origin only |
| 216 | `get-caller-file` | 2.0.5 | yes | none | none | none | - | clean |
| 217 | `graceful-fs` | 4.2.12 | yes | none | verified | none | code identical to 4.2.11 | clean |
| 218 | `hono` | 4.13.28 | yes | none | verified | none | diff from previous version read; scan hits explained: IP-like text, network; **published in last 14 days** (2026-12-22) | clean |
| 219 | `immer` | 11.2.10 | yes | none | verified | none | - | clean |
| 220 | `internmap` | 2.0.3 | yes | none | none | none | - | clean |
| 221 | `is-fullwidth-code-point` | 3.0.0 | yes | none | none | none | - | clean |
| 222 | `jiti` | 2.7.0 | yes | none | none | none | scan hits explained: dynamic require, env, eval | clean |
| 223 | `json-schema-to-ts` | 3.1.1 | yes | none | none | none | - | clean |
| 224 | `kleur` | 4.1.5 | yes | none | none | none | scan hits explained: env | clean |
| 225 | `lightningcss` | 1.33.0 | yes | none | none | none | scan hits explained: gist link in comment | clean |
| 226 | `lightningcss-android-arm64` | 1.33.0 | yes | none | none | none | compiled code inside, not reviewed | verified origin only |
| 227 | `lightningcss-darwin-arm64` | 1.33.0 | yes | none | none | none | compiled code inside, not reviewed | verified origin only |
| 228 | `lightningcss-darwin-x64` | 1.33.0 | yes | none | none | none | compiled code inside, not reviewed | verified origin only |
| 229 | `lightningcss-freebsd-x64` | 1.33.0 | yes | none | none | none | compiled code inside, not reviewed | verified origin only |
| 230 | `lightningcss-linux-arm-gnueabihf` | 1.33.0 | yes | none | none | none | compiled code inside, not reviewed | verified origin only |
| 231 | `lightningcss-linux-arm64-gnu` | 1.33.0 | yes | none | none | none | compiled code inside, not reviewed | verified origin only |
| 232 | `lightningcss-linux-arm64-musl` | 1.33.0 | yes | none | none | none | compiled code inside, not reviewed | verified origin only |
| 233 | `lightningcss-linux-x64-gnu` | 1.33.0 | yes | none | none | none | compiled code inside, not reviewed | verified origin only |
| 234 | `lightningcss-linux-x64-musl` | 1.33.0 | yes | none | none | none | compiled code inside, not reviewed | verified origin only |
| 235 | `lightningcss-win32-arm64-msvc` | 1.33.0 | yes | none | none | none | compiled code inside, not reviewed | verified origin only |
| 236 | `lightningcss-win32-x64-msvc` | 1.33.0 | yes | none | none | none | compiled code inside, not reviewed | verified origin only |
| 237 | `locate-path` | 5.0.0 | yes | none | none | none | - | clean |
| 238 | `lucide-react` | 1.80.0 | yes | none | verified | none | scan hits explained: IP-like text, base64, wallet words | clean |
| 239 | `magic-string` | 1.4.5 | yes | none | verified | none | - | clean |
| 240 | `miniflare` | 5.20261217.1 | yes | none | verified | none | scan hits explained: IP-like text, child process, credential-file names, dynamic require, env, escapes, eval, network, wallet words; compiled code inside, not reviewed; **published in last 14 days** (2026-12-21) | verified origin only |
| 241 | `zod` | 4.6.6 | yes | none | verified | none | scan hits explained: IP-like text, emoji tests, eval, gist link in comment (at `node_modules/miniflare/node_modules/zod`) | clean |
| 242 | `nanoid` | 3.3.20 | yes | none | verified | none | - | clean |
| 243 | `p-limit` | 2.3.0 | yes | none | none | none | - | clean |
| 244 | `p-locate` | 4.1.0 | yes | none | none | none | - | clean |
| 245 | `p-try` | 2.2.0 | yes | none | none | none | - | clean |
| 246 | `path-exists` | 4.0.0 | yes | none | none | none | - | clean |
| 247 | `path-to-regexp` | 6.3.0 | yes | none | none | none | - | clean |
| 248 | `pathe` | 2.0.3 | yes | none | none | none | - | clean |
| 249 | `picocolors` | 1.1.1 | yes | none | none | none | - | clean |
| 250 | `picomatch` | 4.0.7 | yes | none | none | none | - | clean |
| 251 | `pngjs` | 5.0.0 | yes | none | none | none | scan hits explained: IP-like text, env | clean |
| 252 | `postcss` | 8.5.33 | yes | none | verified | none | - | clean |
| 253 | `qrcode` | 1.5.4 | yes | none | none | none | - | clean |
| 254 | `react` | 19.3.1 | yes | none | verified | none | - | clean |
| 255 | `react-compiler-runtime` | 1.0.0 | yes | none | none | none | - | clean |
| 256 | `react-dom` | 19.3.1 | yes | none | verified | none | - | clean |
| 257 | `react-is` | 19.3.1 | yes | none | verified | none | - | clean |
| 258 | `react-redux` | 9.3.1 | yes | none | verified | none | - | clean |
| 259 | `react-router` | 7.18.7 | yes | none | verified | none | scan hits explained: network | clean |
| 260 | `react-router-dom` | 7.18.7 | yes | none | verified | none | - | clean |
| 261 | `recharts` | 3.11.1 | yes | none | verified | none | scan hits explained: base64, eval, network, wallet words | clean |
| 262 | `redux` | 5.0.1 | yes | none | verified | none | - | clean |
| 263 | `redux-thunk` | 3.1.0 | yes | none | none | none | - | clean |
| 264 | `require-directory` | 2.1.1 | yes | none | none | none | - | clean |
| 265 | `require-main-filename` | 2.0.0 | yes | none | none | none | - | clean |
| 266 | `reselect` | 5.2.0 | yes | none | verified | none | scan hits explained: gist link in comment | clean |
| 267 | `rolldown` | 1.2.19 | yes | none | verified | none | scan hits explained: child process, env, eval, network | clean |
| 268 | `scheduler` | 0.28.0 | yes | none | verified | none | - | clean |
| 269 | `semver` | 7.8.6 | yes | none | verified | none | new file read in full; scan hits explained: IP-like text, env | clean |
| 270 | `set-blocking` | 2.0.0 | yes | none | none | none | - | clean |
| 271 | `set-cookie-parser` | 2.7.3 | yes | none | verified | none | - | clean |
| 272 | `sharp` | 0.35.5 | yes | none | verified | none | scan hits explained: child process, env, network | clean |
| 273 | `source-map-js` | 1.2.4 | yes | none | none | none | - | clean |
| 274 | `standardwebhooks` | 1.3.0 | yes | none | verified | none | - | clean |
| 275 | `string-width` | 4.2.3 | yes | none | none | none | - | clean |
| 276 | `strip-ansi` | 6.0.1 | yes | none | none | none | Sept 2025 attack hit a different version | clean |
| 277 | `supports-color` | 10.2.2 | yes | none | none | none | 10.2.2 is the clean release after the Sept 2025 attack (bad: 10.2.1) | clean |
| 278 | `tailwindcss` | 4.3.5 | yes | none | verified | none | - | clean |
| 279 | `tapable` | 2.3.4 | yes | none | verified | none | scan hits explained: eval | clean |
| 280 | `tiny-invariant` | 1.3.3 | yes | none | none | none | - | clean |
| 281 | `tinyglobby` | 0.2.17 | yes | none | verified | none | - | clean |
| 282 | `ts-algebra` | 2.0.0 | yes | none | none | none | - | clean |
| 283 | `tslib` | 2.9.1 | yes | none | none | none | diff read; Microsoft publisher account changed | clean |
| 284 | `typescript` | 7.0.2 | yes | none | none | none | Microsoft build account, no provenance; scan hits explained: child process, network | clean |
| 285 | `undici` | 8.13.1 | yes | none | verified | none | scan hits explained: IP-like text, base64, network; compiled code inside, not reviewed | verified origin only |
| 286 | `undici-types` | 7.24.6 | yes | none | verified | none | scan hits explained: network | clean |
| 287 | `unenv` | 2.0.0-rc.24 | yes | none | none | none | scan hits explained: IP-like text, child process, dynamic require, eval, network | clean |
| 288 | `use-sync-external-store` | 1.7.0 | yes | none | verified | none | - | clean |
| 289 | `victory-vendor` | 37.4.1 | yes | none | verified | none | - | clean |
| 290 | `vite` | 8.3.8 | yes | none | verified | none | scan hits explained: base64, child process, credential-file names, dynamic require, env, eval, network; compiled code inside, not reviewed | verified origin only |
| 291 | `which-module` | 2.0.1 | yes | none | none | none | - | clean |
| 292 | `workerd` | 1.20261217.1 | yes | none | verified | `node install.js` (read, OK) | JS and install script read; fallback download (rare) is not hash-checked; scan hits explained: IP-like text, child process, credential-file names, env, network, wallet words; **published in last 14 days** (2026-12-18) | clean |
| 293 | `wrangler` | 4.177.0 | yes | none | verified | none | Cloudflare deploy tool; sends usage telemetry to Cloudflare, only when run; scan hits explained: IP-like text, base64, child process, credential-file names, dynamic require, env, eval, gist link in comment, network; compiled code inside, not reviewed; **published in last 14 days** (2026-12-22) | verified origin only |
| 294 | `wrap-ansi` | 6.2.0 | yes | none | none | none | Sept 2025 attack hit a different version | clean |
| 295 | `ws` | 8.23.1 | yes | none | none | none | scan hits explained: network | clean |
| 296 | `y18n` | 4.0.3 | yes | none | none | none | - | clean |
| 297 | `yargs` | 15.4.1 | yes | none | none | none | scan hits explained: gist link in comment | clean |
| 298 | `yargs-parser` | 18.1.3 | yes | none | none | none | scan hits explained: env | clean |
| 299 | `youch` | 4.1.0-beta.10 | yes | none | verified | none | pre-release version; scan hits explained: base64 | clean |
| 300 | `youch-core` | 0.3.3 | yes | none | verified | none | - | clean |
| 301 | `zod` | 4.6.7 | yes | none | verified | none | scan hits explained: IP-like text, emoji tests, eval, gist link in comment | clean |
| 302 | `zustand` | 5.1.0 | yes | none | verified | none | - | clean |

Row count: 302. Lockfile entries (excluding the project itself): 302. They match.
