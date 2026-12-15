# Photo darkroom

A website so that I can turn my sketches and photos into ASCII art, cross stitch patterns and embossed metal plates.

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

## Metal darkroom

`metal/index.html` presses a photo into a lit 3D metal plate.

- Aluminium, steel, silver, gold, brass, copper, rose gold or gunmetal, with a brushed, polished or satin finish
- Photoshop-style effects: plate, chrome, pewter or liquid metal, with a smooth or chisel hard bevel and gloss contours (linear, ring, cone, rounded steps, cove deep)
- Embossed (raised) or debossed (pressed in), as a smooth relief, a crisp stamp or engraved lines
- Rounded, square-edge, coin or tag plates, with margin and bevel
- Drag on the plate to move the light, or set its angle, height and shine
- Save a `.png`, with or without a background

## Running it

Each page is a single HTML file with no build step. With GitHub Pages on, the home page is at the root and lets you pick a tool: the ASCII page is at `/ascii/`, the stitch page is at `/stitch/` and the metal page is at `/metal/`.
