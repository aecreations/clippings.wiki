Actions that should NOT be permitted on the "Synced Clippings" folder:

1. Delete or move/copy (but should be allowed if Sync Clippings is turned off)
2. Renaming
3. Exporting to JSON or CSV (but HTML export should be allowed)

Creation or refreshing of the Synced Clippings folder should never be added to Clippings Manager's undo stack.

**Thunderbird only:** If Sync Clippings is turned off, the internal ID of the "Synced Clippings" folder should be changed so that it can be treated just like any other folder.