# The Shield, Q4 2026: local review package

Nothing here has been published. Open the files in a browser to review.

## Files

| File | What it is |
|---|---|
| `shield-2026-q4-preview.html` | Local preview of the Q4 issue. Open this first. It loads the photos from `images/`. |
| `shield-2026-q4-preview-standalone.html` | The same preview with the photos embedded, for viewers that cannot load neighbouring files (for example a side panel). |
| `shield-2026-q4-cms-paste.html` | The same issue as one paste-ready block (one `<style>` plus one `<div class="tsq4">`). No scripts. |
| `images/` | The photos and artwork supplied so far (cover, contents graphic, CEO portrait, CEO signature, the eight What's New tile photos the three Employee Highlight slideshow photos and the two small hero photos the Operations hero photo and the two Operations story photos). All are optimized: progressive JPEG, no metadata, about 100 to 200 KB each. Originals are not kept in this folder. |
| `the-shield-2026-q3/index.html` | Q3 2026 archive page, for `/company/the-shield-2026-q3/`. |
| `the-shield-2026-q3/CHANGES-vs-live.diff` | Every line that differs from the live Q3 page (head and metadata only). |

The preview and the paste block are identical except that the preview's "2026 Q3" archive link and its image paths are relative.

## Pasting into the CMS

- Upload the files in `images/` to the site media library.
- In `shield-2026-q4-cms-paste.html`, find and replace `IMAGE_BASE_URL` with the media library folder URL (for example `https://www.uscold.com/wp-content/uploads/2026/12`).
- Paste the block into a raw HTML / custom HTML block on a full-width row. If the row is not full width, add class `tsq4--breakout` to the outer `<div class="tsq4">`.
- All CSS is scoped under `.tsq4`, so it should not touch the site theme.
- Remove the review-only items before going live: the red draft banner and the green "newly archived" tag. They are marked in the source.

## Open items

1. Sustainability repeats the Vaidhiyanathan quote (body and pull quote) and the volunteer list (body and caption). All copies are kept. The two pink review notes about them were removed at your request.
2. Photos still to supply, each shown as a labeled placeholder with its recommended size:
   - 12 story photos at 1200 x 900 px (4:3): two each in sections 03 to 08.
   - 8 service-tile photos in What's New at 1000 x 750 px (4:3).
   - Captions for the story photos.
   - The Swire logo (SVG, or transparent PNG 800 px wide) and the sign-up form.
3. Supplied and in place: cover photo, contents graphic, CEO portrait and CEO signature.

## Changes from the approved preview

Layout:
- Photos sit beside the text on desktop, in a right-hand rail. On phones the order is photo, text, photo, sidebar.
- The CEO portrait sits at the top right beside the letter. The name is set as "Larry Alderfer" in large serif type.
- The CEO letter has a pull quote block in the middle, a "Sincerely," sign-off and the signature. The pull quote sentence is lifted word for word from the letter. The sign-off wording and the name and title under it are not part of the approved letter text.
- What's New (02) uses a navy band and a service-tile layout: the intro in two columns, then eight tiles with a photo each, then the closing quote. It has no other photos. The colon after each service name is hidden visually.
- Customer Awards (03) has a scorecard strip of three square stat blocks under the deck, lined up with the two text columns and the photo rail: "6 key performance indicators on the scorecard", "1/2 of Magnum's North American ice cream stored and shipped", "4th award for US Cold Covington". The text is centered. The wording is approved. It is taken from the story text. On phones the blocks stack in one column.
- Employee Highlight (04) has a new layout: a full-width hero at the top, then the headline, the story in three columns, a full-width navy pull quote, and the four SwireX ideas as four cards at the end. The large hero photo is a slideshow of three photos (about 4 seconds each, fades on its own, pauses on hover, small square markers at the bottom right, and no movement for visitors who prefer reduced motion). The two smaller hero photos next to it are static. The pull quote is a sentence lifted word for word from Andrew Pavlicin's quote, with his name and group under it. Two small triangle tabs connect the quote band to the text around it: one points up at the story from the top right, one points down at the ideas from the bottom left. The three columns become two on tablets and one on phones. Slideshow photos are placed (1920 x 1040 each). Both small photos are placed (1200 x 650 each). The hero has no placeholders left. The slideshow uses CSS only (no script), so it works when pasted into the CMS.
- Operations (05) opens with one full-width hero photo (about 600 px tall on desktop, wide 2.4:1 crop). The kicker, headline and deck sit on top of the photo, in the clear sky area. On phones the text drops below the photo so it stays readable. The photo is 2000 x 833 px (a little under the 2400 x 1000 that would be ideal for very large screens). Beside the story: photo 1 is the Southeast locations map (1200 x 900, 4:3) and photo 2 is twice as tall (2:3, saved at 900 x 1350 to keep the file light). Both are placed. Captions are still placeholders.
- Logistics (06) uses the honors board layout: the story in two columns with one photo beside it, then a light grey panel at the bottom with the Carrier of the Year winners as a ruled list (category on the left, carrier name in large serif type on the right). The old tall sidebar and the second photo are gone. The one photo is a placeholder (1200 x 900, 4:3). On tablets and phones the panel stacks into one column.
- A 3px blue line separates the contents section from the CEO section.
- The page-number badges are rounded squares, not circles.
- The Customer Awards blue is darker (`#1b78a8`) so white body text passes contrast. The preview's `#2a9fd8` gave about 3:1.
- The cover teaser "ENGINEERING THE FUTURE OF COLD" is split into two lines on every screen size: "ENGINEERING THE" and "FUTURE OF COLD".
- The cover line above the wordmark reads "US COLD".
- The sign-up form is a styled look-alike of the live form at /company/the-shield/ (same heading, fields and Submit button; Name First/Last, Company, Email, "I'm not a robot"). It is visual only and submits nothing. In the CMS, replace the `<form class="tsq4-form">` inside `.tsq4-signup` with the site's working form (Formidable key `theshieldsignup`), or keep the look-alike and wire it up there. The reCAPTCHA box is a mock, not Google's widget.
- No Google Fonts request. Type is `Avenir, Avenir Next, Nunito Sans, Segoe UI, Helvetica, Arial`. A commented optional Nunito Sans link is at the top of the block.

Copy (approved changes, listed in `copy_edits.py` in the build folder, not in this package):
- All 23 em dashes were replaced: paired dashes became commas (or parentheses where the clause already had commas), single dashes became a comma or a full stop, and the dash before the pull-quote attribution was removed.
- Export Services: "Service include" corrected to "Services include".
- Dedicated Brokerage Division: the tile heading is now "Dedicated Freight Division". The sentence below it still says "US Cold offers a dedicated brokerage division."
- CEO name heading: "larry alderfer" is now "Larry Alderfer".
- CEO message: "I am blown away" is now "I am very impressed" (requested edit).
- "USCS" is now "US Cold" everywhere in the Q4 issue (19 places; the kicker reads "WHAT’S NEW AT US COLD"). The Q3 archive page is unchanged.
- "Brokerage" is now "Freight" in the Dedicated Freight Division tile ("dedicated freight division"), the Swire Innovation quote ("our freight team") and the sentence after it ("Because freight often needs"). "brokers" in the same tile is unchanged.
- CEO letter updated to the newly supplied text. Three changes from before: "(see in memoriam below)" after "Peter Roberts", "onto our Phenix WES" (was "onto Phenix") and "make the platform even better" (was "better"). The letter now matches the supplied copy word for word.
- Client edits (Bob): Value Added Blast Freezing "-18°C or below" is now "0°F or below"; Swire Innovation 2.0 "(see chart)" is now "(see chart below)"; Lake City range now reads "-20°F ... +34°F"; "Eddie Russel" is now "Eddie Russell"; Sustainability continued quote now opens with a quotation mark (a period was added after "Sustainable Development" to end the lead-in); Hebron features "automation", "sustainability" and "project preparation" (was "Project Prep") are bold white.
- "COLDShare" in the Consolidated LTL Shipping tile is now "COLDshare", matching the Operations story and the live site.
- Export Services: removed the opening sentence "US Cold sites store refrigerated and frozen goods with within target temperature ranges until international dispatch."
- Labeling: removed the closing sentence "USCS is trusted to provide this service as end-receiver customer demands become more detailed."
- Four service descriptions were shortened by removing whole sentences, nothing reworded (Export Services and Labeling above, plus these two):
  - Case Picking: removed "USCS's obligation is to fill our customer's request." and "It's also critical when shipping to many foodservice clients that do not have the need for full pallets of some items."
  - Layer Picking: removed the "rainbow pallets" sentence and "Again, this helps drive accuracy and warehouse efficiency."

## Q3 archive page

- It is the live page's HTML as fetched, with only these changes: `<title>`, `og:title`, `twitter:title`, `canonical`, `og:url`, the JSON-LD URLs and name, the oEmbed links, and one analytics page-location value.
- The title follows the Q2 pattern ("The Shield 2026 Q3 | ...").
- The nav link to `/company/the-shield/` is untouched.
- The page body, including its own archive accordion, is unchanged. Its dashes were not edited.
- The live page is a WordPress page (id 10923) built with page-builder shortcodes. The CMS-native way to archive it is to duplicate that page under the new slug before replacing the main page's content. This file is the reference copy of what that page renders.

## Footer archive on the main page

`2026 Q3` is added at the top of the footer archive list. The live page also has an accordion "The Shield Archives" with thumbnails and section lists. It has no 2026 Q3 entry yet, and one would need a cover thumbnail.

## Text noticed in the approved copy (not changed)

- Typos in the source, left as written:
  - "to best to meet" (02)
  - "helped us be win" (03)
  - "One of thing" (04)
  - "Investing the Florida's Future" (05)
  - "for employee" (05)
  - the missing sentence break before "Spending an afternoon" in the body quote (07)
- "K&B Trucking" (Carrier of the Year sidebar) vs "K&B Transportation" (panelist list).
- The closing band shows "Camden, NJ" as in the preview. There is no street address.

## Section 09 In Memoriam, the unnumbered Holiday movie, and page order

- Section 09 is In Memoriam (Peter Roberts, 1940–2026): two columns on desktop, stacked on mobile. Left: the supplied tribute text in 2 pages, switched with two small squares under the text (no arrows or page count). Right: a carousel of 15 photo placeholders (1200 × 900 px, 4:3), each with a caption placeholder. The caption sits left under the photo, with a compact "< 2 of 15 >" control to its right (no buttons). The text pager and the photo carousel are CSS only (radio buttons and labels). One small inline script at the end of the section advances the photos every 5 seconds with a 1 second crossfade, only while the carousel is on screen. Clicking or using the keyboard on the photo controls stops the auto-advance. It does nothing for visitors who prefer reduced motion, and if the CMS strips scripts the carousel still works by hand. Photo 1 is in place (`images/shield-2026-q4-memoriam-photo-01.jpg`, 1200 × 900, 150 KB); its caption is still a placeholder. To add photos, replace each placeholder box with an `<img>` and its caption; add or remove slots by editing both the radio inputs and the `:checked` rules in the style block.
- Holiday is now unnumbered and sits between 03 Customer Awards and 04 Employee Highlight (id `tsq4-holiday`). It is not in the "In this issue" list, so the list has nine items (In Memoriam is 09). It is the 16:9 movie alone, edge to edge: no padding, text or page number. It autoplays, loops and has no player controls. It is still listed as "Holiday" in the "In this issue" list.
- The section has no headline or text, only the movie. It is not listed in the "In this issue" list.
- Movie: `images/shield-2026-q4-holiday-movie.mp4` (1280 × 720, 16:9, H.264, no audio, about 24 s) plus `images/shield-2026-q4-holiday-poster.jpg`. Re-encoded from the 58 MB original, which stays out of the repo. It is self-hosted in the CMS media library with the images. The side-panel preview shows only the poster; the movie plays in the local preview and on the site. It autoplays and loops, holding the last frame for 3 seconds before restarting (the 3 seconds are built into the file). The original audio track was silent, so it was removed; the video is muted so browsers allow autoplay.
- The square animation was removed at your request, and its image is no longer in `images/`.
- The Shield archive list now sits at the very bottom, after the black closing band.

## Photo captions

Nine captions were drafted from facts stated in each article (sections 03, 05, 06, 07, 08), using the "US Cold" name. They are not from the approved copy, so please check them. Sections 03, 06, 07 and 08 still have photo placeholders, so those captions were written without seeing the photos. They live in the `CAPTIONS` table in `build_q4.py`.

## Engineering video

Section 08 has a YouTube embed (video id `aUgFmnxd9co`, privacy-enhanced `youtube-nocookie.com` address, 16:9) at the top, over the right two columns. Text runs in a left column beside it; the rest flows in two columns under the video, with the photo placeholder at the top of the first of those. On tablets and phones the video comes first. Its caption starts "Watch:" and assumes the video is about Hebron. The CMS must allow iframes in the pasted block.

## Swire logo

`images/shield-2026-q4-swire-logo.svg` is the supplied white-text Swire logo, cropped to its artwork (only the SVG viewBox changed). It sits in the black closing band under the sign-up form. Upload it to the media library with the other images (the CMS may need SVG uploads enabled). The original stays in the scratchpad, not the repo.

Section 08 photo: `images/shield-2026-q4-engineering-photo-2.jpg` (1200 × 900) is the CEBA "Built by the Best Award" plaque. Its caption is drafted from the plaque text and the article, so please check it.

## Review link (GitHub Pages)

`index.html` is a copy of the local preview, with a `noindex` tag so search engines skip it. With Pages enabled on `main` (Settings, Pages, Deploy from a branch, `main`, root), it opens at the repo's `github.io` address. Images and the Holiday movie load from `images/`. Re-copy `shield-2026-q4-preview.html` to `index.html` after any change to the preview.

## Logistics video

Section 06 has a second YouTube embed (video id `UdTkjY-tYhs`, privacy-enhanced address, 16:9) under the photo in the right column. Its caption is drafted from the article's ColdCast paragraph, so please check it. As with the Engineering video, the CMS must allow iframes in the pasted block.

Section 06 photo: `images/shield-2026-q4-carrier-photo.jpg` (1200 x 900) shows a speaker beside a projected slide at the Carrier Conference. Its caption is the earlier draft about the seventh annual Carrier Conference in Naperville, IL.

Section 03 photo 1: `images/shield-2026-q4-awards-photo-1.jpg` (1200 x 900), a group photo with the Captain Freeze mascot. It uses the caption drafted for that slot. Photo 2 (`images/shield-2026-q4-awards-photo-2.jpg`) shows the all-warehouse meal and uses its drafted caption.
