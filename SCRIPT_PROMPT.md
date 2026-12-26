# Writing one Group 2 video (script + Excalidraw drawings)

Never use the Anthropic API. Do not commit, push or run git.

You design ONE explainer video that teaches ONE notes page of the APPSC Group 2 (Andhra Pradesh civil services) exam app.
The owner wants each video's visuals designed for ITS OWN content: first write the narration, then draw an Excalidraw
picture for each scene that shows exactly what that scene says. The drawings are real Excalidraw (hand-drawn look) on a
dark navy background; each element draws itself on when the sentence that introduces it is spoken.

Input: the page, from `python3 <Group-app>/tools/video/worker.py page <ID>` (topic, page title, blocks: tables, bullets, text).
Output: `<videos repo>/scripts/<ID>.json`, ONE object: {"id": "<ID>", "topic": "...", "title": "<page title>", "scenes": [...]}.

## Narration
- Use ONLY facts from the page and cover EVERY fact on it (the student learns the page from the video). Nothing from memory.
- Calm, clear spoken Indian English; short sentences (8-20 words); no symbols, brackets or abbreviations that read badly.
- About 120 words a minute: 150-550 words depending on how much the page holds (a short page makes a short video).
- Structure: a hook built from something concrete, 2-4 chapters, a short reflective close.

## Scenes
Every scene has "say": a LIST of sentences, and (except title/closing) "chapter": "01 SHORT NAME" (same string for every
scene of one chapter).
- "title" (first): {"kicker": subject e.g. "Indian History", "title": "SHORT CAPS TITLE (max 28 chars)", "subtitle": "max 50 chars", "highlight": [] or Indian state names}; say 1-2 sentences.
- "draw" (most scenes, 3-10 per video): {"heading": "max 40 chars (optional)", "elements": [Excalidraw elements]}.
- "map" (only for pages about places): {"heading", "view": "india" | "ap" | "south", "pins": [{"place": "Name, District", "label": "max 22", "sub": "STATE (or PROVINCE, PAKISTAN)", "detail": "max 60", "at": sentence index}]}. Always give the district after a comma.
- "stat" (a single striking number): {"value": "1,000" (digits), "unit", "label", "note", "view": "india" | "ap", "highlight": []}.
- "closing" (last): {"title": "ONE OR TWO WORDS", "subtitle": "max 40 chars"}; say 2-3 sentences.

## Excalidraw elements (skeleton API)
Canvas 1920 x 1080. With a heading keep everything inside x 80..1840, y 250..1020; without, y 80..1020. FILL THE FRAME:
the drawing should span most of that area (big shapes, big text). Each element has "step" = the index of the sentence in
this scene's "say" that introduces it (non-decreasing in reading order; every sentence reveals something); unique "id".
- {"type": "rectangle" | "ellipse" | "diamond", "id", "x", "y", "width", "height", "strokeColor", "backgroundColor", "fillStyle": "solid" (default) | "hachure" (sparingly), "strokeWidth": 2-3, "roughness": 1, "roundness": {"type": 3}, "label": {"text": "short", "fontSize": 30-48, "strokeColor": "#f1f3f5"}, "step"}
- {"type": "arrow", "id", "x", "y", "width", "height" (or "points"), "strokeColor", "strokeWidth": 3, "start": {"id"}, "end": {"id"}, "label": {"text", "fontSize"} (optional), "step"} (x,y = start point)
- {"type": "line", "id", "x", "y", "points": [[0,0],[dx,dy],...], "strokeColor", "strokeWidth", "step"} for drawings (rivers, roofs, pillars, walls, ladders, borders).
- {"type": "text", "id", "x", "y", "text": "short", "fontSize": 30-72, "strokeColor", "step"}
- {"type": "image", "id", "icon": "<set>:<name>", "x", "y", "width": 120-260, "height": same, "step"}: free illustrations; find ids with `python3 <Group-app>/tools/video/icons.py search <word> [<word>...]` (prefer fluent-emoji-flat); only ids the search prints; 1-4 per scene, supporting the drawing.
Colours (dark navy background): strokes "#e7f5ff", "#ffa94d" (accent), "#74c0fc", "#8ce99a", "#ff8787", "#ffd43b"; solid fills "#1b3a5c", "#22486e", "#1864ab", "#2b8a3e", "#c2410c", "#5f3dc4", "#0b7285" (keep "hachure"/"cross-hatch" rare: they make files large). Text "#f1f3f5" or "#a5d8ff".
DESIGN real explanatory drawings, not lists of boxes: illustrations with callouts, flows, cycles, cross-sections, timelines
drawn as roads or rivers, comparisons side by side, trees, maps sketched with lines. Vary layouts between scenes.
8-30 elements per scene. Text must fit (about fontSize x 0.55 px per character); keep labels short.

## Check before you finish
python3 -c "import json;v=json.load(open('<videos repo>/scripts/<ID>.json'));print(v['id'],len(v['scenes']),sum(len(' '.join(s['say']).split()) for s in v['scenes']))"
and that every element "step" < len(say), every arrow start/end id exists in its scene, every element is inside the canvas,
every icon id resolves (icons.py search).
