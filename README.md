# Robotics x AI x Reef Ecology

One-page website for the Robotics x AI x Reef Ecology workshop at Reef Futures 2026: Sunday 6 Dec 2026, 1:30 to 4:00 PM local time (UTC-5), Foyer room, Iberostar Playa Paraiso, Riviera Maya, Mexico.

The site is plain HTML and CSS with no build step, no framework, and no tracking.

## Files

- `index.html`: the whole page. Each speaker and each lab is one marked block.
- `styles.css`: colors, type (Arial), and layout.
- `assets/img/`: speaker headshots, 480 by 480 pixels.
- `assets/logos/`: Reef Futures, WHOI, UVI, and VICAR logos; `assets/logos/labs/` holds lab logos.
- `RF26_Robotics-AI-Reef-Ecology_template.pptx`: the matching slide template (16:9, Arial, same colors).

## Add a speaker's photo, title, and bio

1. Save the headshot as a square JPEG in `assets/img/`, named like `girdhar-yogi.jpg`.
2. In `index.html`, find the block that starts with `<!-- Speaker: Yogi Girdhar`.
3. Replace that block with a copy of a full block (for example, Matt Davies's) and paste in the photo file name, the talk title, and the bio exactly as the speaker sent them.

## Add a lab logo or link

In `index.html`, the "Labs and programs" section has one tile per lab. To add a logo, save it in `assets/logos/labs/` and replace that tile's `<span class="lab-mark">` line with an `<img class="lab-logo" ...>` line, as in the VICAR Lab tile. To add a lab, copy a tile and change the link and names.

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
