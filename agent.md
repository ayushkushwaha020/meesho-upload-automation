# Repository Agent Ledger — `meesho-upload-automation`

> Single-file repository ledger for AI agents and developers connected via GitHub.

## 1. Repository & Contact Metadata
- **Repository Name:** `meesho-upload-automation`
- **GitHub URL:** https://github.com/ayushkushwaha020/meesho-upload-automation
- **Default Branch:** `main`
- **Visibility:** Public
- **Primary Language:** TypeScript
- **Description:** No repository description set on GitHub.
- **GitHub Created At:** `2026-10-30T16:40:25Z`
- **Last Pushed At:** `2026-10-31T01:14:23Z`

### Maintainer & Contributor Contacts
- `Ayush kushwaha <ayushkush880@gmail.com>`

## 2. Creation Details & Commit History
- **Total Commits (on `main` prior to ledger commit):** `11`
- **Initial Commit:** `98fd5e8` on `2026-10-30 22:29:57 +0530` by `Ayush kushwaha <ayushkush880@gmail.com>` — *Import MeeshoSnap Studio from Lovable*

### Commit Log
  1. `98fd5e8` | `2026-10-30 22:29:57 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | Import MeeshoSnap Studio from Lovable
  2. `066cf4a` | `2026-10-30 22:33:31 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | Import MeeshoSnap Studio source from Lovable
  3. `30625e7` | `2026-10-30 22:35:16 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | Add remaining shared UI components
  4. `f1bc27a` | `2026-10-30 23:03:50 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | Add missing UI modules needed for production build
  5. `b3333d6` | `2026-10-30 23:05:05 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | Complete remaining UI components for Render build
  6. `db1e44d` | `2026-10-30 23:10:06 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | Add placeholder image for demo bangle listings
  7. `d30a332` | `2026-10-30 23:10:14 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | Fix missing demo bangle image imports
  8. `b2634d0` | `2026-10-30 23:15:04 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | Allow Render hostname in Vite preview
  9. `f0224b3` | `2026-10-30 23:16:52 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | Fix TanStack preview server entry on Render
  10. `79625b3` | `2026-10-30 23:25:39 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | Configure Nitro for Node server on Render
  11. `38890f6` | `2026-10-31 06:44:23 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | Fix camera button to capture live photos

## 3. Commands & Scripts
```bash
npm install
npm run dev  # vite dev
npm run build  # vite build
npm run build:dev  # vite build --mode development
npm run preview  # vite preview
npm run lint  # eslint .
npm run format  # prettier --write .
npm run test  # vitest run
npm run test:watch  # vitest
```

## 4. Repository Structure
- **Top-Level Entries:** `public/`, `src/`, `.gitignore`, `.prettierignore`, `.prettierrc`, `AGENTS.md`, `bunfig.toml`, `components.json`, `eslint.config.js`, `package.json`, `README.md`, `tsconfig.json`, `vite.config.ts`, `vitest.config.ts`
- `public/`: `bangle-placeholder.svg`, `robots.txt`
- `src/`: `components/`, `hooks/`, `lib/`, `routeTree.gen.ts`, `router.tsx`, `routes/`, `server.ts`, `start.ts`, `styles.css`, `test/`

## 5. Architecture, Deployment & SEO Notes
- Node dependencies: `@hookform/resolvers`, `@radix-ui/react-accordion`, `@radix-ui/react-alert-dialog`, `@radix-ui/react-aspect-ratio`, `@radix-ui/react-avatar`, `@radix-ui/react-checkbox`, `@radix-ui/react-collapsible`, `@radix-ui/react-context-menu`, `@radix-ui/react-dialog`, `@radix-ui/react-dropdown-menu`, `@radix-ui/react-hover-card`, `@radix-ui/react-label`, `@radix-ui/react-menubar`, `@radix-ui/react-navigation-menu`, `@radix-ui/react-popover`

## 6. README Excerpt
```markdown
# Welcome to your Lovable project

This project was built with [Lovable](https://lovable.dev).

## Build with Lovable

Open your project in the [Lovable editor](https://lovable.dev) and keep building.

- **Ship faster**: describe what you want to build and Lovable handles the code.
- **Stay in sync**: connect the project to GitHub and every change made in Lovable is committed straight to your repository.
- **Full ownership**: this code is yours. Push to your repository and your changes sync back into Lovable, ready for your next prompt.

## Development

Prefer working locally? You need Node.js and npm — [install with nvm](https://github.com/nvm-sh/nvm#installing-and-updating).

```sh
git clone <this-repository-url>
cd <repository-name>
npm i
npm run dev
```

## Built with
```
