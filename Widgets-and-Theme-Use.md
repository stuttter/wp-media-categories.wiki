# Widgets and Theme Use

## Media Categories widget

The plugin registers a classic **Categories** widget backed by `media_category`. It can display terms as a list or dropdown, optionally including counts and hierarchy.

The widget is available where the active theme or a compatibility layer exposes classic widgets. Block themes may require a Legacy Widget block.

## Template functions

Media categories use normal WordPress taxonomy APIs:

```php
$terms = get_the_terms( $attachment_id, 'media_category' );
```

Assign and remove terms with `wp_set_object_terms()` and `wp_remove_object_terms()`. Pass `true` as the fourth argument to append without replacing existing relationships.

## Term archives

The taxonomy is public and uses the `media-category` rewrite slug. Whether an archive is useful depends on the theme's attachment and taxonomy templates. Flush rewrite rules from **Settings → Permalinks** if archive URLs return 404 after activation or a deployment.

## Widget filters

- `wp_media_categories_widget_categories_args` filters list arguments.
- `wp_media_categories_widget_categories_dropdown_args` filters dropdown arguments.

Both receive the arguments passed to WordPress's category-list functions.
