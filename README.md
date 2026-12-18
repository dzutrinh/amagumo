# Amagumo 雨雲

A rooftop garden apartment on a rainy cyberpunk night, made with three.js. It is a single HTML file: no build step and no install.

The two-level timber-and-iron apartment stands on a slim tower above a fog-filled city. It has:

- a glass-roofed studio upstairs, full of plants and vines;
- an open deck with a stairwell down to the lower floor;
- a hollow balcony;
- a koi pond with ripples that react to the rain.

## Run

Browsers block ES modules on `file://`, so serve the folder over HTTP:

```bash
python3 -m http.server 8767
```

Then open <http://localhost:8767>. three.js 0.170 loads from the jsDelivr CDN, so you need an internet connection.

## Controls

| Input | Action |
|---|---|
| Left-drag / right-drag | Orbit / pan |
| Wheel | Zoom (limited to keep the apartment in frame) |
| Panel sliders | Rain intensity, wind |
| Panel toggles | Lightning, auto-rotate, rain sound, neon glow, music + volume |
| View buttons | Overview, Balcony, Room, Pond, Lower level, Hollow |
| `F` / Fullscreen | Fullscreen with all controls hidden |
| `H` / Hide | Hide the panel (☰ brings it back) |

## Music

`audio/patterns_on_the_glass.mp3` loops in the background. Browsers block autoplay, so it starts on your first tap, click or key press. It pauses when the tab is hidden.

## Phones

Open the page on a phone on the same Wi-Fi as the computer running the server: `http://<computer's LAN IP>:8767`. Hold the phone sideways. The scene fills the screen, and ☰ opens a compact panel.

Touch devices get a lighter profile:
- a 4096 px city backdrop instead of 8192 px, freed once it is uploaded to the GPU;
- 1.5× pixel ratio and no MSAA;
- half-resolution bloom;
- smaller shadow maps;
- fewer raindrops and splashes.

iPhone Safari has no element fullscreen. Use *Share → Add to Home Screen* to launch it without browser bars.

## How it's built

- **Everything is procedural.** Wood, rust, facades, ads, leaves, koi skins and the equirectangular city backdrop are painted on canvases at load time. The backdrop is also used for image-based lighting through PMREM.
- **Instancing.** Planks, beams, leaves and pots are batched into a few `InstancedMesh` draws. Leaves sway in the wind through a vertex-shader hook.
- **Rain.** The rain streaks are a camera-wrapped `LineSegments` shader. A box test in the shader stops rain under roofs and slabs while letting it fall through the open deck and balcony. Drips fall from the gutters and edges, and splashes land on the floors.
- **Pond.** A CPU wave-equation height field drives the water's normal map. Raindrops and koi wakes disturb the water. The koi wander with smoothed steering and avoid the pond walls and each other.
- **Atmosphere.** Linear fog plus drifting fog-bank sprites, lightning flashes with thunder, Web Audio rain noise, and Unreal bloom.

## Files

- `index.html`: the whole scene.
- `audio/`: background music.
