# AGENTS.md

AI-facing architecture and operations guide for `4649.net`.

## Architecture
- Pure static site with zero build step and zero runtime dependencies (`index.html` + `ogp.png` in repository root).
- Hosted on **Cloudflare Workers Static Assets** (Worker name: `4649-net`, account: `Tadahiro@fujikawa.com's Account` / `d0ef292c728267878b74ca2a08123b47`, Free plan).
- Zone: `4649.net` (`c74623c9ab43e0e4cfa78caecd635e86`, SSL mode: `strict`).
- Custom Domains configured in `wrangler.jsonc`: `4649.net` and `www.4649.net`.

## Security & Asset Exclusions (Important)
- `wrangler.jsonc` points `assets.directory` to `"."` (repository root).
- Because Workers Static Assets does **not** automatically ignore `.git` or config files, `.assetsignore` uses a **deny-by-default whitelist**:
  ```gitignore
  *
  !/index.html
  !/ogp.png
  ```
- Any new public asset added in the future **must** be explicitly allowlisted in `.assetsignore`. Never remove `*` or switch to a blacklist without moving assets to a dedicated directory.

## Commands (Local Dev, Deploy, Verification)
```bash
# Local preview
cd /Volumes/ROCKET_XTRM/coding/4649.net && wrangler dev

# Deploy to Cloudflare Workers Static Assets (updates Custom Domains)
cd /Volumes/ROCKET_XTRM/coding/4649.net && wrangler deploy

# Verify public assets (200) and private files (404)
for p in "/" "/ogp.png" "/README.md" "/wrangler.jsonc" "/.assetsignore" "/.git/HEAD"; do
  echo "=== $p ==="; curl -sI "https://4649.net$p" | grep -iE "^HTTP/|^server:|^content-type:"
done
```

## Known Notes & Constraints
- **Subdomain DNS**: `A postiz.4649.net -> 162.43.75.196` (`proxied: false`) lives in the same Cloudflare zone and must not be modified or deleted during website changes.
- **GitHub Auto-Deploy**: Connected to Cloudflare Workers Builds (`trigger_uuid: 8b63ade1-1b60-4b85-a178-8d410bb841b6`, repo `TadFuji/4649.net`, branch `main`, build command empty, deploy command `npx --yes wrangler deploy`). Pushing to `main` automatically deploys to `4649-net`.
- **Legacy Vercel**: Custom domain bindings (`4649.net` and `www.4649.net`) were removed from the legacy Vercel project (`4649-net`) on 2026-12-06; the legacy project itself (`4649-net.vercel.app`) remains untouched on Vercel.
