# content-brief

A writer handed a topic and nothing else guesses: which search the page answers, what the pages already ranking cover, which numbers to quote. An agent asked for a brief guesses too, and fills the gaps with search volumes that look exact and come from nowhere.

This skill writes a brief for one topic you already picked, and every keyword, number and claim about a competing page in it names where it came from. What it could not source is marked `MISSING`, with the data that would fill it, and collected in one list at the end. You see exactly how much of the brief rests on evidence.

## Install

```bash
npx skills add abr4xas/skills --skill content-brief
```

## Use

It only runs when you call it:

```
/content-brief how to choose a boiler, context in business-context.md, queries in gsc-queries.csv
/content-brief trail vs road running shoes
```

The first time, it asks for the business context (what you sell, to whom, competitors, important pages, the action that makes a visitor a customer, rules) and offers to save it as `business-context.md` for the next brief.

## What comes out

`brief-<keyword>.md`, with:

- The primary keyword, secondary keywords and search intent, each with its source.
- What the five top-ranking pages cover, and the angle your business can add that they lack.
- Format, title, an outline of H2s, and the questions the page has to answer.
- Internal links, the call to action, and notes for the writer.
- The sources used, and the `MISSING` list.

When your site already has a page for that search intent (earning impressions for the keyword, or covering a variant of it), it stops and asks before briefing a second one. It also flags queries that rarely send clicks, and stops when the only angle it finds comes from other people's pages.

## Setup

None. The skill is plain Markdown. A Search Console export and any keyword tool export make the brief sharper; without them, those numbers are `MISSING`. Reading competing pages needs an agent with web access.
