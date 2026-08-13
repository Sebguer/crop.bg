# crop.bg ✂️

Crop images in your browser — 100% client-side, nothing is ever uploaded.

**Live site:** https://sebguer.github.io/crop.bg/

## Features

- Drag & drop, browse, or paste (Ctrl+V) an image
- Draggable/resizable crop box with rule-of-thirds guides
- Aspect ratio presets: free, 1:1, 4:3, 3:2, 16:9, 9:16, 4:5
- Exact pixel dimensions via W/H inputs, arrow-key nudging
- Rotate 90° left/right
- Export as PNG, JPEG, or WebP with adjustable quality

## Privacy

Everything happens in your browser via the Canvas API. No server, no
uploads, no analytics — the whole app is a single static `index.html`.

## Development

There's no build step. Open `index.html` in a browser, or:

```sh
python3 -m http.server
```
