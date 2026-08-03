---
description: Deploy this project to Vercel and return the live URL
---

Deploy this project to Vercel:

1. Run `npm install` if `node_modules` is missing.
2. Run `npm run build` to make sure the production build succeeds locally before deploying.
3. Deploy with the Vercel CLI via `npx`, so no global install is required:
   - If this is the first deploy in this directory, run `npx vercel --yes` first (creates/links the project non-interactively), then `npx vercel --prod --yes` to push a production deployment.
   - If already linked (a `.vercel/` directory exists), just run `npx vercel --prod --yes`.
4. Parse the deployment URL from the command output (the CLI prints the live `https://...vercel.app` URL after a successful deploy).
5. Report the final production URL back to the user so they can open it in a browser.

If `npx vercel` reports the user isn't logged in, stop and tell the user to run `npx vercel login` themselves (this requires interactive browser/email auth and can't be done on their behalf).
