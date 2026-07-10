# LEP rebuild plan: Jekyll to Astro on the shared Oranburg platform

Status: planned, not yet started. Tracked in [#15 Build the public LEP site (Astro)](https://github.com/Oranburg/LEP/issues/15) and its linked sub-issues on the LEP Roadmap project.

**Update, 2026-07-10:** the deploy gap described below is now closed as an interim fix, not by this plan. The current Jekyll build is live at `entrepreneurship.oranburg.law/lep` via a dedicated Cloudflare Worker (Static Assets) on a `/lep*` zone route, deployed by `.github/workflows/deploy.yml`. This plan's domain cutover (below) still applies: it would take over the full `entrepreneurship.oranburg.law` domain, retiring both this interim `/lep` route and the standalone `aotv` Pages project.

## Why

A live audit (2026-07-09) found this site is not actually reachable at its intended domain: `oranburg.law`'s DNS is proxied through Cloudflare and currently serves a different property (the `oranburg` Worker, the personal hub site), which has no route for a `/LEP` path or any knowledge of this repo's separate GitHub Pages build. GitHub's own Pages API reports this repo as successfully built and registered at `https://oranburg.law/LEP/`, but that URL 404s in a browser, served by the *other* site's own 404 page. Confirmed via `gh api repos/Oranburg/LEP/pages`, DNS lookups on 1.1.1.1 and 8.8.8.8, and a live browser check.

Separately: every other Oranburg property (K, BA, PTS, DMV, aotv, cjls-scholars, havruta, chumash, njlsa, golem, and the personal hub itself) has already converged onto one shared platform: Astro, multi-page, static-first, MDX content collections, one canonical `og-tokens`/`og-components` package, Cloudflare Workers deploy, React islands only where interactivity genuinely helps. This repo was created 2026-06-20, after that migration was already underway, and was never swept into it. Deploying the current Jekyll build as-is would cement a stack every other property has retired, under a brand-new production domain.

This also lines up with [#18](https://github.com/Oranburg/LEP/issues/18)'s planned repo-private / CUA-handoff goal: a private repo cannot serve public GitHub Pages on a free plan, but Cloudflare Workers Builds can deploy from a private repo without that restriction. Moving to Cloudflare isn't only about stack consistency, it's a prerequisite for the privacy plan already tracked in that issue.

## Target domain

`entrepreneurship.oranburg.law`, matching the established naming convention across every other Oranburg property (descriptive subdomain, not a repo abbreviation: K is `contracts`, BA is `business`, PTS is `trade-secrets`, so LEP is `entrepreneurship`).

That hostname is currently live, serving a different, unrelated repo: `aotv` (Architects of the Void), Seth's standalone law-review essay on "the entrepreneurial lawyer as sub-creator." Since that essay's thesis is one of this program's own five argument pillars, the resolution is to fold the AotV essay into LEP as its flagship entry, then repoint the hostname here. See "AotV fold-in" below.

## Reference survey: what to take from where

No single existing property is the right template alone.

- **`/Users/sco/hub`** (the personal site) is the closest structural match: already a non-chapter, essay/identity Astro+MDX site on this platform. Reuse its `BaseLayout.astro` (no PWA/service worker, no unconditional reading-progress rail, opt-in `scholarly` flag), `Breadcrumb.astro`/`Footer.astro`, its `insights` collection schema (`title, date, tags[], kind, featured, excerpt, image`), its `[...path].astro` essay-render pattern, and its already-generalized `ScholarMeta.astro`/`CiteThis.astro` (per-entry props: `{title, date, path, abstract?}`, directly reusable) plus its inline sidenote-builder script.
- **`/Users/sco/K`** (Contracts) is the mechanical/stack reference: `astro.config.mjs` shape (`mdx()`, `react()`, `sitemap()`, Tailwind Vite plugin), `content.config.ts` pattern (`defineCollection` + `glob` loader + zod schema), `wrangler.jsonc` shape, and specifically its minimal `policies` collection (`{title, order}` schema, index + `[...slug]` routes composing `BaseLayout` + breadcrumb + `<Content/>`, no dedicated layout) as the template for this site's one-off standalone pages.
- **`/Users/sco/dev/aotv`** confirms the underlying mechanism for the scholarly reading apparatus (GFM-footnote-driven sidenotes, progressive enhancement, a print stylesheet that force-displays endnotes), worth reading directly if the sidenote script needs porting rather than reused wholesale from hub.
- **`/Users/sco/design-system/`** (the canonical, not the docs-only copy under `K/design-system/`) holds `og-tokens.css`, `og-components.css`, and `sync-to-repos.py`. A consuming repo never edits its vendored copy; site-local values go in a separate stylesheet layered after. Reusable here: `.og-breadcrumb`, `.og-footer`, `.og-gloss` (a term-of-art hover reveal, a natural fit for this site's legal and theological vocabulary: *societas*, *shutafut*, jurisgenesis), `.og-dropcap`, `.og-card`, `.og-journey-progress` for long essays. Skip `.og-socratic` (teaching-specific) and `.og-audio` (no audio content planned). `.og-godeeper` is a plausible reuse as a digression/counter-argument expander.
- No existing password-gate pattern exists anywhere on the platform. This site's `gated: true` pre-release essays need the current Jekyll SHA-256 gate logic ported fresh.
- Per the platform's architecture doc, multi-page is required (not optional) because per-route access gating depends on it. Add a `visibility` field (`public`/`named`/`purchased`, default `public`) to the content schema even though no collection anywhere has implemented it yet and the purchased tier is explicitly deferred; keep the optionality without building the paywall.

## Content model

- **`essays`** collection (`src/content/essays/*.mdx`): `title, date, author?, tags: string[], kind: "scholarly" | "personal" | "apparatus", excerpt, abstract?, gated: boolean (default false), visibility: "public" | "named" | "purchased" (default "public"), venueNote?, featured?`. Covers the current ~18 Jekyll essays, the six-part Magnifica cluster, and AotV as the new flagship entry. `kind` drives whether the scholarly apparatus (citation metadata, sidenotes) renders.
- **`priorities`** collection (`src/content/priorities/*.mdx`): `title, order`. Covers the priorities pages as a genuinely parallel, ordered set, fixing the audit finding that the current Jekyll versions drift in heading and opening shape.
- **Standalone pages** (`src/pages/*.astro` or `.mdx`, no collection): argument, roadmap, theme, about, methodology, people, collaborators, glossary, lineage, lineage-timeline, societas, partnership-at-shared-risk, readings, working-papers, faq, for-students (+3 sub-pages), events, news, press, partner, support, teach, the program-* pages, traditions-comparison. Each is bespoke enough that a shared schema would be forced.

## Fix while porting, not after

The rebuild is the moment to fix these, not carry them forward. Full detail in [`docs/site-audit-2026-07-09.md`](site-audit-2026-07-09.md).

- The "is not X, it is Y" cadence on `argument.md` and its recurrence across roughly eight essays: rewrite during port, do not copy verbatim.
- `traditions-comparison.md`, orphaned since before this repo's June 20 rewrite, gets a real link somewhere in nav or a related-pages block.
- `_essays/index.md`'s claim that all six Magnifica essays deliver one of the argument's five elements (true for one of six as of the audit): add the missing tie-backs during port, or correct the claim.
- `three-states.md`'s use of bare `---` as a structural divider: convert to real subheadings.
- No hardcoded paths anywhere; use Astro's URL helpers throughout (the old Jekyll site had two hardcoded `/LEP/...` links against 241 that correctly used `relative_url`).
- **The "Law and New Things" symposium is described three incompatible ways** across this site, an iA Writer planning document, and a Drive research document, all dated within days of each other. This is a content decision, not a code fix, it needs a real decision about which description is current before `theme.md` and the symposium essay get final copy in the new site. Tracked separately so it doesn't block the rest of the migration.

## AotV fold-in

Port `/Users/sco/dev/aotv`'s single essay into this site's `essays` collection (`kind: "scholarly"`, full scholarly apparatus on), verbatim content, its existing 74 footnotes as-is. Once this site is live at `entrepreneurship.oranburg.law`, the standalone aotv Cloudflare Pages project loses the custom domain; decide then, not now, whether to leave it live at its `aotv.pages.dev` fallback, redirect it into this site, or retire it.

## Deploy

`wrangler.jsonc` at this repo's root, matching K and hub's shape: `name: "entrepreneurship"`, current `compatibility_date`, `assets.directory: "./dist"`, `not_found_handling: "404-page"`. A Git-connected Cloudflare Workers Build project (a dashboard step), build command `npm run build`. Once live and verified, move the `entrepreneurship.oranburg.law` custom domain from the aotv Pages project to this site's Worker, verify DNS on both 1.1.1.1 and 8.8.8.8, then browser-check that real content renders, a 200 status is not proof of that.

## Phased execution

1. **Scaffold**: new Astro project, `astro.config.mjs` / `package.json` / `wrangler.jsonc` / `content.config.ts`, vendor `og-tokens.css` / `og-components.css` via `sync-to-repos.py` (add this repo to its `MANIFEST`), lay in this site's own world tokens (see [`docs/visual-identity.md`](visual-identity.md)) as a site-local stylesheet layered on top, adapt `BaseLayout` / `Breadcrumb` / `Footer` / `Nav` from hub.
2. **Pilot end-to-end**: one `priorities` entry, the `argument` standalone page, and AotV as the first `essays` entry, verified locally (a real build plus a browser check, not just a curl) before scaling out.
3. **Full content migration**: the remaining priorities, all essays including the Magnifica cluster, all standalone pages, applying the fix-while-porting list above. Build and wire the access gate to whichever essays are still pre-release.
4. **Deploy cutover**: the Workers Build project, verified live, the domain moved off aotv, a full link and asset check across the deployed site.

## Verification

Local `npm run build` clean with no warnings, `npm run check` clean. Browser-check at minimum: home, argument, one priority, one scholarly essay (apparatus renders, citation box works), one gated essay (gate blocks then unlocks), roadmap. After deploy: `dig` the hostname on 1.1.1.1 and 8.8.8.8, curl for a 200, then the same browser pass against the live URL.
