# 302comedy.com

Static site on GitHub Pages (`main`, root). No build step for the design:
edit `index.html`, `montana/index.html`, `bay-area/index.html`, `styles.css`, `site.js` directly.

## Show listings

`build.js` reads live, listed events from the Eventbrite API and rewrites the
blocks between `<!-- shows:start … -->` and `<!-- shows:end -->` in both
pages. Montana shows get poster cards, everything else a compact
"Outside Montana" list. `.github/workflows/update-events.yml` runs it every
four hours and commits when something changed.

- Secrets: `EVENTBRITE_API_TOKEN`, `EVENTBRITE_ORG_ID` (repo Actions secrets).
- A show a venue tickets itself goes in `manual-events.json` (fields are
  listed in `build.js`).
- If Eventbrite is unreachable the job fails and the pages are left alone;
  `site.js` hides shows that have ended.
- The workflow re-enables itself on every run, because GitHub turns off
  scheduled workflows after 60 quiet days (that stopped the old one in
  June 2026).
- Ticket links carry `aff=302site`, so Eventbrite's channel report shows
  orders that came from the site.

`npm run check` prints what would be listed without writing.

## Mailing list

Forms post to the Kit form "302 Comedy site signup (302comedy.com)"
(`10228317`, no confirmation email). They ask for an email and a ZIP code
(since 2026-11-26; before that, a town from a fixed list). The ZIP goes in
Kit's custom field "Zip code" (`zip_code`), and `site.js` works out a town
tag from it (`TOWNS`), so each signup still gets two Kit tags:

| Tag | ID |
|---|---|
| 302 site signup (homepage forms) | 26302972 |
| 302 Montana ads signup (`/montana/`) | 26302973 |
| 302 Bay Area ads signup (`/bay-area/`) | 28051823 |
| Great West Engineering Holiday Trivia Dec 15 2026 Signups (`/gwe/`) | 27425283 |
| Town - Helena | 26302974 |
| Town - Townsend | 26302975 |
| Town - Missoula | 26302976 |
| Town - Bozeman | 26302977 |
| Town - Elsewhere in Montana | 26302978 |
| Town - Outside Montana | 26302979 |
| Town - Bay Area (always with Outside Montana) | 28051830 |

The ZIP is the real record and the town tags are a convenience. Only
signups from 2026-11-26 on (and buyers who answered the checkout ZIP
question) have a ZIP they typed. Older subscribers were filled in that day
with stand-ins: ticket buyers got the ZIP of the venue they bought for and
the tag of that town, and the 2026-11-22 to 26 signups who picked a town
got its most populous ZIP (Helena 59601, Townsend 59644, Missoula 59801,
Bozeman 59718). Those say which town, not where the person lives. To send a show's email, use the town tag, or filter on
the ZIP field for a town without a tag. To give a new town its own tag,
create it in Kit and add a row to `TOWNS` in `site.js`.

A page for one night's handbills is a copy of `montana/index.html` in its
own short folder, with a new Kit tag in `data-source` and its own
`data-lead`, added to `PAGES` in `build.js` so its show list stays current.
`/gwe/` is the first (a company party's trivia night, 2026-12-15).

`site.js` and `styles.css` are loaded with `?v=N`; bump it when a change
to them must reach visitors together with the HTML.

## Ads

`/montana/` is the landing page for the Montana list ads and `/bay-area/`
for the Bay Area ones (both noindex; ad images in `ads/`). A Bay Area ZIP on
any form gets "Town - Bay Area" as well as "Town - Outside Montana", because
the Montana emails leave out the second one. All pages load Meta pixel `317548785478560`; a confirmed signup fires `Lead`
with `content_name` `302-site-hero`, `302-site-band`,
`302-montana-ads` or `302-bayarea-ads`.
Campaign details and results live in `../auto-comedy-producer-bot/ads_log.md`.
