Due to severe constraints on local storage and inability to use IndexedDB in a WebExtension in Firefox, Clippings will be ported to Google Chrome.

**6.0 pre-alpha 1** [RELEASED]:
- [DONE] ~~Rudimentary functionality: create and paste clippings, no folders, no Clippings Manager, context menu limited to 8 items (imposed by host application)~~

**6.0 pre-alpha 2:**
- [DONE] ~~Verify clippings creation and paste from a textbox inside a web page contained in an HTML frame~~
- [DONE] ~~Verify ability to paste HTML-formatted clippings into an HTML editor~~
- [IN PROGRESS] Make Clippings cross-browser compatible (Firefox and Chrome)
- Temporary Clippings Manager: create, edit and delete clippings
- Paste Clipping popup UI, select clipping by auto-completing clipping name

**6.0 pre-alpha 3:**
- New Clipping popup UI - replaces temporary prompt for clipping name
- Create a clipping from clipboard contents
- Invoke Paste Clipping popup by pressing CTRL+ALT+V or Cmd+Option+V

**6.0 alpha 1:**
- Support for folders
- Rewritten Clippings Manager UI, with ability to create, edit and delete folders, and organize clippings into folders

**6.0 alpha 2:**
- Ability to select a destination folder when creating a clipping
- Further work on folders, including any bug fixes
- Predefined placeholders

**6.0 beta 1** - first Development Channel release on Mozilla Add-ons:
- Set shortcut key of a clipping on creation, and modify shortcut key in Clippings Manager
- Paste clipping using its shortcut key
- Save the source URL of a clipping, and go to source URL of clipping from Clippings Manager
- Extension prefs UI

**6.0 beta 2** - feature freeze and localization freeze:
- All UI strings localizable
- Bug fixes
- Further UI styling adjustments as needed

**6.0 release candidate:**
- Localize Clippings in languages other than English
- Complete testing of Clippings on other OS platforms, and fix any platform-specific bugs
- Fixes for any showstopper bugs
- Cosmetic bug fixes

**6.0 release to web:**
- Bug fixes for showstopper issues ONLY

**5.5** - final XUL+XPCOM+RDF Clippings release for Firefox:
- Port to Pale Moon browser?
- Export to CSV file
- Migrate clippings to Chrome extension?
- User-facing messaging about switching to Chrome to continue using Clippings (display only if on Firefox)

## Features deferred or won't be implemented
- Clippings submenus for each folder (host application restriction)
- Color labels
- Custom placeholders (deferred to future release)
- Default (prepackaged) clippings
- Create clipping by drag 'n drop to toolbar button 
- Import and export clippings
- Backup clippings
- Print shortcut keys