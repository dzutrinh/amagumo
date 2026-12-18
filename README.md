# Amagumo 雨雲

A rooftop garden apartment on a rainy cyberpunk night, made with three.js. It is a single HTML file: no build step and no install.

The two-level timber-and-iron apartment stands on a slim tower above a fog-filled city. It has:

- a glass-roofed studio upstairs, full of plants and vines;
- an open deck with a stairwell down to the lower floor;
- a hollow balcony;
- a koi pond with ripples that react to the rain.

**▶ Live: <https://dzutrinh.github.io/amagumo/>.** It runs in any modern browser on desktop, Android or iPhone.

## Run locally

Browsers block ES modules on `file://`, so serve the folder over HTTP:

```bash
python3 -m http.server 8767
```

Then open <http://localhost:8767>. three.js 0.170 loads from the jsDelivr CDN, so you need an internet connection.

## Deploy

The site is served by GitHub Pages, set to *Deploy from a branch*, `main`, `/ (root)`. Every push to `main` goes live about a minute later. No build step or workflow is needed.

## Controls

| Input | Action |
|---|---|
| Left-drag / right-drag | Orbit / pan |
| Wheel | Zoom (limited to keep the apartment in frame) |
| One finger / two fingers / pinch | Orbit / pan / zoom (touch) |
| Panel sliders | Rain intensity, wind |
| Panel toggles | Lightning, auto-rotate, rain sound, neon glow, music + volume |
| View buttons | Overview, Balcony, Room, Pond, Lower level, Hollow, Upper room (inside), Lower room (inside), Kitchen |
| `F` / Fullscreen | Fullscreen with all controls hidden |
| `H` / Hide | Hide the panel (☰ brings it back) |

## Music

`audio/patterns_on_the_glass.mp3` loops in the background. Browsers block autoplay, so it starts on your first tap, click or key press. It pauses when the tab is hidden.

## Phones

Open the live link, or for a local copy use `http://<computer's LAN IP>:8767` on the same Wi-Fi. Hold the phone sideways: holding it upright shows a prompt to rotate. The panel is compact and fits the short screen. ☰ brings it back after you hide it, in fullscreen too.

Touch devices get a lighter profile:
- a 4096 px city backdrop instead of 8192 px, freed once it is uploaded to the GPU;
- 1.5× pixel ratio and no MSAA;
- half-resolution bloom;
- smaller shadow maps;
- fewer raindrops and splashes.

iPhone Safari has no element fullscreen. Use *Share → Add to Home Screen* to launch it without browser bars.

## How it's built

- **Everything is procedural.** Wood, rust, facades, ads, leaves, koi skins and the equirectangular city backdrop are painted on canvases at load time. The backdrop is also used for image-based lighting through PMREM.
- **Instancing.** Planks, beams, leaves and pots are batched into a few `InstancedMesh` draws.
- **Wind.** One GPU wind field moves everything that hangs: vine stems and their leaves, string-light wires and bulbs, and overhead cables. It combines a steady lean, gusts, a pendulum swing and a sideways flutter, scaled by how far each point hangs from its anchor. Rain slants with the gusts, drips drift downwind and fog banks drift faster.
- **Weathering.** A world-projected wear map adds scratches, dents, rusty nails, cracks, moss and lichen to the floors, so no two boards match. Some deck boards are warped, split or broken, and moss grows in the gaps.
- **Rain.** The rain streaks are a camera-wrapped `LineSegments` shader. A box test in the shader stops rain under roofs and slabs while letting it fall through the open deck and balcony. Drips fall from the gutters and edges, and splashes land on the floors.
- **Pond.** A CPU wave-equation height field drives the water's normal map. Raindrops and koi wakes disturb the water. The koi wander with smoothed steering and avoid the pond walls and each other.
- **Atmosphere.** Linear fog plus drifting fog-bank sprites, lightning flashes with thunder, Web Audio rain noise, and Unreal bloom.

## Files

- `index.html`: the whole scene.
- `audio/`: background music.
