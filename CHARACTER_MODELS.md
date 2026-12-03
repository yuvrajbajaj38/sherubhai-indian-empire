# Sheru Family Character Models — v0.7.0

The playable scene now creates five distinct procedural 3D character meshes directly in Three.js. They are included in `index.html` and appear in the game without requiring a separate GLB upload.

## Character designs implemented
- **Sheru Bhai:** cream/white lion, layered pale mane, black aviator shades, white luxury suit, gold lapel details and chain.
- **Chhota Sheru:** smaller young lion, golden mane, black outfit, gold trim, sunglasses and chain.
- **Dadi Ji:** silver-grey mane with longer shoulder-length hair, purple traditional outfit, gold border, glasses and walking stick.
- **Mummy:** warm golden mane, tied-back hair silhouette, red traditional outfit with gold drape and jewellery.
- **Sister:** pink fur and shoulder-length wavy hair, purple dress with gold detailing.

## Model construction
Each character is assembled from Three.js meshes (ellipsoids, cylinders, boxes and torus details), with separate arm and leg pivots plus a tail pivot. Existing idle/walk animation code drives the limbs and tail. The family reference sheets remain in `assets/character-references/`.

## Important production limitation
These are playable, in-game procedural 3D models—not externally sculpted high-poly GLB assets. They do not yet have a professional skeletal rig, facial blendshapes, lip-sync, cloth simulation, or production motion-capture animation. The supplied reference sheets are 2D turnarounds; matching them exactly in a production character requires a sculpt/retopology/rigging pass. The game no longer relies on the earlier generic sphere-only stand-ins, but visual details are still approximations built from geometry.

## Validation
- JavaScript syntax check: passed with Node.js `--check`.
- Full browser, mobile-device, visual-fidelity and gameplay QA: not performed in this environment.
