**Clippings - save frequently-entered text for pasting later**

Saves and manages frequently-entered text for later pasting into web page forms in [Firefox](https://www.mozilla.org/en-US/firefox/) or email and newsgroup messages in [Thunderbird](https://www.mozilla.org/en-US/thunderbird/). Pasting a clipping is accomplished with just two mouse clicks, eliminating the hassle of retyping or repetitive copying and pasting.

Learn more and install the Firefox/Thunderbird extension from the [AE Creations website](http://aecreations.sourceforge.net/clippings/) or at the [Mozilla Add-ons page](https://addons.mozilla.org/en-US/firefox/addon/clippings/).

## News

Clippings is being rewritten as a [WebExtension](https://developer.mozilla.org/en-US/Add-ons/WebExtensions) so that it can remain compatible with Firefox, which will remove support for legacy XUL+XPCOM extensions beginning in Firefox 57, [scheduled for release in November 2017](https://wiki.mozilla.org/RapidRelease/Calendar).  The legacy XUL+XPCOM extension will remain compatible with Mozilla Thunderbird for the foreseeable future, as it is not switching over to WebExtensions.

### Clippings/wx 6.0 alpha 5 - now available

This alpha release is targeted towards testers and early adopters eager to try out the WebExtension version of Clippings.  _It is being released for testing purposes only, and should **not** be relied upon for day-to-day use._

Alpha 5 changes the post-upgrade page that was introduced in alpha 4 and makes it a general first-run page, targeted to current _and_ new users.  To allow testing of the upgrade scenario, this release is being made available on the [Mozilla Add-ons site](https://addons.mozilla.org/en-US/firefox/addon/clippings/versions/beta).  It can also be installed as a temporary add-on as described below.

Requires Firefox 56 or newer.

**How To Install**
1. Download the zip or tar archive [from here](https://github.com/aecreations/clippings/releases/tag/6.0a4)
2. Extract the files to a folder on your system, e.g. `Documents/clippings-wx`
3. Start Firefox, and then install Clippings/wx as a temporary add-on, by following the instructions here: [Temporary installation in Firefox (Mozilla MDN Web Docs)](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/Temporary_Installation_in_Firefox). Locate the Clippings/wx WebExtension files under the `wx-src` subfolder.

When installed as a temporary add-on, Clippings/wx can be installed simultaneously alongside a stable release version of Clippings (e.g. version 5.5.2).

**Things You Should Know About**

Much of the basic functionality of Clippings 5.x has been ported to Clippings/wx, but there are still some gaps.  Examples include missing icons for clippings and folders in the context submenu, no prompts for custom placeholder values, and inability to set color labels.  Some of these missing features will be added in later releases, while other features may be deferred indefinitely, due to constraints imposed on WebExtensions.

You can import your existing clippings data into Clippings/wx via Clippings Manager.  The current RDF/XML file format is supported, so you can use the clippings that is exported from your existing Clippings 5.x installation.  Clippings/wx introduces a simpler JSON file format, and it will be the default file format for exchanging clippings data.

The shortcut key prefix has changed -- it is now **ALT+SHIFT+Y** (Cmd+Shift+Y on Mac).

**Help and Support**

Due to limited time and resources, help and support for Clippings/wx alpha and beta releases is minimal.  If you find yourself requiring substantial help to use it, then you should stick to the [latest stable release](https://addons.mozilla.org/en-US/firefox/addon/clippings/).

Before reporting a bug, please search the list of known bugs/issues, filtering by the label `WebExtension` to check if it has already been reported.  [List of bugs/issues can be found here](https://github.com/aecreations/clippings/issues?q=is%3Aissue+is%3Aopen+label%3AWebExtension).