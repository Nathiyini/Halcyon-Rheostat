# G1362: Halcyon Rheostat

A self-contained 2D platformer and salvage-control puzzle made with HTML5 Canvas,
vanilla JavaScript, and procedurally generated Web Audio. No build step, framework,
library, or external asset is required.

## Run

Open `index.html` directly in a modern desktop browser. Click the canvas once if
the browser requires a user gesture to enable sound.

## Controls

- **A / D** or **← / →** — move
- **Space** or **W** — jump (jump buffering and coyote time are enabled)
- **Q / E** — lower / raise resistance at the nearby station
- **Mouse wheel** — adjust resistance at the nearby station
- **Drag a station dial** — set resistance while standing beside that station
- **F** — use the relief valve when standing beside it
- **P / Esc** — pause or resume
- **R** — restart the current phase
- **M** — mute / unmute
- **F2** — toggle the debug unlock for all phases

## Play

Walk between the two brass stations and watch the junction forecast. A and B pods
travel toward a shared merge; if pods from opposite belts occupy the junction
together, the run ends. Deliver the phase quota before its timer expires.

Resistance is adjustable from 0 to 1. Belt speed is `140 - 100 × resistance`
pixels per second, eased over half a second. Pressure changes by
`14 × (rA² + rB²) - 6` per second. Heavy pods add a pressure surge; the relief
valve, when present, vents pressure. Crossing the phase redline or colliding pods
ends the run. Eddies can boost belts and push the engineer; later phases add
slippery ledges, a moving span, sticking stations, a falling tide, and a closing
eddy at the final exit.

The campaign contains five coastlines with six authored, deterministic phases
each. Phases unlock in order. Each completed phase awards one to three stars
based on completion time and peak pressure; best times and stars are saved in
`localStorage` when browser storage is available.

## Implementation

- `config.js` — logical resolution, movement, belt, and pressure constants
- `levels.js` — five level moods and all 30 authored phase schedules
- `game.js` — fixed-step simulation, player physics, campaign, persistence, input
- `render.js` — Canvas scenery, animation, HUD, menus, and phase overlays
- `audio.js` — synthesized ambience and gameplay sounds
- `style.css` — responsive 16:9 presentation
- `index.html` — standalone page and classic script loading order

The game uses a 960 × 540 logical canvas scaled to the window. The engine advances
at a fixed 60 Hz and renders with `requestAnimationFrame`.

For a repeatable campaign check, open the browser developer console and run
`runHalcyonSimulationTest()`. It simulates every phase at fixed 60 Hz, including
walking to station B, adjusting its dial, walking back to A, and meeting the quota.
