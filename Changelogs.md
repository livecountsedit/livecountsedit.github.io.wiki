## Before Trying New Updates
If changes don't seem to have taken effect or the website seems broken, try the steps outlined [here](https://github.com/livecountsedit/livecountsedit.github.io/wiki/New-Updates-Not-Working%3F).

To suggest new updates, ask for help, or report bugs, join the [Livecountsedit Discord server](https://lcedit.com/about/discord.html). Note that in accordance with [Discord's Terms of Service](https://dis.gd/terms), you have to be over the age of 13 to join.

Want to help contribute? Make a pull request at the [Livecountsedit Github repository.](https://github.com/livecountsedit/livecountsedit.github.io)

## 7.10.14 - November 17, 2026
For: [Top 50](https://lcedit.com/top50)

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/3630d26a6913c2aba3c81e805bc931aa743b8bed>

### Changes (or fix)
- Adds the ability to customize footer section widths independently of the header section widths.

## 7.10.13 - November 15, 2026
For: [Top 50](https://lcedit.com/top50)

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/596b2365c4387376833128b69c0b07768857a94b>

### Changes
- Random and waterfall count updates are now a single dropdown option instead of being checkboxes (if you had both at the same time, it would just be waterfall updates as logically they are mutually exclusive options)
- Added options to show ranks and counts in the quick select menu.

### Fixes
- Partial imports would retain the `lastOnline` timestamp of the partially imported save, which would screw with offline gains. Unchecking "Current state and preferences" would now exclude the `lastOnline` timestamp from the save file.
- Counters would show 0 initially, even when the saved count isn't 0. This was evident if the save file was paused when loaded.
- The quick select menu wouldn't show any channels if the save file was paused when loaded.
- Counters would freeze for one of the new update intervals instead of updating immediately when the update interval is changed.

## 7.10.12 - October 29, 2026
For: [Top 50](https://lcedit.com/top50)

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/38a57603f85f7d93209fda39a9794aef868e7273>

### Changes
- Fixes the show rank option not working for header user items.
- Fixes header text being duplicated

## 7.10.11 - October 26, 2026
For: [Top 50](https://lcedit.com/top50)

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/cadc6e0cd86a029c6327d863581e7b5673e8eaff>

### Changes
- Adds all font weights to header items.
- Header items may now include angle brackets, single and double quotes, backslashes, and ampersands in their names again and now work without any issues.

### Fixes
- All HTML injection issues (hopefully) (spent so much time rewriting header code to ensure that it's safe, fixed an HTML injection exploit with the channel ID)
- The select menu for editing channels wouldn't work correctly if a channel had ID "select".
- When editing fire icons, the rank font weight select menu wasn't wide enough.
- The "Select using Edit Channel to find" placeholder wasn't there for the User ID fields for header battles.
- The "Move up" and "Move down" buttons weren't working correctly immediately after a section rename.
- In the "Edit Channel" menu, the channel ID wasn't disappearing even after switching it back to "Select".
- The standard deviation for estimated gains wasn't calculated correctly due to a bracketing error in the code.
- [Hotfix 1](<https://github.com/livecountsedit/livecountsedit.github.io/commit/cfaf40b01a0adc3d5d3e840d29cac5cb6b50d2f6>): Noticed that fixing the small text for header options to be grey as it was intended makes it look bad on some background colors
- [Hotfix 2](<https://github.com/livecountsedit/livecountsedit.github.io/commit/4929de882837db1c1257cd03a6932ab12575fd0a>): Fix header text appearing on multiple lines instead of being on one line

## 7.10.10 - October 18, 2026
For: [Top 50](https://lcedit.com/top50)

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/c7f5a28654687c55f30e3208e286775a79ca3c58>

### Changes
- Adds a way to sort add-ons by name, or by creation, publish date, and last upload date.
- Adds pagination for add-ons (shows 6 per page)
- Adds tags to add-ons, which can be filtered.
- Adds a way to filter add-ons by author.
- Adds AI labels to add-ons which were created using generative AI.
- Adds a way to filter AI generated add-ons out, and AI add-ons are hidden by default.
- Adds a way to quickly uninstall all add-ons or all AI-generated add-ons.
- Adds "X" buttons in the installed add-ons list to all for quick uninstallation of an add-on.
- Added an add-on published date (different from created, because we may not add them on the same day)
- Dates are now formatted as YYYY-MM-DD instead of M/D/YYYY
- Technical: In the scripts Github repo, adds a workflow and a command line tool to help with writing add-on metadata.
- Technical: Metadata for scripts is now in .json format, and scripts use regular .js instead of the custom .lcscript extension, so Github would recognize it

### Fixes
- Hotfix 1-4: Fixes stupid errors because I'm an idiot that can't be bothered to test before pushing

## 7.10.9 - October 10, 2026
For: All counters, but [Top 50](https://lcedit.com/top50) primarily

Huge thanks to Black Domina for contributing this update!

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/7f4fcf9352ba1cc058e5865dc3bd1149ac46693d>

### Changes (Top 50)
- Adds the ability to export channels as CSV data for use with [AlienArt.io](https://alienart.io/) and [Flourish](https://app.flourish.studio/).
- Adds the ability to do capture minutely channel count data for the aforementioned CSV exports.

### Changes (all other counters)
- Adds the ability to export the channel (or channels for compare mode) (image, name, and count) as a CSV.

### Changes (all)
- Technical: Cache bypassing is now automated, so there shouldn't be any more issues due to us forgetting to update version numbers and your browser still caching the old version.

## 7.10.8 - September 23, 2026
For: [Top 50](https://lcedit.com/top50)

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/5761bedb7240efcc291ef13252b10dc3df873b10>

### Fix
- Fixes a bug where if a header/footer item was called "Item X" where X is the number of items already present, creating a new header item would automatically name it to the same as that item, allowing for duplicate section names.
    - If you already have duplicated section names, you must manually rename them so there are no duplicates to avoid issues.

## 7.10.7 - September 21, 2026
For: [Top 50](https://lcedit.com/top50)

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/fc07314bdbd010aa7e11201ccce80401d2946472>

### Change
- Added a toggle for scrollbars

## 7.10.6 - September 2, 2026
For: [Top 50](https://lcedit.com/top50)

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/98f01022364046af4a8865bc4a7a50496847a9b1>

### Fix
- Fixes a typo in the custom command maker, the part to change the gain rates should be `&rates=true` instead of `&rate=true`.

## 7.10.5 - September 1, 2026
For: [Top 50](https://lcedit.com/top50)

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/b2660257f087e2fc11d32c61fdbb7d558ef332f6>

### Fixes
- Bug with offline gains causing counters to get reset to 0 sometimes upon reloading.
- [Hotfix 1](https://github.com/livecountsedit/livecountsedit.github.io/commit/a9a77f05e20dbe8f478dc76f4c81551e7972ad89) - New features are uncategorized in partial exports

### Changes
- Offline gains now only apply if at least 5 intervals have passed
- Huge thanks to [Quan13Dash](https://github.com/quan13dash), also known as M4thQuan58, for contributing the following features!
    - An option to fade out long names like in MDM's top 100
    - An option to change the alignment of the name (keep in mind you may need to increase name width so it goes all the way to the end of the card)
- Adds a disclaimer for add-ons
- Add-on images can now have varying widths and can now have up to a 3:1 aspect ratio instead of being forced to 2:1

## 7.10.4 - August 29, 2026
For: [Akshatmittal Compare](https://lcedit.com/akshatmittal/compare)

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/05d89f15373265b83fa368a9cb934d225bdb1dcd>

### Fixes
- Fixes the trophy icon on Akshatmittal compare:
    - The trophy icon would flicker if API updates are enabled.
    - The trophy icon was always on the left when in the actual Akshatmittal counter, it should be towards the inside (so the left counter should have the trophy icon on the right if it is leading).
- [Hotfix 1](https://github.com/livecountsedit/livecountsedit.github.io/commit/fd6cefabf5f40d65e01f164fd29729d3cbe4b5b2): Fixes being unable to hide the trophy icon

## 7.10.3 - August 29, 2026
For: All counters

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/6f2e4a491ec6064ba1ba259fdf86afb6f8dd200b>

### Fix
- Fixes an off by one error with offline gains (forgetting to subtract 1 to account for the fact that the page updates immediately upon loading)


## 7.10.2 - August 29, 2026
For: [Livecountsedit theme](https://lcedit.com/livecountsedit)

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/a1b2ca94948eb6318306a581f537e35e3b0373ac>

### Changes
- Fixes the banner being hidden by default.

## 7.10.1 - August 27, 2026
For: [Top 50](https://lcedit.com/top50), [Akshatmittal](https://lcedit.com/akshatmittal), [Akshatmittal View](https://lcedit.com/akshatmittal/video)

### Fix (Top 50)
- Importing a save on Top 50 would automatically uncheck fire settings due to a typo

### Fix (Akshatmittal & Akshatmittal View)
- The menu would stay in the same place after the sidebar was collapsed, causing it to be off-center

## 7.10 - August 27, 2026
For: Everything (counter unification complete!)

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/7a04d5217985c21da34e297b1da1c68e8ff17340>

### Changes (View and compare counters)
- Adds compatible save files + advanced options (including API updates, save files, etc) to the view and compare counters, finally!
- Renamed option “Channel editor shows exact internal count” to just “Editor shows exact internal count”
- Counters’ default save name now corresponds to the counter theme to avoid mixing them up

### Changes (View counters)
- Added a default thumbnail image, which is used instead of a stretched avatar

### Changes (Compare counters)
- Adds a "Swap channels" button that allows you to switch the positions of the left and right channels. A fun easter egg is that this button calls a function named `unoReverse()`
- API updates on compare counters can be selected from updating just either one of the channels or updating both channels.

### Changes (Livecountsedit View)
- Adds full screen mode

### Changes (Akshatmittal compare)
- Adds toggleable boxes in the header that you can use to input counts without scrolling down)
- Adds a toggle for the "Share on Twitter" buttons as well as the "Subscribe" and "Change" buttons
- Adds a toggle to allow the "Subscribe" button to increase the count of the corresponding channel by 1
- Adds a toggle for the trophy icon for the leading channel

### Changes (Top 50)
- Top 50 is now limited to 90,000 API requests per hour (to prevent making a mini DoS attack and instant crashing), which is enough for a full top 50 with each counter being updated once every 2 seconds.
    - If your update interval and number of counters results in a rate of over 90,000 per hour, then some updates will be skipped at random to keep it at 90,000 per hour.
- API requests are now spread out evenly across the update interval so they don't all go off at once.
- You can now disable using observed gains for fires to make it use the more accurate set gain instead.

### Fixes (Top 50)
- API requests could have an update interval under 1 second (1 second is supposed to be the minimum)
- Charts were jittering every time a new point was added before reaching the maximum number of chart points.
- The icons for moving fire icons and difference effects were broken if a different font was used.
- [Hotfix 2](https://github.com/livecountsedit/livecountsedit.github.io/commit/95d25e7af7870c945c56bd65e9949b4e7e6d88e6): (Technical) Console being spammed with chart data (leftover from debugging the above bug)

### Fixes (all single counters)
- Odometer was adding extra dashes when animating with certain negative counts
- Pressing "Refresh count" would abbreviate view and video counters when abbreviated mode is on
- Seeing the avatar or banner to a blank value would result in an error rather than using the default

### Fix (Akshatmittal & Livecounts.net)
- Counter IDs could be duplicated by setting the ID in API settings to be the same as the view or video counter

### Fixes (Akshatmittal)
- The view and video counters would sometimes show decimals and could bypass the 21 digit limit
- View and video counters could gain even when they are supposed to use the API count instead.
- The mostly decorative sidebar wasn't toggleable and would cover up a significant portion of the screen on mobile (the sidebar can now be toggled by pressing the "YouTube Realtime" logo or the hamburger icon which may only show up on mobile)

### Fixes (Livecounts.net)
- View counter would be abbreviated if the abbreviated mode was on.

### Fixes (Livecountsedit)
- The show chart toggle didn't work
- Button for uploading the banner was missing
- Avatar was disproportionately sized on smaller screens (e.g. mobile)

### Fixes (Livecountsedit View)
- Thumbnail aspect ratio was incorrect.
- [Hotfix 1](https://github.com/livecountsedit/livecountsedit.github.io/commit/c6bd6a273cfa84abcf57285867bd32ee6e0a1d65): Thumbnail was appearing too small

### Fixes (Livecountsedit Compare)
- The cards wouldn't get narrowed when the window was being narrowed

### Fixes (Akshatmittal Compare)
- Banners could be of different heights

### The Big Red Button
Did you import something that instantly crashes Livecountsedit every time you try to load? Experiencing issues due to errors and corrupted save data? The big red "RESET ALL DATA" button on the main page can help you here.
- Fixed the issue of the button appearing tiny on mobile
- The button is now OBS browser mode compatible
- The button now tells you if you need to close other tabs due to them still using the database.

## 7.9.1 - August 23, 2026
For: All 5 single counters + [Top 50](https://lcedit.com/top50)

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/0f23d27d616cc90c0334d2f2e8ab5b39fd3b1eab>

### Changes
- Counters are now limited to 21 digits to prevent the odometer from lagging/crashing. Why 21 digits? It's the biggest number that JavaScript doesn't automatically format in scientific notation (which could cause issues with the odometer animation), and it's a reasonable upper limit when it comes to preventing crashes.
- Changed the abbreviation for quadrillion (10^15) to Qa, and added abbreviations for quintillion (10^18) (Qi) and sextillion (10^21) (Sx).

## 7.9 - August 23, 2026
For: All 5 single counters + [Top 50](https://lcedit.com/top50)

This update makes changes to the save formats of Livecounts.net, Livecountsedit, and YT Studio counters. They should be automatically converted (with an option to download a backup before converting). You can manually convert old files here: https://lcedit.com/converter/

### Changes (all 5 single counters)
- Adds features from the original v7 Livecountsedit including:
  - Number for “gain per”: so you can input stuff like gain per every 2 seconds or 3 minutes
  - Custom distribution (note: custom distribution is not supported on Top 50, so it will be normalized to an equivalent mean/standard deviation gain)
  - Minimum & maximum counts
  - Update probability
  - Styling (colors, fonts, font weight, odometer animation settings)
- Input boxes for small numbers are now of small width

### Changes (Livecountsedit, Livecounts.net, and YT Studio)
- Introduces Top 50-compatible saves and updates the menu

### Changes (Livecountsedit & Livecounts.net)
- Removed public and private saves in favor of partial exporting
- Removed HTML embedding feature in private saves

### Changes (Livecounts.net)
- Added view counter
- Added preset buttons for light and dark mode

### Changes (YT Studio)
- Adds advanced options
- The down arrow button is now functional in toggling the chart
- When the chart is hidden, the counter moves and grows in size just like in the actual YT Studio now
- Added a tip to show how to reopen the settings menu
- Added a toggleable box on the top right to input count without the menu being open
- Added a link to the Discord server
- Abbreviated count on the chart now supports abbreviations for quadrillions (before the limit was 999 trillion)

### Change (Top 50)
- Removed import from YT Studio button as YT Studio saves are now directly compatible with Top 50.

### Fix (Top 50)
- Exported channels couldn't be imported back in.

### Fix (Akshatmittal & Socialblade)
- The API interval was still using the old one even after importing a new save with a different interval.

### Fix (Akshatmittal)
- The view counter was always using the same gain type as the main counter.

### Fixes (Livecounts.net)
- Goal counter was using odometer colors
- Headers & body not being saved/loaded correctly for API updates

### Fixes (Socialblade)
- The exclamation point at the end of the sentence was part of the link to the Discord server
- Chart says "Subscribers" even when the counter type isn't YouTube

### Fixes (YT Studio)
- Abbreviated numbers on the right of the chart would still use a dot as a decimal point even when the dot is used as the thousands separator
- Chart still shows “Subscribers” even when the footer text wasn’t that

## 7.8.6 - August 20, 2026
For: [Top 50](https://lcedit.com/top50)

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/226fed843457876531741f81dd267ad0186533d3>

### Fixes
- Add-on installation/uninstallation being broken
- Script information was being cached and not updating immediately
- [Hotfix 1](https://github.com/livecountsedit/livecountsedit.github.io/commit/c54e46daea791051cdcda280e1f1d382f6d1b5ed) - Fixes add-on installation still being broken & fixes saving data not working correctly when connecting to Nightbot

## 7.8.5 - August 19, 2026
For: [Top 50](https://lcedit.com/top50)

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/6ef0b709152a8a0b03830a266dbc234263cdd75e>

### Fixes
- The "Cancel Adding Fire Icon" and "Cancel Adding Difference Effect" buttons didn't change back to "Add Fire Icon" and "Add Difference Effect" after a fire icon or difference effect gets added.

## 7.8.4 - August 18, 2026
For: [Top 50](https://lcedit.com/top50), [Akshatmittal](https://lcedit.com/akshatmittal), [SocialBlade](https://lcedit.com/socialblade)

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/c81f61dd931548ed9eeb7e9f4b35246ab153faba>

### Changes (all three)
- The partial import prompt has been changed to a confirmation, and the message has also been changed to try to make it less confusing (because people were confused about it)

### Changes (SocialBlade & Akshatmittal)
- Added OBS browser mode to SocialBlade & Akshatmittal counters. For a tutorial, see [this article](https://github.com/livecountsedit/livecountsedit.github.io/wiki/OBS-Browser-Tutorial).

## 7.8.3 - August 17, 2026
For: Top 50 <https://lcedit.com/top50>

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/ec31004505b2201591eff867e4578d96909d8757>

### Fixes
- The text "Check the boxes to enable API updates for the corresponding data." didn't have its color adjusted to the background color.
- Animated card changes options would show "Saved!" like you saved in the browser.
- (Technical) Version last opened in save files not updating

### Changes
- Added OBS browser mode on Top 50, allowing you to use Top 50 in OBS browser sources. For a tutorial, see [this article](https://github.com/livecountsedit/livecountsedit.github.io/wiki/OBS-Browser-Tutorial).
- Imports for files now look for `.json` and `.txt` files by default.

## 7.8.2 - August 16, 2026
For: Top 50 <https://lcedit.com/top50>

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/834e16e212e45d7cec498e1a3f155f56c24a1fb8>

### Fixes
- Connecting to Nightbot not working (undefined API code)
- Can't partially import from SocialBlade/Akshatmittal with no counter into Top 50
- [Hotfix 1](https://github.com/livecountsedit/livecountsedit.github.io/commit/0dca7d29281902befb22f89b8d8aa3e2253544e3) - Partially importing a save without channels would clear channels even if '2' is typed in the prompt

### Changes
- Added partial imports/exports to Top 50. Choose what data to import/export instead of needing to include everything.
- Removed public and private saves on Top 50 because this is now handled by partial imports (warning shows up if trying to export data with UUID, API settings, etc)
- Import/export buttons are now in the new "Import & Export Data" tab
- As a result of the counter unification process, the default save file name is now `export.json` instead of `data.json`

## 7.8.1 - August 16, 2026
For: Top 50 <https://lcedit.com/top50>

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/8989fed134844b0815bb23beb4be3323e838c417>

### Fix
- When selecting a mixerno.space preset for API updates, the API interval would be divided by 1,000.

## 7.8 - August 14, 2026
For: Top 50 <https://lcedit.com/top50>, Akshatmittal <https://lcedit.com/akshatmittal>, SocialBlade <https://lcedit.com/socialblade>

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/bd13b55b6b3bcc88b1778ee70a93af53d04be52d>

This is a unification update that unifies the SocialBlade & Akshatmittal counters, along with partial unification with Top 50. Saves have been introduced to the SocialBlade & Akshatmittal counters and their saves are all compatible with each other.

### Fixes - Top 50
- Min/max gains were not working correctly with decimal gains
- The placeholder for API update body was giving the wrong idea (formatted incorrectly)
- When using a mixerno.space preset, the interval got reset to the default 10, the headers/body became a string instead of an object, and the list of channels to fetch got cleared.
- On the initial save created when the page is loaded, changing settings would also change the default settings due to using shallow copy instead of deep copy.
- Updating the animated card options causes an alert box saying ‘Saved!’ to show up.
- Top 50 would take 1 update interval to start updating instead of starting immediately. This was very noticeable on saves that use a longer update interval.
- Cards with custom backgrounds kept their background when replaced by a counter with no custom background.

### Changes - Top 50
- No more 5 MB limit! This is because this update switches to using IndexedDB for saves instead of the incredibly limited localStorage. You may be prompted to download a backup save file just in case. Additionally, to ensure persistent data storage, you may need to grant permission to the site to store data, you can trigger this by manually pressing the “Save (in browser)” button. Works on Socialblade & Akshatmittal too. Note: it is still recommended that you use URLs for files instead of just uploading them.

### Fixes - Socialblade & Akshatmittal
- API Status Indicator gets reset to white text instead of black text when API updates are disabled.

### Changes - Socialblade & Akshatmittal
- Added advanced options & saves.
- Added the ability to pause, reset, refresh count, and enable Streamer Mode.
- Added partial exports/imports to saves.
- Added overestimation leeway for API updates. Only works if “Force Updates” is turned off (so you’re making your own estimations). The way this works is, for example, your estimated count reaches 101M but the API count is still at 100M. The estimation leeway gives the % to drop back down by. For 10%, it will drop to 100.9M. For 20%, it will drop to 100.8M, etc.
- Added mixero.space API presets

### Fixes - Socialblade theme
- Settings menu was slightly shorter than window height
- Stuff in the SocialBlade navigation bar wasn’t visible
- Non-functional buttons were leading back to the main page
- Uploading a non-square image stretches the avatar box
- The box with the plus sign under the avatar was ever so slightly too wide
- Avatar alt text would distort the counter layout if the avatar failed to load
- Gains would not work if the update interval hasn’t been changed
- Fixes the platform icon being elevated way up whenever the browser window is flatter.
- The chart was still showing “Subscribers” even when the counter type wasn’t YouTube.
- Decorative buttons were linking to the main page instead of doing nothing.

### Changes - Socialblade theme
- The ‘This page updates every second’ now changes according to the update interval
- Added the ability to toggle the SocialBlade logo and footer.
- Added the ability to use the “Enter YouTube Username” box to input a count outside the menu.
- Added a button to clear the chart.
- Added a link to the Discord server in the menu.
- Got rid of thousands of lines of unnecessary CSS copied from the original SocialBlade site.

### Changes - Akshatmittal theme
- As a result of counter unification, the default username is now ‘User’ instead of ‘Akshat Mittal’
- Added API updates for banner, view count, and video count.
- Removed extra links to Akshatmittal’s social media and the original site - those buttons are now decorative.
- Added the ability to use the search bar to input a count outside the menu.
- Added toggles for social media buttons and the featured users section on the sidebar.

## 7.7.6 - August 1, 2026
For: Top 50 <https://lcedit.com/top50>

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/4138662df975a6233a200cf2cb92cf2009747888>

### Fix
- Editing channels that are not on-screen didn't work.

## 7.7.5 - July 31, 2026
For: Top 50 <https://lcedit.com/top50>

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/21c3cdecdd0c7ece9c331928451d3e8267cc67c6>

### Fixes
- When the mean gain is set but the standard deviation is not, the actual counters use min/max gains but the calculations for gains and passing times use mean gains, leading to inaccurate estimates.
- Mean/standard deviation gains were not working when either the mean or standard deviation is 0.
- Editing channels with mean/standard deviation gains was not working correctly.
- Fire icon borders and difference effects were not disappearing when channels are deleted.

## 7.7.4 - July 31, 2026
For: Top 50 <https://lcedit.com/top50>

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/a35c5ef97eedd6bb9ddc00cb756d75c74b06a89e>

### Fixes
- Counters would wrap when the digits overflowed, leading to stretched fire icons. Counters now clip into the side instead.
- Odometers would shift slightly when animating.
- The odometer position was slightly lower than it used to be.
- The counter alignment option wasn't working.

## 7.7.3 - July 31, 2026
For: Top 50 <https://lcedit.com/top50>

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/e528be713a03d6f3cd71a61511f40c3608178730>

### Fixes
- The counter font weight would get reset to regular after the odometer animation.
- The font size didn't apply to the counter on header users.

## 7.7.2 - July 30, 2026
For: Top 50 <https://lcedit.com/top50>  (with a minimal change to the [Livecountsedit](https://lcedit.com/livecountsedit/) and [Livecounts.net](https://lcedit.com/livecountsnet/) counters)

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/eea75d00ef4f9c73c865c65a609d5ba695bea967>

### Fixes
**Top 50**
- Card background color turns black when editing a channel while paused
- Names on the right are not right aligned in header/footer battles when alignment is on
- Header/footer battles still say “Leave blank for closest battle” in user ID fields
- Odometer colors were not working correctly in header/footer battles
- Differences were using odometer colors
- [Hotfix 1](https://github.com/livecountsedit/livecountsedit.github.io/commit/8fefc822996d907d8302901165caf99e8b49382b): Comma decimal points not applying to abbreviated differences

**Livecountsedit & Livecounts.net**
- Fixes a typo in the odometer animation types on the Livecountsedit and Livecounts.net counters.

### Changes
- The odometer animation can now be customized: options are default, YT Studio, counting, and minimal. There is also an option to reverse the direction of the odometer animation.
- Added an option to customize the number format: options are comma separators (123,456); dot seperators (123.456); space separators (123 456); apostrophe separators (123'456); Indian number formatting (1,23,456); and no separator (123456). For some formats there is also a choice for whether to use a period or a comma as a decimal point (used for formatting abbreviated differences + in the estimated gain text in the add/edit channel menus).
- Technical: UUIDs are now generated with a cryptographically secure RNG.

## 7.7.1 - July 29, 2026

For: Top 50 <https://lcedit.com/top50>

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/50db1404d80bffad830d67a33b6e794eb17e520e>

### Fixes
- The "Add" button for differences was on the same line as the dropdown for the "Show difference when" option when adding a difference effect.

### Changes
- The text on the "Add Fire Icon" and "Add Difference Effect" button now changes to "Cancel Adding Fire Icon" and "Cancel Adding Difference Effect" when the new effect menu shows up to reduce confusion.


## 7.7 - July 29, 2026
Happy 7th anniversary of Livecountsedit! Thanks to the Livecountsedit Discord community for all of your suggestions!

For: Top 50 <https://lcedit.com/top50>

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/7ebebbbf8db06b0d94ae1b7632b5cb63adc3f165>

### Fixes
- The labels on fire icon settings were always white regardless of the background color.
- The message for when a fire icon has a duplicated name says “fire emoji” instead of “fire icon.”
- Fire icons can be edited to have no name or threshold.
- Switching from Top 1 to either Top 10 or Top 100 doesn’t reset the card sizes.
- Rank styling options for each fire icon would flood search results.
- The text on the button for toggling Streamer Mode wouldn’t update when pressed.
- Header/footer sections named “undefined” or with empty names would be silently filtered out without an error. This update also fixes it so that “undefined” is a valid name for a section.
- Header/footer section names had an HTML embedding exploit. Angle brackets, single and double quotes, backslashes, and ampersands are banned in section names for now to prevent issues. If your section name has invalid characters, it gets replaced with a randomly generated ID upon loading.
- Header/footer sections with duplicate names could be created
- Channels with duplicate IDs could be created.
- Excessive margins on both the main container and in ranks. You may need to adjust the margins for your fire icons accordingly.
- Odometer class names were perpetually gaining extra spaces.
- Fire icons weren’t immediately showing/disappearing when toggling.
- Changing the image size on header/footer users didn’t work.
- Users and battles on headers wouldn’t update immediately when the header is saved, but instead took 1 update interval to get started.
- Fire icons were always square unless using the MDM “replace rank” option.
- The height of the name would increase whenever the name contained Chinese, Japanese, or Korean characters which had the effect of stretching the rank boxes/fire icons.
- There is now a proper gap between the rank box/fire icon and the images.
- Top 15 appeared before Top 10 in theme options.
- Ads appearing in cards in Top 50 (fixed by removing ads).
- Battle containers were 80% of the width that they were supposed to be
- Updating the image of the user on the right in header/footer battles depended on the existence of the one on the left.
- The border on fire icons remains even when no fire effect is applied to the channel.
- Name width limit applied to header/footer users and battles as well.
- Users were sorted based on exact internal count rather than the displayed count.
- Creating, moving, or deleting header sections didn’t save header settings even though the header itself got updated.
- When colors are adjusted based on background color, it would affect header and footer items as well.
- Charts were using the exact internal count instead of the displayed count.

### Changes
- Added the ability to have multiple difference effects with different thresholds.
- Differences now have a time threshold option.
- Differences can now be center and right aligned.
- Font weights can now be customized for each fire icon.
- Streamer Mode automatically enables when Nightbot is connected.
- The boxes blocking content when Streamer Mode is on now change color when hovered or clicked on.
- The setting for offline gains is now under Technical Settings.
- Advanced header option sections now say “click to toggle” to make it more obvious that there are hidden settings.
- Some header options are now conditional: e.g. User ID input box won’t show up if the type is Fastest Growing.
- Removed extra line breaks in header/footer settings.
- Added the ability to show ranks, apply fire effects, restrict considered users to a range of certain ranks, and pick the nth fastest growing/closest battle for users and battles in headers/footers.
- Removed ads in Top 50 (this change currently only applies to Top 50 for now).
- Added a toggle for the channel editor to either show the exact internal count (with decimals) or show the displayed count.
- Using odometer colors is now off by default for header users and battles. This is due to the default background color and odometer colors both being black by default.
- Added an option to toggle the use of odometer gain and lose colors
- The option for aligning counters to sides for header battles is now enabled by default.
- Default height for header battles and users is now 60 instead of 20.
- When round avatars are disabled for header battles and users, the background also gets unrounded.
- Added fastest closing type for header/footer battles.
- Added an option to set the maximum number of chart values to any number between 2 and 50.
- Showing charts is now disabled on Top 50 by default. This helps prevent old saves from before charts were added from lagging when loaded.
- Header battles now sort by count to determine the closest gap even when channels are not sorted by count.
- Technical: fix up a lot of bad code
- Technical: `settingsEnabled` value (from before the menu update) now gets deleted upon loading

## 7.6.4 - July 25, 2026
For: Top 50 <https://lcedit.com/top50>

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/3ed2c98dd96f2ec1ba6499d3146e939b69d9b6e7>

### Fixes
- HTML embedding exploit in header/footer text.
- Importing a save file where the counters don't have IDs would break things.
- Some settings were not showing up in search results.
- The installed script list would not update on install.
- Paused saves would immediately resume upon reloading.

### Changes
- Added $abbhourly and $abbcount variables in headers - These give the abbreviated the hourly gain and the current counter value respectively, just like in the header of MDM's livestream. e.g. 1,234 subscribers per hour -> 1.23K subscribers per hour.
- Added Streamer Mode - This will hide FYSC commands and certain API settings to prevent them from being exposed accidentally on livestreams.
- The custom command maker will now copy the generated command to your clipboard instead of displaying the result in the alert.
- When inputting gain values, the hourly gain estimate and standard deviation are now shown in a line of text below.
- To prevent the console from being spammed, console messages no longer show unless Debug Mode under Technical Settings is enabled.
- Added a "Run Code Snippet" button under the Add-ons section. This allows for code execution without having to open the browser console, and it works on mobile too. ⚠️ **Only use this if you know what you're doing or when a Livecountsedit developer asks you to run something for troubleshooting purposes. If you paste in untrusted code, anything that happens is 100% on YOU!**
- When no add-ons are installed, the add-ons list says "Installed: none" instead of leaving a blank list of "Installed: "

## 7.6.3 - July 23, 2026
For: Top 50 <https://lcedit.com/top50>

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/9bc93ee98a76983d24432ded562d0f85c7b9736a>

### Fixes
- The fastest channel in the header was displaying the slowest one instead due to the sort order being backwards.

## 7.6.2 - June 28, 2026
For: Top 50 <https://lcedit.com/top50>

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/e1851ee2042118a864ef461786cd3cba761cc109>

### Fixes
- Fixes the difference image being stretched to a square. The difference size in the settings now refers to the height of the image and the width is set accordingly.

## 7.6.1 - June 21, 2026
For: Top 50 <https://lcedit.com/top50>

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/ce86d5ef75d31e6df525e73d95a94d3721df0826>
### Changes
- Added a button to delete all channels.
- Added a setting to show the difference depending on the relative rates of the two channels (always, top faster, bottom faster). Set gain uses the actual gain setting, while observed gain looks at recent count updates, based on the "calculate gain rate as average of" setting.

### Fixes
- Charts not being cleared when a channel is deleted.

## 7.6 - June 10, 2026
For: Top 50 <https://lcedit.com/top50>

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/50e90f3ce945acaa8c929587c548a61c173b24f3>
### Changes
- New and improved menu (tabs instead of the old ugly mess of settings).
- Added a search tab to help find settings.
- Changed the casing on options to keep things consistent: Setting tabs use title case (capitalized like titles), while options use sentence case.
- Scripts renamed to Add-ons.
- Add/Edit User has been combined into one tab.
- Design Settings split into Design Settings and Styling.
- Custom CSS setting moved under Styling.
- The buttons for changing the order, saving, and deleting fires now use icons instead of text to make it more compact.
- The settings now use the solid background color even if a background image is set, this prevents the menu text from blending in.
- Empty slots are now blank instead of showing "Loading..." to reduce confusion.
### Fixes
- Extra commas appearing in the list of installed add-ons.
- Charts not appearing when channels are first added.
- Charts not showing in the correct card.
- Issues with text input boxes bleeding out of the container they are in.
- Fixed issue of not being able to remove the background image.
- Changing fonts were laggy due to it trying to update with every single key you press.
- Animated card duration showed milliseconds instead of seconds.
- Links stayed a dark blue even when the background is dark

## 7.5.4 - March 31, 2026
For: Top 50 <https://lcedit.com/top50>

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/954a2648b04b264ff4adb219906037d91768eff3>

⚠️ **WARNING: This was an __April Fools joke__.**
### Changes
- Adds a "Remove Feature" button that allows you to select an input box from the settings and have it disappear.

### Fixes
[Hotfix 1](https://github.com/livecountsedit/livecountsedit.github.io/commit/b44a37ef222a1b8304e54a8bc01129b1bffce44f): Revert April Fool's joke


## 7.5.3 - March 23, 2026
For: Top 50 <https://lcedit.com/top50>

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/0c7016d09f93a627a54b7ed72afca7f4adc7e2b3>
### Changes
- Added debug messages in the console for saving
### Fixes
- Autosave not working

## 7.5.2 - February 6, 2026
For: Top 50 <https://lcedit.com/top50>

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/ba68ccb76dcc1b4407515172bef35a92432fe70e>
### Fixes
- API updates not working
- Technical: A programming pet peeve in the code

## 7.5.1 - January 28, 2026
For: Top 50 <https://lcedit.com/top50>

Commits: <https://github.com/livecountsedit/livecountsedit.github.io/commit/c7db5ed5f78680cf5930e75e7cff39dd946aa07d> and <https://github.com/livecountsedit/livecountsedit.github.io/commit/be497cc505f3d84697f4a84dd7c66417687788e8>
### Fixes
- A critical mistake + typo that broke everything

## 7.5 - January 27, 2026
For: Top 50 <https://lcedit.com/top50>

Commits: <https://github.com/livecountsedit/livecountsedit.github.io/commit/dafaff7fa21485c55741e95c27c06ff55ce757a2> & <https://github.com/livecountsedit/livecountsedit.github.io/commit/c81a353bc832acc6ad7aee8d5c06639b7b760fc1> (caching bypass)

### Changes
- Added background images to the top 50 counter.
- Added an option to enable line graphs on the top 50 counter.
- Added a way to add a footer to the top 50 counter.
- Added the ability to use custom CSS in the top 50 counter.
- Added an easy way to import and load scripts into the top 50 counter.
- Added a way to change the font weight for fire icons.
- Added a way to see your growth in the top 50 using NightBot.
- Added options to remove the thumbnail/likes.dislikes/comments from the default lcedit video counter.
- Added a display preset for the top 15 counters in the top 50 counter.
- Added a way to see only 1 channel in the top 50 counter.

- Changed how the header setting's text works. Basically, it uses variables now instead of the old method.
- Changed how some of the css works accross the top 50 counter's settings.
- Began organizing the top 50 counter's javascript files so they aren't in one giant 4,000 line file.
- Added API settings to every single remaining channel counter!
- Removed the BETA version of animated card changes.


## 7.4.4 - June 14, 2025
For: Top 50 <https://lcedit.com/top50>

Commits: <https://github.com/livecountsedit/livecountsedit.github.io/commit/ec32735ab646f23950b2152a4548f72b72304890> & <https://github.com/livecountsedit/livecountsedit.github.io/commit/78eff3c2032db8906f342ca5e279c5e573649650> (caching bypass)

### Fix
- Fixed a bug which made it impossible to edit a channel who wasn't displayed.

### Changes
- Added a way to import only the channels of a specific save.
- Added "top" and "bottom" buttons to fire settings.
- Fixed/added back animated card switches.
- Added a way to resize the main card container.

## 7.4.3 - June 4, 2025
Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/70b785d35ec909a5cf2a05daaad5c8c259b59c88>

### Fix
- This is a technical update: The MIME file type of all save files is now `text/plain` instead of `text/json`. This hopefully helps get around [this Discord bug](https://www.reddit.com/r/discordapp/comments/11jgnol/discord_isnt_uploading_my_json_files_properly/) that people were experiencing on Android. This update applies to all versions of Livecountsedit that use save files.

## 7.4.2 - May 12, 2025
Link: <https://lcedit.com/top50>

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/e948d3799da74f35d7c0179b1551189215c02d55>

### Fix
- Counters being aligned incorrectly after the first update interval
- [Hotfix 1](https://github.com/livecountsedit/livecountsedit.github.io/commit/fada0bbf4ed3ef89ac30cf94c1be4905c5c09973): Fire icons were slightly off after the update

## 7.4.1 - May 11, 2025
Link: <https://lcedit.com/top50>

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/6976a784504c9cf6e1551543480b02f8c0132b92>

### Changes
- Added custom horizontal margin for fire icons
- Added font weight customization for header
- Added the ability to change the color for header battles and users
- Added the ability to align counters to the side for header battles (i.e. left counter aligns to the left, difference is centered, right counter is aligns to the right)
- Header battles and users can now have round avatars independent of the main counters
- Added the ability to disable odometer color transition effects on the header battle/user counters
- Gain rate average of X option is now saved with a button, so no need to pause when changing this anymore

### Fixes
- Header settings were not working
- Header battle causes errors when there are fewer than two channels
- Determining the fastest channel was still based on the last internal gain
- Line break missing between some options
- Header battle difference was affected by odometer color transitions
- The "Difference" text in header battles was affected by name width
- Image and fire not being removed when a channel is deleted
- Cards remaining selected after deleting
- Default update interval for headers was 0 instead of 2 seconds
- Header channels for users and battles were staying even after the channel was deleted
- "undefined" showing up in fire margin options if left blank
- Numbers with decimals were not working for fire icon thresholds
- The gain/lose background was still based on the internal count and would show even if the displayed count didn't change

## 7.4 - May 10, 2025
Link: <https://lcedit.com/top50>

Commit: 
- <https://github.com/livecountsedit/livecountsedit.github.io/commit/9693508a61c271e0fcfd69e102f0018959024638>

### Changes
- Added the ability to change the font, and any font from Google Fonts can be imported (Design Settings)
   - The font for the header and main body can be customized separately (Design Settings)
- Added the ability to change the font weight (boldness) of counters (Design Settings)
- Differences can now be abbreviated (e.g. 1.23K instead of 1,234) (Difference Settings)
- Added the "battle line" to make viewing the difference easier if it is positioned between two boxes (Difference Settings)
- The position of the rank can now be customized for each fire icon (Fire Settings)
- Fire icons can be updated every few update intervals instead of every update interval (Fire Settings)
- Counters can now be aligned to the center or right of the box (Design Settings)
- Gains are now based on displayed counts instead of internal counts
- Gains can now be based on an average of a few gains (Technical Settings)
   - ⚠️ Just remember to **PAUSE** before changing otherwise you could lose gain data (e.g. if it was 10 but you want to change it to 15, so you delete the 0, it becomes 1 and updates immediately to remove all your gain data)
   - ⚠️ Gain data is **NOT** saved upon reloading or in save files.
- Gain data can be cleared (Technical Settings)
- Resized some input boxes

Thanks to the members of [Livecountsedit Discord](http://lcedit.com/about/discord) for suggestions!

### Fixes
- Sizing and positioning bugs with differences
   - ⚠️ **You may need to reposition the differences in old save files now.**
- Leading zeros in ranks were not working correctly (e.g. they were showing even when disabled)
- The default difference image was still the old link to the MDM lightning image, even though it no longer exists
- Input boxes for user ID in header settings showing "undefined"
- There was too little contrast between the buttons for enabled setting sections and hidden ones
- Differences were showing for blank slots
- The API update interval option wasn't labeled
- Differences were being affected by odometer color transitions
- [Hotfix 1](https://github.com/livecountsedit/livecountsedit.github.io/commit/cb78e4f0ae4f971fa08c66dd37573227026d727c): Differences were still showing after being disabled
- [Hotfix 2](https://github.com/livecountsedit/livecountsedit.github.io/commit/6ffb429fd63df8a999939cccc969dd4f8769f34f): Fire icon margin top not working
- [Hotfix 3](https://github.com/livecountsedit/livecountsedit.github.io/commit/a839cc3c5a6f68c68e4c2ee6bb1e36e5fc5aa1a9): When fire icons take more than 1 update interval to update, the margin top for the later update intervals would be reverted

If you find any bugs, please report it in the [Livecountsedit Discord](http://lcedit.com/about/discord).

## 7.3.10 - May 7, 2025
Link: <https://lcedit.com/top50>

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/d7ed8df07752e7bce2468f16db760dcd9dcd1519>

### Fixes
- Fixed errors for battle and user header items

## 7.3.9 - April 18, 2025
Link: <https://lcedit.com/top50>

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/adcaba920d27fc34693ba5fbbec5313803a0615a>

### Fixes
- Fixed forced updating for API counts

## 7.4.1 (preview) - April 1, 2025
Link: <http://lcedit.com/top50/7.4.1>

Commit: [https://github.com/livecountsedit/livecountsedit.github.io/commit/5c80f03acf9aa612e1d26cf95811446b385b2dd5>](https://randomperson3465.github.io/roll)

⚠️ **WARNING: This was an __April Fools joke__ and NOT an actual update.**

### Changes
This is a preview of a revamped version of Top 50 that RandomPerson3465 has been working on.
- Cleaner, more intuitive menu
- Animated cards
- option to show YouTube award badges on cards
- Currently does not support fire icons, headers, differences, API, or FYSC, but has most of the features in the original top 50
- Numerous bugs probably, including an issue where sometimes the entire thing fails to load and becomes a blank screen. Feel free to report bugs in our [Discord server](http://lcedit.com/about/discord).

## 7.3.8 - March 15, 2025
Link: <https://lcedit.com/top50>

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/9c6882f24e140fe3b4b21f6480c8cb1bfb217cc9>

### Fix
- This (hopefully) fixes an incorrect array index in the code involving audit settings that was causing issues.

## 7.3.7 - March 13, 2025
Link: <https://lcedit.com/top50>

Commits: <https://github.com/livecountsedit/livecountsedit.github.io/commit/8dfde44d80774a497caeacb1929eb836e7c5bd60>
<https://github.com/livecountsedit/livecountsedit.github.io/commit/023e4411c6689673f27c3637e60dbf4ec87639e4>

### Fixes
- This hopefully fixes a bug with Top 50 automatically putting the default background color as the card color instead of leaving it blank. This becomes an issue whenever you want to change the default card color. Old save files still have the background color Top 50 automatically put, so to remove all card colors, paste these two lines of code in the browser console (Ctrl + Shift + J):
```js
for (i = 0; i < data.data.length; i++)
    data.data[i].bg = '';
```
- Hovering over a rank with fire icons enabled causes its background to turn dark grey

## 7.3.6 - March 10, 2025
Link: <https://lcedit.com/top50>

Commits: <https://github.com/livecountsedit/livecountsedit.github.io/commit/21a9c5092d771ed0e33ddc94fec3af0df5e6aec0> <https://github.com/livecountsedit/livecountsedit.github.io/commit/95b33a0ceb80a9b122357475b984c9f3b2a78125>

### Changes
- Removed button to import MDM fires
- Increased height of fire list

### Fixes
- Fixed decimals existing on channel header settings.

## 7.3.5 - February 25, 2025
Link: <https://lcedit.com/top50>

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/2c7af397694f28af03fed4c04ac5dd1bbc6b879b>

### Fixes
- Hopefully fixes an issue with offline gains

## 7.3.4 - February 24, 2025
Link: <https://lcedit.com/top50>

Commits: <https://github.com/livecountsedit/livecountsedit.github.io/commit/c91c3ea4aa3896a20d0adcc2d9e45c977e67654f> <https://github.com/livecountsedit/livecountsedit.github.io/commit/a4eb5f16b784be968a1691c10d2035d6435a60cd> <https://github.com/livecountsedit/livecountsedit.github.io/commit/0100b79d9759ad920446214f4157020a5438252f> <https://github.com/livecountsedit/livecountsedit.github.io/commit/d48524807fb25f4e4aabd5a0a18d30448c0f0599> <https://github.com/livecountsedit/livecountsedit.github.io/commit/3c17737fbfa5c6212b1b02d2af40d9b6351394ca> <https://github.com/livecountsedit/livecountsedit.github.io/commit/3a35f79f0c73ed5ed92a9199cbc7edde321b5725> <https://github.com/livecountsedit/livecountsedit.github.io/commit/d860bbf6af8deacf9d371d1544aa450f2ee86ea8> <https://github.com/livecountsedit/livecountsedit.github.io/commit/57516968574fdd18775c3bc3fa796a83618f245e>

### Changes
- Changed some styles with header settings
- Added a font style changer to battle/user text
- Added an order changer for top settings
- Added gaps as a display mode for text
- Added a way to specify the channels in a text

### Fixes
- Fixed items having a default parent
- Fixed the interval of text/battle/user updates
- Fixed counters having decimals
- Fixed gains not displaying properly
- Fixed user avatars not loading
- Fixed ranks not being vertically centered

## 7.3.3 - February 23, 2025
Link: <https://lcedit.com/top50>

Commits: <https://github.com/livecountsedit/livecountsedit.github.io/commit/0fba2c166800347af95026bfdc8649f7a935d8c9> <https://github.com/livecountsedit/livecountsedit.github.io/commit/6fff9ed05f595d831a7ae3e2228f4e514cd88d07> <https://github.com/livecountsedit/livecountsedit.github.io/commit/53807f74aa3ccc0da254536baa076f499998a406>

### Changes
- Added a way to use a gradient as the background color.
- Moved the location of rank width.
- Added header settings (user, battle, text).
- Added a max text width feature.
- Added consistent(ish) gain rates to the fysc streamer.
- Changed how settings are displayed (better organized).
- Slightly changed the UI.
- Removed the hide setting keycode button.

### Fixes
- Fixed inputs having messed up steps.
- Fixed API presets not working.
- Made the odometer animation much more smooth.
- Fixed the width/height of cards breaking with a theme change.
- Fixed rank text not be centered horizontally.
- Fixed theme changes not working.

## 7.3.2 - February 19, 2025
Link: <https://lcedit.com/top50>

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/28fb03943aa60b9104f09d87bb0f31d7e5d40419>

### Changes
- Made offline gains "realistic" (offline gains will have a realistic amount of variability instead of always just multiplying the average rate by the the time offline)

### Fixes
- Fixed offline gains when using mean and standard deviation for gain

## 7.3.1 - February 6, 2025
Link: <https://lcedit.com/top50>

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/3711747d82ca4a84cd60d1996e571462513e9f16>

### Changes
- Added a threshold option to the differences so they don't always appear
- Added custom card styling
- Added Google Ads to pages

### Fixes
- Fixed inputs not having types (like numbers)
- Fixed difference placing
- Fixed fires not going away when none meet the threshold
- Fixed themes not switching

## 7.3 - February 5, 2025
Link: <https://lcedit.com/top50>

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/c44a8c85c4f01c6ab19f710a23a02487eab23b07>

### Changes
- Updated the animated top 10 sort (still in beta)
- Changed how subgaps work
    - Allowed sub gaps to be moved
    - Allowed images to be added as well as shaken
    - Allowed the color of sub gaps to be altered
- Added presets for "top 200"
- Added a method to merge old and outdated saves into new current ones
- Added a way to alter rank sizes
- Added a way to alter the spacing around the cards
- Added a method to set a card's background color when adding or editing it
- Added a way for card's background colors to change based on if they gain or lose subscribers
- Added "force updates" for API updates which now allowed you to directly use live estimations within your top lists
- Added MDM style fire icons (on the left side of a card)
    - Fire icons can now be edited
    - Fire icons now use their own priority which can also now be altered
    - Added "methods" to fire icons which allow you to pick how the threshold is met (<=, ==, >=, !=)
    - Added "hourly" as a method for meeting the new thresholds
    - Added a button to import MDM's fire icons
- Added a confirmation when importing a save file

### Fixes
- Fixed any issue which caused lag when a user attempted to edit a channel with an uploaded avatar
- Fixed vertical centering on ranks not working
- Fixed an issue with audits and the way they were assigned
- Fixed importing API updates (from Mixerno) (est/abb)
- Fixed NightBot !subs command not working
- Removed scaling and border radius from fire icons.
- Removed multiple fastest channels (fires replace it)
- Removed Popup Menus

## 7.2.5 - November 20, 2024
Link: <https://lcedit.com/top50>

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/5dc8f87d0cc090b53b8cf34a418fa97778a76ddd>

### Fixes
- Fixed fire emojis displaying all that fit threshold instead of the largest.

## 7.2.4 - September 17, 2024
Link: <https://lcedit.com/top50>

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/b43ac391a39d4284dab9fe8ba57c03453fa5d016>

### Fixes
- Fixed fire emojis not reflecting the selected type.

## 7.2.3 - September 17, 2024
Link: <https://lcedit.com/top50>

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/2f0ce5f8b8340bbca513ac7b22dbe313b8137128>

### Fixes
- Fixed the fire icons not working when the name includes a number.

## 7.2.2 - September 15, 2024
Link: <https://lcedit.com/top50>

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/9d10d63f1d16560209b3403b63683c36755cc5d7>

### Fixes
- Fixed fire icons being vulnerable to HTML injection

## 7.2.1 - September 15, 2024
Link: <https://lcedit.com/top50>

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/db8afa101a9bf353595c94b6520f360c3da54a6d>

### Changes
- Due to there being numerous issues with fire icons, the fire icons section is now marked with "BETA"

### Fixes
- Fixes critical issue with counter not working when using an old save that didn't include fire icon options
- [Additional Patch](https://github.com/livecountsedit/livecountsedit.github.io/commit/bb82014e9cdec5dd217345f7b33dcf02383b2479): Fire icons vulnerable to HTML injection
- [Additional Patch 2](https://github.com/livecountsedit/livecountsedit.github.io/commit/51e129cd81c1ff2d184858ece846045a84f07c63): The "include" part of fire icons still vulnerable to HTML injection
- Technical: Livecounts.net theme's old index.js file was accidentally brought back

## 7.2 - September 15, 2024
Link: <https://lcedit.com/top50>

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/ace6e42ab0fc3fc1b5e622098a6659006e036ed8>

### Changes
- Added Fire Icons to the Top 50 (due to very popular request)
    - This will show a fire icon next to the any channels that meet the threshold set in the settings
    - The fire icon has many customization options, including the ability to change the icon itself

## 7.1.7 - September 15, 2024
Link: <https://lcedit.com/top50>

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/0ed2c01c64032e5005f85ac0d3b6ba52e2dc555b>

### Fixes
- Fixes an issue with the quick select where it wouldn't work if the channel id had an "_" in it

## 7.1.6 - September 7, 2024
Link: <https://lcedit.com/top50>

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/4adabea896fc6117c895bcd5f05d243cd78e97ae>

### Changes
- Added a "Vertically Center Ranks" option.

### Fixes
- Sub gaps would be enabled by default when importing a save (most likely a save from pre-6.10) that doesn't have the show differences option in it, when it should be disabled by default
- Technical: removed an unused (and misspelled, lol) key called "visulization". It won't be deleted if you import any old saves, it just won't be there in new saves.

## 7.1.5 - September 6, 2024
Link: <https://lcedit.com/livecountsnet>, <https://lcedit.com/livecountsedit>

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/97ab0dac950de46a534f8c83ba4d39ea9662e3dc>

### Changes
- An error now shows up when trying to save an invalid custom distribution

### Fixes
- The gain type and font type did not update the form correctly when directly importing from a save
- The save version of a save was stuck on whatever version the save was created in
- Custom rates: putting a symbol or additional characters after the weight (e.g. "1,2,5%") would work for regular gains but not for offline gains
- The "count" input box could be auto filled in with decimals when directly importing a save

## 7.1.4 - September 2, 2024
Link: <https://lcedit.com/livecountsnet>

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/c64fd47c61acce9b8c051f2a1dd51e20c738f044>

### Changes
- The default maximum value for the counter is now 9,999,999,999 (which is usually the maximum that fits on one line for the livecounts.net theme)

### Fixes
- Setting the count using the box at the bottom left corner, or using the "Subscribe" button would cause the counter to gain (e.g. if the gain was 20 per update interval, setting the count to 10 would result in 30 showing up on the screen). This is now fixed.

## 7.1.3 - September 1, 2024
Link: <https://lcedit.com/livecountsedit>

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/d4c33b763bed1d54f805ad4c2205ec2cfd8efc2d>

### Changes
- A "Toggle Fullscreen" button on Livecountsedit theme
    - In fullscreen mode, the counter area takes up the entire width of the page and the background color becomes the background of the entire page.
- Added an option to toggle the chart grid and labels
- Added an option to toggle the "lcedit.com" label
- Added an option to change the color of the chart's grid, labels, and the "lcedit.com" label

### Fixes
- Background color on the Livecountsedit theme didn't fill the whole counter area
- Unchecking "Show avatar" on the Livecounts.net theme didn't hide the avatar
- Disabling the banner on the Livecountsedit theme would push the avatar too far up

## 7.1.2 - September 1, 2024
Link: <https://lcedit.com/top50>

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/4e655fad93a472b35d56d7599d5413008ce7741c>

### Changes:
- Box border radius on top 50 is now renamed to box border roundness. It ranges from 0% (completely rectangular) to 100% (pill shaped with circular ends) instead of becoming an oval at 50%. Note that box border roundness is not capped at 50%, unlike image border radius.

## 7.1.1 - August 31, 2024
Link: <https://lcedit.com/top50>

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/69e8574781627f89931dad764297e96239293834>

### Changes:
- Top 50 now has a way to change the box border radius.

## 7.1.0 - August 31, 2024
Link: <https://lcedit.com/livecountsnet>

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/76070da582dc5c30efa5038e06025e437225a13b>

### Changes:
- Livecounts.net theme now has v7 features
    - Open the menu by clicking the three bars at the bottom right (which was where the settings were in the original Livecounts.net)
    - The banner, footer, and chart features are not available in the Livecounts.net theme.
    - Note: avatar will only show if the window's aspect ratio is less than 6:5. This is how it was on the original Livecounts.net when it was still up.
- For manual updates without opening the menu, use the input box at the bottom left.
- Pressing "Subscribe!" on the Livecounts.net theme will add 1 to the count. This was a suggestion from years ago (I'm talking Livecountsedit v3 era). This can be toggled under Advanced Settings.
- There is now a warning when importing saves between different v7 counters.
### Fixes:
- The small counter (that is only visible when aspect ratio is less than 5:3) that shows how many subs until the next "goal" now works.

## 7.0.12 - August 28, 2024
Link: <https://lcedit.com/top50>

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/7fdb0d6ddc2f51afbc5e2f31475662ac68417686>

### Fix:
- The sub gap counter appeared outside of the box for horizontal top 10, 25, and 50.

## 7.0.11 - August 27, 2024
Link: <https://lcedit.com/livecountsedit>

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/cdecf0d385c7888f6c1d4f043e4b3f0078847a70>

### Fix:
- Banner option was missing

## 7.0.10 - August 25, 2024
Link: <https://lcedit.com/livecountsedit>

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/c1ec18e6a82ccfb84d464e4a80a4feaf02c860cb>

### Changes
- Number format option: This changes what is used as a thousands separator (comma, dot, space, or none)
- Reverse animation option: If enabled, the counter will animate downward when going up and animate upward when going down.
- Added a "minimal" animation type: This makes the odometer transition directly to the final digit without that ribbon of digits in between.
### Fixes
- Font weight got removed when counter gained
- Technical: Fixed an issue with odometer class names gaining a redundant space every time it updates
- Possible HTML injection issue with custom fonts
- The "count" input box could be auto filled in with decimals when loading a save

## 7.0.9 - August 24, 2024
Link: <https://lcedit.com/livecountsedit>

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/4a431dc59ae12e884ee7450d33c258a40fd4de66>

### Changes
- Adds fonts to the Livecountsedit counter. The settings for fonts can be found in the "Styles" tab.
- Seven options for fonts: Default, Serif, Sans Serif, Monospace, and Math use the fonts as defined in your browser. Custom (System) tries to use the custom font defined in the "Font" box, assuming the font is installed on your system so you can use it. Custom (Google Fonts) tries to import the specified custom font from [Google Fonts](https://fonts.google.com/) and then use it. Note that if a font doesn't exist, your browser will automatically use the default font.
- Font weight: Change how bolded the counter is. This only affects the number of the counter and not the title, footer, etc. Note that not all font weights are supported on all fonts.

### Fixes
- The font for the options menu is now Lato, which didn't show up before because the import from Google Fonts was missing.

## 7.0.8 - August 24, 2024
Link: <https://lcedit.com/livecountsedit>

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/e40fef8482d11c9bf5bf18ba324fbbfa5859a355>

### Changes:
- Technical only: The menu options are now specified in a JSON file (<https://lcedit.com/livecountsedit/lcedit.json>) and then drawn on the page accordingly, instead of being included in the page's HTML file.
- There are no content changes, but if any bugs were introduced as a result of this change, please report them in the [Livecountsedit Discord server](https://lcedit.com/about/discord.html).

## 7.0.7 - August 21, 2024
Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/35fb0da168e8a34388cb7518b62e486ecc87d37d>

### Changes
- Added a "Show Chart" option in the Social Blade theme to toggle the chart on and off.
- In all Akshatmittal counters, Livecountsedit view and compare counters, Livecounts.net theme, and Social Blade theme:
    - Input boxes are filled with default values instead of being blank on load
    - "Per Every" was relabeled "Update Interval" because that's what this setting sets on these counters
    - "Sub Gain Rate In" was relabeled "Sub Gain Rate Per 1" to make it more clear what this setting does
- Added labels to options Livecounts.net theme and removed the broken "Back to Livecountsedit" link

## Fixes
- Removed the redundant https://lcedit.com/compare which used to lead to a broken version of Akshatmittal compare
- [Hotfix](https://github.com/livecountsedit/livecountsedit.github.io/commit/22e499cc11e8ad144d7ecf0eda6ce4f60ef386d7): The update interval box for the affected counters no longer have a default value in them on load. This is due to the fact that this number needs to "change" in order for settings to apply due to how these counters work right now. The absolute mess of a code for these counters will be basically completely rewritten when they receive the v7 features.
- [Additional Patch](https://github.com/livecountsedit/livecountsedit.github.io/commit/5e8b3edb2d87b869067ecbd4ab9137636525dcad): Values with decimals wouldn't be considered valid for API update interval and overestimation leeway

## 7.0.6 - August 18, 2024
Link: <https://lcedit.com/livecountsedit>

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/6e9993e294c015a7e63a104a0ae7b9c2049638b7>

### Changes
- The Livecountsedit theme now uses proper info icons instead of an info icon Unicode character, so they should no longer appear as boxes if your device's Unicode sucks.

### Fixes
- Offline gains on the Livecountsedit theme are finally fixed! It took me way too long to realize that the fix was just adding one line of code, lol


## 7.0.5 - August 17, 2024
Link: <https://lcedit.com/top50>

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/8312351a04e2263073f2a6e173a75ef97d3c4d1f>

### Changes
- Added public saves to Top 50
    - Public saves are safe to share publicly with others and in the [Livecountsedit Discord server](https://lcedit.com/about/discord.html) for when we need it to help you. Public saves remove the UUID of the save, and remove the URL, body, and headers of the API update settings. Private saves will include all of these data, so be careful not to share private saves with people you do not trust.
- The "Load Save (From Other Counter)" button is now labelled "Load Save (From YT Studio)"
- The "Prepend 0 To Ranks Less Than 100" option is now labelled "Add Leading Zeros on Ranks"
- Added a "Reset All Data" button that can be seen after scrolling down on the main page
- Added a warning and a link to [an article](https://github.com/livecountsedit/livecountsedit.github.io/wiki/Problems-with-Local-Storage) if your local storage is too large or has errors

### Fixes
- When importing data, the design of the page was redrawn incorrectly, leading to issues such as images becoming gigantic
- Resetting on Top 50 would reset data for the entire site, instead of just Top 50

## 7.0.4 - August 11, 2024
Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/f32f9cff55861c851b89653179b54ed34125ba19>

### Changes
- Added copyright/fair use disclaimers on the main page, as well as all fake counters based off websites we don't own (Livecounts.net, Social Blade, Akshatmittal, YT Studio), for good measure
- You can now change the icon on Social Blade theme: choose between YouTube, Twitch, Twitter, and none
- Added a note on the Livecountsedit counter that offline gains currently do not work
- The counter setting on YT Studio now has 0 in the text box by default
- Additionally, an old version of the YT Studio theme from before the odometer update (v6.10.5) is now available at <https://lcedit.com/studio/old>. This is for those that are experiencing the issue where the counter doesn't appear in the correct spot (known to happen on Safari)

### Fixes
- The settings menu was messily aligned on the Social Blade and YT Studio themes
- Undefined count on YT Studio
- [Additional Patch](https://github.com/livecountsedit/livecountsedit.github.io/commit/8e03e3cc6535d809fb37c9fabcdb411b2a5e2265): A .0 appears in the YT Studio graph labels when the count is below 1000

## 7.0.3 - July 4, 2024
Link: <https://lcedit.com/livecountsedit>

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/5d1d1214257997886721007a583707cd9bb84192>

### Changes
- Added an option for offline gains
    - This makes it so that when the counter updates, it gains as if it were gaining the entire time it was paused or not open. For example, if the counter was at 1,000 and was gaining at a rate of 10/min, then after the counter has been paused or closed for 30 minutes and updates, it will be at 1,300. This only takes effect if the counter has been paused or closed for at least 10 update intervals (default: 10 x 2 sec = 20 sec)
- API updates now happen after the counter gains, so you shouldn't see the count go over the range of the API count (For example, if API count is 123M, your counter should now only show numbers between 123,000,000 and 123,999,999 even if you have a really high gain)

### Fixes
- The new lines in the custom distribution got deleted after reloading
- Decimals being able to show in the count when abbreviated mode is enabled and count is less than 100

## 7.0.2 - June 23, 2024

Link: <https://lcedit.com/top50>

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/a1b2feea5a97fccf97b3c7dc5518543bb59c695e>

### Changes:
- Added two new methods for displaying updates in the top 50
    - Waterfall: This will show the updates in a waterfall style, where it updates 1 at a time accross the page
    - Random: This will show the updates in a random order
- Added a way to display the fire icon next to multiple fast channels as long as they gain more than a set threshold
- Added a way to select what icon (or text) to display for the fastest/slowest channel(s)
- Shortened the version check message

### Fixes
- Fixed a bug with selection in the top 50 counter
- Implemented a *temporary* fix for the main counter in YouTube Studio appearing too far up
- *Potentially* fixed an issue where API updates didn't work with multiple channels in the top 50 counter
- Fixed the Lato font not appearing on home page
- If you find any more issues, please report them in the [Livecountsedit Discord server](https://lcedit.com/about/discord.html).

## 7.0.1 - June 18, 2024

Link: <https://lcedit.com/livecountsedit>

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/00033ba7d0644c86f8b3100ad49a6b864b2b7558>

### Changes:
- Added YouTube API updates to Livecountsedit counter
    - This allows you to set the counter to whatever you want provided the abbreviated version matches the API. If your count doesn't match the API, it will automatically update.
    - Has a status indicator to indicate if it is working properly
    - Also has an update now button
    - Overestimation leeway: This decides what to do if your count overestimates the API (for example, you put 124M or more when YouTube's API says 123M). This amount is the percent of the way it will go back down: for example setting overestimation leeway to 10 will result in the count being 123.9M, setting to 50 will result in 123.5M, and setting to 100 will result in the count going all the way back down to 123M. Setting to 0 will result in 123,999,999. Note that the counter gains before updating on screen, so the count can still appear to go over.
- Public and private saves (public saves have the API key removed, private saves include the API key)
- Shortened the version check message
- **API update settings are saved separately from the main settings, so clicking "Save settings" will NOT update the API settings. You must click "Save API settings" to save those.**

### Fixes
- Some issues related to stuff not updating on import or update intervals not clearing
- If you find any more issues, please report them in the [Livecountsedit Discord server](https://lcedit.com/about/discord.html).

## 7.0.0 - June 18, 2024

Link: <https://lcedit.com/livecountsedit>

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/b5c3b4ce4f1494f56a71f0eebd87bc4c774d89cf>

### Changes
- This only affects the Livecountsedit individual counter (not compare, no other themes, no top 50) as of now.
- Improved the UI
- Added import and export data (currently does not support v6 save files such as those from YT Studio and Top 50, but that will change in the future)
- Added mean/standard deviation gain as well as custom distribution
- Added banner blur amount setting
- Added refresh count button
- Added advanced settings
    - Max chart values
    - Animation duration
    - Minimum and maximum count
    - Animation type
    - Update interval
    - Update probability (this will be how update intervals can be randomized)
- Pause button
- Check version button


## 6.10.5 - June 15, 2024

Link: <https://lcedit.com/studio/>

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/bb2d18e25c3ad705316e733a0ab29624f45642ac>

### Changes
- Fixed the YouTube Studio animation and added the new odometer library
    - Leading zeros no longer show during the animation if the number of digits change (as in the [MrBeast 100 million livestream](https://www.youtube.com/watch?v=er5LLR2oCmg&t=1183s)).
    - Cleaned up the code by using the new odometer
        - This also means negative numbers and numbers with more than 12 digits work now. Just know that if you go above 16 digits, the last few digits may not work correctly, and going above 21 digits can cause things to break (this is due to how floating point numbers work)
    - The new odometer library will soon be added to other counters and allow you to customize the odometer animation.

### Fixes
- Huge thanks to Weiyu for helping fix a few things on other counters!
    - Avatar on right side of compare mode on Akshatmittal was not working
    - YouTube icon was missing on SocialBlade
    - Trophy icon was missing on Akshatmittal compare

## 6.10.4 - May 12, 2024
Link: <https://lcedit.com/top50/>

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/f6632634a9b4ef362f7e0497e31d0ee7ce54f633>

### Changes
- Made the styles of top 50 more "enjoyable" (dark theme)
- Added more options for customizing the FYSC (youtube integration)
    - Adding ?returnText= or &returnText= will allow you to customize NightBot's response to a given command
    - There is now a way to view a channel's subscribers directly from the live chat using NightBot
- Started work on an animated cards option
    - This is not easy as I've learned the hard way many times...

## 6.10.3 - April 25, 2024
Link: <https://lcedit.com/akshatmittal/>

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/b545f0fed5a4a799328fbc2f0bae623403255bf7>

### Fixes
- Unblurred banner on Akshatmittal

## 6.10.2 - April 7, 2024
Link: <https://lcedit.com/top50/>

Commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/213139173bdda86dd08f42ab3df853bf0f13e027>

### Changes
- Refresh button
    -Refreshes the data of the current selected channel in the "Edit" boxes
- Note saying that counters will pause while selecting channels for popup in the alert message
- Quick select and refresh tutorial
- Quick select is now a button instead of being text

### Fixes
- Negative signs and commas still not changing color when counter moves down
- Decimal counts issue when editing a count to a decimal gain
- Decimals in abbreviated mode
- Selections not working correctly
- Quick select not updating the value of the select menu
- Select menu would become blank after deleting a channel instead of saying "Select"
- Data for the channel would remain in the edit boxes even after being deselected or deleted
- Image border color not updating, "Zero all counters" not updating if counters are paused
- Counters would gain when being zeroed

## 6.10.1 - April 7, 2024
Link: <https://lcedit.com/top50/>

Github commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/8a5f07a061f481d4c5bf7515ab2d1e59ff5f26e0>

### Fixes
- Top 50 cards with differences would be to tall to fit on screen when aspect ratio is greater than 1.6
- Top 50 cards now stay the same size regardless of whether differences are enabled, the rest of the contents just shrink
- Hotkey to hide settings would trigger when typing in textboxes
- On narrow screens, the counter would overlap with the channel name
- Comma and negative sign not changing color when odometer update colors are set
- Difference counters weren't in the same font as the regular counters

## 6.10.0 - April 6, 2024
Top 50 Update

Link: <https://lcedit.com/top50/>

Github commit: <https://github.com/livecountsedit/livecountsedit.github.io/commit/1943a4ebaa01e0f60e25d010d2af1638f0a6acfd>

### Changes
- Added differences (sub gaps) to Top 50.
    - Check the "Show Differences" option to enable.
- Added a "Zero all counters" button to Top 50.
    - This button will set all counters to zero after a confirmation.
- Added a "Show Blank Slots" option to Top 50.
    - If unchecked, only the box for the slot will appear in blank slots.
    - Blank slots are now shown with as a blank channel with a blank profile picture instead of the default profile picture and "Loading".

### Fixes
- HTML injection issues
- Fastest icon not showing up when slowest icon is enabled and the gains for all channels are tied
- Overflow pushing the counter below the image so it is no longer visible