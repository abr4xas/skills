---
name: content-brief
description: Turn one chosen topic into a Markdown content brief a writer can draft a page from, where every keyword, number and competitor claim names its source or is marked MISSING.
disable-model-invocation: true
metadata:
  version: "0.1.1"
---

# Content brief

A **brief** is the document a writer drafts one page from: who the page is for, which search it answers, what it must cover, and where it links. This skill writes the brief for one topic the user has already chosen. Choosing the topic and writing the page are separate tasks.

Write the brief in the language the page will be published in.

## Evidence

Every keyword, number and claim about another page carries its **source**: a named file the user gave (and the row or column it came from), a URL the agent opened in this run, or the business context. Memory, a search result snippet and another agent's summary are leads, not sources: open the page they point to. A number that only appears inside a chart or a screenshot is unreadable unless the same number appears as text. A value without a source is written `MISSING`, followed by what would fill it:

- `Volume: MISSING (needs a keyword tool export)`
- `Competitor pages: MISSING (no web access; paste the top results to fill)`

An estimate, a typical figure or a remembered number is still `MISSING`. The writer trusts every number in the brief or none of them, so one invented volume costs the whole document.

## 1. Gather the inputs

- **Topic**: required. Ask for it when the user gave none.
- **Business context**: what the business sells, to whom, its main competitors, its important pages (with URLs), its **conversion** (the one action that makes a visitor a customer: a signup, a booking, a purchase, a quote request), and its rules (topics to stay away from, voice, claims it must back up). Read it from the file the user points to or one the project already holds. Ask for the missing fields in a single message. Offer to save the answers as `business-context.md` so the next brief starts from them.
- **Search data**, optional: a Search Console export (queries, and pages when the export has them), and any keyword tool export. Without them, volumes, impressions and positions are `MISSING`.

Done when the topic is set, every business context field is filled or `MISSING`, and each data file is listed with its date range and columns.

## 2. Map the search

- **Primary keyword**: the query the page answers. With Search Console data, the query closest to the topic with the most impressions. Without data, the topic in the words a searcher would type, with its metrics `MISSING`.
- **Secondary keywords**: queries a searcher means the same way, or that a complete answer has to cover. Take them from the data rows containing the topic's terms, each with its metrics and source.
- **Intent**: what the searcher wants to do. *Learn* (how, what, why), *compare* (vs, best, alternatives) or *act* (buy, price, hire, sign up, near me). Decide it from the query wording and, once step 3 has run, from the format of the pages that rank.
- **Existing page**: when the data shows a page of the business already earning impressions for the primary keyword, stop and show it to the user. A second page on the same query competes with the first, so the right move may be updating that page instead. That call is the user's.

Done when the primary keyword, every secondary keyword with its source or `MISSING`, the intent with the evidence that decided it, and the existing-page result are all written down.

## 3. Read the competing pages

With web access, search the primary keyword and read the first five organic results. Results shift with location and language, so record the query, the language and the location used.

Open each page markdown-first when a shell is available: `curl -sL -H 'Accept: text/markdown' -D - <url>` prints the response headers, then the body. Read the body when the final `Content-Type` is `text/markdown`. A server that ignores the header still answers 200 with HTML, so the `Content-Type` decides, never the status code. On HTML, an error, an empty body, or no shell at all, read the page with the agent's own page-reading tool.

For each page note the URL, its format (guide, list, comparison, tool, product or service page) and the subtopics it covers.

Then name the **gap**: what this business can put on the page that none of those pages have, drawn from the business context (its own data, cases, product, prices, location).

Without web access, mark the section `MISSING` and offer the user to paste the result URLs.

Done when each page read has its URL, format and subtopics, and the gap names at least one thing from the business context. A gap that comes up empty is a finding: write it down, since the brief then has no reason to expect this page to outrank the others.

## 4. Write the brief

One Markdown file, `brief-<primary-keyword-slug>.md`, in the directory the user names or the current one. Sections, in order:

1. **Summary**: topic, primary keyword, intent, the conversion.
2. **Reader**: who searches this and what they need the moment they land.
3. **Angle**: the gap, in one sentence.
4. **Format and title**: the format follows what ranks (five lists rank, so a list), with a suggested title and H1.
5. **Outline**: the H2s in order, each with the question it answers and the secondary keywords it covers.
6. **Questions to answer**: from question-shaped queries in the data and from the pages read, each with its source.
7. **Internal links**: from this page to the important pages and the conversion, and the existing pages that should link here. Every URL comes from the business context, the data or the pages read.
8. **Call to action**: worded as the conversion.
9. **Notes for the writer**: the business rules, the claims that need proof, and the proof the writer has to collect (a case, a figure, a photo).
10. **Sources**: every file and URL used.
11. **MISSING**: every `MISSING` item from the body, each with what would fill it.

Done when every section is filled or `MISSING`, every keyword and number traces to an entry in Sources, and the MISSING list matches the `MISSING` marks in the body one for one. Then hand the brief to the user; drafting the page starts after they approve it.
