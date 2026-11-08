# Project: Portfolio Site

The `joevisualstoryteller` repository is a single-page professional portfolio for Joseph H. Dunn II, Staff Engineer. It is live at [joevisualstoryteller.github.io/joevisualstoryteller](https://joevisualstoryteller.github.io/joevisualstoryteller/).

## Contents
1. [Page structure](#page-structure)
2. [Architecture](#architecture)
3. [Design system](#design-system)
4. [Accessibility and motion](#accessibility-and-motion)
5. [Build, checks, and deployment](#build-checks-and-deployment)
6. [Security and dependencies](#security-and-dependencies)

---

## Page structure

The page is one scrolling document with five anchored sections. The navigation and the section IDs must stay aligned.

| Section | ID | Component | What it shows |
| --- | --- | --- | --- |
| Home | `home` | `Hero.tsx` | The claim, operating principle, impact metrics, and the animated system map |
| About | `about` | `About.tsx` | Role, operating philosophy, and current scope |
| Selected work | `work` | `Experience.tsx` | Case studies (platform, security, applied AI, operating model) and career history |
| Capabilities | `capabilities` | `Skills.tsx` | Six capability groups, from platform architecture to credentials |
| Contact | `contact` | `Contact.tsx` | Email, LinkedIn, GitHub |

`Nav.tsx` provides the framed top bar and a mobile menu. `Footer.tsx` closes the page. A skip link jumps straight to the main content.

## Architecture

```
src/
├── main.tsx              App entry: imports tokens and styles, mounts React
├── App.tsx               Composes skip link, Nav, sections, Footer
├── components/           One component per section, plus Nav and Footer
├── data/content.ts       Typed portfolio content: metrics, case studies, capabilities, navigation
├── design-system/
│   └── tokens.css        Every design value (the only place literal colors live)
├── index.css             All component styles, responsive rules, motion preferences
└── assets/               Imported assets (hero backdrop image)
public/                   Favicon and Open Graph image
assets/                   Repository assets such as the README cover
```

Key decisions:

- **Content lives in data.** Copy, metrics, and case studies sit in `src/data/content.ts` behind TypeScript interfaces (`ImpactMetric`, `CaseStudy`, …), so content edits don't touch layout code. Some copy and links still live in components.
- **No UI framework.** Only `react` and `react-dom` ship to visitors. Styling is plain CSS with custom properties: no Tailwind, no CSS-in-JS.
- **Dynamic React DOM import.** `main.tsx` loads `react-dom/client` with `import()`. Keep it that way.
- **Fixed base path.** `vite.config.ts` sets `base: '/joevisualstoryteller/'` for GitHub Pages.

## Design system

**Crystal Chronicle** is a fantasy-inspired, crystal-lit frame for explaining complex systems: "like a well-made game menu around serious engineering work." The full rules are in [`DESIGN_SYSTEM.md`](https://github.com/JoeVisualStoryteller/joevisualstoryteller/blob/main/DESIGN_SYSTEM.md). In short:

- **Palette:** deep navy (`void #07101f`, `ink`, `surface`) with one signal color, crystal blue (`#a9e5f3`), for action and emphasis.
- **Type:** Georgia for headings and metrics; system sans for body text; system mono for telemetry labels.
- **Shape and depth:** 2px corners and framed panels with an inset double rule and a soft glow.
- **System map:** the hero's animated diagram. Four metric nodes float around a diamond-shaped "OPS" core and bounce off it.
- **Tokens are the source of truth.** Every color, gradient, shadow, font, radius, space, and transition is a `--ds-*` custom property in `src/design-system/tokens.css`. `src/index.css` contains no hex or `rgba()` values; a grep check enforces this.

**Ownership:** Claude Design maintains the visual system. Other agents (such as Codex) build on it rather than restyling around it. See [[Development-Workflow]].

## Accessibility and motion

- Semantic landmarks, meaningful labels, a skip link, visible focus rings, and full keyboard access.
- The mobile menu closes on Escape and returns focus to its toggle.
- The system map's animation stops when:
  - the user prefers reduced motion
  - the tab is hidden
  - the map scrolls out of view
  - the screen is narrower than 1080px

  It also cleans up its animation frames and listeners when it unmounts.

## Build, checks, and deployment

| Command | What it does |
| --- | --- |
| `npm run dev` | Local dev server at `http://localhost:5173/joevisualstoryteller/` |
| `npm run build` | Type-check (`tsc -b`) and build to `dist/` |
| `npm run lint` | ESLint with TypeScript rules |
| `npm run audit` | Fails on high-severity dependency vulnerabilities |
| `npm run check` | Lint, build, and audit: run before every push |
| `npm run preview` | Serve the built `dist/` locally |

**Deployment is automatic.** The **CI and deploy** workflow (`.github/workflows/ci.yml`) audits, lints, and builds every push and pull request. On a push to `main` it then publishes `dist/` to GitHub Pages, but only if those checks passed. Pull requests are checked but never deployed. The old `gh-pages` branch and `npm run deploy` script have been retired.

## Security and dependencies

- **Security policy:** [`SECURITY.md`](https://github.com/JoeVisualStoryteller/joevisualstoryteller/blob/main/SECURITY.md). Report vulnerabilities privately through the repo's **Security** tab → **Report a vulnerability**.
- **Dependabot:**
  - Checks npm packages and GitHub Actions weekly, on Mondays at 9:00 Pacific.
  - Merging its PRs deploys the site, after checks pass.
  - TypeScript major updates are ignored, because typescript-eslint requires TypeScript below 6.1.
- **minimatch override:** `package.json` forces `minimatch` to `^11.0.5` to fix a moderate ReDoS advisory, because ESLint still declares minimatch 10. Remove the override once ESLint and typescript-eslint depend on version 11 directly.
- **Pinned actions:** workflow actions are pinned to full commit SHAs.

---

## See also
- [[Development-Environment]]
- [[Development-Workflow]]
- [[Code-Snippets]]

*Last updated November 2026.*
