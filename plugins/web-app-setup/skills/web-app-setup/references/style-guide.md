# Style guide

## Formatting

Configured by `assets/bunfig.toml` (`[fmt]`) and `assets/.editorconfig`; enforce with
`bun fmt --check` in CI.

- Indent with tabs, displayed at width 4.
- Always use semicolons.
- Double quotes for strings (also in JSX attributes).
- No trailing whitespace.
- Every file ends with a newline; LF line endings.

YAML cannot contain tabs, so `bun fmt` indents YAML with 4 spaces. That is expected.

## TypeScript

- `strict` on, plus `noUncheckedIndexedAccess`. No `any`; use `unknown` and narrow.
- `interface` for object shapes and public contracts (props, API payloads, stored records).
- `type` for unions, intersections, mapped types and aliases.
- No `enum`. Use string literal unions, or an `as const` object when values are needed at
  runtime:

```ts
type Role = "admin" | "user";

const THEMES = ["light", "dark", "system"] as const;
type Theme = (typeof THEMES)[number];

interface User {
	id: string;
	role: Role;
}
```

- Use `import type` for type-only imports (`verbatimModuleSyntax` requires it).

## CSS

- Vanilla CSS. One global `styles.css` plus a few per-feature files if it grows.
- Design tokens as custom properties on `:root` (colours, spacing, type scale, radii) in
  `tokens.css`, based on `assets/tokens.css`. Use them instead of raw values.
- Mobile-first: base styles for small screens, `min-width` media queries upward.
- Support `prefers-color-scheme` (the colour tokens do, through `light-dark()`) and
  `prefers-reduced-motion`.
- Use logical properties (`margin-inline`, `padding-block`) and `rem` for type.

## General

- YAGNI: build only what the approved spec needs. No speculative options, layers or
  dependencies. Each new dependency needs a reason.
- KISS: the plainest code that works. Small functions, plain data, few files.
- Name things after the domain the user described in discovery.
