# Personal Website

Static personal website for Jacob, owned by **dangjacob101** and prepared for **Cloudflare Pages**.

## Files

- `public/index.html`: homepage.
- `public/404.html`: custom not-found page.
- `public/_headers`: browser security headers.

No package installation or build step is required. Open `public/index.html` in a browser for a basic local preview.

## Live deployment

- Website: https://personal-website-7mv.pages.dev/
- Cloudflare Pages project: `personal-website`
- Source: `dangjacob101/Personal-Website`, branch `main`
- Build command: `exit 0`
- Build output directory: `public`
- Cloudflare GitHub access is limited to this repository.

## Cloudflare Pages Git integration

1. Sign in to Cloudflare and open **Workers & Pages**.
2. Choose **Create application**, then **Get started / Continue to Pages** and **Import an existing Git repository**.
3. Connect GitHub as **dangjacob101**, granting Cloudflare access only to **Personal-Website**.
4. Select `dangjacob101/Personal-Website` and use:

   | Setting | Value |
   | --- | --- |
   | Project name | `personal-website` (or an available alternative) |
   | Production branch | `main` |
   | Framework preset | None |
   | Build command | `exit 0` |
   | Build output directory | `public` |
   | Root directory | Leave blank (repository root) |

5. Select **Save and Deploy**. Cloudflare supplies the actual `pages.dev` URL after deployment.

Pushes to `main` publish the production site; other branches and pull requests can receive preview deployments. The source repository is public.

The first production deployment succeeded on December 10, 2026. Cloudflare deploys subsequent pushes to `main` automatically. This repository does not contain account credentials or API tokens.

Cloudflare reference: https://developers.cloudflare.com/pages/framework-guides/deploy-anything/

## License and contributions

Copyright (c) 2026 dangjacob101. All rights reserved. See `LICENSE`.

Public visibility does not grant a license to reuse, modify, or distribute this code beyond rights provided by applicable law or GitHub's terms. Contact the owner for permission.

Only the owner and people or apps the owner explicitly authorizes may write to this repository. Pull requests do not grant write access; the owner decides whether to merge them. Do not add collaborators or grant additional app access without the owner's permission.
