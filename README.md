# Celebify — static preview

Offline mirror of `https://richboytech.com/celeb/` (Remedy Celebify) with refreshed portrait art.

## Run

```
python -m http.server 8090 --bind 127.0.0.1 --directory .
```

Then open http://127.0.0.1:8090/

Opening `home.html` by double-click works too; the folder links need the server.

## What's inside

- 113 pages: home, catalog (3 pages + empty state), login, register, contact, forgot-password,
  90 booking/donation/fan-card pages (celebrity ids 9-38), 8 membership cards.
- `login/`, `register/` and `dashboard/index.html` form a working static account flow backed by
  `localStorage` (no server). A new account starts **empty**: no requests, no pending, no confirmed.
  The 5 sample bookings are only loaded by the explicit "Load demo data" button on the signed-out
  screen. Login validates email + password against registered users and shows inline errors.
  The live site's `/user/dashboard` requires a real login (302 -> `/login`).
- The roster is 30 celebrities over 3 catalog pages, **10 per page** (ids 9-18 / 19-28 / 29-38).
  `?page=2` and `?page=3` work; anything past 3 lands on `book_celebrity/empty.html`.
- Counts are computed per page (`Showing 1 to 10 of 30`), not copied from the live template.
- `assets/brand/` — the Remedy Celebify logo set (see below).
- `storage/app/public/uploads/` — portrait art.
- `temp/assets/img/home-2/` — theme imagery.

## New portraits (8 featured stars)

Sourced from Wikimedia Commons (free licences), cropped to 640x684 and re-encoded.

| Celebrity | Source file |
|---|---|
| Leonardo DiCaprio | Leonardo_DiCaprio_crop.jpg |
| Taylor Swift | Taylor_Swift_at_the_Golden_Globes_2024_(Enhanced,_cropped)_2.jpg |
| Dwayne Johnson | Dwayne_Johnson-1690.jpg |
| Ariana Grande | ArianaGrande-byPhilipRomano2.jpg |
| Robert Downey Jr. | Robert_Downey_Jr_2014_Comic_Con_(cropped).jpg |
| Beyoncé | Beyoncé_at_The_Lion_King_European_Premiere_2019.png |
| Chris Hemsworth | Chris_Hemsworth_by_Gage_Skidmore_3.jpg |
| Jennifer Lawrence | Jennifer_Lawrence_at_the_83rd_Academy_Awards_crop_2-3_ratio_with_black_background.jpg |

Category tiles and the hero background now use real red-carpet / event shots (also Commons).

## Brand

The original Rich Boy Tech banner has been removed everywhere and replaced with a new mark.

| File | Use |
|---|---|
| `logo.svg` | Header in light mode, light backgrounds (navy wordmark, deep amber) |
| `logo-dark.svg` | Header in dark mode + footer + auth pages (white wordmark, gold) |
| `favicon.svg` | Favicon (all modern browsers) |
| `favicon.ico` | 16–256 px fallback for older browsers and Windows shortcuts |
| `icon-512.png` | Apple touch icon, auth page badge, PWA-scale icon |
| `brand.css` | Swaps the two logo variants off the site's `html.dark` class |

Design: a four-point spark (the "red-carpet moment") on the site's own gradient
`#0ea5e9 → #0284c7 → #f59e0b`, with the wordmark stacked under it.

Colour choices were contrast-checked, not eyeballed:

| Pairing | Ratio |
|---|---|
| Navy `#0c4a6e` on white | 9.46:1 |
| Deep amber `#b45309` on white | 5.02:1 |
| White on `#111827` (dark header) | 17.74:1 |
| Gold `#f59e0b` on `#111827` | 8.26:1 |

## Notes

- `temp/assets/img/home-2/img/slider/fm-bg.jpg` returns 404 on the live site; it is filled in here.
- The 9 service links (`video_messages`, `meet_greet`, `gallery`, `vip`, ...) 404 on the live site;
  they point to the catalog page in this mirror.
- The booking QR code stays blank until a payment method is picked — same as the live site.
- Forms (`login`, `register`, `contact`, bookings) are static; they do not submit anywhere.
- Tailwind, Lucide and Alpine load from CDN, so the first paint needs a connection; only the
  fonts fall back offline.