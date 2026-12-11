# Building D_Revised

A Babylon.js third-person construction-worker walkthrough for `building-d-revised.glb`.

## Controls

- Desktop: click the view, walk with W A S D or the arrow keys, hold Shift to run, press Q to climb and E to descend stairs, look with the mouse, and press Esc to release the mouse.
- Mobile: use the left touch pad to walk and the right touch pad to look.
- Click a visible component to inspect its mesh, material, geometry, dimensions, and available GLB extras.

The viewer uses exported geometry for wall and floor collisions. Q/E provide a surface-probed stair assist: Q advances onto the same or a higher tread, while E advances onto the same or a lower tread. Check the exported stair mesh on the target device; unusually steep, disconnected, or non-walkable geometry may need simplified collision shapes in Blender.

## Construction worker third-person controller

The viewer loads `construction-worker_ylo51t.glb` as a separate visual character, scaled to approximately 1.79 m. A hidden collision proxy drives the character independently of the camera, while the camera follows behind the worker. Desktop controls are W/A/S/D or arrow keys to move, Shift to run, Q to climb and E to descend stairs, and mouse movement to look (click the view to capture the mouse; Esc releases it). On mobile, the left pad moves the worker and the right pad controls the view.

Idle, Walk, and Run/Sprint/Jog animation groups are selected by animation-group name when available, with blending enabled for smoother transitions. Building movement uses the collision-resolved proxy position for floor probing so stair/floor assistance does not overwrite wall, doorway, or corner collision results. Q/E stair assistance returns the worker to the previous position when no valid tread surface is found. Stair and landing geometry should still be validated in the browser because exported GLB collision meshes vary. The component information panel, mobile pads, and Reset view control are retained.

The collision proxy and camera follow are an initial browser implementation. Validate movement around walls, narrow doorways, landings, and stair transitions on the target building; unusually shaped geometry may require dedicated simplified collision meshes in Blender.
 
## Component data

The GLB includes mesh and material data, but does not include Blender layer/collection names. The component panel states this and displays the available material and geometry attributes.

## Run locally

Open this folder in a terminal and start a local static server:

```powershell
py -m http.server 8000
```

Open `http://localhost:8000`. Browsers generally block GLB loading from a `file://` URL. Babylon.js is loaded from its CDN, so the page needs internet access.
