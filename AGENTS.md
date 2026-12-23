# Rules for anyone working on this repo (people and AI)

This repo holds the code for the sections of www.baxstarfishing.com, which runs on Wix.

## 1. Mobile first (Brady, December 22, 2026)

> "Still design for desktop, but the website must be mobile first, as it is what most people see."

What that means for every change:

- Check the phone view before and after, and check desktop too. Phones see Wix pages 320 px wide.
- If a phone problem comes from a desktop setting (text size, line spacing, a long text box), fix the desktop setting.
- Brady, same day: "if you can't fix it, just remove an element that refuses to cooperate, and replace with native wix mobile element."
- A change that has not been seen on a real phone is PROVISIONAL. Say so.

## 2. Frame standard v2

Every section here runs inside a Wix HTML box (an iframe).

- `html` and `body` get `overflow: hidden`, so the box never scrolls on its own and a swipe always moves the page. Never use `overscroll-behavior: none`.
- The section reports the height of its content (`document.documentElement.getBoundingClientRect().height`), never `scrollHeight`. `scrollHeight` can't shrink below the height the box already has.
- It reports nothing while the box is narrower than 200 px. Wix lays boxes out at zero width for a moment, and a height measured then is thousands of pixels too tall.
- Copy the reporter from the bottom of `baxstar_faq_light_ice_fishing.html`.
- The Wix side is `wix-custom-code/iframe-height-listener.txt` (Wix Custom Code "Iframe Height Listener", Body End).

## 3. A commit here does not change the site

Paste the file into its HTML box in the Wix editor, look at the editor's mobile view, then publish. A publish takes every saved edit live, including somebody else's, so look for those first. Copy the live code out before you replace it.

## 4. Seasonal sections

Nothing seasonal gets thrown away. Each season keeps its own file.

| Section | Ice | Summer |
|---|---|---|
| Hero | `baxstar_hero_video_banner_ice_fishing.html` | `baxstar_hero_video_banner_summer.html` |
| Homepage FAQ | `baxstar_faq_light_ice_fishing.html` | `baxstar_faq_light_summer.html` |
| Final booking card | `baxstar_CTA_ice_fishing.html` | `baxstar_CTA.html` |
