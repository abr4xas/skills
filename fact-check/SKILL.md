---
name: fact-check
description: Check every receipt in a written page (figure, price, date, name, quote, rule, claim of cause or effect) against its primary source, then correct, update or report each one. Use when asked to fact-check or verify a page, on a finished draft before it ships, or on a published page whose facts may have aged.
metadata:
  version: "0.1.0"
---

# Fact-check

A **receipt** is a fact the reader copies or acts on without checking: a figure, a price, a date, a name, a count, a dose, a rate, a deadline, opening hours, a version or a command, a quote, a claim of cause or effect ("X lowers Y", "the law requires Z"), a claim about what a product does. The reasoning of a page rarely fails; the receipts do. The ones that sound most plausible come out wrong most often: a figure with decimals, an exact price, a name that is almost right.

This skill checks every receipt in one page that is already written, fixes the text, and reports what it could not settle. Writing or restructuring the page is a separate task: opinions, voice and structure stay as they are.

## Evidence

A receipt's **source** is a page the agent opened in this run, or a file the user gave. Memory, a search result snippet and another agent's summary are leads, not sources: open the page they point to. A receipt with no source is `MISSING`, written with what would settle it:

- `Entry fee: MISSING (the museum's page needs a booking step; a screenshot from the user would settle it)`

## Risk

A **risky** receipt hurts the reader when it is wrong: a dose or a health claim, a tax rate, a legal requirement or deadline, a price someone pays, a safety instruction. Risky receipts are sourced first, hold only on rung 1 or 2 of the source ladder, and lead the report.

## 1. List the receipts

Read the whole page, metadata included (title, description, frontmatter), and code blocks too. Give each receipt a row: where it sits (heading or line), the fact as stated, and whether it is risky.

Done when every sentence and code block has been read and every receipt has a row with its risk marked.

## 2. Find each source

Work through the risky rows first. Go down the **source ladder** and cite the rung closest to the record that holds the fact:

1. **The record**: the thing the fact is about, or the data it was measured from.
2. **The maintainer's reference**: official docs, the regulator's guidance, the manufacturer's manual, the journal's page for a study.
3. **The owner's announcement**: a press release, a launch post, the subject's own social post.
4. **Coverage**: press, reviews, encyclopedias, other blogs. Context only, always named.

When two rungs disagree, the one closer to the record wins, and the page says so.

What the record is depends on what the page is about:

| Page about | The record |
|---|---|
| Software | the repository files (`README.md`, `package.json`, `LICENSE`, the source), the package registry for versions, dates and requirements |
| Health, nutrition | the study and its results, the product label |
| Law, taxes, money | the law in the official gazette, the regulator's rate table |
| Products | the manufacturer's spec sheet, the seller's live product page |
| Travel, local | the venue's or the authority's own page (hours, prices, entry rules) |
| Quotes, history, news | the original document, recording or full interview |
| Statistics, science | the dataset, the statistics office's table, the paper |

How to read a source:

- **Web pages, markdown first.** `curl -sL -H 'Accept: text/markdown' -D - <url>` and read the body when the response's `Content-Type` is `text/markdown`. A server that ignores the header still answers 200 with HTML, so the `Content-Type` decides, not the status. On HTML, an error or an empty body, read the page with the agent's own page-reading tool.
- **Posts on X**: see [references/x-posts.md](references/x-posts.md).
- **Charts.** A figure that only appears inside a chart image cannot be read reliably: it is `MISSING` unless the same number appears as text.

Done when every row names its source URL or file and its rung, or is `MISSING` with what would settle it.

## 3. Give each receipt a state

- **Holds**: the source confirms it as written. A risky receipt holds only on rung 1 or 2.
- **Error**: the source contradicts it.
- **Aged**: it was true when the page was published and is not true today. Rewrite it so it does not expire again. A figure that only grows (followers, downloads, stars) goes rounded: "more than 20,000 stars". A value that changes (a price, opening hours, a rate) links to the page where the current value lives.
- **Unverifiable**: no source exposes it. On a draft, cut the sentence or ask the user, who often has the fact at hand. On a published page, leave the text as it is and report it; a risky one goes at the top of the report with the question of whether to cut it.

Done when every row has a state, and every Error and Aged row has the correct fact with its source.

## 4. Fix the page

Correct every Error and update every Aged receipt in place. A receipt taken from a source carries the link to that source at the same spot, over the words of the fact ("[the fee rose to $35](https://example.com/fees)", "according to [the regulator's guidance](https://example.com/guidance)"), and the link points to the page where the fact is read. When the page ends with a sources list, every link in the body appears there too.

The text carries only positive provenance: "according to the announcement", "the label states", "the translation is mine". The doubt goes to the report, never into the published text.

When the page has a last-modified field, move it only when an Error or Aged fix changed a fact; adding links or sources alone leaves it.

Done when every Error and Aged row is fixed in the text, every added link points at the page holding its fact, and the sources list matches the links in the body.

## 5. Report

Reply with a table of every receipt that did not hold, risky rows first: where it sits, the receipt as it was, its state, the source and its rung (or where you looked), and what you did (corrected, updated, cut, left as is). Then the `MISSING` list, each with what would settle it, as questions for the user.

Done when every row whose state is not Holds appears in the report, with every risky one above the rest.
