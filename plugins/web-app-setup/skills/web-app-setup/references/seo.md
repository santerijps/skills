# SEO and GEO guide

SEO is being found in search engines; GEO is being found and cited by AI assistants. They need
mostly the same thing: public pages whose content is in the HTML, at real URLs. No technique
guarantees ranking or citation, so never promise the user either.

## 1. Every app

Cheap, and also good for link previews and accessibility:

- `<html lang="...">`, a descriptive `<title>`, and a one-sentence `<meta name="description">`.
- `og:title`, `og:description`, `og:type`, `og:url` and `og:image` (an absolute URL, 1200×630 px).
- One `<h1>`, headings in order, and real `<a href>` links for navigation, not click handlers.

If the app is private or internal, stop here and add `<meta name="robots" content="noindex">`.
That only keeps it out of search results; it does not protect data.

## 2. Apps that should be found

Do this only if the spec says so.

### Put content in the HTML

Google can render JavaScript, but most AI crawlers appear not to, so an empty
`<div id="root"></div>` may be a blank page to them. Search engines also ignore everything after
`#`, so hash routes count as one page.

- Give each public page its own HTML file and path: `src/index.html`, `src/pricing/index.html`.
- **Write text pages as plain HTML**, with no client JavaScript unless they need it.
- If the tool itself is the thing to find, make it the home page and pre-render it (below).
- Hash routes stay fine inside the app, for views that need no visitors from search. Put
  `noindex` on separate HTML pages that hold only personal or empty views.

`package.json`; list every page, since the bundler does not expand `**` in HTML entry points:

```json
{
	"scripts": {
		"dev": "bun --watch scripts/dev.ts",
		"build": "bun build ./src/index.html ./src/pricing/index.html --outdir dist --minify && cp -r public/. dist/"
	}
}
```

`public/` holds files that need a fixed name, such as `sitemap.xml` and the share image. The
bundler leaves absolute URLs alone, so it does not copy the share image for you.

GitHub Pages serves these pages with a trailing slash (`/pricing/`). `bun ./src/index.html ...`
does not, so links that work in production give a 404 in development. Use a small dev server,
`scripts/dev.ts`:

```ts
import home from "../src/index.html";
import pricing from "../src/pricing/index.html";

const server = Bun.serve({
	development: true,
	port: Number(process.env.PORT ?? 3000),
	routes: { "/": home, "/pricing/": pricing },
	fetch: () => new Response("Not found", { status: 404 }),
});

console.log(server.url.href);
```

Link with relative URLs that end in a slash (`./pricing/`, `../`), so they work under the
project path. Add `"scripts"` to `include` in `tsconfig.json`.

### Pre-render Preact pages

Only for pages that are built from components. `bun add -d preact-render-to-string`, then create
`scripts/prerender.tsx` and run it in `build` after `bun build`:

```tsx
import { renderToString } from "preact-render-to-string";
import { App } from "../src/app";

const EMPTY_ROOT = '<div id="root"></div>';
const pages = { "dist/index.html": <App /> };

for (const [path, page] of Object.entries(pages)) {
	const html = await Bun.file(path).text();
	if (!html.includes(EMPTY_ROOT)) throw new Error(`No empty root in ${path}`);
	const root = `<div id="root">${renderToString(page)}</div>`;
	await Bun.write(path, html.replace(EMPTY_ROOT, () => root));
}
```

In `main.tsx`, use `hydrate(<App />, root)` instead of `render`. The first render must be the
same in both places: read `localStorage`, `window` and the current time in an effect, not while
rendering.

### Metadata

- A unique title and description per page, and
  `<link rel="canonical" href="https://...">` with its full public URL.
- `sitemap.xml` with the full URL of every indexable page. The user submits it in Google Search
  Console and Bing Webmaster Tools; tell them how, as it needs their account.
- JSON-LD structured data only where a schema.org type truly fits (product, article, recipe), and
  only for facts visible on the page. Never invent ratings or reviews.
- Several languages: one URL per language, linked with `hreflang`.
- Unknown URLs must return status 404. Do not copy `index.html` to `404.html` for these apps: the
  pages it serves have a 404 status, so they are not indexed.

### robots.txt

Crawlers read it only at the root of the host. A GitHub Pages project site
(`user.github.io/my-app/`) cannot have its own, and without one everything may be crawled, which
is fine. With a custom domain, put it in `public/`, allow crawling and link the sitemap.

Whether to allow AI crawlers is the user's decision; ask. Search and training can be separate:
for OpenAI, `OAI-SearchBot` covers ChatGPT search and `GPTBot` covers training. Look up the
current names in each vendor's documentation.

### Content

- Say plainly, near the top, what the app is, who it is for and what it does.
- Answer the questions people actually ask, with the answer first and specific, true facts
  (prices, limits, supported formats). Show dates and sources where they matter.
- Put important content in text, not only in images or video.
- Skip keyword stuffing, mass-produced pages and hidden text. Skip `llms.txt` too: Google says it
  does not use it, and there is little evidence that other AI search tools do.

**This does not override the design guide.** Keep the app itself sparse and open on the task. Put
longer content on separate public pages, only those the spec lists, each with its own job.
