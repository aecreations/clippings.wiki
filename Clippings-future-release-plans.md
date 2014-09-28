A list of features and improvements being planned for upcoming releases of Clippings.

**Post-4.1:**
- Integration with Firefox Sync
- Integration with Google Drive and Dropbox; maybe others as well?
- Another way to paste a clipping - incremental search on clipping name
- Default values for placeholders ([issue #5](https://github.com/aecreations/clippings/issues/5))
- Select a placeholder value from a predetermined list of choices ([issue #6](https://github.com/aecreations/clippings/issues/6))
- Update an existing clipping from selected text ([issue #9](https://github.com/aecreations/clippings/issues/9))
- Embed source URL of clipping ([issue #13](https://github.com/aecreations/clippings/issues/13))
- Update all UI graphics, including the toolbar icons in Clippings Manager
- Improved extension icon, and an improved toolbar icon that integrates with the Windows version of Firefox and Thunderbird
- Maintenance: nsIClippingsService: API clean-up
- Maintenance: Get rid of remaining invocations to deprecated XPCOM method nsIFilePicker::show() - replace with new, asynchronous call, nsIFilePicker::open()
- ~~Maintenance: Rename JS function selectFolder() in new.xul to prevent misleading AMO validation warnings ([issue #11](https://github.com/aecreations/clippings/issues/11))~~