# Skill: Fix WordPress CSS Cache-busting with Dynamic Version

WordPress appends `?ver=X.Y.Z` to asset URLs so browsers fetch a new file when the version changes. If you hardcode the version string in `wp_enqueue_style()`, the URL never changes and CDNs/browsers cache the old CSS forever.

## The problem

```php
// functions.php — WRONG: hardcoded version never updates
wp_enqueue_style('theme-style', get_stylesheet_uri(), [], '1.0.0');
// Generates: style.css?ver=1.0.0  ← CDN caches this for 30 days
```

Even after uploading a new `style.css` via FTP, the CDN continues serving the cached `style.css?ver=1.0.0` because the URL didn't change.

## The fix: read version from style.css header

```php
function theme_enqueue() {
    $ver = wp_get_theme()->get('Version'); // reads "Version:" line from style.css
    wp_enqueue_style('theme-style',  get_stylesheet_uri(), [], $ver);
    wp_enqueue_script('theme-js',    get_template_directory_uri() . '/assets/js/main.js', [], $ver, true);
}
add_action('wp_enqueue_scripts', 'theme_enqueue');
```

Now bump the version in `style.css`:

```css
/*
Theme Name: My Theme
Version: 1.0.1    ← bump this on every deploy
*/
```

On next page load, WordPress outputs `style.css?ver=1.0.1` — a new URL that CDNs haven't cached.

## The OPcache complication

If the host uses PHP OPcache with `validate_timestamps=0`, uploading a new `functions.php` via FTP has no effect — OPcache serves the old compiled bytecode. The version in the HTML stays at the old value.

**Workaround**: deploy the version bump via the mu-plugin instead (see `wp-opcache-bypass.md`), or use a `wp_head` hook to output the correct `<link>` tag directly.

## Verify the version is live

```bash
# Check what version is in the HTML
curl -sL "https://yoursite.com/?nocache=1" | grep "style.css\?ver="

# Check what version is on disk
curl -s "https://yoursite.com/wp-content/themes/your-theme/style.css" | grep "^Version:"
```

If the HTML shows an older `?ver=` than what's on disk, OPcache is the culprit.

## Version bump checklist

1. Edit `Version:` in `style.css` header comment
2. Ensure `functions.php` uses `wp_get_theme()->get('Version')` not a hardcoded string
3. Deploy via FTP / GitHub Actions
4. Verify: `curl -s site.com/wp-content/themes/theme/style.css | grep Version`
5. If CDN cached old URL: wait for TTL or purge CDN cache
