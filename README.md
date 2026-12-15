# The Shield, Q4 2026: local review package

Nothing here has been published. Open the files in a browser to review.

## Files

| File | What it is |
|---|---|
| `shield-2026-q4-preview.html` | Local preview of the Q4 issue. Open this first. |
| `shield-2026-q4-cms-paste.html` | The same issue as one paste-ready block (one `<style>` plus one `<div class="tsq4">`). No scripts, no external requests. |
| `the-shield-2026-q3/index.html` | Q3 2026 archive page, for `/company/the-shield-2026-q3/`. |
| `the-shield-2026-q3/CHANGES-vs-live.diff` | Every line that differs from the live Q3 page (head and metadata only). |

The preview and the paste block are identical except that the preview's "2026 Q3" archive link is relative, so it clicks through to the local Q3 page.

## Pasting into the CMS

- Paste `shield-2026-q4-cms-paste.html` into a raw HTML / custom HTML block on a full-width row.
- If the row is not full width, add class `tsq4--breakout` to the outer `<div class="tsq4">`.
- All CSS is scoped under `.tsq4`, so it should not touch the site theme.
- Remove the review-only items before going live: the red draft banner, every pink `tsq4-flag` note, and the green "newly archived" tag. They are marked in the source.

## Open items (left flagged, as requested)

1. Sustainability repeats the Vaidhiyanathan quote (body and pull quote) and the volunteer list (body and caption). All copies are kept, with pink flags.
2. Every photo and caption is a labeled placeholder, including the cover, the CEO portrait, the "In this issue" photo, the sign-up form and the Swire logo.

## Changes from the approved preview (layout only, no copy)

- Photos sit beside the text on desktop, in a right-hand rail. The in-text photo placeholder moved there. On phones the order is photo, text, photo, sidebar.
- The CEO portrait sits beside the letter. The name is set as "larry alderfer" in large lowercase serif.
- The page-number badges are rounded squares, not circles.
- Section 02 has a grey band, so no two neighbouring sections share a white background.
- The Customer Awards blue is darker (`#1b78a8`) so white body text passes contrast. The preview's `#2a9fd8` gave about 3:1.
- The sign-up form is a labeled placeholder, because the preview's form was non-functional. The site's existing form key is `theshieldsignup`.
- No Google Fonts request. Type is `Avenir, Avenir Next, Nunito Sans, Segoe UI, Helvetica, Arial`. A commented optional Nunito Sans link is at the top of the block.

## Q3 archive page

- It is the live page's HTML as fetched, with only these changes: `<title>`, `og:title`, `twitter:title`, `canonical`, `og:url`, the JSON-LD URLs and name, the oEmbed links, and one analytics page-location value.
- The title follows the Q2 pattern ("The Shield 2026 Q3 | ...").
- The nav link to `/company/the-shield/` is untouched.
- The page body, including its own archive accordion, is unchanged.
- The live page is a WordPress page (id 10923) built with page-builder shortcodes. The CMS-native way to archive it is to duplicate that page under the new slug before replacing the main page's content. This file is the reference copy of what that page renders.

## Footer archive on the main page

`2026 Q3` is added at the top of the footer archive list. The live page also has an accordion "The Shield Archives" with thumbnails and section lists. It has no 2026 Q3 entry yet, and one would need a cover thumbnail.

## Text noticed in the approved copy (not changed)

- "USCS" appears 21 times in the approved copy, including the kicker "WHAT'S NEW AT USCS". Left as written.
- Typos in the source, left as written:
  - "with within" (02)
  - "Service include" (02)
  - "to best to meet" (02)
  - "help be win" (03)
  - "One of thing" (04)
  - "Investing the Florida's Future" (05)
  - "for employee" (05)
  - the missing sentence break before "Spending an afternoon" in the body quote (07)
- "K&B Trucking" (Carrier of the Year sidebar) vs "K&B Transportation" (panelist list).
- The closing band shows "Camden, NJ" as in the preview. There is no street address.
