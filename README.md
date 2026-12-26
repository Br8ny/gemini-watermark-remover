# Watermark Remover

A single-page tool that removes visible watermarks and labels from images and videos entirely in your browser. No uploads, no server, no internet connection required.

## Use

1. Open `index.html` in a browser (double-clicking it works).
2. Drop an image or video — or paste an image — onto the page.
3. **Image:** drag a box, or brush over the mark, then press **Remove area** and download a PNG.
4. **Video:** scrub to the watermark, mark it with a box or brush, then press **Remove from video** and download the WebM.

Videos replace the marked pixels in every frame using a fast surrounding-pixel fill, so they work best on simple, mostly static backgrounds. It keeps the original audio and exports a local WebM (VP9/VP8 + Opus).

## Limits

- Removes visible marks only. Gemini's SynthID signature is invisible and embedded in the image/video data, so it cannot be stripped in a browser.
- The video pass assumes a **static** watermark. A watermark that moves with the scene, rotates, or changes shape will not be removed well.
- Works best on simple backgrounds (sky, walls, bokeh, flat colour); busy textures can look soft. Video exports at up to 960 px on the long side.
- Image exports are capped at 1800 px on the long side.
- Some players/editors prefer MP4. The tool exports WebM; converting the WebM is usually straightforward.

Everything runs locally in the page — the media never leaves your machine.