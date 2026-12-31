---
layout: center
class: topic-opening
level: 1
title: Islands, content and routing
---

<p class="topic-number">02</p>

# Islands, content and routing

---
hideInToc: true
---

## Client islands: hydrate when needed

- `client:load` → page load
- `client:visible` → enters viewport
- `client:idle` → browser idle
- `client:media` → media query matches
- `client:only` → browser mount; no component HTML

No directive → HTML, no hydration.

<Footnotes>
  <Footnote><a href="https://docs.astro.build/en/reference/directives-reference/#client-directives">Client directives</a></Footnote>
</Footnotes>

<!--
- `client:only="react"` mounts without server-rendered component HTML.
-->

---
hideInToc: true
layout: two-cols-header
---

## AstraPress: hydration and props cost

**Svelte + React** · separate runtimes

::left::

Article (Svelte) · **198 B** decoded props

```astro
<!-- src/pages/article/[slug].astro -->
<ReadingToolbar
  client:visible
  slug={article.slug} title={article.title}
  source={article.source} lang={article.sourceLang}
/>
```

::right::

Newsroom (React) · **265,400 B** decoded props

```astro {*}{startLine:116}
<!-- src/pages/news/index.astro -->
<NewsExplorer client:idle articles={explorerPayload} />
```

<Footnotes>
  <Footnote><a href="https://docs.astro.build/en/reference/directives-reference/#client-directives">Client directives</a> · <a href="https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/src/pages/article/%5Bslug%5D.astro#L91">Article</a> · <a href="https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/src/pages/news/index.astro#L117">Newsroom</a> · Local build, 2026-12-31</Footnote>
</Footnotes>

<!--
- No directive means HTML without hydration.
- **Mixing frameworks:** Each island hydrates with its own framework runtime.
  - Bookmarks share the `astrapress_bookmarks` storage key; storage and custom events synchronize changes.
  - Next, see another way to share state across frameworks.
- **Props cost:** Four article fields (198 B) vs. 326 newsroom summaries (265,400 B).
  - Count decoded props in the initial HTML. Exclude bundles and compression.
  - `client:idle` delays hydration; those props still arrive with the HTML.
-->

---
hideInToc: true
layout: two-cols-header
---

## Shared state across client islands

::left::

```js
// src/cartStore.js
import { atom } from 'nanostores';
export const cartOpen = atom(false);
```

::right::

```svelte
<!-- src/components/OpenCart.svelte -->
<script>
  import { cartOpen } from '../cartStore.js';
</script>

<button onclick={() => cartOpen.set(true)}>
  Open cart
</button>
```

<Footnotes>
  <Footnote><a href="https://docs.astro.build/en/recipes/sharing-state-islands/">Astro: Share state between islands</a></Footnote>
</Footnotes>

<!--
- Framework context does not cross island roots; Svelte updates a shared Nano Store.
-->

---
hideInToc: true
layout: two-cols-header
---

## Shared state: subscribe and hydrate

::left::

```jsx
// src/components/Cart.jsx
import { useStore } from '@nanostores/react';
import { cartOpen } from '../cartStore.js';

export default function Cart() {
  const open = useStore(cartOpen);
  return open ? <aside>Cart</aside> : null;
}
```

::right::

```astro
---
// src/pages/index.astro
import OpenCart
  from '../components/OpenCart.svelte';
import Cart from '../components/Cart.jsx';
---
<OpenCart client:load />
<Cart client:load />
```

<Footnotes>
  <Footnote><a href="https://docs.astro.build/en/recipes/sharing-state-islands/">Astro: Share state between islands</a></Footnote>
</Footnotes>

<!--
- Framework context does not cross separate island roots.
  - Svelte calls `.set(true)` on the shared Nano Store; React subscribes with `useStore`.
  - Both use `client:load` so they hydrate and can interact.
- The example needs Astro’s Svelte and React integrations plus `nanostores` and `@nanostores/react`.
- This in-memory store is local to the page/tab, is not persisted, and does not share state with the server or other users.
- Unlike these client islands, the next island renders its fresh fragment on the server.
-->

---
hideInToc: true
---

## Server islands: one fresh fragment

<img class="deck-diagram" src="/diagrams/server-island.svg" alt="A cached page shows a fallback while the browser requests a server-rendered fragment, then replaces the fallback with fresh HTML." />

`server:defer` renders the fragment separately on the server.

```astro {*}{startLine:119}
<!-- src/pages/news/index.astro -->
<LiveBreakingWidget server:defer>
  <TechWire slot="fallback" />
</LiveBreakingWidget>
```

<Footnotes>
  <Footnote><a href="https://docs.astro.build/en/guides/server-islands/">Server islands</a> · <a href="https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/src/pages/news/index.astro#L120-L122">AstraPress newsroom</a></Footnote>
</Footnotes>

<!--
- Astro sends the shared page with a fallback; a browser script requests the deferred component, then replaces the fallback with server-rendered HTML.
- AstraPress uses this pattern for live headlines, with archive links in the fallback. This adds a round trip and needs a server runtime; reserve space to avoid layout shifts.
-->

---
hideInToc: true
layout: two-cols-header
---

## Content collections: files to typed data

::left::

<img class="deck-diagram" src="/diagrams/content-collections.svg" alt="Markdown, JSON and a CMS feed a loader and schema to produce typed content entries." />

::right::

```ts
// src/content.config.ts
const articleSchema = z.object({
  publishedAt: z.coerce.date(),
});

const articles = defineCollection({
  loader: file('src/data/articles.json'),
  schema: articleSchema,
});
```

`"2026-01-01"` → `Date` during validation<br>
Unparseable date → validation error

<Footnotes>
  <Footnote><a href="https://docs.astro.build/en/guides/content-collections/">Content collections</a> · <a href="https://docs.astro.build/en/reference/content-loader-reference/">Loaders</a> · <a href="https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/src/content.config.ts#L20-L42">AstraPress config</a></Footnote>
</Footnotes>

<!--
- A collection groups related content. A loader specifies where records come from, whether files or a CMS. A Zod schema validates fields and supplies TypeScript types.
- AstraPress loads article JSON and validates it with `articleSchema`. Date strings become `Date` objects; unparseable dates fail validation. Templates can use the resulting date without parsing the string again.
- Use getCollection for a set of entries, getEntry for one, and render for Markdown content.
-->

---
hideInToc: true
---

## File-based routing: which URLs exist?

| File under `src/pages/` | Example URL |
|---|---|
| `index.astro` | `/` |
| `article/[slug].astro` | `/article/one-story/` |
| `category/[slug]/[...page].astro` | `/category/world/` or `/category/world/2/` |

<Footnotes>
  <Footnote><a href="https://docs.astro.build/en/guides/routing/">Routing</a> · <a href="https://docs.astro.build/en/guides/internationalization/">i18n routing</a></Footnote>
</Footnotes>

<!--
- Index maps to the directory root; a slug is one segment, while a rest parameter can represent zero or more.
- On demand, the server can read `Astro.params` from the request.
-->

---
hideInToc: true
---

## Static paths: params and props

```astro
---
// src/pages/article/[slug].astro
export function getStaticPaths() {
  return [
    { params: { slug: 'hello' }, props: { title: 'Hello' } },
    { params: { slug: 'world' }, props: { title: 'World' } },
  ];
}
const { title } = Astro.props;
---
<h1>{title}</h1>
```

`params.slug` → `/article/hello/`, `/article/world/`<br>
`props.title` → each page’s `<h1>`

<Footnotes>
  <Footnote><a href="https://docs.astro.build/en/reference/routing-reference/#getstaticpaths">getStaticPaths</a></Footnote>
</Footnotes>

<!--
- Static routes enumerate the paths to build; props pass data into each rendered page.
-->

---
hideInToc: true
transition: slide-up
---

## Pagination: generate category pages

```ts {*}{startLine:47}
// src/pages/category/[slug]/[...page].astro
return paginate(filtered, {
  params: { slug: cat.slug },
  pageSize: 18,
  props: { category: cat },
});
```

`page.data` → current items · `[...page]` → `/category/world/` or `/category/world/2/`

<Footnotes>
  <Footnote><a href="https://docs.astro.build/en/guides/routing/">Routing</a> · <a href="https://docs.astro.build/en/guides/internationalization/">i18n routing</a> · <a href="https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/src/pages/category/%5Bslug%5D/%5B...page%5D.astro#L48-L52">AstraPress category route</a></Footnote>
</Footnotes>

<!--
- AstraPress uses `paginate()` to generate category page URLs and passes the category as a prop.
- Astro also provides i18n routing. Next, consider URLs that run code and return data.
-->
