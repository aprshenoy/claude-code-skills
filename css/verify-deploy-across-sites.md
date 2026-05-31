# Skill: Verify Deployed Version Across Multiple Sites

After deploying a theme or asset update, confirm the new version is live on every site. Catches CDN caching issues, FTP path problems, and partial deploy failures.

## Quick version check — all sites at once

```bash
for site in "qa.example.com" "example.com" "hi.example.com" "ml.example.com"; do
  # Follow redirects (-L) for sites with www redirect
  ver=$(curl -sL --max-time 10 \
    "https://$site/wp-content/themes/theme-name/style.css" \
    | grep "^Version:" | awk '{print $2}')

  # Grab CDN indicator (blank if Hostinger, 'HIT/MISS' if Cloudflare)
  cf=$(curl -sIL --max-time 10 \
    "https://$site/wp-content/themes/theme-name/style.css" \
    | grep -i "cf-cache-status" | awk '{print $2}' | tr -d '\r')

  echo "$site → v${ver:-unknown} ${cf:+[CF: $cf]}"
done
```

## Extended check — includes last-modified and age

```bash
for site in "qa.example.com" "example.com" "hi.example.com"; do
  echo "=== $site ==="
  curl -sI --max-time 10 "https://$site/wp-content/themes/theme-name/style.css" \
    | grep -i "last-modified\|cache-control\|age\|cf-cache-status"
done
```

## Check if mu-plugin is active (inline style present in HTML)

```bash
for site in "example.com" "hi.example.com"; do
  result=$(curl -sL --max-time 10 "https://$site/?nocache=1" \
    | grep -c "pb-critical-fixes")
  echo "$site → mu-plugin active: $([ $result -gt 0 ] && echo YES || echo NO)"
done
```

## Check what CSS version WordPress is actually loading

```bash
# The ?ver= in the HTML link tag is what PHP/WordPress outputs
curl -sL --max-time 10 "https://example.com/?nocache=1" \
  | grep "style\.css\?ver="
# Expected: style.css?ver=4.0.2
# If it shows old version → OPcache serving old functions.php
```

## Interpret results

| On-disk version | HTML ?ver= | Diagnosis |
|-----------------|-----------|-----------|
| New ✓ | New ✓ | All good |
| New ✓ | Old ✗ | OPcache is serving old functions.php |
| Old ✗ | Old ✗ | FTP deploy didn't reach this server path |
| New ✓ | New ✓ but CDN serving old | CDN needs purge |

## When to run this check

- Immediately after every FTP deploy
- After bumping CSS version
- When a user reports seeing old styles
- Before marking a deploy as complete
