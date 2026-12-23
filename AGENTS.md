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

## 5. Homepage map (live and checked December 22, 2026)

Each file below matched the live Wix box by SHA-256 on that date. The Wix box is the component id in the page.

| Section | File | Wix box | Phone height | Desktop height |
|---|---|---|---|---|
| Hero | `baxstar_hero_video_banner_ice_fishing.html` | `comp-mno6n7q1` | 582 | 780 |
| Experiences and ice photos | `baxstar_experiences.html` | `comp-mp27hkzs` | 3523 | 2016 |
| Your guide | `baxstar_guide.html` | `comp-mp27mao7` | 2043 | 1253 |
| The boat | `baxstar_boat_embed.html` | `comp-mrg4br7y` | 398 | 673 |
| Reviews | `baxstar_testimonials.html` | `comp-mo5ho1dp` | 1684 | 1112 |
| What's included | `baxstar_whats_included.html` | `comp-mod8wiuu` | 1912 | 1069 |
| Ice houses banner | native Wix, no file | `comp-mxy4106l` | 452 | 733 |
| Summer prices | `baxstar_pricing.html` | `comp-mo2lghym` | 1881 | 1789 |
| Questions | `baxstar_faq_light_summer.html` | `comp-mptgd1wp` | 992 | 981 |
| Final booking card | `baxstar_CTA_ice_fishing.html` | `comp-mo2lkyoi` | 624 | 573 |
| Press names | `baxstar_press_strip.html` | `comp-moavg92f` | 205 | 178 |

The ice houses banner is built from native Wix parts. Its look: site title font (Bebas Neue) for the heading and house names, Barlow for labels and buttons, gold `#C9A84C`, button red `#C1272D`, fade from `#08080A` to `#3D0A0E`. The slant lives in each button's own style (`transform: skewX(-12deg)` on the button, `skewX(12deg)` on its label), so no site-wide code is involved.
