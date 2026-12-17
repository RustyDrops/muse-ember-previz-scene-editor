# Example prompts used in this project

The actual prompts, as sent. Each one says what it was sent to and what came back.

## 1. The previz build prompt, sent to Muse Ember 1.1

This single written spec produced the entire original previz: the Three.js scene, the legend and the capture support the editor later relied on. The full spec is also kept as [PROMPT.md](PROMPT.md).

```markdown
# PREVIZ BUILD - Sci-fi action, ONE shot, 9 seconds

You are building a PREVIZ BLOCKOUT, not a finished world. This follows William Shen's Muse Video previz method exactly: Muse Video will later take this clip literally as its camera / position / timing reference, so coarse means FEW shapes, not thick ones.

## Hard construction rules
- Three.js only. Primitives only: boxes, flat planes, and capsules. No imported models, no textures, no gradients, no shadows fanciness, no text in the scene, no particles, no post-processing.
- One flat matte colour per KIND of thing, the same colour meaning the same thing for the whole clip:
  - Deck / floor: medium grey plane
  - Walls / airlock frame / gantry: slate blue-grey boxes
  - Crates / cover: teal boxes
  - Shuttle body: light grey boxes (simple wedge made of 2 boxes is fine)
  - Shuttle ramp + door: yellow flat planes
  - Energy bolts: magenta, SLENDER thin boxes only (a bolt is long and very thin, never a thick bar)
  - NOVA (hero, named character): RED capsule, her own colour
  - RAIDER 1 and RAIDER 2: ORANGE capsules (exactly 2, no more people than this cast: 1 red + 2 orange = 3 capsules total)
- Every person is a capsule with a small nose: a tiny cone or small box on the front of the capsule at head height, showing which way they face. The nose turns with the character.
- Anything slender or open is drawn slender or left out. Railings: omit. Door openings: leave a real gap, do not fill it.
- Nothing ever crosses the lens / camera. Keep all shapes at least 2 metres from the camera path.
- Flat matte MeshBasicMaterial (or Lambert with no lights setup needed) in exactly those flat colours. Background: near-black blue, one flat colour.

## The set, measured landmarks (metres)
- Deck: 40 long (z from -20 to +20) x 12 wide (x from -6 to +6), floor plane at y=0.
- Airlock: centred at far end, z = -19, opening 4 wide x 4 high in the back wall. Two slate door boxes slide sideways apart to open it (left door moves to x=-3, right door to x=+3).
- Cover crates: three teal boxes mid-deck: crate A at (2.5, 0, -2) size 2x1.2x1, crate B at (3.2, 0, 0.5) size 1.4x0.8x1, crate C at (-3, 0, -6) size 2x1.5x1.
- Shuttle: parked right side near camera end, nose pointing +z, body centred at (4, 0, 10), about 5 long, 2.2 wide, 2 high. Rear ramp: yellow plane from shuttle rear (z=7.4) sloping down to deck at z=5.6. Shuttle door: yellow plane at rear of shuttle that slides shut at the end.
- Overhead gantry: one slate box beam across the deck at z=-10, y=5, plus two slate posts at x=-6 and x=+6.

## Choreography, 9 seconds, deterministic
Animate by absolute time t (seconds), keyframed positions, simple easing. Characters run upright; a slide = capsule lowers (centre y drops) and tilts forward briefly; a vault = capsule arcs up and over.
- 0.0-1.0s: Airlock doors slide open. Raiders not yet visible (just inside, z=-20.5, hidden behind doors is fine, or fade not allowed - just place them inside the opening as doors open).
- 0.0-3.0s: NOVA (red) sprints from (-5, 0, 6) diagonally across the deck to (1.8, 0, -1.2) behind crate A, facing her run direction.
- 1.0-3.5s: RAIDER 1 and RAIDER 2 (orange) advance out of the airlock from z=-19 to z=-11, spread to x=-1.5 and x=+1.5, facing +z (toward Nova / camera end).
- 3.0-4.0s: Nova SLIDES the last metre into cover behind crate A: capsule drops low and tilts, ending crouched behind crate A (only top of capsule visible above crate).
- 3.5-5.5s: Raiders stop at z=-11, noses turn toward Nova's crate (rotate to face (2.5,0,-2)).
- 4.5s: BOLT 1: one slender magenta thin box streaks from Raider 1's position (y=1.4) to crate A, travel time 0.25s, then gone.
- 5.5-7.0s: Nova VAULTS crate A: arcs over it (peak y about 1.8) landing at (3.4, 0, 1.5), then sprints toward the shuttle ramp, reaching (3.8, 0, 5.4) by 7.5s.
- 6.5s: BOLT 2: one slender magenta bolt streaks from Raider 2 past Nova's path to the deck at (2.0, 0, 4.0) - a miss - travel 0.25s, then gone.
- 7.0-8.2s: Raiders turn and take two steps forward (+z 1.5m) as if starting pursuit.
- 7.5-8.7s: Nova runs UP the yellow ramp into the shuttle (capsule follows the ramp slope up, then into the shuttle body and out of sight).
- 8.7-9.0s: Yellow shuttle door plane slides shut. End on the closed shuttle, raiders mid-deck.

## Camera, placed by measured landmarks
One continuous move, no cuts:
- t=0: camera at (-4.5, 1.7, 13), looking at (0, 1.2, -6) - down the length of the deck toward the airlock.
- t=4.5: camera has dollied forward and right to (-1.5, 1.9, 7), looking at (2.0, 1.0, -2) - Nova's crate.
- t=9: camera at (1.2, 2.1, 3.5), looking at (4, 1.4, 8.5) - the shuttle, as its door closes.
Interpolate position and look-at target smoothly (smoothstep) between those keys. Nothing crosses the lens.

## Deliverables (write these files in the workspace)
1. `index.html` - the previz, playable in a browser, auto-playing the 9s loop. It must load three.js from a LOCAL file `three.min.js` sitting next to it (download three r128 minified from cdnjs with curl). No other network loads.
2. `three.min.js` - downloaded, unmodified.
3. Deterministic capture support in index.html: `window.__CAPTURE = {duration: 9, fps: 24}` and `window.__renderAt(t)` which sets the scene to absolute time t and renders one frame. The normal playback loop must use the same animation function as __renderAt.
4. `LEGEND.md` - the legend, in this exact structure: (a) colour legend: every colour and what it is; (b) cast count: 3 capsules and who each is; (c) camera: the three measured camera keys in words; (d) timeline: what happens, second by second, matching the choreography above.
5. `DONE.md` - what you built, file sizes, and how you verified it (at minimum: node or a headless check that index.html parses / the animation function exists, and the three.min.js byte size).

Do not add extra scenes, extra characters, extra shots, music, titles, or finished-world detail. Few shapes, done exactly.

```

## 2. The Muse Video 2 look prompt

The previz video goes in as the reference; this text goes in as the prompt. The wording stayed the same between the V1 and V2 renders so the only variable was the edit, and the V3 version below adds the new elements, the sound markers and the one line. The line is written dialogue in the text. No audio file is attached.

```text
A cinematic live-action sci-fi action scene set in an orbital station docking bay, photorealistic, cold industrial light with warm amber accents.

Use the camera move, the positions and the timing of the previz video.

The red capsule is Nova, a woman pilot in a scarlet flight suit with a dark visor helmet, athletic and fast. The two orange capsules are two raiders in burnt-orange armoured vac suits with helmets and plasma rifles, exactly two, no more people. The teal boxes are cargo crates with worn composite panels, including a fourth crate stacked on the left. The grey deck is a scratched steel docking bay floor. The slate boxes are the airlock and gantry in gunmetal, with two tall slate lockers flanking the airlock approach. The light grey boxes are a compact shuttle in a white and grey panelled hull. The yellow planes are amber-lit surfaces: the shuttle ramp and door, and a long amber light strip across the gantry beam. The magenta thin shapes are plasma bolts.

Sound markers and the one script line are listed in RUN.md and scene-v3.json, timed to the picture. The only dialogue, at 6.6s, Nova cheeky and out of breath: "So long! Auf Wiedersehen!"

A cinematic live-action sci-fi action scene, photorealistic, one continuous shot.
```

How the cue sheet plugs in: the editor exports every marker and script beat in time order ([../scenes/cue-sheet-v3.md](../scenes/cue-sheet-v3.md)), and those lines are pasted into the render brief with their times, so the video model places each sound and the spoken line against the picture.

## 3. The one-shot editor brief, sent to GPT-6.3 Astra

Astra was given the same requirements as the main editor (scene format, legend, timeline with draggable keyframes, elements panel, camera keys, import and export, the house style rules) plus Ember's complete scene source, and asked for one self-contained HTML file in a single reply. She returned a complete 68 KB editor in one shot. It is sleeker than the iterated editor and weaker on the plain-English parts. The lesson we took: one-shot generation is excellent at surface and structure; the iterated build won on the details that only show up when a person actually edits a scene, like markers at the same moment needing separate rows.

## 4. The test brief, sent to Luna (Codex)

Luna was handed the finished editor and a 10-area test brief: load and layout, preload counts (10 markers, 9 script beats), marker dragging, marker editing, script entry and the current-line strip, export and import round trip, cue sheet contents and ordering, standalone export contents, the playback blip, and mobile layout. Her report is [luna-test-report.md](luna-test-report.md). Writing the brief as numbered, checkable claims, each with the exact expected value, is what made her results usable even though her own browser could not run in her sandbox and the script had to be executed elsewhere.
