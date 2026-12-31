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

## 5. Homepage map (live and checked December 22, 2026; What's included, Summer prices and Questions December 23)

Each file below matched the live Wix box by SHA-256 on that date. The Wix box is the component id in the page.

| Section | File | Wix box | Phone height | Desktop height |
|---|---|---|---|---|
| Hero | `baxstar_hero_video_banner_ice_fishing.html` | `comp-mno6n7q1` | 582 | 780 |
| Family Trip, experiences and ice photos | `baxstar_experiences.html` | `comp-mp27hkzs` | 4464 | 2874 |
| Your guide | `baxstar_guide.html` | `comp-mp27mao7` | 2043 | 1253 |
| The boat | `baxstar_boat_embed.html` | `comp-mrg4br7y` | 398 | 673 |
| Reviews | `baxstar_testimonials.html` | `comp-mo5ho1dp` | 1684 | 1112 |
| What's included | `baxstar_whats_included.html` | `comp-mod8wiuu` | 1964 | 1140 |
| Ice houses banner | native Wix, no file | `comp-mxy4106l` | 452 | 733 |
| Summer prices | `baxstar_pricing.html` | `comp-mo2lghym` | 1800 | 1671 |
| Questions | `baxstar_faq_light_ice_fishing.html` | `comp-mptgd1wp` | 1231 | 1196 |
| Final booking card | `baxstar_CTA_ice_fishing.html` | `comp-mo2lkyoi` | 624 | 573 |
| Press names | `baxstar_press_strip.html` | `comp-moavg92f` | 205 | 178 |

Family Trip (December 24, 2026): the feature sits at the top of the experiences box, right under the hero, between `<!-- FAMILY TRIP START -->` and `<!-- FAMILY TRIP END -->` (its styles are between `FAMILY TRIP STYLES START` and `END`). The same block is a page section of its own on `/icefishing` (`baxstar_family_trip.html`, Wix box `comp-my1cm2rl4`, page `xhyqm`, right under the hero, 919 on phones, 786 on desktop). Change both together. The name is exactly "Family Trip" (Brady, Dec 24: "okay,  so this is going to be called Family Trip"). On sale since December 26, 2026 (Brady: "Change price of family trip to $350. Keep the $50 additional."): $350, with the word Sale and "was $395" crossed out beside it. To end the sale, put a plain number back in `.fam__num` in both files and change FareHarbor item 782848 to match. The last date is January 3, 2027: after that, take the block out of the experiences box and hide the `/icefishing` section. The two sunset pictures are illustrations made from his photo (`images/family-trip/`), so never caption them as a real trip.

The ice houses banner is built from native Wix parts. Its look: site title font (Bebas Neue) for the heading and house names, Barlow for labels and buttons, gold `#C9A84C`, button red `#C1272D`, fade from `#08080A` to `#3D0A0E`. The slant lives in each button's own style (`transform: skewX(-12deg)` on the button, `skewX(12deg)` on its label), so no site-wide code is involved.

The questions have a second copy: `faq_homepage_schema.json` is the same 6 questions as FAQ structured data in the homepage's own SEO tags (Wix Item SEO Tags API, `STATIC_PAGE/o1q56`, a 13th tag after the 12 that were there). Change a question or answer in both places. In spring, when `baxstar_faq_light_summer.html` goes back in the box, take that tag out or swap its questions too. The API replaces the whole tag list, so send every existing tag back with it, and do it with the Wix editor closed.

Four-wheelers and 4x4 (Brady, Dec 23: "Remove all four-wheeler language from all other questions because this shit will scare people away. And nobody has a four-wheeler."): four-wheelers come up in one place on the site, the homepage question about ice thickness, and it says Baxstar brings it. The renter's own 4x4 vehicle is mentioned on the rental pages and `/icefishing` only, as "Bring a 4x4 vehicle for the drive out". Never "required" or "preferred". `/datenight` says "Bring a 4x4 or all-wheel-drive vehicle." (Brady, Dec 23: "Soften it"); no lines about accidents, shovels or towing.
- Catch and release (Brady, Dec 23 2026: "It's true, but you can't say that."): mention it only as the guest's choice. Never write that Baxstar promotes it, and never promise a lot of fish to take home. Homepage wording: "Catch, photo, release, or keep a few for dinner. It's up to you." The "On the ice" lines in `baxstar_whats_included.html` are short phrases.

## 5a. Waiver page (December 31, 2026)

`/waiver` (page `m24d2`, hidden from the top menu) is one full-width box: `baxstar_waiver.html`, Wix box `comp-myb6qwe41`, 1126 on phones, 855 on desktop. One button per FareHarbor waiver, grouped Ice and Summer. Guests reach it from "Sign Your Waiver" in the footer, under Plan Your Trip.

- The seven addresses are FareHarbor's own. Never press "Regenerate link & QR code" on a waiver there: it kills the button here. If a waiver is replaced, change its address in this file.
- A waiver signed this way shows in FareHarbor under Settings > Waivers > Signed waivers, not on the booking.
- The site-wide footer is `baxstar_footer.html`, Wix box `comp-momfg44d`, 1049 on phones, 477 on desktop. Both files matched the live boxes by SHA-256 on December 31, 2026.

## 6. Ice fishing page, phones (December 23, 2026)

`/icefishing` is native Wix (page `xhyqm`). Its phone view has its own parts, and desktop does not share them:

- Photo on top of the page, black panel behind the text, six photo carousels, seven gold dividers: added in the phone view only.
- The six small house photos are hidden on phones (`mobile.hiddenComponents.hide`) and still show on desktop. Removing them in the phone view without that call brings them back on the next save.
- The slanted red buttons are a phone-only style on the same buttons. Desktop buttons are unchanged.
- Text spacing can't be set for phones alone in the Wix editor, so it lives in `wix-custom-code/wix_ice_phone_spacing.html` (Wix Custom Code "Ice Fishing phone spacing (phones only)", Head). It does not show in the editor or in preview. A change there goes live at once, with no publish.
- The two header buttons (Fishing Report, Book Now) are phone-only parts of the site header, 96 x 28, same text size.

### The two ice rental pages, phones (December 23, 2026)

Brady, Dec 23: "Match both pages". `/ice-castle-rentals` (page `l0n8q`) and `/icefishing/ice-house-rentals` (page `xke2t`) are native Wix and got the same phone look. Desktop does not share any of it.

- The opening video sits clear on top at 210 px and the text is below it on a black panel (phone-only part). The big logo and the see-through box over the video are hidden on phones.
- Phone-only carousels: six on the Ice Castle page (17', 21'-24', then one per house), two on the day house page. The galleries and the models slideshow that desktop uses are hidden on phones, not deleted.
- Text styles live in `wix-custom-code/wix_ice_two_pages_phone.html` (Wix Custom Code "Ice Castle and day house pages (phones only)", id `ff5d4a61-a6e2-4b02-a483-108ee90975e1`, Head). A change there goes live at once, with no publish.
- On the live site the text part itself carries both the `comp-` id and the `wixui-rich-text` class. In the editor the class is on a child. Write selectors as `#comp-xxxx p`, never `#comp-xxxx .wixui-rich-text p`, or a rule works in the editor and does nothing live.
- Each house size on `/ice-castle-rentals` shows its name first, then its photo, then its own price list, which starts with "17' house prices" or "21' house prices" (Dec 23). Brady caught the 21-foot photo sitting right under the 17-foot prices. Never let one house's photo follow another house's price without its own name between them.
- That order is made in the phone view by giving the heading a negative y (`comp-mivi78vx` -304, `comp-mi14cv2p` -342) and moving the gallery down inside its own column. The column's old background photo is turned off in the Custom Code, or it shows behind the heading.
- The `:not(#comp-... *)` in the base rules counts as an id. Repeat the page id in a rule that has to beat them.
