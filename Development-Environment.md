# Development Environment

Everything needed to run the portfolio site locally.

## Requirements

| Tool | Version | Notes |
| --- | --- | --- |
| **Node.js** | `22.23.2`, or 24+ | Pinned in `.nvmrc`; `package.json` accepts `^22.23.2 \|\| >=24` |
| **npm** | Bundled with Node | |
| **Git** | Any recent version | |
| **GitHub CLI** (`gh`) | Optional | Handy for PRs and Actions runs |

## Setup

```bash
git clone https://github.com/JoeVisualStoryteller/joevisualstoryteller.git
cd joevisualstoryteller
nvm use            # picks up 22.23.2 from .nvmrc (if you use nvm)
npm install
npm run dev
```

Open **http://localhost:5173/joevisualstoryteller/**. The `/joevisualstoryteller/` path is required: it matches the GitHub Pages base path set in `vite.config.ts`.

## Commands

| Command | What it does |
| --- | --- |
| `npm run dev` | Dev server with hot reload |
| `npm run build` | Type-check and build to `dist/` |
| `npm run preview` | Serve the built `dist/` locally |
| `npm run lint` | ESLint |
| `npm run audit` | Dependency audit (fails on high severity) |
| `npm run check` | Lint, build, and audit together |

There is no `npm run deploy`. Deploys happen automatically on push to `main` (see [[Development-Workflow]]).

## Dependencies

**Shipped to visitors:**
- `react` 19.3
- `react-dom` 19.3

**Build and development only:**
- `vite` 8 and `@vitejs/plugin-react`
- `typescript` 5.9
- `eslint` 10, `@eslint/js`, and `typescript-eslint`
- `@types/react` and `@types/react-dom`

`package.json` also has an `overrides` entry forcing `minimatch` to version 11 for a security fix. See [Project-Portfolio → Security and dependencies](Project-Portfolio#security-and-dependencies).

## Project layout

See [Project-Portfolio → Architecture](Project-Portfolio#architecture). The files you'll touch most:

- `src/data/content.ts`: text, metrics, case studies
- `src/components/*.tsx`: section markup and behavior
- `src/design-system/tokens.css`: design values (coordinate with Claude Design)
- `src/index.css`: styles

## Troubleshooting

**Blank page or 404 at `localhost:5173`**
Use the full path, `http://localhost:5173/joevisualstoryteller/`.

**`git push` rejected: "refusing to allow an OAuth App to create or update workflow … without `workflow` scope"**
Your GitHub CLI login can't change files in `.github/workflows/`. Run:
```bash
gh auth refresh -h github.com -s workflow
```

**`git am` stops with a conflict when applying a patch**
You probably have uncommitted edits to the same files. Run `git am --abort`, then `git stash`, apply the patch, and `git stash pop`. Then resolve any overlap.

**`npm run audit` fails**
A high-severity advisory affects a dependency. Check for an open Dependabot PR or alert first. If ESLint or another tool hasn't updated yet, an `overrides` entry (like the minimatch one) is the fallback; verify lint still works afterwards.

**Headings don't look serif**
Headings use Georgia through `--ds-font-display`. It ships with macOS and Windows; some Linux machines lack it and fall back to Times New Roman.

---

## See also
- [[Development-Workflow]]
- [[Code-Snippets]]

*Last updated November 2026.*
