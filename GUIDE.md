# How to use Night Mood

**Open a light website and click the cat icon next to Chrome’s address bar.** If the cat is missing, click the puzzle piece, find **Night Mood** and pin it. On a fresh install, **Auto** darkens light pages with the **Graphite** palette. You can start reading right away.

[Install](README.md#install) · [Update](README.md#update) · [Site modes](#site-modes) · [One palette](#use-graphite-everywhere) · [One site](#use-midnight-on-just-one-site) · [Pause](#pause) · [Troubleshooting](#troubleshooting)

These screenshots show the Russian panel in desktop Chrome, version **0.1.52**. You’ll see your site’s address in place of `localhost` or `127.0.0.1`.

## Read the panel

The **big heading** tells you what’s happening. The **yellow button** tells you what clicking the cat inside the panel will do next. The cat sleeps in both examples.

<p align="center">
  <img width="325" src="art/how-home.png" alt="ТЕМНО. Night Mood is on. The yellow button returns this site to its original colors.">
  <img width="325" src="art/how-native.png" alt="СВОЯ ТЕМА. The site already looks dark. The yellow button would force Night Mood on.">
</p>

- **ТЕМНО** — Night Mood darkened this page. Click **Вернуть оригинал** to get the site’s own colors back.
- **СВОЯ ТЕМА** — Auto detected the site’s own dark theme. You’re all set. If you prefer your Night Mood palette, **Всегда затемнять** forces it on for this site.

## Site modes

Click the **bottom-left menu**. Its label changes with the current mode. When a site address appears above the cat, clicking it opens the same menu.

<p align="center">
  <img width="325" src="art/how-modes.png" alt="The three site modes, from top to bottom. Auto is selected, followed by Always dark and Original.">
  <img width="325" src="art/how-original.png" alt="ОРИГИНАЛ. The site controls its own colors. Open the bottom-left menu to choose Auto.">
</p>

- **Авто (Auto)** darkens light pages and leaves dark pages alone. Start here.
- **Всегда тёмная (Always dark)** applies Night Mood to this site even if it already looks dark or your computer uses a light theme.
- **Оригинал (Original)** lets this site use its own colors. Choose it if a map looks odd or a page looks too dark. The site may still have its own dark theme.

**To get back to Auto**, open the bottom-left menu and choose **Авто**. Clicking the cat in Original restores your previous mode, which could be Always dark.

## Colors

Open **Цвет и свет (Colors & light)** at the bottom right. Check which tab is highlighted. If this site has its own colors, the panel can open on **Этот сайт (This site)**. Choose **Все сайты (All sites)** to change the shared palette.

<p align="center">
  <img width="325" src="art/how-colors.png" alt="Все сайты. The shared style switch is on. Graphite is selected and the This site tab is disabled.">
  <img width="325" src="art/how-exception.png" alt="Этот сайт. Midnight is selected just for this site. Use Вернуть общие цвета below the sliders to remove the exception.">
</p>

### Use Graphite everywhere

1. Select the left tab, **Все сайты (All sites)**.
2. Choose **Графит (Graphite)**. For a different look, try **Полночь (Midnight)** for deep blue or **Тёплая (Warm)** for a warmer tint.
3. Turn on **Один стиль без исключений (One style for all sites)** to use these colors even on sites you customized earlier.

The switch keeps your custom colors for later. It also leaves each site’s mode alone. A site set to Original will still use its own colors.

### Use Midnight on just one site

1. Open that website. Go to **Цвет и свет → Все сайты** and turn **Один стиль без исключений** off. This brings back any earlier exceptions.
2. Select **Этот сайт (This site)** on the right, then **Полночь (Midnight)**. Other sites keep their own settings.

**To remove this exception**, click **Вернуть общие цвета (Use shared colors)** below the sliders. This resets the palette and all three sliders for this site. Click **Отменить (Undo)** right away to bring them back.

### Make text easier to read

If the page is too bright, lower **Яркость (Brightness)**. If the letters blend into the background, raise **Контраст (Contrast)**. For a softer tint, increase **Теплота (Warmth)**. Drag a slider or use the arrow keys.

- **До / После (Before / After)** changes only the small preview. Your page keeps the selected colors.
- **Сохранено на устройстве (Saved on this device)** confirms the change. Night Mood saves automatically.
- **Сбросить общие цвета (Reset shared colors)** restores Graphite, 100% brightness, 100% contrast and 0% warmth. Use the This site tab to remove a single exception.

## Pause

Open **Все сайты (All sites)** at the **top right of the main panel**. Here you can pause Night Mood or choose when Auto runs.

<p align="center">
  <img width="325" src="art/how-all.png" alt="All sites. The large button pauses Night Mood. Всегда is selected, so Auto runs with either system theme.">
  <img width="325" src="art/how-pause.png" alt="ПАУЗА. Click the yellow Возобновить button to resume on every site.">
</p>

- **Пауза для всех сайтов (Pause on all sites)** stops Night Mood everywhere, including sites set to Always dark. Click **Возобновить (Resume)** to bring back your settings.
- **Всегда (Always)** lets Auto work with either system theme.
- **В тёмной теме системы (When the system is dark)** makes Auto wait until your computer switches to dark mode. Always dark still works on individual sites.

## Troubleshooting

**A page stayed light?** Open Night Mood from the toolbar and find the panel heading below. If you need to reload a tab, save your work first.

### Check the current mode

**ПРОВЕРКА**<br>
Give Night Mood a moment to check the page.

**ПАУЗА**<br>
Click **Возобновить** to resume on all sites.

**ОРИГИНАЛ**<br>
Open the bottom-left menu and choose **Авто**.

**ЖДЁМ**<br>
Auto is waiting for your computer’s dark theme. Open **Все сайты** at the top right and choose **Всегда**.

**СВОЯ ТЕМА**<br>
If the page is actually light, choose **Всегда тёмная** for this site.

**ТЕМНО**<br>
If part of the page stayed light, open **Подробнее** when shown. Choose **Оригинал** if text is hard to read.

### Check the page and the extension

**НЕЛЬЗЯ**<br>
Chrome protects this page. Try a regular website instead of Chrome settings.

**НЕТ ДОСТУПА**<br>
Click **Как исправить** and check the reason. See [site access](#site-access) below.

**ОБНОВИТЕ**<br>
Save your work, reload this tab and check that only one copy of Night Mood is enabled.

**ОШИБКА**<br>
Click **Как исправить** for details. If you see **Нет связи с расширением** (no connection), click **Повторить** to retry.

### Site access

A site can block color changes. Another extension may already control its colors. If **Как исправить** points to a missing permission, open `chrome://extensions/`, find Night Mood and check **Details → Site access** for that site. Save your work and reload the tab.

### Saving and support

**A setting didn’t stick?** Click **Проверить (Check)** if Night Mood couldn’t confirm the save, or **Повторить (Retry)** if it couldn’t save.

**Still stuck?** Find your version under **Все сайты → Помощь и данные (Help & data)**. [Report a problem](https://github.com/GachiStaffilakok/Night-Mood-Releases/issues/new) or tell the person who sent you Night Mood. Include the page address, Chrome and Night Mood versions, what you clicked and what happened. GitHub reports are public. Remove personal details from links and screenshots.

[Back to Night Mood](README.md) · [Known issues](README.md#whats-new)
