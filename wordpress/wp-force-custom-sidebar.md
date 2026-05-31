# Skill: Force Custom Sidebar (Ignore WP Admin Widget Settings)

When `is_active_sidebar()` returns true (because someone added widgets via WP Admin), WordPress renders those widgets via `dynamic_sidebar()` — including unstyled default widgets like Recent Comments, Archives, Categories.

The fix: remove the conditional entirely and always render your custom sidebar HTML.

## Before (fragile — WP admin can override)

```php
<!-- sidebar.php -->
<aside class="site-sidebar">
  <?php if (is_active_sidebar('sidebar-1')): ?>
    <?php dynamic_sidebar('sidebar-1'); ?>  <!-- renders whatever admin added -->
  <?php else: ?>
    <!-- your custom sidebar widgets -->
  <?php endif; ?>
</aside>
```

## After (always renders custom sidebar)

```php
<!-- sidebar.php -->
<aside class="site-sidebar">

  <section class="widget widget-trending">
    <div class="widget-hd">Trending Now</div>
    <div class="widget-body">
      <?php
      $posts = get_posts(['numberposts' => 6, 'post_status' => 'publish']);
      foreach ($posts as $i => $p): ?>
      <div class="sidebar-post">
        <span class="sp-num"><?php echo $i + 1; ?></span>
        <a href="<?php echo esc_url(get_permalink($p->ID)); ?>" class="sp-title">
          <?php echo esc_html(wp_trim_words(get_the_title($p->ID), 9, '…')); ?>
        </a>
      </div>
      <?php endforeach; wp_reset_postdata(); ?>
    </div>
  </section>

  <!-- add more custom sections here -->

</aside>
```

## When to still use dynamic_sidebar

Keep `dynamic_sidebar()` when:
- You intentionally want editorial staff to manage sidebar content from WP Admin
- You have a well-defined widget area with custom styled widgets only

## Combined approach (custom fallback + allow specific widget areas)

```php
<aside class="site-sidebar">
  <?php if (is_active_sidebar('sidebar-featured')): ?>
    <?php dynamic_sidebar('sidebar-featured'); ?>  <!-- curated area only -->
  <?php endif; ?>

  <!-- always-on custom sections below -->
  <section class="widget widget-categories">
    <!-- hardcoded -->
  </section>
</aside>
```
