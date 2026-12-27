# Model Auctions — modelauctions.net

Fashion in Houston: runway coverage, photo features and the people who make them. A static site, part of the Cadenza Arthouse
group, served by the Cloudflare Worker `modelauctions-site` — deployed by Workers Builds on
every push to `main`. **Not GitHub Pages**, despite what this line said until 2026-09-09;
verified from live response headers, which carry no GitHub Pages signature at all.

## What is here

| Path | What it is |
|---|---|
| `index.html`, `all.html` | landing and full listing |
| `join/` | the fork — apply as a model, or hire a photographer |
| `models/` | **the model application form.** Uploads to R2, then emails. See `INTAKE.md` |
| `photographers/` | photography booking enquiry. Email only, no uploads |
| `thank-you/` | post-submission page for both forms |
| `media/` | **the Media page** — modeling content only (one channel, Fashion Shows) presented like live TV, scheduled by arithmetic over YouTube-hosted clips. The rest of the video moved to cadenzaarthouse.com/media/ on 2026-10-08; the engine is mirrored there. See `MEDIA.md` |
| `legal/terms/` | Terms of Use. Six Parts; badges mark what is in effect now vs. what waits for a feature launch. §1.6 and §1.8 describe the intake pipeline and must move with `INTAKE.md` |
| `0001/`, `0002/` | published event coverage, same article format as CadenzaFeed (numbered 0010 and 0011 until 2026-11-22; `_redirects` forwards the old addresses) |
| `0003/` | a coming-soon entry for the next feature |
| `sitemap.xml`, `robots.txt`, `_redirects`, `.assetsignore` | what search engines read, the old-address redirects, and the list of files the Worker must not serve |
| `style.css`, `assets/`, `images/` | presentation |

## Read this before touching the forms

**`INTAKE.md` is the contract for everything under `models/` and `photographers/`.**

That site collects a named person's photographs, phone number, social handle and body
measurements — the most sensitive data anywhere in the Cadenza Arthouse ecosystem. The application
form is not an ordinary contact form and must not be edited like one. In particular:

- the submit handler is **two calls, not one** (R2 upload, then notification email), and
  the failure mode between them leaves real personal data stored with nobody notified
- the age consent **admits minors** via a parent/guardian clause, and nothing downstream
  records which case a submission is
- nothing here may publish an applicant. Publication is gated in CAMT and raised only by
  the owner, per record

## Where the rest of the documentation lives

| Document | Location | Covers |
|---|---|---|
| `INTAKE.md` | this repo | the submission pipeline, what is collected, sensitivity, failure modes |
| `MEDIA.md` | this repo | the Media page: channels, the schedule math, click-to-load, the manifest |
| `EMAIL_INTAKE.md` | `F:\Apps\Cadenza Arthouse Media Tools\` | what CAMT does with the resulting mail |
| `DOCUMENTATION_REGISTER.md` | `F:\Apps\Cadenza Arthouse Media Tools\` | every contract across every repo, and which pairs must move together |

## Publishing

Articles (`0001/`, `0002/`) follow the same page format as CadenzaFeed; that convention is
documented in `F:\Apps\CadenzaFeed\PUBLISHING.md`, and the record model it produces is
`ARCHIVE_RECORD_SPEC.md` in CAMT. The home page and Featured take their list of stories from
`sitemap.xml`, so a story shows on them only once it has a line there. **Published coverage and applicant data are separate
concerns** — see `INTAKE.md` §6.
