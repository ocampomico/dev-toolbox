# Dev Toolbox

Small developer utilities that run entirely in the browser. Nothing you paste is stored or sent to a server.

Live at https://www.ocampomico.com/tools/devtoolbox/

![Dev Toolbox showing the JSON formatter with sample data](docs/screenshot.png)

## Tools

- **JSON**: format, minify, sort keys, and validate (errors include the line and column). Converts JSON to CSV (nested objects become dot keys) and CSV to JSON (detects the delimiter, handles quoted fields, optionally reads numbers, booleans, and null), with a table preview.
- **Diff**: compares two JSON documents and lists added, removed, and changed values by path (like `$.user.tags[2]`) with old and new values. Objects are matched by key, so key order is ignored; arrays are matched by index. Includes swap and format-both buttons.
- **Encode**: Base64 (UTF-8 safe, optional URL-safe output, decodes either form) and URL component encoding.
- **JWT**: decodes the header and payload, shows `iat`, `nbf`, and `exp` as dates, and says whether the token is expired or not valid yet. It does not verify signatures.
- **UUID**: generates v4 or v7 (time-ordered) UUIDs in bulk and inspects any UUID's version, variant, and embedded time.
- **Hash**: SHA-1, SHA-256, SHA-384, and SHA-512 digests, or HMACs with a key, through Web Crypto.
- **Regex**: tests a JavaScript regular expression against multi-line text with toggles for the g, i, m, s, u, y and d flags (and v where the browser supports it). Highlights matches, lists each one with its index, length, and numbered and named groups, and previews a replace with `$1`, `$<name>` and `$&`. Syntax errors show as you type. Matching runs in a Web Worker that is stopped after 1 second, so a pattern that backtracks badly cannot freeze the page, and the list stops at 1,000 matches. Includes a short cheat sheet.
- **Cron**: explains a 5-field cron expression or a shortcut like `@daily` in plain English, breaks it down field by field, and lists the next 5 runs in your time zone. Supports lists, ranges, steps, month and day names, 7 for Sunday, and the rule that cron runs on either day field when both are set. Errors name the field that is wrong.
- **Time**: live Unix time, and conversion between seconds, milliseconds, ISO 8601, and any time zone.

## Develop

I use Node 22, the same version Amplify and CI use.

```sh
npm ci
npm run dev     # http://localhost:5173
npm run lint    # oxlint
npm test        # unit tests for src/lib
npm run build   # typecheck, then production build into dist/
```

Production builds assume the app is served from `/tools/devtoolbox/`. Set `BASE_PATH=/` to build for the site root.

## Structure

- `src/lib/`: pure functions for each tool, with no UI imports; covered by `lib.test.ts`.
- `src/workers/`: Web Workers for work that could hang the page, like running a user's regex.
- `src/views/`: one view per tool. All views stay mounted, so input survives switching tabs.

## Deploy

This repo is not deployed on its own. The site lives in [ocampomico/portfolio](https://github.com/ocampomico/portfolio), and its `scripts/build-tools.sh` clones this repo, runs `npm ci && npm run build`, and copies `dist/` into `/tools/devtoolbox/` on ocampomico.com.

CI (`.github/workflows/main.yml`) runs lint, tests, and the build on every push and pull request. After a merge to `main` passes, it calls an Amplify webhook stored in the `AMPLIFY_WEBHOOK_URL` secret, which starts a rebuild of the site so the change goes live. If the secret is not set, that step is skipped.
