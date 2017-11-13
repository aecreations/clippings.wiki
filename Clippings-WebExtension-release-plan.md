~~Due to severe constraints on local storage and inability to use IndexedDB in a WebExtension in Firefox, Clippings will be ported to Google Chrome.~~  This is confirmed to be resolved as of Firefox 54.0.

**6.0 pre-alpha 1** - DONE:
- [DONE] ~~Rudimentary functionality: create and paste clippings, no folders, no Clippings Manager, context menu limited to 8 items (imposed by host application)~~

**6.0 pre-alpha 2** - DONE:
- [DONE] ~~Verify clippings creation and paste from a textbox inside a web page contained in an HTML frame~~
- [DONE] ~~Verify ability to paste HTML-formatted clippings into an HTML editor~~
- [DONE] ~~Make Clippings cross-browser compatible (Firefox and Chrome)~~
- [DONE] ~~Temporary Clippings Manager: edit and delete clippings~~
- [DONE] ~~Update Clippings context menu whenever a change to the user's clippings library is made~~
- [DONE] ~~Test import of clippings (proof of concept, not visible to users)~~

**6.0 pre-alpha 3** - DONE:
- [DONE] ~~Rewritten Clippings Manager UI, with ability to create, edit and delete folders, and organize clippings into folders via drag 'n drop~~
- [DONE] ~~New Clipping dialog (popup) - replaces temporary prompt on Google Chrome for clipping name~~
- [DONE] ~~Ability to select a destination folder when creating a clipping~~
- [DONE] ~~Proof of concept: import of JSON data~~
- [DONE] ~~Proof of concept: import of RDF datasource file (MIME type "application/rdf+xml") using [rdflib.js](https://github.com/linkeddata/rdflib.js)~~

**6.0 alpha 1-pre** - DONE:
- [DONE] ~~Further work on folders, including any bug fixes~~
- [DONE] ~~Set shortcut key of a clipping on creation, and modify shortcut key in Clippings Manager~~
- [DONE] ~~Paste clipping using its shortcut key, and Paste Clipping popup UI (no shortcut key help, no checking first if cursor in web page textbox or HTML editor)~~
- [DONE] ~~Predefined and auto-incrementing placeholders~~
- [DONE] ~~Set label of a clipping to empty string when creating it; do the same for source URLs (preparation for future work to support labels and source URLs)~~
- [DONE] ~~Import clippings RDF datasource files~~
- [DONE] ~~Clippings Manager: Preliminary UI refresh - use extension.css and style the clippings tree and the 2 textboxes~~
- [DONE] ~~Save the source URL of a clipping, and go to source URL of clipping from Clippings Manager~~
- [WON'T DO] ~~**Time Permitting:** Custom placeholders~~

**6.0 alpha 1** - Released to Testing
- [DONE/FIXED] ~~Bug fix: Clipping or folder name sometimes overwritten with name of previously-selected clipping or folder ([issue #93](https://github.com/aecreations/clippings/issues/93))~~
- [WON'T DO] ~~Clippings Manager: New clipping from clipboard (sanitize name and text content)~~
- [DONE] ~~Allow user to create a clipping from a web page without selecting textbox contents first~~
- [DONE] ~~Clippings Manager: Import dialog~~
- [DONE] ~~Checkbox option in Import dialog to replace shortcut keys~~
- [DONE] ~~Clippings Manager: Open in popup window, not browser tab~~
- [DONE] ~~When opening Clippings Manager window or New Clipping dialog, check if same window already opened elsewhere~~
- [DONE] ~~Clippings Manager: Styling of source URL and status bar; open source URL in new browser window when clicking it~~
- [DONE] ~~Show error message when user attempts to create a clipping from a web page that hasn't finished loading~~
- [DONE] ~~Clippings Manager: Display the label of the selected clipping, if it has one~~
- [DONE] ~~Default extension pref values saved in local storage (preparation for extension prefs UI)~~

**6.0 alpha 2** - Released to Testing
- [DONE] ~~Clippings Manager: Edit the source URL of a clipping~~
- [DONE] ~~Clippings Manager: Undo and redo - moving and deleting clippings/folders~~
- [DONE] ~~Clippings Manager: Further styling of tree list~~
- [DONE] ~~Export to JSON file~~
- [DONE] ~~Basic extension prefs UI~~
- [DONE] ~~Select clipping by auto-completing clipping name~~
- [WON'T DO] ~~Export to RDF datasource file~~

**6.0 alpha 3** - Released to Testing
- [DONE] ~~Clippings Manager: Find clippings and folders~~
- [DONE] ~~Clippings Manager: Export dialog~~
- [DEFERRED] ~~Clippings Manager: Export to HTML~~
- [DONE] ~~Clippings Manager: Undo new clipping and folder creation~~
- [DONE] ~~Improvements to pasting by clipping name autocomplete~~

**6.0 alpha 4** - Released to Testing
- [DONE] ~~First-run UI after upgrading from Clippings 5.5.x or older~~
- **[FAILED]** Test upgrade from 5.5.2rc1 -> 6.0a4

**6.0 alpha 5** - Released to Testing
- [DONE] ~~Welcome page to be displayed on first-run for all users after install or upgrade to Clippings 6 (resolution to [issue #119](https://github.com/aecreations/clippings/issues/119))~~
- [DONE] ~~Context menu icons, with colored icons for clippings with labels (requires Firefox 56, see https://bugzilla.mozilla.org/show_bug.cgi?id=1321544)~~
- [DONE] ~~Partial work on restyling Clippings Manager - source URL bar~~

**6.0 beta 1** - first official Development Channel release on Mozilla Add-ons - Released to Testing
- [DONE - but needs further work] ~~Clippings Manager: Toolbar styling, including toolbar button icons~~
- [DONE] ~~Clippings Manager: Add option to remove all source URLs~~
- [DONE] ~~Clippings Manager: Move clippings and folders via Move To dialog~~
- [DONE] ~~New Clipping dialog: Further UI styling, and add tooltip help for shortcut key field~~
- [DONE - but needs further work] ~~New Clipping dialog: create subfolder~~
- [DONE] ~~Finish extension prefs UI as per [issue #91](https://github.com/aecreations/clippings/issues/91), and style it using extension.css~~
- [WON'T DO] ~~Store user prefs in `storage.sync`~~

**6.0 beta 2** - feature freeze and localization freeze:
- [DONE] ~~Clippings Manager: Add ability in Move To dialog to copy instead of move~~
- [DONE] ~~Clippings Manager: Export to HTML~~
- [DONE] ~~Clippings Manager: Add option to hide option bar and status bar~~
- [DONE] ~~Bug fixes targeted for beta 2~~
- [DONE] ~~Further UI styling adjustments as needed~~
- **Time permitting** - undo clipping/folder rename, and clipping content edits
- **Time permitting** - Restore clippings from JSON file
- **Time permitting** - color labels

**6.0 - release candidate:**
- Localize Clippings in languages other than English
- Turn off console logging for non-debug mode
- Complete testing of Clippings on other OS platforms, and fix any platform-specific bugs
- Fixes for any showstopper bugs
- Cosmetic bug fixes

**6.0 - release to web:**
- Bug fixes for showstopper issues ONLY

**5.5** - final XUL+XPCOM+RDF Clippings release for Firefox - RELEASED:
- [WON'T DO] ~Port to Pale Moon browser?~
- [DONE] ~Export to JSON and CSV formats~
- [DONE] ~User-facing messaging about upcoming upgrade to Clippings 6 for Firefox 57~


## Features deferred or won't be implemented
- ~~Clippings submenus for each folder (host application restriction)~~
- New From Clipboard in Clippings Manager (remember to sanitize name and text content)
- All UI strings localizable
- Custom placeholders (deferred to future release if not implemented in 6.0a1 or a2)
- Default (prepackaged) clippings
- Create clipping by drag 'n drop to toolbar button 
- Backup clippings
- Print shortcut keys
- Add clipping contents to clipboard when pasting ("Don't overwrite clipboard when pasting" turned off in previous versions)