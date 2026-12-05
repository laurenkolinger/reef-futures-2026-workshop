# Robotics x AI x Reef Ecology

One-page website for the Robotics x AI x Reef Ecology workshop at Reef Futures 2026: Sunday 6 Dec 2026, 1:30 to 4:00 PM local time (UTC-5), Foyer 3, Iberostar Playa Paraiso, Riviera Maya, Mexico.

The site is plain HTML and CSS with no build step, no framework, and no tracking.

## Files

- `index.html`: the whole page. Each speaker and each lab is one marked block.
- `styles.css`: colors, type (Arial), and layout.
- `assets/img/`: speaker headshots, 360 by 480 pixels (3:4 portrait); `assets/img/hero/` holds the three header photos, 1920 by 1080 pixels.
- `assets/logos/`: Reef Futures, WHOI, VICAR, and CMES logos.
- `RF26_Robotics-AI-Reef-Ecology_template.pptx`: the matching slide template (16:9, Arial, same colors).

## Add a speaker's photo, title, and bio

1. Save the headshot as a 3:4 portrait JPEG (360 by 480 pixels) in `assets/img/`, named like `girdhar-yogi.jpg`, with the whole head in frame.
2. In `index.html`, find the speaker's block (it starts with `<!-- Speaker: ` and the speaker's name).
3. Replace that block with a copy of a full block (for example, Matt Davies's) and paste in the photo file name, the lab link, the talk title, and the bio exactly as the speaker sent them. Bios stay folded behind the Read bio button.
4. A new speaker also needs a line in the Speakers menu at the top of `index.html`, linking to the block's `id`.
5. Jonathan Sauder sits last in the speaker list and the Speakers menu until he sends his headshot and bio. When his full block goes in, move it and his menu line back to the top, above Matt Davies. The schedule keeps him at 1:35 either way.

## Change the stay-in-touch form link

In `index.html`, the "Stay in touch" section holds the survey sentence and, below it, the Google Form's short link (https://forms.gle/CBqZgq2ycDATqnUM9), the same link as the QR code on the closing slides. To change it, paste the new link into both the `href` and the link text.

## Change the header photos

Put a 1920 by 1080 JPEG in `assets/img/hero/`, point one of the three `<img class="slide">` lines at it, and update the matching photo credit line.

## Publish or update on GitHub Pages

The site publishes from the `main` branch, root folder.

```bash
git add -A
git commit -m "Update workshop site"
git push
```

GitHub Pages rebuilds the site within a minute or two of each push.

To publish a fresh copy under another account: create a public repository on GitHub, push this folder to its `main` branch, then open Settings, Pages, and set the source to "Deploy from a branch", `main`, `/ (root)`.

## Preview locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000 in a browser.
