<p align="center">
  <picture>
    <source media="(max-width: 600px)" srcset="art/cover-narrow.png">
    <img width="900" alt="Night Mood · Dark mode for Chrome. A black cat sleeps under the stars." src="art/cover.png">
  </picture>
</p>

<p align="center">
  <strong>Test build for desktop Chrome</strong><br>
  <a href="https://github.com/GachiStaffilakok/Night-Mood-Releases/raw/refs/heads/main/NightMood-Chrome-0.1.52.zip"><img width="318" alt="Download Night Mood 0.1.52 for Chrome" src="art/download.png"></a><br>
  <a href="https://github.com/GachiStaffilakok/Night-Mood-Releases/raw/refs/heads/main/NightMood-Chrome-0.1.52.zip"><strong>0.1.52 · ZIP, 465 KiB</strong></a> · <a href="NightMood-Chrome-0.1.52.zip.sha256">SHA-256</a><br>
  Russian interface · <a href="GUIDE.md"><strong>How to use Night Mood</strong></a>
</p>

<p align="center">
  <a href="#install">Install</a> ·
  <a href="#update">Update</a><br>
  <a href="#whats-new">What's new</a> ·
  <a href="#settings">Settings</a> ·
  <a href="#feedback">Feedback</a>
</p>

<p align="center">
  <strong>Night Mood turns light pages dark.</strong><br>
  Auto keeps a site's own dark theme.
</p>

<p align="center">
  <img width="410" alt="Original test article on a white page with a photograph of red leaves" src="art/reader-original.png">
  <img width="410" alt="The same article in Auto mode with a graphite background, light text and the same photo" src="art/reader-auto.png">
  <br><em>Same article in Chrome, first with Night Mood off, then with Auto on.</em>
</p>

## What's new

**Product names are easier to read.** Some stores showed black text on dark cards. Night Mood now checks the text again as the page loads and when new items appear.

<p align="center">
  <a href="art/catalog-before.png"><img width="410" alt="Before the fix, in 0.1.51. Black text on a dark background. Open the full catalog screenshot." src="art/before.png"></a>
  <a href="art/catalog-after.png"><img width="410" alt="After the fix in 0.1.52. The heading How to choose a gift is now light. Open the full catalog screenshot." src="art/after.png"></a>
</p>

The heading's contrast went from **1.28:1 to 13.16:1**. In three Chrome tests, the heading and all 20 labels were readable once the test catalog loaded.

[Full catalog before](art/catalog-before.png) · [Full catalog after](art/catalog-after.png)

<details>
<summary><strong>Six more improvements in 0.1.52</strong></summary>

- **Switch themes without reloading.** Auto checks again when you turn on a site's own dark mode. A small white label on a dark map is less likely to trigger a second dark theme.
- **See prices and banners clearly.** Dark text stays dark on light banners. A price can keep its own color inside a heading.
- **Less delay after scrolling.** In a catalog with 600 items, Chrome responded to clicks sooner than in 0.1.50. We ran this test on a Mac with the processor slowed down.
- **Fewer white flashes.** We fixed one cause of a bright flash when a site loads its colors late.
- **Know what was saved.** If Chrome saves only some of your changes, the panel shows which ones it kept.
- **Use dark mode in embedded editors.** Night Mood can now reach editors in tabs that were open during installation. Turning it off restores their original colors.

</details>

<details>
<summary><strong>What still needs work</strong></summary>

- Text can briefly lose contrast on slow pages. Parts of Litres and Befree may keep their original colors.
- Some toolbar icons on Chitai-Gorod can be hard to see.
- A small gradient can still make Auto darken a page twice.
- We saw an occasional delay after a click on Wildberries. We haven't confirmed the cause.

</details>

## Install

<p align="center">
  <img width="900" alt="Pick the folder with manifest.json. The Night Mood cat peeks out of a yellow folder." src="art/install.png">
</p>

Already using Night Mood? [Update your current copy](#update) to keep your settings.

1. [Download the Chrome ZIP](https://github.com/GachiStaffilakok/Night-Mood-Releases/raw/refs/heads/main/NightMood-Chrome-0.1.52.zip). GitHub's **Code → Download ZIP** includes this whole page and its images.
2. Unzip the file into a folder you'll keep, such as `Documents/Night Mood`. Chrome needs that folder every time it starts.
3. Open `chrome://extensions/` in desktop Chrome and turn on **Developer mode**.
4. Click **Load unpacked**. Choose the folder where you can see `manifest.json` directly inside.
5. Check that the Night Mood card says **0.1.52**. Keep only one copy enabled.

Open a light page. Night Mood starts in **Auto** with the **Graphite** palette. You can pin Night Mood from the puzzle icon next to the address bar.

<details>
<summary><strong>Chrome can't find the manifest</strong></summary>

Look inside the folder you selected. If you see another folder, open it. Select the folder that contains `manifest.json` along with `popup.html` and `content.js`.

</details>

<details>
<summary><strong>Why does Night Mood need access to sites and tabs?</strong></summary>

Night Mood uses the active tab's address to find your settings for that site. It needs access to HTTP and HTTPS pages to change their colors. It can also apply the theme to open tabs and embedded editors when Chrome allows it. Chrome stores your settings on this device. This update adds no new permissions.

</details>

## Update

<p align="center">
  <img width="900" alt="Keep the same folder, replace its files and use the reload arrow in Chrome's extension manager." src="art/update.png">
</p>

Updates are manual. **Save any unfinished work in open tabs first.**

1. Back up your existing Night Mood folder. Keep the original folder in place.
2. [Download 0.1.52](https://github.com/GachiStaffilakok/Night-Mood-Releases/raw/refs/heads/main/NightMood-Chrome-0.1.52.zip) and unzip it. Replace the contents of the original folder. Check that `manifest.json` is still at the top level.
3. Open `chrome://extensions/` and click the circular reload arrow on the existing Night Mood card. Check for **0.1.52**.
4. Refresh each tab that still shows the old colors or asks you to reload.

## Settings

**The Chrome panel is in Russian.** These English illustrations show where to click. The [step-by-step guide](GUIDE.md) pairs the Russian buttons with English explanations and screenshots from Chrome.

<p align="center">
  <img width="370" alt="Original page. The cat is awake. Back to Auto is below the cat." src="art/guide-original.png">
  <img width="370" alt="Dark page. The cat is asleep. Restore original is below the cat. The mode menu is at the bottom left." src="art/guide-auto.png">
</p>

**Want the original page back?** Open the bottom-left menu and choose **Original**, the last option. Choose **Auto**, the first option, to switch back. The cat sleeps on sites with their own dark theme too, so check the button below it before clicking.

<p align="center">
  <picture>
    <source media="(max-width: 600px)" srcset="art/palettes-narrow.png">
    <img width="900" alt="The three palettes in order. Graphite is neutral gray, Midnight is deep blue and Warm has a brown tint." src="art/palettes.png">
  </picture>
</p>

**Use one palette everywhere.** Open **Colors & light** at the bottom right. Select the left tab, **All sites**, then turn on the switch under the tabs. Choose **Graphite**, **Midnight** or **Warm** from left to right.

<p align="center">
  <img width="370" alt="Colors and light. The shared palette switch is on. Brightness, contrast and warmth are below the color choices." src="art/guide-palette.png">
</p>

**Give one site different colors.** Turn off the shared palette switch. This restores any earlier exceptions. Choose the right tab, **This site**, and pick a palette for the current site.

<details>
<summary><strong>A light page stayed light</strong></summary>

Check an ordinary website first. Chrome's own settings pages cannot use Night Mood. Open **All sites** at the top right and check that Night Mood is running. Choose **Always** on the left to let Auto work even when your computer uses a light theme. Check that Chrome allows Night Mood to run on the site, save your work and reload the tab. [Look up the heading in the panel](GUIDE.md#troubleshooting).

<p align="center">
  <img width="370" alt="All sites. Choose Always on the left to run Auto regardless of the computer's theme." src="art/guide-settings.png">
</p>

</details>

## Feedback

<p align="center">
  <a href="https://github.com/GachiStaffilakok/Night-Mood-Releases/issues/new"><img width="900" alt="Spot a bug? Tell us about it. Open a public issue on GitHub." src="art/feedback.png"></a>
</p>

Try switching a site's own theme on and off, then scroll through a store and click a filter. Can you read the new items? Does the filter respond right away?

[Report a problem on GitHub](https://github.com/GachiStaffilakok/Night-Mood-Releases/issues/new) or tell the person who sent you this build. Include the page address, your Chrome and Night Mood versions, what you clicked and what happened. A screenshot with the panel open helps.

GitHub reports are public. Remove personal details from links and screenshots before posting.
