# Éternel — a digital wedding invitation

A single-file, award-calibre digital wedding invitation. One `index.html`,
zero dependencies, fonts embedded. It works offline, from a USB stick, as an
email attachment, or hosted on any static host (GitHub Pages, Netlify,
Vercel, S3…).

## What's inside

- **Wax-seal overture** — guests press an embossed wax seal; the invitation
  parts open like double doors and the names rise in.
- **Living hero** — drifting candlelight embers (dark theme) or falling
  petals (light themes), with a soft parallax as you scroll.
- **Countdown** to the ceremony, with a one-click **Add to Calendar** (.ics)
  button that works with Apple/Google/Outlook calendars.
- **Our story** timeline, **order of the day** programme with dotted
  leaders, **venue cards** with Directions + Copy-address buttons.
- **Gallery strip** — engraved placeholders until you drop in photographs.
- **RSVP form** — replies arrive by email (`mailto`) out of the box, or
  POST to any form endpoint (e.g. Formspree) if you set one.
- **Four complete colour themes** — Champagne Noir, Porcelain, Sage,
  Blush — switchable live via the swatch dots, or fixed in config.
- Scroll-reveal choreography, script marquees, engraved paper grain.
- Respects `prefers-reduced-motion`, keyboard accessible, print-friendly.

## Customising (5 minutes)

Open `index.html`, scroll to the bottom, and edit the single `CONFIG`
object inside `<script id="invitation-config">`:

| Key | What it controls |
| --- | --- |
| `couple` | Names + the monogram pressed into the wax seal |
| `wedding` | Date/time (ISO, for countdown + calendar) and display strings |
| `blessing` | The invitation wording (HTML allowed, `<em>` = accent colour) |
| `story` | Timeline entries — any number |
| `program` | Order of the day — any number of rows |
| `venues` | Venue cards — name, address, map link — any number |
| `gallery.photos` | `{ src, caption }` items; empty = engraved placeholders |
| `rsvp` | Reply-to email, optional `formAction` endpoint, deadline text |
| `details` | The "good to know" cards — dress code, gifts, hashtag… |
| `theme` | `noir` · `porcelain` · `sage` · `blush` |
| `features` | Toggle the seal intro, particles, theme switcher |

Nothing outside `CONFIG` needs to be touched. When the couple has chosen a
palette, set `theme` and turn off `features.themeSwitcher`.

### RSVP endpoints

By default replies open the guest's mail app addressed to `rsvp.email`.
For collected responses, create a free form endpoint (Formspree, Basin,
Getform…) and paste its URL into `rsvp.formAction`.

### Colour themes

Each theme is a token block at the top of the CSS (`--bg`, `--ink`,
`--accent`, `--panel-*`, `--seal`…). Duplicate any
`:root[data-theme="…"]` block to create a bespoke palette for a client.

## Licence note for template sellers

The embedded typefaces — Cormorant Garamond, Pinyon Script, Jost — are
licensed under the [SIL Open Font License](https://openfontlicense.org/),
which permits embedding and redistribution, including in commercial
products.
