# LoP3R: Long Sequence Panoramic 3D Reconstruction

Project page, a static site with no build step.

- `index.html`: the whole page (styles and scripts inline)
- `static/img/`: figures (WebP)
- `static/pc/`: point clouds of the 3D viewer, one text file per scene (base64 of uint16 positions followed by uint8 colours)

Fonts are loaded from Google Fonts. To view locally, serve the folder (`python3 -m http.server`) and open it in a browser;
opening `index.html` from disk will not load the point clouds.
