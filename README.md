# Astro · SE347

```sh
pnpm install --frozen-lockfile
pnpm dev
```

Open Presenter Mode for the notes and optional 20-minute clock. Slides advance manually. The four numbered presenter sections are in [`pages/`](pages/), followed by the [Q&A appendix](pages/05-qa-and-backup.md). [`PLAN.md`](PLAN.md) holds the rehearsal schedule. Use `pnpm export` for the PDF.

## Diagrams

Slidev displays the SVGs in [`public/diagrams/`](public/diagrams/). The [client-islands schematic](public/diagrams/client-islands.svg) is drawn directly in SVG. The other editable sources are in [`diagrams/`](diagrams/); regenerate them with Mermaid CLI 12.2.0 and Chromium, and Vega-Lite 6.5.0:

```sh
for diagram in diagrams/*.mmd; do
  name="$(basename "$diagram" .mmd)"
  mmdc -i "$diagram" -c diagrams/mermaid.json -b transparent -o "public/diagrams/$name.svg"
done

mise exec npm:vega-lite@6.5.0 -- vl2svg diagrams/mobile-vitals.vl.json > public/diagrams/mobile-vitals.svg
```

Set `PUPPETEER_EXECUTABLE_PATH` if Mermaid CLI needs to use a system Chromium. The deck itself uses the SVGs directly.

## Ecosystem galleries

The [gallery lists](components/ecosystem.ts) follow the [Astro docs snapshot at `4008a078`](https://github.com/withastro/docs/tree/4008a0780295074ec06b7f4fd319100f5a542210). The [brand SVGs](public/ecosystem/) are the corresponding files from the [Astro docs logo library](https://github.com/withastro/docs/tree/4008a0780295074ec06b7f4fd319100f5a542210/public/logos), kept local for PDF export.
