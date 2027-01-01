![Night Mood. A sleepy black cat on a red blanket under the stars. Dark mode for Chrome.](cover.png)

<p align="center">
  <strong>Night Mood turns light pages dark.</strong><br>
  If a site already uses a dark theme, Auto leaves it alone.
</p>

<p align="center">
  <strong><a href="https://github.com/GachiStaffilakok/Night-Mood-Releases/raw/refs/heads/main/NightMood-Chrome-0.1.52.zip">Download Night Mood 0.1.52 for Chrome</a></strong><br>
  Test build · Desktop Chrome · Russian interface · ZIP, 465 KiB · <a href="NightMood-Chrome-0.1.52.zip.sha256">SHA-256</a>
</p>

<p align="center">
  <a href="#install">Install</a> ·
  <a href="#update">Update</a> ·
  <a href="#whats-new">What's new</a> ·
  <a href="#settings">Settings</a> ·
  <a href="#feedback">Report a problem</a>
</p>

## What's new

**Product names are easier to read.** On some shopping sites, Night Mood darkened the background but left the text black. It now checks the text again when the page finishes loading and when new products appear.

| Before · 0.1.51 | After · 0.1.52 |
| :---: | :---: |
| ![Black heading and almost invisible labels on dark cards](catalog-before.png) | ![The same heading and category labels in light text on the same cards](catalog-after.png) |

These are Chrome screenshots of the same test catalog. In 0.1.52, the heading and all 20 labels were readable after the page loaded in each of three runs.

- **Switch themes without reloading.** If you turn on a site's own dark mode, Auto checks the page again. A small white label on a dark map is also less likely to trigger a second dark theme.
- **Read banners and prices.** Dark headlines stay dark on light banners. A price with its own color keeps that color when the rest of the title changes.
- **Less lag after scrolling.** We tested a catalog with 600 items in Chrome on a Mac. When we slowed down the processor to simulate an older computer, the page picked up clicks sooner than in 0.1.50.
- **Fewer white flashes.** We fixed one cause of a bright flash when a page loads its colors late.
- **Clearer settings.** If Chrome saves only some of your changes, the panel shows which ones it kept.
- **Better support for editors.** Night Mood can now reach editors inside open tabs when you install it. Turning it off restores their original colors.

<details>
<summary><strong>What still needs work</strong></summary>

- Text can briefly lose contrast on slow pages. Parts of Litres and Befree may keep their original colors.
- Some toolbar icons on Chitai-Gorod can be hard to see.
- A small gradient can still make Auto darken a page that is already dark.
- We saw an occasional delay after a click on Wildberries. We haven't confirmed the cause.

</details>

## Install

Already using Night Mood? [Update your current copy](#update) to keep your settings.

1. [Download the Chrome ZIP](https://github.com/GachiStaffilakok/Night-Mood-Releases/raw/refs/heads/main/NightMood-Chrome-0.1.52.zip). GitHub's **Code → Download ZIP** includes this whole page and its images.
2. Unzip the file into a folder you'll keep, such as `Documents/Night Mood`. Chrome needs that folder every time it starts.
3. Open `chrome://extensions/` in desktop Chrome and turn on **Developer mode**.
4. Click **Load unpacked**. Choose the folder where you can see `manifest.json` directly inside.
5. Check that the Night Mood card says **0.1.52**. Keep only one copy enabled.

Open a light page. **Auto** and **Graphite** are on by default. You can pin Night Mood from the puzzle icon next to the address bar.

<details>
<summary><strong>Chrome can't find the manifest</strong></summary>

Look inside the folder you selected. If you see another folder, open it. Select the folder that contains `manifest.json` along with `popup.html` and `content.js`.

</details>

<details>
<summary><strong>Why does Night Mood need access to sites and tabs?</strong></summary>

Night Mood uses the active tab's address to find your settings for that site. It needs access to HTTP and HTTPS pages to change their colors. It can also apply the theme to open tabs and embedded editors when Chrome allows it. Chrome stores your settings on this device. This update adds no new permissions.

</details>

## Update

Updates are manual. **Save any unfinished work in open tabs first.**

1. Back up your existing Night Mood folder. Keep the original folder in place.
2. [Download 0.1.52](https://github.com/GachiStaffilakok/Night-Mood-Releases/raw/refs/heads/main/NightMood-Chrome-0.1.52.zip) and unzip it. Replace the contents of the original folder. Check that `manifest.json` is still at the top level.
3. Open `chrome://extensions/` and click the circular reload arrow on the existing Night Mood card. Check for **0.1.52**.
4. Refresh each tab that still shows the old colors or asks you to reload.

## Settings

**The extension panel is in Russian.** The pictures below translate the controls into English. Use their positions to find the same buttons in Chrome.

![English guide to the Night Mood panel. The cat is awake on the original page and asleep when Night Mood is on. The mode menu is at the bottom left.](modes.png)

- **Restore a page.** Click the sleeping cat. To switch back, open the bottom-left menu and choose the first option, **Auto**.
- **Use one palette everywhere.** Open **Colors & light** at the bottom right. Select the left tab, **All sites**, then turn on the switch under the tabs. Choose **Graphite**, **Midnight** or **Warm** from left to right.
- **Give one site different colors.** Turn that switch off and choose the right tab, **This site**. Other sites keep your shared colors.

![English guide to global settings. The left panel controls when Auto runs. The right panel shows the shared palette, brightness, contrast and warmth.](settings.png)

<details>
<summary><strong>A light page stayed light</strong></summary>

Check an ordinary website first. Chrome's own settings pages cannot use Night Mood. Open **All sites** at the top right and check that Night Mood is running. Choose **Always** on the left to let Auto work even when your computer uses a light theme. Check that Chrome allows Night Mood to run on the site, then reload the tab.

</details>

## Feedback

Try switching a site's own theme on and off, then scroll through a store and click a filter. Can you read the new items? Does the filter respond right away?

[Report a problem on GitHub](https://github.com/GachiStaffilakok/Night-Mood-Releases/issues/new) or tell the person who sent you this build. Include the page address, your Chrome and Night Mood versions, what you clicked and what happened. A screenshot with the panel open helps.

GitHub reports are public. Remove personal details from links and screenshots before posting.
