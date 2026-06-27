# Quotes collection reference

**Definition:** `src/collection-definitions/quote.ts`
**Content folder:** `src/content/quotes/`
**Registered in:** `src/content.config.ts`

## Frontmatter schema

All fields are optional.

| Field     | Type       | Description                                                          |
| --------- | ---------- | -------------------------------------------------------------------- |
| `author`  | `string`   | Who said or wrote the quote                                          |
| `source`  | `string`   | Book, speech, interview, etc.                                        |
| `tags`    | `string[]` | Freeform tags for browsing/filtering                                 |
| `excerpt` | `string`   | Short display text for cards; falls back to truncated body if absent |
| `glossed` | `boolean`  | When `true`, render the body as an interactive glossed reading (see below) instead of prose |

## Body

The full quote text in plain Markdown. No wrapper needed.

## Glossed (interactive marginalia) bodies

Set `glossed: true` in frontmatter and write the body as a single `<Glossed>`
component in **MDX** (`.mdx`, not `.md`), fed two data arrays. The reader sees one
manuscript "leaf" split into four zones:

```
┌ The passage · English ┬ Marginalia · en ┐
├ Translation · ไทย      ┼ Marginalia · th ┤
└────────────────────────┴─────────────────┘
```

The passage flows as continuous prose; each sentence is a tappable phrase.
Tapping a phrase highlights its English and Thai together and reveals the
matching gloss (English in the top-right zone, Thai in the bottom-right). The
`id` on each sentence links it to the marginalia entry with the same `id`.

One component lives in `src/components/quote/`:

| Component   | Props                                                                                       |
| ----------- | ------------------------------------------------------------------------------------------- |
| `<Glossed>` | `sentences` and `marginalia` (required arrays). Optional zone labels: `passageLabelEn`, `passageLabelTh`, `marginLabelEn`, `marginLabelTh`. |

**`sentences`** — array of `{ id, en, th }`. `en`/`th` are plain text.

**`marginalia`** — array of `{ id, kicker?, kickerTh?, en, th, footnotes? }`.
`en`/`th` are HTML strings (rendered with `set:html`). Use `id="overall"` for the
note shown when nothing is selected; every other `id` must match a sentence `id`.

**`footnotes`** (optional, per gloss) — array of `{ term, en, th }` shown as a
small "Notes / หมายเหตุ" glossary block beneath the gloss. `term` is the defined
word (shared across both languages); `en`/`th` are the definitions (HTML, may
contain `<em>`). The English definitions render in the EN zone, the Thai in the
TH zone. Good for defining loaded terms — e.g. `cosmos`, `Logos`, `memento mori`.

Notes:

- The page masthead (source, excerpt-as-title, author) is rendered from
  frontmatter, so keep `excerpt`/`author`/`source` filled in.
- Wrap emphasis words in `<em>…</em>` inside the gloss strings — they render in
  the accent colour.
- A sequence number on each gloss is assigned automatically by sentence order
  (`overall` gets none).

### Glossed example

```mdx
---
author: "Marcus Aurelius"
source: "Meditations 2.4"
tags: [stoicism, time]
excerpt: "Clear away your clouds, while there is still time."
glossed: true
---

import Glossed from "@/components/quote/Glossed.astro";

export const sentences = [
  { id: "1", en: `Remember how long you've been putting these things off…`, th: `จงระลึกว่าเจ้าผัดผ่อน…` },
];

export const marginalia = [
  { id: "overall", kicker: "The whole", kickerTh: "ภาพรวม", en: `A private jolt Marcus gives himself…`, th: `การสะกิดตัวเองของ Marcus…` },
  { id: "1", kicker: "The reproach", kickerTh: "การตำหนิตน", en: `A self‑reproach for <em>procrastination</em>…`, th: `การตำหนิตัวเองเรื่องการผัดวันประกันพรุ่ง…` },
  {
    id: "2", kicker: "The cosmos", kickerTh: "จักรวาล",
    en: `<em>Cosmos</em> is not just space but an ordered, living whole…`,
    th: `<em>จักรวาล</em> ไม่ได้หมายถึงแค่อวกาศ แต่คือองค์รวมที่มีระเบียบ…`,
    footnotes: [
      { term: "cosmos", en: `From Greek <em>kosmos</em>, "ordered whole".`, th: `จากภาษากรีก <em>kosmos</em> แปลว่า "องค์รวมที่มีระเบียบ".` },
    ],
  },
];

<Glossed sentences={sentences} marginalia={marginalia} />
```

See `src/content/quotes/marcus-aurelius-clear-your-clouds.mdx` for a full example.

## Example

```md
---
author: "Marcus Aurelius"
source: "Meditations"
tags: [stoicism, resilience]
excerpt: "You have power over your mind, not outside events."
---

You have power over your mind, not outside events.
Realize this, and you will find strength.
```

## File naming

Use `kebab-case` slugs. Convention: `<author-lastname>-<first-few-words>.md`

Example: `marcus-aurelius-power-over-mind.md`
