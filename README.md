# kk sculpt — demo build

A 3D sculpting app that runs in a phone browser. One file, no install, no build step, no
dependencies, no network: the whole app is `index.html`.

Live: https://karim-kamel-dev.github.io/kk-sculpt-demo/

<img width="390" height="844" alt="kk sculpt on a phone, mid-sculpt" src="https://github.com/user-attachments/assets/fad968cb-6484-46d4-9d73-eae26929302d">

**Status: experimental demo build, incomplete.** This is a test build published so it can be
opened on a phone and tried. Parts of it are rough, and the list below is what the file contains,
not a promise that every tool works well.

## What it can do

- Sculpting brushes with per-brush size, strength and falloff: clay, smooth, grab, inflate,
  deflate, blur and others.
- Dynamic topology, voxel remesh and subdivision to change the working mesh.
- Masking, so one region can be protected while the rest is sculpted.
- Symmetry, matcaps and background options for reading the form.
- Undo history, an object list, camera bookmarks.
- Export GLB, OBJ, PLY and STL.
- Touch and mouse input, sized for a phone screen.

## What it cannot do

- No project files. Closing the tab loses the session; only the exports above survive.
- No import of an existing mesh, no rigging, no animation, no texture painting.
- No tests, and no recovery from unusual input. A very dense mesh will slow down or crash a
  low-end phone.
- English only.
- It is not Blender: it covers part of sculpt mode and nothing else.

## How to run

- Phone or desktop: open the live link above, or open `index.html` in a browser.
- Locally: `python3 -m http.server` in this folder, then open http://localhost:8000/

There is nothing to install and no build step.

## Licence

MIT, see [LICENSE](LICENSE).
