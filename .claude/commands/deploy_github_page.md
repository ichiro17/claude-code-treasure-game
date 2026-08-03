---
description: Deploy this Vite app to GitHub Pages and report the live URL
argument-hint: [repo-name]
allowed-tools: Bash(*), Read, Edit
---

Deploy the current project (a Vite + React + TypeScript app, build output goes to `./build`) to GitHub Pages. Work through these steps in order, running commands yourself and adapting when something already exists instead of failing.

Repo name: use `$ARGUMENTS` if provided, otherwise derive a kebab-case name from the current directory name.

1. **Check prerequisites**
   - Run `gh auth status`. If not authenticated, stop and tell the user to run `gh auth login` first.
   - Run `git status`. If this isn't a git repo yet, run `git init` and `git branch -M main`.

2. **`.gitignore`**
   - Ensure a `.gitignore` exists at the repo root and excludes `node_modules`, `build`, and `.DS_Store`. Create or update it if needed (don't remove unrelated existing entries).

3. **Vite base path**
   - Read `vite.config.ts`. GitHub Pages project sites are served from `https://<user>.github.io/<repo-name>/`, so the app needs `base: '/<repo-name>/'` in the `defineConfig({...})` object (skip this if the repo name is `<username>.github.io`, which is a user root site and needs `base: '/'`).
   - Add or update the `base` field via Edit if it isn't already set correctly. Preserve everything else in the config.

4. **GitHub repo**
   - Determine the GitHub username with `gh api user -q .login`.
   - Check if `origin` remote already exists (`git remote -v`). If not, check if a repo with this name already exists on GitHub (`gh repo view <user>/<repo-name>` ). If it doesn't exist, create it with `gh repo create <repo-name> --public --source=. --remote=origin`. If it exists, add it as `origin` instead.

5. **Install, build, commit, push source**
   - Run `npm install`.
   - Run `npm run build` and confirm `./build` was produced.
   - `git add -A`, commit (skip if nothing changed), and `git push -u origin main`.

6. **Deploy the build to the `gh-pages` branch**
   - Run `npx --yes gh-pages -d build -m "Deploy $(git rev-parse --short HEAD)"`. This pushes the contents of `./build` to the `gh-pages` branch on `origin` without touching `main`.

7. **Enable GitHub Pages**
   - Check current Pages config: `gh api repos/<user>/<repo-name>/pages` (may 404 if not yet enabled).
   - If not enabled, create it: `gh api -X POST repos/<user>/<repo-name>/pages -f "source[branch]=gh-pages" -f "source[path]=/"`.
   - If it exists but points at a different branch/path, update it: `gh api -X PUT repos/<user>/<repo-name>/pages -f "source[branch]=gh-pages" -f "source[path]=/"`.

8. **Report the URL**
   - The live site will be at `https://<user>.github.io/<repo-name>/`.
   - Pages builds can take a minute or two after the first deploy. Poll `gh api repos/<user>/<repo-name>/pages/builds/latest` a couple of times (a few seconds apart, don't hammer it) until `status` is `built`, then give the user the final URL. If it's still `building` after a couple of checks, just tell them the URL and that it may take a minute to go live.
