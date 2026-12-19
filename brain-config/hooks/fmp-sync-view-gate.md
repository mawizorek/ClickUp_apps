---
id: fmp-sync-view-gate
name: FMP Sync View Gate
shelf: hooks
kind: deterministic
trigger: About to create, edit, rename, duplicate or delete ANY ClickUp view that feeds FileMaker, or any view named "FMP SYNC". Fires zero-discretion.
nicknames: [Sync View Gate, FMP SYNC Gate]
safety_nets_for: [create_view, update_view, duplicate_view, delete_view]
version: 1
added: 2026-12-19
---

# FMP Sync View Gate (Hook)

**Steward:** FMP Fiona.

**Canonical contract:** [sync_SOURCES.md](https://github.com/mawizorek/maw-prose/blob/main/apps/uritp-utilities/tables/sync_SOURCES.md), section "ClickUp source view". This hook points there; it does not restate it.

## Rule 1: one view per list (LOCKED)

A ClickUp list feeds FileMaker through exactly one view. Before creating a sync view, search the list's views for `FMP SYNC`. If one exists, use it. Never a second sync view on the same list, never one view serving two containers.

## Rule 2: the shape is fixed

List view on the mirrored list, named `FMP SYNC`, public, no filters, closed tasks shown, ungrouped, no sorting.

## Rule 3: hands off once live

No edits to a live `FMP SYNC` view's filters, grouping or closed-task setting. Renaming is harmless (Utilities looks up by view ID). Deleting or recreating breaks the source until its `xt_ViewPath` is updated in Utilities: gate it with Michael.

## Registry check

The workspace is the registry: a view search for the name `FMP SYNC`. Utilities `sync_SOURCES` rows are the other half. A view with no row, or a row whose view is gone, is drift: report it, don't fix it silently.

## Changelog

- **v1 (2026-12-19)** Established by Mainstage Milo with Michael after standardizing all sync views on `FMP SYNC`.
