# ASCII FLOWER — Procedural ASCII Bouquet

The original procedural Three.js bouquet is now rendered as live ASCII art. The 3D flowers, stems, leaves, camera orbit, growth/regrow behavior, and breeze animation remain code-generated; the visible output is made from characters.

## Run it
This project imports Three.js from jsDelivr, so an internet connection is required.

Do not open `index.html` directly as a `file://` URL. Serve the folder over HTTP:

### Python
```bash
python -m http.server 8000
```
Then open `http://localhost:8000/code_flower_complete/`.

### VS Code
Use the Live Server extension and open `code_flower_complete/index.html`.

## Controls
- Drag / touch drag: orbit around the ASCII bouquet
- Wheel / pinch: zoom
- Pause motion: stop or resume the gentle breeze
- Regrow: regenerate the flower geometry and arrangement
- Studio: adjust breeze strength, character brightness, and petal palette
- Reset view: restore the camera

## How it works
Three.js generates the flower geometry procedurally. `AsciiEffect` converts the rendered 3D scene into a field of text characters in real time. No pre-rendered flower image is used.
