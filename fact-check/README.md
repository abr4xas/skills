# fact-check

A page wins or loses on its receipts: the figures, prices, dates, names, doses, rates and quotes a reader copies or acts on without checking. The reasoning rarely fails; the data does. An agent asked to "check the facts" reads the page, finds it convincing, and confirms numbers it never opened a source for.

This skill lists every receipt in a page, finds each one as close to the record as it can (the record itself before the official reference, the reference before the announcement, the announcement before the press), and gives each a state: holds, error, aged or unverifiable. The record depends on the page: the code and the package registry for software, the study or the label for health, the law for taxes, the venue's own page for travel. Errors get corrected and aged facts updated, each with a link to the page where the fact is read. What it could not settle goes to a report, never into the published text.

Receipts that hurt the reader when wrong (a dose, a tax rate, a legal deadline, a price, a safety instruction) are checked first, need the record or the official reference to hold, and lead the report.

It works on any kind of page: a technical post, a recipe, a travel guide, a product review, a health or finance article.

## Install

```bash
npx skills add abr4xas/skills --skill fact-check
```

## Use

It fires by itself when you ask an agent to verify or fact-check a page, or you can call it:

```
/fact-check content/posts/visiting-the-museum.md
/fact-check https://example.com/blog/vitamin-d-guide
/fact-check the draft I just wrote, before it ships
```

## What comes out

- The page, corrected in place: every fixed fact carries a link to its source at the same spot.
- A report of every receipt that did not hold: where it sits, its state, the source, and what was done.
- A `MISSING` list of the facts no source exposes, as questions for you.

It pairs with [`content-brief`](../content-brief/): the brief marks what it could not source as `MISSING` before the page is written, and this skill checks the page once it is.

## Setup

None. The skill is plain Markdown and uses `curl`. Reading sources needs an agent with web access. X posts are read through X's oEmbed endpoint, with the FxTwitter API as a fallback for long posts.
