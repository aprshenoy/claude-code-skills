# Skill: Unregister Default WordPress Widgets

Remove WordPress's built-in widgets from the widget registry so they can't be added to sidebars via WP Admin → Appearance → Widgets.

## Unregister all default widgets

```php
add_action('widgets_init', function () {
    unregister_widget('WP_Widget_Recent_Comments');
    unregister_widget('WP_Widget_Archives');
    unregister_widget('WP_Widget_Categories');
    unregister_widget('WP_Widget_Calendar');
    unregister_widget('WP_Widget_Tag_Cloud');
    unregister_widget('WP_Widget_RSS');
    unregister_widget('WP_Widget_Meta');
    unregister_widget('WP_Widget_Recent_Posts');
    unregister_widget('WP_Widget_Search');
    unregister_widget('WP_Widget_Text');
    unregister_widget('WP_Widget_Pages');
    unregister_widget('WP_Widget_Links');
    unregister_widget('WP_Nav_Menu_Widget');
    unregister_widget('WP_Widget_Media_Image');
    unregister_widget('WP_Widget_Media_Video');
    unregister_widget('WP_Widget_Media_Audio');
    unregister_widget('WP_Widget_Media_Gallery');
}, 11); // Priority 11 — after WP registers them at priority 1
```

## Important: priority must be > 1

WordPress registers its default widgets in `widgets_init` at priority 1. Your unregister call must be at priority 2 or higher (11 is conventional).

## Pitfall: saved widgets still render

Unregistering removes the widget from the registry but widgets already saved to a sidebar in the database will still attempt to render — they'll just output nothing (WP silently skips unregistered widget classes).

To fully prevent saved widgets from showing, also override the sidebar template to bypass `dynamic_sidebar()`. See `wp-force-custom-sidebar.md`.

## Verify

In WP Admin → Appearance → Widgets, the unregistered widgets should no longer appear in the "Available Widgets" panel.
