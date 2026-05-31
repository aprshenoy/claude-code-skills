# Skill: Diagnose CDN Caching Problems

When you deploy a file but the site still serves the old version, a CDN is likely serving a cached copy. This skill identifies which CDN is in front and what to do about it.

## Step 1: Check response headers

```bash
curl -sI "https://yoursite.com/wp-content/themes/theme/style.css" | grep -i \
  "cf-cache-status\|x-cache\|x-litespeed\|last-modified\|age\|cache-control\|server"
```

## Step 2: Identify the CDN

| Header present | CDN |
|----------------|-----|
| `cf-cache-status: HIT` | Cloudflare |
| `cf-cache-status: MISS` | Cloudflare (just fetched fresh from origin) |
| `x-litespeed-cache: hit` | LiteSpeed / Hostinger HCDN |
| `server: LiteSpeed` | Hostinger shared hosting |
| `x-cache: Hit from cloudfront` | AWS CloudFront |
| No CDN headers, `age:` present | Hostinger HCDN or Nginx proxy |

## Step 3: Check what's actually on origin (bypass CDN)

```bash
# Add a unique query string to bust CDN cache for this one request
curl -sL "https://yoursite.com/wp-content/themes/theme/style.css?bust=$(date +%s)" \
  | grep "^Version:"

# Or if you know the origin IP, hit it directly
curl -sH "Host: yoursite.com" "http://ORIGIN_IP/wp-content/themes/theme/style.css" \
  | grep "^Version:"
```

## Step 4: Purge the CDN

**Cloudflare:**
- Dashboard → Zone → Caching → Purge Cache → Purge Everything
- Or purge specific URL: enter the full asset URL

**Hostinger HCDN / LiteSpeed:**
- WP Admin → LiteSpeed Cache → Purge All
- Or WP Admin → LiteSpeed Cache → Purge → Purge CSS/JS
- Or add `?nocache=1` to page URL (bypasses HTML page cache, NOT static asset CDN)
- Static assets (`.css`, `.js`) require purging from hPanel or WP plugin

**AWS CloudFront:**
```bash
aws cloudfront create-invalidation \
  --distribution-id YOUR_DIST_ID \
  --paths "/wp-content/themes/theme/style.css"
```

## Step 5: Verify after purge

```bash
curl -sI "https://yoursite.com/wp-content/themes/theme/style.css" | grep "cf-cache-status\|age"
# cf-cache-status: MISS = Cloudflare just fetched fresh from origin ✓
# age: 0 = just cached ✓
```

## Common trap: `?nocache=1` does NOT bypass static asset CDN

On Hostinger, `?nocache=1` in the page URL bypasses LiteSpeed's **HTML page** cache (so PHP runs fresh), but it does NOT affect the CDN cache for static files like `style.css`. The CDN still serves its cached copy of the CSS file regardless of what query string the HTML page was fetched with.
