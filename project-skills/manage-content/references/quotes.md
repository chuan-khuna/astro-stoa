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

Set `glossed: true` in frontmatter and write the body as a `<Glossed>` leaf in
**MDX** (`.mdx`, not `.md`). The reader sees a two‑column "leaf": the passage on
the left, marginalia on the right. Tapping a sentence highlights its English and
Thai together and reveals the matching gloss. The `id` on each `<Sentence>` links
it to the `<Marginalia>` with the same `id`.

Three components live in `src/components/quote/`:

| Component       | Purpose                                                                 |
| --------------- | ----------------------------------------------------------------------- |
| `<Glossed>`     | Container. Sentences go in the default slot, marginalia in `slot="margin"`. Optional `passageLabel` / `marginLabel` props. |
| `<Sentence>`    | One tappable line. `id` (required) links to a gloss; English is the slot, Thai is the `th` prop. |
| `<Marginalia>`  | A gloss. `id` (required), `kicker` / `kickerTh` (short labels). English is the default slot, Thai is `slot="th"`. Use `id="overall"` for the note shown when nothing is selected. |

Notes:

- The page masthead (source, excerpt-as-title, author) is rendered from
  frontmatter, so keep `excerpt`/`author`/`source` filled in.
- Wrap emphasis words in `<em>…</em>` — they render in the accent colour.
- Roman numerals on each gloss are assigned automatically by sentence order.

### Glossed example

```mdx
---
author: "Marcus Aurelius"
source: "Meditations · II.4"
tags: [stoicism, time]
excerpt: "Clear away your clouds, while there is still time."
glossed: true
---

import Glossed from "@/components/quote/Glossed.astro";
import Sentence from "@/components/quote/Sentence.astro";
import Marginalia from "@/components/quote/Marginalia.astro";

<Glossed>
  <Sentence id="1" th="จงระลึกว่าเจ้าผัดผ่อน…">Remember how long you've been putting these things off…</Sentence>

  <Fragment slot="margin">
    <Marginalia id="overall" kicker="The whole" kickerTh="ภาพรวม">
      A private jolt Marcus gives himself…
      <Fragment slot="th">การสะกิดตัวเองของ Marcus…</Fragment>
    </Marginalia>
    <Marginalia id="1" kicker="The reproach" kickerTh="การตำหนิตน">
      A self‑reproach for procrastination…
      <Fragment slot="th">การตำหนิตัวเองเรื่องการผัดวันประกันพรุ่ง…</Fragment>
    </Marginalia>
  </Fragment>
</Glossed>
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
