# Gemini Watermark Remover

A single HTML file that removes visible watermarks and labels from images entirely in your browser. No uploads, no server, no internet connection required.

## Use

1. Open `index.html` in a browser (double-clicking it works).
2. Drop or paste an image.
3. Drag a box, or brush over the mark, to select it.
4. Press **Remove area**, then **Download PNG**.

## Limits

- Removes visible marks only. Gemini's SynthID signature is invisible and embedded in the image data, so it cannot be stripped in a browser.
- Works best on simple backgrounds (sky, walls, bokeh); busy textures can look soft.
- Exports at up to 1800 px on the long side.

Everything runs locally in the page — the image never leaves your machine.