## Add-ons

* Adguard Adblocker
* Greasemonkey
* React Developer Tools
* Reddit Enhancement Suite
* Table of Contents for Github
* Zoom Image

## Live Bookmarks

To create custom live bookmarks like the "recent" and "most visited", create a new bookmark.

[Source](http://forums.mozillazine.org/viewtopic.php?p=3260477).

| Uri | Description |
|:---- |:---- |
| `place:queryType=0&sort=8&maxResults=10` | Default: Most visited |
| `place:folder=BOOKMARKS_MENU&folder=UNFILED_BOOKMARKS&folder=TOOLBAR&queryType=1&sort=12&excludeItemIfParentHasAnnotation=livemark%2FfeedURI&maxResults=10&excludeQueries=1` | Default: Recent |
| `place:type=6&sort=14&maxResults=10` | Sorted by last modified |
| `place:folder=UNFILED_BOOKMARKS&excludeItems=1&expandQueries=0` | Unsorted |
| `place:folder=BOOKMARKS_MENU&folder=UNFILED_BOOKMARKS&folder=TOOLBAR&queryType=1&sort=12&excludeItemIfParentHasAnnotation=livemark%2FfeedURI&maxResults=10&excludeQueries=1` | Recent bookmarks in a folder |
| `` | |


## About:Config

| key | default | recommended | Description |
|:----|:----:|:----:|:----|
| toolkit.scrollbox.verticalScrollDistance | 3 | 15 | Change arrow keys scroll speed |
| mousewheel.acceleration.start | -1 | -1 | Starts scrolling accelerations after 4 scroll-wheel clicks |
| mousewheel.acceleration.factor | 10 | 10 | Scroll speed after enabling scroll acceleration |
| extensions.pocket.enabled | true | false | Disables the bundled Pocket sharing extension |
| extensions.screenshots.disabled | false | true | Disabled the bundled screenshot extension |
| mousewheel.default.delta_multiplier_y | 100 | 300 | Mouse y scrolling |
| browser.ctrlTab.previews | false | true | Tab-preview on ctrl-tab |
| browser.urlbar.clickSelectsAll | true | false | Clicking in url bar selects all text |
| browser.urlbar.doubleClickSelectsAll | false | true | Double click in url bar selects all text |
| findbar.modalHighlight | false | true | Adds an overlay to the page when searching for text, makes it easier to spot your results. |
| findbar.highlightAll | false | true | Can also be enabled in the search bar, this highlights all results on the page when searching |
| browser.tabs.loadBookmarksInTabs | false | true | Open bookmarks in tabs. |
| browser.search.openintab | false | true | Open search in tabs. |
| layout.word_select.eat_space_to_next_word | true | false | Double clicking a word sometimes select the space next to it. |
| reader.parse-on-load.enabled | true | ? | Disables the reading mode. Don't know if it will speed up anything. |
| browser.search.context.loadInBackground | false | true | Launches the context menu search in a background tab. |
| browser.backspace_action | 0 | 2 | Decides what backspace does. 0 goes back in history. 1 does a page up. 2 disables it. Useful to disable to avoid accidentally losing pages when deleting text from a textbox. Not that it really matters, Firefox remembers the page state when you press page-forward. Wish i had this in Edge. |


### Security settings

| key | default | recommended | Description |
|:----|:----:|:----:|:----|
| security.mixed_content.block_display_content | false | true | Stops loading http resources on https pages |
| network.IDN_show_punycode | false | true | Disable ASCII compatible encoding in url bar. [Source](https://www.wordfence.com/blog/2017/04/chrome-firefox-unicode-phishing/). |
| browser.safebrowsing.downloads.enabled | true | ? | Firefox is sending information to Google. Do you want to? |
| browser.safebrowsing.downloads.remote.enabled | true | ? | Firefox is sending information to Google. Do you want to? |
| browser.safebrowsing.malware.enabled | true | ? | Firefox is sending information to Google. Do you want to? |
| browser.safebrowsing.phishing.enabled | true | ? | Firefox is sending information to Google. Do you want to? |
| browser.fixup.alternate.enabled | true | false | Out of the box, Firefox has a feature designed to help people mis-typing URLs in the browser bar. It’s described in detail here, but briefly, if a URL fails to resolve, Firefox trys a couple of permutations of the URL to try find what you –might have– really intended, appending a .com and/or prefixing a www. to the host name portion of the URL to see if they resolve. [Source](https://cdivilly.wordpress.com/tag/browser-fixup-alternate-enabled/). |
