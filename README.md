# Photo darkroom

A website so that I can turn my sketches and photos into ASCII art and cross stitch patterns.

Live at https://nicoleesther.github.io/PHOTO-darkroom/

## Ascii darkroom

`ascii/index.html` turns any photo into ASCII art, shaded with a full range of characters instead of just `@`.

- Drag and drop a photo, choose one from a folder, or paste a copied photo
- Character sets: Fine (about 70 characters), Classic, Blocks, Dots, Braille, Lines, Binary, or your own
- Width, brightness and contrast sliders, plus looks: dither, invert, colour, outline, sharpen, mirror, scanlines and vignette
- Paper styles: paper, dark, terminal, blueprint, sepia and riso pink
- Copy the text, or save it as `.txt` or `.png`, with or without a background
- Works on phones

## Stitch darkroom

`stitch/index.html` turns a photo into a counted cross stitch chart.

- A stitched preview on Aida fabric, and a symbol chart with a bold line every 10 stitches
- Width in stitches, 2 to 40 thread colours, and 11, 14, 16 or 18-count Aida, with the finished size and fabric to cut
- A colour key with stitch counts; tap a square to change a thread
- Save the chart or the preview as `.png`, with or without a background

## Running it

Each page is a single HTML file with no build step. With GitHub Pages on, the home page is at the root and lets you pick a tool: the ASCII page is at `/ascii/` and the stitch page is at `/stitch/`.
