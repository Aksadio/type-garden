# Type Garden

A type generator where stems and roses grow out of the letters as you type.

- **Type** to grow a garden
- **Space** cuts the stems, so the next word grows a new garden
- **Backspace** withers the last letter
- **Enter** clears everything
- **Double-click** the canvas to plant a rose; a single click sends a butterfly
- **Ctrl/Cmd + S** saves a PNG (add Shift for SVG)
- **MP4** and **GIF** buttons (bottom right) turn what you typed into an animated file and download it
- **Poster** mode (top right) plays 7 looping motion presets; download a 1080 × 1080 MP4, a 540 × 540 GIF, or PNG frames

It is one self-contained file: plain JavaScript and canvas, no build step, no dependencies.
Letters use [Playfair Display](https://fonts.google.com/specimen/Playfair+Display) Bold and the interface uses
[DM Mono](https://fonts.google.com/specimen/DM+Mono), both loaded from Google Fonts.

## Run it

Open `index.html` in any modern browser. An internet connection is needed once for the fonts.

## Put it online with GitHub Pages

1. Push this folder to a GitHub repository.
2. In the repository, go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, pick `main` and `/ (root)`, then save.
4. After a minute the site is live at `https://<your-username>.github.io/<repo-name>/`.

## Credit

This is a remake of [Type Garden](https://type-garden.vercel.app) by Akshat Agarwal, rebuilt as a single
HTML file with Playfair Display in place of the original commercial typeface. The original design and
concept belong to its author. Check with them before using this commercially or adding a license.
