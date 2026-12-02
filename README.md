# Lightroom Classic – Catalog Archive prototype

Interactive, non-functional mock of Lightroom Classic's Library module, built for the EMAT 33310 (Human-Computer Interaction) final project. Only the proposed **Archive / Attach** feature works.

## Run it
Open `index.html` in Chrome or Safari. It works offline, so it can run from a USB drive.

## Publish on GitHub Pages
1. Create a repo and upload `index.html` (and the `thumbs/` folder if you have one).
2. Go to **Settings › Pages**, set the source to the `main` branch and `/ (root)`, then save.
3. The site will be at `https://<username>.github.io/<repo>/`.

## Add real thumbnails
The `thumbs/` folder holds 31 of Derek’s photos, named `01.jpg` to `31.jpg` (the original file names are listed in `THUMB_NAMES` in index.html). To swap one, replace the JPEG with the same number. About 400 px on the long edge keeps the page fast. Any missing file falls back to a colored placeholder.

## Performance estimate
The file sizes come from the real catalog (Nov 13, 2026): `.lrcat` 1.01 GB, `.lrcat-data` 11.96 GB, previews 19.65 GB, 61,142 photos. Each file is assumed to shrink in proportion to the photos still loaded. The launch time is a model. Time your real launch and enter it under **Estimate settings** at the top right.

## Demo controls
- Right-click a folder, then choose **Archive Folder…**
- Click **+** next to Folders, then **Archive by Date…**
- Click an archived folder, then **Attach Archive**
- Use the **Text** filter to search. Matches inside archived folders are still reported.
- **Estimate settings** also has a "Simulate disconnected archive drive" option that shows the error state.
- **Reset demo** puts everything back to the starting state.

## Presentation
`presentation.html` is the slide deck as a web page. It loads the photos from `thumbs/` and the live demo from `index.html`, so keep all three together.
- Arrow keys or Space move between slides. **N** shows speaker notes with a time budget for each slide. **T** starts or pauses the timer. **F** goes full screen. **?** lists the shortcuts.
- Highlighted yellow text is a placeholder for your own class work (persona, in-class findings, reflection, GitHub link).
- For the dropbox, open the deck in Chrome, choose File › Print › Save as PDF, and turn on Background graphics. You get one slide per page.

## Alternative solution demo
Open `index.html?alt` to see the idea that wasn't chosen: Lightroom asks which folders to load every time it starts, and you have to restart to reach anything you skipped. The presentation's alternatives slide links to it.

## Fonts
The presentation uses Montserrat (from Google Fonts). The font files are in `fonts/`, so the deck looks the same offline and on any computer. Keep that folder next to `presentation.html`. Montserrat is free under the SIL Open Font License (`fonts/OFL-LICENSE.txt`).
