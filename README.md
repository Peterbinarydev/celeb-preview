# Celebify — static preview

Offline mirror of `https://richboytech.com/celeb/` (Remedy Celebify) with refreshed portrait art.

## Run

```
python -m http.server 8090 --bind 127.0.0.1 --directory .
```

Then open http://127.0.0.1:8090/

Opening `home.html` by double-click works too; the folder links need the server.

## What's inside

- 51 pages: home, catalog, login, register, contact, forgot-password,
  32 booking/donation/fan-card pages (ids 9-20), 8 membership cards.
- `storage/app/public/` — logos and portrait art.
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

## Notes

- `temp/assets/img/home-2/img/slider/fm-bg.jpg` returns 404 on the live site; it is filled in here.
- The 9 service links (`video_messages`, `meet_greet`, `gallery`, `vip`, ...) 404 on the live site;
  they point to the catalog page in this mirror.
- The booking QR code stays blank until a payment method is picked — same as the live site.
- Forms (`login`, `register`, `contact`, bookings) are static; they do not submit anywhere.