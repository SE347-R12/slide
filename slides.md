---
theme: academic
title: "What is Astro? Building content-driven websites"
layout: cover
coverAuthor: SE347 · AstraPress
coverDate: ''
hideInToc: true
transition: slide-left
colorSchema: light
aspectRatio: 16/9
canvasWidth: 1100
duration: 20min
lineNumbers: true
drawings:
  persist: false
themeConfig:
  paginationX: false
  paginationY: false
exportFilename: astro-slide
---

# What is Astro?

A web framework for content-driven websites

**Docs** → **Product page** → **Shared document editor** (like Google Docs)

<Footnotes>
  <Footnote><a href="https://docs.astro.build/en/concepts/why-astro/">Why Astro?</a> · <a href="https://astro.build/">Astro features</a></Footnote>
</Footnotes>

<!--
- **What Astro does:** Builds sites from content and reusable components; generates HTML ahead of time by default.
- **Spectrum of interaction:** Docs are mostly for reading. In a shared document editor, several people type and see each other's changes live. A product page sits between them: everyone reads the same description, but the size selector must respond.
- **Ask:** If only two of ten components need interaction, how much JavaScript should the browser run?
-->

---
layout: table-of-contents
hideInToc: true
---

# Table of contents

<!--
1. Start with HTML and the browser.
2. See how Astro adds islands, typed content, and routes.
3. Choose the tooling, deployment target, and framework.
4. Follow those choices in AstraPress.
5. Return to the appendix for questions after the demo.
-->

---
src: ./pages/01-astro-fundamentals.md
---

---
src: ./pages/02-islands-content-routing.md
---

---
src: ./pages/03-deployment-tooling-comparison.md
---

---
src: ./pages/04-astrapress-demo.md
---

---
src: ./pages/05-qa-and-backup.md
---
