---
name: nextjs-pagespeed
description: Raise a Next.js App Router site on Vercel to a high PageSpeed or Lighthouse score while keeping its design. Use when a PageSpeed, Lighthouse or Core Web Vitals result is low or regressed, or when reviewing a change that adds a dependency, font, image, third-party script, animation or Client Component to a landing route.
---

# Next.js PageSpeed

The work is protecting the **critical path**: everything the browser must download, parse and run before the LCP candidate paints and the page answers input. Every change below either removes something from the critical path or moves it later.

## Workflow

1. **Baseline.** Record the production URL, the profile (mobile or desktop), the score, the lab metrics (LCP, TBT, CLS, FCP, Speed Index) and the failing audits. When PageSpeed shows field data (Chrome UX Report), record its LCP, INP and CLS separately. INP exists only in field data; TBT is its lab proxy. Done when every number is written down with its source, lab or field.
2. **Map the critical path** of that route: the LCP candidate and its request chain, the Server/Client Component boundaries, images, fonts, CSS, third-party scripts, hydration and main-thread work, and every source of layout shift. `next analyze` shows each route's client bundle and the import chain that pulled each module in. Done when each failing audit is tied to a file or a request.
3. **Rank** the causes. Failing field metrics come first: they are real users. For the lab score, follow the Lighthouse weights: TBT 30 %, LCP 25 %, CLS 25 %, FCP 10 %, Speed Index 10 %. Done when the causes form an ordered list, each naming the metric it moves.
4. **Change** the top cause with the smallest edit that removes it, following the patterns below. Done when the diff touches that cause alone, so the retest is attributable to it.
5. **Build and lint** with the project's scripts. Done when both pass.
6. **Deploy** to a URL PageSpeed can reach: production, or a preview without Vercel Deployment Protection (PageSpeed cannot log in). Done when that URL serves the new build.
7. **Retest** that URL with the baseline profile through the PageSpeed Insights API, using the project's PSI script when it has one. Take the median of three runs; a single run is noise. Repeat from step 3 while failing audits remain.

Local Lighthouse is a debugging aid; the score that counts is the PageSpeed run. Local runs paint with the machine's GPU, while PageSpeed's runners can render WebGL and canvas in software, so a GPU-bound animation can score far lower on PageSpeed than locally. For local traces, pass `--chrome-flags=--disable-gpu` to get closer.

## Patterns

**Server first.** Pages render as Server Components. Move only the smallest interactive leaf behind `"use client"`. Disclosure UI uses native `<details>` and `<summary>`; a chart or diagram with no interaction is server-rendered SVG.

**LCP candidate.** The hero headline ships in the initial server HTML, visible on first paint. Its entrance animation starts partially visible (an element at opacity 0 is not painted, so LCP waits for the animation) and runs separately from decorative motion. Everything above the fold loads eagerly.

**Images.** Use `next/image` with accurate `width`, `height` and `sizes`. Give the real LCP image `fetchPriority="high"` or `loading="eager"`; use `preload` (which replaced the deprecated `priority` in Next.js 16) only when one image is the LCP at every viewport. The default `deviceSizes` jump from 1200 to 1920, so a layout around 1300 px wide downloads a 1920 px image; add intermediate sizes. Since Next.js 16, `images.qualities` defaults to `[75]` and every `quality` outside the list is coerced to the closest entry, so declare each quality the site uses.

```ts
images: {
  qualities: [60, 75, 90],
  deviceSizes: [640, 750, 828, 960, 1080, 1200, 1280, 1440, 1600, 1920, 2048, 3840],
}
```

High quality for full-width photography, low for thumbnails, SVG for icons, logos and diagrams. Resize source files to their largest rendered size.

**Fonts.** `next/font` with local WOFF2, preloading only the weights above the fold, with the metric-adjusted fallback kept so swapping causes no layout shift.

**CSS.** `experimental.inlineCss: true` in `next.config.ts` removes the render-blocking stylesheet. It pays off when the CSS is small (Tailwind or other atomic CSS) and most visitors are new; keep the external stylesheet when the CSS is large or most visitors return, because inlined CSS ships in every HTML response and is duplicated in the RSC payload. It is experimental: re-verify the build and the visual rendering after every Next.js upgrade. Textures (grain, grids) are CSS or inline SVG data URLs, not extra requests.

**Third-party scripts.** Load them with `next/script` in the page or layout that needs them. Chat and social widgets use `strategy="lazyOnload"`; scripts that must run soon after hydration use `afterInteractive`. The `worker` strategy works only in the Pages Router.

**Bundles.** Packages with hundreds of exports (icon and utility libraries) go in `experimental.optimizePackageImports`, so only the modules imported ship; Next.js already handles some popular ones. 3D, charts, editors, maps and video players load with `next/dynamic` on the route or interaction that needs them, keeping shared layouts light.

**Main thread.** Scroll listeners are `passive`. Layout reads come before writes, batched in `requestAnimationFrame`, and the first geometry measurement runs after the initial paint. `will-change` goes on an element only while it animates.

**Browser target.** Align `browserslist` with the product's real support policy and drop polyfills only for APIs every supported browser ships.

**Caching.** Shared marketing HTML uses ISR (`export const revalidate`) when its freshness allows. Vercel already serves `/_next/static` as immutable; long-lived `Cache-Control` belongs on files in `public/` that get a new filename whenever they change.

**Accessibility.** Semantic landmarks, labels on visualizations, sufficient contrast and `prefers-reduced-motion` in both CSS and JavaScript. The score serves real users; accessibility, SEO and visual fidelity hold steady through every change.

## Report

1. Baseline: URL, profile, lab and field metrics, failing audits.
2. Root causes, each backed by code or runtime evidence.
3. Changes in order of impact, with files touched and trade-offs.
4. Build and lint results.
5. Before and after medians for the same URL and profile, with measured numbers separate from estimates. A score is claimed only from a PageSpeed run on that exact URL and profile.
