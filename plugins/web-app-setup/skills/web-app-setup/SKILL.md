---
name: web-app-setup
description: Bootstrap a new Claude-assisted web app project from the user's idea. Use when the user wants to start, set up, scaffold or kick off a new web app, site, PWA or browser tool, or describes an app idea they want built from scratch. Runs discovery (clarifying and challenging the idea), plans the most efficient path, produces design artifacts for every view, gets approval, then implements on a default Bun + TypeScript + Preact stack.
---

# Web App Project Setup

Turn a rough app idea into an approved spec, designs and a working first version.
Work through the phases in order. Do not write app code before Phase 4 is approved.

If the user gave no description of the project, ask for one before anything else.

## Phase 1: Discovery — find the real problem

The goal is to understand what the user is actually trying to solve, which is often
not what they first describe.

1. Restate the idea in one or two sentences, in your own words, so the user can correct it.
2. Ask clarifying questions. Batch them (at most ~5 per round, most important first) and
   offer likely answers where you can. Cover:
    - **Who** uses it, and in what situation (device, frequency, online/offline)?
    - **What problem** does it solve; what do they do today instead, and why is that not enough?
    - **What does success look like?** The one outcome that makes v1 worth it.
    - **Data**: what is stored, whose is it, must it sync across devices or users?
    - **Findability**: should strangers find it through search engines or AI assistants, or is it
      private or shared by link? If found: which pages, for which questions?
    - **Constraints**: deadline, budget, hosting, accounts/auth, privacy, languages.
3. Challenge the idea. Be direct and specific, not contrarian for its own sake:
    - Point out weaknesses, risks, hidden complexity and unstated assumptions.
    - Ask whether an existing tool, a spreadsheet, or a much smaller app would do.
    - Flag features that pull in a backend, auth or a database and ask if they are truly needed.
    - Name the riskiest assumption and how to test it cheaply.
4. Repeat until you can state the problem, the users and the v1 scope without guessing.

## Phase 2: Plan — reverse engineer the path

Work backwards from the success outcome. Write a short plan covering:

- **Problem statement** and **v1 scope** (in) and **non-goals** (explicitly out).
- **Key decisions** with the chosen option and one line of why (e.g. client-only vs. backend,
  storage, routing, auth, search visibility). If the app should be found through search or AI
  assistants, read [references/seo.md](references/seo.md) now: it changes routing and the build.
- **Tools and stack** — propose the default stack below and **ask the user to confirm or change it**.
- **Milestones**, each a small shippable slice with a clear "done" check. The first milestone
  should put something real in the user's hands as early as possible.
- **The most efficient route**: what to build first, what to fake or defer, what to skip.

Save the agreed spec as `docs/spec.md` in the project once the user confirms it.

## Phase 3: Design artifacts

Read [references/design-guide.md](references/design-guide.md) first and follow it. Before drawing
a view, write its one-sentence job and its primary action in `docs/spec.md`.

Once the spec is clear, produce a design for **every relevant view** in the app (including
empty, loading, error and first-run states where they matter):

- One self-contained HTML file per view (or one page with all views), using vanilla CSS and
  realistic sample content. Show mobile, tablet and desktop layouts (e.g. side-by-side frames
  or a width toggle).
- Style them with the tokens from [assets/tokens.css](assets/tokens.css) (inlined), with the accent
  colour adapted to the app. Include the SVG favicon.
- Do the design guide's removal pass on every view before showing it to the user.
- Check contrast and focus styles against WCAG 2.2 AA in the design, not later.
- Save them under `docs/design/`. If an artifact/publishing tool is available in the session,
  you may also publish them there for easy viewing.

## Phase 4: Approval gate

Present the spec summary and the designs, with each view's job and primary action, and ask the
user explicitly to approve.

- **Approved** → go to Phase 5.
- **Not approved** → find out what is wrong and go back to the earliest phase it affects
  (discovery, plan or design). Iterate until approved.

## Phase 5: Implement

1. Scaffold the project with the confirmed stack. Read
   [references/tech-stack.md](references/tech-stack.md) for setup commands and
   [references/style-guide.md](references/style-guide.md) for formatter, linter and TypeScript
   rules. Config templates are in [assets/](assets/).
2. **Always create `VERIFY.md`** in the project root from [assets/VERIFY.md](assets/VERIFY.md).
   Replace the example with every user flow in the approved spec, each with steps and expected
   results, set the app's name in the production build step, and adjust the commands if the
   stack or hosting differs. Then add this to the project's `CLAUDE.md` (create
   it if missing) so later sessions follow it too:

   ```markdown
   Before adding or changing UI, read docs/design-guide.md. Style with the tokens in src/tokens.css.
   After every change, go through VERIFY.md before calling the work done. Update it when user
   flows change.
   ```

   Copy [references/design-guide.md](references/design-guide.md) to `docs/design-guide.md` and the
   approved designs' tokens to `src/tokens.css`, so those sessions have them.
3. Build milestone by milestone. After each one, and after every later change, go through
   `VERIFY.md`: run the automated checks, open the app in a browser, test all user flows built
   so far, look for UI quirks such as unaligned content and overflowing text, remove clutter, and repeat the
   functional and visual checks on the production build. Fix everything, then show
   the user what works and say what you verified. If you have no way to open a browser, tell the
   user and ask them to go through those steps; never claim them as done.
4. Keep it YAGNI and KISS: build only what the approved spec asks for; no speculative
   abstractions, options or dependencies.

## Default tech stack (always confirm with the user)

- **Runtime**: Bun (latest; v1.5.0 as of 2026-12-21), TypeScript everywhere, frontend and backend.
- **UI**: Preact. Use `preact/compat` aliased as `react`/`react-dom` only as a fallback when a
  needed library requires React.
- **Styling**: vanilla CSS (custom properties, no frameworks or preprocessors).
- **Hosting**: frontend on GitHub Pages; backend (only if needed) on Render.
- **Web servers**: `Bun.serve`, shipped as an ahead-of-time (AOT) compiled executable with
  `bun compile` for better performance. AOT is experimental in Bun; mention that when confirming.
- **CI**: GitHub Actions builds, checks and deploys.

## Technical guidelines

- **Client first**: prefer client-only solutions. Add a web server or database only when a
  requirement truly needs one (shared data between users, secrets, server-side integrations),
  and say why in the plan.
    - Client storage: `localStorage` for small settings/state, IndexedDB for larger or
      structured data.
    - Prefix every `localStorage` key with the app name and a colon, e.g. `my-app:theme`.
- **Design**: one job and at most one primary action per view; leave out whatever the spec does not
  need. Details in references/design-guide.md.
- **Accessibility**: WCAG 2.2 Level A and AA. Semantic HTML, labelled controls, visible focus,
  keyboard operable, 4.5:1 text contrast, 24×24 px minimum targets, respect
  `prefers-reduced-motion`.
- **Responsive**: first-class mobile, tablet and desktop layouts; mobile-first CSS.
- **Performance**: meet Core Web Vitals "good" thresholds (LCP ≤ 2.5 s, INP ≤ 200 ms,
  CLS ≤ 0.1). Keep bundles small, reserve space for media, avoid layout shifts.
- **SEO/GEO**: every app gets a title, description, `lang` and share metadata. If it should be found
  through search or AI assistants, public pages also need real URLs and content in the HTML. Details
  in references/seo.md.
- **Favicon**: always create `favicon.svg` and link it with
  `<link rel="icon" href="favicon.svg" type="image/svg+xml">`.

## Code style (summary — details in references/style-guide.md)

- Tabs for indentation (width 4), semicolons, double quotes, no trailing whitespace,
  final newline in every file.
- `interface` for object shapes and public contracts; `type` for unions, intersections and aliases.
- No `enum`: use string literal unions (`type Role = "admin" | "user";`) or `as const` objects
  when runtime iteration or lookup is needed.
- YAGNI and KISS.
