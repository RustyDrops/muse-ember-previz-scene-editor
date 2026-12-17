# Previz Scene Editor Test Report

Run date: 2026-12-17 00:42:00 UTC
Browser: Playwright Chromium; editor: `/home/hatch/workspace/muse-video-previz-scifi/luna-test/editor.html`

## Results and measured evidence
- **PASS — 1. Load at 1600x1000:** canvas exists=True, canvas dimensions=[644, 362], non-blank screenshot=True; document.scrollHeight=1000, innerHeight=1000; page/console errors=none
- **PASS — 2. Preload:** Markers lane=True; marker count=10 (sound=6, VFX=4); script entries=9 (9 entries); first marker={'id': 'mk-airlock-whoosh', 't': 0, 'type': 'sound', 'name': 'Airlock door whoosh', 'note': 'heavy doors slide apart, air hiss', 'duration': 1, 'intensity': 3}
- **FAIL — 3. Marker drag:** Bolt 1 zap stored time before=4.5s, after=4.5s (scene.markers)
- **FAIL — 4. Marker edit:** Bolt 1 zap note stored as 'sharp energy crack from Raider 1'; marker counts before/add/delete=10/11/10
- **PASS — 5. Script:** added entry={'id': 'sc-mxqu3sbr-2', 't': 2, 'speaker': 'KIP', 'line': 'Testing one two.'}; playhead scrubbed to 2.1s; current-line strip='KIP\nTesting one two.'; script count after delete=9
- **PASS — 6. Round trip:** download=scene.json (10 markers, 9 script); imported markers=10, script=9; change summary='No changes yet. Anything you edit is compared here against the scene you loaded.'
- **PASS — 7. Cue sheet:** download=shuttle-escape-cue-sheet.md; Markdown heading='# Shuttle escape: cue sheet'; required rows positions={'0.00s [SOUND] Airlock door whoosh': 0, '4.50s [SOUND] Bolt 1 zap': 6, '6.50s [SOUND] Bolt 2 zap, miss': 11, '8.70s [SOUND] Shuttle door clunk': 17}; [SCRIPT]/[DIRECTION] rows=9
- **FAIL — 8. Standalone export:** download=previz-standalone.html; window.__CAPTURE=True; __renderAt=True; marker names found=['Airlock door whoosh', 'Bolt 1 zap', 'Shuttle door clunk']
- **PASS — 9. Blip toggle:** toggle checked=True; AudioContext after enable='running'; after crossing t=4.5: time=7.750s, state='running', constructor='AudioContext'; errors=none
- **PASS — 10. Mobile:** viewport width=390; document.scrollWidth=390; body.scrollWidth=390; page/console errors=none

## Console and page errors

Desktop: none
Mobile: none

## Verdicts

- PASS — 1. Load at 1600x1000
- PASS — 2. Preload
- FAIL — 3. Marker drag
- FAIL — 4. Marker edit
- PASS — 5. Script
- PASS — 6. Round trip
- PASS — 7. Cue sheet
- FAIL — 8. Standalone export
- PASS — 9. Blip toggle
- PASS — 10. Mobile

3 FAILURES
