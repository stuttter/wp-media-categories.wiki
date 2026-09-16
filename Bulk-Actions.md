# Bulk Actions

The Media Library list table adds one action for each media category. The action toggles that category for every selected attachment.

## Use a bulk category action

1. Open **Media → Library** in list view.
2. Select the attachments to change.
3. Open **Bulk actions**.
4. Choose **Toggle _Category Name_**.
5. Select **Apply**.

For each selected attachment, the category is added when absent and removed when already assigned. A completion notice reports how many attachments were processed.

## Security and permissions

The request uses WordPress's Media Library bulk-action nonce. Each attachment is also checked with `edit_post`; attachments the current user cannot edit are skipped.

## Mixed selections

Because this is a toggle, a mixed selection may end with mixed results: attachments that had the category lose it, while attachments that did not have it gain it. If the desired end state is “all assigned” or “all unassigned,” filter and select the set carefully before applying the action.
