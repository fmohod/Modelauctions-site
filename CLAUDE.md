# CLAUDE.md — Model Auctions site

Static site (no build step) at modelauctions.net, served by the Cloudflare Worker
`modelauctions-site` and deployed by Workers Builds on every push to `main`. **Not GitHub
Pages** — that claim sat here until 2026-09-09 and was wrong; the edge cache also ignores
query strings, so `?v=` will not bust it. Part of the Cadenza Arthouse group. Vanilla
HTML/CSS/JS — keep it that way unless explicitly asked.

## The one rule that matters here

**`models/` and `photographers/` are intake forms handling real personal data. Read
`INTAKE.md` before editing either one.**

This is not an ordinary contact form. The model application collects a named person's
**photographs, phone number, social handle and body measurements**, uploads them to a
Cloudflare R2 bucket, and only then sends a notification email. Three consequences:

1. **The submit handler is two independent network calls.** Step 1 stores the data, step 2
   notifies. If step 2 fails, personal data is sitting in R2 with nobody told. Do not
   "simplify" that handler without understanding what each call does.
2. **The age consent admits minors** via a parent/guardian clause, and nothing currently
   records which case a submission is. That is a known, open, high-priority item — see
   `INTAKE.md` §5. Do not close it by guessing.
3. **Turnstile's token is deliberately stripped before the email step.** It looks like a
   bug and is not: Web3Forms would otherwise trigger its own paid integration and reject
   the send. The Worker has already verified it server-side.

## What may never happen here

- **Nothing on this site may publish an applicant.** Publication is gated in CAMT and
  raised only by the owner, per record (CAS §9.13). An application arriving does not make
  anyone publishable, and there is no automatic path from a submission to a public page.
- **Do not merge applicant data with editorial coverage.** `0001/` and `0002/` are
  published event articles that name people. Those names came from reporting, not from
  applications, and the two must not flow together in either direction — see `INTAKE.md` §6.
- **Do not add fields to the application without updating `INTAKE.md` in the same session.**
  The whole reason that document exists is that this pipeline ran for months with nothing
  written down about what it collects.

## Articles

`0001/` and `0002/` follow the CadenzaFeed article format, including the game meta block.
`0003/` is "Coming Up on Model Auctions" (2026-11-24): a walk-through of full-screen scenes in the pattern of the
first Houston Yogis article, with its own `slides.css` (the look is in the token blocks at the top) and `slides.js`
(enhancement only: with scripts off the scenes stack). It is a teaser: it links to the Media page and plays nothing,
shows four of the owner's own Lightroom edits from Canvas 2 Catwalk (`0003/images/`, metadata stripped), names the
two interview subjects by first name only on his word, and ties no person to Prairie View. The masthead does not
stick on that page (`.scenes-page`), so each scene gets the whole screen.

**Numbering is this site's own, 0001 upward (renumbered 2026-11-22).** The first two articles were
copied in from cadenzaarthouse.com under that site's numbers, 0010 and 0011; `_redirects` sends the
old addresses to the new ones with a 301. Never reuse 0010 or 0011 until the count reaches them, and
then remove their lines from `_redirects` first, because a redirect wins over a real folder.

**A new article needs four things in the same push:** its folder, a `<url>` line in `sitemap.xml`
(`lastmod` is the date of the last real change to that page, never a guess), `article-id` equal to
the folder name, and a self `canonical`. A page may name
its homepage card with `<meta name="card-label" content="Coming Soon">`.

**`sitemap.xml` is the list of stories.** The home page and Featured read it, so a story missing from it does not
show on either, and anything that rewrites the file must keep every story's line. Both pages also hold their list
in the HTML itself, for readers that do not run scripts (AI crawlers among them), so a new, renamed or removed story
changes `index.html` and `all.html` in the same push; the script redraws a list that no longer matches. A slideshow's photos are listed
in the story's own page, one `<img>` line each.

**`thumb.jpg` is 16:10, because the homepage card is.** The card frame is `aspect-ratio: 16 / 10`
with `object-fit: cover` (`style.css`, `.card-image`), so any other shape is cropped: a 1200x630
share image lost 8% off each side and clipped its own title (owner's note, 2026-11-24). Build it at
1600x1000. Keep words inside 8% margins, out of the top-left corner (the label chip covers about
30% of the width and 15% of the height there), and inside the middle 84% of the height, since the
same file is the share image and social sites crop it to about 1.91:1 from the center.

**Every story needs `og:image:alt`**: say what is in the picture, and any words printed on it. The home page card reads
its picture description from that tag. Pages that are not stories share `assets/share.jpg` (1200x630); the logo file
itself is black on transparent and vanishes on a dark preview.

**`.assetsignore` keeps the checkout out of the site.** The Worker serves the repo root, so without
it `.git/`, these `.md` files and the generated `wrangler.jsonc` are public pages (they were until
2026-11-22). `robots.txt` names the sitemap; Cloudflare adds its managed block above it.
The template and checklist are in `F:\Apps\CadenzaFeed\PUBLISHING.md`; the record model
they produce is `ARCHIVE_RECORD_SPEC.md` in CAMT.

## The media page

`/media/` is the Model Auctions media page: modeling content only, a streaming-service wrapper over the owner's YouTube
videos (contract `MEDIA.md`; `media/media.js` is mirrored line for line with cadenzaarthouse.com). **It has no masthead,
on purpose** (owner's ask, 2026-10-09): it has its own slim dark bar (Back, brand, Menu) and footer, with the bar's
slide-away and the Menu panel in `media/chrome.js` (the same file as on cadenzaarthouse.com) and the rules in
`media/chrome.css`. Do not restore the masthead there. **`media/channels.json` is written by CAMT's Channel Manager only**
(CAMT `CHANNEL_MANAGER.md`): never hand-edit it or push a change to it. Measured 2026-10-09: a lineup change published and
then undone through the manager was served by this edge as soon as Workers Builds reported success (0 s of waiting, both times).

## Where the rest lives

- `INTAKE.md` — this repo. The submission pipeline, in full.
- `EMAIL_INTAKE.md` — CAMT. What happens to the resulting mail; routes this domain at
  `restricted`, the strictest default in the ladder.
- `DOCUMENTATION_REGISTER.md` — CAMT. Every contract across every repo, and which pairs
  must be updated together.
