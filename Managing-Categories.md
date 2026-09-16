# Managing Categories

## Category administration

Use **Media → Categories** to add, edit, delete, and arrange attachment categories. The screen uses WordPress's standard hierarchical taxonomy interface.

Each category supports:

- name;
- slug;
- optional parent category;
- description; and
- an attachment count.

## Assigning categories in list view

Open an attachment from **Media → Library** and use its category controls. The Categories column in list view shows the categories assigned to every attachment.

![Categorized attachments in Media Library list view](images/media-library-list.png)

## Assigning categories in grid view

Select an item in Media Library grid view to open Attachment Details. The plugin adds category controls to the attachment fields. Changes are saved through WordPress's media workflow.

## Default category behavior

When WordPress has a default category available and a new attachment has no media category, the plugin can assign the corresponding term during attachment creation. Treat this as a convenience, not as a replacement for an editorial media-organization policy.

## Counts

Attachment category counts use the plugin's own taxonomy count callback so published-state assumptions made for posts do not hide valid attachments. Counts are recalculated when relationships change.
