# env — a living application

One fixed link, a page that keeps improving: https://doigtman.github.io/portail/

The link given in the application form, https://doigtman.github.io/cantor-trajectory-watermarking/, still works: it redirects here and keeps `?v=<id>`.

Each visit lands at random on one of 7 versions of "env" (the application form as its reader sees it), each through a different filter. Each version is a node; `?v=<id>` opens a given node.

| id | filter | text |
|---|---|---|
| blueprint | blueprint | standard |
| old-print | sepia + grain | standard |
| night-scan | grayscale + scanlines | standard (without the closing belief) |
| more-than-smart | duotone | standard + "why a link" (deadline turned into an advantage) |
| land-video, land-youtube | wavy, rotating hues (one button in the list of nodes: "I've already taken acid ;)") | two sibling instances, reached through branch `land`: standard + short note + spirituality sentence in the middle of the impact answer (a concern, like science or personal development, and neuroscience; "sober meditation"), clickable one time in two, which opens in place the video hosted here (`media/sober-en.mp4`) or its YouTube link + "Welcome to Self-Evolving Land" sign |
| art-nouveau | Art Nouveau | as more-than-smart + the "more than optimal" oxymoron-pleonasm |
| delacroix | after Delacroix | as art-nouveau |
| fusion-text | none | "Copying graphs: from sums to products" (the car in the plane), as text |
| fusion-picture | none | the same, as an illustration |

**Graph fusion box.** blueprint and old-print carry the "copying graphs" text directly in a box. night-scan, more-than-smart and both land instances carry the same box in short, with two arrows (to fusion-text and fusion-picture) and a **random-mystery** button. art-nouveau and delacroix have no box.

**Why a link, in two languages.** The "why a link" section (more-than-smart, art-nouveau, delacroix) now has a visible "→ en français", which follows branch `fr` (mix) to one of:
- `why-fr-poetic`: French with the "plus que"; the phrase « résolu plus qu'optimalement » opens the oxymoron-pleonasm story; links to discuss it and back to English;
- `why-fr-plain` / `why-fr-plain-more` (siblings, group `why-fr`): plain translation; either nothing more (only "→ in English"), or links to the poetic reformulation, to the discussion, and to English.

`why-en` is the English section on its own, with "→ en français": English ↔ French is a loop. `oxy-discuss` opens a conversation with Claude, given only the phrase and the fact that it is a candidate oxymoron-pleonasm, staying on it.

**From the oxymoron to the graph-friendly language.** Only in this section: the oxymoron-pleonasm story ("More than oxymore") leads to **N8** (branch `n8`), then to **a universal language?** (branch `lang`), then to the graph-friendly language section of the hyperprompt (`HYPERPROMPT.md`, §5, in cantor-trajectory-watermarking). Each idea comes in three kinds of node, drawn by random mix:
- text (`n8-text`, `lang-text`);
- video: hosted here (`n8-video-en`, `n8-video-fr`, `lang-video-en`, `lang-video-fr`, files in `media/`) or as a YouTube link (`n8-youtube-fr`, `lang-youtube-fr`); English YouTube links to come;
- orienting chat (`n8-chat`, `lang-chat`, and `oxy-discuss`): opens Claude starting from the idea and drifting toward the next topics (`ATTRACTORS`). Forcing is `weak` for now (suggest a little, do not insist); `strong` exists in `FORCE`, for later.

**Feedback.** After a random draw (any mode), one time in two, the target shows three buttons: "You like it" (+1 to its frequency in that branch), "You don't like it" (−1, not below 0), "I could like it, for now I'm intrigued…" (no effect). Every target starts at frequency 3 (`BASE_FREQ`); draws are weighted by frequency. For now frequencies are kept per reader, in the browser.

**Branches and their random.** A branch (`BRANCHES` in `index.html`) goes from one source vertex to several target vertices, with a mode:
- `mix`: random target, with the map (list of nodes) with probability `mapOdds`, otherwise mystery (map hidden);
- `map`: random target, map shown;
- `mystery`: random target, map hidden;
- `none`: no random at all, every target is offered and the reader picks.

For now: `arrival` (opening the page without `?v=`) is `mix` with `mapOdds` 1/3, always drawing among the form versions (map or mystery), so the three answers of the application are always there; `land` (env → land-video or land-youtube, the sibling instances of the land node) is `mix` with `mapOdds` 1/3. In the list of nodes, a group of siblings has one button, which follows its branch; `?v=land` does the same.

**Two kinds of random (graph fusion box).** "↻ Another version" (top) = random with the map: the list of nodes stays visible. "↻ random-mystery" (in the box) = random without the map: it lands on one of the box's arrows, and hides the list of nodes and arrows (`&m=1` in the URL).

## Graph

For now the graph is a tree. Its root is `portail` (the reference vertex). The depth-1 vertices hanging from it are listed in `TRUNK`; there is one so far, `env` (this application), and the 9 nodes below are provisionally attached to it. Other depth-1 vertices may come, from the same root.

The page is a graph with typed nodes and labelled edges, all in `index.html`:

- `VERSIONS`: the nodes. Each has a `type`, a key of `TYPES`.
- `TYPES`: the kinds of branch. For now: `reader` (the form as its reader sees it), `me` (the form as I see it), `meta` (what the reader thinks I believe they see), `beyond` (a branch beyond the application). The 7 form versions are `reader`; the two fusion nodes are `beyond`.
- Nodes with `kind:"page"` replace the form with their own text (`page:"text"`) or illustration (`page:"picture"`); "Another version" only draws among the form versions.
- `EDGES`: the arrows, `{from, to, label}`, with a free text label. The page lists the arrows leaving the current node. An edge may later point to nodes that have nothing to do with the application.

To add a node, add it to `VERSIONS` (and its texts); to add an arrow, add it to `EDGES`. Author: Jean Camille d'Ornano.

## Next

Each of the 9 directions will offer several versions, in a mix of random-mystery and random-map.

- **Planned: a small selection of what was done on 12 December 2026** (evening "pot" in tronc-commun: markers, the robot school, sibling copies, fractal-friendly draws). *Possible handoff (passation):* that day's work, and the previous day's (Dot, Claude, ag, Beverly), will be available to plug in here.

> **Naming principle.** As in mathematics, one thing may have several names, and several things may share one name. (Example: the same group of artists is called by several names.)

## Project graph (passations possibles)

My GitHub is seen as a graph: each repository is a vertex, each line below an edge, i.e. a *passation possible* (a possible handoff: one project may hand over to the other or plug into it). These are not dependencies. The whole graph lives in [tronc-commun](https://github.com/Doigtman/tronc-commun) (`graphe.json`), with a [visual map](https://claude.ai/artifact/HRtNoghHWYWujpyvBt3zHp).

| To / from | Type | Why |
|---|---|---|
| ← [tronc-commun](https://github.com/Doigtman/tronc-commun) | serves | Common trunk: map, glossary, conventions |
| ← [ag](https://github.com/Doigtman/ag) | takes an idea from | "Interrupt without interrupting" (pre-move prompts), proposed here in the `claude-improvements` node |
| ← [starter](https://github.com/Doigtman/starter) | uses | The presentation page can be a tree-shaped journey: this portal |
