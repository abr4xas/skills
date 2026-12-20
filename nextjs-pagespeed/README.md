# nextjs-pagespeed

A Next.js landing page scores 95 on your laptop and 60 on PageSpeed. The usual reaction is a pile of guesses changed at once: a smaller image, a deferred script, a font swapped, a redesign of the hero. The score moves, nobody knows which change moved it, and the next dependency someone adds undoes half of it.

This skill turns that into a loop. Measure the page as PageSpeed sees it, tie every failing audit to a file or a request, fix the cause that weighs most in the score, deploy, and measure again with the median of three runs. One cause per change, so every number in the report has an explanation.

It works on Next.js App Router sites on Vercel, and keeps the design: the fixes move work off the critical path instead of removing what the page shows.

## Install

```bash
npx skills add abr4xas/skills --skill nextjs-pagespeed
```

## Use

The agent reaches for it on its own when a PageSpeed, Lighthouse or Core Web Vitals result is low, or when a change adds a dependency, font, image, third-party script or Client Component to a landing route. You can also call it:

```
/nextjs-pagespeed the home page scores 58 on mobile, get it above 90
/nextjs-pagespeed review this PR before it ships: it adds a chat widget and a 3D hero
```

## What comes out

1. **Baseline**: URL, profile, lab metrics, field metrics when PageSpeed has them, failing audits.
2. **Root causes**, each tied to code or a request.
3. **Changes** in order of impact, one cause each, with the files touched and the trade-offs.
4. **Build and lint** results.
5. **Before and after** medians for the same URL and profile. A score is only claimed from a PageSpeed run on that exact URL.

The patterns it applies cover Server Components, the LCP element, `next/image` sizing and qualities, fonts, inline CSS, third-party scripts, bundle size, main-thread work, caching and accessibility.

## Setup

None. The skill is plain Markdown. It measures through the PageSpeed Insights API, so the page must be deployed somewhere public: production, or a Vercel preview without Deployment Protection.
