# Skill: Cloudflare vs Hostinger HCDN — Tell Them Apart and Purge Each

The same domain can have two different CDNs active at once. Knowing which one is blocking your deploy determines the fix.

## How to tell them apart

```bash
curl -sI "https://yoursite.com/wp-content/themes/theme/style.css"
```

| You see | It's |
|---------|------|
| `cf-cache-status: HIT` | Cloudflare — DNS is proxied through Cloudflare |
| `server: LiteSpeed` + no cf headers | Hostinger HCDN (LiteSpeed) |
| Both missing | Direct from origin (no CDN) |

## Hostinger HCDN (LiteSpeed)

- Caches static assets with `cache-control: public, max-age=2592000` (30 days)
- Cached per-origin-URL: once `style.css?ver=1.0.0` is cached, it stays until TTL or purge
- **`?nocache=1` does NOT bypass static asset cache** (only bypasses HTML page cache)

**To purge:**
1. WP Admin → LiteSpeed Cache plugin → Purge All
2. Hostinger hPanel → WordPress → Manage → Clear Cache
3. Change the file URL (bump `?ver=` in `wp_enqueue_style`) — CDN fetches fresh on new URL

## Cloudflare

- Proxies DNS for the domain (orange cloud in Cloudflare dashboard)
- Caches based on file extension and Cache-Control headers
- FTP uploads update the origin file but Cloudflare keeps serving cached version until TTL

**To purge:**
1. Cloudflare Dashboard → select domain → Caching → Configuration → Purge Cache
2. "Purge Everything" or enter specific file URL
3. After purge, `cf-cache-status: MISS` confirms fresh fetch from origin

## Subdomain inconsistency

A common pattern on Hostinger:
- Main domain (`paisabot.com`) → behind Cloudflare → different CDN, different purge process
- Subdomains (`hi.paisabot.com`) → Hostinger HCDN only → purge via LiteSpeed or URL change

Always check each domain separately — subdomains and the apex domain may be on different CDNs.

## Verification after purge

```bash
for site in "example.com" "sub1.example.com" "sub2.example.com"; do
  ver=$(curl -sL --max-time 10 "https://$site/wp-content/themes/theme/style.css" \
        | grep "^Version:" | awk '{print $2}')
  cf=$(curl -sI --max-time 10 "https://$site/wp-content/themes/theme/style.css" \
       | grep -i "cf-cache-status" | awk '{print $2}' | tr -d '\r')
  echo "$site → v$ver ${cf:+[CF: $cf]}"
done
```
