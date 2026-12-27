# Salt Canada — public website

The public, client-facing site for **Salt Technology Group Ltd.** (Salt Canada) — a Canadian controlled-environment agriculture operator developing year-round indoor farms in rural Québec.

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

This is a **public site** for partners, municipalities, grocers and grant reviewers. Keep the story aligned with Salt Canada's rural controlled-environment agriculture mission:

- Lead with year-round indoor farming and the revitalization of obsolete, long-vacant industrial buildings in small rural Québec towns — not major metropolitan areas.
- Publish locations at town / MRC level only. Site 01 is **Stanstead, Estrie, QC**. Site 02 is the **Rural Estrie Multi-Town Expansion**, led by Compton and covering Coaticook, Scotstown, Weedon, Windsor and Magog across MRC de Memphrémagog, MRC de Coaticook, MRC du Haut-Saint-François and MRC du Val-Saint-François.
- The public roadmap is a 3-wave commercial-lease rollout. Do not describe real-estate purchases or speculation.
- Keep the closed-loop biological symbiosis: gourmet mushrooms respire CO₂ that is filtered (MERV-13 + HEPA H13/H14 + enthalpy recovery) and fed to leafy greens and fruiting crops; spent substrate is valorized locally as organic compost.
- Name the operating company as **Salt Technology Group Ltd.** (Salt Canada), `www.saltcanada.ca`.
- Do not publish street addresses, street numbers, building names, financials, electrical-load figures, or internal project issues.

The contact form opens a prefilled `mailto:hello@saltcanada.ca` message. Site and municipal inquiries can also use `sites@saltcanada.ca`.
