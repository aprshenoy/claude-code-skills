# Skill: Disable Comments Site-wide in WordPress

Completely remove commenting from all post types without touching the database or WP admin settings. Best placed in a mu-plugin so it can't be overridden by themes or plugins.

## Full disable (mu-plugin)

```php
<?php
// wp-content/mu-plugins/disable-comments.php
defined('ABSPATH') || exit;

// Close comments and pings on all new and existing posts
add_filter('comments_open',  '__return_false', 20, 2);
add_filter('pings_open',     '__return_false', 20, 2);

// Hide existing comments from queries (won't delete them, just stops display)
add_filter('comments_array', '__return_empty_array', 10, 2);

// Remove comment/trackback support from post types
add_action('init', function () {
    foreach (['post', 'page', 'attachment'] as $type) {
        remove_post_type_support($type, 'comments');
        remove_post_type_support($type, 'trackbacks');
    }
});

// Remove comment-related admin menu items
add_action('admin_menu', function () {
    remove_menu_page('edit-comments.php');
});

// Remove comment count from admin bar
add_action('wp_before_admin_bar_render', function () {
    global $wp_admin_bar;
    $wp_admin_bar->remove_menu('comments');
});

// Remove X-Pingback header
add_filter('wp_headers', function ($headers) {
    unset($headers['X-Pingback']);
    return $headers;
});
```

## Minimal version (just close comments, no admin changes)

```php
add_filter('comments_open',  '__return_false', 20, 2);
add_filter('pings_open',     '__return_false', 20, 2);
add_filter('comments_array', '__return_empty_array', 10, 2);
add_action('init', function () {
    remove_post_type_support('post', 'comments');
    remove_post_type_support('page', 'comments');
});
```

## Remove comment template call from single.php

If `comments_template()` is called in your theme, remove it or guard it:

```php
// In single.php — remove this line entirely:
// comments_template();

// Or guard it:
if (comments_open() || get_comments_number()) {
    comments_template();
}
```

## Verify

```bash
# Check that wp-comments-post.php returns 403 or redirect
curl -sI "https://yoursite.com/wp-comments-post.php" | grep "HTTP\|Location"
```
