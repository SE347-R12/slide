---
layout: center
class: topic-opening
level: 1
title: Astro fundamentals
---

<p class="topic-number">01</p>

# Astro fundamentals

---
hideInToc: true
---

## Visible ≠ interactive

<img class="deck-diagram" src="/diagrams/visible-interactive.svg" alt="Two product-page timelines compare client rendering with HTML-first rendering, showing the gap between a visible size selector and an interactive one." />

**Hydration** connects visible HTML to state and event handlers.

<Footnotes>
  <Footnote><a href="https://web.dev/articles/rendering-on-the-web">Rendering on the Web</a> · <a href="https://docs.astro.build/en/concepts/islands/">Astro islands</a></Footnote>
</Footnotes>

<!--
- JavaScript download and execution compete with rendering and input, especially on slower phones.
- HTML can show the description and selector early; hydration connects the selector to state and handlers.
- Ask: does the description need hydration?
-->

---
hideInToc: true
---

## Islands architecture

<img class="deck-diagram" src="/diagrams/client-islands.svg" alt="A page with an interactive header and image carousel, surrounded by a static sidebar, content, and footer." />

HTML surrounds the two **client islands**.

<Footnotes>
  <Footnote><a href="https://jasonformat.com/islands-architecture/">Miller, Islands Architecture</a> · <a href="https://docs.astro.build/en/concepts/islands/#island-components">Astro islands</a> · <a href="https://docs.astro.build/en/guides/framework-components/">Framework components</a> · <a href="https://docs.astro.build/en/recipes/sharing-state-islands/">Sharing state</a></Footnote>
</Footnotes>

<!--
- Jason Miller described islands architecture in 2020: independent interactive regions surrounded by HTML.
- Here the header and image carousel are interactive; the sidebar, content and footer are static.
- Separately, if only two of ten components need browser behavior, do the other eight need hydration?
- Astro renders framework components to HTML by default; a client directive loads code for interaction.
- Each island owns its subtree; React context does not cross roots.
  - Combine controls that constantly share state; a small menu may only need native HTML or a short script.
-->

---
layout: two-cols-header
hideInToc: true
---

## Anatomy of an `.astro` component

::left::

`DisplaySettings.astro` · excerpts

```astro
<!-- src/components/astro/DisplaySettings.astro -->
---
import {
  DEFAULT_READING_PREFERENCES,
  READING_THEMES,
} from '../../lib/readingPreferences';
---
<span>{labels[theme]}</span>
<script>
  let prefs = loadReadingPreferences();
</script>
<style>
  .display-trigger, .size-button {
    display: grid;
  }
</style>
```

::right::

- **Frontmatter** → render-time data
- **Template** → markup
- **Script** → browser behavior
- **Style** → scoped CSS

<Footnotes>
  <Footnote><a href="https://docs.astro.build/en/basics/astro-components/#slots">Components &amp; slots</a> · <a href="https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/src/components/astro/DisplaySettings.astro">DisplaySettings</a></Footnote>
</Footnotes>

<!--
- Layouts are components; slots accept page content, including named regions.
- Browser scripts can access `localStorage`; `is:global` opts out of scoped styles.
-->

---
layout: two-cols-header
hideInToc: true
---

## Template directives

::left::

`class:list` · conditional class

```astro
<!-- src/pages/index.astro -->
<article
  class:list={[
    'edition-story', { lead: index === 0 }
  ]}
>
```

::right::

`set:html` · unescaped HTML; trust or sanitize first

```astro
<!-- src/pages/article/[slug].astro -->
{EditorialContent
  ? <EditorialContent />
  : <div set:html={html} />}
```

<Footnotes>
  <Footnote><a href="https://docs.astro.build/en/basics/astro-components/#slots">Components &amp; slots</a> · <a href="https://docs.astro.build/en/reference/directives-reference/">Directives</a> · <a href="https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/src/components/astro/DisplaySettings.astro">DisplaySettings</a> · <a href="https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/src/pages/index.astro#L25">Homepage</a> · <a href="https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/src/pages/article/%5Bslug%5D.astro#L134">Article</a></Footnote>
</Footnotes>

<!--
- `class:list` marks the first story as lead; `set:html` inserts unescaped prepared markup.
  - Trust or sanitize HTML first; ordinary text expressions are escaped.
-->

---
hideInToc: true
---

## When is HTML produced?

<img class="deck-diagram" src="/diagrams/rendering-modes.svg" alt="The same template produces HTML either at build time for prerendering or at request time for on-demand rendering." />

**Prerender** · cacheable; rebuild to update<br>
**On demand** · HTML on request; needs a runtime

<Footnotes>
  <Footnote><a href="https://docs.astro.build/en/guides/on-demand-rendering/">On-demand rendering</a> · <a href="https://github.com/withastro/astro/blob/0101b4b7a77f747cfa61b72d4dcbe4b5ec2fd74d/packages/runtime/src/internal/server/render/astro/render-template.ts">Astro renderer</a></Footnote>
</Footnotes>

<!--
- Rendering runs a compiled template with data to produce HTML.
  - A current time in frontmatter shows build time when prerendered, or request time when rendered on demand without caching.
- Prerendering is the default: cacheable, but updates need a rebuild.
- With an adapter, `export const prerender = false` opts a route into on-demand rendering for cookies and fresh data; it requires a runtime.
- Either mode can include islands: HTML production and browser behavior are separate decisions.
-->

---
hideInToc: true
transition: slide-up
---

## Opt a page into on-demand rendering

```astro
---
// src/pages/time.astro
export const prerender = false;
const now = new Date().toISOString();
---
<p>Server time: {now}</p>
```

Requires an **adapter** and server runtime.

<Footnotes>
  <Footnote><a href="https://docs.astro.build/en/guides/on-demand-rendering/">On-demand rendering</a></Footnote>
</Footnotes>

<!--
- Without caching, the timestamp is computed on each request; prerendering computes it at build time.
- HTML production and browser hydration are separate decisions.
- Handoff: what tells the browser when to turn a control on?
-->
