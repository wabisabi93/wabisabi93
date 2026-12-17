# HOMUA website deployment

This repository contains a simple static landing page for HOMUA.

## Deploy with Vercel
1. In Vercel, choose **Add New → Project**.
2. Import `wabisabi93/wabisabi93` from GitHub.
3. Set **Framework Preset** to **Other**.
4. Leave the build command empty.
5. Set the output directory to `.` (repository root).
6. Deploy.
7. In the Vercel project, open **Settings → Domains** and add `homua.world` (and optionally `www.homua.world`).

The site is served directly from `index.html`; no build step or dependencies are required.
