# PIS Miami · KPI Planning Maps

Planning and architecture documents for the PIS Miami KPI management system.
**These are specifications, not the production dashboard.**

| File | What it is |
|---|---|
| [`KPI-Architecture-Map.html`](KPI-Architecture-Map.html) | The deep specification. Every department → every KPI → five management views (Status · Trend · People · Drivers · Actions) plus a methodology layer. |
| [`KPI-Sitemap.html`](KPI-Sitemap.html) | The visual explorer. The same content as a clickable site map with drop-down detail per KPI. |

## Principles

- **PIS is the management-intelligence layer, not a monday.com replacement.** monday holds the records; PIS answers how a KPI is performing, whether it is improving, where the result comes from, and what management cannot conclude.
- **No invented data.** Every component is tagged **Ready now** or **Derivable**, verified read-only against the live boards. Anything that could not be filled was either given a documented proxy or removed.
- **Targets are business rules**; source and coverage facts are date-stamped. KPI values are deliberately *not* frozen here — the tool computes them live and re-cuts by the selected timeframe.
- **Evidence safeguards throughout**: no ranking of people, evidence volume shown before any result, and association is never reported as cause.

Open either file directly in a browser — both are self-contained (fonts embedded, no external requests).
