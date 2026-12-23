# Universal Gesture Interface

Gesture Studio is a browser-based interaction concept for exploring technical models and arranging objects through natural hand movement. It includes a mouse-first 3D model explorer and a draggable 2D canvas, with optional webcam input.

## Features

- 13 procedural 3D study models, including engines, vehicles, anatomy and biology
- Orbit, zoom, model selection, part separation and auto-rotation controls
- A 2D canvas with movable starter objects, photo import, zoom and keyboard controls
- Optional camera input with hand tracking loaded from MediaPipe when enabled
- Dark and light themes, responsive layout and accessible button labels

## Run locally

This is a static site. From the project folder, start any local web server, for example:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`. The 3D renderer and optional hand tracker load from public CDNs, so an internet connection is needed. Webcam access requires HTTPS or localhost and browser permission.

## Deploy with GitHub Pages

In the repository settings, open **Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, and save. GitHub Pages will serve `index.html` and its CSS and JavaScript files.

## Project files

- `index.html` — page structure and app controls
- `styles.css` — responsive dark studio interface and light theme
- `app.js` — Three.js model viewer, canvas interactions and optional hand tracking

