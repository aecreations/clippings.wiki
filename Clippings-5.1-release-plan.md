**Clippings 5.1 beta 1**

- Compatibility with e10s - minimal fix using CPOWs
- Bug fix: Clippings Manager: Can no longer change position of subfolder using drag and drop ([issue #55](https://github.com/aecreations/clippings/issues/55))
- Clean up dead code in overlay JS code (e.g. in fxBrowserChrome.js, DOMMutationObserver code which is no longer used)
- Updated localizations for German, and Polish (if ready)

**Clippings 5.1 beta 2 - feature freeze and UI string freeze**

- Compatibility with e10s - remove usage of CPOWs and use message manager instead
- Bug fix: Tab-modal placeholder prompts now appearing in modal dialogs instead ([issue #57](https://github.com/aecreations/clippings/issues/57))
- Bug fix: Make a `<textarea required="true">` think that text has been entered when a clipping is pasted into it ([issue #56](https://github.com/aecreations/clippings/issues/56))


**5.1 release candidate - code freeze**

- Turn off all debugging functionality
- Fixes for high-priority bugs
- Updated localizations

**5.1 - release to web**

- Fixes for any blocker bugs