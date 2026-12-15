# Img2Font

Turn a picture of letters or numbers into a font you can install. Img2Font is free and runs entirely in your browser. Your images are never uploaded.

**Try it:** https://moggle-khraum.github.io/Img2Font/

## Quick start

Img2Font is a three-step wizard. Steps 2 and 3 unlock once an image is loaded, and you can jump between steps at any time with the step bar at the top.

1. **Image.** Drop a PNG or JPG anywhere on the page, paste one with Ctrl+V (Cmd+V on a Mac), or press **Select Files**. You can also pick a sample sheet from the "Try a sample sheet" menu. A thumbnail shows the loaded image, and the button changes to **Replace File**. The page moves to step 2 by itself once the image loads, or you can press **Next**.
2. **Sheet & shapes.**
   - Check the outlines. Each detected letter gets a blue box. If the boxes are wrong, drag a box around just the letters you want. To fix a single shape, click its box: you can give it a different letter or ignore it (see "Fixing one shape" below).
   - Under "What is on the sheet?", type the characters one row at a time, in the order they appear, from left to right and top to bottom. For example, `ABC` on one row and `abc` on the next.
   - Open **Advanced Options** if the result needs tuning (see below).
   - Use the **Letters** grid to adjust the spacing around any single letter. Leave a box blank to use the general spacing.
3. **Your font.** Give the font a name, type in "Try some text" to preview it, then download. Choose .ttf to install the font on a computer, or .woff for the web. "Copy CSS" gives you a ready-made `@font-face` rule with the font embedded.

A tilted photo is straightened automatically when it loads, as long as the tilt is about 0.3° or more.

## Advanced Options

Most sheets work with the defaults. If not, open **Advanced Options** in step 2:

- **Darkness cut-off** decides what counts as ink. **Auto** picks a value for you. Tick **Light shapes on dark** for light letters on a dark background.
- **Smoothing** and **Simplify outlines** control how rounded and how detailed the traced outlines are.
- **More options** has the speck and hole filters, the capital height, the side spacing, and whether letters in a row share one baseline.

## Tips for a good result

- Use dark ink on light paper, with letters spaced apart. Letters that touch will be merged into one shape.
- Keep the sheet flat and well lit. If the photo is tilted or shadowed, try the "Phone photo" sample to see how the settings handle it.
- Keep dots on i and j close to their letters.
- If the status says there are more shapes than characters, it usually means part of the sheet is being picked up as letters. Drag a box around just the letters.
- Use the spacing box under a letter in the Letters grid to adjust the gap on each side of it. Leave it blank to use the general spacing.

## About, credits and instructions

The header has three icons: an open book for **Instructions**, a coffee cup for **About** (which also lists the GitHub repo), and, on phones, a three-line menu that holds all of them. The footer has **About**, **Credits**, **GitHub Repo** and a link to **Scrib2Font**. The Instructions popup also opens by itself the first time you visit.

## Fixing one shape

Click a box on the picture to select it. A small panel appears under the picture:

- **Set letter** gives that shape a different character. Its label turns purple. If another shape already has that letter, fix that one too (for example, to swap two letters, set each to the other's letter).
- **Ignore shape** leaves it out, for example a logo or smudge that was counted as a letter. If the status says there are too many shapes, click the box that is not a letter. The red boxes are only the leftovers, so the extra one may be a blue box.
- **Restore shape** brings an ignored shape (drawn with a dashed grey box) back. **Reset shape fixes** clears all of them.

Shape fixes are remembered by position, so they survive small changes to the settings. Loading a new image clears them.

## Controls

- **Undo** (or Ctrl+Z / Cmd+Z) steps back through your changes, including loading an image, shape fixes, setting changes, spacing edits, and clearing.
- **Clear** removes the image, resets the settings to their defaults, clears the letter spacing, and takes you back to step 1. You can undo it.
- Your settings and letter layout are saved in your browser, so they're still there next time. Images are not saved.

## Offline use

Img2Font and Scrib2Font work without an internet connection once they have loaded once. Open the page in your browser and use the browser's "Install" or "Add to Home screen" option to keep it on your device.

## Files

- `index.html`: the Img2Font app, with its styles and code. It works on its own.
- `scrib2font.html`: Scrib2Font, a sister app that turns a picture of handwritten glyphs into a font. It works on its own and includes its font library, so it also works offline.
- `sw.js`, `manifest.webmanifest`, `icon.svg`, `favicon.ico` and the `icon-*.png` / `favicon-32.png` / `apple-touch-icon.png` images: optional helpers for offline use, installing and the page icon. Img2Font still works without them.
- `LICENSE`: the MIT License.

## Limits

- Only basic characters are supported (the Unicode Basic Multilingual Plane). Characters outside that range are skipped.
- Very large photos may be slow on older phones. The page resizes images to at most 3000 pixels on the longest side.
- Connected cursive handwriting can't be split into letters yet. Write letters apart for best results.
- Sheets photographed sideways or upside down can't be turned in the app. Rotate the picture before loading it.
- The characters that hang below the baseline (g, j, p, q and y) are built in and can't be changed.

## License

Img2Font is released under the [MIT License](LICENSE). You can use, copy, modify and share it, including in commercial projects, as long as the copyright notice and license text stay with it.
