# Skill: Bypass PHP OPcache via mu-plugin

When Hostinger (or any shared host) has OPcache with `validate_timestamps=0` or long `revalidate_freq`, uploading a new `functions.php` via FTP has no effect until OPcache is manually cleared. The workaround: put your changes in a mu-plugin instead.

## Why mu-plugins work when functions.php doesn't

- OPcache compiles PHP files on first load and caches bytecode
- When you FTP-upload a new `functions.php`, OPcache keeps serving the old compiled version
- mu-plugins in `wp-content/mu-plugins/` are loaded before any theme — if you add a NEW file there, OPcache has no cached version of it yet, so it compiles fresh

## Pattern: inject inline CSS via mu-plugin

This bypasses both PHP OPcache (different file) and CDN CSS cache (inline HTML, not a static asset):

```php
<?php
// wp-content/mu-plugins/site-critical-fixes.php
defined('ABSPATH') || exit;

// Force theme (no DB write needed)
add_filter('template',   fn() => 'your-theme');
add_filter('stylesheet', fn() => 'your-theme');

// Inject CSS fixes inline — bypasses CDN cache on style.css
add_action('wp_head', function () {
    echo '<style id="critical-fixes">'
        // Add any CSS that's stuck behind a cached file
        . '.selector-that-needs-fix { property: value !important; }'
        . '@media(max-width:768px){ .mobile-fix { display: flex !important; } }'
        . '</style>';
}, 99); // Priority 99 = after everything else in <head>
```

## How to deploy the mu-plugin

Include it in your FTP deploy script:

```python
ensure_remote_dir(ftp, "wp-content/mu-plugins")
with open(LOCAL_MU_PLUGIN, "rb") as f:
    ftp.storbinary("STOR wp-content/mu-plugins/site-critical-fixes.php", f)
```

## Verify it's working

After deploy, fetch the page HTML and check for your injected style:

```bash
curl -sL "https://yoursite.com/?nocache=1" | grep "critical-fixes"
```

## When to use `!important`

Use `!important` in the inline style when:
- The cached `style.css` has conflicting rules you can't yet override via URL change
- You need the fix to win regardless of load order

Remove `!important` once the underlying CSS file cache expires and the correct version loads.

## Pitfall: OPcache eventually catches up

OPcache WILL eventually re-compile the mu-plugin too (when its TTL expires or server restarts). The inline CSS fix is a bridge — clean it up once the real CSS cache is refreshed and the permanent fix is confirmed live.
