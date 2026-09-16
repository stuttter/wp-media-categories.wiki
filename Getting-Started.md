# Getting Started

## Install and activate

Install WP Media Categories from WordPress.org or upload the plugin files, then activate it from **Plugins**. No configuration is required.

The plugin immediately registers a hierarchical attachment taxonomy named `media_category` and adds **Categories** beneath the Media menu.

## Create the first category

1. Open **Media → Categories**.
2. Enter a name and, optionally, a slug, parent, and description.
3. Select **Add New Category**.
4. Open **Media → Library** and assign the category to one or more attachments.

Categories can be nested. A parent such as “Projects” can contain children such as “Website,” “Campaign,” and “Documentation.”

## Choose a Media Library layout

The plugin supports both WordPress Media Library layouts:

- **List view** provides a Categories column, category filter, and category bulk actions.
- **Grid view** provides category filtering alongside the standard media-type and date filters.

![Category filter in the Media Library grid view](images/media-library-grid.png)

## Removing the plugin

Deactivating the plugin stops registering the taxonomy. It does not delete terms or attachment relationships from the database. If the plugin is activated again, those relationships become available again.
