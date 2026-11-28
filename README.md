# christmas-tree · v17.6

An interactive 3D Christmas tree rendered on a 2D canvas — no libraries, no images, no build step. One HTML file, ~600 lines of vanilla JavaScript.

**Live demo:** https://mia-037.github.io/christmas-tree/

## What's inside

- **3D particle cone** — ~2,200 needle particles placed on a cone, rotated in world space and projected with a simple perspective transform, depth-sorted so nearer particles read brighter.
- **Helical light garland** — 5 strands × 58 coloured bulbs wound around the cone, each glowing with a cached radial-gradient sprite and its own fade rhythm.
- **Star topper** — a five-point star with a pulsing halo, four rotating rays, and a slow spin.
- **Snow, stars, ground halo** — depth-layered snowflakes, twinkling background stars, and a soft light pool at the base of the trunk.
- **Interaction** — move the pointer to nudge the rotation speed; tap or click anywhere to scatter a burst of coloured starlight.
- **Music** — a 45-second original dreamy lo-fi instrumental (`christmas-music.m4a`) loops softly, starting on the first tap or click, with a sound toggle in the top-right corner.

## Files

- `index.html` — the whole page
- `christmas-music.m4a` — background music, AAC 96 kbps (~550 KB)

## Run it locally

Open `index.html` in any modern browser. No server needed.

## Notes

- Canvas is capped at 2× device pixel ratio for sharpness without burning the GPU.
- `prefers-reduced-motion` disables the text entrance animations.
- Layout adapts to any viewport: the tree fits by height on wide screens and by width on phones.
