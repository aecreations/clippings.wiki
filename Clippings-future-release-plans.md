A list of features and improvements being planned for upcoming releases of Clippings.

**Version 4.1:**
- [DONE] ~~Bug fix: Clippings Manager - On Mac OS X, menu items in Find Bar scope menu are not toggling correctly ([issue #1](https://github.com/aecreations/clippings/issues/1))~~
- [DONE] ~~Integration with Firefox Australis UI~~
- [DONE] ~~Bug fix: Placeholder prompt does not appear if the placeholder name contains special characters ([issue #2](https://github.com/aecreations/clippings/issues/2))~~
- [DONE] ~~Clippings Manager: removal of the "active" version of the toolbar button icon when the mouse button is clicked.  It is only needed for Mac OS X and is a visual annoyance on other platforms ([issue #8](https://github.com/aecreations/clippings/issues/8))~~
- [DONE] ~~Remove option to export to Clippings 1.x format ([issue #3](https://github.com/aecreations/clippings/issues/3))~~

**Post-4.1:**
- Get rid of remaining invocations to deprecated XPCOM method nsIFilePicker::show() - replace with new, asynchronous call, nsIFilePicker::open()