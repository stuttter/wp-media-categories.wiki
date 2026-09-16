# Filtering the Media Library

## List view

Open **Media → Library**, select list view, choose a value from **All categories**, and select **Filter**.

The filter works together with media type, date, search, ordering, and pagination. Choosing a category limits results to attachments assigned to that term.

The special **No categories** option finds attachments without a `media_category` relationship.

## Grid view and media modal

Grid view includes the same category filter in its media toolbar. The plugin extends WordPress's attachment query rather than replacing it, so category filtering continues to work with the media-type, date, and search controls.

![Media category filtering in grid view](images/media-library-grid.png)

## Direct queries

For PHP queries, use the normal taxonomy-query APIs with the `media_category` taxonomy. For example:

```php
$attachments = get_posts( array(
	'post_type'      => 'attachment',
	'post_status'    => 'inherit',
	'posts_per_page' => 20,
	'tax_query'      => array(
		array(
			'taxonomy' => 'media_category',
			'field'    => 'slug',
			'terms'    => array( 'editorial' ),
		),
	),
) );
```

Use standard WordPress escaping and capability checks before exposing query controls to users.
