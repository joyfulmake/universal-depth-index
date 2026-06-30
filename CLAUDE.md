# Universal Depth Index (UDI)

Vite/React app deployed on Cloudflare Pages at https://universal-depth-index.pages.dev.
Also related: https://depth-index.pages.dev (likely an earlier iteration).

## Recovery status (as of 2026-06-30)

**Original React source code is LOST.** Repo contains built output + recovered Worker proxies.
- `index.html` — Vite entry shell
- `assets/index-ChQb0jPP.js` — minified JS bundle (228KB)
- `assets/index-B9taEZZr.css` — minified CSS (13KB)
- `workers/udi-proxy.js` — Cloudflare Worker proxy (RECOVERED from CF Workers API)
- `workers/udiproxy.js` — alternate Worker proxy (RECOVERED)

To make changes to the frontend: rebuild from scratch using the live app as reference.
Worker proxy files can be edited directly (source is intact).

## Deploy

```bash
# Deploy Pages (built frontend)
npx wrangler pages deploy . --project-name universal-depth-index

# Deploy Workers (proxy)
npx wrangler deploy workers/udi-proxy.js --name udi-proxy
npx wrangler deploy workers/udiproxy.js --name udiproxy
```

## Repo

github.com/joyfulmake/universal-depth-index
