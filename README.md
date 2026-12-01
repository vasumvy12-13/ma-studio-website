# MA Studio website

Barbershop and lash studio, 3050 Woodroffe Ave, Unit 2, Ottawa ON K2J 5M9.

This is a complete static website: one `index.html` page plus a `media` folder. It needs no database, no build step and no plugins.

## Open it

Double-click `index.html` to open it in any browser (Chrome, Safari, Edge or Firefox). Keep `index.html` and the `media` folder side by side, because the page loads every photo and video from there.

## Put it online

Upload the whole folder (`index.html` and `media`) to any static web host:

- **Netlify (free, easiest):** go to app.netlify.com/drop and drag the folder onto the page. Then add the domain under Domain management.
- **Any cPanel or FTP hosting plan:** upload the contents of this folder into `public_html`.
- **Squarespace and Wix** can't host a hand-built HTML site. Host it on Netlify (or similar) and point the domain (for example mastudio.co) at it from the domain settings.

The site works on phones, tablets and desktops (checked at every width from 320 px to 1920 px).

## Folder layout

```
index.html        the website (all styles and scripts are inside)
README.md         this file
thumb.jpg         1200x630 preview image for sharing
media/
  brand/          logo (logo.png full size, logo-sm.png for the menu bar and footer), favicon, home-screen icon
  videos/         the studio film at the top of the page (book-bg), Michael's and Alison's side-by-side clips in Book Online (hero-michael, hero-alison), and a poster image for each
  barber/         gallery photos (cuts, fades, designs)
  lashes/         lash photos and Alison's portrait
  studio/         photos of the shop (About section)
  shop/           product photos (Shop section)
  map/            the Find Us street map
  team/           team headshots go here (see below)
```

## Still needed from the owner

1. **Team headshots.** Save each one in `media/team/` with exactly these names:
   `team-michael.jpg`, `team-alison.jpg`, `team-john.jpg`, `team-nick.jpg`, `team-jason.jpg`, `team-tristan.jpg`, `team-emy.jpg`, `team-lazar.jpg`.
   Use portrait photos (about 4:5, at least 800 px wide). Each photo fills its card automatically. Until then, the card shows the person's initials.
2. **Optional sharper videos.** The studio film at the top was supplied at 1280x720 and is upscaled to 1080p. A 1080p or 4K original would make it crisper, especially on phones. Michael's and Alison's clips would also benefit from 1080x1920 originals. Each replaces the file in `media/videos/` with the same name.

## Updating content

Open `index.html` in a text editor (VS Code or Notepad) and search for the text you want to change.

- **Prices:** search for the service name, for example `Haircut and Beard`. Barber prices are in the Services section and lash prices in the Lashes section. They match the Squire menu as of November 2026.
- **Hours, phone and address:** search for `Find Us`. The phone number also appears in the footer.
- **Shop products:** search for `mastudioshop`.
- **Photos:** replace a file in `media/` with a new one of the same name and a similar shape.

## Links used on the site

- Booking (Squire): https://getsquire.com/discover/barbershop/ma-studio-ottawa (each team member's card links to their own Squire page)
- Gift cards (Square): https://app.squareup.com/gift/MLYCZCG1DQAPE/order
- Online shop (Square): https://mastudioshop.square.site/
- Read Google reviews: https://search.google.com/local/reviews?placeid=ChIJb7Y2jYX9zUwRSRris2PPTL0
- Leave a Google review (not on the site, handy to text to clients): https://search.google.com/local/writereview?placeid=ChIJb7Y2jYX9zUwRSRris2PPTL0
- Google Maps: the map pin and "Open in Google Maps" open the MA Studio listing; "Get directions" starts directions to the shop
- Instagram @ma.studi0 and @ale.prolash, TikTok @ma_studi0

## Notes

- The Find Us map is drawn from OpenStreetMap data in the studio's colours. The line "Map data © OpenStreetMap contributors" must stay on the page.
- Reviews are real Google reviews, quoted word for word (some shortened).
- Videos have no sound, loop, and have picture-in-picture turned off. Each one plays only while it's on screen.
- Phones load lighter copies of the videos (the files ending in `-m.mp4`). If you replace a video, replace its `-m.mp4` copy too.

## How updates go live

- This folder is the GitHub repo `ma-studio-website`. Netlify publishes the site from its `main` branch automatically, about a minute after each change. No drag and drop needed.
- Netlify's free plan only builds private-repo changes made under a Netlify team member's GitHub account, so changes are saved under the owner's GitHub account (vasumvy12-13).
