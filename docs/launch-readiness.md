# Clarke Projects: launch readiness review

Reviewed 1 November 2026. Scope: `option-5b-scroll`, `option-5h-scroll` … `option-5l-scroll` (5A, 5C–5G archived 9 Nov 2026; 5L added 1 Dec 2026 from Ben’s choices) (added 2 Nov 2026: 5F, a copy of 5C with all works on one wall; 5G, a copy of 5E with a "See Gallery" wall in the text column; 9 Nov 2026: 5H, 5B revised with Ben’s feedback, see §5b; 5I–5K, variations of 5H; a Calendly booking button in each), the contact function (`api/enquiry.js`), deployment configuration, and the new `/privacy/`, `/accessibility/` and `404.html`. One option will become the home page of www.clarkeprojects.com. This file is internal (excluded from deployments by `.vercelignore`).

Status keys: **Done** = implemented and verified · **Prod check** = implemented, verify on the live domain · **Owner** = requires owner information · **Review** = requires external/legal review · **N/A** = not applicable.

## 1. Launch blockers (exact action)

| # | Blocker | Action | Status |
|---|---|---|---|
| B1 | Client has not chosen an option | Done 1 Dec 2026: Ben’s choices combined as Option 5L, now the home page (`index.html`) | Done |
| B2 | Visible placeholders | Supply: contact email, phone, portrait photo credit, Special Projects captions (`[city, year]`), LinkedIn URL (link currently goes to linkedin.com). **Artwork captions: Ben reviews every caption in §5a and supplies the missing ones** (Charisse Pearlina Weston title and year; Alyson Shotz title and year) | Owner |
| B3 | Privacy policy | Owner text in place (1 Nov 2026: sole proprietor, benjamin@clarkeprojects.com, 24-month enquiry retention). Still to do: set the effective date at publication; switch `ENQUIRY_TO` to Ben (the policy says only Benjamin has mailbox access; test enquiries currently go to Alexandra’s Gmail, delete them after testing); keep Vercel Firewall challenge/Bot Protection off unless the policy is updated (a challenge sets a cookie) | Owner |
| B4 | Accessibility page details | Email set to benjamin@clarkeprojects.com and phone removed (9 Nov 2026); still to set: the review date in `/accessibility/` | Owner |
| B5 | Image licences and permissions | Written permission for: the Siskind (licence pending; may not be scaled or animated without the licensor's OK; this now includes its use, scaled down, as the site's favicon and home-screen icon), every artwork image in Portfolio and on the home carousel (artist/estate/gallery or photographer, e.g. "Photo: Dan Bradica Studio." on Nguyễn; quote permission noted in the Bowers title), installation photos (sites, people shown: art handlers, LaToya hang), and the portrait photographer. The draft Portfolio sentence ("…works placed in private collections are not reproduced here…") still awaits Ben's approval | Owner / Review |
| B6 | Images | Done 2 Nov 2026 (§5). Still open: a larger Deana Lawson image from Ben (only 544×776 exists) | Owner (Lawson) |
| B7 | Email sender domain | Verify clarkeprojects.com in Resend (DNS at Squarespace, needs Ben's login), set `ENQUIRY_FROM` to an @clarkeprojects.com address and `ENQUIRY_TO` to Ben; add SPF/DKIM (Resend's records) and a DMARC record. The domain has **no SPF and no DMARC today** (checked by DNS lookup); Google Workspace mail benefits from both too | Owner |
| B8 | Calendly booking | Ben sends the link to his “complimentary consultation” event; set `calLink` in the chosen page (last script) and test a booking on the live domain. Check Calendly’s terms/data processing terms for his plan, set the privacy policy effective date, and confirm the Calendly event asks only for what is needed | Owner |

### Update 1 Dec 2026 (Ben’s reply)
- **Permissions (B5):** Ben reports the green light from galleries and artists for all images (works are editioned and credited by artist and title; a courtesy line is optional). Keep his written confirmations on file.
- **Favicon:** switched back to the CP monogram (`favicon.svg`/`.ico`, `favicon-192.png`, `apple-touch-icon.png`), so the Siskind licence no longer affects the icon. The Siskind still appears only in 5B.
- **Calendly (B8), 1 Dec 2026:** link set in all options: https://calendly.com/benjamin-clarkeprojects/30min (“30 Minute Consultation for Prospective Clients”, Zoom, name + email + 1 question, no payment). The pop-up shows Calendly full width once the link is set; tested locally with the site’s CSP (no errors). Still to do: test a real booking on the live domain; optionally hide the “Powered by Calendly” ribbon (Calendly → Branding, paid plan); the privacy policy now names Zoom too.
- **Calendly (B8):** Ben added Alexandra as admin on his paid plan. Still to do: accept the invite, create or pick the “Complimentary consultation” event (name and email only), set `calLink` in the chosen page. 5L already passes the site colours to Calendly (white background, ink text and buttons).
- **Home selection (1 Dec 2026):** Ben’s smaller selection is in: Menchelli, Frazier installation, PaJaMa, Giorno, Tillmans (John Donne / Agave), Shotz installation (his earlier numbering kept as the order). Braun, the Graham installation and Sugimoto are no longer on the home page (their files stay for the archive). The home images are now larger on desktop, capped at 640px high because Tillmans exists only at 700px.
- **Portfolio (1 Dec 2026):** Ben’s set has 16 works: the 15 before plus Tuấn Andrew Nguyễn, Air Drop Anomaly, 2023 (photo: Dan Bradica Studio), added as no. 16 from the existing `works/nguyen-*` files. Desktop grid now 4×4. Instagram: the same six pictures as before.
- **Ben’s files received (1 Dec 2026)** in `assets/images to use/` (the earlier copy is `assets/images to use 9Nov/`, both git- and deploy-ignored). Rebuilt as new web files: `works/baber-ladder-canvas` (canvas only), `works/hockney-paper-pool-sheet` (full sheet), `works/tillmans-elternbesuch` and `works/lawson-ivanpah` (now 1600px), `works/nguyen-air-drop`. Captions from the new file names: Bowers “Chandeliers of Interconnectedness (When women were birds; Quote used by permission of Terry Tempest Williams), 2022”; Warhol year 1984. Home order: Menchelli, PaJaMa, Frazier installation, Giorno, Shotz installation, Tillmans. Kept our corrections of the file names: Menchelli (not “Menchilli”), Struth “São Francisco de Xavier” (file: “Sao … Xaxier”), Johnson “Waverly” in quotation marks, Giorno and Tillmans “/”.

### Update 1 Dec 2026 (later): the Siskind back on the home page
- Ben asked to replace the home carousel with the Siskind, filling the right half like the portrait, title on hover. Done on `preview`: the whole photograph (not cropped) sits centred on a ground of its own sky grey (#DBDADC); caption "Aaron Siskind, Pleasures and Terrors of Levitation 37, 1953" on hover or tap. The carousel version is kept in `archive/site-carousel-2026-12-01/`.
- **Licence (B5) is a blocker again:** the Siskind is shown scaled to half the screen (up to 1280px wide on large screens). The only file is 937px, so it is soft on large and high-resolution screens; ask the licensor for permission and a larger file (at least 2000px). If cropping to fill the half (like the portrait) is wanted, that needs the licensor's OK too.

## 2. What changed in this review and why

| Area | Change | Status |
|---|---|---|
| Scope | Unlinked options and studies moved to `archive/` (asset paths adjusted so they still open locally) and excluded from deployments | Done |
| Security headers | `vercel.json`: Content-Security-Policy (self only; no third-party origins needed), `X-Content-Type-Options`, `Referrer-Policy`, `X-Frame-Options`/`frame-ancestors`, `Permissions-Policy`. HSTS is left to Vercel's default (custom domains get `max-age=63072000`; no `includeSubDomains`/preload added) | Done locally (CSP enforced in browser tests); Prod check |
| Indexing | `X-Robots-Tag: noindex` on every host except www.clarkeprojects.com, so the vercel.app review site is not indexed while the live domain is, with no change needed at launch. `robots.txt` (all crawlers allowed, `/api/` disallowed, sitemap) and `sitemap.xml` written for the live domain | Done; Prod check |
| SEO | Canonical `https://www.clarkeprojects.com/` on each option; Open Graph/Twitter title, description and 1200×630 preview image; JSON-LD `Organization` (with `logo-512.png`) + `Person` (with portrait) + `WebSite` using only visible facts (name, intro sentence, New York, University of Auckland, Instagram). No LocalBusiness (no street address). Favicons: `/favicon.ico`, `/favicon-192.png`, `/apple-touch-icon.png` (the Siskind, whole image scaled down; needs the licensor's OK, see B5) | Done |
| Fonts | Removed the unused inline Cormorant face (29 KB per page; the logo is an SVG) | Done |
| LCP | `fetchpriority="high"` on the Siskind (the LCP element) | Done |
| Contact form (page) | Privacy line + link in the form hint; `maxlength`; honeypot renamed so browser autofill won't fill it (it was labelled "Company", which autofill can fill, silently dropping a real enquiry); invalid fields point to the alert (`aria-describedby`); "too fast" now shows a retry message instead of being silently dropped; idempotency key per enquiry so a retry after a timeout can't send twice; posts to `/api/enquiry/` directly (avoids a 308 redirect) | Done |
| Contact form (function) | JSON only (415 otherwise), cross-site Origin refused (403), string-type checks, over-long fields refused (no silent truncation), stricter single-address email check (Reply-To can't carry extra recipients), 8 s send timeout, `Cache-Control: no-store`, idempotency key forwarded to Resend, no submission content in logs, referrer reduced to origin + path | Done (12 tests) |
| Footer | Privacy and Accessibility links (27 px targets) on every option | Done |
| Accessibility | Escape closes the phone menu and returns focus to the button; 5B and 5D portfolio tiles now announce artist and title ("…, [title, year]. View larger") like 5A/5E | Done |
| New pages | `/privacy/`, `/accessibility/`, `404.html` (same palette and type) | Done; Owner details pending |
| Tooling | `package.json` (`npm test`, Node 22.x for the function), `tests/enquiry.test.js` | Done |

## 3. Remaining findings by severity

**High**
- B5 above (image rights).
- Vercel plan: the Hobby plan's terms limit it to non-commercial personal use and Vercel's DPA covers Pro/Enterprise only. Owner position (1 Nov 2026): the site is a non-commercial presentation site. Revisit if that changes.

**Medium**
- Rate limit: the Vercel Firewall rule must match **starts with `/api/enquiry`** (the form now posts to `/api/enquiry/`; a rule on "equals /api/enquiry" no longer matches and could always be bypassed). Hobby: one rate-limit rule, fixed window 10 s–10 min, keyed by IP. Suggested: 5 requests / 10 min / IP, action 429. There is no global cap besides Resend's free quota (100 emails/day, 3,000/month), which then fails safely with the error alert.
- Services wording to confirm with Ben (approved copy unchanged): "insurance appraisals" (does Clarke Projects perform appraisals, or arrange them with qualified appraisers?) and "estate planning" (collection side only, not legal/tax advice). If he doesn't perform appraisals himself, a small wording change avoids implying a qualification.

**Low**
- CSP needs `'unsafe-inline'` because scripts and styles are inline in each page. Acceptable here (no user content is ever rendered as HTML; the form uses `textContent`). Moving scripts to files would allow a stricter policy.
- 5C wall labels are 9.5 px in perspective; the same artist/title is in each work's accessible name and the 13.5 px caption.
- Honeypot and timing are secondary controls; a targeted bot can pass them. Escalation path if spam appears: Vercel Firewall rule tightening, then Vercel Bot Protection (challenge) or an invisible challenge. Not needed now.

## 4. Legal and privacy applicability (US-facing presentation site, contact form only)

Not legal advice; facts from official sources checked 1 Nov 2026.

| Law / duty | Applies? | Why | Implemented | Open |
|---|---|---|---|---|
| CalOPPA (Cal. Bus. & Prof. Code §22575) | Yes | Any commercial website operator collecting PII (name, email) from California residents; no size threshold | `/privacy/` linked from every page footer and beside the form ("Privacy" text link = conspicuous). Covers categories, recipients, change notice, effective date, Do Not Track | Effective date, legal name (B3) |
| CCPA/CPRA | Very likely no | Thresholds: >$26.625M revenue, or 100k+ CA consumers' data, or 50%+ revenue from selling data | Policy written so it remains accurate either way | Owner confirms revenue below threshold |
| NY SHIELD Act (GBL §899-aa/bb) | Limited | Form data (name, email, message) is not "private information" unless a visitor types e.g. an SSN or health details; small-business reasonable safeguards apply to any private information held | Policy asks visitors not to send sensitive data; HTTPS; no storage on the site; mailbox access limited | Keep mailbox access limited, 2FA on Google/Vercel/Resend accounts |
| NY comprehensive privacy law | No | None in force (NY Privacy Act still in committee) | — | — |
| GDPR (Art. 3(2)) | Unlikely | English US site; "International" alone doesn't show intent to target EU people (EDPB 3/2018). Would change with EU marketing, EU language/currency, or naming EU clients | Policy states US processing and offers access/correction/deletion to everyone | Revisit if Ben markets to EU clients |
| Cookie consent (ePrivacy/GDPR) | No | No cookies, storage, analytics or third-party requests (verified in code and in Chrome/Firefox/WebKit runs: no cookies, no localStorage/sessionStorage, no service worker, no off-site requests). Vercel Firewall challenge (only if enabled) would set a security cookie | No banner | Keep Vercel Web Analytics/Speed Insights off unless the policy is updated |
| ADA Title III | Uncertain for websites | DOJ (2022) says Title III covers web services but has no technical standard; WCAG is guidance. The 2024 WCAG rule covers state/local government only | WCAG 2.2 AA as engineering target; `/accessibility/` contact page | Fill in contact details (B4) |
| Copyright / image rights | Yes | Artworks, installation photos, portrait | Captions, no client attribution, "representative" sentence | B5 |
| Fonts | OK | Jost and Cormorant Garamond are SIL Open Font License (free to embed) | — | Licensed fonts still an open design decision |

Data flow: browser → HTTPS → Vercel function (US; request logs: IP, user agent, path; retention 1 h on Hobby) → DNS lookup of the email domain only → Resend API (US; keeps message + delivery log 30 days) → mailbox (Google Workspace for clarkeprojects.com; **currently Alexandra's Gmail for testing**). Nothing stored by the site; no backups. The function logs only status codes and Resend's short reason, never the submission.

Operational duties (not code): decide a mailbox retention period and delete old enquiries; answer access/deletion requests by email; 2FA on Vercel, Resend, Google and Squarespace; Resend's DPA is part of its terms; Vercel's DPA requires Pro.

## 5. Images (done 2 Nov 2026)

Built by Claude with sharp (libvips) from the originals, now in `archive/assets/originals/` (git-ignored); the old image set moved to `archive/assets/` for the archived options. Rules kept: Siskind untouched (only renamed); Special Projects greyscale; metadata stripped; sRGB; never larger than the source.

**Convention:** `<subject>-<actual width>.webp`, so every `srcset` width matches its file. A changed image gets a new name (images are cached for a year as immutable).

| Folder | Files | Notes |
|---|---|---|
| `assets/works/` | `siskind-937.jpg`; bowers, charisse, giorno, mutu, nguyen `-600/-900/-1200`; menchelli `-640/-960/-1280`; menchelli-four `-675/-961`; mccaw `-773/-1199`; struth `-800/-1200/-1396`; sugimoto `-800/-1200/-1500`; tillmans and rg-miriam `-800/-1200/-1600`; `lawson-544` | Middle sizes new (q76); Struth re-encoded q70. Pages offer every size via `srcset`; the carousel, 5C room (zoomed), 5D wall and the print box choose by screen |
| `assets/special/` | `special-4656-1000`, `special-4657-1000`, `special-latoya-1200` | Greyscale. 4656/4657 square (the frames are square). LaToya is the full photograph (1200×1600, owner's choice 2 Nov 2026: shows the hung works); the square frame shows its centre |
| `assets/portrait/` | `benjamin-clarke-800/-1200/-1600/-2400` | q78; `sizes` follows the page height (the photo covers its half / page) |
| `assets/instagram/` | `hancock-480`, `install-8417-480`, `process-7198-480` | Square centre crops as shown before; the other three tiles reuse artwork files |
| `assets/brand/` | `logo.svg` (minified 29→11 KB, pixel-identical), `logo-512.png`, `og-image.png` (1200×630) | Link preview: logo, “Art Advisory & Collection Management”, “New York · International” on #D9E5EC |
| site root | `favicon.ico` (16/32/48), `favicon-192.png`, `apple-touch-icon.png` (180) | The Siskind, whole square image scaled down (no crop/tint/overlay), 2 Nov 2026 at Alexandra's request. Scaling needs the licensor's OK (B5); fallback: the CP monogram from the logo glyphs (git history, commit 64bb22a) |

Portfolio additions (2 Nov 2026): `works/process-7872-636/-955/-1273` (from IMG_7872.heic) and `works/wolfgang-700` (wolfgang.JPG is only 700×700). Captions: see §5a. Unused originals moved to `archive/assets/originals-unused/` (git-ignored).

Page weight after scrolling the whole page (local, Chrome): about 2.4 MB on a 390 px 3× phone and 2.1 MB at 1440 px 2× (was 5.6 MB at first load). Open: a larger Lawson image (then add `-600/-900/-1200`).

## 5a. Artwork captions (updated 2 Nov 2026, Ben to review)

Captions supplied by Alexandra on 2 Nov 2026 and now used in all options (home carousel, Portfolio list/wall/room/box, pop-ups and accessible names). **Ben must review every line** (spelling, diacritics, title, year, credit) and supply what is missing. Notes show only in the Portfolio pop-ups (5A, 5B, 5D, 5E), not on the walls, the 5C room or the home carousel. Long titles end in an ellipsis in the 5A list, the print box and on the 5C/5D walls; the full text is in the label beside the work or in the pop-up.

| Image | Artist | Title, year | Note | Status |
|---|---|---|---|---|
| `works/siskind-937` (home only) | Aaron Siskind | Pleasures and Terrors of Levitation 37, 1953 | | Review |
| `works/mccaw` | Chris McCaw | Sunburned GSP #1103 (Salton Sea), 2024 | | Review |
| `works/menchelli` | Fabiola Menchelli | Nautical, from the Parallelograms series | | Review; year missing |
| `works/nguyen` | Tuấn Andrew Nguyễn | Air Drop Anomaly, 2023 | Photo: Dan Bradica Studio. | Review |
| `works/tillmans` | Wolfgang Tillmans | Elternbesuch, 2022 | | Review |
| `works/mutu` | Wangechi Mutu | Water Woman, 2017 | | Review |
| `works/sugimoto` | Hiroshi Sugimoto | Wolf Building Rooftop, New York, 2015 | | Review |
| `works/struth` | Thomas Struth | Paradise 24, São Francisco de Xavier, Brazil, 2001 | | Review |
| `works/giorno` | John Giorno | Dial-A-Poem, 1968/2012 | Installation view. | Review |
| `works/menchelli-four` | Fabiola Menchelli | Solar, Eros, Eclipse, and Acitti, 2024 | Clockwise from upper left: Solar, Eros, Acitti, Eclipse. | Review |
| `works/lawson-544` | Deana Lawson | Approaching Ivanpah, 2023 | | Review |
| `works/bowers` | Andrea Bowers | Chandeliers of Interconnectedness (When Women Were Birds; quote used by permission of Terry Tempest Williams), 2022 | | Review |
| `works/rg-miriam` | Rico Gatson | Miriam, 2024 | | Review |
| `works/charisse` | Charisse Pearlina Weston | `[title, year]` (visible placeholder) | | **Missing: title and year from Ben** |
| `works/process-7872` | PaJaMa | Chuck Howard and Ted Starkowski, 1953 | | Review |
| `works/wolfgang-700` | Wolfgang Tillmans | John Donne / Agave, Berlin Collage, 2020 | | Review |
| `instagram/process-7198` | Joiri Minaya | Emergence I, from the Divergences series, 2020 | | Review (not shown on the site: Instagram tile) |
| `instagram/install-8417` | Alyson Shotz | Wavelength #2 | Installation view. | **Missing: title and year to confirm with Ben** (not shown on the site: Instagram tile) |
| `instagram/hancock` | Trenton Doyle Hancock | The Boys in the Hoods are Always Hard, 2023 | Installation view, Draw Them In, Paint Them Out: Trenton Doyle Hancock Confronts Philip Guston, The Jewish Museum, New York | Review (not shown on the site: Instagram tile) |

The three Instagram tiles carry no caption on the site (the grid is one link to Instagram); their captions are recorded here for the zip of artwork images and for Instagram.

## 5b. Option 5H (9 Nov 2026): images and captions, Ben to review

5H is 5B with Ben's feedback of 9 Nov 2026. Already settled in 5H: email benjamin@clarkeprojects.com (phone removed), LinkedIn https://www.linkedin.com/in/benjamin-clarke-nz/, portrait credit "Photograph: Leonardo Veloce" (shown on hover/focus), new Clients and Portfolio texts, no Special Projects section, Instagram after Contact. Calendly not built yet (owner decision).

Images: sources in `assets/images to use/` (git-ignored and not deployed, like the other originals), web copies built as in §5 (WebP q76, portrait q78; the Graham installation q62 because of the lawn texture; HEIC files converted first). New names only: `works/` bowers-chandeliers, warhol-venus, baber-ladder, struth-paradise-21, shotz-constellations, kertesz-swimmer, johnson-waverly, menchelli-nautical, hockney-paper-pool, weston-puckers, graham-fun-house, mutu-mwotaji, tillmans-elternbesuch, lawson-ivanpah, gatson-miriam, menchelli-parallax, braun-landscape, pajama-howard-starkowski, sugimoto-wolf, giorno-dial, tillmans-donne-agave; `special/` install-frazier, install-graham, install-shotz (800/1000/1200); `portrait/benjamin-clarke-veloce-800/1200/1600/2400`; `instagram/ig-1755, ig-1756, ig-1766, ig-1768, ig-1770, ig-smith-kite` (480, square centre crops). Several sources are small (Baber 530, Lawson 544, Mutu 552, Tillmans 650, Tillmans/Donne 700, Hockney 718 px wide): larger files from Ben would make the pop-ups sharper.

Decisions (Alexandra, 9 Nov 2026): keep "Installation (Private Collection, New York)"; keep both pictures of Ben (portrait and the Instagram selfie); keep the colour installation photographs; no "New York · International" in the link preview (`brand/og-image-2.png`, used by 5H–5K) and no "Location" row in Contact (5H–5K). Alexandra sends Ben the captions to confirm and asks for his Calendly link.

Captions are taken from Ben's file names, made consistent as "Artist, Title, year". Changes from the file names (Ben to confirm):

| # | Caption in 5H | Change from the file name |
|---|---|---|
| Home 1 | Fabiola Menchelli, Heliogravures from the Parallax Portfolio, 2024 | "Menchilli" corrected to Menchelli |
| Home 2 | LaToya Ruby Frazier, Installation (Private Collection, New York) | none (decision 9 Nov 2026: keep this wording) |
| Home 3 | Maurice Braun, Southern California Landscape, 1915 | none |
| Home 4 | PaJaMa, Chuck Howard and Ted Starkowski, 1953 | none |
| Home 5 | Dan Graham, Installation Project (Private Collection, New York) | none (same confidentiality check) |
| Home 6 | Hiroshi Sugimoto, Wolf Building, NYC, 2015 | comma before the year (earlier caption: "Wolf Building Rooftop, New York, 2015") |
| Home 7 | John Giorno, Dial-A-Poem, 1968/2012 | "_" read as "/" |
| Home 8 | Wolfgang Tillmans, John Donne / Agave, Berlin Collage, 2020 (for Prospect Cottage) | "_" read as "/" |
| Home 9 | Alyson Shotz, Installation (Private Collection, New York) | none (same confidentiality check) |
| 1 | Andrea Bowers, Chandeliers of Interconnectedness, 2022 | year added from the earlier caption list |
| 2 | Andy Warhol, Details of Renaissance Paintings (Sandro Botticelli, Birth of Venus, 1482) | none; **year of the Warhol print missing** |
| 3 | Alice Baber, Ladder over and under, 1972 | none |
| 4 | Thomas Struth, Paradise 21, São Francisco de Xavier, Brazil, 2001 | "Sao … Xaxier" corrected to "São … Xavier" |
| 5 | Alyson Shotz, The Silent Constellations #2, 2023 | none |
| 6 | André Kertész, Underwater Swimmer, Esztergom, 1917 | none |
| 7 | Rashid Johnson, Soul Drawing “Waverly”, 2025 | "_Waverly_" read as quotation marks |
| 8 | Fabiola Menchelli, Nautical, 2023 | none |
| 9 | David Hockney, Pool Made with Paper and Blue Ink for Book, from Paper Pools, 1980 | none |
| 10 | Charisse Pearlina Weston, the one which puckers down past the touchtone pulse of reason (Atlanta, GA, May 30, 2020), 2023 | none (lower case as given) |
| 11 | Dan Graham, Fun House for Mallin, 1999 | none |
| 12 | Wangechi Mutu, Mwotaji (The Dreamer), 2016 | none |
| 13 | Wolfgang Tillmans, Elternbesuch, 2022 | comma before the year |
| 14 | Deana Lawson, Ivanpah, 2023 | none (earlier caption: "Approaching Ivanpah") |
| 15 | Rico Gatson, Miriam, 2024 | none |

## 6. Test evidence (1 Nov 2026, local)

Environments: macOS, Chrome (stable, via Playwright), Firefox 130 and WebKit (Playwright builds; **emulated, not a real Safari/iPhone or Android device**), Node 20.19 for tests. Server: `python3 -m http.server` on the repo; CSP from `vercel.json` injected into every response in the browser runs.

| Check | Command / method | Result |
|---|---|---|
| Function tests | `npm test` | 12/12 pass: valid send (plain text, fixed recipient, Reply-To, idempotency key), international names, company domains, typos/null-MX, CRLF/comma/bracket injection, wrong types, oversize, bad JSON, 405/415/403, honeypot, missing timing, too-fast, Resend 429 and timeout (logs contain no submission), not-configured, 20 concurrent, slow DNS fallback |
| Form end to end | real pages + real function + fake Resend, 5 options × 390/1440 | too-fast message; required-field alert with focus and `aria-describedby`; real DNS refuses `gmial.con`; provider failure keeps the text; retry reuses the same key; success clears; HTML 429 page → rate-limit message |
| Layout | 7 pages × 320, 375, 390, 640 (≈200% zoom), 768, 844×390 landscape, 1024, 1440, 1920 | Chrome, Firefox, WebKit: no horizontal overflow, no clipped phone pages, no console/CSP errors, no off-site requests, no cookies/storage, one H1 |
| Automated accessibility | axe-core 4.10 (WCAG 2.0–2.2 A/AA + best practice) at 390 and 1440 | 0 violations on all 7 pages. Contrast items axe could not decide (text on gradients/images) measured from screenshots: all pass or are hidden/covered labels |
| Keyboard | Tab through each option (desktop and phone) | skip link first and visible; focus ring on every stop; no traps; phone menu opens with Enter, closes with Escape (focus back on Menu); portfolio pop-up opens by keyboard, focus on Close, Escape closes, focus returns (5A, 5B, 5D, 5E; 5C moves the camera instead) |
| Reduced motion | `prefers-reduced-motion: reduce` | home carousel does not advance |
| Performance (lab, before) | Lighthouse 12, simulated mobile (Moto G Power, slow 4G, 4× CPU), production URL | 5A: score 86, LCP 2.8 s, CLS 0.03, TBT 370 ms, 5.6 MB. 5C: 92, LCP 3.4 s, CLS 0.04, 5.5 MB. LCP element: the Siskind. Desktop 5A: 100, LCP 0.5 s. Lab only; no field data exists (no analytics, too little traffic for CrUX). TBT is not INP |

Not tested / still to do: a screen reader pass (VoiceOver on macOS and iOS: menu, pop-ups, form errors); real iPhone Safari and Android Chrome (keyboard open over the form, swipe pages); Lighthouse "after" on the preview URL.

## 7. Go live (when Ben has chosen)

1. Fill all Owner items in §1.
2. ~~Make the chosen option the home page~~ Done 1 Dec 2026: Option 5L is `index.html` (assets from `assets/`), all options and the options index are in `archive/`, `/option-…` redirects to `/`.
3. Vercel → Domains: add `www.clarkeprojects.com` (primary) and `clarkeprojects.com` (redirect to www). At Squarespace DNS set the records Vercel shows (A for the apex, CNAME `www`). Leave the MX (Google) records untouched.
4. Resend domain verification and `ENQUIRY_FROM` / `ENQUIRY_TO` (B7); redeploy.
5. Firewall rate-limit rule "starts with /api/enquiry" (§3).
6. Merge `preview` → `main` only when Alexandra says "publish".
7. Smoke test on the live domain:
   - `curl -sI https://www.clarkeprojects.com/` → 200, CSP and other headers, **no** `x-robots-tag`; `curl -sI https://<project>.vercel.app/` → `x-robots-tag: noindex`.
   - `/robots.txt`, `/sitemap.xml`, `/privacy/`, `/accessibility/` → 200; `/nope/` → 404 page; `/README.md`, `/archive/option-1/`, `/tests/enquiry.test.js` → 404.
   - `http://clarkeprojects.com` → 308 → `https://www.clarkeprojects.com/`.
   - Send one enquiry; check Gmail "Show original": SPF, DKIM, DMARC = PASS.
   - Browser console clean on the home page.
8. Google Search Console: add a Domain property for clarkeprojects.com (TXT record at Squarespace), submit `https://www.clarkeprojects.com/sitemap.xml`, inspect `/`. Bing Webmaster Tools: import from Search Console. No analytics needed.
9. AI crawlers: all allowed (search, assistants and training). If Ben prefers to opt out of **training only**, add `Disallow: /` groups for GPTBot, ClaudeBot, Google-Extended and Applebot-Extended in `robots.txt`; search visibility is unaffected. Check Vercel Firewall → Bot Management stays off (it is off by default). No `llms.txt` is needed (Google: no special files required).

**Rollback:** Vercel → Deployments → previous production deployment → "Instant Rollback" (or `git revert` on `main` and push). Environment variable changes need a redeploy to apply or undo.

**Monitoring (no analytics):** Resend dashboard (delivery failures, bounces); Vercel → Logs for `Enquiry form:` errors; a monthly test enquiry. Domain renewal at Squarespace (auto-renew on); TLS certificates renew automatically at Vercel.


### Domain switch records (prepared 1 Dec 2026, NOT applied yet)
Both domains are added in Vercel (Production; `clarkeprojects.com` 308 → `www.clarkeprojects.com`), showing "Invalid Configuration" until switch day. Use the **DNS Records** method, never Vercel's nameservers (moving DNS would drop the Google Workspace mail and Resend records).
On switch day, in Squarespace → DNS Settings:
1. Delete the Squarespace Defaults web records only (the `@` A records and the `www` CNAME to Squarespace). Keep Google Workspace MX/TXT, Resend and `_dmarc` records.
2. Add A `@` → `216.198.79.1`.
3. Add CNAME `www` → `fd265874f4a8edd4.vercel-dns-017.com`.
4. Wait for both domains to show "Valid Configuration" in Vercel (SSL is issued automatically).

## 8. Recommendation

**Engineering: ready with non-blocking follow-ups** for the options as a review site, and for launch once the image changes (§5) are made.
**Launch overall: NOT READY**, because of the owner and legal items B1–B7 (choice of option, placeholders, privacy details, image rights, email domain). Each has a single owner action listed above.
