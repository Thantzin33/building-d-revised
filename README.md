# Building D_Revised

A Babylon.js first-person walkthrough for `building-d-revised.glb`.

## Controls

- Desktop: click the view, walk with W A S D or the arrow keys, look with the mouse, and press Esc to release the mouse.
- Mobile: use the left touch pad to walk and the right touch pad to look.
- Click a visible component to inspect its mesh, material, geometry, dimensions, and available GLB extras.

The viewer uses exported geometry for wall and floor collisions. Stair treads are identified from their exported material and use automatic step-up/step-down support. Check the exported stair mesh on the target device; unusually steep, disconnected, or non-walkable geometry may need simplified collision shapes in Blender.

## Construction worker integration (initial stage)

The viewer now loads `construction-worker_ylo51t.glb` as a separate, non-colliding and non-pickable scene model after the building finishes loading. The model is uniformly scaled to an initial target height of 1.79 m, positioned near the building bounds centre at the building's lowest Y level, and its Idle animation is started when an Idle animation group is available (otherwise the first available group is started).

This is the initial asset-integration stage only. The existing first-person camera and controls remain in place; third-person player movement, follow-camera behavior, and player-based stair/collision handling have not yet been implemented. Verify the worker's visible scale, facing direction, floor placement, and animation playback in the browser before proceeding to the player-controller stage.

## Component data

The GLB includes mesh and material data, but does not include Blender layer/collection names. The component panel states this and displays the available material and geometry attributes.

## Run locally

Open this folder in a terminal and start a local static server:

```powershell
py -m http.server 8000
```

Open `http://localhost:8000`. Browsers generally block GLB loading from a `file://` URL. Babylon.js is loaded from its CDN, so the page needs internet access.
