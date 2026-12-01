# Clarke Projects website

Static site, no build step, plus one serverless function for the contact form. Hosted on Vercel: a push to `preview` gives a preview URL, `main` is production.

`/` (`index.html`) is the whole site on one scrolling page: Home, Services, About, Portfolio, Contact, Instagram. It was built from Option 5L, Benjamin’s choices of 1 Dec 2026:
- Home: the works and installation photographs in turn, all at one height, no frames (on phones the title and the images are two pages).
- Portfolio: an Instagram-style grid on large screens, a box of prints to flick through on phones; captions as artist (bold), title (italic), year; a click opens the work with its caption.
- About: the portrait (credit “Portrait: Leonardo Veloce” on hover), the biography, Instagram and LinkedIn.
- Contact: the email, the enquiry form and a “Complimentary consultation” section (under the email on large screens, below “Send enquiry” on phones) that opens Benjamin’s Calendly page in a pop-up (`calLink` in the page’s last script; `frame-src https://calendly.com` in `vercel.json`). Nothing from Calendly loads before a visitor opens it.

Old option addresses (`/option-…`) redirect to `/`.

Shared pages: `/privacy/`, `/accessibility/`, and `404.html` for unknown addresses.

All design options, the former options index and the animation studies are in `archive/` (kept in the repository, not deployed): `archive/index.html` is the last options index; 5B and 5H–5L were archived on 1 Dec 2026, 5A and 5C–5G on 9 Nov 2026 (their images point to `../../assets/`).

## Files

| Path | What |
|---|---|
| `index.html` | The site (self-contained: inline CSS, fonts and JS; images from `assets/`) |
| `api/enquiry.js` | Contact form → email via Resend (settings in Vercel environment variables, see the file header) |
| `tests/` | Contact form tests: `npm test` (Node's built-in runner, no dependencies) |
| `assets/` | `fonts.css`, `page.css` (short text pages) and the images: `works/` (artworks, several widths), `special/`, `portrait/`, `instagram/`, `brand/` (logo, link-preview image). Names are `<subject>-<width>.webp`; images are cached for a year, so a changed image needs a new name. Originals (full-size sources) are in `archive/assets/originals/` and `assets/images to use/` (both git-ignored, never deployed) |
| `favicon.ico`, `favicon-192.png`, `apple-touch-icon.png` | Browser and home-screen icons (the Siskind, scaled down) |
| `vercel.json` | Clean URLs, security headers, `noindex` on every host except www.clarkeprojects.com, caching |
| `robots.txt`, `sitemap.xml` | Written for the live domain |
| `.vercelignore` | Keeps `archive/`, `tests/`, `docs/` and this README out of deployments |
| `docs/` | Internal notes (not deployed) |

## Preview locally

```sh
npx serve .        # pages only; the contact form needs the function:
vercel dev         # pages + /api/enquiry/ (after `vercel link` and `vercel env pull .env.local`)
npm test           # contact form tests
```
