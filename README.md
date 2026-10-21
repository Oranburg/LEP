# LEP

Working space for the intellectual identity of the Law and Entrepreneurship Program (LEP) at the Catholic University of America Columbus School of Law, directed by Alexander Hoffarth with Seth Oranburg as Co-Director (on campus effective August 20, 2026). This repository contains the program's intellectual identity in development. It is not a CUA-authorized site, and nothing on it constitutes a CUA-authorized communication.

## Current status (2026-07-10): live, as an interim deploy

Deployed at https://entrepreneurship.oranburg.law/lep/, served by a dedicated Cloudflare Worker (Static Assets) bound to that hostname via a `/lep*` zone route. The rest of `entrepreneurship.oranburg.law` is a separate Cloudflare Pages project (`aotv`, Seth's standalone "Architects of the Void" essay) and is untouched by this deploy.

**This is an interim fix, not the final architecture.** A 2026-07-09 audit found this repo had no live deployment anywhere: `oranburg.law/LEP/` 404s (served by an unrelated site), and `entrepreneurship.oranburg.law` served only `aotv`. That gap is now closed for the current Jekyll build, but the plan tracked in [#15](https://github.com/Oranburg/LEP/issues/15) and [`docs/rebuild-plan.md`](docs/rebuild-plan.md) remains: rebuild this site on Astro, the platform every other Oranburg property already uses, fold the AotV essay in as this site's flagship entry, and move the full `entrepreneurship.oranburg.law` domain (not just `/lep`) to the rebuilt site, retiring both this Jekyll build and the standalone `aotv` Pages project. See `docs/site-audit-2026-07-09.md` for the full audit this plan responds to.

## Local development

```bash
bundle install
bundle exec jekyll serve
```

Site runs at http://localhost:4000/lep/.

## Deployment

Pushing to `main` runs `.github/workflows/deploy.yml`, which builds the Jekyll site and deploys it with `wrangler` to the `lep` Worker (config in `wrangler.toml`). This requires a `CLOUDFLARE_API_TOKEN` repository secret (Settings → Secrets and variables → Actions → New repository secret) scoped to Workers Scripts: Edit for the account. The zone-level route (`entrepreneurship.oranburg.law/lep*` → the `lep` Worker) is configured separately at the Cloudflare dashboard/API level, not by this workflow.

## Accessibility

Every image must have descriptive alt text. Headings must descend in order (no skipping levels). Layouts use semantic HTML (`<article>`, `<section>`, `<nav>`, `<main>`). A skip-link is included in default.html.

## Inline term tooltips

Use `{% raw %}{% include term-tooltip.html term="..." definition="..." %}{% endraw %}` to mark specialized terms with a faint dotted underline and click-to-toggle definition popup.

Set `status="violation"` when the tooltip is a style alert (for terms that drift outside the active frame or introduce unnecessary metaphorical imagery).

## Contributing

Pull requests welcome from named collaborators. Open an issue first to discuss scope.

## Design system
This site uses the shared Oranburg design system: the canonical `--og-` tokens, a shared breadcrumb, and a shared footer, maintained at [oranburg.github.io/design-system](https://github.com/Oranburg/oranburg.github.io/tree/main/design-system). Adopted 2026-06-20.

## Cross-System Workflow

This repo is part of a larger system spanning iA Writer, LawJ, CUA and personal Google Drive, OneDrive, COLDSTORAGE, and the other repos under `~/Developer`. For where new work belongs and how these systems relate, see [LawJ's cross-system workflow doc](https://github.com/Oranburg/LawJ/blob/main/docs/CROSS-SYSTEM-WORKFLOW.md).
