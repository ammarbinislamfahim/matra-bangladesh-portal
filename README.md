# মাত্রা — a redesign of বাংলাদেশ জাতীয় তথ্য বাতায়ন

Submission to the **a2i UI Design Challenge 2026**
(ICT Division, Government of the People's Republic of Bangladesh —
[challenge.gov.bd/challenges/uichallenge](https://challenge.gov.bd/challenges/uichallenge))

Target site, chosen under FAQ #7: **`bangladesh.gov.bd`**, the National Portal.

> **This is a competition entry, not a government website.** The prototype is written as the finished portal would be, including its official banner.

**Live prototype:** https://ammarbinislamfahim.github.io/matra-bangladesh-portal/

| | |
|---|---|
| [Homepage](pages/home.html) | জাতীয় সেবা নিবন্ধন — the National Register of Public Services |
| [Inner page](pages/inner.html) | সম্পূর্ণ নিবন্ধন — the complete register, 274 services |
| [Design system](pages/styleguide.html) | the rules, the type scale, the palette |

![The Matra homepage on a computer and a phone](docs/images/home.webp)

## The direction

The whole interface hangs from horizontal rules, because Bengali letters hang
from the **মাত্রা** rather than standing on a Latin baseline. The rule is not
decoration laid over the layout — it *is* the layout. Four rule weights carry
the entire hierarchy: ঊর্ধ্বরেখা 12px, মাত্রা 4px, and two lighter rules below.

No border radius anywhere. No drop shadows. No stroke icons. The only curves
in the design are the state seal and the disc of the national flag.

The brief asks for card- and tile-based concepts. A tile here is a bounded
rectangle of its own ground, closed on all four sides by a মাত্রা-weight
gutter — a card by being a bounded area, not by floating above the page.

## Accessibility

| | this design | live homepage | live ministries page |
|---|---|---|---|
| axe-core failing nodes | **0** | 48 | 250 |

Every page: one `<h1>`, a `<main>` landmark, a skip link, `lang="bn"`, no tap
target under 44 px, no text under 16 px, no emoji standing in for an icon, and
no horizontal overflow at 390 px.

`prefers-reduced-motion` swaps every moving plate for its still frame.
`@media print` drops the plates and sets the register in 11pt for a citizen
printing a page at a union digital centre.

**Zero JavaScript.** Nothing on these pages needs a script to work.

## Content

Nothing here is lorem ipsum. All 274 services, 24 categories, the ministry
directory and the hotline numbers are scraped from the live portal. Every row
prints the destination host next to the service, and flags any link that
leaves `.gov.bd` or drops HTTPS — a thing the live portal does not do.

## Credits

Moving plates are real CC-licensed footage of Bangladesh, cut and graded —
see [ASSET-CREDITS.md](ASSET-CREDITS.md). The national emblem, flag and
government seal are the official artwork, not redrawings.

## Importing this into Figma

`figma/home.html` and `figma/inner.html` are an **import-ready** copy of the
two pages, for converters like html.to.design or Codia Web2Figma. They are the
real design with three changes a converter needs and a citizen does not:

- the `<video>` plates are removed, and their stills shown — an importer
  cannot rasterise video, so a straight import of the live pages lands three
  empty plates
- the stills point at `*-graded.jpg`, copies with the duotone already burned
  in, because the grade is a live CSS filter that a converter will not compute
- the stills load eagerly — two of the three sit below the fold, and a
  converter that does not scroll would capture them blank

Import these four, not the PDF (its Bengali is embedded as Type 3 glyphs and
would arrive as vector outlines rather than editable text):

| Artboard | URL | Width |
|---|---|---|
| Homepage — Desktop | `figma/home.html` | 1440 |
| Homepage — Mobile | `figma/home.html` | 390 |
| Inner page — Desktop | `figma/inner.html` | 1440 |
| Inner page — Mobile | `figma/inner.html` | 390 |

The script that generated these two pages is not part of this repository.
