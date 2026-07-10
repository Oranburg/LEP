# Site audit, 2026-07-09

A full read-only audit of this repo: a local Jekyll build test, a link check, an include/asset audit, a voice-rule sweep against the site's own content, and a live production check. Findings below, most consequential first. See [`docs/rebuild-plan.md`](rebuild-plan.md) for how these get addressed (most are moot once the Astro rebuild replaces this Jekyll build; a few are content decisions independent of the tech stack).

## Critical: the site is not live anywhere

See the README's "Current status" section for the full detail. In short: `oranburg.law/LEP/` 404s in production, served by an unrelated site's own 404 page, despite GitHub's Pages API reporting this repo as successfully built and registered at exactly that URL. The domain's actual routing (Cloudflare, currently pointed at the personal hub's Worker) has no knowledge of this repo's separate GitHub Pages build. This is a domain-routing problem upstream of this codebase, not a bug in the Jekyll build itself.

## Build and link integrity

- **Missing `_layouts/essay.html`.** Two essays (`_essays/aleph-bet-of-ai.md`, `_essays/law-and-new-things.md`, the latter being the symposium essay itself) explicitly declare `layout: essay`, but only `default.html`, `page.html`, and `post.html` exist in `_layouts/`. Confirmed via `bundle exec jekyll build --trace`: two explicit "Layout 'essay' requested ... does not exist" warnings. These two pages currently build with zero site chrome, no header, nav, breadcrumb, or footer.
- **`_config.yml` declares two plugins unsupported by GitHub Pages' legacy build** (`jekyll-toc`, `jekyll-tagging`, confirmed against `pages.github.com/versions`). In practice this is inert: neither plugin's output is actually invoked anywhere in the content (`{% toc %}` is never used; `page.tags` usage is confined to two already-orphaned includes), and GitHub's own Pages API reports build status "built," not errored. Dead configuration, not a live-breaking bug, but worth cleaning up.
- Five includes are dead, left over from the 2026-06-20 design-system migration: `breadcrumbs.html` and `footer.html` were superseded by `og-breadcrumb.html` / `og-footer.html` (both correctly wired into `_layouts/default.html`) but never deleted; `page-meta.html`, `related-content.html`, and `reading-time.html` build cleanly and are referenced by nothing.
- Two links are hardcoded to `/LEP/...` instead of the `{{ '...' | relative_url }}` pattern used by the other 241 internal links in the corpus (`_pages/lineage.md`'s figure caption, `_essays/magnifica-babel.md`'s prose). Functionally fine today, will silently break if the baseurl or domain ever changes.
- All 59 distinct `relative_url` link targets across `_pages`, `_essays`, and `index.md` were checked against a full local build. Zero broken links, zero missing assets.

## Content and voice discipline

- The "is not X, it is Y" cadence appears three times back to back in `_pages/argument.md`, the site's flagship page, and recurs across at least eight more files (`three-states.md`, `heter-iska-operative.md` twice, `magnifica-third-place.md`, `magnifica-ground-nobody-owns.md`, `jurisgenesis-drafting.md`, `magnifica-nehemia-asymmetry.md` three times).
- `_essays/three-states.md` uses a bare `---` as a mid-document structural divider twelve times, the clearest instance of that pattern in the corpus.
- `_pages/traditions-comparison.md` has zero inbound links from anywhere on the site. This was already flagged by this repo's own prior self-audit (`_data/audit-2026-05-27.md`) a month before the June 20 rewrite, and survived that rewrite unresolved.
- No em dashes, en dashes, double-hyphen-as-punctuation, banned filler vocabulary, or throat-clearing openers found anywhere in `_pages` or `_essays`.

## Structural parallelism

- The five priorities pages are a genuinely disciplined set (47-56 lines each, matching opening and closing shape), with two small drifts: `priorities-mentorship.md` closes under "The ask" while the other four use "What the program asks of the Board"; three of five open with a diagnostic framing section the other two skip.
- The six-part "Magnifica cluster" does not read as one series. Word counts span 1,632 to 6,282 words, a roughly four-fold spread. Only two of six use internal numbered sections. The six are really two different genres, three personal or lyrical essays and two scholarly-apparatus pieces, sharing a file-naming convention. The essays index labels only three of six with a genre tag, and the six aren't visually grouped on the index at all, interleaved with four unrelated working papers under one flat heading.
- `_essays/index.md` states that every essay in the Magnifica cluster delivers one of the argument's five elements. Checked against `argument.md` directly: true for one of six (`magnifica-babel.md`). The other five aren't mentioned in the argument page at all.
- None of the five priorities sub-pages link back to `argument.md`; only the hub page (`priorities.md`) does.

## Cross-source consistency: the symposium

The "Law and New Things" symposium is described three incompatible ways across three of this program's own source documents, all dated within days of each other, none marked as superseding the others:

- **This site** (`_pages/theme.md`, built 2026-06-20): "Law and New Things," nested inside the year theme, co-convened with Robert T. Miller, publishing in *Catholic University Law Review*. No funding partner mentioned.
- **An iA Writer planning document** (locked per a file dated 2026-06-25): "Old Law and New Things: Can the Common Law Govern the Future?", retitled, funded in full by NYU's Classical Liberal Institute, rescoped from five panels to four cornerstones plus a foundations session, February 2027.
- **A Google Drive research document** (also dated 2026-06-25): "Law and New Things: The Entrepreneurial Vocation in the Age of Artificial Intelligence," a third title, four panels plus a practitioners' roundtable, CLI providing administrative and financial backing framed differently than the iA Writer version, also February 2027.

This is a content decision, not something resolvable from the codebase. It needs Seth (and likely Hoffarth and Miller) to decide which description is current before `theme.md` and the symposium essay get final copy in the rebuilt site.

## What's already clean

The prior self-audit's include-duplication finding (`-updated` includes sitting alongside originals) is fully resolved, every include exists exactly once. The June 20 design-system migration to canonical `og-` tokens, breadcrumb, and footer is real and working. Voice-rule hygiene outside the "is not X, it is Y" pattern is genuinely clean across the whole corpus.
