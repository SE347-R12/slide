# What is Astro? Building content-driven websites

**SE347 · 20 minutes: 15:00 introduction to Astro + 5:00 AstraPress demo.** Audience: developers familiar with HTML and a component framework, new to Astro.

**Central question:** If a page has ten components and only two need interaction, what should the browser have to run?

**By minute 15**, a listener should be able to explain Astro’s HTML-first approach, read a `.astro` component, distinguish rendering from hydration, and choose between Astro and an application framework for a new project.

## How to use this plan

- **Show** is the slide content. **Say** is the spoken outline, including pauses and questions. **Footer** gives the short source labels to link on that slide. Keep clocks here and put the speaking cues in untimed Markdown lists in the final comment on each Slidev page.
- Keep the academic theme and 16:9 canvas. Use `two-cols-header` for source beside rendered output and `Footnotes` for citations. The deck advances manually with no click reveals.
- Introduce each concept using a familiar website or a diagram. Use the four **AstraPress examples** as short code excerpts. Point to the relevant attribute instead of reading the whole snippet. Introduce the newspaper and open the site at 15:00.
- Code samples include [AstraPress at `8cc20c3`][project] and an example adapted from the [Astro sharing-state recipe][sharing]. The [AstraPress handbook][handbook] informs the demo and backup answers. **Proposal** marks a possible extension.

## Four presenters and the Q&A appendix

Each member takes one turn, in order. Use one Markdown file per member under `pages/`, with the shared theme and `src:` imports in `slides.md`.

| Presenter | Clock | Budget | Owns | Slidev file |
|---|---|---:|---|---|
| Member 1 | 00:00–05:05 | 5:05 | Why Astro, HTML and hydration, islands, `.astro` anatomy, build vs. request | `pages/01-astro-fundamentals.md` |
| Member 2 | 05:05–09:40 | 4:35 | Client triggers, shared state, server islands, content collections and routes | `pages/02-islands-content-routing.md` |
| Member 3 | 09:40–15:00 | 5:20 | Endpoints, auth and env validation, ecosystem galleries, tooling, performance evidence and framework choice; includes a 45-second audience and handoff buffer | `pages/03-deployment-tooling-comparison.md` |
| Member 4 | 15:00–20:00 | 5:00 | AstraPress demo and closing question; drives the browser throughout | `pages/04-astrapress-demo.md` |
| — | After the talk | — | Q&A, comparison evidence and AstraPress defense questions | `pages/05-qa-and-backup.md` |

Use one sentence at each handoff, within the current speaker’s time. Member 1 introduces the island idea; Member 2 starts with the concrete directives. Member 3 closes the theory with the framework choice; Member 4 shows the consequences in AstraPress. The demo has one optional guest line if there is time.

## 15-minute running order

The numbers below are rehearsal cues, not slide numbers. Several cues span multiple slides.

| Cue | Clock | Time | Question to answer | Evidence on screen |
|---|---|---:|---|---|
| 1 | 00:00–00:45 | 0:45 | What is Astro? | A document, a shop, an editor |
| 2 | 00:45–01:40 | 0:55 | Why does browser JavaScript matter? | Visible versus interactive timeline |
| 3 | 01:40–02:45 | 1:05 | What is islands architecture? | One page, two interactive regions |
| 4 | 02:45–04:10 | 1:25 | How do you read a `.astro` component? | File anatomy and template directives |
| 5 | 04:10–05:05 | 0:55 | When does Astro produce HTML? | Build time versus request time |
| 6a | 05:05–06:00 | 0:55 | When should an island become interactive? | Five `client:*` triggers and props sizes |
| 6b | 06:00–06:30 | 0:30 | How do independent islands share state? | Svelte writes to a Nano Store; React subscribes |
| 7 | 06:30–07:35 | 1:05 | What is a server island? | Cached page, fallback, fresh fragment |
| 8 | 07:35–08:40 | 1:05 | How does Astro manage content? | Loaders, schemas and typed entries |
| 9 | 08:40–09:40 | 1:00 | How does a page get a URL? | File routes, `getStaticPaths()` and `paginate()` |
| 10 | 09:40–11:10 | 1:30 | Can Astro run a backend? | Endpoints, middleware, auth, `astro:env` |
| 11 | 11:10–12:00 | 0:50 | What comes with Astro? | Skim the six ecosystem galleries; mention the CLI check |
| 12 | 12:00–12:50 | 0:50 | What can we infer from the numbers? | Mobile field data, then GitHub stars |
| 13 | 12:50–14:15 | 1:25 | When should you choose Astro? | Astro versus Next.js, three project briefs |
| — | 14:15–15:00 | 0:45 | Audience responses and handoff | Finish the vote and switch tabs |

**Rehearsal target:** Finish the prepared material in **14:15**. Check the clock after server islands (07:35) and tooling (12:00). The galleries are a visual index for the PDF; point out only a few entries aloud. Reserve 45 seconds across the talk for audience responses and switching to the demo. If running late, skip the gallery walkthrough and take one vote.

## Speaker plan

### 1 · What is Astro? — 00:00–00:45

**Show:** “Astro — a web framework for content-driven websites.” Place a documentation page, a product detail page and a Google Docs–style shared document editor on a spectrum from reading to continuous interaction.

**Say:** Astro builds websites from content and reusable components. It generates HTML ahead of time by default. You can add browser behavior where people need it and run server code for fresh data.

On a product page, everyone reads the same description. The size selector has to respond to you. If only two of ten components need interaction, how much JavaScript should we send?

**Footer:** [Why Astro?](https://docs.astro.build/en/concepts/why-astro/) · [Astro features](https://astro.build/).

### 2 · Visible and interactive are different milestones — 00:45–01:40

**Show:** Two timelines for the same product page. In a client-rendered example, mark when JavaScript builds the page. In an HTML-first example, mark when the description appears and when the size selector responds. Label the interval between those last two events.

**Say:** A browser downloads, parses, compiles and executes JavaScript. On a slower phone, that work competes with rendering and responding to input. If JavaScript builds the whole page, the visitor may wait just to see the description.

HTML can display both the description and the selector early. Connecting the selector to framework state and event handlers is **hydration**. Does the description itself ever need to hydrate?

**Footer:** [Rendering on the Web](https://web.dev/articles/rendering-on-the-web) · [Islands architecture][islands].

### 3 · Islands architecture — 01:40–02:45

**Show:** Redraw the [Astro page schematic](https://docs.astro.build/en/concepts/islands/#island-components). The header and image carousel are interactive; the sidebar, main content, and footer are static.

**Say:** Jason Miller described islands architecture in 2020. Each interactive region can start independently while the surrounding document stays HTML. By default, Astro can render a React, Vue or Svelte component to HTML without sending its runtime. A client directive tells Astro to load the code for interaction.

Each island owns its own subtree. React context in one island cannot reach another root. If the selector and cart constantly share state, they might belong together. A small menu may only need native HTML or a short script.

**Footer:** [Jason Miller, Islands Architecture][miller] · [Astro islands][islands] · [framework components][frameworks] · [sharing state][sharing].

### 4 · Anatomy of a `.astro` component — 02:45–04:10

**Show:** Point out four regions of a component. Ask which can access `localStorage`. Advance to the template directives slide for two examples.

| Region | Responsibility |
|---|---|
| Frontmatter between `---` | Imports, data fetching, typed `Astro.props`; runs during rendering |
| Template | Expressions, conditional HTML, child components and slots |
| `<script>` | Behavior that runs in the browser |
| `<style>` | Component-scoped CSS by default; `is:global` opts out |

**Say:** Frontmatter prepares data for the template. For browser APIs like `localStorage`, use a script or an interactive island. Layouts are components too: a page explicitly wraps its content in a layout. `<slot />` fills the role of React’s `children`, and named slots accept separate regions.

A directive is an instruction to Astro written like an attribute. `class:list` builds a class string from conditions. `set:html` inserts markup without escaping it. Use it only with trusted or sanitized HTML. Ordinary text expressions are escaped. On styles, `is:global` switches off component scoping.

**AstraPress example 1:** In [DisplaySettings.astro][settings], highlight `READING_THEMES`, `{labels[theme]}`, `loadReadingPreferences()` and `<style>`. Then show two independent excerpts: the [homepage][home-template] gives only the first story the `lead` class; the [article template][article] inserts prepared HTML.

```astro
<article class:list={['edition-story', { lead: index === 0 }]}>
<div set:html={html} />
```

**Footer:** [Astro components and slots][slots] · [template directives][template-directives] · [DisplaySettings][settings] · [index:25][home-template] · [article:134][article].

### 5 · When does Astro produce HTML? — 04:10–05:05

**Show:** Two paths from the same template to the browser. Mark the moment the template runs on each path, then show the on-demand page exporting `prerender = false`.

| Rendering mode | When HTML is generated | Example | Trade-off |
|---|---|---|---|
| Prerendering / SSG | At build time, Astro’s default | Documentation | Easy to cache; updates require another build |
| On-demand rendering / SSR | When a request arrives | Account page | Access to cookies and fresh data; requires a runtime |

**Say:** Rendering runs a compiled template with data to produce HTML. Suppose we put the current time in frontmatter. On a prerendered page, everyone sees the build time. On an uncached on-demand page, each request gets its own time.

With an adapter, a route can opt into on-demand rendering using `export const prerender = false`. Either kind of page can include islands. **When HTML is produced and when browser behavior starts are separate decisions.**

**Member 1 → Member 2:** “We know when the HTML is produced. What tells the browser when to turn a control on?”

**Footer:** [On-demand rendering][ondemand] · [pinned renderer source][renderer].

### 6a · Five built-in `client:*` directives — 05:05–06:00

**Show:** Start with a framework component without a directive: HTML, no hydration. Advance from the triggers to two AstraPress examples and point out the props sizes.

| Built-in | First HTML for the component? | Trigger and decision |
|---|---|---|
| `client:load` | Yes | Start immediately on page load. Choose for a control needed right away. |
| `client:idle` | Yes | Start when the browser is idle. Astro 7.5.3 falls back to a timer if `requestIdleCallback` is unavailable. |
| `client:visible` | Yes | Start when the component enters the viewport. Useful for a chart farther down a page. |
| `client:media` | Yes | Start when a media query matches. Consider for a mobile-only filter drawer. |
| `client:only="react"` | No component HTML; optional fallback | Skip server rendering and mount immediately in the named framework. Reserve for a browser-only dependency. |

**Say:** Astro has **five built-in client directives**. Integrations can register custom ones. The browser waits for the trigger, loads the framework and component, decodes props and attaches behavior. `only` mounts from scratch.

**AstraPress example 2:** Each page has one framework island. Which sends more data up front?

| Component and directive (excerpt) | Data passed | Decoded props bytes |
|---|---|---:|
| `ReadingToolbar client:visible` · Svelte | Four fields | 198 |
| `NewsExplorer client:idle` · React | 326 article summaries | 265,400 |

**Say:** `client:idle` delays startup, but the explorer’s data already travels in the initial HTML. To reduce that cost, send fewer fields or fetch more results later. The difference comes from the props we chose. These sizes exclude bundles and network compression.

**Footer:** [Client directives][directives] · [idle fallback source][idle-runtime] · [island runtime][island-runtime] · [React][news-page] / [Svelte][article] · [local build, 2026-12-31](#a-what-the-local-build-actually-contains).

### 6b · Sharing state between islands — 06:00–06:30

**Show:** A Nano Stores atom for the cart. The Svelte button opens the cart with `.set(true)`, and the React component subscribes with `useStore()`. Both islands are hydrated on one page.

**Say:** Framework context stays inside its own root. A shared browser module gives separate islands the same store without coupling their framework trees. This atom is in memory, so it does not persist through a reload.

**Footer:** [Astro’s sharing-state recipe][sharing].

### 7 · Server islands: one fresh fragment — 06:30–07:35

**Show:** Return to the product page. Its description rarely changes, but availability depends on the visitor’s location. Trace cached HTML with a fallback, a request for availability, then the replacement HTML.

**Say:** What if only one region needs fresh data? With `server:defer`, Astro sends the shared page immediately. A browser script requests the deferred component. The server renders the fragment with fresh data and returns HTML.

A client island handles size selection in the browser. A server island can look up local availability on the server. That costs a round trip and requires a runtime. Reserve space so the page stays stable while it loads.

**AstraPress example 3:** A news site can use the same pattern for live headlines. Point to `slot="fallback"`: readers get useful archive links while the live request runs.

```astro
<LiveBreakingWidget server:defer>
  <TechWire slot="fallback" />
</LiveBreakingWidget>
```

**Footer:** [Server islands][server-islands] · [news/index.astro:120–122][news-page].

### 8 · Content collections: from files to typed data — 07:35–08:40

**Show:** A diagram with Markdown, JSON and a CMS feeding a loader, then a schema, then typed entries. Ask what should happen when an author enters an invalid publication date.

**Say:** A collection groups related content such as recipes or articles. A loader tells Astro where to get records. A Zod schema describes each entry, catches mistakes like invalid dates at build time and gives TypeScript the field types.

Use `getCollection()` for a set of entries, `getEntry()` for one, and `render()` to turn Markdown into a content component. An author field can reference another collection. The page decides when to resolve that reference.

**AstraPress example 4:** Show just this definition. Point to the source and the rule separately. One field in `articleSchema` is `publishedAt: z.coerce.date()`.

```ts
const articles = defineCollection({
  loader: file('src/data/articles.json'),
  schema: articleSchema,
});
```

**Footer:** [Content collections][collections] · [loader API](https://docs.astro.build/en/reference/content-loader-reference/) · [content.config.ts:20–42][collections-src].

### 9 · File-based routing: which URLs exist? — 08:40–09:40

**Show:** Match files to URL patterns, show a complete `getStaticPaths()` example, then show how AstraPress uses `paginate()` on the category route.

| File under `src/pages/` | URL pattern | Concept |
|---|---|---|
| `index.astro` | `/` | Directory index |
| `article/[slug].astro` | `/article/one-story/` | One dynamic segment |
| `category/[slug]/[...page].astro` | `/category/world/` or `/category/world/2/` | Rest parameter: zero or more segments |

**Say:** A collection gives us records. Files under `src/pages/` determine how visitors reach them. For a dynamic route on a static site, `getStaticPaths()` lists the paths to build. Each result has `params` to fill the URL and optional `props` for the template.

One template can generate 100 pages from 100 entries. On demand, the server can read `Astro.params` from the request. Astro also provides `paginate()` and built-in i18n routing for language prefixes and fallbacks.

**Member 2 → Member 3:** “We’ve seen how a file becomes a page. What if that URL needs to run code and return data?”

**Footer:** [Routing and rest parameters][routing] · [i18n routing](https://docs.astro.build/en/guides/internationalization/) · [TypeScript][typescript].

### 10 · Can Astro run a backend? — 09:40–11:10

**Show:** A prebuilt `GET /rss.xml` versus an authenticated `GET /api/me`; then show the environment schema and its client/server imports.

**Say:** Yes. An endpoint exports HTTP handlers that return a `Response`. On demand, a handler can check access and return JSON. Middleware can attach shared request data, actions can validate server calls, and an auth library or provider can establish sessions. `env.schema` validates configuration and restricts secret imports to `astro:env/server`.

Static files can go to a CDN. An adapter packages on-demand code for the host. Astro maintains Node.js, Netlify, Vercel and Cloudflare adapters. Standalone Node and Netlify Functions can both use Node, but Netlify manages the function’s lifetime. Cloudflare Workers use `workerd`.

**Footer:** [Endpoints][endpoints] · [middleware](https://docs.astro.build/en/guides/middleware/) · [authentication](https://docs.astro.build/en/guides/authentication/) · [environment schema][env] · [adapters][ondemand].

### 11 · Built-ins, integrations and developer tools — 11:10–12:00

**Show:** Skim UI frameworks, adapters, other official integrations, deployment hosts, backend services, and image/video hosts. Point out a few AstroPress choices; end with the CLI check and content mappers. Keep version-specific build numbers in the appendix.

**Say:** Astro includes file routes, TypeScript support, scoped styles, collections and optional view transitions. The integration directory lists official and community packages. Add a renderer for React, Vue or Svelte, MDX for components in prose, or a sitemap for public URLs.

In development, the Dev Toolbar’s Inspect view shows an island’s props and directive. Audit flags common accessibility and performance issues. How do real visitors experience the published site?

**Footer:** [Integration directory][directory] · [Dev Toolbar](https://docs.astro.build/en/guides/dev-toolbar/) · [view transitions][transitions].

### 12 · What counts as fast? — 12:00–12:50

**Show:** First, **share of measured mobile origins passing all three Core Web Vitals**. Chart values: **Astro 48.0% · Next.js 29.3% · Nuxt 24.9%**. Put the denominators below the labels; use the [data table](#b-mobile-core-web-vitals--main-comparison) below. Then advance to the [GitHub stars snapshot](#e-community-interest--github-stars) and spend one sentence on what it measures.

**Say:** What does 48% mean? It’s the share of measured Astro origins that passed all three Core Web Vitals. These measure how soon the main content appears, how quickly the page responds to interactions, and whether the layout jumps. All three must be good at the 75th percentile.

A documentation page and a logged-in dashboard do different work. The study cannot isolate a framework’s effect. For our product page, measure a cold mobile load and the first interaction with the size selector. Build time, Lighthouse scores and real-user experience answer different questions.

**Footer:** [PageSpeed Matters, 15 July 2026][field] · [Core Web Vitals thresholds][vitals] · [PageSpeed Insights][psi].

### 13 · When should you choose Astro? — 12:50–14:15

**Show:** Revisit the opening spectrum. Take a vote on three briefs: **a standalone documentation site**, **a `/blog` inside a Next.js product**, **a shared document editor**. Advance to the trade-offs after listeners choose.

| Design choice | Astro | Next.js App Router |
|---|---|---|
| Initial content | Prerenders by default; can render on request or defer fragments | Can prerender or render on request; HTML plus a React Server Component payload |
| Interactive code | Explicit framework islands and ordinary scripts | `'use client'` declares a client module boundary; Client Components hydrate |
| Layout and navigation | Explicit layout components; optional `ClientRouter` | Nested `layout.tsx` files by route segment; integrated React navigation |
| Cost to watch | Large props, multiple runtimes, cross-island coordination | Client dependencies, data crossing the boundary and shared app complexity |

**Say:** Both Astro and Next.js can deliver HTML before client JavaScript executes. The interesting difference is how they organize the interactive parts. For documentation, Astro’s collections, static routes and a few independent controls fit the reader’s tasks. If a blog lives inside a Next.js product with shared navigation, authentication and deployment, keeping it in Next.js avoids operating a second application. A collaborative editor with continuous shared state benefits from one coordinated application tree.

Return to the opening question. If only two of ten components need browser behavior, Astro can ship the other eight as HTML. The cost depends on what those two islands import and how much data they receive.

**Member 3 → Member 4, by 15:00:** “Let’s apply those choices to AstraPress, a digital newspaper. Which parts arrive as HTML, which need browser code, and which need a server?”

**Footer:** [Astro framework components][frameworks] · [Astro islands][islands] · [Next.js Server and Client Components][next-components] · [Next.js layouts][next-layouts].

## Five-minute demo · 15:00–20:00

Use [AstraPress on Netlify][site] or a rehearsed local build. Prepare the tabs before class, including the [example MDX story][story]. Keep the same browser profile for Save and Saved.

**Optional overlap at Saved:** Member 4 can cue Member 2 for one sentence (up to 10 seconds within the newsroom slot): “Svelte wrote the bookmark to `localStorage`; React just read the same key.” Member 4 keeps control of the browser and goes straight to Tech Wire. If running late, Member 4 covers the line.

| Clock | Action | Evidence to call out |
|---|---|---|
| 15:00–15:40 | Open `/category/world/` in a fresh tab. Hard reload with Network open. Follow a link to `/category/world/2/`. | Inspect the document’s response for headlines and real links. There is no framework island on this category page. Shared scripts can still load. |
| 15:40–16:20 | **Optional; cut first.** If on time, open `/?demo=1` and select a map pin. Otherwise go straight to the prepared article. | The homepage dynamically imports the Three.js scene. Skipping the globe frees 40 seconds for tab changes and network delays. |
| 16:20–17:20 | Open `/article/astro-7-islands-architecture/?demo=1`. Turn on **X-Ray Islands**. Find `ReadingToolbar` in Elements, change **Aa**, then **Save**. | Point to the story already in the HTML and the Svelte island’s `client="visible"`. Compare the plain settings script. Show `astrapress_bookmarks` in local storage. |
| 17:20–18:45 | Navigate to `/news/?demo=1`. Open the archive filters, select **Saved**, and find the story. Clear the filter. Reload with Network recording and filter requests by `_server-islands`. | React reads the saved record. Inspect `client="idle"` and the deferred fragment response separately. Show the Tech Wire source label, whether live or archived. |
| 18:45–19:35 | Open `/search/`, type **Astro** and inspect requests matching `pagefind`. Open a result. | The browser downloads parts of the generated index. Contrast this with the server request just seen. |
| 19:35–20:00 | Ask which feature breaks if the server runtime disappears. Return to the article and point out the single hydrated region. | Reading and local bookmarks can continue; live replacement needs the server. Close with the distinction between rendering HTML and starting browser behavior. |

**Rehearsal and recovery**

- Use `/demo/` to enable the project’s overlay. For clean network evidence, clear the log, disable cache and hard reload the target URL; client navigation can reuse loaded assets. Inspect the document response before relying on a visual badge.
- Rehearse with a built index. From the demo repository, `pnpm check`, `pnpm test`, then `DEPLOY_TARGET=node pnpm build` and `HOST=127.0.0.1 PORT=4321 node ./dist/server/entry.mjs` give a standalone alternative to the deployed site. `pnpm dev` alone does not generate Pagefind. Prepare the build while online.
- Confirm the chosen article starts unsaved and site storage is allowed. Protect **Save → Saved**, **Tech Wire** and **Pagefind**. Cut the globe first, then category navigation. If the network fails, use local pages and the archive fallback. Keep captures of a successful fragment and a Pagefind query for recovery.
- **If only 90 seconds remain:** 25 s article and Save, 40 s newsroom Saved and Tech Wire, 25 s search and conclusion. Preserve the three execution contexts.

**Demo sources:** [handbook 01][h01] · [02][h02] · [05][h05] · [08][h08] · [09][h09] · [globe bootstrap:182–199][globe] · [demo controls][demo].

## Evidence for later charts

Use **A** for the props comparison, **B** for Core Web Vitals and **E** for the GitHub stars slide in the main deck. **C–D** are in the Q&A appendix. Keep build time, field performance, lab scores and repository popularity on separate slides. Include the source and date.

### A. What the local build actually contains

Inspected the existing `../SE347-R12/dist/` on 2026-12-31. This is a local snapshot; the scheduled crawler can change it. No new benchmark run is implied.

| HTML file under `dist/` | `<astro-island>` elements | Client trigger | Decoded `props` attribute bytes |
|---|---:|---|---:|
| `index.html` | 0 | Three.js loaded by a script | — |
| `category/world/index.html` | 0 | — | — |
| `article/astro-7-islands-architecture/index.html` | 1 | `visible` | 198 |
| `news/index.html` | 1 | `idle` | 265,400 |
| `search/index.html` | 0 | Pagefind loaded by a script | — |

**Recheck before presenting:** Parse each built HTML document, count actual `astro-island` tags and measure the UTF-8 byte length of the HTML-decoded `props` attribute before JSON parsing. The explorer’s `articles` array held 326 entries; the toolbar carried `slug`, `title`, `source`, `lang`. This excludes framework bundles, markup escaping, compression and other scripts. The server island is a separate request. Never infer “zero JavaScript” from a count of zero framework islands.

### B. Mobile Core Web Vitals — main comparison

[PageSpeed Matters][field], published **2026-07-15**. HTTP Archive framework detection matched with Chrome UX Report field data. The text mentions May data and a June technology crawl; use the publication date in the footer. Buckets can overlap.

| Framework | Mobile origins | All three good | Good LCP | Good INP | Good CLS |
|---|---:|---:|---:|---:|---:|
| Astro | 35,500 | 48.0% | 76.7% | 88.9% | 94.5% |
| Next.js, all | 353,426 | 29.3% | 54.8% | 66.3% | 76.0% |
| Nuxt | 102,364 | 24.9% | 48.4% | 72.8% | 63.1% |

At the 75th percentile: Largest Contentful Paint ≤ 2.5 s, Interaction to Next Paint ≤ 200 ms, Cumulative Layout Shift ≤ 0.1. The Astro and Next.js pass rates differ by **18.7 percentage points**. Next.js App Router alone: 31.1% of 220,714 origins; it is a subset of the Next.js row. These samples differ in workload, implementation, audience and hosting.

**For an AstraPress measurement later:** enter the deployed article, category and cover URLs separately in [PageSpeed Insights][psi]. Record URL, date, device mode, field-data scope (page or origin), and median of several comparable Lighthouse runs. If CrUX lacks enough traffic, report field data as unavailable. Check indexing separately in [Google Search Console URL Inspection](https://support.google.com/webmasters/answer/9012289); a Lighthouse score cannot establish whether Google indexed a URL.

### C. Astro 7 build performance

**Follow-up to slide 11:** “What made Astro 7 builds faster?” Astro 7 replaced the Go `.astro` compiler with a Rust compiler, made **Sätteri** the default Rust-powered Markdown/MDX processor, and upgraded to **Vite 8**, whose bundler is Rust-based **Rolldown**. Projects depending on remark/rehype plugins can select the unified pipeline. The reader’s JavaScript runtime is a different concern.

| Site | Pages, approximately | Before (s) | After (s) |
|---|---:|---:|---:|
| Astro docs | 6,313 | 114.54 | 73.53 |
| Astro website | 308 | 62.70 | 24.24 |
| Biome | 6,488 | 176.39 | 149.90 |
| Cloudflare developer docs | 8,431 | 386.89 | 261.94 |
| Tauri | 7,117 | 86.12 | 55.33 |
| Aspire | 13,275 | 385.84 | 326.11 |

**Footer:** [Astro 7 release benchmarks](https://astro.build/blog/astro-7/#performance) · [v7 upgrade guide](https://docs.astro.build/en/guides/upgrade-to/v7/) · [Vite 8](https://vite.dev/blog/announcing-vite8). The Astro team reports **15–61% shorter whole builds** on a MacBook Pro M4 Pro, 48 GB RAM. The table combines compiler, Markdown, bundling and rendering changes. The isolated compiler change was roughly 6% on Astro docs. Do not label these as Sätteri-only measurements or AstraPress results.

### D. What the Next.js comparisons actually tested

| Source | Setup | Astro | Next.js | How to use it |
|---|---|---:|---:|---|
| [Video, 03:56–04:10](https://youtu.be/U0svTvpGHMA?t=236) | Lighthouse, two 30-post blogs, Next.js static generation | 100 | 88 | Scores out of 100 |
| [Same video, 04:10–04:19](https://youtu.be/U0svTvpGHMA?t=250) | Simulated slow 4G | >95 | ≈75 | Attributed estimates |
| [Cosmic, updated 2026-08-28][cosmic] | Build time, Astro 6.4 vs Next.js 16 | 45 s | 41 s | One vendor comparison |
| Cosmic | npm packages | 478 | 523 | Dependency count |
| Cosmic | Build cache | 42.45 MB | 103.75 MB | Build storage |

The [video’s English auto-captions](https://youtu.be/U0svTvpGHMA) describe **30 posts**. They do not support the remembered “50 Markdown files” setup or a Google indexing comparison. The test artifacts and repeatability were not verified. Cosmic generated apps from the same prompts, gives limited run details, and explicitly did not rerun on Astro 7. Use these to explain why build and browser measurements can point in different directions.

### E. Community interest — GitHub stars

**Snapshot 2026-12-31**, GitHub GraphQL `Repository.stargazerCount`, same query for all seven. Retain the repository names and snapshot date when redrawing.

| Project | Repository | Stars |
|---|---|---:|
| React | [react/react](https://github.com/react/react) | 251,743 |
| Next.js | [vercel/next.js](https://github.com/vercel/next.js) | 144,196 |
| Svelte | [sveltejs/svelte](https://github.com/sveltejs/svelte) | 90,595 |
| Astro | [withastro/astro](https://github.com/withastro/astro) | 65,062 |
| Nuxt | [nuxt/nuxt](https://github.com/nuxt/nuxt) | 61,190 |
| Vue 3 | [vuejs/core](https://github.com/vuejs/core) | 55,619 |
| Remix | [remix-run/remix](https://github.com/remix-run/remix) | 33,530 |

**Say:** These repositories include UI libraries and application frameworks with different ages and histories. Vue uses the current core repository, excluding the older Vue 2 repository. Stars measure interest in a repository. For a hiring claim, collect actual job postings by location and time period.

**Ecosystem context:** [The Astro Technology Company joined Cloudflare on 2026-01-16](https://blog.cloudflare.com/astro-joins-cloudflare/). Astro remains MIT-licensed and supports other hosts. AstraPress’s Netlify and Node targets are concrete examples.

## Backup questions and source notes

Use the [Q&A appendix](pages/05-qa-and-backup.md) if asked. It follows the timed presentation; the longer source notes are below.

### What else can directives do?

Use the [directives reference][template-directives] as a lookup table. A directive must be visible in the template for Astro to process it; passing one through a spread object does not work.

| Purpose | Directives | What to point out |
|---|---|---|
| Classes and content | `class:list`, `set:text`, `set:html` | `class:list` combines conditional classes. `set:text` escapes strings like a regular text expression. `set:html` inserts markup directly; sanitize untrusted HTML first. |
| Browser interaction | `client:load`, `client:idle`, `client:visible`, `client:media`, `client:only` | Five built-ins. Integrations can [register custom triggers](https://docs.astro.build/en/reference/integrations-reference/#addclientdirective-option). `visible` accepts `rootMargin`; `idle` accepts `timeout`. |
| Server rendering | `server:defer` | Request a fragment separately; supply initial content through `slot="fallback"`. |
| Styles and scripts | `is:global`, `is:inline`, `define:vars` | Disable CSS scoping, leave scripts or styles unprocessed, or pass frontmatter values into a script or style. On a script, `define:vars` implies `is:inline`. [BaseLayout:72][layout-vars] passes public reading preferences this way. Never pass secrets. |
| Literal content | `is:raw` | Tell Astro to leave a tag’s children unparsed, useful for displaying template syntax containing braces. |

**Version detail:** In Astro 7.5.3, the installed `@astrojs/runtime` 0.1.5 and [pinned `idle.ts`][idle-runtime] use `requestIdleCallback` when available. Otherwise `setTimeout` schedules the callback with the configured timeout or a 200 ms default. This describes scheduling; the component still has to load and hydrate.

### Are the Node, Netlify and Next.js adapters the same?

For Astro, `@astrojs/node` can produce a standalone server that you operate; `@astrojs/netlify` packages on-demand routes for Netlify’s infrastructure. Both can use Node.js. If the comparison is **two frameworks on Netlify**, the [Next.js adapter](https://docs.netlify.com/build/frameworks/framework-setup-guides/nextjs/overview/) handles Next.js features such as its routing and caching, while [Astro’s adapter][netlify] handles Astro routes and server islands. Choose the adapter for the framework and deployment target.

### Where can we inspect the demo implementation?

| Topic | Files to open | Point to make |
|---|---|---|
| Content and routes | [Crawler workflow][crawl], [news.ts][news-lib], [article route][article], [category route][category] · [handbook 03][h03] and [06][h06] | The six-hour crawl updates input files. A rebuild publishes the static pages. Current and retained stories are reconciled by slug. |
| Layouts | [BaseLayout:209,230][layout], [article:49–50][article] | The article supplies `slot="reading-progress"` alongside its default content. |
| State across frameworks | [ReadingToolbar.svelte][toolbar], [NewsExplorer.tsx][explorer] | Svelte writes `astrapress_bookmarks`. React reads it on mount. `astrapress:bookmarks-changed` notifies same-window listeners; `storage` covers other tabs. |
| Slow live data | [LiveBreakingWidget][live], [TechWire][wire] | The top-story request has a 2,200 ms timeout; individual item requests have 2,000 ms each. If no usable results arrive, the archive stays useful. |
| Search | [Build script][search-build], [search.astro][search-page], [Pagefind][pagefind] | The index is built from public HTML. Browser search checks articles first, then widens the query. A protected or rapidly changing index could justify a request-time search endpoint. |
| Deployment | [astro.config.mjs][config], [Dockerfile][docker], [handbook 07][h07] | The default Netlify adapter runs the server island in a function; `DEPLOY_TARGET=node` selects the standalone Node server. |

### How can we infer static route types?

The [Markdown endpoint][md-endpoint] uses `satisfies GetStaticPaths` to check the return shape while keeping the inferred fields. The [article route][article] declares `interface Props` explicitly. For a typed variation, import all three utility types from `astro` and add the two aliases after the existing function:

```ts
export const getStaticPaths = (async () => {
  const chapters = await getHandbookChapters();
  return chapters.map(({ slug, entry }) => ({
    params: { slug },
    props: { entry, slug },
  }));
}) satisfies GetStaticPaths;

type Params = InferGetStaticParamsType<typeof getStaticPaths>;
type Props = InferGetStaticPropsType<typeof getStaticPaths>;
```

### Can a slot pass data back like a React render prop?

Plain slots project markup into the wrapper. In AstraPress the article supplies progress markup and the layout chooses its position. For a React comparison, use `children` for the story and a `readingProgress` JSX prop for the extra region. React can invoke a render function again as client state changes. Astro also supports function children: [`Astro.slots.render(name, args)`](https://docs.astro.build/en/reference/astro-syntax/#astroslotsrender) forwards arguments at render time and returns HTML. That mechanism alone cannot keep live browser state synchronized. See [client scripts](https://docs.astro.build/en/guides/client-side-scripts/) and [CSS scoping](https://docs.astro.build/en/guides/styling/).

### Is `getEntry()` a SQL join?

No. [AstraPress’s current merge][news-lib] reconciles two sets of crawled records by slug; the article route finds related items by category. **Proposal:** if the newsroom later adds an `authors` collection, migrate editorial `author` strings to author IDs, use `author: reference('authors')` in the schema, then resolve `await getEntry(editorialEntry.data.author)` and handle an absent author. A reference carries a collection and ID. `getEntries()` resolves several references. The developer still chooses how to combine and filter the records. [Content API: `reference()`](https://docs.astro.build/en/reference/modules/astro-content/#reference).

### What does the TypeScript setup buy us? Why can the editor still disagree?

**Snapshot 2026-12-31:** The [lockfile][lock] resolves Astro 7.5.3 and TypeScript 7.1.2. Use the project’s [tsconfig.json][tsconfig] and [package scripts][package] as the source of truth for this example.

| Layer | What to show | What to check when it fails |
|---|---|---|
| Generated types | `astro sync` and `.astro/types.d.ts` | Refresh types after changing a collection or config. |
| TypeScript compiler | `pnpm check` runs `astro sync && tsc --noEmit --runExternalCode` | Run it in a trusted checkout: mappers execute dependency code. `astro build` is a separate step. |
| File formats | `@astrojs/ts-content-mapper` for `.astro`, `@sveltejs/ts-content-mapper` for `src/**/*` | Each format needs its own mapping. React JSX settings alone cannot describe a Svelte template. |
| Editor | Astro language server, TypeScript language features, Svelte tooling | Compare a prop error and Go to Definition in the editor with CLI diagnostics. A successful build cannot prove that editor references work. |

The classic [`@astrojs/ts-plugin`](https://docs.astro.build/en/guides/typescript/#typescript-editor-plugin) helps editor tooling understand Astro imports. The [TS 7.1+ content mapper](https://github.com/withastro/astro/blob/main/packages/language-tools/ts-content-mapper/README.md) supplies a TypeScript-readable view of a component for the compiler. The project still lists `@astrojs/check`, but the script above is the one actually invoked.

**Neovim follow-up:** [Language server 2.17.5’s startup code](https://github.com/withastro/astro/blob/%40astrojs/language-server%402.17.5/packages/language-tools/language-server/src/nodeServer.ts) requires a JS SDK with `typescript.js` or `tsserverlibrary.js`. The native TS 7 installation alone does not supply that API. The supplied setup notes use a separate TS 6 SDK for `astro-ls`, add `astro` to the TypeScript LSP filetypes and set `initializationOptions.runExternalCode = true` for the trusted workspace. The `--runExternalCode` in `pnpm check` is a compiler invocation. [PR #17852](https://github.com/withastro/astro/pull/17852) was open at review time: the proposed `typescriptHandledByContentMapper` handoff would let Astro keep HTML/CSS features and avoid duplicate TS services. Recheck the installed version before demonstrating this; the local editor session was not tested.

### Does Astro support Bun?

[Astro documents Bun](https://docs.astro.build/en/recipes/bun/) and warns about integration compatibility. Separate the package manager, the process running Astro, and the deployed runtime. [Bun’s Astro guide](https://bun.com/guides/ecosystem/astro) explains why `bunx` may still launch Node and how `--bun` selects Bun explicitly. AstraPress lists Bun in `mise.toml`, pins pnpm in `package.json`, and invokes Node for crawling and search indexing. Keep the rehearsed Node workflow for this demo. [The supplied Bun comparison](https://dev.to/lovestaco/bun-vs-node-for-astro-static-site-builds-4okk) is a reason to test plugin compatibility and repeat builds on the same machine before changing runtimes.

### What else would an Astro team get?

- **Integrations:** Browse [official and community packages][directory]. [Markdoc](https://docs.astro.build/en/guides/integrations-guide/markdoc/) adds another content syntax. [Partytown](https://docs.astro.build/en/guides/integrations-guide/partytown/) can move suitable third-party scripts to a worker. Neither is enabled here. In AstraPress, `@astrojs/rss` is a helper called by [rss.xml.ts][rss]; [llms.txt.ts][llms] is a custom endpoint linking to the ten Markdown chapters. The sitemap integration excludes `/globe-lab`.
- **Languages:** `sourceLang: 'vi' | 'en'` selects article metadata and helps the speech toolbar. [Astro i18n routing](https://docs.astro.build/en/guides/internationalization/) could add locale URLs, default locale handling and fallbacks. **Proposal:** translate the same story into `/vi/article/...` and `/en/article/...`; the current configuration has no locale routes.
- **Animation:** [View transitions][transitions] support `transition:name` to match elements, `transition:animate` for animation and `transition:persist` to retain an element. Matching a story card image to the article hero would be an extension. The actual project uses `ClientRouter`, `astro:page-load` and `astro:before-swap` for navigation and cleanup.
- **Developer tools:** In `astro dev`, [Dev Toolbar](https://docs.astro.build/en/guides/dev-toolbar/) provides Menu, Inspect (island props and directives), Audit (basic performance/accessibility checks) and Settings. AstraPress’s `/demo/`, X-Ray Islands and Perf HUD are project features. Use Lighthouse for a separate lab measurement.
- **Further comparison:** [Nuxt](https://nuxt.com/docs/4.x/guide/concepts/rendering) offers universal rendering and per-route rules; [SvelteKit](https://svelte.dev/docs/kit/page-options) can change prerendering, SSR and client rendering per route. [Qwik](https://qwik.dev/docs/concepts/resumable/) illustrates resumability. Keep these as alternatives if asked about the wider framework table in the human notes.

### Could readers chat with the archive?

**Proposal only.** Start with a question whose answer is in the handbook: “Why does Tech Wire sometimes show archived stories?” A useful answer should cite [chapter 04][h04] and link back to its source.

1. Retrieve candidate articles or handbook passages. The current `/llms.txt` lists handbook links; the existing `/docs/{slug}/index.md` endpoint serves the text. The file list alone provides no search or chat service.
2. Add a small chat UI and an on-demand `POST /api/chat`. Validate and limit requests, retrieve only authorized passages, treat fetched text as untrusted, and return citations or “insufficient evidence.” Keep provider credentials on the server.
3. For example, declare `MODEL_API_KEY: envField.string({ context: 'server', access: 'secret' })` in a proposed [environment schema][env]. Astro supports client/public, server/public and server/secret fields. It rejects client/secret. By default, importing `astro:env/server` triggers secret validation. To validate secrets at startup, set [`env.validateSecrets: true`](https://docs.astro.build/en/reference/configuration-reference/#envvalidatesecrets). The current crawler reads secrets in GitHub Actions.
4. [MCP](https://modelcontextprotocol.io/) can expose retrieval tools to a compatible assistant. [Astro’s own MCP server](https://docs.astro.build/en/guides/build-with-ai/#astro-docs-mcp-server) searches Astro documentation. [WebMCP](https://developer.chrome.com/blog/webmcp-epp) is a browser-facing proposal for exposing page actions to agents. Neither automatically indexes AstraPress or supplies the reader-facing chat. A basic chat endpoint can work without either.

[project]: https://github.com/SE347-R12/SE347-R12/tree/8cc20c3
[site]: https://astrapress-se347.netlify.app/
[story]: https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/src/data/editorial/astro-7-islands-architecture.mdx
[handbook]: https://github.com/SE347-R12/SE347-R12/tree/8cc20c3/docs/handbook
[h01]: https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/docs/handbook/01-astro-la-gi-va-vi-sao-nhanh.md
[h02]: https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/docs/handbook/02-kien-truc-islands-va-da-framework.md
[h03]: https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/docs/handbook/03-cau-truc-du-an-va-file-astro.md
[h04]: https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/docs/handbook/04-ssg-ssr-va-server-islands.md
[h05]: https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/docs/handbook/05-giai-ma-trang-bia-3d-scrollytelling.md
[h06]: https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/docs/handbook/06-robot-cao-tin-github-actions.md
[h07]: https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/docs/handbook/07-deploy-netlify-va-ban-giao-non-tech.md
[h08]: https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/docs/handbook/08-huong-dan-chay-thu-va-su-co-demo.md
[h09]: https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/docs/handbook/09-so-tay-thuyet-trinh-va-hoi-dap.md
[layout]: https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/src/layouts/BaseLayout.astro#L209-L230
[layout-vars]: https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/src/layouts/BaseLayout.astro#L72
[home-template]: https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/src/pages/index.astro#L25
[settings]: https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/src/components/astro/DisplaySettings.astro
[article]: https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/src/pages/article/%5Bslug%5D.astro#L15-L134
[collections-src]: https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/src/content.config.ts
[crawl]: https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/.github/workflows/crawl-news.yml
[news-lib]: https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/src/lib/news.ts#L111-L143
[md-endpoint]: https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/src/pages/docs/%5Bslug%5D/index.md.ts
[category]: https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/src/pages/category/%5Bslug%5D/%5B...page%5D.astro#L16-L59
[news-page]: https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/src/pages/news/index.astro#L49-L122
[live]: https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/src/components/server/LiveBreakingWidget.astro
[wire]: https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/src/components/astro/TechWire.astro
[toolbar]: https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/src/components/svelte/ReadingToolbar.svelte#L11-L49
[explorer]: https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/src/components/react/NewsExplorer.tsx#L116-L134
[config]: https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/astro.config.mjs#L10-L17
[docker]: https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/Dockerfile
[search-build]: https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/scripts/build-search.mjs
[search-page]: https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/src/pages/search.astro#L57-L87
[globe]: https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/src/components/scene3d/cinematicGlobeBootstrap.ts#L182-L199
[demo]: https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/src/pages/demo.astro
[rss]: https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/src/pages/rss.xml.ts
[llms]: https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/src/pages/llms.txt.ts
[package]: https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/package.json
[lock]: https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/pnpm-lock.yaml
[tsconfig]: https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/tsconfig.json

[islands]: https://docs.astro.build/en/concepts/islands/
[miller]: https://jasonformat.com/islands-architecture/
[frameworks]: https://docs.astro.build/en/guides/framework-components/
[slots]: https://docs.astro.build/en/basics/astro-components/#slots
[collections]: https://docs.astro.build/en/guides/content-collections/
[routing]: https://docs.astro.build/en/guides/routing/
[typescript]: https://docs.astro.build/en/guides/typescript/
[ondemand]: https://docs.astro.build/en/guides/on-demand-rendering/
[renderer]: https://github.com/withastro/astro/blob/0101b4b7a77f747cfa61b72d4dcbe4b5ec2fd74d/packages/runtime/src/internal/server/render/astro/render-template.ts
[island-runtime]: https://github.com/withastro/astro/blob/0101b4b7a77f747cfa61b72d4dcbe4b5ec2fd74d/packages/runtime/src/internal/server/astro-island.ts#L139-L259
[directives]: https://docs.astro.build/en/reference/directives-reference/#client-directives
[template-directives]: https://docs.astro.build/en/reference/directives-reference/
[idle-runtime]: https://github.com/withastro/astro/blob/0101b4b7a77f747cfa61b72d4dcbe4b5ec2fd74d/packages/runtime/src/internal/client/idle.ts
[sharing]: https://docs.astro.build/en/recipes/sharing-state-islands/
[transitions]: https://docs.astro.build/en/guides/view-transitions/
[server-islands]: https://docs.astro.build/en/guides/server-islands/
[netlify]: https://docs.astro.build/en/guides/integrations-guide/netlify/
[node]: https://docs.astro.build/en/guides/integrations-guide/node/
[directory]: https://astro.build/integrations/
[pagefind]: https://pagefind.app/docs/
[endpoints]: https://docs.astro.build/en/guides/endpoints/
[env]: https://docs.astro.build/en/guides/environment-variables/#define-your-schema
[field]: https://www.pagespeedmatters.com/resources/data-studies/core-web-vitals-next-nuxt-astro
[vitals]: https://web.dev/articles/vitals
[psi]: https://pagespeed.web.dev/
[cosmic]: https://www.cosmicjs.com/blog/nextjs-vs-astro-choosing-the-right-framework-for-your-project#what-real-build-data-shows
[next-components]: https://nextjs.org/docs/app/getting-started/server-and-client-components
[next-layouts]: https://nextjs.org/docs/app/getting-started/layouts-and-pages
