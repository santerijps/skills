# Tech stack setup

Use this only after the user has confirmed the stack in Phase 2. Change what they changed.

## 1. Check the toolchain first

Run `bun --version` and `bun --help`. Upgrade with `bun upgrade` if it is older than the
latest release. Do not assume a subcommand exists: if `bun lint` is not listed as a built-in
command, use the fallback in step 4.

## 2. Project layout (client-only app)

```
.
├── .editorconfig
├── .github/workflows/pages.yml
├── .gitignore            # node_modules, dist
├── bunfig.toml
├── package.json
├── tsconfig.json
├── docs/
│   ├── spec.md
│   └── design/
├── src/
│   ├── index.html        # entry point, links favicon.svg, styles.css, main.tsx
│   ├── favicon.svg
│   ├── styles.css
│   ├── main.tsx
│   └── ...
└── test/
    └── *.test.ts
```

Add `server/` (Bun HTTP server) only if the plan needs a backend.

## 3. Scaffold

```bash
bun init -y            # then delete what you don't need from the generated files
bun add preact
bun add -d @types/bun
```

Copy from this skill's `assets/`: `.editorconfig`, `bunfig.toml`, `tsconfig.json`,
`favicon.svg` (then make it fit the app) and `.github/workflows/pages.yml`.

`package.json` scripts:

```json
{
	"scripts": {
		"dev": "bun ./src/index.html",
		"build": "bun build ./src/index.html --outdir dist --minify"
	}
}
```

- `bun run dev` serves the app with hot reload; `bun run build` bundles HTML, CSS, TS and
  assets into `dist/` with relative URLs, so it works under a GitHub Pages project path.
- Use `bun run build`, not `bun build`: the built-in `bun build` command wins over a script
  of the same name.
- Write at least one test straight away: `bun test` fails when it finds no test files.

## 4. Formatting, linting, checking, testing

| Command        | What it does                                                     |
| -------------- | ---------------------------------------------------------------- |
| `bun fmt`      | Formats JS/TS/CSS/HTML/JSON/YAML/Markdown using `bunfig.toml [fmt]` and `.editorconfig`. `--check` in CI. |
| `bun lint`     | Lints the project.                                                |
| `bun check`    | Type-checks using `tsconfig.json`, same errors as `tsc`.          |
| `bun test`     | Runs `*.test.ts(x)` files.                                        |
| `bun run build`| Production bundle into `dist/`.                                   |

**Lint fallback:** if `bun lint` is not a built-in on the installed Bun, add a script so the
same command still works (Bun runs a package script when no built-in matches):

```bash
bun add -d oxlint
bun pm pkg set scripts.lint="oxlint src test"
```

## 5. Preact, with React as a fallback

`tsconfig.json` sets `"jsxImportSource": "preact"`. Import hooks from `preact/hooks`.

Only if a required library imports `react`, alias it to Preact's compat layer instead of
adding React:

```bash
bun add react@npm:@preact/compat react-dom@npm:@preact/compat
```

Switch to real React only if compat breaks that library, and tell the user why.

## 6. Hosting

- **Frontend → GitHub Pages.** `pages.yml` runs fmt/lint/check/test/build on every push and
  PR and deploys `dist/` from `main`. The user must set *Settings → Pages → Source* to
  *GitHub Actions* once.
- For client-side routing on Pages, prefer hash routes (`#/settings`) — Pages has no SPA
  rewrite. (Alternative: copy `index.html` to `404.html` at build time.)
- **Backend → Render** (only when needed). A Bun web service with build command
  `bun install` and start command `bun run server/index.ts`, listening on `process.env.PORT`.
  Configure CORS for the Pages origin only. Keep secrets in Render environment variables,
  never in the frontend bundle. Note: Render's free tier sleeps when idle, so the first request
  can be slow; tell the user if that affects the UX.

## 7. Client storage

- `localStorage`: small settings and UI state. Every key is `"<app-name>:<key>"`.
  Wrap access in one small module that owns the prefix and JSON parsing, and handles
  missing/corrupt values.
- IndexedDB: anything larger, structured or growing. Use a tiny wrapper (or `idb`) only
  if the plain API gets in the way.
- Version stored data from the start (e.g. `"my-app:schema-version"`) so it can be migrated.
