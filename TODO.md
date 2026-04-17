# Vercel Deployment Plan Steps

## 1. [x] Update vercel.json for static Vite SPA
## 2. [x] Edit package.json: Remove Cloudflare plugin
## 3. [x] Delete bun.lockb and wrangler.jsonc
## 4. [x] Run cleanup: rm bun.lockb wrangler.jsonc && npm install
## 5. [x] Test: npm run build && npm run preview
## 6. [ ] Deploy: vercel --prod

**Update:** TanStack Start builds SPA to `dist/client` (no index.html - uses JS entry `index-*.js`). Updated `vercel.json` outputDirectory to `dist/client`. Preview running at http://localhost:4173/ works locally.

Deploy now with `vercel --prod`. Share new Vercel logs if fails.

