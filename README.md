# Previz Scene Editor

**Edit an AI-generated 3D previz scene without rebuilding it, then feed the edited scene back to a video model.**

This repo holds a complete working experiment: a 9 second sci-fi previz built by an AI (Muse Ember 1.1) as simple coloured 3D shapes, a browser editor that lets a human rearrange that scene shot by shot, and the video renders that came out of feeding the original and edited scenes to Muse Video 2.

The method follows William Shen's previz approach: block the scene out with boxes, planes and capsules, one flat colour per kind of thing, animate the blocking, and let the video model take the blocking literally while it supplies the final look.

## Watch it

GitHub plays these right in the browser when you open each file.

| Video | What it shows |
|---|---|
| [videos/demo-1-editor-basics.mp4](videos/demo-1-editor-basics.mp4) | The editor in action: play, scrub, move an element, retime a keyframe, add an element, export. Narrated. |
| [videos/demo-2-editor-in-action.mp4](videos/demo-2-editor-in-action.mp4) | The drastic edit session: Crate A moved and grown 1.5x, Nova's vault retimed a full second later, a second shuttle and a teal crate stack added, the 4.5s camera swung low from the right, a klaxon and an explosion cue added, and Nova given the line “Too slow, boys.” as script text. Narrated. |
| [videos/previz-original.mp4](videos/previz-original.mp4) | Ember's original 9s previz, exactly as generated. |
| [videos/previz-v2-edited.mp4](videos/previz-v2-edited.mp4) | The same previz after editing in this editor (4 added elements). |
| [videos/muse-video-render-v2.mp4](videos/muse-video-render-v2.mp4) | Muse Video 2's render of the edited previz. |
| [videos/render-comparison-v1-vs-v2.mp4](videos/render-comparison-v1-vs-v2.mp4) | The original Muse Video render (top) against the edited-scene render (bottom), in sync. |

## Try it live

**[Open the demo scene in the editor](https://rustydrops.github.io/muse-ember-previz-scene-editor/demo/)** (GitHub Pages). It loads the edited shuttle escape scene from the demo video above (`demo/scene.json`, also kept at `scenes/scene-v3-drastic.json`), and on open it asks one question: take the quick 10 step tutorial, or just play with it yourself. Every control is live, move elements, retime keys, add your own, then export your version.

If Pages is not enabled for this repo yet, it can be switched on under Settings, Pages, source: the `main` branch, root folder. The same demo also runs from a local clone: serve the `demo/` folder over http (for example `python3 -m http.server` inside it) and open `index.html`.

## The scene: Shuttle escape

Nova (red capsule) sprints across a shuttle bay, slides behind a crate, vaults it while two raiders (orange capsules) fire energy bolts at her, and escapes up the shuttle ramp as the door slides shut. 9 seconds, 24 fps.

One flat colour per kind of thing, so the video model always knows what it is looking at:

| Colour | Meaning |
|---|---|
| `#808080` grey | Deck and floor |
| `#5f7086` slate | Structures, walls, lockers |
| `#1f9e8f` teal | Crates and props |
| `#d6d6d6` light grey | Shuttle body |
| `#ffd400` yellow | Ramp, doors, light strips |
| `#ff00e5` magenta | Energy bolts |
| `#ff2222` red | Nova, the hero |
| `#ff8200` orange | Raiders |

Full source spec: [docs/PROMPT.md](docs/PROMPT.md) and [docs/LEGEND.md](docs/LEGEND.md). The actual prompts used across the project (to Ember, to Muse Video 2, to Astra, to Luna) are collected in [docs/example-prompts.md](docs/example-prompts.md).

## What the editor does

`editor/previz-scene-editor.html` is a single self-contained page (Three.js, no build step). Open it in a browser and the shuttle scene is already loaded.

- **Viewport.** The 3D scene with the colour legend in plain English. Click an element in the scene or in the list to select it.
- **Timeline, 0 to 9s.** Every element and the camera have draggable keyframes for position, rotation, scale and visibility. Scrub or play to check the choreography at any moment.
- **Elements panel.** Move and rotate numerically, hide, duplicate, delete, or add a new box, plane or capsule in a legend colour (or any colour).
- **Camera.** Three editable camera keys with position and look-at. In Free camera mode an editor-only gizmo appears in the viewport: a violet camera body and an amber look-at diamond, both a constant easy-to-grab size on screen. Drag the body to slide the selected camera key across the deck (Shift while dragging for height, Alt for fine moves), drag the diamond to aim it, right-drag empty space to pan, and use **Set key from free view** in the Camera panel to capture your current framing as a key at the playhead. The gizmo is never saved in scene.json and never appears in exports.
- **Markers lane.** Notes pinned to the timeline in two rows, sound (violet) and effects (amber): a zap at 4.5s, a door clang at 8.7s, footsteps, impacts, ambience. Markers are notes for the render prompt, never geometry, and an optional editor-only blip can tick them during playback so you can hear your timing.
- **Script panel.** Direction beats and dialogue lines by time, with a current-line strip under the viewport showing whatever is in effect at the playhead.
- **One `scene.json` drives everything.** Import a scene by picker or drag and drop, export it back out, and the editor shows a plain-English summary of what changed versus the scene you loaded.
- **Exports.** `scene.json`, a cue sheet (Markdown, markers and script in time order, ready to paste into a video prompt), and a standalone playable HTML of the scene. The standalone carries a capture API (`window.__CAPTURE` and `window.__renderAt(t)`) so frames can be rendered deterministically, which is how the previz videos in this repo were captured. The standalone deliberately contains no marker or script data, so the video model reads only elements and camera.

## The experiment log

Honest results, including the failures.

**V1, the original.** Ember 1.1 generated the previz from the written spec alone. It was rendered by Muse Video 2 into a finished clip on the first pass of this workflow (that work happened in a companion project; the previz itself is `videos/previz-original.mp4`).

**V2, set dressing.** Four static elements were added in the editor, all in legend colours and all clear of the choreography and the camera path: Crate D (teal, left cover), Locker L and Locker R (slate, flanking the airlock), and a gantry light strip (yellow). Scene file: [scenes/scene-v2.json](scenes/scene-v2.json). Muse Video 2 rendered it with the same look prompt as V1.

Verdict on V2, from a frame-by-frame comparison at every second: **the added elements passed completely.** All four appear and read as natural set dressing, the cast stays exactly Nova plus two raiders, nothing floats, morphs or duplicates. **The render still failed overall,** for reasons in the video model, not the edit: it compressed the choreography by roughly 2 seconds (Nova is up the ramp at 5.5s instead of vaulting then), and it dropped the final beat, ending on the raiders mid-bay instead of the shuttle door closing. Both renders are in `videos/` so you can judge for yourself.

**V3, sound and a line.** The editor gained 8 more sound markers (bay ambience, boots, a crate impact, the vault effort, pursuit, ramp hydraulics, a door clang) and Nova got one spoken line at 6.6s, right after the second bolt misses: *"So long! Auf Wiedersehen!"* The line lives in the transcript as text only, and goes into the Muse Video 2 generation prompt as written dialogue. No audio file is attached, in the editor or in the render. Scene file: [scenes/scene-v3.json](scenes/scene-v3.json), cue sheet: [scenes/cue-sheet-v3.md](scenes/cue-sheet-v3.md). **The V3 Muse Video render has not happened yet:** the weekly Muse Video generation limit was reached, so it waits for the reset. Nothing in this repo claims otherwise.

**Also in the works:** a second previz scene (Canyon Glider, a glider chase across a canyon gap) built to be edited the same way, and a three-way comparison (original previz, edited previz, final render) that assembles as soon as the V3 render lands.

## Testing

The editor's marker and script features were tested by Luna (Codex, gpt-6-luna) from a written test brief: load and layout, preload counts, marker dragging and editing, script entry, export and import round trip, cue sheet contents, standalone export, playback blips, and mobile layout. Her environment could not launch a browser, so her script was run and checked by hand afterwards. Final state: 7 of 10 areas passed as written; marker dragging and note editing were retested manually and work; one real defect she exposed, sound and effect markers at the same moment stacking so the bottom one could not be grabbed, was fixed by giving the markers lane two rows, one per type. Her report is at [docs/luna-test-report.md](docs/luna-test-report.md) (it records the environment failure honestly; the retest results above are the current state).

A second, independent editor was also built from the same brief in one shot by GPT-6.3 Astra. It is sleeker (app shell, inspector pattern, searchable element list, keyboard shortcuts) and its best ideas were noted for this editor, while this one keeps the plain-English legend and the change summary in words. The comparison was a useful reminder that one-shot generation and iterated building are good at different things.

## How to use it yourself

1. Download `editor/previz-scene-editor.html` (and `editor/three.min.js` if you want it fully offline) and open the HTML in a browser.
2. The shuttle scene loads by default. Scrub the timeline, drag keyframes, add elements, drop markers, write the script beats.
3. Export `scene.json` to keep your version, and the cue sheet to brief your video model.
4. Export the standalone HTML and render it to video deterministically with the capture API, or play it and screen-record it.
5. Feed the previz video plus the cue sheet to your video model, with a look prompt describing the final style. Keep the look prompt identical between versions when you want to measure what your edit changed.

## File guide

- `editor/` the editor itself, plus the Three.js build it uses.
- `scenes/` the edited scene files (v2 set dressing, v3 sound and line) and the v3 cue sheet.
- `videos/` the demo videos, both previz captures, the V2 render and the V1/V2 render comparison.
- `docs/` the original generation spec, the colour legend, the Luna test report, and the example prompts.

## Credits

- Previz scene generated by **Muse Ember 1.1** from the spec in `docs/`.
- Editor designed and built by **Ann (Muse)** with Rusty Jordan, iterated against his QA.
- Method after **William Shen's** previz workflow.
- Video renders by **Muse Video 2**. Test pass by **Luna**. Second editor take by **Astra**.

A personal project by Rusty Jordan, shared for learning. Nothing here is posted or published anywhere else without his say-so.
