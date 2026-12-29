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
├── .gitignore            # node_modules, dist, dist-server, .preview
├── CLAUDE.md             # tells Claude to go through VERIFY.md after every change
├── VERIFY.md             # checks, user flows and UI review
├── bunfig.toml
├── package.json
├── tsconfig.json
├── docs/
│   ├── spec.md
│   ├── design-guide.md   # copied from this skill
│   └── design/
├── src/
│   ├── index.html        # entry point, links favicon.svg, styles.css, main.tsx
│   ├── favicon.svg
│   ├── tokens.css        # design tokens
│   ├── styles.css        # starts with @import "./tokens.css";
│   ├── main.tsx
│   └── ...
└── test/
    └── *.test.ts
```

Add `server/` (Bun HTTP server, built AOT — see section 8) only if the plan needs a backend.

## 3. Scaffold

```bash
bun init -y            # then delete what you don't need from the generated files
bun add preact
bun add -d @types/bun
```

Copy from this skill's `assets/`: `.editorconfig`, `bunfig.toml`, `tsconfig.json`,
`favicon.svg` (then make it fit the app), `tokens.css` (with the approved designs' values),
`.github/workflows/pages.yml` and `VERIFY.md` (then fill in the app's user flows). Copy `references/design-guide.md` to `docs/`.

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

**Lint fallback:** `bun lint` is built in from Bun 1.5. If the installed Bun lacks it, add a script so the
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
- If the app should be found through search or AI assistants, follow [seo.md](seo.md) for its public
  pages: one pre-rendered HTML file per page, not hash routes or the `404.html` copy below.
- For other client-side routing on Pages, prefer hash routes (`#/settings`) — Pages has no SPA
  rewrite. (Alternative: copy `index.html` to `404.html` at build time.)
- **Backend → Render** (only when needed): see section 8. Configure CORS for the Pages
  origin only. Keep secrets in Render environment variables, never in the frontend bundle.
  Render's free tier sleeps when idle, so the first request can be slow; tell the user if
  that affects the UX.

## 7. Client storage

- `localStorage`: small settings and UI state. Every key is `"<app-name>:<key>"`.
  Wrap access in one small module that owns the prefix and JSON parsing, and handles
  missing/corrupt values.
- IndexedDB: anything larger, structured or growing. Use a tiny wrapper (or `idb`) only
  if the plain API gets in the way.
- Version stored data from the start (e.g. `"my-app:schema-version"`) so it can be migrated.

## 8. Web servers: compile ahead of time (AOT)

Build every web server as an AOT-compiled standalone executable for faster startup and
request handling. Bun 1.5+ compiles TypeScript to machine code with `bun compile`
(short for `bun build --compile --aot`). AOT is **experimental**: tell the user that when
confirming the stack.

Server code: `server/index.ts`, using `Bun.serve` with `routes`, listening on
`process.env.PORT`. No framework unless the plan needs one.

```ts
const server = Bun.serve({
	port: Number(process.env.PORT ?? 3000),
	routes: {
		"/api/health": () => Response.json({ ok: true }),
	},
	fetch: () => new Response("Not found", { status: 404 }),
});

console.log(`Listening on ${server.url}`);
```

`package.json` scripts:

```json
{
	"scripts": {
		"dev:server": "bun --watch server/index.ts",
		"build:server": "bun compile --outfile dist-server/server server/index.ts"
	}
}
```

- Develop with `bun run dev:server` (JIT, fast reload); ship the AOT build.
- Don't name a script `compile`: `bun compile` would run it instead of the built-in.
- Run `bun compile --explain --outfile dist-server/server server/index.ts` when a hot path
  matters: it lists code that compiled to a slow path and how to fix it, worst first.
- Every module the server imports must be compiled in. Avoid dynamic `import()`/`require()`
  of paths only known at run time; `--aot-allow-code-from-disk` allows them but makes the
  executable larger and slower.
- AOT executables do not read `.env` or `bunfig.toml` at run time. Pass configuration as real
  environment variables (Render sets them).
- Cross-compile with `--target`, e.g. `--target=bun-linux-x64` for Render.
- Run the server's tests with `bun test --aot`, which compiles them the same way, so AOT-only
  failures show up in CI.
- **Fallback:** if the AOT build fails or the server behaves differently under AOT, build with
  `bun build --compile --bytecode` (a standalone executable without machine-code compilation)
  and tell the user why.

**Render setup** (Node runtime web service; Render has no native Bun runtime, so install
Bun from npm):

- Build command:
  `npm install -g bun@latest && bun install --frozen-lockfile && bun run build:server`
- Start command: `./dist-server/server`
- Health check path: `/api/health`

Check the first deploy's logs to confirm the executable starts on Render's machine.
