A list of features and improvements being planned for upcoming releases of Clippings.

**Version 5.0**
- Integration with ~~Firefox Sync~~ Dropbox (using their [Datastore API](https://www.dropbox.com/developers/datastore))
- [IN PROGRESS] Embed source URL of clipping ([issue #13](https://github.com/aecreations/clippings/issues/13))
- [IN PROGRESS] Default values for placeholders ([issue #5](https://github.com/aecreations/clippings/issues/5))
- [IN PROGRESS] New Clipping dialog UI refresh
- [IN PROGRESS] Clippings Manager UI refresh (except toolbar icons, which is covered separately)
- Make placeholders more discoverable in Clippings Manager ([issue #27](https://github.com/aecreations/clippings/issues/27))
- Refactor Firefox overlay code to work with e10s (multi-process Firefox)
- Select a placeholder value from a predetermined list of choices ([issue #6](https://github.com/aecreations/clippings/issues/6))
- Another way to paste a clipping - incremental search on clipping name
- ~~Maintenance: aeIClippingsService: API clean-up: get rid of extranous method aeIClippingsService.flushDataSrcEx()~~
- [WONTFIX] ~~Maintenance: Get rid of remaining invocations to deprecated XPCOM method nsIFilePicker::show() - replace with new, asynchronous call, nsIFilePicker::open()~~
- Update all UI graphics, including the toolbar icons in Clippings Manager
- Improved extension icon, and an improved toolbar icon that integrates with the Windows version of Firefox and Thunderbird

**Future versions**
- Integration with Google Drive and Dropbox; maybe others as well?
- Update an existing clipping from selected text ([issue #9](https://github.com/aecreations/clippings/issues/9))
- ~~Maintenance: Rename JS function selectFolder() in new.xul to prevent misleading AMO validation warnings ([issue #11](https://github.com/aecreations/clippings/issues/11))~~