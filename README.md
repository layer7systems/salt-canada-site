# Salt Canada — public website

The public, client-facing site for **Salt Technology Group** — AI cloud, vertical stacks and urban farming — Canadian infrastructure, Canadian jurisdiction.

## What this is

A single self-contained `index.html`. No build step, no dependencies, no framework — open the file and it runs. Everything (CSS, JS, the SVG wordmark and icons, and the full French translation) is inline.

- **Bilingual EN/FR** — toggle in the header. Language preference is stored in `localStorage`, browser locale is auto-detected on first visit.
- **Responsive** — single-column below 900px, collapsing nav below 1120px.
- **Vector brand** — the SALT wordmark and the three pillar icons are inline SVG, sharp at any size.

## Editing

| What | Where in `index.html` |
|---|---|
| English copy | Directly in the markup, on elements carrying `data-i18n="…"` |
| French copy | The `I18N.fr` dictionary in the `<script>` block, keyed by the same `data-i18n` values |
| Colours, type | The `:root` custom properties at the top of the `<style>` block |
| Logo / icons | The `<defs>` block near the top of `<body>` |

Any element with a `data-i18n` key must have a matching entry in `I18N.fr`. Missing keys are reported to the browser console as `[i18n] missing fr keys: […]`, so check the console after adding copy.

## Editorial rules

This is a **public site for prospective clients**, not an investor deck. Do not publish:

- Street addresses, town names, or any detail that pinpoints a specific property. The two projects are **Site 01** and **Site 02**, both located only as "Eastern Townships, Québec".
- Property tenure or financing posture ("owned outright", "debt-free", "site acquired").
- Financials of any kind: project cost, capital raise, revenue, EBITDA, IRR, rate cards, hardware counts, or supplier names.

Figures on the page are design targets, not commitments. Detailed site information is offered to prospective clients under NDA.

## Before launch

- [ ] Point the contact form at a mail handler or CRM — it is front-end only today.
- [ ] Confirm the `@saltcanada.ca` addresses exist.
- [ ] Set the custom domain (add a `CNAME` file and configure DNS).
