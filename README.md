# Building D_Revised

A Babylon.js first-person walkthrough for `building-d-revised.glb`.

## Run locally

Open this folder in a terminal and start a local static server:

```powershell
py -m http.server 8000
```

Open `http://localhost:8000`. Browsers generally block GLB loading from a `file://` URL.

Click the view to capture the mouse. Use W A S D or the arrow keys to walk, and the mouse to look. Press Esc to release the mouse. Click a mesh to show its exported mesh name. Use Reset view to return to the starting point.

## Model notes

The supplied file is a GLB 2.0 model with one primary mesh, 11 materials, and one texture. The walkthrough enables mesh collisions and uses the exported geometry. Confirm movement around doors, interior walls, and stairs in the browser; complex architectural models may need simplified collision meshes for smoother movement.

## GitHub Pages

Place `index.html` and `building-d-revised.glb` at the repository root and enable GitHub Pages for the `main` branch and root folder. Babylon.js is loaded from its CDN, so the page needs internet access.
