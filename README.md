# LEP

Working space for the intellectual identity of the Law and Entrepreneurship Program (LEP) at the Catholic University of America Columbus School of Law, directed by Alexander Hoffarth with Seth Oranburg as Co-Director (on campus effective August 20, 2026). This repository contains the program's intellectual identity in development. It is not a CUA-authorized site, and nothing on it constitutes a CUA-authorized communication.

## Current status (2026-07-09): this site is not live anywhere

**This repo is not currently reachable at any public URL.** GitHub's Pages API reports this repo as successfully built and registered at `https://oranburg.law/LEP/`, but that path 404s in a browser, served by the *unrelated* `oranburg.github.io` site's own 404 page. The `oranburg.law` domain is proxied through Cloudflare and currently routes to a different repo entirely (the personal hub site), which has no knowledge of this one. There is no bug in this repo's Jekyll build itself; the problem is purely in domain routing, upstream of this codebase. Confirmed 2026-07-09 via the GitHub Pages API, DNS lookups on two independent resolvers, and a live browser check.

**If you're looking for `entrepreneurship.oranburg.law`: that hostname is currently live, but it serves a different, unrelated repository** ([Oranburg/aotv](https://github.com/Oranburg/aotv), Seth's standalone "Architects of the Void" essay), not this one. This repo has no deployed presence at that hostname today.

**The plan going forward** (tracked in [#15](https://github.com/Oranburg/LEP/issues/15) and [`docs/rebuild-plan.md`](docs/rebuild-plan.md), not yet started): rebuild this site on Astro, the same platform every other Oranburg property already uses, fold the AotV essay in as this site's flagship entry, and deploy the combined site to Cloudflare Workers at `entrepreneurship.oranburg.law`. Until that migration ships, this Jekyll build has no live public URL at all, and `entrepreneurship.oranburg.law` continues to mean AotV, not LEP.

Local Jekyll development instructions below still work; there is simply nowhere public this build currently deploys to.

## Local development

```bash
bundle install
bundle exec jekyll serve
```

Site runs at http://localhost:4000/LEP/.

## Accessibility

Every image must have descriptive alt text. Headings must descend in order (no skipping levels). Layouts use semantic HTML (`<article>`, `<section>`, `<nav>`, `<main>`). A skip-link is included in default.html.

## Inline term tooltips

Use `{% raw %}{% include term-tooltip.html term="..." definition="..." %}{% endraw %}` to mark specialized terms with a faint dotted underline and click-to-toggle definition popup.

Set `status="violation"` when the tooltip is a style alert (for terms that drift outside the active frame or introduce unnecessary metaphorical imagery).

## Contributing

Pull requests welcome from named collaborators. Open an issue first to discuss scope.

## Design system
This site uses the shared Oranburg design system: the canonical `--og-` tokens, a shared breadcrumb, and a shared footer, maintained at [oranburg.github.io/design-system](https://github.com/Oranburg/oranburg.github.io/tree/main/design-system). Adopted 2026-06-20.
