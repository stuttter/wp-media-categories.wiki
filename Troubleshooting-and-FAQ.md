# Troubleshooting and FAQ

## The Categories menu is missing

Confirm the plugin is active and the current user can manage attachment taxonomy terms. Also verify that another plugin has not removed the Media submenu.

## A category filter returns no attachments

Check that attachments are assigned to the `media_category` taxonomy, not the normal post `category` taxonomy. Clear any simultaneous media-type, date, and search filters.

## Category counts look stale

Change one relationship or run a taxonomy recount using WordPress tooling. Persistent object caches may also need to be flushed after direct database imports.

## Archive URLs return 404

Visit **Settings → Permalinks** and save once to refresh rewrite rules. Do not flush rewrite rules on every request.

## Does it alter Media Library files?

No. Categories are taxonomy relationships stored in WordPress. The attachment file itself is not renamed or moved.

## Does deactivation delete category data?

No. Terms and relationships remain in the database but are not available while the taxonomy is unregistered.

## Where should bugs be reported?

Use [GitHub Issues](https://github.com/stuttter/wp-media-categories/issues) for reproducible development issues or the [WordPress.org support forum](https://wordpress.org/support/plugin/wp-media-categories/) for site support.
