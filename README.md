# Md Tauhidul Islam: personal website

A small, quiet personal site in plain HTML and CSS. There is no framework, no JavaScript and no build step.

Live at <https://tauhidul.vercel.app/>.

## About this site

This site gathers things that are beautiful, common and widely used (plain HTML and CSS, a single column of text, a serif typeface with an open licence, a few small icons) and presents them together in a simple, calm way. Nothing here is new or invented: no new font, language or technology.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The home page: text, links and page metadata |
| `404.html` | The page shown for addresses that don't exist |
| `fonts/` | Cormorant Garamond (regular, medium, semibold, bold) and its licence, `OFL.txt` |
| `style.css` | The design for every page. Colors and fonts are at the top, in the `:root` block |
| `photo.jpg` | The portrait shown at the top |
| `favicon.svg`, `favicon.ico` | The browser tab icon (the `.ico` is for older browsers) |
| `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `site.webmanifest` | The icon and name shown when the site is added to a phone's home screen |
| `og.png` | The picture shown when a link to the site is shared (1200 × 630) |
| `vercel.json` | Security headers and clean addresses (used by Vercel; other hosts ignore it) |
| `scripts/check-pages.py` | A small check that all pages match (see "Checking the pages"). Not published (`.vercelignore`) |
| `robots.txt`, `sitemap.xml` | Search engine instructions and the page list |
| `AUDIT.md` | A full audit of the site (security, privacy, accessibility, speed, search) with advice. Not published (`.vercelignore`) |
| `LICENSE` | Terms of use |
| `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md` | What kind of help is welcome, and how to behave |
| `SECURITY.md` | How to report a problem |
| `CHANGELOG.md` | A short history of changes |
| `.github/` | Issue and pull request templates |
| `.editorconfig`, `.gitattributes`, `.gitignore` | Editor and git settings |

## How the layout works

The page is one composition scaled from the width of the screen. Text, photo, spacing and icons are all sized in `em`, and the `em` is 3.6% of the page width (`font-size: 3.6cqw` in `.frame`). A phone and a tablet show the page filling the screen, and a desktop shows it at the largest width (`--max`, 1100px) in the middle. The proportions are identical everywhere, including a phone browser's "desktop site" view.

- To make everything bigger or smaller on all screens, change `3.6cqw` (and the matching `3.6vw` and `27.4px` fallback lines just above it).
- To let the page grow wider on big screens, raise `--max`.

## Header (switched off for now)

The site has no header at the moment: no name, no menu and no line at the top. Nothing is reserved for it, so the photo sits comfortably near the top on its own.

The name is kept as a hidden heading (`<h1 class="sr-only">`) on the home page, for search engines and screen readers.

**To bring the header back**, paste the block below at the very top of `.frame`, just above `<main>`, on every page. Nothing else needs to change: the page makes room for it by itself, and the photo and text move down by exactly the header's height. The styles for it (`.site-header`, `.brand`, `.menu`) are still in `style.css`. It looks the same on desktop, tablet, phone and a phone browser's desktop view: a thin line with a small bold name on the left and a plain row of links on the right, with a fine hairline underneath. There is never a hamburger button.

```html
<header class="site-header">
  <a class="brand" href="/">Md Tauhidul Islam</a>
  <nav class="menu" aria-label="Main">
    <ul>
      <li><a href="/" aria-current="page">Home</a></li>
      <li><a href="/writing">Writing</a></li>
    </ul>
  </nav>
</header>
```

Mark the current page's link with `aria-current="page"` and add one `<li>` per page. The hidden `<h1>` can stay when the header comes back; the header's name link is not a heading, so the page keeps exactly one.

## Adding a page

1. Copy `404.html` to a new file, for example `writing.html`. Change the `<title>`, and in `<main>` change `class="page center"` to `class="page"` (the `center` part is only for the 404 message).
2. Replace the content of `<main>`. For plain paragraphs use `<section class="text"><p>...</p></section>`. For a list of items use the `.list` pattern described at the bottom of `style.css`.
3. Keep the footer as it is: **every page except the home page has the home icon first**, then LinkedIn and email, with no "Contact" label. The home page has no home icon.
4. Link to the new page from the home page's text (see below), and add its address to `sitemap.xml`.
5. Bump `site-version` and add a line to `CHANGELOG.md`, then commit. On Vercel the page is available at `/writing` (without `.html`).

The footer is repeated in each page because there is no build step. If the site grows to many pages, a static-site generator can share it; until then, copy and edit keeps things simple.

### How to link to pages without crowding the site

- **One to three pages:** link them inside the home page's own words, as plain underlined links, for example "I also write a few notes." This feels like part of the writing, not a menu.
- **More than that:** make one quiet index page (for example `/more`) in the `.list` style, and link only that from the home page. The home page stays the same however many pages there are.
- **Icons are only for things everyone recognises:** home, LinkedIn, email and, at most, one more profile. Keep the row to four icons or fewer, and don't make icons for pages: nobody can guess what an icon for "Writing" means.

The icons are thin lines with square corners in bright blue (`--icon` in `style.css`; other colours that were tried are listed under "Footer icon colour" below), with no box behind them and only a small gap between them. The house is drawn in the same thin line as the envelope and the letters, and all three symbols are sized and centred the same way, so keep that if you change one:

```html
<a class="icon" href="/" aria-label="Home">
  <svg viewBox="0 0 24 24" aria-hidden="true">
    <path class="cut" d="M5.61 12.01 L12 7.41 L18.39 12.01 M7.86 10.9 L7.86 16.6 L16.14 16.6 L16.14 10.9"/>
  </svg>
</a>
```

## Footer icon colour

The footer icons (home, LinkedIn, email) take their colour from one line in `style.css`, the `--icon` variable at the top. It is bright blue, `#0099ff`, the only colour on the page. On 2026-12-15 the text colour and the link colour were tried; blue was kept because it is the one quiet touch of colour and it marks the icons as things to click.

**To try another colour**, change only that one line (for example `--icon: #1d1c1a;` for the text colour), then raise `site-version` in every page (for example to today's date with a new letter), run `python3 scripts/check-pages.py`, and publish. Nothing else needs to change: the shapes, sizes and tap area stay exactly the same. **To go back to blue**, put `#0099ff` back. The page as it was with the blue icons is also in commit `784342e` (site version `2026-11-22-d`).

Colours tried so far, on the off-white background `#faf8f4` (contrast is a ratio; 3 or more is comfortable for icons, 4.5 for text):

| Colour | Value | Contrast | Notes |
|---|---|---|---|
| Bright blue | `#0099ff` | 2.8 | Current. The only colour on the page; light and thin. Accepted by the owner |
| Text colour | `#1d1c1a` | 16.1 | Clearest and calmest, but heavier and the page loses its one colour |
| Link colour | `#57534c` | 7.2 | A softer warm grey; tried for a few minutes |
| Caption grey | `#6f6a60` | 5.1 | Previewed only |

Golden, translucent and "jelly" colours, and a bright honey-like finish, were previewed and tried on 2026-12-12; they were too faint or too heavy at icon size, so they were taken out again (the tried versions are in the git history).

## Photo

- The portrait is a CSS background (`.portrait` in `style.css`), not an `<img>`, so it can't be saved by pressing and holding on a phone or by dragging it out. This stops casual saving only: anyone can still take a screenshot or find the file through the browser's developer tools.
- Use a **6:7 portrait** image (for example 1100 × 1283 px), saved as a real JPEG with location and camera information removed. The current file has none. Check any new photo before adding it, because phone photos usually carry the camera model, the time and sometimes the place.
- Link previews use `og.png` (a plain card with the name), not the photo, so the portrait isn't passed around when the link is shared.

## Security and fallbacks

- `vercel.json` sets a strict Content-Security-Policy and related headers. The same policy is also in a `<meta>` tag in each page, so it applies on hosts that ignore `vercel.json`.
- The site loads nothing from third parties: the font is served from this repository too, so no visitor's address is sent to Google. It sets no cookies and uses no analytics.
- The page works without JavaScript (it uses none), without the web font (a similar serif already on the device is used), and in browsers without container units (a viewport-based size is used instead).
- The Content-Security-Policy also lets the page read its own `site.webmanifest` (`manifest-src 'self'`).
- If you add anything new (a script, an embed, a font from another host), the Content-Security-Policy in `vercel.json` and in every `.html` file has to allow it, otherwise the browser will block it.

## Privacy

- The only contact details on the site are the LinkedIn profile and the email address in the footer. No phone number, home address or similar details are published.
- Before adding a file, check it for hidden information (photo metadata, document properties). Files in this repository are public while the repository is public.

## Fonts

Cormorant Garamond is served from `fonts/` as small `.woff` files that hold only the Latin letters, numbers and common punctuation. If a page ever needs other characters (for example accented capitals beyond Latin-1, or another script), the files need to be re-made from the full fonts at <https://fonts.google.com/specimen/Cormorant+Garamond>, or those characters will show in the fallback serif. When you change fonts, keep `OFL.txt` next to them.

## Icons and the share picture

The "T" icon is a Cormorant Garamond capital (bold, the same family as the site; the thin text weight turned faint and blurry at icon sizes) drawn as a path, so it looks the same on every device. It is dark (`#1d1c1a`) on the site's off-white (`#faf8f4`), with a fine hairline (`#c8c2b6`) round the browser-tab version so the pale square doesn't disappear into a light tab. The share picture `og.png` uses the same typeface as the site. To change the wording on the share picture, edit and re-export it at 1200 × 630, then raise `site-version`. Social apps keep old previews for a while; the Facebook Sharing Debugger and LinkedIn Post Inspector can refresh them.

## Moving to another host or a custom domain

1. Change the address everywhere it appears: `canonical`, `og:url`, `og:image`, `twitter:image` and the `url` in the structured data in `index.html`, the `Sitemap:` line in `robots.txt`, `sitemap.xml`, and the "Live at" line above. `python3 scripts/check-pages.py` reports any place still using a different address.
2. `vercel.json` only works on Vercel. On another host, set the same headers there (Netlify and Cloudflare Pages use a `_headers` file): the Content-Security-Policy including `frame-ancestors 'none'`, `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy`, `Permissions-Policy`, `Strict-Transport-Security`, `Cross-Origin-Opener-Policy`, and for `/photo.jpg` `Cross-Origin-Resource-Policy: same-origin` and `X-Robots-Tag: noimageindex`. The Content-Security-Policy `<meta>` in each page keeps working without them.
3. Make sure addresses without `.html` (for example `/writing`) open on the new host before adding pages.
4. Turn on HTTPS and redirect `www` and the bare domain to one of them. Note that `Strict-Transport-Security` here has `includeSubDomains`, so every subdomain of the new domain must support HTTPS.
5. When the old Vercel or Netlify project is deleted, also remove any DNS record that still points to it, so nobody else can claim that address.
6. Ask LinkedIn Post Inspector and the Facebook Sharing Debugger to refresh the link preview, and submit the new `sitemap.xml` in Google Search Console.

## Checking the pages

Before pushing, run this in the project folder:

```
python3 scripts/check-pages.py
```

It changes nothing. It checks that every page other than the home page has the home icon first in the footer, that the home icon is identical everywhere, that `site-version` and the security policy match on all pages, that the header is on every page or none, that linked files exist, and that `sitemap.xml` lists every page, and that the site's own address is the same everywhere. It prints "All good" or a list of what to fix. It needs only Python 3.

## Checking which version is live

Every page has `<meta name="site-version" content="...">` in its `<head>`. To see which version a browser is really showing, open the page's source (on a phone, type `view-source:` in front of the address) and look for that line. If it doesn't match the one in this repository, you are looking at an older deployment or a cached copy. Change that value whenever you publish a visible change.

## Running locally

Run `python3 -m http.server` in this folder and open the address it prints. Opening `index.html` directly from disk will not show the photo or styles, because pages use root-relative addresses and a security policy.

## Deploying

Any static host works. On Vercel, import the repository and leave the framework preset as "Other"; no build command or output directory is needed. If the site moves to another address, update the `canonical`, `og:url`, `og:image` and structured-data lines in `index.html`, and `robots.txt` and `sitemap.xml`.

## License

All rights reserved. See [LICENSE](LICENSE).

## Credits

Built with the help of [Claude](https://claude.com), an AI assistant made by [Anthropic](https://www.anthropic.com). Claude helped write the code and the text; the photo, the design decisions and the final say are Tauhidul's.
