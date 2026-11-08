# Joseph H. Dunn II: Portfolio Wiki

| | |
| --- | --- |
| **Role** | Staff Engineer: infrastructure, operations, security, applied AI |
| **Live site** | [joevisualstoryteller.github.io/joevisualstoryteller](https://joevisualstoryteller.github.io/joevisualstoryteller/) |
| **Repository** | [JoeVisualStoryteller/joevisualstoryteller](https://github.com/JoeVisualStoryteller/joevisualstoryteller) |
| **Stack** | React 19, TypeScript 5.9, Vite 8, plain CSS |
| **Design system** | Crystal Chronicle |
| **Deploys** | Automatically, on every push to `main` |

This wiki documents the portfolio site in the `joevisualstoryteller` repository: what it is, how it's built, and how to work on it. It also holds personal reference pages.

The repository itself is the source of truth. If this wiki and the repo disagree, trust the repo's `README.md`, `DESIGN_SYSTEM.md`, `CONTRIBUTING.md`, and `SECURITY.md`.

---

## The site

A single-page professional portfolio with five sections: **Home**, **About**, **Selected work**, **Capabilities**, and **Contact**. It leads with systems engineering and operations work, with applied AI presented as a production capability.

The look comes from **Crystal Chronicle**, a fantasy-inspired design system: a deep navy page, crystal-blue light, framed panels, Georgia headings, and an animated "system map" in the hero with a diamond core.

See **[[Project-Portfolio]]** for the full breakdown.

## Working on it

1. **[[Development-Environment]]**: install Node, clone, and run the site locally.
2. **[[Development-Workflow]]**: branches, checks, commits, and how pushing to `main` deploys.
3. **[[Code-Snippets]]**: the patterns the codebase uses (design tokens, typed content, motion handling).

## Reference

- **[[Skills-Deep-Dive]]**: skills inventory
- **[[Learning-Journey]]**: learning notes
- **[[Productivity-Tips]]**: workflow tips
- **[[Sora-Prompting-Guide]]**: lessons for AI video generation
- **[[socials]]**: profiles and links

---

## History

- **Oct–Dec 2025:** the repo held a "Professional Portfolio & Business Tools Suite" (resume and cover-letter builders, CRM and analytics dashboards) built with Tailwind, React Router, and jsPDF. That app has been retired, and the pages describing it have been rewritten.
- **Sep 2026:** rebuilt as a focused single-page portfolio with the "Quiet Signal" design.
- **Nov 2026:** redesigned with a fantasy look that became the Crystal Chronicle design system.
- **Nov 2026:**
  - All styling values moved into design tokens.
  - Deploys switched to GitHub Actions.
  - A security policy was added.

*Last updated November 2026.*
