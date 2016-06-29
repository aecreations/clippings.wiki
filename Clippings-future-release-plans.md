A list of features and improvements being planned for upcoming releases of Clippings.

**Version 6.0**

- Rewrite of Clippings as a WebExtension
- Change from RDF datasource to some other data store (e.g. MongoDB)


**_Past Releases_**

**Version 5.0**
- [IN PROGRESS] Clippings Manager UI refresh (except toolbar icons, which is covered separately)
- [IN PROGRESS] Make placeholders more discoverable in Clippings Manager ([issue #27](https://github.com/aecreations/clippings/issues/27))
- [DONE] ~~New Clipping dialog UI refresh~~
- [DONE] ~~Embed source URL of clipping ([issue #13](https://github.com/aecreations/clippings/issues/13)).  Address user privacy [as discussed in the comments](https://github.com/aecreations/clippings/issues/13#issuecomment-68214621)~~
- [DONE] ~~Another way to paste a clipping - incremental search on clipping name~~
- [DONE] ~~Select a placeholder value from a predetermined list of choices ([issue #6](https://github.com/aecreations/clippings/issues/6))~~
- [DONE] ~~Handle import and export of color-coded clippings~~
- [DONE] ~~Handle undo and redo of editing or deleting color-coded clippings~~
- ~~Default values for placeholders ([issue #5](https://github.com/aecreations/clippings/issues/5))~~
- [DONE] ~~Color code clippings~~
- ~~Maintenance: aeIClippingsService: API clean-up: get rid of extranous method aeIClippingsService.flushDataSrcEx()~~
- [WONTFIX] ~~Maintenance: Get rid of remaining invocations to deprecated XPCOM method nsIFilePicker::show() - replace with new, asynchronous call, nsIFilePicker::open()~~
- Update all UI graphics, including the toolbar icons in Clippings Manager
- Improved extension icon, and an improved toolbar icon that integrates with the Windows version of Firefox and Thunderbird

**Future versions**
- [Clippings 5.1] ~~Refactor Firefox overlay code to work with e10s (multi-process Firefox)~~
- Integration with Firefox Sync (subject to availability of an API)
- Update an existing clipping from selected text ([issue #9](https://github.com/aecreations/clippings/issues/9))
- ~~Maintenance: Rename JS function selectFolder() in new.xul to prevent misleading AMO validation warnings ([issue #11](https://github.com/aecreations/clippings/issues/11))~~