<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/ai-skill-dark.png">
  <img alt="ai-skill" src=".github/ai-skill-light.png" width="100%">
</picture>

# Skills for the work agents get almost right

[![skills.sh](https://skills.sh/b/abr4xas/skills)](https://skills.sh/abr4xas/skills)

The obvious part was never the slow part. The slow part is everything at the edges: the twelve comments a review bot left on your PR, the stack of four branches that won't merge, the Alpine component that reads right and does nothing, the interface where every value is defensible and the whole looks unfinished, the content brief quoting search volumes from nowhere.

Agents handle the obvious part well and stumble at the edges, because the edges aren't one skill. They're a pile of small procedures with sharp corners. Which `--ours` means what. Which ID the resolve endpoint actually wants. Which number in a brief has a source. Each one is learnable in an afternoon and forgettable by Friday.

These skills write those procedures down once, edges included, so you stop re-explaining them every session. They're small, they compose, and they work with any agent. Fork them and make them yours.

## Install (30-second setup)

Grab everything:

```bash
npx skills@latest add abr4xas/skills
```

Or just the one you want:

```bash
npx skills@latest add abr4xas/skills --skill alpinejs
npx skills@latest add abr4xas/skills --skill answer-reviewers
npx skills@latest add abr4xas/skills --skill capture-search-demand
npx skills@latest add abr4xas/skills --skill content-brief
npx skills@latest add abr4xas/skills --skill decision-recap
npx skills@latest add abr4xas/skills --skill fact-check
npx skills@latest add abr4xas/skills --skill fix-context-drift
npx skills@latest add abr4xas/skills --skill nextjs-pagespeed
npx skills@latest add abr4xas/skills --skill pdf-to-markdown
npx skills@latest add abr4xas/skills --skill promote-project-memories
npx skills@latest add abr4xas/skills --skill refactoring-ui
npx skills@latest add abr4xas/skills --skill resolve-stacked-conflicts
```

The installer writes them into your repo as ordinary files you own and can edit. Nothing updates behind your back; pull the latest with `npx skills update` when you want it.

| Skill | What it does | Needs |
|---|---|---|
| [**`alpinejs`**](./alpinejs/) | Catch the Alpine.js code that looks right and silently does nothing | Nothing |
| [**`answer-reviewers`**](./answer-reviewers/) | Answer PR reviewers and resolve threads from the terminal | [`gh`](https://cli.github.com/) + `jq` |
| [**`capture-search-demand`**](./capture-search-demand/) | Plan the search pages that catch demand people already have for your business | Nothing |
| [**`content-brief`**](./content-brief/) | Turn one topic into a brief where every keyword and number names its source | Nothing |
| [**`decision-recap`**](./decision-recap/) | Recap the decisions behind shipped work as a visual HTML page | `git` (+ [`gh`](https://cli.github.com/) for PRs) |
| [**`fact-check`**](./fact-check/) | Check every figure, version and quote in a page against its primary source, and fix what aged | `curl` |
| [**`fix-context-drift`**](./fix-context-drift/) | Find the claims in `AGENTS.md`, `CLAUDE.md` and skills that stopped being true | Node 24+ · `git` |
| [**`nextjs-pagespeed`**](./nextjs-pagespeed/) | Raise a Next.js site's PageSpeed score one measured cause at a time, design intact | Nothing |
| [**`pdf-to-markdown`**](./pdf-to-markdown/) | Debug a bad PDF conversion, then split it into chapters | Docker |
| [**`promote-project-memories`**](./promote-project-memories/) | Turn what your agent remembers about a project into rules in the instruction file every agent reads | Nothing |
| [**`refactoring-ui`**](./refactoring-ui/) | Rank every element and pick every value from a named set, in Tailwind v4 | Nothing |
| [**`resolve-stacked-conflicts`**](./resolve-stacked-conflicts/) | Get a stacked-PR chain mergeable again, edge by edge, in order | `git` (+ [`gh`](https://cli.github.com/) to derive the chain) |

## Why these exist

One story per skill: the problem it solves and how to run it. Open the ones you care about.

<details>
<summary><strong>#1: The review came back with twelve comments</strong> · <code>answer-reviewers</code></summary>

**The problem.** `coderabbitai` left a dozen notes on your PR. Answering them means a browser tab, twelve text boxes, and a lot of scrolling — and the agent that wrote the code, the one that actually knows whether comment #7 is right, isn't in that browser tab with you.

Handing it to the agent instead runs into GitHub's own seams. Replies and resolutions live in two different APIs that disagree about almost everything: the ID shape, the pagination, even the reviewer's own name. On a real PR, REST reported `user: "Copilot"` for the exact comment GraphQL reported as `author: "copilot-pull-request-reviewer"` — so the filter that worked a second ago silently matches nothing.

**The fix** is [**`answer-reviewers`**](./answer-reviewers/): reply, comment, resolve, all from the terminal.

```bash
bash $DRIVER list-review 5663
bash $DRIVER reply-review 5663 3482904436 "Fixed. Removed duplicate keys."
bash $DRIVER resolve PRRT_kwDO...
```

It joins the two views on the one field they agree about, and treats the comment list as a denominator: every comment ends up answered, or named as deliberately skipped. Twelve comments and four replies reads exactly like twelve comments and twelve replies, unless something is counting.

Anything that posts stops first and prints the exact body it is about to send. At a terminal it asks; driven by an agent it exits without sending and returns a `--confirm` token that matches only that text. Reading never asks. One extra step per reply, for the moment worth watching: this is where an agent that reads your repo meets a comment box the whole internet can see.

> **Tip.** Two rules keep the replies honest: claim a fix only once it's committed, and name the commit (`Fixed in a9d76ce.`) so the reviewer can check. Resolve a thread only when its fix actually landed — an unresolved thread is recoverable, a resolved one buries the comment.

**Setup.** [`gh`](https://cli.github.com/) signed in and `jq` on your `PATH`. Run it from inside the repo you're commenting on, or point it elsewhere with `GITHUB_REPO=owner/repo`.

</details>

<details>
<summary><strong>#2: The stack has conflicts and every branch is red</strong> · <code>resolve-stacked-conflicts</code></summary>

**The problem.** Four branches chained one into the next, and GitHub says the stack has conflicts that must be resolved. It looks like four problems. It's one: only the first dirty edge is real, and resolving it changes every downstream result. Start at the wrong edge and you do the work twice.

Then there's the quieter blocker — a branch that's merely *out of date*, sitting off the top of its parent. Nothing conflicts. Nothing is highlighted. The merge just won't go.

**The fix** is [**`resolve-stacked-conflicts`**](./resolve-stacked-conflicts/). The whole interface is a PR number — any PR in the stack, top, middle or bottom:

```
/resolve-stacked-conflicts 5827
```

It rebuilds the chain from each PR's base branch, finds the first edge that's actually behind or conflicted, resolves it, checks the result, and moves to the next. The chain is derived fresh every run, so a stack that changed since last time just works.

> **Warning.** It handles both ways a stack cascades: merging the parent down, and rebasing (`gh stack rebase`, GitHub's native stacks). That distinction matters more than it looks — in a rebase, `--ours` means the opposite of what it means in a merge, and taking the wrong one drops your work with nothing to point at afterwards.

It comes back to you for the two calls that are genuinely yours: which child to follow when the stack forks, and any conflict that's really a product decision.

> **Tip.** GitHub ships its own agent skill for native stacks (`gh skill install github/gh-stack`). Install both: GitHub's drives the `gh stack` commands, and when a rebase stops on a conflict it says to resolve the files and continue. This one is how to resolve them without losing either side.

**Setup.** `git` and `bash`; rebuilding the chain uses [`gh`](https://cli.github.com/). GitHub's native stacks also need the [`gh stack`](https://github.com/github/gh-stack) extension (`gh extension install github/gh-stack`). Everything else is plain git, so it works in any language — the syntax check and formatter are read off your repo, not guessed by the skill.

</details>

<details>
<summary><strong>#3: Nobody remembers why</strong> · <code>decision-recap</code></summary>

**The problem.** The code says *what* you built. It never says what else was on the table, or why that other thing lost. Six months on, the schema looks arbitrary and the retry logic looks paranoid, and nobody remembers both were forced by a constraint that has since gone away.

That knowledge existed. It's in a session transcript nobody will reread and a PR thread nobody will scroll back to.

**The fix** is [**`decision-recap`**](./decision-recap/), run once the work is done:

```
/decision-recap 5827
```

It reads the session, the diff, and the PR thread — each holds something the other two can't — and renders every **fork** in the road as one self-contained HTML page: the road taken solid, the roads left behind dashed and labelled with the reason each one lost.

What comes out:

- **A timeline** of the forks in the order they actually happened — which is where you see that decision 3 quietly undid decision 1. The diff can never show you that.
- **A card per fork**, each with a diagram, the constraint that forced the choice, the evidence (`file:line`, a commit, a quoted review comment), and the consequence you now inherit.
- **A diff map** — every changed file grouped under the fork that explains it, mechanical ones collapsed into a single grey line. This is the part that proves the recap covered the whole change, not just the interesting bits.
- **A consequences table** — what's now true, which fork made it true, and what would trigger revisiting it.

Then it offers to persist the parts with a future — the fork that's going to get re-litigated, a term it had to invent, an issue for a consequence with a deadline — written wherever your project already keeps that kind of thing.

Two rules keep it trustworthy. A decision reconstructed by inference is badged `inferred` rather than dressed as recorded fact, and a fork where nothing was actually weighed says `no alternative considered` instead of inventing a plausible loser. A recap that only records good decisions is one nobody trusts twice.

> **Tip.** It works in a repo that documents nothing, and gets sharper in one that does: before writing, it goes looking for whatever prior art you keep — a `docs/` tree, a `CONTRIBUTING`, a stray README next to the module you touched — and borrows its vocabulary, so the recap calls things what your team calls them. The page comes out in the language you're working in, with code, paths and quoted review comments left untranslated.

**Setup.** `git`; reading a PR or issue uses [`gh`](https://cli.github.com/). The page pulls Tailwind and Mermaid from CDNs and lands in your temp dir, never in the repo.

</details>

<details>
<summary><strong>#4: The PDF conversion came out wrong</strong> · <code>pdf-to-markdown</code></summary>

**The problem.** You converted a PDF and the output is garbage — but *which* garbage? Interleaved columns, missing headings, collapsed tables, running headers landing mid-paragraph, a scanned book producing an empty file. Every one of those looks like "the tool is bad" and every one has a different cause.

**The fix** is [**`pdf-to-markdown`**](./pdf-to-markdown/): 15 recipes, each starting from what the broken output actually looks like rather than from what the PDF is. Then it splits the result into a browsable per-chapter tree and checks the links still work.

```bash
python3 $D doctor                # is Docker ready?
python3 $D info book.pdf         # what kind of PDF is this?
python3 $D md book.pdf -o baseline.md
```

**Setup.** Everything runs inside Docker, so nothing lands on your machine — no virtualenv, no pip. You need the daemon running and the image already local (`docker pull adeuxy/markitdown:latest`); `doctor` tells you where you stand.

</details>

<details>
<summary><strong>#5: The context file quietly stopped being true</strong> · <code>fix-context-drift</code></summary>

<!-- driftwatch-ignore-next-line path/missing -->
**The problem.** Your `AGENTS.md` says the entry point is `src/cli.ts`. Six months ago it was. Nothing failed, because nothing reads that file except the agent — and the agent doesn't notice either. It reads the claim, believes it, looks for a file that isn't there, and guesses. A stale context file doesn't break loudly like a test; it degrades every session quietly, and the better your instructions were, the more confidently they're wrong.

**The fix** is [**`fix-context-drift`**](./fix-context-drift/), which runs [`driftwatch`](https://github.com/abr4xas/driftwatch) over every context document in the repo and then does the part a linter can't — decides what each stale claim means:

```
/fix-context-drift
/fix-context-drift put it in CI
```

Four verdicts, and the first two look identical in the output. **Stale**: the document fell behind, correct it. **Repo regressed**: the document was *right* and the repo lost something, so fixing the prose would write the regression down as fact — it names the deleting commit and hands the call back to you. **Deliberate**: the path is a plan or a placeholder, ignored with the reason written beside it. **False positive**: driftwatch is wrong, worth reporting upstream.

Then it reads the sentence rather than the fragment. Rewriting `src/util/date.ts → src/helpers/date.ts` is correct and still leaves "the date helpers live next to the CLI entry point" standing as a lie — and that paragraph is what the next agent reads.

**Setup.** Node 24 or newer and a git working tree. `driftwatch` runs through `npx`, so there's nothing to install; no config, no API key, no network.

</details>

<details>
<summary><strong>#6: The Alpine component looks right and does nothing</strong> · <code>alpinejs</code></summary>

**The problem.** An agent writes Alpine fluently, and that is the trouble: the code it produces reads as correct, and Alpine fails without a word. A second root element inside `<template x-for>` is dropped, no error. `x-transition` on an `x-if` does nothing. `x-init="init()"` runs `init()` twice. A plugin script placed after core leaves `x-collapse` as a dead attribute, and the console stays quiet. `x-model` on a number input hands back a string, so `total + qty` concatenates. Every one of these passes a read-through and ships.

**The fix** is [**`alpinejs`**](./alpinejs/). It fires by itself whenever the agent touches Alpine, and holds the **traps**: the places where valid-looking Alpine does less than it says. Everything the agent writes or reviews gets checked against every trap, and a component is done when none of them applies.

Behind the traps sits the full reference, loaded only when a task reaches it: every core directive with every modifier, the magics, the `Alpine.*` globals, all nine official plugins, extending Alpine, and the CSP build.

> **Note.** Some of what matters is in no documentation: the order directives run in on one element, the key `$persist` actually writes to, the `x-model` modifiers the parser accepts but the docs never list. Where the skill leans on behaviour like that, it says so in a **Note from source code** callout naming the file it was read from, at a pinned Alpine release. When Alpine moves on, you know exactly what to re-read.

**Setup.** None. It is plain Markdown.

</details>

<details>
<summary><strong>#7: The searches land on a competitor</strong> · <code>capture-search-demand</code></summary>

**The problem.** People search for what a business offers one named thing at a time: "boiler repair in Leeds", "nike pegasus 41 price", "who repairs boilers near me". When the business has no page for a search, that ready-to-buy visitor lands on a competitor. Writing those pages by hand never catches up with a catalog of hundreds of products, services or locations.

**The fix** is [**`capture-search-demand`**](./capture-search-demand/), which only runs when you call it:

```
/capture-search-demand plan pages for our services across the towns we cover
```

It plans the pages from the business's own catalog: one page per entity and buying search, a hub of guides linked both ways with those pages, and one positioning line repeated everywhere, so search engines and AI assistants make the same association. What comes out is a plan for you to approve, not published pages.

> **Warning.** An entity without **proof** (photos of a real job in that area, a case study for that industry) gets no page. It goes in the plan as blocked, with the asset it needs. Thousands of pages that differ only in the name are what search engines ignore.

**Setup.** None. It is plain Markdown. It reads the catalog from wherever your project keeps it, and uses Search Console queries if you give it them.

</details>

<details>
<summary><strong>#8: Every value is defensible and the UI looks unfinished</strong> · <code>refactoring-ui</code></summary>

**The problem.** Ask an agent to make an interface look better and you get taste in the moment: a `p-7` here, a `text-[15px]` there, a grey that is almost the grey next to it, a shadow picked by trying four. Each value is defensible and together they look unfinished, because nothing ranks the elements and nothing ties the values to each other.

**The fix** is [**`refactoring-ui`**](./refactoring-ui/). It fires by itself when the agent builds or restyles an interface, or you can name it:

```
/refactoring-ui the settings page feels cluttered, fix the hierarchy
```

It holds the rules from *Refactoring UI* by Adam Wathan and Steve Schoger as decisions an engineer can make without a designer: rank every element primary, secondary or tertiary, then choose every value from a small named set, in Tailwind v4 syntax. A design is done when every element you styled has a rank you can name and every value came from the system.

> **Tip.** Before it proposes a scale, it reads the one the project already has: the `@theme` block, or the values neighbouring components use. The skill only fills the gaps.

**Setup.** None. It is plain Markdown. It targets Tailwind v4; without Tailwind the rules still hold and the values are plain CSS.

</details>

<details>
<summary><strong>#9: The brief quotes numbers from nowhere</strong> · <code>content-brief</code></summary>

**The problem.** Ask an agent for a content brief and it fills the gaps with search volumes that look exact and come from nowhere. The writer cannot tell the sourced numbers from the invented ones, so none of them can be trusted.

**The fix** is [**`content-brief`**](./content-brief/), which only runs when you call it, for one topic you already picked:

```
/content-brief how to choose a boiler, context in business-context.md, queries in gsc-queries.csv
```

It maps the search (primary and secondary keywords, intent), reads the top five ranking pages, names the angle your business can add that they lack, and writes a Markdown brief: outline, questions to answer, internal links, call to action and notes for the writer.

> **Tip.** Every keyword, number and claim about a competing page names its source. What it cannot source is marked `MISSING`, with the data that would fill it, and collected in one list at the end. When your site already has a page earning impressions for that keyword, it stops and asks before briefing a second one.

**Setup.** None. It is plain Markdown. A Search Console export makes the brief sharper; reading competing pages needs an agent with web access.

</details>

<details>
<summary><strong>#10: The article reads right, and the price is wrong</strong> · <code>fact-check</code></summary>

**The problem.** Ask an agent to check the facts in a page and it reads it, finds the argument sound, and confirms the numbers. The argument was never the risk. The receipts are: a figure with decimals, an entry fee, a dose, the year a law changed, a version number. Those are what the reader copies or acts on without checking, and they are exactly what the agent confirmed without opening a source.

**The fix** is [**`fact-check`**](./fact-check/), run on a finished draft or on a published page, technical or not:

```
/fact-check content/posts/visiting-the-museum.md
```

It lists every receipt, metadata and code blocks included, and finds each one on the source ladder, as close to the record as it can: the record itself (the code, the study, the law, the venue's own page), then the official reference, then the announcement, with press only as named context. When two rungs disagree, the one closer to the record wins and the page says so. Receipts that hurt the reader when wrong (a dose, a tax rate, a deadline, a price) go first and need the record or the official reference to hold. Each receipt ends as holds, error, aged or unverifiable; errors are corrected and aged facts updated in place, each with a link to the page where the fact is read.

> **Tip.** The published text carries only positive provenance ("according to the label"). What could not be settled goes to the report as a question for you, never into the page as "I couldn't verify this".

**Setup.** None. It is plain Markdown and uses `curl`. Reading sources needs an agent with web access; long X posts are read through the FxTwitter API when X's oEmbed cuts them.

</details>

<details>
<summary><strong>#11: The agent remembers, and nobody else does</strong> · <code>promote-project-memories</code></summary>

**The problem.** You told your agent "use pnpm here" three weeks ago, and it remembered. That memory is private to the agent that saved it. Switch to another agent, hand the repo to a teammate, or start on a new machine, and every rule you taught it is gone, so you explain it all again. The memories also pile up: one-off tasks, things already fixed, rules the code has since contradicted, the odd token pasted into a chat.

**The fix** is [**`promote-project-memories`**](./promote-project-memories/), which works with any agent that can read its own memory:

```
/promote-project-memories
/promote-project-memories get this repo ready for Codex
```

It finds where your harness keeps its memory and its global instructions file (`~/.claude/projects/<project>/memory/` and `~/.claude/CLAUDE.md` in Claude Code), reads what it remembers about the current project, checks it against the code and your existing instruction files, and gives every memory one verdict. **Promote**: a convention of the project, rewritten as an instruction in the project's instruction file. **Local**: your own preference for this project, left in memory, which is already private to you. **Personal**: a preference for every project, moved to the harness's global file. **Stale**: obsolete or contradicted by the code, suggested for deletion. **Already covered**: an instruction file already says it. **Sensitive**: secrets or personal data, never written anywhere.

Rules go into the files the project already has: the instruction file you use (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, ...), or the one the others import. It creates `AGENTS.md` only when there is none. A rule only one agent can follow stays out of the shared file, and blocks generated by a tool are left alone.

> **Tip.** Nothing is written until you have seen the verdict table and the diff of every file. In a team, when one of your memories contradicts a rule someone else wrote, it writes nothing: it shows both texts, names who wrote the line, and leaves the call to you and them. It never deletes memories or commits; it lists the ones you can delete now that their rules are written down.

**Setup.** None. It is plain Markdown. If the agent doesn't know where its memories or its global file live, it asks you for the path.

</details>

<details>
<summary><strong>#12: It scores 95 on your laptop and 60 on PageSpeed</strong> · <code>nextjs-pagespeed</code></summary>

**The problem.** Ask an agent to fix a low PageSpeed score and it changes six things at once: a smaller image, a deferred script, a different font, a lighter hero. The score moves and nobody knows which change moved it. It checks the result with local Lighthouse, which paints on your GPU and rarely agrees with PageSpeed, and reports a number from a single run, which is noise. Next.js adds its own traps: a `quality` missing from `images.qualities` is quietly served at the closest allowed value, and the default image sizes jump from 1200 to 1920 px.

**The fix** is [**`nextjs-pagespeed`**](./nextjs-pagespeed/). It fires by itself when a PageSpeed, Lighthouse or Core Web Vitals result is low, or when a change adds weight to a landing route, or you can name it:

```
/nextjs-pagespeed the home page scores 58 on mobile, get it above 90
```

It records a baseline, ties every failing audit to a file or a request, and ranks the causes by what weighs most: field metrics first, then the Lighthouse weights. Then it fixes one cause per change, builds, deploys, and measures again with the median of three PageSpeed runs. The fixes move work off the critical path (Server Components, the LCP element, image sizes, fonts, CSS, third-party scripts, bundles) instead of removing what the page shows.

> **Tip.** A score is claimed only from a PageSpeed run on the exact URL and profile of the baseline, and the report keeps measured numbers apart from estimates.

**Setup.** None. It is plain Markdown. It measures through the PageSpeed Insights API, so the page must be public: production, or a Vercel preview without Deployment Protection.

</details>

<details>
<summary><strong>The shape of a good skill</strong></summary>

If you're writing your own, the skills here follow the same rules, and they're worth stealing:

- **One number for an interface.** `/resolve-stacked-conflicts 5827`. Everything else is derived fresh at runtime, so it can't go stale between runs.
- **Write down the edges, not the happy path.** The happy path is what the agent already guesses. The gotchas — the two logins, the inverted `--ours`, the 100-thread cap with no warning — are the whole reason the document exists.
- **Give it a denominator.** "Done" has to be countable against something: every comment answered, every changed file attributed. Otherwise "done" means "bored".
- **Come back for the human calls.** Which child branch to follow, which conflict is really a product decision. Those aren't the agent's to make.

</details>

---

## License

MIT — do what you like. See [LICENSE](./LICENSE).
