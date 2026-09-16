# Developer Reference

## Taxonomy

The taxonomy ID is `media_category`. It is hierarchical, public, queryable, visible in administration, and attached to the `attachment` post type.

## Public functions

- `wp_media_categories_get_plugin_url()` returns the plugin asset URL.
- `wp_media_categories_get_asset_version()` returns the current asset version.
- `wp_media_categories_get_media_category_options()` builds dropdown arguments.
- `wp_media_categories_get_terms_values()` returns known term IDs or slugs.
- `wp_media_categories_update_count_callback()` updates attachment term counts.

These functions are part of the plugin's compatibility surface. Use WordPress's taxonomy APIs unless the plugin-specific behavior is required.

## Filters

- `ajax_query_attachments_args` is WordPress's filter used to add media-category constraints to grid and modal queries.
- `wp_media_categories_widget_categories_args` filters list-widget arguments.
- `wp_media_categories_widget_categories_dropdown_args` filters dropdown-widget arguments.
- `attachment_fields_to_save` is used to save attachment category fields.

## Querying uncategorized attachments

The administration UI recognizes `no_category` as the uncategorized filter value. For application code, prefer a normal `NOT EXISTS` taxonomy query so the intent is explicit.

## Extending output

Escape according to context. Term names displayed as text should use `esc_html()`, attributes should use `esc_attr()`, URLs should use `esc_url()`, and JavaScript data should be encoded with `wp_json_encode()`.
