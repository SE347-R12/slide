# Astro

Using slidev

Time duration: 20 minutes (already included demo project in [Astrapress](../SE347-R12/))

## Structure

Keep shared Slidev config and ordered `src:` imports in `slides.md`. Each member owns one file:

1. `pages/01-astro-fundamentals.md`
2. `pages/02-islands-content-routing.md`
3. `pages/03-deployment-tooling-comparison.md`
4. `pages/04-astrapress-demo.md`

## Slidev

- Limit styling custom too much CSS, use at most bare minimum style
- when using two layout, prefer `two-cols-header` for more control
- Prefer custom with theme academic
- Each slide if have reference should use footer in that page

## Rules

- Use **least words**, more source code references, diagrams (mermaid)
  - The transcript or note written as markdown comment at the end of the slide, break line for each paragraph, can be nested markdown style
- Prefer slide having information related to the Astrapress
- Chart (compassion) can use mermaid xyChart (single) or <https://github.com/vega/vega-lite>
  - Prefer installing via mise

## References

### Astrapress

- An interactive digital newspaper synthesizing global reporting across technology, world affairs, science, Vietnam, and culture.
