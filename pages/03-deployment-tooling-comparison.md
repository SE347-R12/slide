---
layout: center
class: topic-opening
level: 1
title: Deployment, tooling and comparison
---

<p class="topic-number">03</p>

# Deployment, tooling and comparison

---
layout: two-cols-header
hideInToc: true
---

## Where does Astro code run?

::left::

### Build on Node.js → static host

`GET /rss.xml` → prebuilt feed

**HTML / files → CDN or GitHub Pages**<br>
No server runtime needed

::right::

### Request time → adapter + runtime

SSR endpoints / pages · server islands

`GET /api/me` → JSON for this request

**Adapter** packages the server code for a host.

<Footnotes>
  <Footnote><a href="https://docs.astro.build/en/guides/endpoints/">Endpoints</a> · <a href="https://docs.astro.build/en/guides/on-demand-rendering/">On-demand rendering</a> · <a href="https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/src/pages/rss.xml.ts">AstraPress RSS</a></Footnote>
</Footnotes>

<!--
- An endpoint can return a Response. AstraPress prerenders its RSS feed at build time; static hosting alone cannot execute request-time code.
- An adapter is an integration that packages on-demand code for a target.
- Use the next example to distinguish an authenticated endpoint from a prebuilt file.
-->

---
hideInToc: true
layout: two-cols-header
---

## Backend: endpoints, middleware and auth

::left::

```ts
// src/pages/api/me.ts
import type { APIRoute } from 'astro';

export const prerender = false;

export const GET: APIRoute = async ({ session }) => {
  const user = await session?.get('user');
  if (!user) {
    return new Response(null, { status: 401 });
  }

  return Response.json({ id: user.id });
};
```

::right::

- **Endpoints** → HTTP handlers, JSON and webhooks
- **Middleware** → shared request checks and `locals`
- **Auth** → provider or library + server sessions
- **Actions** → typed server calls with input validation

<Footnotes>
  <Footnote><a href="https://docs.astro.build/en/guides/endpoints/">Endpoints</a> · <a href="https://docs.astro.build/en/guides/middleware/">Middleware</a> · <a href="https://docs.astro.build/en/guides/authentication/">Authentication</a> · <a href="https://docs.astro.build/en/guides/sessions/">Sessions</a> · <a href="https://docs.astro.build/en/guides/actions/">Actions</a></Footnote>
</Footnotes>

<!--
- An authentication flow verifies the user and writes a user record with an `id` into a configured session. This endpoint assumes that setup and returns only the ID or a 401.
- Middleware can share request checks or set `locals`. Check authorization for the specific action or record too. Astro supplies server primitives; an auth library or identity provider supplies sign-in.
- Astro can handle application backends, including database access and webhooks. Services that need a different lifecycle or runtime can run separately.
-->

---
hideInToc: true
layout: two-cols-header
---

## Environment: validate configuration

::left::

```ts
// astro.config.mjs
import { defineConfig, envField } from 'astro/config';

export default defineConfig({
  env: {
    schema: {
      PUBLIC_API_URL: envField.string({
        context: 'client', access: 'public', url: true,
      }),
      REPORT_LIMIT: envField.number({
        context: 'server', access: 'public', default: 20,
      }),
      REPORT_TOKEN: envField.string({
        context: 'server', access: 'secret', min: 1,
      }),
    },
  },
});
```

::right::

| Field | Where the value goes |
|---|---|
| Client / public | Client and server bundles |
| Server / public | Server bundle |
| Server / secret | Server runtime only, outside bundles |

Missing or invalid required values fail validation.

<Footnotes>
  <Footnote><a href="https://docs.astro.build/en/guides/environment-variables/#type-safe-environment-variables">Type-safe environment variables</a> · <a href="https://docs.astro.build/en/reference/modules/astro-config/#envfield">envField reference</a></Footnote>
</Footnotes>

<!--
- A typed schema defines which variables exist, how they are validated, and where they are available. `REPORT_LIMIT` falls back to 20; the URL must be valid and the token nonempty.
- Use `.env` locally and the host's secret settings in production. `astro sync` can generate types separately from a build; `astro dev` and `astro build` also generate them.
- Client/secret is rejected. Public server values are limited to the server bundle but should not be treated as secrets.
-->

---
hideInToc: true
layout: two-cols-header
---

## Environment: import by boundary

::left::

### Browser script

```astro
<!-- src/pages/status.astro -->
<script>
  import { PUBLIC_API_URL } from 'astro:env/client';

  fetch(`${PUBLIC_API_URL}/status`);
</script>
```

::right::

### Server-only module

```ts
// src/lib/reports.ts
import { PUBLIC_API_URL } from 'astro:env/client';
import { REPORT_LIMIT, REPORT_TOKEN }
  from 'astro:env/server';

export function getReports() {
  const url = new URL('/reports', PUBLIC_API_URL);
  url.searchParams.set('limit', String(REPORT_LIMIT));
  return fetch(url, {
    headers: { Authorization: `Bearer ${REPORT_TOKEN}` },
  });
}
```

<Footnotes>
  <Footnote><a href="https://docs.astro.build/en/guides/environment-variables/">Environment variables</a> · <a href="https://docs.astro.build/en/reference/configuration-reference/#envvalidatesecrets">validateSecrets</a></Footnote>
</Footnotes>

<!--
- Both sides can import `astro:env/client`. Import `astro:env/server` only from server code, for example from an on-demand route that calls `getReports`.
- Importing `astro:env/server` normally validates all declared secrets; `env.validateSecrets: true` opts into validation at startup. Secrets are supplied by the runtime rather than embedded in the output.
- The imports are Astro virtual modules. In `astro.config.mjs` or standalone Node scripts, use the environment access provided by the process instead.
-->

---
hideInToc: true
---

## UI framework integrations

All six in Astro’s official integrations gallery.

<EcosystemGallery category="frameworks" />

**AstraPress:** React in the newsroom · Svelte in the reading toolbar

<Footnotes>
  <Footnote><a href="https://docs.astro.build/en/guides/integrations/">Official integration gallery</a> · <a href="https://docs.astro.build/en/guides/framework-components/">Framework components</a> · <a href="https://docs.astro.build/en/guides/integrations-guide/lit/">Legacy Lit guide</a></Footnote>
</Footnotes>

<!--
- Multiple integrations can coexist in one project. React and Svelte render and hydrate their own islands. Alpine adds its browser runtime for declarative behavior; it is not a JSX or template renderer.
- The lists are for quick reference. Point out React and Svelte aloud, then advance.
-->

---
hideInToc: true
---

## Deployment adapters

All four maintained by Astro and listed in its official gallery.

<EcosystemGallery category="adapters" />

```js
// astro.config.mjs
adapter: process.env.DEPLOY_TARGET === 'node'
  ? node({ mode: 'standalone' }) : netlify(),
```

<Footnotes>
  <Footnote><a href="https://docs.astro.build/en/guides/integrations/">Official integration gallery</a> · <a href="https://docs.astro.build/en/guides/integrations-guide/deno/">Community Deno adapter</a> · <a href="https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/astro.config.mjs#L10-L14">AstraPress adapter config</a></Footnote>
</Footnotes>

<!--
- AstraPress defaults to Netlify; `DEPLOY_TARGET=node` selects the standalone Node server. Its pages can remain static while the deferred server island uses that runtime.
- Cloudflare targets Workers and workerd. Node can run standalone or in middleware mode. Netlify and Vercel supply managed request-time infrastructure.
-->

---
hideInToc: true
---

## Other official integrations

Add a content format, script offloading, or a sitemap.

<EcosystemGallery category="integrations" />

**AstraPress:** MDX for editorial articles · Sitemap for public URLs

<Footnotes>
  <Footnote><a href="https://docs.astro.build/en/guides/integrations/">Official integration gallery</a> · <a href="https://astro.build/integrations/">Community integration directory</a> · <a href="https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/astro.config.mjs#L14">AstraPress integrations</a></Footnote>
</Footnotes>

<!--
- These are the four entries in the official gallery. The docs source also contains separate guides for legacy packages, such as Astro DB, Prefetch and Tailwind 3. The RSS package is a helper, not a gallery integration.
- For new Tailwind projects, use the documented Tailwind 4 Vite plugin.
-->

---
hideInToc: true
---

## Typical deployment hosts

Choose based on whether your routes need request-time code.

<EcosystemGallery category="deployment" />

**Static:** upload or publish `dist/` · **On demand:** use the host’s runtime and adapter

<Footnotes>
  <Footnote><a href="https://docs.astro.build/en/guides/deploy/">All deployment guides</a> · <a href="https://docs.astro.build/en/guides/on-demand-rendering/">On-demand rendering</a></Footnote>
</Footnotes>

<!--
- Every card links to its deployment guide. This is a representative selection; the index includes other managed hosts, static hosts and self-hosting options.
- GitHub Pages can publish a fully static Astro build. AstraPress instead needs a runtime for Tech Wire.
-->

---
hideInToc: true
---

## Backend services

Pair Astro endpoints, middleware and actions with external services.

<EcosystemGallery category="backend" />

<Footnotes>
  <Footnote><a href="https://docs.astro.build/en/guides/backend/">All backend service guides</a> · <a href="https://docs.astro.build/en/guides/authentication/">Authentication providers and libraries</a></Footnote>
</Footnotes>

<!--
- These are the services listed in Astro’s backend guides. They cover databases, authentication and observability. Astro can call a compatible service outside this list too.
-->

---
hideInToc: true
---

## Image and video hosting

External services for storing, transforming and delivering media.

<EcosystemGallery category="media" />

Astro also has built-in **`<Image />`** and **`<Picture />`**.

<Footnotes>
  <Footnote><a href="https://docs.astro.build/en/guides/media/">All image and video hosting guides</a> · <a href="https://docs.astro.build/en/guides/images/">Astro image guide</a></Footnote>
</Footnotes>

<!--
- Astro's image components can optimize local assets; remote image optimization requires an authorized source. External hosts can manage media and deliver transformed assets or video streams independently.
-->

---
hideInToc: true
layout: two-cols-header
---

## How does Astro check the code?

::left::

**AstraPress · CLI check**

```sh
# package.json
astro sync && tsc --noEmit --runExternalCode
```

- **`astro sync`** → generates Astro types
- **`tsc`** → type-checks without emitting files
- **Astro language server** → editor diagnostics, completion and navigation

::right::

**Content mappers** · `.astro` / `.svelte` → TypeScript-readable views

```jsonc {*}{startLine:8}
// tsconfig.json
"contentMappers": [
  {
    "package": "@astrojs/ts-content-mapper",
    "extensions": [".astro"]
  },
  {
    "package": "@sveltejs/ts-content-mapper",
    "include": ["src/**/*"]
  }
]
```

<Footnotes>
  <Footnote><a href="https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/package.json#L6-L12">AstraPress check</a> · <a href="https://github.com/SE347-R12/SE347-R12/blob/8cc20c3/tsconfig.json#L9-L18">Mapper config</a> · <a href="https://github.com/withastro/astro/blob/main/packages/language-tools/ts-content-mapper/README.md">Astro content mapper</a> · <a href="https://docs.astro.build/en/editor-setup/">Editor setup</a></Footnote>
</Footnotes>

<!--
- **CLI:** `astro sync` generates types; `tsc` checks the project using representations supplied by the Astro and Svelte mappers.
  - `--runExternalCode` allows mapper code to execute. Run the check in a trusted checkout.
- **Editor:** The Astro language server provides completion, diagnostics, and navigation independently of `tsc`.
  - This setup may need a separate JavaScript TypeScript SDK for the language server. Check the editor separately from the CLI.
- The Dev Toolbar can inspect islands and flag common issues. Real visitor performance is a separate measurement.
-->

---
hideInToc: true
---

## What counts as fast?

**Mobile origins passing all three Core Web Vitals**

<img class="deck-diagram" src="/diagrams/mobile-vitals.svg" alt="Share of measured mobile origins passing all three Core Web Vitals: Astro 48.0% of 35,500 origins; Next.js 29.3% of 353,426 origins; Nuxt 24.9% of 102,364 origins." />

<Footnotes>
  <Footnote><a href="https://www.pagespeedmatters.com/resources/data-studies/core-web-vitals-next-nuxt-astro">PageSpeed Matters · 15 July 2026</a> · <a href="https://web.dev/articles/vitals">Core Web Vitals</a> · <a href="https://pagespeed.web.dev/">PageSpeed Insights</a></Footnote>
</Footnotes>

<!--
- What does 48% mean? It is the share of measured Astro origins that passed all three Core Web Vitals. They measure when the main content appears, responsiveness to interaction, and layout stability. All three must be good at the 75th percentile.

- The study combines framework detection with Chrome user experience field data. Framework buckets may overlap. A documentation site and a logged-in dashboard do different work, so the comparison cannot isolate the framework's effect.

- For our product page, measure a cold mobile load and the first interaction with the size selector. Build time, Lighthouse scores and real-user experience answer different questions.
-->

---
hideInToc: true
---

## GitHub stars by repository

Snapshot · 31 December 2026

<RepositoryStars />

**Stars measure repository interest.** Usage and hiring require different evidence.

<Footnotes>
  <Footnote><a href="https://docs.github.com/en/graphql/reference/objects#repository">GitHub GraphQL · Repository.stargazerCount</a></Footnote>
</Footnotes>

<!--
- This is the same-day snapshot from the plan, queried the same way for all seven GitHub repositories. Each chart label links to its repository.
- These projects include UI libraries and application frameworks of different ages. Vue uses the current core repository, excluding Vue 2.
- For usage, choose an adoption measure. For hiring, collect job postings by place and period.
-->

---
hideInToc: true
---

## When should you choose Astro?

**Vote:** which would you choose?

1. Standalone documentation
2. `/blog` inside a Next.js product
3. Shared document editor (like Google Docs)

<Footnotes>
  <Footnote><a href="https://docs.astro.build/en/concepts/islands/">Astro islands</a> · <a href="https://docs.astro.build/en/guides/framework-components/">Framework components</a> · <a href="https://nextjs.org/docs/app/getting-started/server-and-client-components">Next.js components</a> · <a href="https://nextjs.org/docs/app/getting-started/layouts-and-pages">Next.js layouts</a></Footnote>
</Footnotes>

<!--
- Return to the spectrum from reading to continuous interaction. Take a quick vote before moving to the comparison slide.
-->

---
hideInToc: true
transition: slide-up
---

## Choose for the page's shared state

| Project | A starting point |
|---|---|
| Standalone docs | **Astro** · content collections and independent controls |
| Blog inside a Next.js product | **Keep Next.js** if it shares navigation, auth and deployment |
| Shared document editor | **A coordinated app tree** for continuous shared editing state |

<Footnotes>
  <Footnote><a href="https://docs.astro.build/en/concepts/islands/">Astro islands</a> · <a href="https://docs.astro.build/en/guides/framework-components/">Framework components</a> · <a href="https://nextjs.org/docs/app/getting-started/server-and-client-components">Next.js components</a> · <a href="https://nextjs.org/docs/app/getting-started/layouts-and-pages">Next.js layouts</a></Footnote>
</Footnotes>

<!--
- Both frameworks can deliver HTML before client JavaScript executes. Astro makes independent interactive islands explicit; Next.js hydrates Client Components in an application tree.

- Astro uses explicit layout components and optional ClientRouter; Next.js offers nested route layouts and integrated React navigation. Watch large props, multiple runtimes and coordination across Astro islands; in Next.js, watch client dependencies, data crossing the boundary and shared application complexity.

- If only two of ten components need browser behavior, Astro can ship the other eight as HTML. The cost still depends on what the islands import and the data they receive.

- Use the handoff buffer for audience responses and switching tabs. If late, take just one vote.

- “Let’s apply those choices to AstraPress, a digital newspaper. Which parts arrive as HTML, which need browser code, and which need a server?”
-->
