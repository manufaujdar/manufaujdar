# Documentation index

This repository holds the public GitHub profile, portfolio SVG renderer and an
Astro/Wix website under `manufaujdar/`. The profile keeps project details in
linked repositories and serves as a visual map. The website has its own runtime
and deployment path.

## Authoritative documents

- [README](../README.md): public profile and project links.
- [Repository guide](repository-guide.md): profile, generator, website and tooling boundaries.
- [portfolio.json](../portfolio.json): public-safe domains, captions, signals, and colors.
- [Renderer](../scripts/render_portfolio.py): deterministic SVG rendering logic.
- [Refresh workflow](../.github/workflows/refresh-portfolio-visual.yml): refresh automation.
- [Portfolio pipeline](portfolio-pipeline.md): data flow, maintenance, and privacy boundary.
- [Website guide](../manufaujdar/README.md): existing Astro/Wix application and display preferences.
- [Engineering checks](../tools/QUALITY.md): required native, staged-secret and pre-push checks.

## Initial documentation set

| Area | Status |
| --- | --- |
| Portfolio purpose and content boundary | Present |
| Data model and rendering flow | Added |
| Technology and maintenance commands | Added |
| Profile project details | Linked repositories own their technical claims |
| Website and engineering tooling | Separate application and check guides above |
| License and provenance | Human follow-up; no GitHub license metadata |

Keep portfolio.json free of private project details and secrets. The profile is
a map, not an archive or a substitute for repository-level documentation.

