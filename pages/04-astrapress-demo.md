---
layout: center
class: topic-opening
level: 1
title: AstraPress demo
---

<p class="topic-number">04</p>

# AstraPress demo

---
layout: two-cols-header
hideInToc: true
---

## From article to newsroom

An interactive digital newspaper · **HTML, islands, server**

::left::

<a href="https://astrapress-se347.netlify.app/category/world/" target="_blank" rel="noopener noreferrer">Launch AstraPress ↗</a>

<a href="https://astrapress-se347.netlify.app/article/astro-7-islands-architecture/?demo=1" target="_blank" rel="noopener noreferrer">Article</a> · <a href="https://astrapress-se347.netlify.app/news/?demo=1" target="_blank" rel="noopener noreferrer">Newsroom</a> · <a href="https://astrapress-se347.netlify.app/search/" target="_blank" rel="noopener noreferrer">Search</a> · <a href="https://astrapress-se347.netlify.app/demo/" target="_blank" rel="noopener noreferrer">Demo controls</a>

::right::

**Svelte → `astrapress_bookmarks` → React**

```ts
// src/components/svelte/ReadingToolbar.svelte
localStorage.setItem(
  BOOKMARK_KEY, JSON.stringify(next)
);
```

```ts
// src/components/react/NewsExplorer.tsx
const raw = localStorage.getItem(
  BOOKMARK_STORAGE_KEY
);
```

<Footnotes>
  <Footnote><a href="https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/docs/handbook/08-huong-dan-chay-thu-va-su-co-demo.md" target="_blank" rel="noopener noreferrer">Hướng dẫn chạy thử</a> · <a href="https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/src/components/svelte/ReadingToolbar.svelte#L11-L39" target="_blank" rel="noopener noreferrer">Svelte</a> · <a href="https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/src/components/react/NewsExplorer.tsx#L40-L40" target="_blank" rel="noopener noreferrer">React key</a> · <a href="https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/src/components/react/NewsExplorer.tsx#L116-L129" target="_blank" rel="noopener noreferrer">React read</a></Footnote>
</Footnotes>

<!--
1. **World:** Hard reload with Network open. Find headlines and links in the document response, then follow page 2.
   - Zero framework islands can still mean shared browser scripts.
2. **Optional globe:** Open `/?demo=1` and select a pin. The homepage dynamically imports the Three.js scene.
3. **Article:** Enable X-Ray Islands. Inspect `ReadingToolbar` (`client="visible"`) and the story already in HTML.
   - Change Aa, save the article and show `astrapress_bookmarks` in local storage.
4. **Newsroom:** Follow Filter dispatches → Saved. Find the story, then clear the filter.
   - Svelte wrote the bookmark; React read it. Member 2 can explain this while Member 4 keeps browser control.
   - Reload with Network recording and filter `_server-islands`. Contrast the deferred HTML response with `client="idle"` and show the Tech Wire source label.
5. **Search:** Type `Astro`, inspect `pagefind` requests, and open a result.
   - Compare the browser’s index downloads with the server fragment request.

**Preparation and recovery**

- Prepare tabs and the local build while online. Use one browser profile with storage enabled; start with the article unsaved.
- Use `/demo/` for the overlay. For clean traces, clear Network, disable cache, hard reload, and inspect the document response.
- Local fallback: `pnpm check`, `pnpm test`, `DEPLOY_TARGET=node pnpm build`, then `HOST=127.0.0.1 PORT=4321 node ./dist/server/entry.mjs`.
  - `pnpm dev` alone does not generate Pagefind.
- Cut the globe first, then category navigation. Keep Save → Saved, Tech Wire and Pagefind.
  - If the network fails, use local pages, the archive fallback and prepared captures of a server fragment and Pagefind query.
-->

---
layout: center
hideInToc: true
transition: slide-up
---

## What breaks without the server?

Reading · Saved stories · Live Tech Wire

<!--
- Ask which feature breaks if the server runtime disappears.
- Reading and local bookmarks can continue; the live Tech Wire replacement needs the server.
- Close by distinguishing producing HTML from starting browser behavior.
-->
