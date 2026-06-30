# Universal Depth Index
### Depth measurement for any domain, any learner

> *Universal: because surface-level understanding isn't.*

The next evolution of depth indexing — expanded to cover any domain, any language, any learner profile. Includes a proxy Worker layer that handles API routing without exposing keys to the client.

**Live →** https://universal-depth-index.pages.dev

---

## Status

> **Frontend source was lost.** Repo contains the built output + recovered Worker proxy source.

```
index.html                     ← Vite entry shell
assets/index-ChQb0jPP.js      ← minified JS bundle (228KB)
assets/index-B9taEZZr.css     ← minified CSS (13KB)
workers/
  udi-proxy.js                 ← CF Worker proxy (source RECOVERED)
  udiproxy.js                  ← alternate Worker proxy (source RECOVERED)
```

The Worker proxies are fully editable — source was recovered from the Cloudflare Workers API.
The React frontend needs to be rebuilt to make UI changes.

---

## Workers

Two proxy Workers sit between the frontend and external APIs:

**`udi-proxy.js`** — routes API calls, adds auth headers, handles CORS  
**`udiproxy.js`** — alternate proxy (lighter, used for specific endpoints)

```bash
# Deploy the Workers
npx wrangler deploy workers/udi-proxy.js --name udi-proxy
npx wrangler deploy workers/udiproxy.js --name udiproxy

# Deploy the Pages frontend
npx wrangler pages deploy . --project-name universal-depth-index
```

---

## Working on this project

```bash
cd /home/kali/dev-workspace/worktrees/universal-depth-index
# Worker files are fully editable now
# ask Claude: "add rate limiting to the udi-proxy" or "reconstruct the frontend"
```
