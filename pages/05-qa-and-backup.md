---
layout: center
class: topic-opening
title: Q&A and backup
level: 1
---

<p class="topic-number">05</p>

# Q&A and backup

<!--
- These slides are an untimed appendix for questions after the demonstration.
-->

---
hideInToc: true
---

## What else can directives do?

- **Content:** `class:list`, `set:text`, `set:html`
- **Execution:** `client:*`, `server:defer`
- **Control:** `is:global`, `is:inline`, `define:vars`, `is:raw`

<Footnotes><Footnote><a href="https://docs.astro.build/en/reference/directives-reference/">Astro directives reference</a></Footnote></Footnotes>

<!--
- Directives must be visible in the template, not hidden in a spread.
- `set:html` inserts raw markup: sanitize untrusted input. `set:text` escapes it.
- Five client triggers are built in; integrations may add more. `visible` accepts `rootMargin`; `idle` accepts `timeout`.
- Astro 7.5.3 uses `requestIdleCallback` or a timer fallback for idle scheduling; loading and hydration still follow.
- `server:defer` can supply a fallback. `define:vars` on scripts implies inline execution; never expose secrets.
-->

---
hideInToc: true
---

## Are the Node, Netlify and Next.js adapters the same?

**No:** choose the adapter for the framework and host.

- Astro Node: operate a standalone server
- Astro Netlify: package routes for Netlify
- Next.js on Netlify: handle Next.js features

<Footnotes><Footnote><a href="https://docs.astro.build/en/guides/integrations-guide/node/">Astro Node</a> · <a href="https://docs.astro.build/en/guides/integrations-guide/netlify/">Astro Netlify</a> · <a href="https://docs.netlify.com/build/frameworks/framework-setup-guides/nextjs/overview/">Next.js on Netlify</a></Footnote></Footnotes>

<!--
- Both Astro deployment options can use Node.js, but their hosting and lifecycle differ.
- The Netlify Next.js adapter supports Next.js routing and caching; Astro's adapter handles Astro routes and server islands.
-->

---
hideInToc: true
---

## Where can we inspect the demo implementation?

- **Content and routes:** crawler · `src/lib/news.ts` · `src/pages/`
- **State:** `ReadingToolbar.svelte` → storage → `NewsExplorer.tsx`
- **Live and search:** `LiveBreakingWidget.astro` · Pagefind
- **Hosting:** `astro.config.mjs` · `Dockerfile`

<Footnotes><Footnote><a href="https://github.com/SE347-R12/SE347-R12/tree/8cc20c3">AstraPress source</a> · <a href="https://pagefind.app/docs/">Pagefind</a></Footnote></Footnotes>

<!--
- The six-hour crawler updates inputs; a rebuild publishes static pages. Current and retained records are reconciled by slug.
- The article supplies a named reading-progress slot to BaseLayout.
- Svelte writes `astrapress_bookmarks`; React reads it. A custom event notifies same-window listeners and `storage` covers other tabs.
- Live top stories have a 2,200 ms timeout; individual item requests have 2,000 ms timeouts. Archive content remains useful when no live results arrive.
- Search indexes public HTML; it searches articles first, then widens the query. Private or rapidly changing data may require a request-time endpoint.
- The default adapter is Netlify; `DEPLOY_TARGET=node` selects standalone Node.
-->

---
hideInToc: true
---

## How can we infer static route types?

`GetStaticPaths` checks the result; inference preserves its fields.

```ts {lines:true}
// src/pages/docs/[slug]/index.md.ts
export const getStaticPaths = (async () => {
  const chapters = await getHandbookChapters();
  return chapters.map(({ slug, entry }) => ({
    params: { slug }, props: { entry, slug },
  }));
}) satisfies GetStaticPaths;
```

<Footnotes><Footnote><a href="https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/src/pages/docs/%5Bslug%5D/index.md.ts">Markdown endpoint</a> · <a href="https://docs.astro.build/en/guides/typescript/">Astro TypeScript</a></Footnote></Footnotes>

<!--
- Import `GetStaticPaths`, `InferGetStaticParamsType` and `InferGetStaticPropsType` from `astro`.
- Apply the latter two to `typeof getStaticPaths` to derive params and props. The article route instead declares `interface Props` explicitly.
-->

---
hideInToc: true
---

## Can a slot pass data back like a React render prop?

- A plain slot **projects markup** into a wrapper.
- `Astro.slots.render(name, args)` passes arguments at render time.
- Live browser state still needs client code.

<Footnotes><Footnote><a href="https://docs.astro.build/en/reference/astro-syntax/#astroslotsrender">Astro.slots.render</a> · <a href="https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/src/layouts/BaseLayout.astro">BaseLayout</a></Footnote></Footnotes>

<!--
- AstraPress supplies reading-progress markup; the layout chooses its position.
- A React equivalent can use children for the story and a JSX prop for the extra region. React can invoke a render function again when client state changes; server-rendered slot arguments alone cannot synchronize that state.
-->

---
hideInToc: true
---

## Is `getEntry()` a SQL join?

**No.** It resolves a collection entry; your code combines data.

A future `author: reference('authors')` could link a story to an author.

<Footnotes><Footnote><a href="https://docs.astro.build/en/reference/modules/astro-content/#reference">Content references</a> · <a href="https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/src/lib/news.ts">AstraPress news data</a></Footnote></Footnotes>

<!--
- This author reference is a proposal, not the current schema. Migrate editorial author strings to IDs, resolve the reference with `getEntry`, and handle a missing author.
- `getEntries` resolves multiple references. The developer chooses filtering and composition.
- The current project reconciles crawled records by slug and selects related stories by category.
-->

---
hideInToc: true
---

## What does the TypeScript setup buy us? Why can the editor still disagree?

- Generated collection and route types
- `pnpm check`: sync + TypeScript with content mappers
- Editor language services are a **separate** layer

<Footnotes><Footnote><a href="https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/package.json">Project scripts</a> · <a href="https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/tsconfig.json">TypeScript config</a> · <a href="https://docs.astro.build/en/guides/typescript/">Astro TypeScript</a></Footnote></Footnotes>

<!--
- The snapshot resolves Astro 7.5.3 and TypeScript 7.1.2. `pnpm check` runs `astro sync && tsc --noEmit --runExternalCode`; build is separate.
- Run external code only in a trusted checkout. Astro and Svelte content mappers supply format-specific views; the editor also needs appropriate language services.
- Refresh generated types after collection or config changes. Compare CLI errors with editor diagnostics and Go to Definition; a build alone does not prove editor references work.
- The cited Neovim setup uses a separate JS TypeScript SDK for astro-ls; recheck language-server compatibility and configuration before a demonstration. The local editor session was not tested.
-->

---
hideInToc: true
---

## Does Astro support Bun?

**Yes**, with integration compatibility caveats.

Package manager ≠ Astro process ≠ deployment runtime

AstraPress demo: **pnpm + Node**

<Footnotes><Footnote><a href="https://docs.astro.build/en/recipes/bun/">Astro and Bun</a> · <a href="https://bun.com/guides/ecosystem/astro">Bun guide</a> · <a href="https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/package.json">Project scripts</a></Footnote></Footnotes>

<!--
- `bunx` can still launch Node; `--bun` explicitly selects Bun where supported.
- The project lists Bun in mise, pins pnpm, and invokes Node for crawling and search indexing.
- Test plugin compatibility and repeat comparable builds on the same hardware before changing runtimes.
-->

---
hideInToc: true
---

## What else would an Astro team get?

- **Integrations:** MDX, RSS, sitemap; more in the directory
- **i18n and transitions:** optional routing and navigation tools
- **Dev Toolbar:** inspect islands and audit common issues

<Footnotes><Footnote><a href="https://astro.build/integrations/">Integrations</a> · <a href="https://docs.astro.build/en/guides/internationalization/">i18n</a> · <a href="https://docs.astro.build/en/guides/view-transitions/">Transitions</a> · <a href="https://docs.astro.build/en/guides/dev-toolbar/">Dev Toolbar</a></Footnote></Footnotes>

<!--
- Markdoc and Partytown are options, not enabled here. AstraPress calls the RSS helper, supplies a custom llms.txt endpoint and excludes `/globe-lab` from its sitemap.
- `sourceLang` selects article metadata and assists speech; locale-prefixed routes would be a proposal, not current configuration.
- The project uses ClientRouter and page lifecycle events. Matching card and hero images via transitions would be an extension.
- X-Ray Islands and Perf HUD are project features; Dev Toolbar and Lighthouse are separate tools.
- Nuxt and SvelteKit offer route-level rendering choices; Qwik illustrates resumability.
-->

---
hideInToc: true
---

## Could readers chat with the archive?

**Proposal, not an existing feature.**

Retrieve authorized passages → answer with citations → admit insufficient evidence

Keep credentials on the server; validate and limit requests.

<Footnotes><Footnote><a href="https://docs.astro.build/en/guides/environment-variables/">Astro environment variables</a> · <a href="https://modelcontextprotocol.io/">MCP</a> · <a href="https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/src/pages/llms.txt.ts">Current llms.txt</a></Footnote></Footnotes>

<!--
- Existing llms.txt lists handbook links and the Markdown endpoint serves chapter text; neither provides search or chat.
- A proposed POST endpoint would retrieve authorized content, treat retrieved text as untrusted, enforce limits and return citations.
- A server-secret environment field keeps the provider key off the client; startup validation is optional with `env.validateSecrets`.
- MCP can expose retrieval tools and WebMCP can expose browser actions, but neither automatically indexes this archive or supplies a chat service. A basic endpoint needs neither.
-->

---
hideInToc: true
---

## What made Astro 7 builds faster?

Rust compiler · Sätteri Markdown/MDX · Vite 8 / Rolldown

| Whole build | Before | After |
|---|---:|---:|
| Astro docs · 6,313 pages | 114.54 s | 73.53 s |
| Cloudflare docs · 8,431 pages | 386.89 s | 261.94 s |
| Aspire · 13,275 pages | 385.84 s | 326.11 s |

<Footnotes><Footnote><a href="https://astro.build/blog/astro-7/#performance">Astro 7 release benchmarks</a> · <a href="https://docs.astro.build/en/guides/upgrade-to/v7/">Upgrade guide</a> · <a href="https://vite.dev/blog/announcing-vite8">Vite 8</a></Footnote></Footnotes>

<!--
- Astro reports 15–61% shorter whole builds on a MacBook Pro M4 Pro with 48 GB RAM. These combine compiler, Markdown, bundling and rendering changes; they are not Sätteri-only or AstraPress measurements.
- Other reported before/after times: Astro website, 308 pages, 62.70/24.24 s; Biome, 6,488 pages, 176.39/149.90 s; Tauri, 7,117 pages, 86.12/55.33 s.
- The isolated compiler improvement was about 6% on Astro docs. Projects needing remark/rehype plugins can select the unified pipeline. Build time is distinct from browser runtime.
-->

---
hideInToc: true
---

## What did the Next.js comparisons test?

- **30-post blogs:** Lighthouse 100 vs 88; simulated slow 4G >95 vs ≈75
- **Cosmic vendor test:** Astro 6.4 build 45 s vs Next.js 16 build 41 s
- Different measurements; **not a universal winner**

<Footnotes><Footnote><a href="https://youtu.be/U0svTvpGHMA?t=236">Blog comparison video</a> · <a href="https://www.cosmicjs.com/blog/nextjs-vs-astro-choosing-the-right-framework-for-your-project#what-real-build-data-shows">Cosmic comparison, updated 28 August 2026</a></Footnote></Footnotes>

<!--
- Video scores are attributed estimates; the English auto-captions describe 30 posts, not 50 Markdown files. Artifacts and repeatability were not verified; there is no supported Google indexing comparison.
- Cosmic used apps generated from the same prompts, gave limited run details and did not rerun on Astro 7. It also reported 478 vs 523 npm packages and 42.45 vs 103.75 MB build cache, Astro vs Next.js.
- Build time and browser lab performance measure different things; neither is field performance.
-->

---
hideInToc: true
---

## Handbook Q&A · edition and data

1. **Why a 3D globe?** Explore verified story locations on the edition cover.
2. **Why Astro, not Next.js?** Static reading pages plus selective islands fit this newspaper.
3. **Does 3D burden reading pages?** The globe is dynamically imported on the homepage.
4. **Where does news come from?** Scheduled RSS/API crawling; pins require location evidence.

<Footnotes><Footnote><a href="https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/docs/handbook/09-so-tay-thuyet-trinh-va-hoi-dap.md">AstraPress handbook · chapter 09</a> · <a href="https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/src/components/scene3d/cinematicGlobeBootstrap.ts">Globe bootstrap</a></Footnote></Footnotes>

<!--
- The cover is an interactive entry point; inner pages retain a newspaper reading experience.
- Next.js can also serve HTML early. Astro was chosen for content-first pages and independent controls, not because Next.js cannot make static pages.
- Check Network per route rather than promising no performance effect in every navigation scenario.
- Crawling runs every six hours. Editorial desk and verified event location are distinct; a source's location does not automatically become a story location.
-->

---
hideInToc: true
---

## Handbook Q&A · resilience and storage

5. **A source fails during crawling?** Retain valid previous stories where possible.
6. **How is Tech Wire fresh?** A server island fetches live data on request.
7. **The live API fails?** Timeouts and archive fallback reduce disruption.
8. **Search without a database?** Pagefind loads a build-generated index in the browser.

<Footnotes><Footnote><a href="https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/docs/handbook/09-so-tay-thuyet-trinh-va-hoi-dap.md">Handbook · chapter 09</a> · <a href="https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/src/components/server/LiveBreakingWidget.astro">Live widget</a> · <a href="https://pagefind.app/docs/">Pagefind</a></Footnote></Footnotes>

<!--
- The crawler reconciles valid current and retained records by slug before balancing categories.
- The initial HTML includes archive content; the deferred server fragment can replace it with live data and labels the archive fallback.
- Timeouts and error handling do not guarantee that all failures are impossible; the server or deployment can still fail.
- The build creates the Pagefind index from public HTML. The browser fetches index fragments as needed; no search backend is required.
-->

---
hideInToc: true
---

## Handbook Q&A · islands and rendering

9. **Where are saved stories and preferences?** Browser `localStorage`.
10. **Why React and Svelte together?** Independent islands demonstrate framework choice.
11. **`load`, `idle`, `visible`?** Start immediately, when idle, or in view.
12. **SSG or SSR?** Static pages plus an on-demand server island.

<Footnotes><Footnote><a href="https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/docs/handbook/09-so-tay-thuyet-trinh-va-hoi-dap.md">Handbook · chapter 09</a> · <a href="https://docs.astro.build/en/reference/directives-reference/#client-directives">Client directives</a></Footnote></Footnotes>

<!--
- Storage can be blocked; code handles storage errors. The bookmark event communicates within the window and the storage event covers other tabs.
- React and Svelte have separate roots and can coexist, but multiple runtimes add cost and cross-island coordination still needs a mechanism.
- Idle scheduling is not a guarantee that all page rendering is complete; hydration follows the trigger.
- Articles and category pages are prerendered. The adapter provides a runtime for the deferred Tech Wire fragment.
-->

---
hideInToc: true
---

## Handbook Q&A · cleanup and safety

13. **Does the globe leak GPU resources?** Cleanup disposes resources on navigation.
14. **Does speech continue after navigation?** Cleanup cancels speech synthesis.
15. **How is external HTML handled?** Sanitization and validation reduce XSS risk.
16. **What Astro capabilities stand out?** Collections, fonts, pagination and server islands.

<Footnotes><Footnote><a href="https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/docs/handbook/09-so-tay-thuyet-trinh-va-hoi-dap.md">Handbook · chapter 09</a> · <a href="https://docs.astro.build/en/guides/fonts/">Astro fonts</a></Footnote></Footnotes>

<!--
- The globe runs on demand and cleans up listeners and GPU resources on navigation or page hide. Cleanup reduces risk; it does not prove the absence of all leaks.
- Toolbar cleanup and the navigation lifecycle cancel speech. Browser behavior can vary.
- Sanitization removes unsafe HTML constructs; validation checks shape. Neither should be described as an absolute security guarantee.
- Self-hosted fonts can help with font delivery, but do not guarantee zero CLS. Collections and pagination are not exclusively new to Astro 7.
-->

---
hideInToc: true
---

## Handbook Q&A · verification and demo

17. **Automated checks?** Vitest, `pnpm check` and CI build.
18. **Why Netlify, not GitHub Pages?** Server islands need a runtime.
19. **An external image breaks?** A local fallback is attempted once.
20. **Where can we inspect the project?** `/architecture`, `/demo` and `/docs`.

<Footnotes><Footnote><a href="https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/docs/handbook/09-so-tay-thuyet-trinh-va-hoi-dap.md">Handbook · chapter 09</a> · <a href="https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/package.json">Project scripts</a></Footnote></Footnotes>

<!--
- `pnpm test` runs Vitest; `pnpm check` runs Astro sync followed by TypeScript with external content mappers. Do not rely on a fixed test count or claim the check script runs `astro check`.
- GitHub Pages serves static files but does not itself run the server fragment. Netlify supplies functions; standalone Node is another configured option.
- The image fallback avoids an infinite retry loop if the local fallback itself fails.
- Architecture explains the design; demo controls expose X-Ray Islands; the handbook is available under docs and included in the generated search index.
-->
