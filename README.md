# Choir Without Borders

Source for [choirwithoutborders.org](https://choirwithoutborders.org/): a single static HTML page with no JavaScript and no build step, hosted on Cloudflare Workers. Pushing to `main` publishes it.

Only the files in `public/` are served. Keep anything that shouldn't be on the website outside that folder.

- `public/index.html`: the page and its styles
- `public/404.html`: shown for missing pages
- `public/images/`: optimised WebP images
- `public/fonts/`: the Manrope font
- `public/scores/`: score downloads (ZIP)
- `wrangler.jsonc`: tells Cloudflare which folder to serve

Use relative links in `index.html` (`images/bird-797.webp`, not `/images/bird-797.webp`). `404.html` needs links that start with `/` because it can be shown at any path.

## Preview

    python3 -m http.server 8000 --directory public

Then open http://localhost:8000.

## Add a score

1. Put the ZIP in `public/scores/`.
2. Save WebP previews in `public/images/`, 483px wide, plus 720px and 966px if the original is large enough.
3. Copy an `<li>` block in `public/index.html` and update the link, image names, `width`/`height` and `alt` text.
4. Desktop shows two columns of four. For more than eight scores, raise the `4` in `repeat(4, auto)`.
