Synthetic example. All names invented.

# homepage-redesign-alignment

**Context:** Rebuild the homepage for Fernwood Bakery, a small invented bakery, so it loads fast on mobile and makes online ordering obvious. Folder: `2026-11-03-homepage-redesign/`. The page files are in its `site/` subfolder. The site is hosted on Fernwood's existing static web host (Alex holds the login); the draft is at https://draft.fernwood-bakery.example and the live site is https://fernwood-bakery.example. (2026-11-03, Jordan)

**How to pick this up:** Read this AD first, then `2026-11-03-homepage-redesign/brand-notes.md` for the color and type decisions, and `2026-11-03-homepage-redesign/handoff-notes.md` for what Alex needs to know after launch. Write in plain English; keep copy short enough to read on a phone in one glance. (2026-11-06, Jordan)

## Connections

**Related:** [[fernwood-bakery-brand-map]] (2026-11-03, Jordan)

**Tags:** #website #bakery #homepage #small-business (2026-11-03, Jordan)

## Current state

In Progress. The new homepage layout and copy are built and signed off by Alex. The ordering button links to the existing third-party ordering page (no redesign of that page in this AD). Waiting on Alex to send the new hero photo before launch.

Next: swap in the final hero photo in `site/` once Alex sends it, then publish (Alex uploads the `site/` folder to the host, since Alex holds the login) and check https://fernwood-bakery.example on a real phone before telling Alex it is live. (2026-11-22, Jordan)

## Goal

Give Fernwood Bakery a homepage that loads fast on a phone, shows the day's specials without scrolling, and gets a visitor to the order button in one tap. (2026-11-03, Jordan)

## Initial state

Alex asked for a new homepage because the old one was a single long page built years ago: a static menu PDF, no online ordering link, and a hero image over 4 MB that made the page slow to load on mobile data. Alex wants customers to order online more, since in-person orders already run near capacity on weekends. (2026-11-03, Jordan)

## Target state

- A homepage with a hero section, a short "today's specials" block, and a visible "Order online" button above the fold. (2026-11-03, Jordan)
- Page weight under 1 MB, so it loads in under 2 seconds on an average mobile connection. (2026-11-03, Jordan)
- Copy short enough to read in one glance on a phone screen. (2026-11-03, Jordan)
- The "Order online" button links to Fernwood's existing ordering page; building a new ordering flow is out of scope for this AD. (2026-11-10, Jordan)

## Path

1. Read the old homepage and Alex's notes on what customers complain about: a slow page, and the menu buried in a PDF. (2026-11-03, Jordan)
2. Checked the old page's load time and size: 6.2 seconds and 4.3 MB on a mid-range phone, mostly the hero image. (2026-11-03, Jordan)
3. Pitched Alex a plan: hero section, specials block, order button, and dropping the PDF menu for a short on-page list. (2026-11-03, Jordan)
4. Alex approved the plan as written, with no changes. (2026-11-04, Alex)
5. Gather answers to blocking decisions. (2026-11-05, Jordan)
   - Keep the bakery's existing logo colors (cream and rust) or refresh them? Fernwood's colors are already on the storefront sign and packaging, so a full refresh would cost more than this redesign is worth. Options: (a) keep as is, (b) lighten the cream for better contrast, (c) full refresh. Recommended (b). Alex chose (b). (2026-11-05, Jordan)
   - Show the full menu on the homepage, or just the day's specials with a link to a menu page? Recommended specials-only, since the goal is a fast, short homepage. Alex agreed: specials-only, with a "Full menu" link in the footer. (2026-11-05, Jordan)
   - Keep the order button linking to the existing third-party ordering page, or build a new one? Recommended keeping the existing link, since a new ordering flow is a bigger, separate piece of work. Alex agreed to keep the existing link for now. (2026-11-05, Jordan)
6. Set up the project folder and a shared brand-notes file for the colors and type choices from the decisions above. (2026-11-06, Jordan)
7. Built the homepage layout with the hero, specials block and order button, using the lightened cream and the existing rust accent color. (2026-11-08, Jordan)
8. Drafted the specials block to pull from a plain text file Alex edits weekly (`site/specials.txt`), instead of hardcoding the list, so Alex does not need a developer to update it. (2026-11-09, Jordan)
9. Gotcha: the bakery's web host caches pages for 24 hours by default, so a same-day specials edit would not show up until the next day. Added a note about Alex's host-side cache setting to `handoff-notes.md`; this holds for any static host with page caching, not just this one. (2026-11-10, Jordan)
10. Alex asked to also redesign the online ordering page while we were at it. Decision needed: fold that into this AD or keep it separate. Recommended keeping it separate, since the ordering page is a different system (third-party) with its own constraints. Alex agreed to file a new AD for it later and keep this AD scoped to the homepage. (2026-11-10, Jordan)
11. Pivot: dropped the plan to animate the hero image on scroll after testing showed it added half a second to load time on an older phone, which works against the Target state's load-time line. Replaced it with a static hero image. (2026-11-12, Jordan)
12. Wrote the homepage copy: a one-line tagline, a two-line "about" blurb, and the specials block intro line. (2026-11-14, Jordan)
13. Published the draft to https://draft.fernwood-bakery.example and sent Alex the link for review. (2026-11-14, Jordan)
14. Alex asked for one change: shorten the tagline from twelve words to six. Made the change. (2026-11-18, Jordan)
    Alex signed off on the copy and layout. (2026-11-18, Alex)
15. Checked the page weight: 0.8 MB with a placeholder hero photo, under the 1 MB target. (2026-11-20, Jordan)
16. Checked load time on a mid-range phone: 1.6 seconds, under the 2-second target. (2026-11-20, Jordan)
17. Asked Alex to send the final hero photo, since the placeholder is low-resolution stock. Waiting on Alex. (2026-11-20, Jordan)
18. Jordan hit a usage limit in the AI tool used for steps 1 to 17 and picked this AD back up in a different tool on another device. The new tool read this AD and the brand-notes file first, then continued from step 17 with no loss of context. (2026-11-22, Jordan)
