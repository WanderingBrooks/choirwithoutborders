# Choir Without Borders

Source for [choirwithoutborders.org](https://www.choirwithoutborders.org/): a single static HTML page with no JavaScript and no build step, hosted on GitHub Pages. Pushing to `main` publishes it.

- `index.html`: the page and its styles
- `images/`: optimised WebP images
- `fonts/`: the Manrope font
- `scores/`: score downloads (ZIP)
- `.nojekyll`: tells GitHub Pages to serve the files as they are

Use relative links (`images/bird-797.webp`, not `/images/bird-797.webp`).

## Preview

    python3 -m http.server 8000

Then open http://localhost:8000.

## Add a score

1. Put the ZIP in `scores/`.
2. Save WebP previews in `images/`, 483px wide, plus 720px and 966px if the original is large enough.
3. Copy an `<li>` block in `index.html` and update the link, image names, `width`/`height` and `alt` text.
4. Desktop shows two columns of four. For more than eight scores, raise the `4` in `repeat(4, auto)`.
