# UNFOLD

A story about finding home. A single-file browser game (HTML, CSS, JS). No build step.

## Run locally
```
npx serve public
```
Open the address it prints (usually http://localhost:3000).

## Deploy to Vercel
1. Push this folder to a GitHub repo.
2. On vercel.com choose **Add New, Project**, import the repo.
3. Leave all settings as they are (`vercel.json` already sets the output folder to `public`) and click **Deploy**.

Or with the CLI: `npm i -g vercel`, then `vercel --prod` in this folder.

Every push to `main` redeploys automatically.
